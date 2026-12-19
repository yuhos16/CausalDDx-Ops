# TASK-011 · Training budget and differential verification

## Schedule and comparison design · 2026-12-18T12:20:19Z

The initial publication export verified 23 files. The [scaling protocol](TASK-011_scaling_1800.md) seals 1,800 updates, a matched 19,200-slot prefix and the development-only selection rule. The planned 57,600 visits reach 34,851 unique prompts. All clinical horizons remain fixed. Matched learners will restore the four terminal optimizer states. Earlier checkpoints and all 968 historical ledger rows remain immutable.

## Start q9_outcome_acl_1800 from the independent terminal copy · 2026-12-18T12:20:53Z

Registered the four-plus-four guard for q9_outcome_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to q9_outcome_acl_v2. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt bef159c3d5555bd73034ed61708ba083d062fc330dac41e3c4daa4a070731208. [Details](TASK-011_scaling_1800.md).

## q9_outcome_acl_1800 step=603 additional=768 responses · 2026-12-18T12:24:36Z

The new prefix matches the planned order through update 603. In the last 3 updates, mean training accuracy was 82.943%, valid generations 100.000% and step time 8.295 s. On screened development the direct checklist measured positive F1 65.000% and negative specificity 89.882%. SkinCon measured 87.857% and 88.344%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Register paired changes in the training-budget gap before clinical generation · 2026-12-18T12:40:55Z

The fixed 600, 1,200 and 1,800 step evaluations allow us to ask whether longer training changes the gap between CausalDDx and Outcome-GRPO. For each backbone, estimate the change in each clinical endpoint from 600 to each later budget for CausalDDx and for Outcome-GRPO. Subtract the latter change from the former on identical cases. This is a contrast of the original endpoints. It cannot select a policy, alter any inference weight or add a leaderboard row. [Details](TASK-011_scaling_1800.md).

## q9_outcome_acl_1800 step=800 additional=51200 responses · 2026-12-18T12:47:18Z

The new prefix matches the planned order through update 800. In the last 100 updates, mean training accuracy was 85.398%, valid generations 99.996% and step time 6.769 s. On screened development the direct checklist measured positive F1 64.662% and negative specificity 87.944%. SkinCon measured 88.172% and 88.957%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## q9_outcome_acl_1800 step=1000 additional=102400 responses · 2026-12-18T13:10:32Z

The new prefix matches the planned order through update 1000. In the last 100 updates, mean training accuracy was 85.406%, valid generations 99.996% and step time 6.844 s. On screened development the direct checklist measured positive F1 66.082% and negative specificity 87.083%. SkinCon measured 88.809% and 90.184%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T13:21Z · 2026-12-18T13:21:42Z

On all eight cards the latest time-weighted hour spans 84.63–89.18% utilization. The longest sampled interval continuously below 70% on any card was 146.16 s. The lowest complete rolling hour since TASK-011 monitoring began was 83.28%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## q9_outcome_acl_1800 step=1200 additional=153600 responses · 2026-12-18T13:33:48Z

The new prefix matches the planned order through update 1200. In the last 100 updates, mean training accuracy was 85.590%, valid generations 100.000% and step time 6.787 s. On screened development the direct checklist measured positive F1 65.015% and negative specificity 89.451%. SkinCon measured 88.256% and 88.344%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## q9_outcome_acl_1800 step=1400 additional=204800 responses · 2026-12-18T13:56:57Z

The new prefix matches the planned order through update 1400. In the last 100 updates, mean training accuracy was 86.516%, valid generations 100.000% and step time 6.777 s. On screened development the direct checklist measured positive F1 61.812% and negative specificity 90.420%. SkinCon measured 88.889% and 89.571%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## q9_outcome_acl_1800 step=1600 additional=256000 responses · 2026-12-18T14:20:05Z

The new prefix matches the planned order through update 1600. In the last 100 updates, mean training accuracy was 87.609%, valid generations 99.996% and step time 6.833 s. On screened development the direct checklist measured positive F1 63.174% and negative specificity 88.590%. SkinCon measured 88.652% and 88.344%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T14:22Z · 2026-12-18T14:22:03Z

On all eight cards the latest time-weighted hour spans 87.71–90.78% utilization. The longest sampled interval continuously below 70% on any card was 146.16 s. The lowest complete rolling hour since TASK-011 monitoring began was 83.28%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## q9_outcome_acl_1800 step=1800 additional=307200 responses · 2026-12-18T14:43:26Z

The new prefix matches the planned order through update 1800. In the last 100 updates, mean training accuracy was 86.570%, valid generations 99.992% and step time 6.790 s. On screened development the direct checklist measured positive F1 63.507% and negative specificity 89.882%. SkinCon measured 88.809% and 90.184%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Start q9_cvc_acl_1800 from the independent terminal copy · 2026-12-18T14:43:40Z

Registered the four-plus-four guard for q9_cvc_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to q9_cvc_acl_v4. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt dcbc259f43a520df42be8ac077b1b328394173826f7b821a282fe25994b1942f. [Details](TASK-011_scaling_1800.md).

## Reopen the entire training sequence for q9_outcome_acl_1800 · 2026-12-18T14:44:45Z

All 7 saved continuation checkpoints of q9_outcome_acl_1800 were reopened. The exact first 600 training records remain byte-identical to q9_outcome_acl_v2. An additional 307,200 responses generated 17,888,247 tokens, with 0 responses reaching the length cap. Verification repeated on the original parent and its separate copy. All 256 BF16 factors were reconstructed from the FP32 partitions at every checkpoint. The exported bits, AdamW moments and step clocks passed independent checks. Partition checker SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Training audit SHA-256 49a4c9e8b575a6c62c996fcd73e7ab5aadfb633a9fa04bc1e2b7a677fd9fd122. [Details](TASK-011_scaling_1800.md).

## q9_cvc_acl_1800 step=603 additional=768 responses · 2026-12-18T14:47:38Z

The new prefix matches the planned order through update 603. In the last 3 updates, mean training accuracy was 82.552%, valid generations 100.000% and step time 12.527 s. On screened development the direct checklist measured positive F1 59.686% and negative specificity 93.111%. SkinCon measured 88.087% and 89.571%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## q9_cvc_acl_1800 step=800 additional=51200 responses · 2026-12-18T15:15:45Z

