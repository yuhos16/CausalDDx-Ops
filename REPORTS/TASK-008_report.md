# TASK-008 · Training-only midpoint correction and smooth CVC calibration

## Controller audit 9 received · 2026-12-18T02:58:25Z

Begin the frozen reference pass on seed 2027. The first 868 leaderboard rows have SHA-256 fe1d2cb6c91c6eedaefd8e47d7b35bdc6933ece7cb532fc9932072eeb6d014c1. Preserve both locked editors, step-2643 supervised adapters and the 600-update training schedule. The prior v5 decision and its waiting flag remain a historical record. FEEDBACK/008 authorizes this separate study.

### Pretraining checks

Compute a per-head midpoint of class medians on all 341 Derm7pt training cases and seven criteria, 1,968 SkinCon training cases and 38 seen concepts, and explicitly labelled IU-Xray observations. Only one of the 13 IU-Xray findings has at least ten positives and ten negatives. Other IU-Xray findings, unknown concepts and all other datasets have zero offsets. Exclude the ten withheld SkinCon concepts entirely. Average the two centered SFT scores and take the smaller of signed support and the signed frozen FiLM shift. This is an empirical correction. Its interpretation as a likelihood ratio is a hypothesis.

Use the exact v3 occurrence counts for labelled training case, concept and sign triples in these domains. Preserve the three views of the strict solver, including first mentions and the fixed −0.5 repeat penalty. Search 129 margins and 21 temperatures per polarity with 1.0 as the minimum temperature. Also report an unweighted paired-polarity check on the full labelled training inventory. A rejected local fit can only use a strictly eligible pooled fit. Compare v4, v5 and v6 on identical units. Check the two backbones separately, including the 76 single-positive cases, the direction of the Derm7pt true positive change and the positive error cap before considering any RL launch. Do not adjust thresholds in response to these results.

### Conditional workload

Only eligible backbones may train. Qwen goes first if eligible. A full 600-step evaluation is mandatory for every launched primary run. Qwen follow-up requires Derm7pt BAcc ≥61.5%, checklist positive F1 ≥60.0% with specificity ≥91.5%, SkinCon positive F1 ≥62.8%, DDI BAcc ≥64.8%, DDI V–VI malignant sensitivity ≥54.0%, MedThinkVQA accuracy ≥44.5% and under 1% unparsed. These conditions allocate work only. No test result may select a fit, reward setting, adapter, decision threshold, training length or vote rule. Retain the screened 573 development decisions for monitoring and any conditional voting fit. No new seeds.

## Score the 78,012 labelled training queries on q9 · 2026-12-18T03:03:28Z

Started d7_v6_reference_q9 at 2026-12-18T03:02:21.431084+00:00 under the 70-hour guard. Eight local ranks share 2,387 Derm7pt, 74,784 SkinCon and 841 IU-Xray training queries. Each record includes two SFT scores and three base-model scores, one original and two edits. Batches hold at most 12,288 padded binary prompt tokens and 48 queries. Each worker seals chunks of up to 1,024 queries. Restart checks bind the rank, training bank, annotations, adapter, editor, implementation and score checksum. GPU sampling runs at 1 s and 10 s intervals.

- Collector SHA-256 87f9ce84bc61e940f1574a4606bc9b1b7c7b741200e75f4b88fe5a33ef0d6451
- Frozen SFT SHA-256 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd
- Frozen FiLM SHA-256 c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2

## q9 Derm7pt training constraints · 2026-12-18T03:09:41Z

The Derm7pt search has 8,071 strict pairs with 40 distinct positive settings. Of these, 0 pay a strictly positive average on truthful positive mentions from the 76 single-positive training cases. The maximum mean across strict pairs is -0.0152 on mentions and -0.3202 on the complete 76-case inventory. This is a preliminary training result. The full three-domain analysis is pending. [Details](TASK-008_calibration.md).

## Distinguish raw reward from the positive normalized Qwen process term · 2026-12-18T03:19:01Z

