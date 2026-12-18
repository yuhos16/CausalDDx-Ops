# TASK-007 · Domain-specific calibration with a pooled fallback

## Start · 2026-12-17T20:21:21Z

FEEDBACK/007 authorizes two 600-update runs at seed 2027. The archive contains 818 rows with SHA-256 b09dfa98b861bffeb80004b12a69642d29f2cc5739aeced0efff655f80e3ef7e. TASK-006 retains its failed all-domains decision. TASK-005 retains its three paired seeds. No further seeds are scheduled.

### Plan fixed before v5 training

Reproduce eligibility on the original v3 training receipts with the original grid and all three views. A cell with no strict solution uses that model's pooled training fit. The pooled certificate applies to its source population. The target domain may still fail the local inequalities. Replay v4 training receipts for diagnostics only. Keep SFT, editor, training split, prompt order, reward coefficients, checkpoint schedule and clinical evaluation fixed. Log rejected cells, include the failure denominators and report parse failures separately. Never use clinical test predictions to adjust any fitted rule, training setting or checkpoint.

The [input-only split audit](TASK-005_development_screen.md) removed 124 development cases from selection. Mask SHA-256 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be. Use the retained 181 Derm7pt, 301 SkinCon and 91 IU-Xray cases for any new voting decision. Validation monitoring uses those SkinCon and Derm7pt rows. The saved supervised candidate pairs, the CVC pilot and the risk cost give the same choices after the additional exclusions. This does not certify patient independence.

At updates 0, 3, 200, 400 and 600 compare the saved validation decisions on those fixed masks. Pair 10,000 case draws at the terminal step for positive F1, negative specificity and accuracy against the initial greedy decisions, Outcome, v3 and v4, plus VALOR and occlusion for Qwen. Keep each seven-question checklist together. Report step 0 disagreement explicitly. The preflight on prior training runs found some disagreements even with the same initialized adapter. For follow-up removals compare against the full v5 run and Outcome. No adjustment to the training schedule follows from these descriptive checks.

For Qwen and MedGemma report all first-answer endpoints, explicit evidence measures, DDI strata and 10,000 paired resamples. The extra compute requested in FEEDBACK/007 requires strict Qwen improvements over v4 in each of checklist positive F1, true-positive coverage and joint diagnoses with true-positive evidence, plus Derm7pt balanced accuracy at least 0.605 and DDI V–VI malignant sensitivity at least 0.52. Compare unrounded estimates on identical units. This condition allocates follow-up work only. Both 600-step endpoints must be reported regardless. The shared benchmarks have been inspected across historical studies. Version comparisons are exploratory. TTS settings, if requested by this rule, will use only development data.

## Pin six eligible fits and two pooled fallbacks · 2026-12-17T20:22:39Z

The strict grid reproduced all six eligible sources and both zero-pair cells. Qwen uses its pooled training fit for IU-Xray. MedGemma uses its pooled fit for Derm7pt. Both use the pooled fit for Derm1M and unseen domains. We selected parameters exclusively on the archived v3 training labels. The v4 replay below did not change them. [Details](TASK-007_calibration.md).

## Start q9_cvc_acl_v5 · 2026-12-17T20:22:58Z

The 70-hour guard registered q9_cvc_acl_v5 at 2026-12-17T20:22:56.138616+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-007_training.md).

## q9_cvc_acl_v5 step=3 elapsed=0.067h · 2026-12-17T20:27:22Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 240.3 seconds. Training accuracy averaged 81.12%, validity 100.00% and update time 14.94 seconds. Peak policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-007_training.md).

## Count omissions and contradictions among the same labelled training findings · 2026-12-17T20:37:16Z

The v4 training receipts show how often a correct positive finding entered the process reward. For cases with exactly one positive annotation, we found a supported aligned mention in 227 of 3,968 Qwen diagnosis responses and 370 of 3,968 MedGemma responses. The local process reward cannot directly reward a finding with no aligned mention. The numbers of generated responses do not represent numbers of patients. [Details](TASK-007_training_mentions.md).

