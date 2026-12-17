# TASK-004 · ACL 2027 Oral

ARR submission is due 2027-01-04 AoE. Experiment freeze is 2026-12-28.

## Queue switch on 2026-12-16 UTC

On controller feedback 001 the executor stopped the filtered occlusion run at step 799. The guard flushed the checkpoint and exited cleanly at 06:00:38 UTC. The checkpoint stays local and will not resume. All legacy waiters were stopped. The three old-format refits, adapter replays, VGMED coordinate tuning, and full Qwen3.5-4B training are cancelled.

First evaluate all five zero-shot models on 395 official Derm7pt test cases and seven findings. Use the locked deduplicated cohort for Stage 1. Hold the downstream CVC arms until the independent gate has been audited.

## Derm7pt zero-shot · 2026-12-16T06:09:43Z

Reconciled 1 of 5 models, 6,320 predictions and 4 rows, covering the 395-case official split and all seven findings. [Results and parsing diagnostics](TASK-004_derm7pt.md).

## Derm7pt zero-shot · 2026-12-16T06:13:28Z

Reconciled 2 of 5 models, 12,640 predictions and 8 rows, covering the 395-case official split and all seven findings. [Results and parsing diagnostics](TASK-004_derm7pt.md).

## Derm7pt zero-shot · 2026-12-16T06:17:25Z

Reconciled 3 of 5 models, 18,960 predictions and 12 rows, covering the 395-case official split and all seven findings. [Results and parsing diagnostics](TASK-004_derm7pt.md).

## Derm7pt zero-shot · 2026-12-16T06:21:26Z

Reconciled 5 of 5 models, 28,440 predictions and 18 rows, covering the 395-case official split and all seven findings. [Results and parsing diagnostics](TASK-004_derm7pt.md).

## Start q9_film_acl_v1 with frozen independent probe banks · 2026-12-16T06:22:47Z

The executor completed all five official zero-shot evaluations. The fixed probe banks cover 38 seen and 10 withheld SkinCon names and all seven Derm7pt criteria. The executor verified the independent coefficients and the combined training manifest before launching the eight-rank editor fit. [Details](TASK-004_exp1_stage1_fix.md).

## TypeError at step 3 saving duplicate 'lr' keyword · 2026-12-16T06:24:06Z

The first three training updates finished. At the first save, the configured learning rate and scheduled learning rate collided. No adapter or operator snapshot was committed. All eight ranks stopped. Restart from the same seed with distinct fields. [Details](TASK-004_exp1_stage1_fix.md).

## Step 3 checkpoint verified after the learning-rate fix · 2026-12-16T06:25:38Z

The save collision has been fixed in 88eac3c. The restarted fit wrote a verified step 3 snapshot with distinct base and scheduled learning rates. The independent loader reopened the deployed FiLM file and all eight optimizer and RNG shards are present. The earlier interrupted log stays local. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v1 step=200 elapsed=0.048h · 2026-12-16T06:27:46Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 74.47% of initially correct **training** queries during steps 1–200. The guide loss averaged 0.6356 and the spatial gate averaged 0.0782. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v1 step=400 elapsed=0.088h · 2026-12-16T06:29:58Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.65% of initially correct **training** queries during steps 201–400. The guide loss averaged 0.0235 and the spatial gate averaged 0.0339. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v1 step=600 elapsed=0.127h · 2026-12-16T06:32:20Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.94% of initially correct **training** queries during steps 401–600. The guide loss averaged 0.0039 and the spatial gate averaged 0.0370. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v1 step=800 elapsed=0.167h · 2026-12-16T06:34:44Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.94% of initially correct **training** queries during steps 601–800. The guide loss averaged 0.0015 and the spatial gate averaged 0.0396. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## Verify 56,351 answer-format views for the matched arms · 2026-12-16T06:35:15Z

The matched corpus now covers 56,351 training questions over all 47,688 previously retained cases. Validation is byte-identical across answer-format versions. The paired and single-image feature stores were checked against the original case IDs, views, grid order and projected token values for both backbones. [Details](TASK-004_exp2_format.md).

## q9_film_acl_v1 step=1000 elapsed=0.206h · 2026-12-16T06:37:12Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.97% of initially correct **training** queries during steps 801–1000. The guide loss averaged 0.0006 and the spatial gate averaged 0.0416. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## Validation exposes a same-direction decoder shortcut · 2026-12-16T06:40:25Z

The frozen validation probes show 98.55% seen flips and 96.84% co-occurring preservation on SkinCon, and 98.57% flips with 98.47% preservation on Derm7pt. Novel SkinCon queries flip 17.06% with positive matched margins. However the Derm7pt decoder flips on 738 of 739 originally correct target queries and 739 of 739 cyclic same-direction controls. This fails to establish concept specificity in the actual decoder. No official test results have been used for selection. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v1 val independent probe gate passed · 2026-12-16T06:42:45Z

The independent val audit of Qwen3.5-9B covers 16,778 edits. The seen flip rates are 98.55% on SkinCon and 98.57% on Derm7pt. Held-out SkinCon flip is 17.06%. The independent probe gate passed. This is a validation diagnostic. [Details](TASK-004_exp1_stage1_fix.md).

## Start q9_film_acl_v2 with frozen independent probe banks · 2026-12-16T06:43:22Z

The executor completed all five official zero-shot evaluations. The fixed probe banks cover 38 seen and 10 withheld SkinCon names and all seven Derm7pt criteria. The executor verified the independent coefficients and the combined training manifest before launching the eight-rank editor fit. [Details](TASK-004_exp1_stage1_fix.md).

## Lock control loss and the unseen retrieval protocol before test · 2026-12-16T06:46:06Z

Version 2 pairs the targeted edit with another concept in the same domain and same direction on the same image. The same frozen prompt supervises both. The added loss is 0.8 times the sum of smooth L1 drift of control log odds from baseline and half the signed softplus ranking loss at margin 0.5. Eight GPUs have flushed the first checkpoint. Each of four cohort settings passed 259 tests. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v2 step=200 elapsed=0.074h · 2026-12-16T06:47:51Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 19.81% of initially correct **training** queries during steps 1–200. The guide loss averaged 1.4004 and the spatial gate averaged 0.2901. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v2 step=400 elapsed=0.140h · 2026-12-16T06:51:50Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 77.48% of initially correct **training** queries during steps 201–400. The guide loss averaged 0.5636 and the spatial gate averaged 0.1824. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## Fix the matched policy endpoint and development-only selection rule · 2026-12-16T06:54:31Z

We will compare the final three-epoch SFT adapter with policies at 200 RL updates (6,400 prompts, 51,200 sampled continuations per arm). All ACL arms share the format-diverse training fold, shuffled prompt order, frozen vision and SFT initialization within each family. We will verify the order and initialization by SHA-256. Archived 2,000-step runs on other formats stay separate. The common configuration uses group size 8, temperature 0.8, 512 generated tokens, learning rate 5e-6 and KL coefficient 0.02. Four vLLM GPUs feed four ZeRO-2 ranks. Every scored endpoint uses the final policy at the specified budget. [Details](TASK-004_exp2_policies.md).

## q9_film_acl_v2 step=600 elapsed=0.207h · 2026-12-16T06:55:50Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 98.47% of initially correct **training** queries during steps 401–600. The guide loss averaged 0.1157 and the spatial gate averaged 0.1458. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v2 step=800 elapsed=0.273h · 2026-12-16T06:59:53Z

The frozen qwen3_5_9b decoder crossed the present/absent boundary on 99.68% of initially correct **training** queries during steps 601–800. The guide loss averaged 0.0363 and the spatial gate averaged 0.1392. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v2 val independent probe gate passed · 2026-12-16T07:03:50Z

The independent val audit of Qwen3.5-9B covers 16,778 edits. The seen flip rates are 98.51% on SkinCon and 98.57% on Derm7pt. Held-out SkinCon flip is 42.51%. The independent probe gate passed. This is a validation diagnostic. [Details](TASK-004_exp1_stage1_fix.md).

## COCO128 image mode assertion in VGRefine preparation · 2026-12-16T07:05:14Z

The optional independent COCO128 calibration file check assumed all JPEGs were RGB. Pillow identified 127 RGB and one valid grayscale file in the CRC-verified archive. Preparing to decode grayscale and RGB inputs as RGB in memory. The eight-rank Stage 1 official test remains active. [Details](TASK-004_exp2_external.md).

## COCO128 verified for independent attention calibration · 2026-12-16T07:05:22Z