The preceding infeasibility result concerns mean **raw reward**. The specific −0.039 in FEEDBACK/008 is the **normalized local process contribution** on free diagnosis, which differs from raw reward. Replaying the historical v5 payments gives −0.038787 exactly as in [TASK-007](TASK-007_prompt_pairs.md). The frozen v6 rule on the v3 training stream gives a strictly positive lower bound of +0.03408 in free diagnosis, and +0.00691 across both prompt types. The direct checklist component alone is still negative on v3. No parameter or threshold changed. [Details](TASK-008_calibration.md).

## Score the 78,012 labelled training queries on mg4 · 2026-12-18T03:29:04Z

Started d7_v6_reference_mg4 at 2026-12-18T03:28:55.688631+00:00 under the 70-hour guard. Eight local ranks share 2,387 Derm7pt, 74,784 SkinCon and 841 IU-Xray training queries. Each record includes two SFT scores and three base-model scores, one original and two edits. Batches hold at most 12,288 padded binary prompt tokens and 48 queries. Each worker seals chunks of up to 1,024 queries. Restart checks bind the rank, training bank, annotations, adapter, editor, implementation and score checksum. GPU sampling runs at 1 s and 10 s intervals.

- Collector SHA-256 87f9ce84bc61e940f1574a4606bc9b1b7c7b741200e75f4b88fe5a33ef0d6451
- Frozen SFT SHA-256 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535
- Frozen FiLM SHA-256 ca5228bff651d9756b12a8d3e51f7e6471067464175916f7fcf6cc386d5391da

## Verify the frozen q9 training calibration · 2026-12-18T03:30:23Z

The qwen3_5_9b training replay met the TASK-008 domain test. It is **eligible for matched RL**. On identical training claim frequencies Derm7pt true-positive reward moves from +0.05735 under v4 to +0.34559 under v6. The fraction of contradicted positive claims rewarded is 24.64%. In free diagnosis the mean normalized process contribution to truthful mentions in the single-positive subgroup is bounded by +0.03408 to +0.03507. Their raw reward with both prompt types pooled is -0.02964. Scoring the annotated positive once for each of the 76 cases gives raw reward -0.49019. [Details](TASK-008_calibration.md).

## Apply feedback 009 and queue the independent verifier and control studies · 2026-12-18T03:42:43Z

The controller has deferred all automatic v6 voting and ablations pending audit 10, regardless of the descriptive workload rule. Finish the per-backbone verification gates and the complete matched endpoints for each eligible policy. Use only seed 2027. There will be no v7 tuning. The initial 868 ledger rows remain unchanged.

TASK-009 is now queued. It covers the paired present and absent verifier benchmark, the two missing MedGemma controls, and a spatial audit of the locked editors. Evaluate the prespecified comparisons in either direction. Keep the input data, checkpoints and rendered graphics on the server. When the queue is empty, release the GPUs and check both repositories every 10–15 minutes within the remaining session.

## Verify the frozen mg4 training calibration · 2026-12-18T03:50:57Z

**No eligible pooled calibration.** For Derm7pt, SkinCon, global, neither a local nor a pooled pair is available. Each v6 row for these sources shows the uncalibrated transform tanh(m) at the origin of the specified grid. That transform is for diagnosis only, including in the credit table. No coefficients are stored for those sources. No policy launch is authorized. The counts of feasible grid points and the margin AUC remain directly interpretable. [Details](TASK-008_calibration.md).

## Start q9_cvc_acl_v6 · 2026-12-18T03:51:13Z

The 70-hour guard registered q9_cvc_acl_v6 at 2026-12-18T03:51:11.730563+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. [Details](TASK-008_training.md).

## q9_cvc_acl_v6 step=3 elapsed=0.090h · 2026-12-18T03:56:56Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 322.4 seconds. Training accuracy averaged 80.86%, validity 100.00% and update time 14.90 seconds. Peak policy allocation was 41.83 GiB. Status RUNNING. [Details](TASK-008_training.md).

## Identify the binding eligibility constraints on each backbone · 2026-12-18T03:58:25Z

The MedGemma rejection occurs even before the balance check. Under both error controls, the best attainable mean in the worst of the three training views is −0.09321 for true Derm7pt presence, −0.00921 for true SkinCon absence and −0.09767 for pooled presence. All three fall short of the required +0.20. The pooled fallback therefore has no valid pair. Only Qwen qualifies for policy training. Both sets of frozen margins remain available for the independent verification benchmark. [Details](TASK-008_calibration.md).

