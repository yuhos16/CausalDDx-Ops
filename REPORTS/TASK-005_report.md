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

## Audit eight-card utilization through 2026-12-17T05:16Z · 2026-12-17T05:16:11Z

On all eight cards the latest time-weighted hour spans 82.65–90.71% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 78.02%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## q9_cvc_acl_v4 step=386 elapsed=1.129h · 2026-12-17T05:20:57Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 386/600 updates. Elapsed time is 4066.2 seconds. Training accuracy averaged 81.63%, validity 99.99% and update time 9.60 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4 step=400 elapsed=1.173h · 2026-12-17T05:23:31Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4222.3 seconds. Training accuracy averaged 81.67%, validity 100.00% and update time 9.58 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit q9_cvc_acl_v4 training through step 400 · 2026-12-17T05:25:20Z

Across 102,400 training responses all 46 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3960 and +0.4218, a gap of 0.0258. These on-policy responses did not meet all three original training checks at step 400. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Compare training claim mix for q9 through step 400 · 2026-12-17T05:27:56Z

Across the first 400 matched updates of q9_cvc_acl_v4, the frozen v4 rule rewarded 419/1,993 (21.02%) of contradicted present claims in archived v3 responses and 388/1,540 (25.19%) in the new responses. SkinCon contributed 299 of the 388 rewarded v4 errors, with 299/559 (53.49%) within its own stratum. [Details](TASK-005_drift.md).

## q9_cvc_acl_v4 step=594 elapsed=1.655h · 2026-12-17T05:52:28Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 594/600 updates. Elapsed time is 5958.2 seconds. Training accuracy averaged 82.32%, validity 99.99% and update time 9.32 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4 step=600 elapsed=1.678h · 2026-12-17T05:53:58Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 6040.2 seconds. Training accuracy averaged 82.35%, validity 99.99% and update time 9.32 seconds. Peak policy allocation was 42.23 GiB. Status COMPLETED. [Details](TASK-005_training.md).

## Start q9_cvc_acl_v4 clinical evaluation · 2026-12-17T05:54:09Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Audit q9_cvc_acl_v4 training through step 600 · 2026-12-17T05:54:25Z

Across 153,600 training responses all 65 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4372 and +0.4258, a gap of 0.0114. These on-policy responses did not meet all three original training checks at step 600. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Compare training claim mix for q9 through step 600 · 2026-12-17T05:54:47Z

Across the first 600 matched updates of q9_cvc_acl_v4, the frozen v4 rule rewarded 647/2,737 (23.64%) of contradicted present claims in archived v3 responses and 565/2,019 (27.98%) in the new responses. SkinCon contributed 428 of the 565 rewarded v4 errors, with 428/720 (59.44%) within its own stratum. [Details](TASK-005_drift.md).

## Verify q9_cvc_acl_v4 clinical endpoints · 2026-12-17T06:07:12Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_clinical.md).

## Start mg4_cvc_acl_v4 · 2026-12-17T06:07:26Z

The 70-hour guard registered mg4_cvc_acl_v4 at 2026-12-17T06:07:23.390254+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## Pair first answers and diagnostic evidence for q9_cvc_acl_v4 · 2026-12-17T06:07:40Z

The q9_cvc_acl_v4 first answer audit measured Joint 218/395 and true present 70/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-005_matched.md).

## Qwen meets the parsing target and improves Joint with mixed clinical results · 2026-12-17T06:10:56Z

The 2027 Qwen comparison is mixed. Joint improved from 162 with Outcome and 189 with v3 to 218 of 395. Melanoma recall increased to 62.38%. Balanced accuracy rose 3.53 points against Outcome and fell 2.49 against v3. Checklist F1 fell 4.22 points against Outcome. True-present coverage remains 70/699, against 222 and 63. The TASK-005 condition of clean gains over both controls is unmet. Hold the two removal experiments. Continue MedGemma, both development-calibrated TTS curves and the explicitly requested paired seeds. [Details](TASK-005_decision.md).

## mg4_cvc_acl_v4 step=3 elapsed=0.068h · 2026-12-17T06:11:47Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 246.0 seconds. Training accuracy averaged 78.91%, validity 100.00% and update time 15.06 seconds. Peak policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Separate positive and absence-only Joint successes for q9 · 2026-12-17T06:14:45Z

Of 218 Joint successes for q9_cvc_acl_v4, 31 included a supported positive criterion. The remaining 187 cases cited only supported absences. Of those, 86 had at least one annotated positive criterion. Relative to v3 the count changes were +16 with positives and +13 with absences alone. Relative to Outcome they were -25 and +81 respectively. [Details](TASK-005_joint.md).

## Audit eight-card utilization through 2026-12-17T06:16Z · 2026-12-17T06:16:11Z

On all eight cards the latest time-weighted hour spans 78.58–81.02% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 78.02%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## Audit mg4_cvc_acl_v4 training through step 32 · 2026-12-17T06:17:09Z

Across 8,192 training responses all 12 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.1106 and +0.1885, a gap of 0.0780. These on-policy responses did not meet all three original training checks at step 32. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Aggregate plot preflight failed in the training interpreter · 2026-12-17T06:26:06Z

The optional aggregate panel renderer stopped in the Python 3.12 training environment, which lacks Matplotlib. MedGemma training remains active on all eight cards. The local system Python 3.10 has Matplotlib 3.9 and will run the plotting job separately. [Details](TASK-005_environment.md).

## Restore aggregate plotting with the existing system interpreter · 2026-12-17T06:26:25Z

The aggregate-only plots now render under the installed system Python 3.10 and Matplotlib 3.9. A SHA-256 function compatible with that interpreter verifies the local summaries and rendered files. The rerun exited successfully with two PDF and two PNG files. All eight training ranks continued during plot recovery. No training package, parameter, input or score changed. [Details](TASK-005_environment.md).