The COCO128 archive now passes full CRC, path and image verification. The one grayscale input is converted in memory on read. Source files are preserved. This natural-scene subset is reserved for attention-head ranking, independent of all medical questions. Source [COCO128](https://docs.ultralytics.com/datasets/detect/coco128/). [Details](TASK-004_exp2_external.md).

## Qwen3.5-9B passes the independent official test probe gate · 2026-12-16T07:05:45Z

The locked Qwen3.5-9B editor passed the specified independent gate on all 646 SkinCon and 395 Derm7pt test cases. The extra frozen-decoder audit is still processing the 31,008 SkinCon queries. Its results and the three leaderboard rows will follow immediately. [Details](TASK-004_exp1_stage1_fix.md).

## q9_film_acl_v2 test independent probe gate passed · 2026-12-16T07:10:47Z

The independent test audit of Qwen3.5-9B covers 33,773 edits. The seen flip rates are 98.69% on SkinCon and 98.84% on Derm7pt. Held-out SkinCon flip is 43.09%. The independent probe gate passed. The evaluation uses the complete official test sets. [Details](TASK-004_exp1_stage1_fix.md).

## Start q9_sft_acl_v1 · 2026-12-16T07:10:55Z

Eight ZeRO-2 ranks started the three-epoch SFT comparison on qwen3_5_9b. Each rank uses 4 examples per microbatch and eight workers. The global batch is 64 and the initial learning rate is 2e-4. The final adapter will seed every matched RL arm. Training uses 56,351 format-diverse questions over 47,688 source cases. The 697 held-out validation items are unchanged. The first diagnostic save is at step 3. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=3 elapsed=0.012h · 2026-12-16T07:11:45Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 3/2,643. Peak policy memory reached 29.98 GiB on the reported rank. Elapsed time is 43.3 seconds. On the unchanged 697-case development set the token loss at step 3 is 0.35130. The minimum is 0.35130. The last training interval processed 65.2 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## Verify both tokenizer mappings and inventory the independent calibration subset · 2026-12-16T07:12:54Z

The ACL training views are in `/225045038/CausalDDx/data/corpus_derm7pt_v1/acl_v1`. The 47,688 source cases yield 56,351 questions. These include 29,041 diagnostic, 7,093 explicit benign/malignant, 9,117 choice and 11,100 present/absent responses. All four views use training sources only. The 697 development records retain the parent split. The parent cohort and its sealed manifests are unchanged. [Details](TASK-004_exp2_format.md).

## q9_sft_acl_v1 step=200 elapsed=0.069h · 2026-12-16T07:15:11Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 200/2,643. Peak policy memory reached 30.57 GiB on the reported rank. Elapsed time is 248.4 seconds. On the unchanged 697-case development set the token loss at step 200 is 0.24083. The minimum is 0.24083. The last training interval processed 62.4 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## Keep unconstrained coverage and additional label decisions distinct · 2026-12-16T07:16:18Z

The first structured generation is the primary endpoint. Invalid answers stay in its denominator as errors. We will also report an explicitly separate constrained-decision endpoint for the matched language policies. All settings are fixed before SFT test generation. [Details](TASK-004_exp2_format.md).

## q9_sft_acl_v1 step=400 elapsed=0.127h · 2026-12-16T07:18:37Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 400/2,643. Peak policy memory reached 30.78 GiB on the reported rank. Elapsed time is 455.5 seconds. On the unchanged 697-case development set the token loss at step 400 is 0.24160. The minimum is 0.24083. The last training interval processed 63.8 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=600 elapsed=0.184h · 2026-12-16T07:22:07Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 600/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 664.1 seconds. On the unchanged 697-case development set the token loss at step 600 is 0.23720. The minimum is 0.23720. The last training interval processed 64.1 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=800 elapsed=0.242h · 2026-12-16T07:25:33Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 800/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 871.0 seconds. On the unchanged 697-case development set the token loss at step 800 is 0.20256. The minimum is 0.20256. The last training interval processed 62.7 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=881 elapsed=0.266h · 2026-12-16T07:26:59Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 881/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 958.9 seconds. On the unchanged 697-case development set the token loss at step 881 is 0.22753. The minimum is 0.20256. The last training interval processed 61.1 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=1000 elapsed=0.302h · 2026-12-16T07:29:08Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,000/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1085.6 seconds. On the unchanged 697-case development set the token loss at step 1000 is 0.22831. The minimum is 0.20256. The last training interval processed 64.7 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=1200 elapsed=0.359h · 2026-12-16T07:32:34Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,200/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1292.6 seconds. On the unchanged 697-case development set the token loss at step 1200 is 0.25929. The minimum is 0.20256. The last training interval processed 63.6 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=1400 elapsed=0.417h · 2026-12-16T07:36:04Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,400/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1501.2 seconds. On the unchanged 697-case development set the token loss at step 1400 is 0.24301. The minimum is 0.20256. The last training interval processed 63.3 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## Lock paired illustration protocol and verify 3,767 reconstructed requests · 2026-12-16T07:38:01Z

The Qwen tokenizer and native image processor recovered the literal prompt hashes and expanded lengths of all 395 diagnosis, 2,765 checklist and 607 IU-Xray structured prompts. Both image views were retained. A sample of 29 gray references reproduced the native visual grid. All 280 tests passed for each of four cohort settings. The protocol is fixed before any generation with the new SFT or CVC checkpoint. [Details](TASK-004_exp4_examples.md).

## q9_sft_acl_v1 step=1600 elapsed=0.475h · 2026-12-16T07:39:30Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,600/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1708.8 seconds. On the unchanged 697-case development set the token loss at step 1600 is 0.29048. The minimum is 0.20256. The last training interval processed 63.3 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=1762 elapsed=0.522h · 2026-12-16T07:42:21Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,762/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1878.3 seconds. On the unchanged 697-case development set the token loss at step 1762 is 0.23554. The minimum is 0.20256. The last training interval processed 62.0 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=1800 elapsed=0.534h · 2026-12-16T07:43:12Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,800/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1922.9 seconds. On the unchanged 697-case development set the token loss at step 1800 is 0.28646. The minimum is 0.20256. The last training interval processed 61.5 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## Restore two auxiliary monitoring processes without stopping training · 2026-12-16T07:43:20Z

Two auxiliary foreground shells exited with status 143 (SIGTERM) between the 1,762 and 1,800 saves. The evaluation wait shell produced no stderr. The checkpoint reporter ended just after the successful 1,762 publication and gave no traceback. The training guard remained RUNNING and all eight training ranks continued processing data. The signal source is unknown. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=2000 elapsed=0.592h · 2026-12-16T07:46:32Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,000/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 2130.5 seconds. On the unchanged 697-case development set the token loss at step 2000 is 0.27204. The minimum is 0.20256. The last training interval processed 63.9 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T07:49Z · 2026-12-16T07:49:51Z

On all eight cards the latest time-weighted hour spans 92.47–92.94% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions. [Details](TASK-004_gpu.md).

## q9_sft_acl_v1 step=2200 elapsed=0.650h · 2026-12-16T07:50:01Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,200/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 2338.6 seconds. On the unchanged 697-case development set the token loss at step 2200 is 0.29197. The minimum is 0.20256. The last training interval processed 64.5 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=2400 elapsed=0.707h · 2026-12-16T07:53:28Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,400/2,643. Peak policy memory reached 31.30 GiB on the reported rank. Elapsed time is 2546.5 seconds. On the unchanged 697-case development set the token loss at step 2400 is 0.24339. The minimum is 0.20256. The last training interval processed 62.0 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=2600 elapsed=0.765h · 2026-12-16T07:56:57Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,600/2,643. Peak policy memory reached 31.30 GiB on the reported rank. Elapsed time is 2754.6 seconds. On the unchanged 697-case development set the token loss at step 2600 is 0.29771. The minimum is 0.20256. The last training interval processed 65.0 examples/s. The planned comparison uses the same final SFT snapshot for every arm. [Details](TASK-004_exp2_policies.md).

## q9_sft_acl_v1 step=2643 elapsed=0.779h · 2026-12-16T07:57:51Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,643/2,643. Peak policy memory reached 31.30 GiB on the reported rank. Elapsed time is 2804.1 seconds. On the unchanged 697-case development set the token loss at step 2643 is 0.29309. The minimum is 0.20256. The last training interval processed 66.5 examples/s. The planned comparison uses the same final SFT snapshot for every arm. The 70-hour guard returned zero and the final step matches the exported state. [Details](TASK-004_exp2_policies.md).

## Start q9_sft_acl_v1 clinical evaluation · 2026-12-16T07:57:59Z

All eight evaluation ranks are launching for qwen3_5_9b at the 2,643-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Flag lower balanced accuracy despite complete SFT formatting on Derm7pt and DDI · 2026-12-16T08:01:13Z

All eight diagnosis shards on Derm7pt and DDI are complete. The frozen scoring script found no unparsed first structured answers on either dataset. All 395 Derm7pt traces and 656 DDI traces contain observations, a differential and a valid answer. No direct retry was needed. The other tasks are still running. The public CSV will receive the jointly verified rows after all seven datasets finish. [Details](TASK-004_exp2_clinical.md).

## Recover the clinical evaluation wrapper without restarting its eight active workers · 2026-12-16T08:04:05Z

The terminal reported exit 143 for the clinical evaluation shell without any associated stderr or Python traceback. The external 10-second sampler separately returned 0 after 08:01:55 UTC and was restarted at 08:03:25. The independent 1-second stream covers that interval. At 08:03:33 all eight VLLM engines were still active on devices 0–7, the original inference parent was reparented to PID 1 and its status file retained RUNNING. The SFT checkpoint at step 2643 is intact. [Details](TASK-004_exp2_clinical.md).

## Eight active workers verified and original deadline monitor restored · 2026-12-16T08:04:59Z

The original inference process and all eight separate workers are producing predictions. At 08:04:25 UTC all 16,286 responses outside SkinCon were present, with zero unconstrained structured parse errors. A monitoring helper initially failed before attaching. [Details](TASK-004_exp2_clinical.md).

## Reconcile 48 completed clinical shards on CPU before final scoring · 2026-12-16T08:07:51Z

The six complete panels passed a label-free preflight on all eight ranks. This compares the revision and adapter digest, input hash, exact prompt specification, source identifiers, both answer styles and uniqueness. The same check will run on the complete panel before a model is allocated on recovery. Any missing predictions still require inference. [Details](TASK-004_exp2_clinical.md).

## Start q9_sft_acl_v1 clinical evaluation · 2026-12-16T08:10:51Z

All eight evaluation ranks are launching for qwen3_5_9b at the 2,643-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Verify q9_sft_acl_v1 clinical endpoints · 2026-12-16T08:11:00Z

The Qwen3.5-9B SFT-Only evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Start q9_outcome_acl_v1 · 2026-12-16T08:11:11Z

Four paired vLLM and four ZeRO-2 ranks started outcome on qwen3_5_9b. This matched endpoint uses 200 updates, 6,400 prompts and 51,200 trajectories. The initial adapter matches the final SFT checkpoint. [Details](TASK-004_exp2_policies.md).

## q9_outcome_acl_v1 step=3 elapsed=0.060h · 2026-12-16T08:15:01Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 3/200. Peak policy memory reached 29.87 GiB on the reported rank. Elapsed time is 217.2 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is f9c47e5f1e0192faef033e054980c0015a12ed1c74fa9698251d7ededd32cc9f. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Preflight the frozen CVC editor on a saved 256-trajectory training queue · 2026-12-16T08:19:55Z

While Outcome-GRPO continued, a CPU replay of its step-3 training queue found 410 observations in 256 valid traces. All 410 aligned to token spans. Of these, 274 matched the editor vocabulary exactly and 136 used frozen token embeddings for their concept names. No withheld concept received credit. All 261 distinct prefix pairs changed projected visual features. The generation side owns 136 pairs and the policy side owns 125 under the planned partition. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T08:22Z · 2026-12-16T08:22:40Z

On all eight cards the latest time-weighted hour spans 85.92–87.20% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions. [Details](TASK-004_gpu.md).

## Adopt FEEDBACK/002 and reserve final comparisons for the stratified cohort · 2026-12-16T08:27:06Z

The 200-update uniform Outcome run is continuing uninterrupted on four generation and four optimizer ranks. Keep the three-epoch SFT scores and the unstratified Outcome training and validation results as development references. Keep the verified Stage 1 operator frozen. The first SFT comparison will use its saved 800 and 2,643 updates on the 697 retained validation cases and seven checklist questions per retained Derm7pt validation case. Selection requires a strict gain in five-way Derm7pt validation balanced accuracy and less than 1% invalid answers in each validation panel. We will track both malignant and benign recall before choosing the false-negative penalty. [Details](TASK-004_exp2_policies.md).

## Only one natural contradiction is labeled in the 410-observation training queue · 2026-12-16T08:30:19Z

Exact matching against retained annotations identifies 116 truthful present, 31 truthful absent, one contradictory, and 262 unannotated observations. The 172 distinct case, concept and polarity claims comprise 30 correct present, four correct absent, one contradiction and 137 unknown. Missing Derm1M concepts cannot be called absent. A natural AUC against a single error is purely descriptive and cannot support a claim of zero reward hacking. [Details](TASK-004_exp2_policies.md).

## q9_outcome_acl_v1 step=200 elapsed=0.464h · 2026-12-16T08:39:21Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 200/200. Peak policy memory reached 31.22 GiB on the reported rank. Elapsed time is 1670.3 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is f7b2074aa9a73f2188782b2981880021d0769b46ed67ec6ebfd665555239271e. [Details](TASK-004_exp2_policies.md).

## Freeze the training-only CVC score comparison under FEEDBACK/002 · 2026-12-16T08:41:09Z

The training-only audit selected **domain_aligned** for CVC and its ablations. The frozen score panel comprises 384 explicitly labeled, polarity-balanced training image and concept pairs. Both true and opposite claims were evaluated on each image. The 410 naturally sampled observations contain just **one** labeled error. The natural AUC is therefore a fragile descriptive statistic. Unknown findings never count as incorrect. [Details](TASK-004_exp2_policies.md).

## Choose q9_sft_acl_v1 step 2643 for all matched arms · 2026-12-16T08:44:19Z

The selected initialization is **q9_sft_acl_v1 at step 2643**. The earlier checkpoint had to improve five-way development balanced accuracy over step 2,643 and remain below 1% unparsed in every panel. This decision excludes the uniform 200-update reference. [Details](TASK-004_exp2_policies.md).

## Start q9_outcome_acl_v2 · 2026-12-16T08:44:28Z

Four generation ranks and four ZeRO-2 optimizer ranks started outcome using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. [Details](TASK-004_exp2_policies.md).

## q9_outcome_acl_v2 step=3 elapsed=0.060h · 2026-12-16T08:48:16Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.80 GiB on the reported rank. Elapsed time is 215.4 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Fix the development specificity rule before any CVC pilot · 2026-12-16T08:51:21Z

Both 32-step development runs use a malignant false-negative cost magnitude of 0.5. Compare the original four-component mean of positive F1 and negative specificity from SkinCon and the Derm7pt checklist. Keep the higher mean and choose the conservative A on ties. Both use exactly the first 1,024 scheduled training prompts. No clinical test metrics participate in this decision. [Details](TASK-004_exp2_policies.md).

## Verify the three-panel editor figure for q9_film_acl_v2 · 2026-12-16T08:57:34Z

The vector graphic for q9_film_acl_v2 was rebuilt from the locked test audit. All 21 numeric labels match the source after one-decimal rounding. The figure and source data stay local. Reproduce with scripts/plot_acl_editor.py --family q9 --out /225045038/CausalDDx/outputs/acl_paper/fig3_qwen. [Details](TASK-004_exp1_stage1_fix.md).

## Audit eight-card utilization through 2026-12-16T09:02Z · 2026-12-16T09:02:12Z

On all eight cards the latest time-weighted hour spans 74.69–76.45% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions. [Details](TASK-004_gpu.md).

## Quantify uncertainty and false rewards in the locked training audit · 2026-12-16T09:09:50Z

A post-selection check on 384 balanced training pairs estimates an AUC difference of 0.283 [0.228, 0.337] against full-span XML. Derm7pt has the largest false bonus rate at 33.93 [22.22, 46.30] percent. Interpretation is limited to this diagnostic panel. The scoring rule and pilot selection remain fixed. [Details](TASK-004_exp2_policies.md).

## q9_outcome_acl_v2 step=200 elapsed=0.452h · 2026-12-16T09:11:49Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.20 GiB on the reported rank. Elapsed time is 1628.6 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Bind the ACL ledger to the current experiment matrix · 2026-12-16T09:16:36Z

The code repository now points to the [ACL experiment matrix](https://github.com/yuhos16/CausalDDx/blob/e08c0e6be583e17b5b6039525ebe6f3ed2632d55/configs/experiment_matrix.yaml). The previous matrix is preserved byte for byte as configs/experiment_matrix_miccai.yaml. Only the two active training backbones and the five zero-shot systems enter the new comparison. The 600-update matched study excludes the former uniform 200-update reference. The image archive, raw rollouts, model files and checkpoints remain local. [Details](TASK-004_exp2_policies.md).

## q9_outcome_acl_v2 step=400 elapsed=0.846h · 2026-12-16T09:35:28Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.57 GiB on the reported rank. Elapsed time is 3047.1 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T09:55Z · 2026-12-16T09:55:44Z

On all eight cards the latest time-weighted hour spans 88.39–91.21% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions. [Details](TASK-004_gpu.md).

## q9_outcome_acl_v2 step=600 elapsed=1.236h · 2026-12-16T09:58:57Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.57 GiB on the reported rank. Elapsed time is 4450.4 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. [Details](TASK-004_exp2_policies.md).

## Start q9_outcome_acl_v2 clinical evaluation · 2026-12-16T09:59:13Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Local import collision in the supplementary training audit · 2026-12-16T10:05:30Z

The supplementary, training-only CVC claim audit hit an import collision in its local test before the pilots. The environment resolves the package name scripts to /225045038/verl/scripts/__init__.py. The active eight-way Outcome clinical evaluation continues unaffected. I will import the audit module from the explicit project script directory and repeat the checks. [Details](TASK-004_exp2_policies.md).

## Verify the annotation index before the CVC pilots · 2026-12-16T10:06:48Z

The import issue is resolved by using the project's script directory explicitly. The CPU guard completed and verified 56,351 training prompts from 47,688 cases and 10 excluded concepts. All 316 tests passed in each of the four cohort configurations. [Details](TASK-004_exp2_policies.md).

## Verify q9_outcome_acl_v2 clinical endpoints · 2026-12-16T10:11:46Z

The Qwen3.5-9B Outcome-GRPO 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Start q9_cvc_pilot_a_acl_v2 · 2026-12-16T10:11:58Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using qwen3_5_9b SFT update 2643. The development pilot uses 32 updates, 1,024 prompts and 8,192 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The frozen verifier is q9_film_acl_v2 with domain_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3 and FN cost 0.5 apply subject to the named ablation. [Details](TASK-004_exp2_policies.md).

## q9_cvc_pilot_a_acl_v2 step=3 elapsed=0.063h · 2026-12-16T10:15:58Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/32. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 227.6 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_pilot_a_acl_v2 step=32 elapsed=0.145h · 2026-12-16T10:20:57Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 32/32. Peak policy memory reached 42.22 GiB on the reported rank. Elapsed time is 522.7 seconds. The run has sampled 1,024 prompts and 8,192 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 0a92debd99d8b738aa31eca5dbb2199fbacec5f4e83a06090c24fb36e3d08e12. [Details](TASK-004_exp2_policies.md).

## Start q9_cvc_pilot_b_acl_v2 · 2026-12-16T10:21:13Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using qwen3_5_9b SFT update 2643. The development pilot uses 32 updates, 1,024 prompts and 8,192 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The frozen verifier is q9_film_acl_v2 with domain_aligned evidence. Beta 0.5, tau 0.5, flip weight 0.75, gating kappa 6 and FN cost 0.5 apply subject to the named ablation. [Details](TASK-004_exp2_policies.md).

## Training claim replay for q9_pilot_a · 2026-12-16T10:21:28Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image. [Details](TASK-004_exp2_claims.md).

## CVC pilot A reveals false-positive evidence credit on generated claims · 2026-12-16T10:22:08Z

Pilot A produced 13,153 scored observations. On the generated training claims, 320 of 378 contradicted present claims and 35 of 431 contradicted absent claims received a positive raw verifier score. Raw separation was 0.431 AUC among present claims, 0.825 among absent claims and 0.649 pooled. The earlier 0.824 AUC on a controlled, balanced set does not establish reliable on-policy truth verification. A further 3,782 claims lacked annotations. See [the full audit](TASK-004_exp2_claims.md). [Details](TASK-004_exp2_policies.md).

## Isolate the process contribution for q9_pilot_a · 2026-12-16T10:24:00Z

After within-prompt normalization, 285/378 (75.40%) of contradicted present claims and 28/431 (6.50%) of contradicted absent claims in q9_cvc_pilot_a_acl_v2 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective. [Details](TASK-004_exp2_claims.md).

## q9_cvc_pilot_b_acl_v2 step=3 elapsed=0.063h · 2026-12-16T10:25:14Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/32. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 228.6 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_pilot_b_acl_v2 step=32 elapsed=0.147h · 2026-12-16T10:30:19Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 32/32. Peak policy memory reached 42.22 GiB on the reported rank. Elapsed time is 527.4 seconds. The run has sampled 1,024 prompts and 8,192 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 0a92debd99d8b738aa31eca5dbb2199fbacec5f4e83a06090c24fb36e3d08e12. [Details](TASK-004_exp2_policies.md).

## Training claim replay for q9_pilot_b · 2026-12-16T10:30:38Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image. [Details](TASK-004_exp2_claims.md).

## Isolate the process contribution for q9_pilot_b · 2026-12-16T10:30:55Z

After within-prompt normalization, 358/465 (76.99%) of contradicted present claims and 26/379 (6.86%) of contradicted absent claims in q9_cvc_pilot_b_acl_v2 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective. [Details](TASK-004_exp2_claims.md).

## Score q9 pilots on the fixed development panel · 2026-12-16T10:33:19Z

Each adapter answered 697 retained development cases, 1,274 checklist requests and 182 separate risk questions with the same images. First answers use greedy decoding and no retries. Invalid outputs are errors. No new clinical test predictions were used for this selection. [Details](TASK-004_exp2_policies.md).

## Lock CVC hyperparameters from validation alone · 2026-12-16T10:33:36Z

The prespecified finding score selects q9_cvc_pilot_a_acl_v2. Independent replay checked all 32 training steps, the editor and reference, ordered prompt identities and sealed validation decisions. Each pilot covered 1,024 prompts and 8,192 samples. This table uses the original four-rank findings and the separate eight-rank diagnosis and risk validation panel. The two inference settings may differ on borderline decisions. [Details](TASK-004_exp2_policies.md).

## Start q9_cvc_acl_v2 · 2026-12-16T10:33:48Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The frozen verifier is q9_film_acl_v2 with domain_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation. [Details](TASK-004_exp2_policies.md).

## q9_cvc_acl_v2 step=3 elapsed=0.063h · 2026-12-16T10:37:51Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 228.2 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Specify the independent Derm7pt diagnosis trace audit · 2026-12-16T10:40:59Z

The pilot evidence imbalance motivates an exploratory check of whether diagnostic reasoning expresses supported findings. It will run on CPU only after the language endpoints of each family have been frozen. The case index maps 395 diagnoses to 2,765 checklist labels. The guard verified the mapping. All 320 tests passed in each of the four cohort settings. [Details](TASK-004_diagnostic_observations.md).

## Recovered the diagnosis audit publication after a transient GitHub error · 2026-12-16T10:41:17Z

The first attempt to publish the diagnosis audit protocol received an empty response from GitHub. The retry used a fresh rebase and push. I verified the committed protocol on origin/main and resynchronized both repositories. The active CVC run continued without interruption. [Details](TASK-004_diagnostic_observations.md).

## Audit eight-card utilization through 2026-12-16T10:54Z · 2026-12-16T10:54:46Z

On all eight cards the latest time-weighted hour spans 66.77–70.11% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions. [Details](TASK-004_gpu.md).

## q9_cvc_acl_v2 step=184 elapsed=0.519h · 2026-12-16T11:05:11Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 184/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 1866.9 seconds. The run has sampled 5,888 prompts and 47,104 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 924f7d6deb95f04fb4403d4d3385e2087246585ce98994b4352972d27d649c87. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## FEEDBACK 003 stops the uncalibrated CVC at update 184 · 2026-12-16T11:06:26Z

I read [FEEDBACK/003](../FEEDBACK/003_fix_cvc_present_bias_and_normalization.md) and signaled the Qwen coordinator at step 183. The pending update committed safely at 184/600. The four generation workers and trainer returned [0, 0, 0, 0, 0]. All four optimizer, RNG and pending generation files are saved with 736 local audit packets. The 70-hour guard reports CHECKPOINTED, exit 0. The outer endpoint check correctly prevented a clinical evaluation of this partial run. [Details](TASK-004_exp2_policies.md).

## Direct 1B does not pass the present-claim gate · 2026-12-16T11:09:15Z

The first 1B replay, using the frozen SFT adapter on Stage 1's bare binary question and Answer prefix, yields 0.709 present AUC and 0.945 absent AUC. It gives 234/378 contradicted present claims positive process credit. Their mean contribution is +0.072. This version cannot enter training. The 1A prior pass is running on eight GPUs over the entire explicit training annotation set. It extends the estimated five-minute check because the saved pilot receipts contain scores and concept hashes, without the underlying decoder logits. [Details](TASK-004_exp2_claims.md).

## Start q9_occlusion_acl_v2 · 2026-12-16T11:12:34Z

Four generation ranks and four ZeRO-2 optimizer ranks started occlusion using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. [Details](TASK-004_exp2_policies.md).

## FEEDBACK 003 calibration gates remain closed · 2026-12-16T11:13:13Z

The FEEDBACK/003 replay blocks the 600-step CVC launch. The two original formulations did not pass. The SFT-native observation query passed both AUC thresholds and gave 55/378 contradicted present claims positive credit, but its mean process credit on contradicted absent claims is still positive. All three outcomes persist when the 20 unmatched unlabelled occurrences retain their original scores. The matched 600-step Occlusion-VPMI run is using all eight GPUs while the CVC gate is closed. It uses the original shared SFT adapter and schedule on the ACL cohort. No filtered task was resumed. [Details](TASK-004_exp2_claims.md).

## Conservative frozen SFT calibration passes the pilot A replay · 2026-12-16T11:15:08Z

The conservative 1B extension passes all FEEDBACK/003 thresholds on the saved training pilot. Present AUC is 0.79979, absent AUC is 0.94505 and 55 of 378 contradicted present claims receive positive process credit (14.55%, previously 75.40%). The same gate passes when the 20 unlabelled claims without recoverable names keep their old scores. [Details](TASK-004_exp2_claims.md).

## q9_occlusion_acl_v2 step=3 elapsed=0.062h · 2026-12-16T11:16:31Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.80 GiB on the reported rank. Elapsed time is 222.8 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_occlusion_acl_v2 step=25 elapsed=0.119h · 2026-12-16T11:19:55Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 25/600. Peak policy memory reached 42.19 GiB on the reported rank. Elapsed time is 428.4 seconds. The run has sampled 800 prompts and 6,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 8eabaf9568e2c9478a971a1417698148de51eca38a0bc9b43444101c1be9bd5d. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Preserve ACL Occlusion at step 25 for calibrated CVC priority · 2026-12-16T11:20:17Z

The paired Occlusion-VPMI control used the GPUs while the verifier gate was closed. I checkpointed it at step 25 to prioritize deployed verification and CVC v3. It will resume from that exact state on the ACL corpus. The four generation workers and trainer returned zero. All four saved queues have 64 continuations with aligned old-policy and reference scores. The 70-hour guard reports CHECKPOINTED and exit 0. The outer completion gate rejected premature clinical scoring as designed. [Details](TASK-004_exp2_policies.md).

## Deployable CVC verifier replay passes · 2026-12-16T11:23:39Z

The deployed CVC verifier and loss pass on original pilot A groups. V3 is ready for 600 matched updates. The run replays the two training pilots on eight GPUs and calls the same frozen scoring and advantage functions as the optimizer. The additional pilot B replay shares A's training questions. It is a check on other trajectories and has no role in selection. [Details](TASK-004_exp2_claims.md).

## Start q9_cvc_acl_v3 · 2026-12-16T11:23:48Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is q9_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation. [Details](TASK-004_exp2_policies.md).

## q9_cvc_acl_v3 step=3 elapsed=0.065h · 2026-12-16T11:27:56Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 233.7 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Set the case-level CVC check before the 184-update comparison · 2026-12-16T11:30:32Z

The new policy passed its live four-rank verification at step two with maximum discrepancy 0. The first three-step checkpoint was published. After the v3 step-200 snapshot, I will compare the two jobs through step 184 using their existing audit packets. All cases from the calibration pilot are excluded, including later occurrences. The comparison will count both making a contradicted assertion and crediting it. The jobs share prompt order, while sampled text can differ. The results will have no effect on the locked recipe. The incomplete v2 run will stay checkpointed. [Details](TASK-004_exp2_claims.md).

## Audit eight-card utilization through 2026-12-16T11:35Z · 2026-12-16T11:35:58Z

On all eight cards the latest time-weighted hour spans 72.18–77.36% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## q9_cvc_acl_v3 step=172 elapsed=0.547h · 2026-12-16T11:56:51Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 172/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 1969.3 seconds. The run has sampled 5,504 prompts and 44,032 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 499204451f1335ac8e993bb247b97c5fb14ec45e6be83089aa16ba7241707c6f. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_acl_v3 step=200 elapsed=0.628h · 2026-12-16T12:01:42Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 2261.2 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Compare on-policy evidence beyond pilot A cases · 2026-12-16T12:02:05Z

The chance that a prompt's eight training trajectories included a contradicted present claim with positive local credit changed from 2.16% in v2 to 0.50% in v3. The paired difference was -1.66 [-2.07, -1.26] percentage points. The change in expressing such a claim regardless of credit was -1.47 [-1.79, -1.16] points. The intervals describe across-case variation. The mechanism and the generated observations both changed. [Details](TASK-004_exp2_claims.md).

## q9_cvc_acl_v3 step=384 elapsed=1.110h · 2026-12-16T12:30:37Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 384/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 3997.2 seconds. The run has sampled 12,288 prompts and 98,304 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is cc150abf95516c83a7f04ff3580762bf229bae17d864fea627172898ae212d1b. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_acl_v3 step=400 elapsed=1.159h · 2026-12-16T12:33:34Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 4172.4 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T12:33Z · 2026-12-16T12:33:42Z

On all eight cards the latest time-weighted hour spans 83.51–91.46% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## q9_cvc_acl_v3 step=594 elapsed=1.640h · 2026-12-16T13:02:22Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 594/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 5902.5 seconds. The run has sampled 19,008 prompts and 152,064 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7d58fa179bfffc89caf1c6caaab7c6804a011618a2ce4fae07f034a9f94e8a91. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_acl_v3 step=600 elapsed=1.661h · 2026-12-16T13:03:49Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 5980.8 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. [Details](TASK-004_exp2_policies.md).

## Start q9_cvc_acl_v3 clinical evaluation · 2026-12-16T13:04:07Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Training claim replay for q9_cvc3 · 2026-12-16T13:04:11Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image. [Details](TASK-004_exp2_claims.md).

## Isolate the process contribution for q9_cvc3 · 2026-12-16T13:04:37Z

After scaling within each prompt, 1,027/2,737 (37.52%) of contradicted present claims and 2,406/5,375 (44.76%) of contradicted absent claims in q9_cvc_acl_v3 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective. [Details](TASK-004_exp2_claims.md).

## Measure recurrence and scaling of errors in q9_cvc_acl_v3 · 2026-12-16T13:07:27Z

Post hoc training audit for q9_cvc_acl_v3. Positive local credit reached 1,027/2,737 (37.52%) of false present occurrences and 2,406/5,375 (44.76%) of false absent occurrences. After averaging within each distinct case, concept and polarity the counts were 99/472 (20.97%) and 99/507 (19.53%). The promotion test was limited to pilot A. The completed policy sampled a different distribution. No intervention, checkpoint or held-out prediction was changed. [Details](TASK-004_exp2_claims.md).

## Verify q9_cvc_acl_v3 clinical endpoints · 2026-12-16T13:16:58Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Start q9_occlusion_acl_v2 · 2026-12-16T13:17:10Z

Four generation ranks and four ZeRO-2 optimizer ranks started occlusion using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. This continues the verified optimizer and queue checkpoint. [Details](TASK-004_exp2_policies.md).

## q9_occlusion_acl_v2 step=25 elapsed=0.119h · 2026-12-16T13:17:18Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 25/600. Peak policy memory reached 42.19 GiB on the reported rank. Elapsed time is 428.4 seconds. The run has sampled 800 prompts and 6,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 8eabaf9568e2c9478a971a1417698148de51eca38a0bc9b43444101c1be9bd5d. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit Qwen3.5-9B initial paired comparisons · 2026-12-16T13:17:35Z

Paired contrasts use the first unconstrained structured generation on Qwen3.5-9B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027. [Details](TASK-004_exp2_paired.md).

## Explain the Qwen balanced accuracy difference by diagnosis · 2026-12-16T13:20:25Z

For Qwen, CVC versus Outcome changed five-way Derm7pt balanced accuracy by +6.02 [+1.75, +10.98] pp, macro F1 by +5.66 [+0.98, +10.94] pp and accuracy by +1.01 [-1.01, +3.04] pp. The net change was four correct answers in 395. Three additional correct decisions in 19 seborrheic keratoses accounted for 3.16 pp of balanced accuracy and five additional correct Other answers for 2.50 pp. The five-class average hides a net loss of four correct melanoma decisions. Among 101 melanomas, CVC recovered two and lost six. These decisions do not support a general melanoma safety benefit. [Details](TASK-004_exp2_paired.md).

## Measure matched training and voting costs for q9_main · 2026-12-16T13:20:31Z

All reported training arms used the same ordered 19,200 prompts and 153,600 samples in 600 updates. The eight-card timer includes model loading, validation, checkpoint writing and shutdown. The Occlusion timer adds both segments and excludes the suspension between them. Shared Stage 1, SFT, verifier development, pilots and clinical evaluation are outside this incremental comparison. [Details](TASK-004_compute.md).

## Audit eight-card utilization through 2026-12-16T13:34Z · 2026-12-16T13:34:03Z

On all eight cards the latest time-weighted hour spans 81.42–84.86% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## q9_occlusion_acl_v2 step=200 elapsed=0.539h · 2026-12-16T13:42:36Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.19 GiB on the reported rank. Elapsed time is 1941.9 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_occlusion_acl_v2 step=400 elapsed=0.977h · 2026-12-16T14:08:50Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.58 GiB on the reported rank. Elapsed time is 3516.4 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T14:33Z · 2026-12-16T14:33:55Z

On all eight cards the latest time-weighted hour spans 85.42–92.81% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## q9_occlusion_acl_v2 step=600 elapsed=1.457h · 2026-12-16T14:37:42Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.58 GiB on the reported rank. Elapsed time is 5244.5 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. [Details](TASK-004_exp2_policies.md).

## Start q9_occlusion_acl_v2 clinical evaluation · 2026-12-16T14:37:59Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Verify q9_occlusion_acl_v2 clinical endpoints · 2026-12-16T14:50:49Z

The Qwen3.5-9B Occlusion-VPMI-GRPO 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Start q9_cvc_no_gate_flip_acl_v3 · 2026-12-16T14:51:02Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc_no_gate_flip using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is q9_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation. [Details](TASK-004_exp2_policies.md).

## Audit Qwen3.5-9B core paired comparisons · 2026-12-16T14:51:20Z

Paired contrasts use the first unconstrained structured generation on Qwen3.5-9B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027. [Details](TASK-004_exp2_paired.md).

## Verify all four main Qwen policies on identical prompts · 2026-12-16T14:52:38Z

All four main Qwen policies completed. Each structured panel had <1% unparsed first answers. Derm7pt balanced accuracy was 44.28% after SFT, 57.20% for Outcome, 58.30% for Occlusion and 63.22% for CVC. Compared with Outcome, CVC gained +6.02 [+1.75, +10.98] pp. Compared with Occlusion the difference was +4.93 [-1.64, +11.66] pp, with an interval spanning zero. The two ablations, external comparisons and scaling results are separate. [Details](TASK-004_exp2_main.md).

## q9_cvc_no_gate_flip_acl_v3 step=3 elapsed=0.065h · 2026-12-16T14:55:10Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 233.7 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T15:08Z · 2026-12-16T15:08:08Z

On all eight cards the latest time-weighted hour spans 78.52–83.19% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## q9_cvc_no_gate_flip_acl_v3 step=187 elapsed=0.548h · 2026-12-16T15:24:11Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 187/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 1972.7 seconds. The run has sampled 5,984 prompts and 47,872 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is ab610a67418c8a1d647ba0d98de2a006c3c7e8431a03b665b166201e802ef8ff. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_gate_flip_acl_v3 step=200 elapsed=0.588h · 2026-12-16T15:26:38Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 2118.3 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_gate_flip_acl_v3 step=393 elapsed=1.070h · 2026-12-16T15:55:32Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 393/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 3853.6 seconds. The run has sampled 12,576 prompts and 100,608 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 026edcf6b755ca5aba270cb6266a7d18b32468bebce9a05488e610c358f9fa4a. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_gate_flip_acl_v3 step=400 elapsed=1.096h · 2026-12-16T15:57:03Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 3944.4 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T16:08Z · 2026-12-16T16:08:12Z

On all eight cards the latest time-weighted hour spans 83.44–88.91% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## q9_cvc_no_gate_flip_acl_v3 step=599 elapsed=1.577h · 2026-12-16T16:25:55Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 599/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 5675.7 seconds. The run has sampled 19,168 prompts and 153,344 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is d7514776d2930d6ee07ff590f6952377fd6f48dd597b2d60dcd3da6dc9269bb2. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_gate_flip_acl_v3 step=600 elapsed=1.587h · 2026-12-16T16:26:36Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 5712.4 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. [Details](TASK-004_exp2_policies.md).

## Start q9_cvc_no_gate_flip_acl_v3 clinical evaluation · 2026-12-16T16:26:55Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Training claim replay for q9_nogate3 · 2026-12-16T16:26:59Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image. [Details](TASK-004_exp2_claims.md).

## Isolate the process contribution for q9_nogate3 · 2026-12-16T16:27:25Z

After scaling within each prompt, 841/2,694 (31.22%) of contradicted present claims and 2,057/4,576 (44.95%) of contradicted absent claims in q9_cvc_no_gate_flip_acl_v3 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective. [Details](TASK-004_exp2_claims.md).

## Measure recurrence and scaling of errors in q9_cvc_no_gate_flip_acl_v3 · 2026-12-16T16:28:01Z

Post hoc training audit for q9_cvc_no_gate_flip_acl_v3. Positive local credit reached 841/2,694 (31.22%) of false present occurrences and 2,057/4,576 (44.95%) of false absent occurrences. After averaging within each distinct case, concept and polarity the counts were 95/471 (20.17%) and 101/490 (20.61%). The promotion test was limited to pilot A. The completed policy sampled a different distribution. No intervention, checkpoint or held-out prediction was changed. [Details](TASK-004_exp2_claims.md).

## Verify q9_cvc_no_gate_flip_acl_v3 clinical endpoints · 2026-12-16T16:39:53Z

The Qwen3.5-9B CVC w/o Faithfulness Gating and r_flip 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Start q9_cvc_no_risk_acl_v3 · 2026-12-16T16:40:07Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc_no_risk using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is q9_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_risk_acl_v3 step=3 elapsed=0.066h · 2026-12-16T16:44:22Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 239.1 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T17:08Z · 2026-12-16T17:08:10Z

On all eight cards the latest time-weighted hour spans 79.26–81.36% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Record a VALOR preflight assertion and correct the expected rank sum · 2026-12-16T17:09:48Z

A supplemental CPU-only check of the upcoming DermLIP comparison failed in my own expected value for the sum of normalized ranks. A group of six normalized ranks has mean 0.5 and sum 3, including ties. I compared the sum with 2.5. That was a mistake in the check. The training implementation, schedule and models are unchanged. The guard for d7_valor_preflight returned exit 1 after verifying the scheduled paths, expert features and finite cosine scores. The corrected check uses the actual group size divided by two and is running under a new guard. The risk ablation continues independently. [Details](TASK-004_exp2_external.md).

## Verify scheduled DermLIP inputs and normalized ranks · 2026-12-16T17:10:16Z

The corrected check passed under d7_valor_preflight_v2. All 12,064 distinct scheduled dermatology image paths were present and nonempty. The frozen local DermLIP loaded on CPU and encoded eight views and six training captions. All 48 cosine scores were finite and the six-way normalized ranks summed to three for each view. All eight-way training groups will continue to use the original implementation. [Details](TASK-004_exp2_external.md).

## q9_cvc_no_risk_acl_v3 step=171 elapsed=0.548h · 2026-12-16T17:13:17Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 171/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 1972.7 seconds. The run has sampled 5,472 prompts and 43,776 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 1fcf979897af72c3ebdff7b0b6633de9a8507aa185148ce168b638f12b74ecfc. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_risk_acl_v3 step=200 elapsed=0.633h · 2026-12-16T17:18:23Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 2279.4 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_risk_acl_v3 step=384 elapsed=1.115h · 2026-12-16T17:47:17Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 384/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 4015.1 seconds. The run has sampled 12,288 prompts and 98,304 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is cc150abf95516c83a7f04ff3580762bf229bae17d864fea627172898ae212d1b. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_risk_acl_v3 step=400 elapsed=1.164h · 2026-12-16T17:50:11Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 4188.9 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T18:08Z · 2026-12-16T18:08:14Z

On all eight cards the latest time-weighted hour spans 85.13–91.17% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## q9_cvc_no_risk_acl_v3 step=595 elapsed=1.646h · 2026-12-16T18:19:07Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 595/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 5924.8 seconds. The run has sampled 19,040 prompts and 152,320 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 8c4a4d13b9fab9807b397e9583521b51322489b31859eaf59ba42b7ff3e62390. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_cvc_no_risk_acl_v3 step=600 elapsed=1.665h · 2026-12-16T18:20:25Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 5995.1 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. [Details](TASK-004_exp2_policies.md).

## Start q9_cvc_no_risk_acl_v3 clinical evaluation · 2026-12-16T18:20:43Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Training claim replay for q9_norisk3 · 2026-12-16T18:20:47Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image. [Details](TASK-004_exp2_claims.md).

## Isolate the process contribution for q9_norisk3 · 2026-12-16T18:21:12Z

After scaling within each prompt, 989/2,778 (35.60%) of contradicted present claims and 2,537/5,548 (45.73%) of contradicted absent claims in q9_cvc_no_risk_acl_v3 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective. [Details](TASK-004_exp2_claims.md).

## Measure recurrence and scaling of errors in q9_cvc_no_risk_acl_v3 · 2026-12-16T18:21:52Z

Post hoc training audit for q9_cvc_no_risk_acl_v3. Positive local credit reached 989/2,778 (35.60%) of false present occurrences and 2,537/5,548 (45.73%) of false absent occurrences. After averaging within each distinct case, concept and polarity the counts were 98/494 (19.84%) and 101/507 (19.92%). The promotion test was limited to pilot A. The completed policy sampled a different distribution. No intervention, checkpoint or held-out prediction was changed. [Details](TASK-004_exp2_claims.md).

## Verify q9_cvc_no_risk_acl_v3 clinical endpoints · 2026-12-16T18:33:40Z

The Qwen3.5-9B CVC w/o Clinical Risk Penalty 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Start q9_valor_acl_v2 · 2026-12-16T18:33:53Z

Four generation ranks and four ZeRO-2 optimizer ranks started valor using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. This VALOR-style adaptation ranks frozen DermLIP similarities. Each update covers 240 dermatology completions for the visual score, with outcome and format supervision alone on 16 X-ray completions. The expert was rechecked against the local preflight. [Details](TASK-004_exp2_policies.md).

## Audit Qwen3.5-9B ablations paired comparisons · 2026-12-16T18:34:11Z

Paired contrasts use the first unconstrained structured generation on Qwen3.5-9B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027. [Details](TASK-004_exp2_paired.md).

## q9_valor_acl_v2 step=3 elapsed=0.059h · 2026-12-16T18:37:42Z

Verified the valor adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 42.53 GiB on the reported rank. Elapsed time is 212.4 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_valor_acl_v2 step=200 elapsed=0.445h · 2026-12-16T19:00:50Z

Verified the valor adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.92 GiB on the reported rank. Elapsed time is 1600.7 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## Audit eight-card utilization through 2026-12-16T19:07Z · 2026-12-16T19:07:50Z

On all eight cards the latest time-weighted hour spans 79.69–83.63% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## q9_valor_acl_v2 step=400 elapsed=0.821h · 2026-12-16T19:23:22Z

Verified the valor adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.92 GiB on the reported rank. Elapsed time is 2953.8 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved. [Details](TASK-004_exp2_policies.md).

## q9_valor_acl_v2 step=600 elapsed=1.192h · 2026-12-16T19:45:48Z

Verified the valor adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.93 GiB on the reported rank. Elapsed time is 4290.8 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. [Details](TASK-004_exp2_policies.md).

## Start q9_valor_acl_v2 clinical evaluation · 2026-12-16T19:46:05Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Verify q9_valor_acl_v2 clinical endpoints · 2026-12-16T19:58:54Z

The Qwen3.5-9B VALOR (DermLIP) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## VGRefine calibration FileNotFoundError for two unannotated COCO images · 2026-12-16T20:00:20Z

VGRefine stopped on COCO128 calibration before writing a ranking or generating any clinical predictions. The original archive has two images without a matching box annotation. My earlier inventory counted text files without checking the one-to-one match. I am checking all 128 images against the archive and will use the 126 images with genuine category boxes to score all 128 attention heads. The clinical inputs and the fixed method remain unchanged. [Details](TASK-004_exp2_external.md).

## Verify all 126 matched boxes and resume VGRefine · 2026-12-16T20:01:39Z

I compared the 128 images and 128 box files with both the original ZIP contents and their saved hashes. The ZIP contains no box files for images 250 and 508, and no images for box files 656 and 659. The earlier count of 129 text files also included a non-annotation file. All 126 genuine image and annotation pairs passed class and box validation. Code d2cd64a accepts only that exact manifest and those specific unmatched stems. It retains all 128 attention heads, averages KL over 126 objects with their same-category boxes, and rejects further mismatches. No synthetic label or replacement image was introduced. No clinical prediction had been made before this correction. [Details](TASK-004_exp2_external.md).

## Freeze the COCO128 head ranking for VGRefine · 2026-12-16T20:02:35Z

All 126 matched independent calibration images were processed before clinical scoring. Re-sorting the 128 finite KL scores from the archived file gave the same 20 full-attention heads. Head file SHA-256 is 53bba835fc54037c96ba1a3ce8b17eb15778b0a19d2d7eb996a049492b22e824. Eight workers are evaluating the common Qwen SFT checkpoint with no training updates. [Details](TASK-004_exp2_external.md).

## Audit eight-card utilization through 2026-12-16T20:07Z · 2026-12-16T20:07:33Z

On all eight cards the latest time-weighted hour spans 78.09–81.64% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Measure matched training and voting costs for q9_matched · 2026-12-16T20:13:24Z

All reported training arms used the same ordered 19,200 prompts and 153,600 samples in 600 updates. The eight-card timer includes model loading, validation, checkpoint writing and shutdown. The Occlusion timer adds both segments and excludes the suspension between them. Shared Stage 1, SFT, verifier development, pilots and clinical evaluation are outside this incremental comparison. [Details](TASK-004_compute.md).

## Verify q9_vgrefine_acl_v2 vg endpoints · 2026-12-16T20:32:57Z

The Qwen3.5-9B VGRefine (SFT) evaluation verified 78,302 generated responses, 56 shards and 16 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_external.md).

## Start q9_outcome_acl_v2 vote evaluation · 2026-12-16T20:33:10Z

All eight evaluation ranks are launching for qwen3_5_9b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification. [Details](TASK-004_exp3_votes.md).

## Paired DDI errors for Qwen3.5-9B · 2026-12-16T20:33:24Z

On the 171 malignant DDI images, Qwen3.5-9B CVC corrected 8 Outcome-GRPO errors and lost 12 previously correct decisions. The corresponding counts in V–VI were 3 and 5 of 48. The difference in recall changes between V–VI and I–IV was -2.54 [-15.50, +9.86] percentage points. [Details](TASK-004_ddi_pairs.md).

## Audit Qwen3.5-9B external paired comparisons · 2026-12-16T20:33:29Z

Paired contrasts use the first unconstrained structured generation on Qwen3.5-9B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027. [Details](TASK-004_exp2_paired.md).

## Derm7pt diagnosis trace audit for q9 · 2026-12-16T20:33:33Z

The qwen3_5_9b CVC policy asserted 984 correct distinct findings out of 2,765 possible in the 395 first-pass Derm7pt diagnosis traces. The difference against Outcome-GRPO was +1.81 [+0.69, +2.93] percentage points with a 95% paired interval. The joint diagnosis and three-finding difference was +6.84 [+1.77, +12.15] points. [Details](TASK-004_diagnostic_observations.md).

## Complete the eight Qwen clinical evaluations and lock their predictions · 2026-12-16T20:34:49Z

All eight Qwen policies passed the per-panel <1% first-answer parse threshold. There were three invalid structured answers in 313,208 requests across the eight evaluations. Six matched GRPO arms shared all 19,200 prompt positions and each generated 153,600 responses. The external baselines are adaptations. The changes in Derm7pt balanced accuracy for CVC versus VALOR and VGRefine were -0.59 [-5.38, +4.14] and +17.60 [+10.34, +24.94] percentage points respectively. The first interval spans zero. [Details](TASK-004_exp2_main.md).

## Verify q9_outcome_acl_v2 vote endpoints · 2026-12-16T20:43:58Z

The Qwen3.5-9B Outcome-GRPO 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp3_votes.md).