The new prefix matches the planned order through update 800. In the last 100 updates, mean training accuracy was 84.281%, valid generations 99.996% and step time 8.348 s. On screened development the direct checklist measured positive F1 59.619% and negative specificity 92.788%. SkinCon measured 87.943% and 87.730%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T15:22Z · 2026-12-18T15:22:22Z

On all eight cards the latest time-weighted hour spans 82.15–83.90% utilization. The longest sampled interval continuously below 70% on any card was 174.51 s. The lowest complete rolling hour since TASK-011 monitoring began was 81.82%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## q9_cvc_acl_1800 step=1000 additional=102400 responses · 2026-12-18T15:44:27Z

The new prefix matches the planned order through update 1000. In the last 100 updates, mean training accuracy was 84.531%, valid generations 100.000% and step time 8.442 s. On screened development the direct checklist measured positive F1 58.467% and negative specificity 93.649%. SkinCon measured 87.365% and 88.957%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## q9_cvc_acl_1800 step=1200 additional=153600 responses · 2026-12-18T16:13:04Z

The new prefix matches the planned order through update 1200. In the last 100 updates, mean training accuracy was 84.621%, valid generations 100.000% and step time 8.437 s. On screened development the direct checklist measured positive F1 56.722% and negative specificity 94.510%. SkinCon measured 87.681% and 89.571%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T16:22Z · 2026-12-18T16:22:42Z

On all eight cards the latest time-weighted hour spans 85.58–88.52% utilization. The longest sampled interval continuously below 70% on any card was 174.51 s. The lowest complete rolling hour since TASK-011 monitoring began was 81.55%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## q9_cvc_acl_1800 step=1400 additional=204800 responses · 2026-12-18T16:41:44Z

The new prefix matches the planned order through update 1400. In the last 100 updates, mean training accuracy was 85.336%, valid generations 99.996% and step time 8.441 s. On screened development the direct checklist measured positive F1 54.545% and negative specificity 95.048%. SkinCon measured 88.087% and 89.571%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## q9_cvc_acl_1800 step=1600 additional=256000 responses · 2026-12-18T17:09:57Z

The new prefix matches the planned order through update 1600. In the last 100 updates, mean training accuracy was 86.398%, valid generations 100.000% and step time 8.297 s. On screened development the direct checklist measured positive F1 56.562% and negative specificity 94.618%. SkinCon measured 88.889% and 89.571%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T17:23Z · 2026-12-18T17:23:01Z

On all eight cards the latest time-weighted hour spans 85.41–88.67% utilization. The longest sampled interval continuously below 70% on any card was 174.51 s. The lowest complete rolling hour since TASK-011 monitoring began was 81.55%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## q9_cvc_acl_1800 step=1800 additional=307200 responses · 2026-12-18T17:37:50Z

The new prefix matches the planned order through update 1800. In the last 100 updates, mean training accuracy was 85.902%, valid generations 100.000% and step time 8.119 s. On screened development the direct checklist measured positive F1 55.678% and negative specificity 93.972%. SkinCon measured 88.172% and 88.957%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Start mg4_outcome_acl_1800 from the independent terminal copy · 2026-12-18T17:38:04Z

Registered the four-plus-four guard for mg4_outcome_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to mg4_outcome_acl_v2. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt b3524b5f2e55b9d518b84e069a04ed3f23dd8821eaa841d407cb3c6e4bae75f5. [Details](TASK-011_scaling_1800.md).

## Reopen the entire training sequence for q9_cvc_acl_1800 · 2026-12-18T17:39:30Z

All 7 saved continuation checkpoints of q9_cvc_acl_1800 were reopened. The exact first 600 training records remain byte-identical to q9_cvc_acl_v4. An additional 307,200 responses generated 18,542,692 tokens, with 0 responses reaching the length cap. Verification repeated on the original parent and its separate copy. All 256 BF16 factors were reconstructed from the FP32 partitions at every checkpoint. The exported bits, AdamW moments and step clocks passed independent checks. Partition checker SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Training audit SHA-256 e3589bbeb3c78e40e73ff3060ded2bb87142c46df6ede8667720930dc6515432. [Details](TASK-011_scaling_1800.md).

## mg4_outcome_acl_1800 step=603 additional=768 responses · 2026-12-18T17:41:52Z

The new prefix matches the planned order through update 603. In the last 3 updates, mean training accuracy was 81.510%, valid generations 100.000% and step time 7.198 s. On screened development the direct checklist measured positive F1 51.987% and negative specificity 88.267%. SkinCon measured 87.365% and 88.957%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## mg4_outcome_acl_1800 step=800 additional=51200 responses · 2026-12-18T18:02:58Z

The new prefix matches the planned order through update 800. In the last 100 updates, mean training accuracy was 82.031%, valid generations 100.000% and step time 6.189 s. On screened development the direct checklist measured positive F1 43.393% and negative specificity 93.649%. SkinCon measured 86.861% and 89.571%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## mg4_outcome_acl_1800 step=1000 additional=102400 responses · 2026-12-18T18:24:26Z

The new prefix matches the planned order through update 1000. In the last 100 updates, mean training accuracy was 82.180%, valid generations 100.000% and step time 6.246 s. On screened development the direct checklist measured positive F1 36.717% and negative specificity 95.694%. SkinCon measured 88.971% and 92.025%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T18:24Z · 2026-12-18T18:24:48Z

On all eight cards the latest time-weighted hour spans 70.76–83.21% utilization. The longest sampled interval continuously below 70% on any card was 175.38 s. The lowest complete rolling hour since TASK-011 monitoring began was 70.76%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## mg4_outcome_acl_1800 step=1200 additional=153600 responses · 2026-12-18T18:45:45Z

The new prefix matches the planned order through update 1200. In the last 100 updates, mean training accuracy was 81.430%, valid generations 99.996% and step time 6.212 s. On screened development the direct checklist measured positive F1 50.704% and negative specificity 90.743%. SkinCon measured 88.235% and 91.411%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## mg4_outcome_acl_1800 step=1400 additional=204800 responses · 2026-12-18T19:07:26Z

