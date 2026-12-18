# TASK-010 · Isolating answer-flip credit and preparing the first publication export

## Matched design · 2026-12-18T10:20:47Z

The three TASK-009 studies are complete. The new trial starts after 943 recorded leaderboard rows with SHA-256 04565fb04813f59b927fb5133a7c79daaeffb1a9bb2adf8c93277ac4c46ed501. Keep the two original CausalDDx policies, operators and calibrations fixed. Use the single prespecified checkpoint at 600 updates. Source revision b1f9a0d6b681395d3b55ef0b0707e66b37453e68 passed 759 tests under each of four data configurations. The resolved full and ablated launch settings differ only in run identifier and mode.

The Qwen3.5-9B ablation removes answer-key selection, answer counterfactuals and every answer-flip reward. In the new mode r_flip = 0 for all responses. The nominal coefficient is unchanged at 0.25. Faithfulness gating, clinical penalties, credit for a shared parent and the calibrated visual verifier are unchanged. The fixed SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. The operator digest is c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2. The training fit digest is de2a08278787e1d6b53b79d4fa2306b96ec6c5c8f8b715c14dea256bb3c3b844. Keep learning rate 0.000005, KL coefficient 0.02, step weight and damping 0.25, gate slope 3, malignant miss cost 0.5 and repeated-claim penalty −0.5. The training seed is 2027. Verify each update against the matched 600-step schedule 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be and full policy prompt order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Use the screened 573-case development inventory for monitoring only.

Against the full policy this estimates removal of the flip given an active gate. Against removal of both components this estimates restoring gating given no flip. There is no fourth arm with an active flip and no gate, so a full interaction is unidentified. All 39,151 unconstrained structured first answers count, including invalid outputs. Audit the direct retry condition separately, the DDI tone strata, all 395 diagnostic traces, positive coverage out of 699, repetitions and 10,000 paired resamples. Do not use held-out metrics to update the method. The controller has already reviewed earlier results from these panels.

The second part will export four tables and clean figures for the single locked method, plus an appendix stability check. Verify every number and all public labels before release. The scaling and faithfulness work stays queued behind this initial export.

## Start q9_cvc_noflip_acl_v4 · 2026-12-18T10:21:03Z

The 70-hour guard registered q9_cvc_noflip_acl_v4 at 2026-12-18T10:21:01.128860+00:00. Four rollout and four policy ranks use the same locked SFT adapter and prompt schedule for 600 updates with training seed 2027. The fixed batch contains 32 prompts and eight continuations per prompt. The first extra snapshot is at step 3. Disable key selection and the answer-flip term. Retain the faithfulness gate, malignant miss penalty, parent credit, duplicate suppression and all other process rewards. [Details](TASK-010_ablation_noflip.md).

## q9_cvc_noflip_acl_v4 step=3 elapsed=0.066h · 2026-12-18T10:25:23Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 3/600 updates. Elapsed time is 236.0 seconds. Training accuracy averaged 80.73%, validity 100.00000% (0 invalid of 768) and update time 13.28 seconds. Peak policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-010_ablation_noflip.md).

## Count 3217 gates that disappear under tied terminal credit on fixed draws · 2026-12-18T10:35:47Z

At least 3,217 of 7,555 logged gate events (42.58%) in full Qwen training disappear when the flip term alone is set to zero on those same draws. The gate remains enabled in this calculation. The two prior runs are complete. The new arm is shown only through its first three verified updates. This exploratory lower bound uses training receipts only. [Details](TASK-010_flip_gating.md).

## q9_cvc_noflip_acl_v4 step=186 elapsed=0.548h · 2026-12-18T10:54:18Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 186/600 updates. Elapsed time is 1971.2 seconds. Training accuracy averaged 80.92%, validity 99.99790% (1 invalid of 47,616) and update time 9.38 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-010_ablation_noflip.md).

## q9_cvc_noflip_acl_v4 step=200 elapsed=0.591h · 2026-12-18T10:56:53Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 200/600 updates. Elapsed time is 2126.2 seconds. Training accuracy averaged 81.15%, validity 99.99805% (1 invalid of 51,200) and update time 9.35 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-010_ablation_noflip.md).