## Start q9_cvc_acl_v3 vote evaluation · 2026-12-16T20:44:08Z

All eight evaluation ranks are launching for qwen3_5_9b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification. [Details](TASK-004_exp3_votes.md).

## Verify q9_cvc_acl_v3 vote endpoints · 2026-12-16T20:54:55Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp3_votes.md).

## Verify Qwen3.5-9B CVC-TTS scaling · 2026-12-16T21:07:23Z

The Qwen3.5-9B verifier scored 34,907 observations from 17,840 draws with the frozen editor and matched domain-specific binary verification prompts. All 1,115 questions contribute to every point. N=1 agrees exactly with majority on the same trace. The terminal reference is the 600-update CVC policy. The two frozen SFT margins and the frozen base FiLM shift use the same checkpoint hashes as training. All sixteen input files and their generation manifests were verified against the original ordered samples. [Details](TASK-004_exp3_votes.md).

## Audit Qwen3.5-9B scaling paired comparisons · 2026-12-16T21:07:38Z

For Qwen3.5-9B we resampled 10,000 sets of complete questions with all three decisions and all five budgets kept together. Percentages are accuracies and differences are in percentage points with paired percentile intervals. The two CVC decisions use identical sampled traces. [Details](TASK-004_exp3_votes.md).

## Start mg4_film_acl_v2 with frozen independent probe banks · 2026-12-16T21:07:47Z