The new prefix matches the planned order through update 1400. In the last 100 updates, mean training accuracy was 82.254%, valid generations 100.000% and step time 6.399 s. On screened development the direct checklist measured positive F1 51.254% and negative specificity 91.712%. SkinCon measured 87.500% and 90.798%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T19:26Z · 2026-12-18T19:26:47Z

On all eight cards the latest time-weighted hour spans 71.69–89.57% utilization. The longest sampled interval continuously below 70% on any card was 175.38 s. The lowest complete rolling hour since TASK-011 monitoring began was 68.72%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 517.40 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## Correct the device attribution in the GPU sampling gap table · 2026-12-18T19:28:09Z

The 19:26 UTC gap table counted all eight fallback readings inside the interval for GPU 0. Only the reading on GPU 0 fell strictly inside the gap of its own device. The other seven shared an endpoint with the primary stream. The utilization calculation already used each device's timestamps separately. The reported utilization estimates stand. The table below corrects the event count by device. It preserves all raw measurements. [Details](TASK-011_gpu.md).

## mg4_outcome_acl_1800 step=1600 additional=256000 responses · 2026-12-18T19:28:43Z

The new prefix matches the planned order through update 1600. In the last 100 updates, mean training accuracy was 83.184%, valid generations 100.000% and step time 6.146 s. On screened development the direct checklist measured positive F1 46.067% and negative specificity 92.142%. SkinCon measured 88.727% and 90.798%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## mg4_outcome_acl_1800 step=1800 additional=307200 responses · 2026-12-18T19:50:10Z

The new prefix matches the planned order through update 1800. In the last 100 updates, mean training accuracy was 82.902%, valid generations 99.996% and step time 6.243 s. On screened development the direct checklist measured positive F1 51.049% and negative specificity 90.527%. SkinCon measured 89.130% and 90.798%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Start mg4_cvc_acl_1800 from the independent terminal copy · 2026-12-18T19:50:26Z

Registered the four-plus-four guard for mg4_cvc_acl_1800. All 13 checkpoint files were copied without shared inodes and compared to mg4_cvc_acl_v4. The optimizer partitions and RNG archives were checked separately. The guard limits the job to 70 hours. The first post-boundary checkpoint at 603 must verify live optimizer, RNG and reference replays before the continuation is credited. Seed receipt 6bb8256c272f54b922b6a8da2f32a3ae1d49e54acf192e87a81a3913bfb23b3f. [Details](TASK-011_scaling_1800.md).

## Reopen the entire training sequence for mg4_outcome_acl_1800 · 2026-12-18T19:52:23Z

All 7 saved continuation checkpoints of mg4_outcome_acl_1800 were reopened. The exact first 600 training records remain byte-identical to mg4_outcome_acl_v2. An additional 307,200 responses generated 18,026,292 tokens, with 1 responses reaching the length cap. Verification repeated on the original parent and its separate copy. All 476 BF16 factors were reconstructed from the FP32 partitions at every checkpoint. The exported bits, AdamW moments and step clocks passed independent checks. Partition checker SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Training audit SHA-256 55027e3dd1d96a25a2c6bffbecd964ec48260cbb6de442b5532e0f57962919bf. [Details](TASK-011_scaling_1800.md).

## mg4_cvc_acl_1800 step=603 additional=768 responses · 2026-12-18T19:54:21Z

The new prefix matches the planned order through update 603. In the last 3 updates, mean training accuracy was 81.250%, valid generations 100.000% and step time 11.020 s. On screened development the direct checklist measured positive F1 48.850% and negative specificity 90.420%. SkinCon measured 87.943% and 87.730%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## mg4_cvc_acl_1800 step=800 additional=51200 responses · 2026-12-18T20:23:29Z

The new prefix matches the planned order through update 800. In the last 100 updates, mean training accuracy was 80.938%, valid generations 100.000% and step time 8.713 s. On screened development the direct checklist measured positive F1 43.359% and negative specificity 93.219%. SkinCon measured 87.500% and 90.798%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T20:27Z · 2026-12-18T20:27:07Z

On all eight cards the latest time-weighted hour spans 66.55–80.68% utilization. The longest sampled interval continuously below 70% on any card was 175.38 s. The lowest complete rolling hour since TASK-011 monitoring began was 66.54%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 2173.35 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## mg4_cvc_acl_1800 step=997 additional=101632 responses · 2026-12-18T20:52:34Z

The new prefix matches the planned order through update 997. In the last 100 updates, mean training accuracy was 80.785%, valid generations 100.000% and step time 8.503 s. On screened development the direct checklist measured positive F1 44.574% and negative specificity 93.219%. SkinCon measured 88.172% and 88.957%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## mg4_cvc_acl_1800 step=1000 additional=102400 responses · 2026-12-18T20:53:41Z

The new prefix matches the planned order through update 1000. In the last 100 updates, mean training accuracy was 80.531%, valid generations 100.000% and step time 8.517 s. On screened development the direct checklist measured positive F1 43.529% and negative specificity 93.434%. SkinCon measured 88.172% and 88.957%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## mg4_cvc_acl_1800 step=1200 additional=153600 responses · 2026-12-18T21:21:24Z

The new prefix matches the planned order through update 1200. In the last 100 updates, mean training accuracy was 80.730%, valid generations 99.996% and step time 8.155 s. On screened development the direct checklist measured positive F1 51.901% and negative specificity 88.159%. SkinCon measured 87.273% and 89.571%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T21:27Z · 2026-12-18T21:27:35Z

On all eight cards the latest time-weighted hour spans 69.53–83.08% utilization. The longest sampled interval continuously below 70% on any card was 175.38 s. The lowest complete rolling hour since TASK-011 monitoring began was 65.40%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5801.27 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## mg4_cvc_acl_1800 step=1400 additional=204800 responses · 2026-12-18T21:49:13Z

The new prefix matches the planned order through update 1400. In the last 100 updates, mean training accuracy was 81.180%, valid generations 100.000% and step time 8.082 s. On screened development the direct checklist measured positive F1 36.093% and negative specificity 94.833%. SkinCon measured 87.500% and 90.798%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## mg4_cvc_acl_1800 step=1600 additional=256000 responses · 2026-12-18T22:16:51Z