## mg4_cvc_acl_v4 step=178 elapsed=0.554h · 2026-12-17T06:40:57Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 178/600 updates. Elapsed time is 1994.2 seconds. Training accuracy averaged 75.68%, validity 100.00% and update time 9.83 seconds. Peak policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-005_training.md).

## mg4_cvc_acl_v4 step=200 elapsed=0.623h · 2026-12-17T06:45:06Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2244.1 seconds. Training accuracy averaged 75.86%, validity 100.00% and update time 9.79 seconds. Peak policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit mg4_cvc_acl_v4 training through step 200 · 2026-12-17T06:46:01Z

Across 51,200 training responses all 60 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2215 and +0.2854, a gap of 0.0639. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Compare training claim mix for mg4 through step 200 · 2026-12-17T06:57:32Z

Across the first 200 matched updates of mg4_cvc_acl_v4, the frozen v4 rule rewarded 315/1,740 (18.10%) of contradicted present claims in archived v3 responses and 318/1,542 (20.62%) in the new responses. SkinCon contributed 158 of the 318 rewarded v4 errors, with 158/336 (47.02%) within its own stratum. [Details](TASK-005_drift.md).

## Hold the two additional seed pairs for the domain gate · 2026-12-17T07:10:14Z

Controller update ca00062 arrived during MedGemma v4 training. The model, clinical evaluation and both development and test TTS jobs will finish as scheduled. I stopped only the waiting shell for the extra seeds at 07:06 UTC. It had not launched a model or written predictions. The requested matched 2028 and 2029 pairs are now held until TASK-006 selects the policy. [Details](TASK-005_decision.md).

## mg4_cvc_acl_v4 step=386 elapsed=1.108h · 2026-12-17T07:14:13Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 386/600 updates. Elapsed time is 3990.0 seconds. Training accuracy averaged 77.12%, validity 100.00% and update time 9.48 seconds. Peak policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit eight-card utilization through 2026-12-17T07:15Z · 2026-12-17T07:15:58Z

On all eight cards the latest time-weighted hour spans 69.60–83.73% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 66.42%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 1044.53 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## mg4_cvc_acl_v4 step=400 elapsed=1.155h · 2026-12-17T07:16:59Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4156.7 seconds. Training accuracy averaged 77.20%, validity 100.00% and update time 9.46 seconds. Peak policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit mg4_cvc_acl_v4 training through step 400 · 2026-12-17T07:18:36Z

Across 102,400 training responses all 144 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2711 and +0.3159, a gap of 0.0448. These on-policy responses met all three original training checks at step 400. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## MedGemma step 400 comparison reached a pending receipt summary · 2026-12-17T07:18:52Z

The optional MedGemma training comparison at step 400 reached its dependency before the matching receipt audit had committed the JSON file. The receipt audit has since completed. GPU training and checkpoints were unaffected. The comparison will be replayed from the same 400-step prefix. [Details](TASK-005_environment.md).

## Compare training claim mix for mg4 through step 400 · 2026-12-17T07:19:33Z

Recovered the step 400 comparison by awaiting the completed receipt audit. All 400 prompt batches match and the current stream agrees with its recorded digest. Across the first 400 matched updates of mg4_cvc_acl_v4, the frozen v4 rule rewarded 594/3,167 (18.76%) of contradicted present claims in archived v3 responses and 618/3,078 (20.08%) in the new responses. SkinCon contributed 298 of the 618 rewarded v4 errors, with 298/651 (45.78%) within its own stratum. [Details](TASK-005_drift.md).

## mg4_cvc_acl_v4 step=598 elapsed=1.641h · 2026-12-17T07:46:08Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 598/600 updates. Elapsed time is 5905.9 seconds. Training accuracy averaged 78.05%, validity 99.99% and update time 9.18 seconds. Peak policy allocation was 32.90 GiB. Status RUNNING. [Details](TASK-005_training.md).

## mg4_cvc_acl_v4 step=600 elapsed=1.657h · 2026-12-17T07:47:11Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 5963.6 seconds. Training accuracy averaged 78.06%, validity 99.99% and update time 9.18 seconds. Peak policy allocation was 32.90 GiB. Status COMPLETED. [Details](TASK-005_training.md).

## Start mg4_cvc_acl_v4 clinical evaluation · 2026-12-17T07:47:21Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Audit mg4_cvc_acl_v4 training through step 600 · 2026-12-17T07:47:38Z

Across 153,600 training responses all 204 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3004 and +0.3299, a gap of 0.0295. These on-policy responses met all three original training checks at step 600. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Compare training claim mix for mg4 through step 600 · 2026-12-17T07:48:00Z

Across the first 600 matched updates of mg4_cvc_acl_v4, the frozen v4 rule rewarded 992/4,547 (21.82%) of contradicted present claims in archived v3 responses and 1,033/4,697 (21.99%) in the new responses. SkinCon contributed 515 of the 1,033 rewarded v4 errors, with 515/1,036 (49.71%) within its own stratum. [Details](TASK-005_drift.md).

## Verify mg4_cvc_acl_v4 clinical endpoints · 2026-12-17T08:01:12Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_clinical.md).

## Start development draws for q9_cvc_acl_v4 · 2026-12-17T08:01:25Z

Both cached development sets passed the 697-question, 1,071-view, 11,152-unique-draw preflight on eight ranks. We now draw 16 completions per question for q9_cvc_acl_v4. The verification pass uses the locked SFT reference for calibrated evidence and a separate copy of the 600-update adapter for direct answer drops. No test data enter the fit. The corresponding training and clinical summaries are already recorded. [Details](TASK-005_tts_dev.md).

## Pair first answers and diagnostic evidence for mg4_cvc_acl_v4 · 2026-12-17T08:01:37Z

The mg4_cvc_acl_v4 first answer audit measured Joint 102/395 and true present 150/699. 1/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-005_matched.md).

## Freeze the development vote for q9_cvc_acl_v4 · 2026-12-17T08:06:59Z