The executor completed all five official zero-shot evaluations. The fixed probe banks cover 38 seen and 10 withheld SkinCon names and all seven Derm7pt criteria. The executor verified the independent coefficients and the combined training manifest before launching the eight-rank editor fit. [Details](TASK-004_exp1_stage1_fix.md).

## Audit eight-card utilization through 2026-12-16T21:08Z · 2026-12-16T21:08:13Z

On all eight cards the latest time-weighted hour spans 81.55–83.36% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Explain matched CVC vote changes for Qwen3.5-9B · 2026-12-16T21:08:19Z

At 16 draws on MedThinkVQA, weighting changed 14/720 predictions, with 2 gains and 5 losses. Of the changes, 3 occurred on a tie for the top count. At 16 draws on Derm7pt, weighting changed 5/395 predictions, with 0 gains and 4 losses. Of the changes, 5 occurred on a tie for the top count. [Details](TASK-004_exp3_votes.md).

## mg4_film_acl_v2 step=3 elapsed=0.012h · 2026-12-16T21:08:42Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 2.06% of initially correct **training** queries during steps 1–3. The guide loss averaged 4.8238 and the spatial gate averaged 0.5252. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## mg4_film_acl_v2 step=200 elapsed=0.101h · 2026-12-16T21:14:04Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 22.77% of initially correct **training** queries during steps 1–200. The guide loss averaged 3.4322 and the spatial gate averaged 0.1808. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## mg4_film_acl_v2 step=400 elapsed=0.192h · 2026-12-16T21:19:30Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 51.85% of initially correct **training** queries during steps 201–400. The guide loss averaged 1.7844 and the spatial gate averaged 0.0698. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## mg4_film_acl_v2 step=600 elapsed=0.282h · 2026-12-16T21:24:56Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 73.64% of initially correct **training** queries during steps 401–600. The guide loss averaged 0.8236 and the spatial gate averaged 0.0545. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## mg4_film_acl_v2 step=800 elapsed=0.373h · 2026-12-16T21:30:27Z