The new prefix matches the planned order through update 1600. In the last 100 updates, mean training accuracy was 81.973%, valid generations 99.996% and step time 7.958 s. On screened development the direct checklist measured positive F1 47.857% and negative specificity 90.527%. SkinCon measured 86.643% and 88.344%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Audit eight-card utilization through 2026-12-18T22:27Z · 2026-12-18T22:27:58Z

On all eight cards the latest time-weighted hour spans 70.01–83.67% utilization. The longest sampled interval continuously below 70% on any card was 175.38 s. The lowest complete rolling hour since TASK-011 monitoring began was 65.40%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9008.23 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## mg4_cvc_acl_1800 step=1800 additional=307200 responses · 2026-12-18T22:44:21Z

The new prefix matches the planned order through update 1800. In the last 100 updates, mean training accuracy was 82.457%, valid generations 100.000% and step time 8.051 s. On screened development the direct checklist measured positive F1 45.833% and negative specificity 92.573%. SkinCon measured 87.050% and 88.344%. Both were recomputed from the saved rank decisions. [Details](TASK-011_scaling_1800.md).

## Reopen the entire training sequence for mg4_cvc_acl_1800 · 2026-12-18T22:47:14Z

All 8 saved continuation checkpoints of mg4_cvc_acl_1800 were reopened. The exact first 600 training records remain byte-identical to mg4_cvc_acl_v4. An additional 307,200 responses generated 19,352,736 tokens, with 0 responses reaching the length cap. Verification repeated on the original parent and its separate copy. All 476 BF16 factors were reconstructed from the FP32 partitions at every checkpoint. The exported bits, AdamW moments and step clocks passed independent checks. Partition checker SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Training audit SHA-256 0873a2a6e32cb9efe58bcb94ae9b9031ea5cdbc818f2acfa0611ba9ae268fedd. [Details](TASK-011_scaling_1800.md).

## Freeze the matched inference budgets before clinical evaluation · 2026-12-18T22:47:35Z

Locked the supplementary inference budgets before new clinical generation. Qwen3.5-9B uses [600]. MedGemma-4B uses [600, 1200]. The outcome-only control follows its paired method at the same budget. Selection record SHA-256 073020f9d1a6f923f71506fb399f10a708add8b3445b73b9cc8270ed90438527. [Details](TASK-011_scaling_1800.md).

## Assess stability of the supplementary development budget · 2026-12-18T22:47:56Z

Across policies, 68.12% to 80.76% of the 10,000 paired development resamples recovered the original choice after applying its tie rule. Every production decision was already frozen. The full diagnostic SHA-256 is b84efb6ffcb12d9bd6a32020373a0967cc01bbfba718a9cb99a0d8a0f92dec87. [Details](TASK-011_scaling_1800.md).

## Start q9_outcome_acl_1800_s1200 clinical evaluation · 2026-12-18T22:48:11Z

All eight evaluation ranks are launching for qwen3_5_9b at the 1,200-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-011_scaling_1800.md).

## Account for true and false positives on screened development cases · 2026-12-18T22:48:30Z

We decomposed the existing direct validation answers after observing a difference between specificity and positive F1. This is a post hoc development diagnostic. It cannot change the fixed comparisons, policy selection or coefficients. The calculation uses 181 Derm7pt lesions with seven questions apiece and 301 SkinCon questions. The aggregate SHA-256 is 8bfb8ba45cbea7bbd318da81cbac80513ef72e7555a116dc550fe79ceb80e5dd. The policy selection file stayed unchanged at 073020f9d1a6f923f71506fb399f10a708add8b3445b73b9cc8270ed90438527. [Details](TASK-011_development_errors.md).

## Specify image exclusion and historical vote sensitivity checks · 2026-12-18T22:53:17Z

The first extended clinical job is generating answers. No extended endpoints have entered the ledger. The original 600-update results and development choices are known. These exploratory checks will quantify how the locked contrasts depend on previously flagged images and the historical blind voting weights. The official estimates remain primary. No update, prompt, coefficient, checkpoint or decision rule can be chosen by these comparisons. [Details](TASK-011_robustness.md).

## Verify q9_outcome_acl_1800_s1200 clinical endpoints · 2026-12-18T23:01:02Z

The Qwen3.5-9B Outcome-GRPO 1200 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-011_scaling_1800.md).

## Start q9_outcome_acl_1800_s1800 clinical evaluation · 2026-12-18T23:01:20Z

All eight evaluation ranks are launching for qwen3_5_9b at the 1,800-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-011_scaling_1800.md).

## Pair first answers and diagnostic evidence for q9_outcome_acl_1800_s1200 · 2026-12-18T23:01:34Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The q9_outcome_acl_1800_s1200 first answer audit measured Joint 156/395 and true present 209/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-011_clinical_q9.md).

## Verify q9_outcome_acl_1800_s1800 clinical endpoints · 2026-12-18T23:14:18Z

The Qwen3.5-9B Outcome-GRPO 1800 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-011_scaling_1800.md).

## Start q9_cvc_acl_1800_s1200 clinical evaluation · 2026-12-18T23:14:35Z

All eight evaluation ranks are launching for qwen3_5_9b at the 1,200-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-011_scaling_1800.md).

## Pair first answers and diagnostic evidence for q9_outcome_acl_1800_s1800 · 2026-12-18T23:14:48Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The q9_outcome_acl_1800_s1800 first answer audit measured Joint 160/395 and true present 167/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-011_clinical_q9.md).

## Verify q9_cvc_acl_1800_s1200 clinical endpoints · 2026-12-18T23:27:38Z

The Qwen3.5-9B CausalDDx 1200 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-011_scaling_1800.md).

## Start q9_cvc_acl_1800_s1800 clinical evaluation · 2026-12-18T23:27:56Z

All eight evaluation ranks are launching for qwen3_5_9b at the 1,800-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-011_scaling_1800.md).

## Pair first answers and diagnostic evidence for q9_cvc_acl_1800_s1200 · 2026-12-18T23:28:18Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The q9_cvc_acl_1800_s1200 first answer audit measured Joint 209/395 and true present 63/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-011_clinical_q9.md).

## Audit eight-card utilization through 2026-12-18T23:28Z · 2026-12-18T23:28:31Z