## Audit eight-card utilization through 2026-12-18T11:21Z · 2026-12-18T11:21:18Z

On all eight cards the latest time-weighted hour spans 82.29–85.98% utilization. The longest sampled interval continuously below 70% on any card was 137.10 s. The lowest complete rolling hour since TASK-010 monitoring began was 81.69%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-010_gpu.md).

## q9_cvc_noflip_acl_v4 step=391 elapsed=1.073h · 2026-12-18T11:25:51Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 391/600 updates. Elapsed time is 3864.2 seconds. Training accuracy averaged 81.98%, validity 99.99500% (5 invalid of 100,096) and update time 9.15 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-010_ablation_noflip.md).

## q9_cvc_noflip_acl_v4 step=400 elapsed=1.104h · 2026-12-18T11:27:40Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 400/600 updates. Elapsed time is 3974.6 seconds. Training accuracy averaged 82.01%, validity 99.99512% (5 invalid of 102,400) and update time 9.14 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-010_ablation_noflip.md).

## Check training gates against explicit evidence on matched prompts · 2026-12-18T11:51:48Z

**Exploratory training diagnostic.** Of 7,555 Qwen gate events, 3,683 had only explicitly supported aligned claims, 489 had at least one known contradiction and 3,383 had incomplete annotations without a known contradiction. A gate event cannot serve as a factual error label. In the strictest matched subset of 91 training cases the gate fired on 12.83% of supported responses and 11.67% of responses with a contradiction, after equal weighting of cases. The difference was -1.16 percentage points. This subset gives no clear evidence of preferential gating of contradictions. [Details](TASK-010_flip_gating.md).

## q9_cvc_noflip_acl_v4 step=595 elapsed=1.586h · 2026-12-18T11:56:35Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 595/600 updates. Elapsed time is 5709.2 seconds. Training accuracy averaged 82.68%, validity 99.99606% (6 invalid of 152,320) and update time 9.01 seconds. Peak policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-010_ablation_noflip.md).

## q9_cvc_noflip_acl_v4 step=600 elapsed=1.606h · 2026-12-18T11:57:51Z

Verified the adapter, all four optimizer and RNG shards and the prompt prefix at 600/600 updates. Elapsed time is 5780.4 seconds. Training accuracy averaged 82.71%, validity 99.99609% (6 invalid of 153,600) and update time 9.01 seconds. Peak policy allocation was 42.23 GiB. Status COMPLETED. [Details](TASK-010_ablation_noflip.md).

## Start q9_cvc_noflip_acl_v4 clinical evaluation · 2026-12-18T11:58:11Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-010_ablation_noflip.md).

## Audit training and development decisions for q9_cvc_noflip_acl_v4 · 2026-12-18T11:58:27Z

Reconstructed the training schedule for q9_cvc_noflip_acl_v4. All 600 batches match the full CausalDDx training schedule by prompt digest. The run produced 153,600 responses to 19,200 prompts, with 9,427,484 generated tokens and 0 capped responses. The initial adapter SHA-256 was 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Peak policy allocation was 42.23 GiB. Reference replay maximum absolute error was 0. Mean update time was 9.01 s. [Details](TASK-010_ablation_noflip.md).

## Reconcile all three policy histories · 2026-12-18T11:58:42Z

At least 3,217 of 7,555 logged gate events (42.58%) in full Qwen training disappear when the flip term alone is set to zero on those same draws. The gate remains enabled in this calculation. All three runs have now been checked for all 600 updates. This exploratory lower bound uses training receipts only. [Details](TASK-010_flip_gating.md).

## Verify q9_cvc_noflip_acl_v4 clinical endpoints · 2026-12-18T12:11:58Z

The Qwen3.5-9B CVC w/o Causal Flip 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-010_ablation_noflip.md).

## Pair first answers and diagnostic evidence for q9_cvc_noflip_acl_v4 · 2026-12-18T12:12:31Z