The frozen medgemma_4b decoder crossed the present/absent boundary on 84.97% of initially correct **training** queries during steps 601–800. The guide loss averaged 0.4890 and the spatial gate averaged 0.0493. These are training diagnostics. The independent test gate is separate. [Details](TASK-004_exp1_stage1_fix.md).

## mg4_film_acl_v2 val independent probe gate passed · 2026-12-16T21:35:02Z

The independent val audit of MedGemma-4B covers 16,778 edits. The seen flip rates are 99.55% on SkinCon and 99.47% on Derm7pt. Held-out SkinCon flip is 33.22%. The independent probe gate passed. This is a validation diagnostic. [Details](TASK-004_exp1_stage1_fix.md).

## mg4_film_acl_v2 test independent probe gate passed · 2026-12-16T21:41:37Z

The independent test audit of MedGemma-4B covers 33,773 edits. The seen flip rates are 99.61% on SkinCon and 99.72% on Derm7pt. Held-out SkinCon flip is 34.12%. The independent probe gate passed. The evaluation uses the complete official test sets. [Details](TASK-004_exp1_stage1_fix.md).

## Start mg4_sft_acl_v1 · 2026-12-16T21:41:47Z

Eight ZeRO-2 ranks started the three-epoch SFT comparison on medgemma_4b. Each rank uses 8 examples per microbatch and eight workers. The global batch is 64 and the initial learning rate is 2e-4. The development-selected adapter will seed every matched RL arm. Training uses 56,351 format-diverse questions over 47,688 source cases. The 697 held-out validation items are unchanged. The first diagnostic save is at step 3. [Details](TASK-004_exp3_medgemma.md).