The q9_cvc_acl_v4 fit used only development responses, with all 11,152 candidate completions verified. Chosen eta 4.0, gamma_min 0.25 and gamma_flip 4.0. Development macro accuracy across domains and budgets 2, 4, 8 and 16 was 85.76% compared with 84.61% for majority. This score is in-sample. [Details](TASK-005_tts_dev.md).

## Start development draws for mg4_cvc_acl_v4 · 2026-12-17T08:07:08Z

Both cached development sets passed the 697-question, 1,071-view, 11,152-unique-draw preflight on eight ranks. We now draw 16 completions per question for mg4_cvc_acl_v4. The verification pass uses the locked SFT reference for calibrated evidence and a separate copy of the 600-update adapter for direct answer drops. No test data enter the fit. The corresponding training and clinical summaries are already recorded. [Details](TASK-005_tts_dev.md).

## Separate positive and absence-only Joint successes for mg4 · 2026-12-17T08:10:58Z

Of 102 Joint successes for mg4_cvc_acl_v4, 57 included a supported positive criterion. The remaining 45 cases cited only supported absences. Of those, 13 had at least one annotated positive criterion. Relative to v3 the count changes were +57 with positives and +45 with absences alone. Relative to Outcome they were +30 and -72 respectively. [Details](TASK-005_joint.md).

## PDF validator counted the TeX row-spacing setting · 2026-12-17T08:11:13Z

The PDF check counted the LaTeX row-spacing factor 1.08 among the 162 clinical values. The separate numeric validation therefore stopped with one extra decimal. Both models and all evaluation jobs remain unaffected. [Details](TASK-005_environment.md).

## Freeze the development vote for mg4_cvc_acl_v4 · 2026-12-17T08:12:49Z

The mg4_cvc_acl_v4 fit used only development responses, with all 11,152 candidate completions verified. Chosen eta 0.5, gamma_min 0.25 and gamma_flip 0.5. Development macro accuracy across domains and budgets 2, 4, 8 and 16 was 85.22% compared with 85.03% for majority. This score is in-sample. [Details](TASK-005_tts_dev.md).

## Start q9_cvc_acl_v4 vote evaluation · 2026-12-17T08:13:01Z

All eight evaluation ranks are launching for qwen3_5_9b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification. [Details](TASK-005_tts.md).

## Verify primary table, figures and both 2027 ledgers · 2026-12-17T08:13:19Z

Repaired the PDF check by parsing table rows alone. All 162 printed metric values now match the source in order. Both 2027 primary policies passed a separate replay of 50 new rows, 112 generation shards, 156,604 first responses across two styles and 790 diagnostic traces. The 578 earlier rows retained their exact bytes. [Details](TASK-005_clinical.md).

## Audit eight-card utilization through 2026-12-17T08:13Z · 2026-12-17T08:13:44Z

On all eight cards the latest time-weighted hour spans 61.79–69.23% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 61.79%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4510.18 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## Verify q9_cvc_acl_v4 vote endpoints · 2026-12-17T08:23:55Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_tts.md).

## Audit eight-card utilization through 2026-12-17T08:45Z · 2026-12-17T08:45:51Z

On all eight cards the latest time-weighted hour spans 70.14–73.34% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## Verify nested voting and test-time interventions for q9_cvc_acl_v4 · 2026-12-17T08:46:25Z

At N=16, q9_cvc_acl_v4 with CVC-TTS scored Derm7pt 75.19% vs 75.44% for CVC majority and 74.68% for Outcome majority. MedThinkVQA 44.86% vs 44.86% for CVC majority and 43.47% for Outcome majority. The two same-policy methods used the same 17,840 sampled traces. All paired changes below use 10,000 question bootstrap replicates. [Details](TASK-005_tts.md).

## Start mg4_cvc_acl_v4 vote evaluation · 2026-12-17T08:46:37Z

All eight evaluation ranks are launching for medgemma_4b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification. [Details](TASK-005_tts.md).

## Verify mg4_cvc_acl_v4 vote endpoints · 2026-12-17T08:55:40Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_tts.md).

## Verify nested voting and test-time interventions for mg4_cvc_acl_v4 · 2026-12-17T09:14:17Z

At N=16, mg4_cvc_acl_v4 with CVC-TTS scored Derm7pt 69.87% vs 69.62% for CVC majority and 69.62% for Outcome majority. MedThinkVQA 44.72% vs 44.58% for CVC majority and 44.31% for Outcome majority. The two same-policy methods used the same 17,840 sampled traces. All paired changes below use 10,000 question bootstrap replicates. [Details](TASK-005_tts.md).

## Archive both v4 curves and open the training-only domain gate · 2026-12-17T09:14:35Z

Both primary v4 runs have completed all 600 steps, first-answer evaluation, trace audits, development selection and test curves. The first 668 ledger rows are frozen at bd398cc5bc5468ac2dbfbcd7ce9d8d0ce0e19fb3b6db1749f0528486b5de900c. No 2028 or 2029 model has been started.

Stage A searches each sign over 193 nonnegative offsets and 48 temperatures on the v3 training receipts alone. Both family fits will be hashed before a separate audit reads v4 responses. Use the v4 fallback immediately if a required domain is infeasible. The held-out evaluations play no part in this calibration. [Domain decision](TASK-006_report.md).

## Reconcile vote shifts, ties and polarity shares · 2026-12-17T09:14:43Z

The audit of both frozen votes reproduces all twenty same-policy accuracy changes. A tie change requires the selected label to have shared first place in the count. A lower-count change selects a label behind at least one other label. The latter group includes changes from a multiway tie to a less frequent label. [Details](TASK-005_vote_shifts.md).

## Verify the four Fig. 2 scaling panels · 2026-12-17T09:14:46Z