## Audit eight-card utilization through 2026-12-18T04:23Z · 2026-12-18T04:23:44Z

On all eight cards the latest time-weighted hour spans 77.03–84.63% utilization. The longest sampled interval continuously below 70% on any card was 331.22 s. The lowest complete rolling hour since v6 monitoring began was 77.03%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-008_gpu.md).

## q9_cvc_acl_v6 step=169 elapsed=0.572h · 2026-12-18T04:25:54Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 169/600 updates. Elapsed time is 2057.9 seconds. Training accuracy averaged 80.34%, validity 100.00% and update time 10.35 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-008_training.md).

## q9_cvc_acl_v6 step=200 elapsed=0.665h · 2026-12-18T04:31:31Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2394.2 seconds. Training accuracy averaged 80.70%, validity 100.00% and update time 10.28 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-008_training.md).

## Audit q9_cvc_acl_v6 training through step 200 · 2026-12-18T04:31:59Z

Across 51,200 training responses all 26 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.1285 and +0.3707, a gap of 0.2423. At step 200 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-008_on_policy.md).

## Cross-score the first 200 updates on matched training prompts · 2026-12-18T04:36:57Z

Across the first 200 updates the number of rewarded correct present mentions per 1,000 Derm7pt training responses changed by +66.64 from v4 to v6. Rewarded false present mentions changed by +20.94. On SkinCon the corresponding changes were -73.33 and -1.56. Repeated mentions incur −0.5 under both rules. These observations do not change the registered training or evaluation plan. [Details](TASK-008_reward_drift.md).

## q9_cvc_acl_v6 step=376 elapsed=1.146h · 2026-12-18T05:00:20Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 376/600 updates. Elapsed time is 4125.4 seconds. Training accuracy averaged 81.45%, validity 99.99377% (6 invalid of 96,256) and update time 9.99 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-008_training.md).

## q9_cvc_acl_v6 step=400 elapsed=1.217h · 2026-12-18T05:04:39Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 4381.9 seconds. Training accuracy averaged 81.60%, validity 99.99414% (6 invalid of 102,400) and update time 9.96 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-008_training.md).

## Audit q9_cvc_acl_v6 training through step 400 · 2026-12-18T05:05:06Z

Across 102,400 training responses all 99 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2069 and +0.3850, a gap of 0.1781. At step 400 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-008_on_policy.md).

## Cross-score the first 400 updates on matched training prompts · 2026-12-18T05:05:53Z

Across the first 400 updates the number of rewarded correct present mentions per 1,000 Derm7pt training responses changed by +77.19 from v4 to v6. Rewarded false present mentions changed by +29.38. On SkinCon the corresponding changes were -72.24 and -6.25. Repeated mentions incur −0.5 under both rules. These observations do not change the registered training or evaluation plan. [Details](TASK-008_reward_drift.md).

## Locate rewarded false claims across Derm7pt cases through step 400 · 2026-12-18T05:10:23Z

In 12,800 free diagnosis replies through update 400, v6 rewarded 694 false positive mentions across 35 of 341 Derm7pt training cases. The 11 cases with the most such payments accounted for at least half. The blue-whitish veil criterion accounted for 536/694 (77.23%). A correct diagnostic answer accompanied 607 of these 694 rewards for inaccurate evidence. On the 76 cases with one positive criterion, 170 rewarded false mentions occurred in 8 cases. At least half came from 2 cases. [Details](TASK-008_opportunities.md).

## Audit eight-card utilization through 2026-12-18T05:17Z · 2026-12-18T05:17:29Z

On all eight cards the latest time-weighted hour spans 83.47–91.72% utilization. The longest sampled interval continuously below 70% on any card was 331.22 s. The lowest complete rolling hour since v6 monitoring began was 74.33%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-008_gpu.md).

## q9_cvc_acl_v6 step=581 elapsed=1.700h · 2026-12-18T05:33:33Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 581/600 updates. Elapsed time is 6118.5 seconds. Training accuracy averaged 82.18%, validity 99.99462% (8 invalid of 148,736) and update time 9.79 seconds. Peak policy allocation was 42.61 GiB. Status RUNNING. [Details](TASK-008_training.md).