## Verify the three-panel editor figure for mg4_film_acl_v2 · 2026-12-16T21:41:57Z

The vector graphic for mg4_film_acl_v2 was rebuilt from the locked test audit. All 21 numeric labels match the source after one-decimal rounding. The figure and source data stay local. Reproduce with scripts/plot_acl_editor.py --family mg4 --out /225045038/CausalDDx/outputs/acl_paper/fig3_medgemma. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=3 elapsed=0.010h · 2026-12-16T21:42:35Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 3/2,643. Peak policy memory reached 30.02 GiB on the reported rank. Elapsed time is 37.1 seconds. On the unchanged 697-case development set the token loss at step 3 is 0.55312. The minimum is 0.55312. The last training interval processed 90.7 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=200 elapsed=0.076h · 2026-12-16T21:46:28Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 200/2,643. Peak policy memory reached 31.42 GiB on the reported rank. Elapsed time is 272.2 seconds. On the unchanged 697-case development set the token loss at step 200 is 0.25736. The minimum is 0.25736. The last training interval processed 61.5 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=400 elapsed=0.143h · 2026-12-16T21:50:31Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 400/2,643. Peak policy memory reached 31.42 GiB on the reported rank. Elapsed time is 513.4 seconds. On the unchanged 697-case development set the token loss at step 400 is 0.25451. The minimum is 0.25451. The last training interval processed 41.5 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=600 elapsed=0.207h · 2026-12-16T21:54:22Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 600/2,643. Peak policy memory reached 31.42 GiB on the reported rank. Elapsed time is 745.5 seconds. On the unchanged 697-case development set the token loss at step 600 is 0.23341. The minimum is 0.23341. The last training interval processed 63.4 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=800 elapsed=0.272h · 2026-12-16T21:58:19Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 800/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 980.9 seconds. On the unchanged 697-case development set the token loss at step 800 is 0.29854. The minimum is 0.23341. The last training interval processed 57.5 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=881 elapsed=0.300h · 2026-12-16T21:59:57Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 881/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1080.8 seconds. On the unchanged 697-case development set the token loss at step 881 is 0.27015. The minimum is 0.23341. The last training interval processed 40.8 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=1000 elapsed=0.340h · 2026-12-16T22:02:21Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,000/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1222.8 seconds. On the unchanged 697-case development set the token loss at step 1000 is 0.26015. The minimum is 0.23341. The last training interval processed 63.9 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=1200 elapsed=0.406h · 2026-12-16T22:06:21Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,200/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1463.3 seconds. On the unchanged 697-case development set the token loss at step 1200 is 0.34135. The minimum is 0.23341. The last training interval processed 59.0 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## Audit eight-card utilization through 2026-12-16T22:08Z · 2026-12-16T22:08:09Z

On all eight cards the latest time-weighted hour spans 88.11–88.92% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## mg4_sft_acl_v1 step=1400 elapsed=0.472h · 2026-12-16T22:10:15Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,400/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1699.3 seconds. On the unchanged 697-case development set the token loss at step 1400 is 0.29022. The minimum is 0.23341. The last training interval processed 46.3 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=1600 elapsed=0.537h · 2026-12-16T22:14:12Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,600/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1933.6 seconds. On the unchanged 697-case development set the token loss at step 1600 is 0.33141. The minimum is 0.23341. The last training interval processed 62.6 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=1762 elapsed=0.591h · 2026-12-16T22:17:27Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,762/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2129.1 seconds. On the unchanged 697-case development set the token loss at step 1762 is 0.29655. The minimum is 0.23341. The last training interval processed 54.5 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=1800 elapsed=0.606h · 2026-12-16T22:18:21Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,800/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2182.7 seconds. On the unchanged 697-case development set the token loss at step 1800 is 0.33378. The minimum is 0.23341. The last training interval processed 62.4 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=2000 elapsed=0.672h · 2026-12-16T22:22:14Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,000/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2417.9 seconds. On the unchanged 697-case development set the token loss at step 2000 is 0.27451. The minimum is 0.23341. The last training interval processed 62.1 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=2200 elapsed=0.737h · 2026-12-16T22:26:08Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,200/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2651.8 seconds. On the unchanged 697-case development set the token loss at step 2200 is 0.29904. The minimum is 0.23341. The last training interval processed 68.4 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=2400 elapsed=0.803h · 2026-12-16T22:30:11Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,400/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2892.2 seconds. On the unchanged 697-case development set the token loss at step 2400 is 0.36954. The minimum is 0.23341. The last training interval processed 57.7 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=2600 elapsed=0.868h · 2026-12-16T22:34:02Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,600/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 3125.4 seconds. On the unchanged 697-case development set the token loss at step 2600 is 0.29016. The minimum is 0.23341. The last training interval processed 63.3 examples/s. All matched arms use the same development-selected SFT snapshot. [Details](TASK-004_exp3_medgemma.md).