On all eight cards the latest time-weighted hour spans 69.05–73.69% utilization. The longest sampled interval continuously below 70% on any card was 382.68 s. The lowest complete rolling hour since TASK-011 monitoring began was 62.54%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9008.23 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## Verify q9_cvc_acl_1800_s1800 clinical endpoints · 2026-12-18T23:40:57Z

The Qwen3.5-9B CausalDDx 1800 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-011_scaling_1800.md).

## Start mg4_outcome_acl_1800_s1200 clinical evaluation · 2026-12-18T23:41:15Z

All eight evaluation ranks are launching for medgemma_4b at the 1,200-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-011_scaling_1800.md).

## Pair first answers and diagnostic evidence for q9_cvc_acl_1800_s1800 · 2026-12-18T23:41:36Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The q9_cvc_acl_1800_s1800 first answer audit measured Joint 208/395 and true present 62/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-011_clinical_q9.md).

## Verify mg4_outcome_acl_1800_s1200 clinical endpoints · 2026-12-18T23:54:47Z

The MedGemma-4B Outcome-GRPO 1200 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-011_scaling_1800.md).

## Start mg4_outcome_acl_1800_s1800 clinical evaluation · 2026-12-18T23:55:07Z

All eight evaluation ranks are launching for medgemma_4b at the 1,800-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-011_scaling_1800.md).

## Pair first answers and diagnostic evidence for mg4_outcome_acl_1800_s1200 · 2026-12-18T23:55:25Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The mg4_outcome_acl_1800_s1200 first answer audit measured Joint 151/395 and true present 159/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-011_clinical_mg4.md).

## Verify mg4_outcome_acl_1800_s1800 clinical endpoints · 2026-12-19T00:08:58Z

The MedGemma-4B Outcome-GRPO 1800 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-011_scaling_1800.md).

## Start mg4_cvc_acl_1800_s1200 clinical evaluation · 2026-12-19T00:09:17Z

All eight evaluation ranks are launching for medgemma_4b at the 1,200-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-011_scaling_1800.md).

## Pair first answers and diagnostic evidence for mg4_outcome_acl_1800_s1800 · 2026-12-19T00:09:35Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The mg4_outcome_acl_1800_s1800 first answer audit measured Joint 149/395 and true present 140/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-011_clinical_mg4.md).

## Verify mg4_cvc_acl_1800_s1200 clinical endpoints · 2026-12-19T00:23:01Z

The MedGemma-4B CausalDDx 1200 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-011_scaling_1800.md).

## Start mg4_cvc_acl_1800_s1800 clinical evaluation · 2026-12-19T00:23:20Z

All eight evaluation ranks are launching for medgemma_4b at the 1,800-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-011_scaling_1800.md).

## Pair first answers and diagnostic evidence for mg4_cvc_acl_1800_s1200 · 2026-12-19T00:23:46Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The mg4_cvc_acl_1800_s1200 first answer audit measured Joint 7/395 and true present 43/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-011_clinical_mg4.md).

## Audit eight-card utilization through 2026-12-19T00:28Z · 2026-12-19T00:28:14Z

On all eight cards the latest time-weighted hour spans 67.40–69.06% utilization. The longest sampled interval continuously below 70% on any card was 382.68 s. The lowest complete rolling hour since TASK-011 monitoring began was 62.54%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9008.23 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## Verify mg4_cvc_acl_1800_s1800 clinical endpoints · 2026-12-19T00:36:58Z

The MedGemma-4B CausalDDx 1800 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-011_scaling_1800.md).

## Pair first answers and diagnostic evidence for mg4_cvc_acl_1800_s1800 · 2026-12-19T00:37:40Z

The fixed comparisons use SFT, the parent at step 600 and the outcome-only policy at the same budget where applicable. The mg4_cvc_acl_1800_s1800 first answer audit measured Joint 8/395 and true present 15/699. 1/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-011_clinical_mg4.md).

## Verify all eight clinical extensions and paired budget contrasts · 2026-12-19T00:38:31Z

The 8 fixed endpoints cover 313,208 questions and 626,416 unconstrained responses in two styles. 0 of eight endpoints have at least one structured unparsed rate of 1% or higher. Every first response remains in the analysis. All 200 new ledger rows and the preceding 968 rows were reconciled. The selection receipt preceded these clinical runs. We retain both budgets independently of clinical outcomes. [Details](TASK-011_scaling_1800.md).

## Register prior scoring, label boundaries and paired sampling controls · 2026-12-19T00:38:44Z

We will generate hypothesis traces for 3 frozen policy budgets. The matched Outcome control uses exactly the same update count. Training, stopping steps and inference settings remain fixed. The full plan SHA-256 is 94367b33bc05e6e8fd04904240930cd5866393faf35e8e02b87c51ca49a6cb4e and the clinical budget selection SHA-256 is 073020f9d1a6f923f71506fb399f10a708add8b3445b73b9cc8270ed90438527. [Details](TASK-011_hypothesis_tts.md).

## Start q9 at 600 updates for val_prior · 2026-12-19T00:39:00Z

Development on 573 screened cases. Eight ranks will score all candidate answers. The 70-hour guard is d7_t011_q9_600_val_prior. [Details](TASK-011_inference_jobs.md).

## Measure paired differences in clinical changes across training budgets · 2026-12-19T00:40:43Z

Recomputed the change in each method gap on 10,000 paired resamples. The 12 policies share 39,151 questions each. Every first-answer prediction hash agrees with the fixed trajectory receipt. The analysis changes no selection, vote, raw clinical point or ledger row. [Details](TASK-011_scaling_1800.md).

## Start q9 at 600 updates for val_draw · 2026-12-19T00:40:52Z

Development on 573 screened cases. Eight ranks will elicit candidate-conditioned evidence. The 70-hour guard is d7_t011_q9_600_val_draw. [Details](TASK-011_inference_jobs.md).

## Repeat fixed training contrasts after whole-image exclusions · 2026-12-19T00:42:09Z

Applying the frozen image exclusions changed the 36 matched gaps by at most 1.14 percentage points. In the restricted sets, 23 of 36 gap intervals and 13 of 24 intervals on changes in the gap excluded zero. This is a sensitivity check on overlapping samples. Neither count represents independent replication. [Details](TASK-011_robustness.md).