These fixed comparisons remove the flip from the full policy and restore gating relative to the joint removal. There is no arm with a flip and gating disabled. These conditional contrasts do not estimate a two-factor interaction. The q9_cvc_noflip_acl_v4 first answer audit measured Joint 211/395 and true present 67/699. 0/395 responses repeated a concept. No repeated claim increased coverage. [Details](TASK-010_ablation_noflip.md).

## Audit eight-card utilization through 2026-12-18T12:12Z · 2026-12-18T12:17:21Z

On all eight cards the latest time-weighted hour spans 78.19–84.03% utilization. The longest sampled interval continuously below 70% on any card was 144.36 s. The lowest complete rolling hour since TASK-010 monitoring began was 78.19%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-010_gpu.md).

## Reconcile GPU hours for the isolated no-flip ablation · 2026-12-18T12:17:27Z

Ablated training used 12.885 GPU-hours. Clinical evaluation used 1.743 GPU-hours. Total allocation was 14.628 GPU-hours on eight cards, with another 30.3 wall seconds between guards. The least-covered job and device had 100.000% of its time sampled. [Details](TASK-010_compute.md).

## Seal all 25 no-flip rows and reopen publication inputs · 2026-12-18T12:17:37Z

The one ablation is complete. It used 153,600 sampled training responses and produced 211/395 correct supported traces with 67/699 true positive findings. The audit reopened 7 complete checkpoints and 115 files containing 6,525,907,475 bytes. Each of the 256 exported BF16 adapter factors agreed bitwise with the rounded FP32 masters. We reconstructed 58,195,968 parameters per snapshot and checked the four AdamW partitions by reloading them on CPU. The checker has SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. The 25 verified rows bring the append-only record to 968. Source e5ae2e6b42372bc0852080090377070f331be991 passed 809 tests under each of four data configurations. The GPUs are free during the offline publication replay.

An independent aggregation with scikit-learn 1.6.1 checked all 87 standard metric values in 24 clinical rows. It used the original extraction rule and separately checked raw, structured and conditional retry decisions. The largest absolute difference from the recorded estimates was 5.55e-17. Every published value agreed within rounding to eight decimal places. For finding questions, an invalid positive counts as a miss and an invalid negative counts against specificity. The five-class diagnosis task uses melanoma for sensitivity. The checker is `scripts/verify_first_answers.py`, SHA-256 f68b89ac334a5f031dacb5ac527817cd84e9cb2c0652c58ccd9fa470300a9d34. Receipt 57963834833fddb1c43d70227ba63c3da6393fa9701b35aa1fff642018e5794d.

Applied the [new metric guidance](../FEEDBACK/012_canonical_metrics_and_task012_addendum.md) before the first export. The unchanged method lock records its original charter 38ca399761a77c7d71b14c4aedd76102b1cb74d78b3a7f576355b8617fed4093. The presentation charter is now 39eeb8cad7e1c6c72039ae71310f6231d33bdafe1cc07a7a5ec37a3ce0c554d7. The strict literal trace composite remains an internal diagnostic. It is absent from the public data and tables. No luminance proxy is a quantitative publication result. TASK-012 A3 is queued after TASK-011 for symmetric terminology matching and atomic claim precision with paired intervals. No evaluation run was repeated.

The export will replay structured first answers, all relevant frozen diagnostic counts, reference comparisons, paired intervals, operator records and nested sample budgets. It preserves the original plot files under outputs/story/publication_sources and writes only verified graphics into the canonical figures directory. Prior labels and internal comparisons are excluded. Review every numeric cell twice, once at the source and once in the compiled PDF.

## Verify the initial publication export and reproduce every file · 2026-12-18T12:19:06Z

The initial release contains 23 local files. It verifies 1,155 printed results, 731 unrounded clinical rates and 56 polarity AUC points. There were zero forbidden label matches. Full offline regeneration and the read-only replay produced byte-identical results. Publication receipt SHA-256 f3b156585dfbb7e612f30f72cabd314d4063c2f2285c976eab3ade7535f25519. [Details](TASK-010_camera_ready_manifest.md).

## Close the single-component ablation and initial publication export · 2026-12-18T12:19:19Z