## mg4_sft_acl_v1 step=2643 elapsed=0.884h · 2026-12-16T22:35:13Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,643/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 3184.2 seconds. On the unchanged 697-case development set the token loss at step 2643 is 0.29212. The minimum is 0.23341. The last training interval processed 60.3 examples/s. All matched arms use the same development-selected SFT snapshot. The 70-hour guard returned zero and the final step matches the exported state. [Details](TASK-004_exp3_medgemma.md).

## Choose mg4_sft_acl_v1 step 2643 for all matched arms · 2026-12-16T22:38:43Z

The selected initialization is **mg4_sft_acl_v1 at step 2643**. The earlier checkpoint had to improve five-way development balanced accuracy over step 2,643 and remain below 1% unparsed in every panel. [Details](TASK-004_exp3_medgemma.md).

## Register the selected MedGemma SFT evaluation · 2026-12-16T22:38:49Z

The evaluation ID mg4_sft_acl_v2 points to mg4_sft_acl_v1 at update 2,643, with adapter SHA-256 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. The physical source completed 2,643 updates under its original guard. No extra training or duplicate checkpoint was created. Use the same adapter for SFT-Only and both fresh 600-step GRPO runs. All choices used the retained development cases. [Details](TASK-004_exp3_medgemma.md).

## Start mg4_sft_acl_v2 clinical evaluation · 2026-12-16T22:38:58Z

All eight evaluation ranks are launching for medgemma_4b at the 2,643-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Verify mg4_sft_acl_v2 clinical endpoints · 2026-12-16T22:52:54Z

The MedGemma-4B SFT-Only evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Start mg4_outcome_acl_v2 · 2026-12-16T22:53:08Z

Four generation ranks and four ZeRO-2 optimizer ranks started outcome using medgemma_4b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 4,864 padded tokens per minibatch. The length cap and optimizer batch are unchanged. [Details](TASK-004_exp3_medgemma.md).

## mg4_outcome_acl_v2 step=3 elapsed=0.079h · 2026-12-16T22:58:11Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 29.41 GiB on the reported rank. Elapsed time is 285.9 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp3_medgemma.md).

## Audit eight-card utilization through 2026-12-16T23:07Z · 2026-12-16T23:07:48Z

On all eight cards the latest time-weighted hour spans 71.93–75.40% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Check the input contracts for an engine-matched VGRefine comparison · 2026-12-16T23:11:08Z

The registered VGRefine row uses Transformers. The common SFT row uses vLLM. To quantify the contribution of that difference, the executor will repeat the attention model's 39,151 structured requests on the same adapter and Transformers backend with the intervention disabled. All 56 rank configurations, the original head digest and the SFT revision passed the input checks. This diagnostic was specified after the primary Qwen results. It follows the four core experiments and will remain outside the registered leaderboard. No checkpoint, head ranking or parameter will depend on its results. [Details](TASK-004_exp2_external.md).

## mg4_outcome_acl_v2 step=200 elapsed=0.444h · 2026-12-16T23:20:06Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 32.38 GiB on the reported rank. Elapsed time is 1599.1 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved. [Details](TASK-004_exp3_medgemma.md).

## mg4_outcome_acl_v2 step=400 elapsed=0.806h · 2026-12-16T23:41:50Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 32.63 GiB on the reported rank. Elapsed time is 2902.8 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved. [Details](TASK-004_exp3_medgemma.md).

## mg4_outcome_acl_v2 step=600 elapsed=1.163h · 2026-12-17T00:03:20Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 32.63 GiB on the reported rank. Elapsed time is 4186.9 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. [Details](TASK-004_exp3_medgemma.md).

## Start mg4_outcome_acl_v2 clinical evaluation · 2026-12-17T00:03:37Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Audit eight-card utilization through 2026-12-17T00:07Z · 2026-12-17T00:07:55Z

On all eight cards the latest time-weighted hour spans 69.83–85.60% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 62.33%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Verify mg4_outcome_acl_v2 clinical endpoints · 2026-12-17T00:17:35Z

The MedGemma-4B Outcome-GRPO 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Start mg4_cvc_acl_v3 · 2026-12-17T00:17:46Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using medgemma_4b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 4,864 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is mg4_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation. [Details](TASK-004_exp3_medgemma.md).

## mg4_cvc_acl_v3 step=3 elapsed=0.067h · 2026-12-17T00:22:04Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 29.43 GiB on the reported rank. Elapsed time is 240.8 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved. [Details](TASK-004_exp3_medgemma.md).

## mg4_cvc_acl_v3 step=37 elapsed=0.176h · 2026-12-17T00:28:37Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 37/600. Peak policy memory reached 32.40 GiB on the reported rank. Elapsed time is 632.9 seconds. The run has sampled 1,184 prompts and 9,472 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 3c9fd27d23ce1cc50754afba652a1931993f07cbb437cf474bee1e7c02528402. All four queued rollouts are saved. [Details](TASK-004_exp3_medgemma.md).

## Record the local pause wrapper error after step 37 · 2026-12-17T00:29:00Z

The local orchestration wrapper failed its optional hold branch after a successful checkpoint. The four generation ranks and trainer returned zero. The guard and synchronized training state both show CHECKPOINTED at update 37. The local indentation is corrected. Verification of the queued rollout precedes resumption. [Details](TASK-004_exp3_medgemma.md).

## Save MedGemma CVC queues before rebalancing frozen scoring · 2026-12-17T00:29:06Z

I held MedGemma CVC at update 37 to rebalance frozen verification across the four generation and four policy ranks. All five worker processes returned zero. All four queued groups of 64 continuations, policy and reference scores, verification partitions and optimizer states are present. The checkpoint guard reports CHECKPOINTED. No update will be discarded or repeated. [Details](TASK-004_exp3_medgemma.md).

## Start mg4_cvc_acl_v3 · 2026-12-17T00:29:15Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using medgemma_4b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 4,864 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is mg4_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation. This continues the verified optimizer and queue checkpoint. After the previously generated queue, only the sixth frozen scoring microbatch changes location. Both devices keep identical batch shapes and evidence inputs. [Details](TASK-004_exp3_medgemma.md).

## mg4_cvc_acl_v3 step=37 elapsed=0.176h · 2026-12-17T00:29:21Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 37/600. Peak policy memory reached 32.40 GiB on the reported rank. Elapsed time is 632.9 seconds. The run has sampled 1,184 prompts and 9,472 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 3c9fd27d23ce1cc50754afba652a1931993f07cbb437cf474bee1e7c02528402. All four queued rollouts are saved. [Details](TASK-004_exp3_medgemma.md).

## Verify exact MedGemma scoring after moving one frozen microbatch · 2026-12-17T00:36:18Z

All four ranks checked 476 adapter tensors on restoration. Step 38 consumed the four saved queues with the original placement. Step 39 replayed the newly distributed verifier scores on all four optimizer ranks. Maximum absolute error was exactly zero. The first 64 prompt batches, SFT digest and snapshot indices all match the Outcome schedule. [Details](TASK-004_exp3_medgemma.md).

## Rebuild Qwen plots from numerical summaries · 2026-12-17T00:43:53Z

The offline reader reproduced the Qwen scaling plot and the frozen operator panel from aggregate values with identical PNG digests. The additional first-response plot includes all 24 paired clinical changes against Outcome. It shows improvements as well as declines, with descriptive 95% intervals. The provisional numeric digest is 400f0769eff2ad5892e439983a40502d2beaa1848abc0316d51cd83b2734b86e. The final report will include both backbones and a public block of measured values. The private images in Fig. 4 are excluded. [Details](TASK-004_exp3_votes.md).

## mg4_cvc_acl_v3 step=200 elapsed=0.644h · 2026-12-17T00:57:36Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 33.62 GiB on the reported rank. Elapsed time is 2319.0 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved. [Details](TASK-004_exp3_medgemma.md).

## Audit eight-card utilization through 2026-12-17T00:58Z · 2026-12-17T00:58:28Z

On all eight cards the latest time-weighted hour spans 61.46–70.68% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 61.42%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Check the inference protocol across every Qwen endpoint before adding MedGemma · 2026-12-17T01:12:49Z

The 24 Qwen clinical comparisons all reproduce their original first-answer estimates. The exploratory probability for the Derm7pt balanced accuracy change is 0.012470 before adjustment. The final analysis applies a single Holm correction across all 48 Qwen and MedGemma comparisons. The Qwen preflight contains no corrected decisions. This sensitivity analysis was designed after seeing the Qwen clinical results. No predictions, checkpoints or endpoints will change. [Details](TASK-004_uncertainty.md).

## Audit eight-card utilization through 2026-12-17T01:17Z · 2026-12-17T01:17:48Z

On all eight cards the latest time-weighted hour spans 63.29–76.73% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 61.19%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3614.65 s on GPU 0, from 2026-12-17T00:17:35Z through 2026-12-17T01:17:49Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Reconcile the archived filtered run with its stop record · 2026-12-17T01:25:58Z

The top-level stop record and the filtered campaign have marked the old sensitivity run as retired since the pivot. One nested training summary still displayed its previous in-progress snapshot from step 600. I moved that audit under earlier_audit and recorded the actual final files from step 799. The training guard confirms SIGTERM, zero trainer exit, four queued shards, four RNG files and four optimizer shards. Both the parent campaign and the nested run prohibit resumption. The next-run list now follows the remaining ACL stages.

Only file metadata and hashes were read. No filtered training, model replay or evaluation was started. The calibrated MedGemma run continues independently.

## mg4_cvc_acl_v3 step=400 elapsed=1.128h · 2026-12-17T01:26:38Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 33.62 GiB on the reported rank. Elapsed time is 4061.1 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved. [Details](TASK-004_exp3_medgemma.md).

## mg4_cvc_acl_v3 step=600 elapsed=1.580h · 2026-12-17T01:53:51Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 33.62 GiB on the reported rank. Elapsed time is 5689.5 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. [Details](TASK-004_exp3_medgemma.md).

## Start mg4_cvc_acl_v3 clinical evaluation · 2026-12-17T01:54:11Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately. [Details](TASK-004_exp2_clinical.md).

## Training claim replay for mg4_cvc3c · 2026-12-17T01:54:14Z

This post-update check uses explicit training annotations. No clinical test labels or development scores participate. The policy, pilot ranking and final adapter selection are unaffected. Positive credit for contradicted claims is a failure mode. A missing label cannot establish falsity. Derm1M supplies only positive annotations. The AUC excludes unknowns and gives half credit for ties. A dash means that only one class or no labels were available. Counts include repeated observations from the same image. [Details](TASK-004_exp2_claims.md).

## Isolate the process contribution for mg4_cvc3c · 2026-12-17T01:54:40Z

After scaling within each prompt, 3,241/4,547 (71.28%) of contradicted present claims and 5,084/7,175 (70.86%) of contradicted absent claims in mg4_cvc_acl_v3 receive positive process credit. These are local terms on observation spans. The sign of the entire policy update also depends on terminal rewards, gating and the policy objective. [Details](TASK-004_exp2_claims.md).

## Measure recurrence and scaling of errors in mg4_cvc_acl_v3 · 2026-12-17T01:58:09Z