Both models and both test tasks are in the local Fig. 2. The accuracy panels show all three methods for the same 1,115 questions at each budget. The lower strips use the paired change against Outcome majority with pointwise 95% intervals. Differences from majority on the same CVC draws are available separately in the voting report. [Details](TASK-005_tts.md).

## Measure primary compute and the cost of nested vote verification · 2026-12-17T09:15:00Z

The primary compute review covers 2 completed policies. The eight-card guarded jobs spanned 4.978 node-hours or 39.825 allocated GPU-hours. The time between those jobs was 151.12 s. The least covered card and stage had 100.000% measurement coverage. [Details](TASK-005_resources.md).

## Lock v4 and release the paired seed jobs · 2026-12-17T09:15:34Z

The mandatory training gate failed for q9/IU-Xray, mg4/Derm7pt. I locked v4 without further tuning. No v5 model, test evaluation or new Stage 1 run was launched. The 2028 and 2029 matched Qwen pairs are released for the pooled v4 comparison. [Calibration audit](TASK-006_v5_calibration.md). [Domain decision](TASK-006_report.md).

## Start q9_outcome_acl_v4_s2028 · 2026-12-17T09:15:53Z

The 70-hour guard registered q9_outcome_acl_v4_s2028 at 2026-12-17T09:15:51.045383+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2028. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## q9_outcome_acl_v4_s2028 step=3 elapsed=0.058h · 2026-12-17T09:19:37Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 209.9 seconds. Training accuracy averaged 82.29%, validity 100.00% and update time 8.14 seconds. Peak policy allocation was 41.43 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_outcome_acl_v4_s2028 step=200 elapsed=0.451h · 2026-12-17T09:43:08Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 1622.7 seconds. Training accuracy averaged 81.04%, validity 100.00% and update time 7.03 seconds. Peak policy allocation was 42.20 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit eight-card utilization through 2026-12-17T09:44Z · 2026-12-17T09:44:03Z

On all eight cards the latest time-weighted hour spans 73.11–77.06% utilization. The longest sampled interval continuously below 70% on any card was 323.89 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## q9_outcome_acl_v4_s2028 step=400 elapsed=0.845h · 2026-12-17T10:06:51Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 3042.9 seconds. Training accuracy averaged 82.32%, validity 100.00% and update time 6.99 seconds. Peak policy allocation was 42.20 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_outcome_acl_v4_s2028 step=600 elapsed=1.238h · 2026-12-17T10:30:31Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 4457.8 seconds. Training accuracy averaged 83.12%, validity 100.00% and update time 6.97 seconds. Peak policy allocation was 42.57 GiB. Status COMPLETED. [Details](TASK-005_training.md).

## Checkpoint reporter exited after publishing Outcome seed 2028 · 2026-12-17T10:33:51Z

The 600-step training guard completed with exit code 0. The checkpoint and the final state were already published in d894437. The separate local progress shell reported a parse error after its last push and the enclosing wrapper exited with 5, pausing the launch of the evaluation. [Details](TASK-005_environment.md).

## Resume the paired comparison from its completed adapter · 2026-12-17T10:33:57Z

The current on-disk progress script and all dependent runners pass bash syntax checks. The reporter had been edited during the run. Its earlier shell retained a stale file offset after executing the here-document. The guard has exit code zero and the published final checkpoint remains intact. Resuming directly at the 2028 first-answer evaluation without repeating training. Future edits to live runners will use atomic file replacement. [Details](TASK-005_environment.md).

## Start q9_outcome_acl_v4_s2028 clinical evaluation · 2026-12-17T10:34:11Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Verify q9_outcome_acl_v4_s2028 clinical endpoints · 2026-12-17T10:53:33Z

The Qwen3.5-9B Outcome-GRPO 600 seed=2028 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_clinical.md).

## Start q9_cvc_acl_v4_s2028 · 2026-12-17T10:53:49Z

The 70-hour guard registered q9_cvc_acl_v4_s2028 at 2026-12-17T10:53:47.396753+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2028. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## Pair first answers and diagnostic evidence for q9_outcome_acl_v4_s2028 · 2026-12-17T10:53:55Z

The q9_outcome_acl_v4_s2028 first answer audit measured Joint 156/395 and true present 207/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-005_matched.md).

## Confirm v4 and both removals after controller review · 2026-12-17T10:55:13Z

Reviewed [FEEDBACK/006](../FEEDBACK/006_confirm_v4_lock_3seed_and_ablations.md) at 7d0494a. The controller confirmed Branch 2 and explicitly authorized both matched 2027 Qwen removals immediately after the three paired streams. The domain gate, v4 coefficients, test-time weights and training endpoints remain frozen. We will report sensitivity and exact changes on the 48 malignant DDI V–VI cases for each seed. [Details](TASK-005_decision.md).

## Audit eight-card utilization through 2026-12-17T10:55Z · 2026-12-17T10:55:26Z

On all eight cards the latest time-weighted hour spans 68.07–70.29% utilization. The longest sampled interval continuously below 70% on any card was 538.40 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## q9_cvc_acl_v4_s2028 step=3 elapsed=0.067h · 2026-12-17T10:58:01Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 239.4 seconds. Training accuracy averaged 82.94%, validity 100.00% and update time 14.06 seconds. Peak policy allocation was 41.46 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4_s2028 step=172 elapsed=0.550h · 2026-12-17T11:26:58Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 172/600 updates. Elapsed time is 1978.3 seconds. Training accuracy averaged 80.39%, validity 100.00% and update time 10.18 seconds. Peak policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4_s2028 step=200 elapsed=0.630h · 2026-12-17T11:31:49Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2267.3 seconds. Training accuracy averaged 80.69%, validity 100.00% and update time 10.05 seconds. Peak policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit q9_cvc_acl_v4_s2028 training through step 200 · 2026-12-17T11:36:28Z

Across 51,200 training responses all 12 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3316 and +0.4073, a gap of 0.0757. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Audit eight-card utilization through 2026-12-17T11:57Z · 2026-12-17T11:57:53Z