## Start q9 at 600 updates for val_verify · 2026-12-19T00:43:18Z

Development on 573 screened cases. Eight ranks will compute paired visual and answer interventions. The 70-hour guard is d7_t011_q9_600_val_verify. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for val_prior · 2026-12-19T00:44:54Z

Development on 573 screened cases. Eight ranks will score all candidate answers. The 70-hour guard is d7_t011_mg4_600_val_prior. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for val_draw · 2026-12-19T00:45:54Z

Development on 573 screened cases. Eight ranks will elicit candidate-conditioned evidence. The 70-hour guard is d7_t011_mg4_600_val_draw. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for val_verify · 2026-12-19T00:48:12Z

Development on 573 screened cases. Eight ranks will compute paired visual and answer interventions. The 70-hour guard is d7_t011_mg4_600_val_verify. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for val_prior · 2026-12-19T00:50:00Z

Development on 573 screened cases. Eight ranks will score all candidate answers. The 70-hour guard is d7_t011_mg4_1200_val_prior. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for val_draw · 2026-12-19T00:50:39Z

Development on 573 screened cases. Eight ranks will elicit candidate-conditioned evidence. The 70-hour guard is d7_t011_mg4_1200_val_draw. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for val_verify · 2026-12-19T00:52:46Z

Development on 573 screened cases. Eight ranks will compute paired visual and answer interventions. The 70-hour guard is d7_t011_mg4_1200_val_verify. [Details](TASK-011_inference_jobs.md).

## Seal all screened development branches before fitting · 2026-12-19T00:54:40Z

Verified the metadata, ordered identities, free assessments and intervention pairs across every rank for 3 policies. The aggregate SHA-256 is 9bd2c486e18a9322346f6139194390dc76fbe579e9de88c8bb6c14c36fa36516. The blind draw counts include both methods. They exclude reused historical draws. The branch counts cover all candidates even if the final assessment rejected the candidate. [Details](TASK-011_hypothesis_tts.md).

## Freeze screened development weights for every inference budget · 2026-12-19T00:54:53Z

The fit is frozen for every policy before differential test generation. All candidates and both score components came from the screened development shard receipt 9bd2c486e18a9322346f6139194390dc76fbe579e9de88c8bb6c14c36fa36516. The complete parameter SHA-256 is dc617027dc94a886d7f3a4bde159bf62983c87270112e4574c93bf8a41174c58. [Details](TASK-011_hypothesis_tts.md).

## Assess how often development resampling recovers each coefficient pair · 2026-12-19T00:55:14Z

Across policies, 21.01% to 55.87% of the 10,000 paired development resamples recovered the original choice after applying its tie rule. Every production decision was already frozen. The full diagnostic SHA-256 is 4252028e69c1041f55f1dcb2f2c130ed34b09cb1bcee3d71fec71ecd1dc27242. [Details](TASK-011_hypothesis_tts.md).

## Start q9 at 600 updates for test_prior · 2026-12-19T00:55:30Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will score all five answer priors. The 70-hour guard is d7_t011_q9_600_test_prior. [Details](TASK-011_inference_jobs.md).

## Start q9 at 600 updates for test_draw · 2026-12-19T00:59:00Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will evaluate three or four hypotheses. The 70-hour guard is d7_t011_q9_600_test_draw. [Details](TASK-011_inference_jobs.md).

## Start q9 at 600 updates for test_verify · 2026-12-19T01:03:18Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will verify each proposed hypothesis. The 70-hour guard is d7_t011_q9_600_test_verify. [Details](TASK-011_inference_jobs.md).

## Start q9 at 600 updates for greedy_cvc · 2026-12-19T01:20:01Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will measure the cost of independent greedy inference. The 70-hour guard is d7_t011_q9_600_greedy_cvc. [Details](TASK-011_inference_jobs.md).

## Start q9 at 600 updates for hot_cvc · 2026-12-19T01:22:48Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_q9_600_hot_cvc. [Details](TASK-011_inference_jobs.md).

## Audit eight-card utilization through 2026-12-19T01:28Z · 2026-12-19T01:28:35Z

On all eight cards the latest time-weighted hour spans 58.07–60.45% utilization. The longest sampled interval continuously below 70% on any card was 382.68 s. The lowest complete rolling hour since TASK-011 monitoring began was 51.39%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9008.23 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## Start q9 at 600 updates for hot_outcome · 2026-12-19T01:33:54Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_q9_600_hot_outcome. [Details](TASK-011_inference_jobs.md).

## Start q9 at 600 updates for hot_verify · 2026-12-19T01:44:58Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_q9_600_hot_verify. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for test_prior · 2026-12-19T02:11:53Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will score all five answer priors. The 70-hour guard is d7_t011_mg4_600_test_prior. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for test_draw · 2026-12-19T02:15:07Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will evaluate three or four hypotheses. The 70-hour guard is d7_t011_mg4_600_test_draw. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for test_verify · 2026-12-19T02:19:17Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will verify each proposed hypothesis. The 70-hour guard is d7_t011_mg4_600_test_verify. [Details](TASK-011_inference_jobs.md).

## Audit eight-card utilization through 2026-12-19T02:28Z · 2026-12-19T02:28:47Z

On all eight cards the latest time-weighted hour spans 81.22–85.93% utilization. The longest sampled interval continuously below 70% on any card was 382.68 s. The lowest complete rolling hour since TASK-011 monitoring began was 51.39%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9008.23 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## Start mg4 at 600 updates for greedy_cvc · 2026-12-19T02:33:32Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will measure the cost of independent greedy inference. The 70-hour guard is d7_t011_mg4_600_greedy_cvc. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for hot_cvc · 2026-12-19T02:36:25Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_600_hot_cvc. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for hot_outcome · 2026-12-19T02:45:46Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_600_hot_outcome. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 600 updates for hot_verify · 2026-12-19T02:54:57Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_600_hot_verify. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for test_prior · 2026-12-19T03:15:22Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will score all five answer priors. The 70-hour guard is d7_t011_mg4_1200_test_prior. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for test_draw · 2026-12-19T03:18:32Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will evaluate three or four hypotheses. The 70-hour guard is d7_t011_mg4_1200_test_draw. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for test_verify · 2026-12-19T03:22:37Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will verify each proposed hypothesis. The 70-hour guard is d7_t011_mg4_1200_test_verify. [Details](TASK-011_inference_jobs.md).