## q9_cvc_acl_v5 step=173 elapsed=0.550h · 2026-12-17T20:56:20Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 173/600 updates. Elapsed time is 1979.3 seconds. Training accuracy averaged 80.46%, validity 100.00% and update time 10.14 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-007_training.md).

## q9_cvc_acl_v5 step=200 elapsed=0.628h · 2026-12-17T21:00:59Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2260.3 seconds. Training accuracy averaged 80.74%, validity 100.00% and update time 10.02 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-007_training.md).

## Audit q9_cvc_acl_v5 training through step 200 · 2026-12-17T21:01:20Z

Across 51,200 training responses all 23 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3261 and +0.4426, a gap of 0.1166. At step 200 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-007_on_policy.md).

## q9_cvc_acl_v5 step=386 elapsed=1.109h · 2026-12-17T21:29:53Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 386/600 updates. Elapsed time is 3991.9 seconds. Training accuracy averaged 81.63%, validity 99.99% and update time 9.60 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-007_training.md).

## q9_cvc_acl_v5 step=400 elapsed=1.152h · 2026-12-17T21:32:26Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4146.9 seconds. Training accuracy averaged 81.68%, validity 99.99% and update time 9.58 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-007_training.md).

## Audit q9_cvc_acl_v5 training through step 400 · 2026-12-17T21:32:49Z

Across 102,400 training responses all 46 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.3846 and +0.4572, a gap of 0.0726. At step 400 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-007_on_policy.md).

## q9_cvc_acl_v5 step=593 elapsed=1.634h · 2026-12-17T22:01:27Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 593/600 updates. Elapsed time is 5883.8 seconds. Training accuracy averaged 82.40%, validity 99.99% and update time 9.34 seconds. Peak policy allocation was 42.60 GiB. Status RUNNING. [Details](TASK-007_training.md).

## q9_cvc_acl_v5 step=600 elapsed=1.660h · 2026-12-17T22:03:06Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 5975.2 seconds. Training accuracy averaged 82.45%, validity 99.99% and update time 9.33 seconds. Peak policy allocation was 42.60 GiB. Status COMPLETED. [Details](TASK-007_training.md).

## Start q9_cvc_acl_v5 clinical evaluation · 2026-12-17T22:03:20Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-007_clinical.md).

## Audit q9_cvc_acl_v5 training through step 600 · 2026-12-17T22:03:57Z

Across 153,600 training responses all 73 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.4202 and +0.4616, a gap of 0.0414. At step 600 the pooled paid view met the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-007_on_policy.md).

## Qwen3.5-9B intervention targets in matched training groups · 2026-12-17T22:12:09Z

On Qwen3.5-9B, 388 of 496 v5 diagnosis groups with exactly one positive criterion yielded no supported mention of that criterion across eight responses. The answer-flip check targeted the positive in 47/220 correct responses that mentioned it, compared with 9/204 for v4. Across repeated exposures, 13 of 76 training cases had at least one such v5 intervention. [Details](TASK-007_intervention_targets.md).

## Verify q9_cvc_acl_v5 clinical endpoints · 2026-12-17T22:16:23Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-007_clinical.md).

## Pair first answers and diagnostic evidence for q9_cvc_acl_v5 · 2026-12-17T22:17:27Z

The q9_cvc_acl_v5 first answer audit measured Joint 209/395 and true present 68/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-007_matched.md).

## Start mg4_cvc_acl_v5 · 2026-12-17T22:17:48Z

The 70-hour guard registered mg4_cvc_acl_v5 at 2026-12-17T22:17:45.958754+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-007_training.md).

## mg4_cvc_acl_v5 step=3 elapsed=0.104h · 2026-12-17T22:24:37Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 375.0 seconds. Training accuracy averaged 78.78%, validity 100.00% and update time 14.85 seconds. Peak policy allocation was 29.43 GiB. Status RUNNING. [Details](TASK-007_training.md).