On all eight cards the latest time-weighted hour spans 83.02–93.13% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## q9_cvc_acl_v4_s2028 step=384 elapsed=1.112h · 2026-12-17T12:00:45Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 384/600 updates. Elapsed time is 4002.8 seconds. Training accuracy averaged 81.70%, validity 100.00% and update time 9.67 seconds. Peak policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4_s2028 step=400 elapsed=1.160h · 2026-12-17T12:03:38Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4177.5 seconds. Training accuracy averaged 81.79%, validity 100.00% and update time 9.65 seconds. Peak policy allocation was 42.59 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit q9_cvc_acl_v4_s2028 training through step 400 · 2026-12-17T12:05:25Z

Across 102,400 training responses all 47 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3950 and +0.4200, a gap of 0.0250. These on-policy responses did not meet all three original training checks at step 400. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## q9_cvc_acl_v4_s2028 step=596 elapsed=1.643h · 2026-12-17T12:32:36Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 596/600 updates. Elapsed time is 5915.4 seconds. Training accuracy averaged 82.56%, validity 100.00% and update time 9.34 seconds. Peak policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4_s2028 step=600 elapsed=1.660h · 2026-12-17T12:33:45Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 5977.8 seconds. Training accuracy averaged 82.57%, validity 100.00% and update time 9.33 seconds. Peak policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-005_training.md).

## Start q9_cvc_acl_v4_s2028 clinical evaluation · 2026-12-17T12:33:57Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Audit q9_cvc_acl_v4_s2028 training through step 600 · 2026-12-17T12:34:10Z

Across 153,600 training responses all 70 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4365 and +0.4252, a gap of 0.0113. These on-policy responses did not meet all three original training checks at step 600. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Verify q9_cvc_acl_v4_s2028 clinical endpoints · 2026-12-17T12:47:01Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 seed=2028 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_clinical.md).

## Start q9_outcome_acl_v4_s2029 · 2026-12-17T12:47:17Z

The 70-hour guard registered q9_outcome_acl_v4_s2029 at 2026-12-17T12:47:15.111169+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2029. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## Pair first answers and diagnostic evidence for q9_cvc_acl_v4_s2028 · 2026-12-17T12:47:24Z

The q9_cvc_acl_v4_s2028 first answer audit measured Joint 213/395 and true present 71/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-005_matched.md).

## Flag the reversal in 2028 Derm7pt accuracy and recurring V–VI misses · 2026-12-17T12:49:46Z

The 2028 pair changes the interpretation of the 2027 diagnostic gain. Derm7pt balanced accuracy increased by 3.53 points for 2027 but fell by 2.66 for 2028. The increase in checklist specificity, decline in checklist F1 and decline in DDI V–VI malignant sensitivity have repeated in both pairs observed so far. The third pair is in progress. No aggregate claim is locked from these two streams. [Details](TASK-005_decision.md).

## q9_outcome_acl_v4_s2029 step=3 elapsed=0.061h · 2026-12-17T12:51:10Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 218.6 seconds. Training accuracy averaged 83.20%, validity 100.00% and update time 8.37 seconds. Peak policy allocation was 41.43 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit eight-card utilization through 2026-12-17T12:57Z · 2026-12-17T12:57:42Z

On all eight cards the latest time-weighted hour spans 80.14–83.01% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## q9_outcome_acl_v4_s2029 step=200 elapsed=0.452h · 2026-12-17T13:14:41Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 1628.2 seconds. Training accuracy averaged 81.10%, validity 99.99% and update time 7.02 seconds. Peak policy allocation was 42.57 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_outcome_acl_v4_s2029 step=400 elapsed=0.848h · 2026-12-17T13:38:26Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 3052.2 seconds. Training accuracy averaged 82.25%, validity 99.99% and update time 7.00 seconds. Peak policy allocation was 42.57 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit eight-card utilization through 2026-12-17T13:59Z · 2026-12-17T13:59:57Z

On all eight cards the latest time-weighted hour spans 88.09–91.37% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## q9_outcome_acl_v4_s2029 step=600 elapsed=1.238h · 2026-12-17T14:01:56Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 4457.2 seconds. Training accuracy averaged 83.08%, validity 100.00% and update time 6.96 seconds. Peak policy allocation was 42.57 GiB. Status COMPLETED. [Details](TASK-005_training.md).

## Start q9_outcome_acl_v4_s2029 clinical evaluation · 2026-12-17T14:02:06Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Verify q9_outcome_acl_v4_s2029 clinical endpoints · 2026-12-17T14:14:54Z

The Qwen3.5-9B Outcome-GRPO 600 seed=2029 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_clinical.md).

## Start q9_cvc_acl_v4_s2029 · 2026-12-17T14:15:10Z

The 70-hour guard registered q9_cvc_acl_v4_s2029 at 2026-12-17T14:15:08.597029+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2029. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## Pair first answers and diagnostic evidence for q9_outcome_acl_v4_s2029 · 2026-12-17T14:15:17Z

The q9_outcome_acl_v4_s2029 first answer audit measured Joint 155/395 and true present 200/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-005_matched.md).

## q9_cvc_acl_v4_s2029 step=3 elapsed=0.068h · 2026-12-17T14:19:31Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 244.3 seconds. Training accuracy averaged 83.46%, validity 100.00% and update time 14.94 seconds. Peak policy allocation was 41.46 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4_s2029 step=171 elapsed=0.551h · 2026-12-17T14:48:26Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 171/600 updates. Elapsed time is 1981.9 seconds. Training accuracy averaged 80.51%, validity 99.99% and update time 10.25 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4_s2029 step=200 elapsed=0.636h · 2026-12-17T14:53:33Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2288.7 seconds. Training accuracy averaged 80.87%, validity 99.99% and update time 10.14 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit eight-card utilization through 2026-12-17T14:59Z · 2026-12-17T14:58:59Z