Post hoc training audit for mg4_cvc_acl_v3. Positive local credit reached 3,241/4,547 (71.28%) of false present occurrences and 5,084/7,175 (70.86%) of false absent occurrences. After averaging within each distinct case, concept and polarity the counts were 230/628 (36.62%) and 230/540 (42.59%). The promotion test was limited to pilot A. The completed policy sampled a different distribution. No intervention, checkpoint or held-out prediction was changed. [Details](TASK-004_exp2_claims.md).

## Audit eight-card utilization through 2026-12-17T01:58Z · 2026-12-17T01:58:12Z

On all eight cards the latest time-weighted hour spans 69.51–80.57% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 61.19%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4528.55 s on GPU 0, from 2026-12-17T00:17:35Z through 2026-12-17T01:33:03Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Verify mg4_cvc_acl_v3 clinical endpoints · 2026-12-17T02:08:08Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp2_clinical.md).

## Paired DDI errors for MedGemma-4B · 2026-12-17T02:08:24Z

On the 171 malignant DDI images, MedGemma-4B CVC corrected 16 Outcome-GRPO errors and lost 9 previously correct decisions. The corresponding counts in V–VI were 4 and 4 of 48. The difference in recall changes between V–VI and I–IV was -5.69 [-18.90, +7.27] percentage points. [Details](TASK-004_ddi_pairs.md).

## Derm7pt diagnosis trace audit for mg4 · 2026-12-17T02:08:29Z

The medgemma_4b CVC policy asserted 706 correct distinct findings out of 2,765 possible in the 395 first-pass Derm7pt diagnosis traces. The difference against Outcome-GRPO was -8.57 [-9.55, -7.59] percentage points with a 95% paired interval. The joint diagnosis and three-finding difference was -36.46 [-41.01, -31.90] points. [Details](TASK-004_diagnostic_observations.md).

## Audit MedGemma-4B core paired comparisons · 2026-12-17T02:08:38Z

Paired contrasts use the first unconstrained structured generation on MedGemma-4B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027. [Details](TASK-004_exp3_medgemma.md).

## Start mg4_outcome_acl_v2 vote evaluation · 2026-12-17T02:08:41Z

All eight evaluation ranks are launching for medgemma_4b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification. [Details](TASK-004_exp3_votes.md).

## Account for all 48 paired first-answer comparisons · 2026-12-17T02:16:47Z

At a joint Holm threshold of 0.05 across 48 measures, 1 differences favored CVC and 10 favored Outcome. For Derm7pt balanced accuracy, Qwen and MedGemma had adjusted p values of 0.423980 and 1.000000. The complete analysis recovered every Qwen preflight value and every original clinical point estimate. This is an exploratory analysis of the frozen policies. [Details](TASK-004_uncertainty.md).

## Verify mg4_outcome_acl_v2 vote endpoints · 2026-12-17T02:17:33Z

The MedGemma-4B Outcome-GRPO 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp3_votes.md).

## Start mg4_cvc_acl_v3 vote evaluation · 2026-12-17T02:17:43Z

All eight evaluation ranks are launching for medgemma_4b with 16 nested stochastic continuations for each of 720 MedThinkVQA and 395 Derm7pt questions. Conditional retries are disabled for the stochastic samples. Prefix IDs and sampled token IDs stay local for independent verification. [Details](TASK-004_exp3_votes.md).

## Verify mg4_cvc_acl_v3 vote endpoints · 2026-12-17T02:26:48Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 Maj evaluation verified 17,840 generated responses, 16 shards and 10 score rows. All structured unparsed rates are below 1%. [Details](TASK-004_exp3_votes.md).

## Verify MedGemma-4B CVC-TTS scaling · 2026-12-17T02:37:02Z

The MedGemma-4B verifier scored 42,535 observations from 17,840 draws with the frozen editor and matched domain-specific binary verification prompts. All 1,115 questions contribute to every point. N=1 agrees exactly with majority on the same trace. The terminal reference is the 600-update CVC policy. The two frozen SFT margins and the frozen base FiLM shift use the same checkpoint hashes as training. All sixteen input files and their generation manifests were verified against the original ordered samples. [Details](TASK-004_exp3_votes.md).

## Audit MedGemma-4B scaling paired comparisons · 2026-12-17T02:37:18Z

For MedGemma-4B we resampled 10,000 sets of complete questions with all three decisions and all five budgets kept together. Percentages are accuracies and differences are in percentage points with paired percentile intervals. The two CVC decisions use identical sampled traces. [Details](TASK-004_exp3_votes.md).

## Explain matched CVC vote changes for MedGemma-4B · 2026-12-17T02:37:31Z

At 16 draws on MedThinkVQA, weighting changed 17/720 predictions, with 2 gains and 6 losses. Of the changes, 6 occurred on a tie for the top count. At 16 draws on Derm7pt, weighting changed 0/395 predictions, with 0 gains and 0 losses. Of the changes, 0 occurred on a tie for the top count. [Details](TASK-004_exp3_votes.md).

## Measure matched training and voting costs for acl · 2026-12-17T02:40:46Z

All reported training arms used the same ordered 19,200 prompts and 153,600 samples in 600 updates. The eight-card timer includes model loading, validation, checkpoint writing and shutdown. The Occlusion and MedGemma CVC timers each add both guard intervals and exclude the intervening pause. The latter includes the second load and the verifier placement replay. Shared Stage 1, SFT, verifier development, pilots and clinical evaluation are outside this incremental comparison. [Details](TASK-004_compute.md).

## Release numerical plot inputs for offline reproduction · 2026-12-17T02:40:50Z

Figures 2, 3 and S1 can be regenerated from the two repositories with Python, Matplotlib and NumPy. The inputs contain aggregate values only. This export produced the same PNG digests for both editor panels and for the combined scaling plot as the original server renders. Figure S1 gives all 48 paired first-pass clinical changes, including adverse and null differences. [Details](TASK-004_plot_data.md).

## Reconcile the original and calibrated experiment matrix references · 2026-12-17T02:43:11Z

The ledger audit passed on the current matrix. The final report preview then caught an outdated pointer in STATE. It still named the design before Feedback 003. The preview stopped at the following assertion. [Details](TASK-004_exp2_policies.md).

## Measure duplicate process credit within diagnostic answers · 2026-12-17T02:45:21Z

Each of 395 MedGemma CVC answers repeated one signed finding and had fewer than three distinct signed claims. None of the 395 Outcome answers did. This explains why the three-finding joint measure is zero for MedGemma CVC. During training 7,945 of 8,182 extra occurrences received positive process credit. Of 540 extra occurrences contradicted by training annotations, 434 received positive process credit. These figures describe an association. They cannot identify the cause of repetition. [Details](TASK-004_diagnostic_observations.md).

## Verify every registered numerical result and round-trip aggregate figures · 2026-12-17T02:47:58Z

The final numerical audit passed on the calibrated matrix. It reconciled 340 new rows with 760 prediction shards and 961,122 predictions. It separately checked 67,546 edited readouts, 35,680 verified draws and three direct retries. These are overlapping stages, not independent sample counts. First structured answers remain the primary clinical comparison. Only three of 430,661 were unparsed. [Details](TASK-004_exp4_examples.md).

## Reproduce controlled qualitative flips and verify local Fig. 4 · 2026-12-17T02:53:13Z

The blind sweep evaluated all eligible controls before the independent label join. Both selected illustrations reproduced in a batch of three. The masks and original images stay on the host. [Details](TASK-004_exp4_examples.md).

## Audit eight-card utilization through 2026-12-17T02:59Z · 2026-12-17T02:59:05Z

On all eight cards the latest time-weighted hour spans 66.94–70.03% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 61.19%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4528.55 s on GPU 0, from 2026-12-17T00:17:35Z through 2026-12-17T01:33:03Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Fix the alternative-axis check for the two existing illustrations · 2026-12-17T03:03:19Z

The selected lesion and chest illustrations, model parameters, prompts and primary tables are fixed. The first comparison used the next concept alphabetically. A post-hoc check will replace that concept with every alternative under the same direction. Evaluate all 2,765 eligible lesion requests and 583 eligible radiographic requests. Keep the 1,323 and 570 previously coherent requests in their original denominators. Report the target flip minus the mean over other axes and count flips where every other axis preserves the original. No example will be changed after this check. [Details](TASK-004_exp4_examples.md).

## Separate engine and attention differences for VGRefine · 2026-12-17T03:05:56Z

Switching the SFT evaluation from vLLM to Transformers changed 229 of 39,151 decisions. Enabling the VGRefine attention intervention under Transformers changed 269. The corresponding changes in Derm7pt balanced accuracy were +0.49 [+0.00, +1.17] and +0.85 [-0.79, +3.55] percentage points. This supplementary replay uses the selected Qwen adapter. It leaves the primary results unchanged. [Details](TASK-004_exp2_external.md).

## Stop the supplementary control sweep at its first response unpacking error · 2026-12-17T03:09:14Z

The additional full control sweep failed in the first batch while consuming a generation record. No accepted result has changed. The completed single-control examples and VGRefine comparison remain intact. [Details](TASK-004_exp4_examples.md).

## Retry the supplementary comparison with three-field generation records · 2026-12-17T03:16:21Z

The generator returns text, finish reason and length. The supplement now reads all three fields. The original run wrote zero complete groups on any rank. The four targeted regression tests passed for each of four cohorts, including a full structured mock generation. Retrying the same experiment on all eight cards with unchanged selection hashes. [Details](TASK-004_exp4_examples.md).

## Check the recovered panel generation on all eight ranks · 2026-12-17T03:23:32Z

The repaired all-axis comparison has written 245 complete lesion panels across all eight ranks. The first invocation failed before writing any complete panel. Its original log is retained. The updated full suite passes 374 tests in each of four configurations. The engine control and all matched training and clinical endpoints are complete. The remaining work is the control comparison and final freeze. [Details](TASK-004_exp4_examples.md).

## Compare the two fixed illustrations with every other trained axis in each domain · 2026-12-17T03:31:43Z

On Derm7pt the free-answer flip rate minus the mean across alternative concepts was +0.63 [+0.11, +1.20] points. 12 of 1323 requests changed in the intended direction while retaining the original answer under every other intervention. On IU-Xray the free-answer flip rate minus the mean across alternative concepts was +48.18 [+44.58, +51.79] points. 252 of 570 requests changed in the intended direction while retaining the original answer under every other intervention. [Details](TASK-004_exp4_examples.md).

## Audit eight-card utilization through 2026-12-17T03:33Z · 2026-12-17T03:33:16Z

On all eight cards the latest time-weighted hour spans 57.13–58.89% utilization. The longest sampled interval continuously below 70% on any card was 618.37 s. The lowest complete rolling hour since the pivot was 55.04%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5076.91 s on GPU 1, from 2026-12-17T02:08:40Z through 2026-12-17T03:33:17Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-004_gpu.md).

## Freeze 340 ACL rows and two controlled illustrations with mixed clinical outcomes · 2026-12-17T03:40:38Z

The frozen run covers 340 TASK-004 metric rows. CVC minus Outcome changed Derm7pt balanced accuracy by +6.02 points on Qwen3.5-9B and +4.40 on MedGemma-4B. The independent Stage 1 checks passed in both families. Across 430,661 first structured answers, 3 were invalid. The largest invalid fraction in a single panel was 0.2532%. The structured parsing gate was met. [Details](TASK-004_final_tables.md).
