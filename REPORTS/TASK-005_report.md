# TASK-005 · Balanced CVC and test-time verification

## Start · 2026-12-17T04:00:30Z

The executor has read Feedback 004 and Task 005 at 2dc481b. The first step replays only the training receipts of q9_cvc_acl_v3 and mg4_cvc_acl_v3. We will verify the error means, rewarded error rates and true polarity balance before full training. Deduplication is within one response by normalized concept, even if polarity changes. Both frozen editors and all existing arms, previous rows and examples stay intact. The next stages are matched CVC v4 training, clinical and trace checks, development-only TTS calibration and the requested seed comparisons. The archived 2027 Outcome run supplies the first seed. No published result is replaced.

## Verify the training-only input path and both v3 receipt streams · 2026-12-17T04:07:01Z

The receipt profiler verified both v3 training hashes. The environment wrapper had reset the Python path and corpus selection. Passing the environment after the guard fixed both errors. No optimizer or evaluation was started before validation. [Details](TASK-005_v4_calibration.md).

## Pass both polarity gates on the two v3 training streams · 2026-12-17T04:12:06Z

Both backbones passed. Under the actual repeated-concept penalty, truthful present and absent means were +0.39983 and +0.40015 for Qwen and +0.28474 and +0.27122 for MedGemma. The ground truth comes only from the 56,351-prompt training split. All 4,800 rank receipts matched their archived hashes and training orders. No clinical evaluation or development scores entered the fit. [Details](TASK-005_v4_calibration.md).

## Start q9_cvc_acl_v4 · 2026-12-17T04:12:58Z

The 70-hour guard registered q9_cvc_acl_v4 at 2026-12-17T04:12:56.294465+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## q9_cvc_acl_v4 step=3 elapsed=0.088h · 2026-12-17T04:18:25Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 315.3 seconds. Training accuracy averaged 81.25%, validity 100.00% and update time 14.99 seconds. Peak policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit q9_cvc_acl_v4 training through step 32 · 2026-12-17T04:25:50Z

Across 8,192 training responses all 2 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2153 and +0.3428, a gap of 0.1275. These on-policy responses did not meet all three original training checks at step 32. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Verify archived trace counts and specify the development vote · 2026-12-17T04:44:36Z

An independent CPU replay on the prior four arms matched all archived Joint and true-positive counts. The paired runner keeps every structured first answer and the original splits. The upgraded vote will select one rule per backbone using only 697 development questions before sampling the new test curves. [Details](TASK-005_protocol.md).

## q9_cvc_acl_v4 step=173 elapsed=0.570h · 2026-12-17T04:47:20Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 173/600 updates. Elapsed time is 2051.0 seconds. Training accuracy averaged 80.52%, validity 100.00% and update time 10.12 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4 step=200 elapsed=0.648h · 2026-12-17T04:52:02Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2331.6 seconds. Training accuracy averaged 80.81%, validity 100.00% and update time 10.01 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit q9_cvc_acl_v4 training through step 200 · 2026-12-17T04:55:16Z

Across 51,200 training responses all 17 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3280 and +0.4096, a gap of 0.0815. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).