On all eight cards the latest time-weighted hour spans 77.44–83.68% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## Audit q9_cvc_acl_v4_s2029 training through step 200 · 2026-12-17T14:59:16Z

Across 51,200 training responses all 22 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3310 and +0.4108, a gap of 0.0798. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## q9_cvc_acl_v4_s2029 step=385 elapsed=1.117h · 2026-12-17T15:22:24Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 385/600 updates. Elapsed time is 4019.8 seconds. Training accuracy averaged 81.74%, validity 99.99% and update time 9.68 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4_s2029 step=400 elapsed=1.162h · 2026-12-17T15:25:07Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4182.2 seconds. Training accuracy averaged 81.79%, validity 100.00% and update time 9.65 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit q9_cvc_acl_v4_s2029 training through step 400 · 2026-12-17T15:26:07Z

Across 102,400 training responses all 57 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3934 and +0.4225, a gap of 0.0291. These on-policy responses did not meet all three original training checks at step 400. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## q9_cvc_acl_v4_s2029 step=597 elapsed=1.643h · 2026-12-17T15:53:58Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 597/600 updates. Elapsed time is 5913.2 seconds. Training accuracy averaged 82.55%, validity 100.00% and update time 9.32 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_acl_v4_s2029 step=600 elapsed=1.657h · 2026-12-17T15:54:58Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 5966.8 seconds. Training accuracy averaged 82.54%, validity 100.00% and update time 9.31 seconds. Peak policy allocation was 42.23 GiB. Status COMPLETED. [Details](TASK-005_training.md).

## Start q9_cvc_acl_v4_s2029 clinical evaluation · 2026-12-17T15:55:09Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Audit q9_cvc_acl_v4_s2029 training through step 600 · 2026-12-17T15:55:25Z

Across 153,600 training responses all 95 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4349 and +0.4279, a gap of 0.0070. These on-policy responses did not meet all three original training checks at step 600. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Audit eight-card utilization through 2026-12-17T15:58Z · 2026-12-17T15:58:15Z

On all eight cards the latest time-weighted hour spans 82.13–86.78% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## Verify q9_cvc_acl_v4_s2029 clinical endpoints · 2026-12-17T16:08:12Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 seed=2029 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_clinical.md).

## Pair first answers and diagnostic evidence for q9_cvc_acl_v4_s2029 · 2026-12-17T16:08:33Z

The q9_cvc_acl_v4_s2029 first answer audit measured Joint 210/395 and true present 74/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-005_matched.md).

## Separate alignment totals in the seed credit appendix · 2026-12-17T16:11:06Z

All six first-answer replays and the paired seed resampling completed. An additional reporting assertion assumed every observed tag had aligned token credit. Checking the receipt counts before publishing the table. [Details](TASK-005_environment.md).

## Reconcile one unaligned training tag before publishing the seed appendix · 2026-12-17T16:11:24Z

The 2029 run logged 263,189 observed tags and 263,188 aligned receipt scores. The 2027 and 2028 totals agree exactly within each stream. The reporting check now applies the same observed ≥ aligned invariant as scripts/audit_v4_training.py and additionally verifies equality to the summed paid entries. Both counts are printed. No reward, prediction or calibration was changed. The original seed summary is reused. [Details](TASK-005_environment.md).

## Verify three paired 600-step Qwen comparisons · 2026-12-17T16:11:43Z

Across the three Qwen streams the mean Derm7pt balanced accuracy was 58.14 ± 0.82% under Outcome and 57.23 ± 3.07% under v4, a paired change of -0.91 ± 3.87 percentage points. The mean paired changes were -4.03 ± 0.69 points on checklist F1 and -0.07 ± 0.42 on SkinCon F1. All six policy runs shared the same SFT initialization and prompt order. [Details](TASK-005_three_seeds.md).

## Open the two v4 removals after freezing all three seed pairs · 2026-12-17T16:12:55Z

The three paired streams are frozen. Following explicit authorization in FEEDBACK/006, we are starting the two removals on the locked v4 method. Both use the matched prompts, seed 2027, 600 updates, the locked SFT adapter and editor, and the same pooled coefficients and repeat rule. [Details](TASK-005_decision.md).

## Start q9_cvc_nogate_acl_v4 · 2026-12-17T16:13:09Z

The 70-hour guard registered q9_cvc_nogate_acl_v4 at 2026-12-17T16:13:07.938740+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## q9_cvc_nogate_acl_v4 step=3 elapsed=0.067h · 2026-12-17T16:17:24Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 240.4 seconds. Training accuracy averaged 80.86%, validity 100.00% and update time 13.40 seconds. Peak policy allocation was 41.83 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Distinguish absence-only success from positive support across all three pairs · 2026-12-17T16:29:09Z

The mean 14.18-point increase in Joint consists of a gain of 18.48 points on absence-only evidence and a loss of 4.30 points on traces containing a true positive. This direction held in all three paired comparisons. Joint alone would overstate the recovery of positive visual evidence. [Details](TASK-005_three_seeds.md).

## q9_cvc_nogate_acl_v4 step=186 elapsed=0.548h · 2026-12-17T16:46:16Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 186/600 updates. Elapsed time is 1973.2 seconds. Training accuracy averaged 81.00%, validity 100.00% and update time 9.37 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_nogate_acl_v4 step=200 elapsed=0.591h · 2026-12-17T16:48:52Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2128.0 seconds. Training accuracy averaged 81.23%, validity 100.00% and update time 9.34 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit eight-card utilization through 2026-12-17T16:58Z · 2026-12-17T16:58:10Z