## Audit eight-card utilization through 2026-12-19T03:28Z · 2026-12-19T03:28:48Z

On all eight cards the latest time-weighted hour spans 69.44–75.64% utilization. The longest sampled interval continuously below 70% on any card was 382.68 s. The lowest complete rolling hour since TASK-011 monitoring began was 51.39%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9008.23 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## Start mg4 at 1200 updates for greedy_cvc · 2026-12-19T03:35:30Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will measure the cost of independent greedy inference. The 70-hour guard is d7_t011_mg4_1200_greedy_cvc. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for hot_cvc · 2026-12-19T03:38:23Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_1200_hot_cvc. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for hot_outcome · 2026-12-19T03:47:39Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_1200_hot_outcome. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for hot_verify · 2026-12-19T03:56:51Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_1200_hot_verify. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for standard_cvc · 2026-12-19T04:14:37Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_1200_standard_cvc. [Details](TASK-011_inference_jobs.md).

## Start mg4 at 1200 updates for standard_outcome · 2026-12-19T04:23:40Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_1200_standard_outcome. [Details](TASK-011_inference_jobs.md).

## Audit eight-card utilization through 2026-12-19T04:28Z · 2026-12-19T04:28:53Z

On all eight cards the latest time-weighted hour spans 67.44–74.82% utilization. The longest sampled interval continuously below 70% on any card was 382.68 s. The lowest complete rolling hour since TASK-011 monitoring began was 51.39%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9008.23 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## Start mg4 at 1200 updates for standard_verify · 2026-12-19T04:32:48Z

Frozen inference on 395 Derm7pt and 720 MedThinkVQA questions. Eight ranks will run the prespecified nested sampling condition. The 70-hour guard is d7_t011_mg4_1200_standard_verify. [Details](TASK-011_inference_jobs.md).

## Seal all differential test outputs before label joins · 2026-12-19T04:49:41Z

Verified the metadata, ordered identities, free assessments and intervention pairs across every rank for 3 policies. The aggregate SHA-256 is 6b091856ac3f91bf82a490188f8a1d96eedecebfe9f9478c509194e093eabe12. The blind draw counts include both methods. They exclude reused historical draws. The branch counts cover all candidates even if the final assessment rejected the candidate. [Details](TASK-011_hypothesis_tts.md).

## Qwen3.5-9B at 600 updates on Derm7pt · 2026-12-19T04:50:35Z

Among 395 cases, accuracy was 75.95% for greedy, 72.15% for the prior and 72.66% for hypothesis verification. Compared with prior alone, verification rescued 4 cases and harmed 2. Its accuracy difference from standard blind verification at 16 draws was -2.53 [-5.06, +0.00] pp. [Details](TASK-011_differential_q9_600.md).

## Qwen3.5-9B at 600 updates on MedThinkVQA · 2026-12-19T04:50:47Z

Among 720 cases, accuracy was 45.14% for greedy, 40.00% for the prior and 39.86% for hypothesis verification. Compared with prior alone, verification rescued 5 cases and harmed 6. Its accuracy difference from standard blind verification at 16 draws was -5.00 [-7.50, -2.50] pp. [Details](TASK-011_differential_q9_600.md).

## MedGemma-4B at 600 updates on Derm7pt · 2026-12-19T04:51:01Z

Among 395 cases, accuracy was 69.87% for greedy, 47.59% for the prior and 47.59% for hypothesis verification. Compared with prior alone, verification rescued 0 cases and harmed 0. Its accuracy difference from standard blind verification at 16 draws was -22.28 [-26.84, -17.72] pp. [Details](TASK-011_differential_mg4_600.md).

## MedGemma-4B at 600 updates on MedThinkVQA · 2026-12-19T04:51:14Z

Among 720 cases, accuracy was 44.58% for greedy, 41.67% for the prior and 41.67% for hypothesis verification. Compared with prior alone, verification rescued 0 cases and harmed 0. Its accuracy difference from standard blind verification at 16 draws was -3.06 [-6.11, +0.00] pp. [Details](TASK-011_differential_mg4_600.md).

## MedGemma-4B at 1200 updates on Derm7pt · 2026-12-19T04:51:27Z

Among 395 cases, accuracy was 70.63% for greedy, 46.84% for the prior and 47.09% for hypothesis verification. Compared with prior alone, verification rescued 1 cases and harmed 0. Its accuracy difference from standard blind verification at 16 draws was -23.29 [-28.10, -18.73] pp. [Details](TASK-011_differential_mg4_1200.md).

## MedGemma-4B at 1200 updates on MedThinkVQA · 2026-12-19T04:51:39Z

Among 720 cases, accuracy was 44.58% for greedy, 41.25% for the prior and 41.25% for hypothesis verification. Compared with prior alone, verification rescued 3 cases and harmed 3. Its accuracy difference from standard blind verification at 16 draws was -2.92 [-6.11, +0.28] pp. [Details](TASK-011_differential_mg4_1200.md).

## Compare fixed verification decisions under the archived development screen · 2026-12-19T04:52:56Z

The historical development screen left Qwen decisions identical. On MedGemma, replacing the archived flip weight of 0.5 by its previously recorded screened value of zero changed 9 of 4,460 official verification decisions. That rescued 3 wrong answers and lost 4 correct ones. These are decisions pooled across two temperatures and the admitted budgets. The same cases recur. No labels enter the weight choice and no weights were fitted during this replay. [Details](TASK-011_robustness.md).

## Audit eight-card utilization through 2026-12-19T04:51Z · 2026-12-19T04:54:12Z

On all eight cards the latest time-weighted hour spans 69.04–78.27% utilization. The longest sampled interval continuously below 70% on any card was 382.68 s. The lowest complete rolling hour since TASK-011 monitoring began was 51.39%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 9008.23 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-011_gpu.md).

## Reconcile new GPU allocations across all policy budgets · 2026-12-19T04:54:21Z