## Verify 25 Qwen rows and document the screened denominator · 2026-12-17T22:29:54Z

Independent review reproduced the first 25 TASK-007 rows from 56 Qwen output shards. All 818 previous rows remain byte-identical. The report now defines the averaging units for F1. If voting is authorized, the renderer checks and prints the screened development count from the frozen mask and both fit records. [Details](TASK-007_reconciliation.md).

## mg4_cvc_acl_v5 step=178 elapsed=0.589h · 2026-12-17T22:53:40Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 178/600 updates. Elapsed time is 2121.1 seconds. Training accuracy averaged 75.77%, validity 99.99% and update time 9.81 seconds. Peak policy allocation was 33.62 GiB. Status RUNNING. [Details](TASK-007_training.md).

## mg4_cvc_acl_v5 step=200 elapsed=0.658h · 2026-12-17T22:57:50Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2369.9 seconds. Training accuracy averaged 75.92%, validity 99.99% and update time 9.77 seconds. Peak policy allocation was 33.62 GiB. Status RUNNING. [Details](TASK-007_training.md).

## Audit mg4_cvc_acl_v5 training through step 200 · 2026-12-17T22:58:14Z

Across 51,200 training responses all 189 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2064 and +0.2340, a gap of 0.0276. At step 200 the pooled paid view met the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-007_on_policy.md).

## mg4_cvc_acl_v5 step=390 elapsed=1.143h · 2026-12-17T23:26:54Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 390/600 updates. Elapsed time is 4114.2 seconds. Training accuracy averaged 77.27%, validity 100.00% and update time 9.37 seconds. Peak policy allocation was 33.62 GiB. Status RUNNING. [Details](TASK-007_training.md).

## mg4_cvc_acl_v5 step=400 elapsed=1.178h · 2026-12-17T23:29:01Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4242.5 seconds. Training accuracy averaged 77.32%, validity 100.00% and update time 9.35 seconds. Peak policy allocation was 33.62 GiB. Status RUNNING. [Details](TASK-007_training.md).

## Audit mg4_cvc_acl_v5 training through step 400 · 2026-12-17T23:29:27Z

Across 102,400 training responses all 255 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2573 and +0.2574, a gap of 0.0001. At step 400 the pooled paid view met the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-007_on_policy.md).

## mg4_cvc_acl_v5 step=597 elapsed=1.663h · 2026-12-17T23:58:05Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 597/600 updates. Elapsed time is 5986.7 seconds. Training accuracy averaged 78.20%, validity 100.00% and update time 9.12 seconds. Peak policy allocation was 33.62 GiB. Status RUNNING. [Details](TASK-007_training.md).

## mg4_cvc_acl_v5 step=600 elapsed=1.681h · 2026-12-17T23:59:18Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 6052.8 seconds. Training accuracy averaged 78.21%, validity 100.00% and update time 9.11 seconds. Peak policy allocation was 33.62 GiB. Status COMPLETED. [Details](TASK-007_training.md).

## Start mg4_cvc_acl_v5 clinical evaluation · 2026-12-17T23:59:30Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-007_clinical.md).

## Audit mg4_cvc_acl_v5 training through step 600 · 2026-12-18T00:00:13Z

Across 153,600 training responses all 298 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2873 and +0.2659, a gap of 0.0214. At step 600 the pooled paid view met the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-007_on_policy.md).

## MedGemma-4B intervention targets in matched training groups · 2026-12-18T00:01:31Z

On MedGemma-4B, 381 of 496 v5 diagnosis groups with exactly one positive criterion yielded no supported mention of that criterion across eight responses. The answer-flip check targeted the positive in 73/321 correct responses that mentioned it, compared with 54/303 for v4. Across repeated exposures, 2 of 76 training cases had at least one such v5 intervention. [Details](TASK-007_intervention_targets.md).

## Recover the MedGemma evaluation worker after a local port collision · 2026-12-18T00:03:20Z