On all eight cards the latest time-weighted hour spans 75.95–78.70% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## q9_cvc_nogate_acl_v4 step=392 elapsed=1.073h · 2026-12-17T17:17:49Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 392/600 updates. Elapsed time is 3863.7 seconds. Training accuracy averaged 82.18%, validity 100.00% and update time 9.11 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_nogate_acl_v4 step=400 elapsed=1.101h · 2026-12-17T17:19:28Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 3964.2 seconds. Training accuracy averaged 82.20%, validity 100.00% and update time 9.11 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_nogate_acl_v4 step=598 elapsed=1.583h · 2026-12-17T17:48:23Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 598/600 updates. Elapsed time is 5697.7 seconds. Training accuracy averaged 82.91%, validity 100.00% and update time 8.94 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_nogate_acl_v4 step=600 elapsed=1.595h · 2026-12-17T17:49:15Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 5743.2 seconds. Training accuracy averaged 82.92%, validity 100.00% and update time 8.94 seconds. Peak policy allocation was 42.23 GiB. Status COMPLETED. [Details](TASK-005_training.md).

## Start q9_cvc_nogate_acl_v4 clinical evaluation · 2026-12-17T17:49:26Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Audit q9_cvc_nogate_acl_v4 training through step 600 · 2026-12-17T17:49:40Z

Across 153,600 training responses all 52 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4004 and +0.4293, a gap of 0.0289. These on-policy responses met all three original training checks at step 600. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Resume interrupted nogate evaluation after session restart · 2026-12-17T18:05:31Z

The new session found eight free 49,140 MiB boards and no surviving evaluator. Of 406 guard manifests only the clinical generation job still said RUNNING. Its prior manifest is saved locally. The v4 nogate adapter and state SHA-256 match the relay at step 600. The model, four ZeRO partitions and four RNG archives passed CRC checks. The 56 prediction files contained 50,462 distinct per-shard responses of 78,302 with the expected model revision. Resume the remaining 27,840 responses using the same inputs, styles and 70-hour guard. Check saved prefixes again after generation.

FEEDBACK/007 takes precedence. Finish nogate, run norisk, reconcile v4 and then start TASK-007 with seed 2027 only. The stopped v2 and filtered runs remain untouched. The 768 archived rows are unchanged. The gap in the two GPU logs across restart will be reported as unobserved. Qualitative review moves after TASK-007.

## Start q9_cvc_nogate_acl_v4 clinical evaluation · 2026-12-17T18:05:47Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Verify q9_cvc_nogate_acl_v4 clinical endpoints · 2026-12-17T18:13:02Z

The Qwen3.5-9B CVC w/o Faithfulness Gating and r_flip 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_clinical.md).

## Start q9_cvc_norisk_acl_v4 · 2026-12-17T18:13:18Z

The 70-hour guard registered q9_cvc_norisk_acl_v4 at 2026-12-17T18:13:15.303394+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## Confirm all saved prediction prefixes after restart · 2026-12-17T18:13:21Z

The guarded nogate evaluation finished successfully. All 50,462 rows present at restart are byte-identical across 56 shard prefixes. Exactly 27,840 additional responses were appended, all to SkinCon, for 78,302 overall. The original and resumed commands are identical. We preserved both local manifests and the per-file prefix hashes to audit the two intervals without charging for the restart gap. [Details](TASK-005_environment.md).

## Pair first answers and diagnostic evidence for q9_cvc_nogate_acl_v4 · 2026-12-17T18:13:29Z

The q9_cvc_nogate_acl_v4 first answer audit measured Joint 209/395 and true present 70/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-005_matched.md).

## Start q9_cvc_norisk_acl_v4 · 2026-12-17T18:22:50Z

The 70-hour guard registered q9_cvc_norisk_acl_v4 at 2026-12-17T18:22:48.939878+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-005_training.md).

## Preserve failed numerical replay before the first norisk snapshot · 2026-12-17T18:23:11Z

At update 2 the cross-device checks rejected the first attempt. The maximum paired score difference on rank 0 was 0.25. One rank had a mean token log-probability difference of 0.001097823. The outcome reference requires exact equality. No threshold or experimental parameter was changed. [Details](TASK-005_environment.md).

## q9_cvc_norisk_acl_v4 step=3 elapsed=0.087h · 2026-12-17T18:28:20Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 314.7 seconds. Training accuracy averaged 80.86%, validity 100.00% and update time 14.59 seconds. Peak policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Confirm exact norisk replay and measure live GPU utilization · 2026-12-17T18:48:59Z

The norisk retry passed the original replay checks on all four pairs. Both maximum reference error and paired verifier error were zero at update 2. An independent CPU check verified 256 adapter tensors, four optimizer partitions, four RNG archives and all four queues at step 3. Through step 116 all three comparators have identical prompt sequences, SFT weights, schedule and seed. The risk term alone is disabled. 29,696 of 29,696 training responses parsed successfully. [Details](TASK-005_environment.md).

## q9_cvc_norisk_acl_v4 step=171 elapsed=0.569h · 2026-12-17T18:57:12Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 171/600 updates. Elapsed time is 2047.2 seconds. Training accuracy averaged 80.45%, validity 100.00% and update time 10.21 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit q9_cvc_norisk_acl_v4 training through step 200 · 2026-12-17T19:02:34Z

Across 51,200 training responses all 19 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3247 and +0.4105, a gap of 0.0858. These on-policy responses did not meet all three original training checks at step 200. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## q9_cvc_norisk_acl_v4 step=200 elapsed=0.659h · 2026-12-17T19:02:38Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2371.0 seconds. Training accuracy averaged 80.76%, validity 100.00% and update time 10.09 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Reproduce the six locked training streams and verify split provenance · 2026-12-17T19:12:56Z

All 56,351 training prompts map to their original 47,688 source records with the same dataset and ordered image paths. The 697 development records match the sealed parent fold. We found no shared question IDs, case IDs or normalized image paths across these two folds. Patient-level independence remains unverified. [Details](TASK-005_environment.md).

## q9_cvc_norisk_acl_v4 step=384 elapsed=1.141h · 2026-12-17T19:31:36Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 384/600 updates. Elapsed time is 4108.7 seconds. Training accuracy averaged 81.66%, validity 99.99% and update time 9.70 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_norisk_acl_v4 step=400 elapsed=1.190h · 2026-12-17T19:34:35Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4284.5 seconds. Training accuracy averaged 81.75%, validity 99.99% and update time 9.68 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-005_training.md).