Four continuations used 82.896 GPU-hours and eight fixed clinical evaluations used 14.152. Differential development used 2.011 and new inference comparisons used 30.994 GPU-hours. Total allocation was 130.053 GPU-hours on eight cards, with another 757.7 wall seconds between guards. The least-covered job and device had 100.000% of its time sampled. [Details](TASK-011_compute.md).

## Compare blind and candidate verification with measured costs · 2026-12-19T04:54:33Z

All 198 decision rows, 300 paired comparisons and 200 first-answer rows passed a second replay. We read the same development targets, verified the selected weights and reconstructed each choice from the sealed responses. No test comparison selected a policy, budget, sampling setting or coefficient. [Details](TASK-011_hypothesis_tts.md).

## Close matched budget scaling and differential verification · 2026-12-19T04:54:50Z

Four matched continuations each reached update 1,800 with the same 19,200-slot prefix as their original training. Their 4,800 new updates produced 1,228,800 training responses. We verified 29 continuation checkpoints including all required horizons. All original step-600 sources remain intact. The schedule makes 57,600 visits to 34,851 distinct prompts out of 56,351. It leaves 21,500 disease prompts unused.

### Clinical trajectories

The entries subtract Outcome from CausalDDx at the same number of updates. Differences and their paired 95% intervals are percentage points. Joint credit can come from absent evidence only. The two positive-evidence columns distinguish correctly grounded diagnoses with at least one positive criterion from the overall proportion of positive criteria cited correctly. The checklist uses separate direct questions.

| Family | Updates | BAcc | Mel. sens. | Joint | Joint with positive | Positive coverage | Checklist F1+ | Checklist spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 600 | +3.53 [+0.74, +6.41] | +1.98 [-1.98, +5.94] | +14.18 [+9.11, +19.24] | -6.33 [-9.62, -3.29] | -21.75 [-24.58, -19.01] | -4.22 [-6.70, -1.97] | +4.21 [+3.21, +5.24] |
| q9 | 1200 | -0.74 [-3.16, +2.15] | -3.96 [-8.91, +0.00] | +13.42 [+8.10, +18.48] | -4.56 [-7.85, -1.52] | -20.89 [-23.71, -18.09] | -7.64 [-10.64, -4.83] | +5.13 [+4.08, +6.24] |
| q9 | 1800 | +0.02 [-4.08, +3.94] | +1.98 [-1.98, +5.94] | +12.15 [+6.84, +17.22] | -3.04 [-6.08, +0.00] | -15.02 [-17.86, -12.20] | -6.12 [-8.96, -3.45] | +4.70 [+3.65, +5.76] |
| mg4 | 600 | +4.26 [-1.57, +10.26] | +4.95 [+0.00, +10.89] | -10.63 [-16.20, -5.06] | +7.59 [+4.30, +10.89] | +3.58 [+0.15, +6.96] | -1.87 [-3.99, +0.16] | +1.45 [+0.69, +2.25] |
| mg4 | 1200 | +3.17 [-3.18, +9.74] | +5.94 [+0.99, +11.88] | -36.46 [-41.27, -31.65] | -8.10 [-10.89, -5.57] | -16.60 [-19.51, -13.70] | +0.66 [-1.86, +3.22] | -1.65 [-2.83, -0.53] |
| mg4 | 1800 | +2.90 [-3.05, +8.87] | -6.93 [-11.88, -1.98] | -35.70 [-40.51, -30.89] | -7.59 [-10.13, -5.06] | -17.88 [-20.96, -14.92] | -5.69 [-8.59, -2.98] | +2.42 [+1.50, +3.34] |

The separate training-budget analysis reports 68 paired differences of changes, each resampling all six policies on the same cases. Sixteen Derm7pt comparisons include multiplicity-adjusted sensitivity intervals. This analysis was specified before the extended clinical runs. It did not enter any selection. The local replay has SHA-256 0d44aad8738faed17603e0e04c1bd4766c86b84cbab23c0696a433b28c330ede.

Eight fixed endpoints supplied 313,208 questions and 626,416 original responses. 0 of eight endpoints met or exceeded 1% unparsed on at least one panel or the nested subgroup. First-response failures count as errors. The [full trajectory study](TASK-011_scaling_1800.md) provides all absolute rates, both within-policy budget comparisons and DDI subgroup outcomes. The comparisons use one training seed and paired case resampling. Multiple comparisons were not adjusted.

### Development-selected differential verification

The development lock admitted 3 policy budgets. Both primary checkpoints are included. The 573 screened development cases determined eligibility and branch weights. The larger inventory of 697 includes 124 screening exclusions. Historical baseline draws and their original development weights remain unchanged. Each new calibration preceded its test inference. The benchmarks have been examined previously. Both linked studies include 10,000 paired development resamples to assess sensitivity to case selection. The resulting budget and coefficient win frequencies had no effect on any production choice.

Across 6 descriptive comparisons, hypothesis verification improved on its prior in 2. Relative to standard blind verification, 0 accuracy intervals were wholly positive and 3 wholly negative. A lower shared two-panel allocation and higher point accuracy co-occurred in 0 of 6. The [inference study](TASK-011_hypothesis_tts.md) includes all budgets, free-answer disagreement, rescue and harm counts, changes relative to majority and measured allocation.

The [frozen exclusion checks](TASK-011_robustness.md) replayed the paired gaps after excluding flagged images and repeated all admitted comparisons with the previous screened voting weights. The largest shift in the 36 training gaps was 1.14 percentage points. The historical weight sensitivity changed 9 of 4460 pooled MedGemma decisions and none for Qwen. All primary settings are unchanged.

### Reconciliation

The 968 earlier rows remain byte-identical. We appended 398 rows, giving 1366 in total. The ledger SHA-256 is 5a2e720e1b0c6f5fe4f60f4cf437f055ed9d2b736515b8105ff9d4c75222e120. All new eight-device jobs used 130.053 GPU-hours including model startup. [Accounting](TASK-011_compute.md) and [sampling](TASK-011_gpu.md) distinguish this allocation from device utilization. The initial publication tree is unchanged. Verified 126 completed guards, 45 source files and 12 linked reports. Local verification SHA-256 27c2f332f21b5b5dd3ba6d986c3b56450116c63d900412b29afdb840ee43b261. Next is the registered faithfulness and generalization study.