## q9_cvc_acl_v6 step=600 elapsed=1.761h · 2026-12-18T05:37:19Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 6338.0 seconds. Training accuracy averaged 82.31%, validity 99.99479% (8 invalid of 153,600) and update time 9.80 seconds. Peak policy allocation was 42.61 GiB. Status COMPLETED. [Details](TASK-008_training.md).

## Start q9_cvc_acl_v6 clinical evaluation · 2026-12-18T05:38:00Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-008_clinical.md).

## Audit q9_cvc_acl_v6 training through step 600 · 2026-12-18T05:38:42Z

Across 153,600 training responses all 153 identifiable repeated mentions received −0.5 and a negative local contribution. The mean reward for correct present and absent was +0.2548 and +0.3789, a gap of 0.1241. At step 600 the pooled paid view did not meet the historical balance and error checks. The original training-only eligibility decision remains fixed. [Details](TASK-008_on_policy.md).

## Cross-score the first 600 updates on matched training prompts · 2026-12-18T05:39:18Z

Across the first 600 updates the number of rewarded correct present mentions per 1,000 Derm7pt training responses changed by +82.66 from v4 to v6. Rewarded false present mentions changed by +32.21. On SkinCon the corresponding changes were -74.90 and -7.22. Repeated mentions incur −0.5 under both rules. These observations do not change the registered training or evaluation plan. [Details](TASK-008_reward_drift.md).

## Locate rewarded false claims across Derm7pt cases through step 600 · 2026-12-18T05:39:54Z

In 19,200 free diagnosis replies through update 600, v6 rewarded 1170 false positive mentions across 35 of 341 Derm7pt training cases. The 11 cases with the most such payments accounted for at least half. The blue-whitish veil criterion accounted for 869/1170 (74.27%). A correct diagnostic answer accompanied 1046 of these 1170 rewards for inaccurate evidence. On the 76 cases with one positive criterion, 340 rewarded false mentions occurred in 8 cases. At least half came from 3 cases. [Details](TASK-008_opportunities.md).

## Verify q9_cvc_acl_v6 clinical endpoints · 2026-12-18T05:51:13Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-008_clinical.md).

## Pair first answers and diagnostic evidence for q9_cvc_acl_v6 · 2026-12-18T05:52:06Z

The q9_cvc_acl_v6 first answer audit measured Joint 166/395 and true present 110/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-008_matched.md).

## Report primary endpoints and defer additional v6 runs to the controller · 2026-12-18T05:52:24Z

Qwen met 0/4 prespecified groups and 2/8 individual checks. Controller feedback 009 defers TTS and ablations regardless of these results. Proceed to TASK-009. Leave the final v4 versus v6 choice to the controller. [Details](TASK-008_decision.md).

## Audit eight-card utilization through 2026-12-18T05:52Z · 2026-12-18T05:52:46Z

On all eight cards the latest time-weighted hour spans 80.16–85.21% utilization. The longest sampled interval continuously below 70% on any card was 331.22 s. The lowest complete rolling hour since v6 monitoring began was 74.33%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-008_gpu.md).

## Reconcile GPU time for reference, training and clinical work · 2026-12-18T05:52:58Z

The two frozen reference passes used 6.331 GPU-hours. The eligible training and clinical jobs used 15.876 GPU-hours. Total allocation was 22.207 GPU-hours on eight cards, with another 132.9 wall seconds between guards. The least-covered job and device had 100.000% of its time sampled. [Details](TASK-008_compute.md).

## Close the eligible v6 primary study and proceed to TASK-009 · 2026-12-18T05:53:12Z

Qwen v6 reached 57.99% Derm7pt balanced accuracy, 58.88% checklist positive F1 and 91.14% checklist specificity. It met 0/4 descriptive groups. MedGemma failed the prespecified training gate for positive Derm7pt claims, negative SkinCon claims and pooled positive claims. Its v6 policy was excluded before training. All approved endpoints are complete. Controller feedback 009 defers votes and ablations. The next study is TASK-009. [Details](TASK-008_final_tables.md).