The isolated answer-flip removal reached 600 steps. Its diagnostic traces contained 211/395 correct supported diagnoses, 29/395 supported diagnoses with a positive observation and 67/699 correctly cited positive criteria. There were 0/395 traces with repeated concepts. All seven primary structured panels and the predefined DDI V–VI subgroup were below one percent unparsed.

Each row below is a conditional comparison at a fixed training budget and primary seed. The first column restores flip credit with the gate active. The second restores the gate with the flip disabled. All intervals use 10,000 paired resamples. They quantify case sampling for fixed policies and leave training variation unmeasured. The design contains three of the four factorial cells.

The [training receipt analysis](TASK-010_flip_gating.md) found that at least 3,217 of 7,555 full-policy gate events (42.58%) would disappear on the same responses if flip credit were removed. Tied terminal rewards can alter gate activity even while gating stays enabled. This lower bound does not estimate the effect on clinical outcomes.

| Endpoint | Restore flip, pp | Restore gating, pp |
| --- | ---: | ---: |
| Accuracy | +1.01 [-0.76, +2.78] | +1.27 [-0.25, +2.78] |
| Balanced accuracy | +2.41 [-0.00, +5.00] | +1.56 [-1.39, +4.29] |
| Checklist positive F1 | +0.88 [-0.34, +2.09] | +0.66 [-1.18, +2.51] |
| Checklist specificity | +0.39 [-0.05, +0.84] | -0.19 [-0.87, +0.48] |
| DDI balanced accuracy | -0.14 [-1.90, +1.53] | +0.93 [-1.29, +3.13] |
| Fitz17k balanced accuracy | +0.13 [-0.59, +0.84] | +0.00 [-0.73, +0.73] |
| IU-Xray positive F1 | -0.00 [-0.00, -0.00] | +0.00 [+0.00, +0.00] |
| Macro F1 | +1.58 [-0.56, +3.89] | +0.94 [-2.98, +4.16] |
| MedThinkVQA accuracy | +1.11 [-0.14, +2.50] | -0.14 [-0.69, +0.28] |
| Melanoma sensitivity | -0.00 [-0.00, -0.00] | +3.96 [+0.99, +7.92] |
| SkinCon positive F1 | +0.63 [+0.24, +1.02] | -1.57 [-2.07, -1.08] |
| Unseen positive F1 | -0.82 [-2.74, +0.77] | +1.34 [-1.23, +4.24] |
| V-VI balanced accuracy | -0.83 [-4.50, +2.23] | +1.26 [-3.10, +5.61] |
| V-VI sensitivity | -4.17 [-10.64, -0.00] | +0.00 [-8.16, +8.16] |

All 153,600 training responses were audited. No response could receive flip credit. The 39,151 question IDs, seven panels, 56 prediction shards and 395 unconstrained traces are reconciled in the [ablation report](TASK-010_ablation_noflip.md). Allocated GPU time was 14.628 hours. See [job accounting](TASK-010_compute.md) and [device measurements](TASK-010_gpu.md).

All 23 local publication files regenerated exactly. The seven compiled tables contain 1,155 verified result cells. Each available estimate is either reconciled with the ledger or derived from its pinned aggregate records. There were zero internal-label hits. The [manifest](TASK-010_camera_ready_manifest.md) includes every SHA-256 and all parsing exceptions in the comparison panel. This export preserves the original vote fit with its screened sensitivity check. It contains no new test selection or photographs. The 25 new verified rows bring the ledger to 968. Its SHA-256 is 7e32c63a1b3150c7a423df18780c452f01020d2bc0dfd4b862dc2a9d5093c990. The published receipt is f3b156585dfbb7e612f30f72cabd314d4063c2f2285c976eab3ade7535f25519.

The metric charter now reserves exact-name trace counts for internal audit. The forthcoming claim-precision analysis will use the same phrasing-tolerant matching across all methods. The initial export stays fixed while the queued matched continuation and subsequent independent audits proceed. The next experiment is TASK-011. No optimization decision may use its clinical test trajectories.