## Audit q9_cvc_norisk_acl_v4 training through step 400 · 2026-12-17T19:34:47Z

Across 102,400 training responses all 47 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3916 and +0.4209, a gap of 0.0293. These on-policy responses met all three original training checks at step 400. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Check development image identity against the evaluation inputs · 2026-12-17T19:44:25Z

The 697 development questions used to fit voting weights refer to 1,066 distinct images. None share a path, file digest or decoded pixel digest with the 23,863 evaluation inputs screened. Of 780 candidate image pairs, 26 met the geometric support rule. This separate development check used no held-out answer labels. No model, threshold, voting weight or evaluation row was changed in this retrospective audit. The original split alone does not justify an unqualified leakage-free claim. [Details](TASK-005_environment.md).

## Lock development exclusions and check prior model and voting choices · 2026-12-17T19:53:57Z

After the additional input screen, both supervised starting points remain at update 2,643. Pilot A and the false-negative cost of 0.5 also survive. The Qwen vote stays fixed. On MedGemma, at least two settings tie on the retained development data and the original tie rule now prefers zero flip weight. Only this voting choice changes. No held-out labels or clinical outcomes entered these calculations. [Details](TASK-005_development_screen.md).

## Check both fixed development voting rules on identical saved draws · 2026-12-17T19:55:31Z

The two development selections were registered in [d20767b](https://github.com/yuhos16/CausalDDx-Ops/commit/d20767b) before this replay. The Qwen decisions agree at all five budgets. With 16 MedGemma draws, one Derm7pt decision switched between two incorrect diagnoses and one MedThinkVQA answer changed from incorrect to correct. The latter gives a gain of 1/720, or 0.14 percentage points. With eight draws MedThinkVQA instead lost one correct answer. [Details](TASK-005_development_screen.md).

## q9_cvc_norisk_acl_v4 step=588 elapsed=1.671h · 2026-12-17T20:03:24Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 588/600 updates. Elapsed time is 6017.2 seconds. Training accuracy averaged 82.38%, validity 99.99% and update time 9.48 seconds. Peak policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-005_training.md).

## q9_cvc_norisk_acl_v4 step=600 elapsed=1.709h · 2026-12-17T20:05:45Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 6152.2 seconds. Training accuracy averaged 82.47%, validity 99.99% and update time 9.46 seconds. Peak policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-005_training.md).

## Start q9_cvc_norisk_acl_v4 clinical evaluation · 2026-12-17T20:06:00Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-005_clinical.md).

## Audit q9_cvc_norisk_acl_v4 training through step 600 · 2026-12-17T20:06:14Z

Across 153,600 training responses all 75 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4315 and +0.4248, a gap of 0.0067. These on-policy responses did not meet all three original training checks at step 600. The training-fold v3 fit remains frozen. [Details](TASK-005_on_policy.md).

## Verify every retained v4 training snapshot and archive the digests · 2026-12-17T20:07:30Z

All eight v4 training runs have complete local states at updates 3, 200, 400 and 600, with additional time-based snapshots. We reopened 50 snapshots containing 818 files and 56,170,366,363 bytes. All 200 optimizer partitions, 200 RNG archives and 168 pending rank queues passed inspection. [Details](TASK-005_environment.md).

## Verify q9_cvc_norisk_acl_v4 clinical endpoints · 2026-12-17T20:19:11Z

The Qwen3.5-9B CVC w/o Clinical Risk Penalty 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-005_clinical.md).

## Pair first answers and diagnostic evidence for q9_cvc_norisk_acl_v4 · 2026-12-17T20:19:35Z

The q9_cvc_norisk_acl_v4 first answer audit measured Joint 211/395 and true present 65/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-005_matched.md).

## Audit eight-card utilization through 2026-12-17T20:19Z · 2026-12-17T20:20:08Z

On all eight cards the latest time-weighted hour spans 82.29–86.01% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 59.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-005_gpu.md).

## Reconcile both matched component removals on 27 endpoints · 2026-12-17T20:20:36Z

Removing the gate and flip reward together changed Derm7pt balanced accuracy by -3.97 points. Removing the risk penalty changed it by +1.04 points. In the same order, checklist F1 changed by -1.54 and -1.24 points, and DDI V–VI malignant recall changed by +4.17 and +2.08 points. [Details](TASK-005_ablations.md).

## Measure final compute and the cost of nested vote verification · 2026-12-17T20:20:45Z

The final compute review covers 8 completed policies. The eight-card guarded jobs spanned 15.567 node-hours or 124.534 allocated GPU-hours. The time between those jobs was 1929.76 s. The least covered card and stage had 100.000% measurement coverage. [Details](TASK-005_resources.md).

## Three paired Qwen runs increase specificity by 3.81 pp and reduce positive F1 by 4.03 pp · 2026-12-17T20:21:10Z

Across three matched Qwen comparisons, v4 improved checklist specificity by 3.81 percentage points and MedThinkVQA accuracy by 1.62 points. Positive checklist F1 fell by 4.03 points. The Derm7pt balanced accuracy gain on seed 2027 reversed in 2028 and 2029. Mean DDI V–VI malignant recall fell by 9.72 points. These results support a narrower claim about negative findings and expose a cost to positive detection. [Details](TASK-005_final_tables.md).

## Audit annotated negatives and failure patterns from saved v4 answers · 2026-12-18T00:22:34Z

Among 2,066 annotated negative checklist entries, v4 corrected 234 explicit false positives from Occlusion and made 0 switches in the reverse direction. Outcome was already correct in 146 of the recoveries. On 699 positive entries v4 lost 175 correct answers relative to Occlusion and gained 0. [Aggregate analysis](TASK-005_qualitative_cases.md).