The first MedGemma worker for rank 1 exited during vLLM initialization at 00:00:17 UTC on December 18. It had created no prediction shard. The other seven workers continued. The separate 70-hour guard d7_mg4_v5_rank1_retry restarted only rank 1 on the original device at 2026-12-18T00:02:15.215564+00:00. Its distributed initialization proceeded on a new local port. The adapter, question assignment, prompt styles and decoding settings are unchanged. [Details](TASK-007_reconciliation.md).

## Archive the partial launcher and verify all 56 MedGemma prediction files · 2026-12-18T00:16:15Z

All seven unaffected ranks finished normally. The original launcher recorded exit codes [0, 1, 0, 0, 0, 0, 0, 0]. The replacement worker completed 9,790 answers on rank 1. The eight ranks cover 78,302 unique question and style pairs. Each of the seven panels contains exactly one raw and one structured answer per expected input. [Details](TASK-007_reconciliation.md).

## Recheck the completed mg4_cvc_acl_v5 prediction shards · 2026-12-18T00:16:33Z

The original eight-rank invocation now checks all existing outputs. All seven panels passed the independent complete-shard check before this invocation. The comparison after this pass will require exact byte equality for all 112 archived prediction and metadata digests. [Details](TASK-007_clinical.md).

## Verify mg4_cvc_acl_v5 clinical endpoints · 2026-12-18T00:16:43Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-007_clinical.md).

## Pair first answers and diagnostic evidence for mg4_cvc_acl_v5 · 2026-12-18T00:17:19Z

The mg4_cvc_acl_v5 first answer audit measured Joint 151/395 and true present 112/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-007_matched.md).

## Check the five registered Qwen conditions after both backbones · 2026-12-18T00:17:29Z

The prespecified follow-up condition failed. Conditions missed on Qwen include Checklist positive F1, True positive criteria, Joint with a true positive, Derm7pt BAcc. Stop GPU launches after both fixed policies. Publish the audits and await further controller guidance. MedGemma improved 3/3 SkinCon recovery measures and held or improved 1/4 diagnosis, melanoma, DDI and positive Joint measures relative to v4. [Details](TASK-007_decision.md).

## Measure full-node compute over the authorized v5 jobs · 2026-12-18T00:20:03Z

The 2 trained policies used 3.847 node-hours, equivalent to 30.777 allocated GPU-hours on eight cards. Time between the measured jobs was 168.89 seconds. The least covered card and stage had 100.000% measurement coverage. [Details](TASK-007_resources.md).

## Audit eight-card utilization through 2026-12-18T00:17Z · 2026-12-18T00:20:11Z

On all eight cards the latest time-weighted hour spans 62.00–71.69% utilization. The longest sampled interval continuously below 70% on any card was 318.32 s. The lowest complete rolling hour since v5 monitoring began was 61.98%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5795.19 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-007_gpu.md).

## Verify 50 new rows after Qwen missed the workload condition · 2026-12-18T00:20:31Z

Qwen missed the registered workload condition (1/5 criteria). From v4 to v5, checklist positive F1 changed from 57.75% to 54.82% (-2.93 pp), true positives from 70 to 68 of 699 and joint diagnoses with positive support from 31 to 27 of 395. Derm7pt balanced accuracy was 56.14%. On DDI V–VI the model correctly identified 27 of 48 malignant lesions (56.25%). GPU launches stopped after both endpoints. Voting and component removals were conditional and were skipped. Awaiting the next controller audit. [Details](TASK-007_final_tables.md).

## Pair direct checklist answers with free diagnoses on the same training findings · 2026-12-18T00:33:14Z

Of 571 annotated positives with both prompt types, Qwen v5 never cited the correct sign for 140 during diagnosis training. It explicitly cited the wrong sign for 109 of these, and 31 had no aligned mention. The corresponding MedGemma v5 counts were 198, 172 and 26. In the 76 cases with one annotated positive, mean local credit on truthful positive mentions remained negative in free diagnoses on both models. [Training-only comparison](TASK-007_prompt_pairs.md). The registered follow-up condition remains unmet and the GPU pause is unchanged.
