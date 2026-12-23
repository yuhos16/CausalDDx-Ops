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

## Flag the Qwen sign reversal for Phase I reporting · 2026-12-23T05:19:22Z

The [Qwen replications](TASK-022_report.md) do not support a consistent benefit for Absent Injection. The estimated Visual ΔP relative to the fixed Outcome reference is positive in 2027 and 2028 and negative in 2029. Present Erasure is positive in all three runs. Please report this sign reversal alongside the three-seed summary. MedGemma follows the locked schedule.

### Qwen Visual ΔP relative to Outcome

The table gives percentage points on each pair's common-correct subset. Each entry gives the estimate, the paired 95% interval and sample size. The intervals describe variation within a seed. Each comparison reuses the same Outcome reference and the eligible examples can differ across runs.

| Seed | All | Absent Injection | Present Erasure |
| --- | --- | --- | --- |
| 2027 | +14.28 [+12.04, +16.50] (n=264) | +16.06 [+13.15, +18.91] (n=150) | +17.06 [+12.25, +21.66] (n=54) |
| 2028 | +7.17 [+5.13, +9.25] (n=280) | +3.55 [+0.82, +6.52] (n=156) | +25.58 [+21.42, +29.76] (n=43) |
| 2029 | -1.45 [-4.08, +1.13] (n=271) | -5.21 [-8.18, -2.29] (n=153) | +15.57 [+5.78, +26.19] (n=43) |
| Mean ± sample SD | +6.67 ± 7.88 | +4.80 ± 10.69 | +19.40 ± 5.40 |

The three-seed summary weights each run equally. This is retrospective reporting on previously reviewed panels. Blind judging covers the locked 2027 adapters only. The result changes no model choice, threshold, run allocation or judging request.

## mg4_cfbind_obs_noproc_g015_v3 step=3 elapsed=0.070h · 2026-12-23T05:23:51Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.43%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,598 tokens. Mean update time was 21.80 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 67b1381886881733fa4f2c42eb0f3ca396d4316124f7c52d06d46749fb35b0e6. Snapshot 2437f668507da5db3cb6ad17f1d23b39bb1e58e2ebe8e2ff6790fd1e28313530 across 17 files. Audit c514482c34564000a0896c7d3904c2b923487878fe8df0b4f2c58ba540a48686. Signed rank receipts 0470252aa868fcf293eb270b6734862b123432957aa79bff65420cf545e62b9c.

The independent receipt calculation verified 1,292 directed observations, 2 repeated observations, 0 attenuated responses and 324 cited and placebo comparisons. Positive unscaled contrasts occurred on 94 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.354379, mean placebo minus cited log probability -0.017936, active fraction 0.960000, and mean squared placebo drift 0.126233. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 324 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Isolate a pre-inference port conflict to the affected rank · 2026-12-23T05:26:42Z

A rendezvous conflict during the Qwen clinical pass left one GPU waiting for the other seven workers to finish before recovery. For TASK-023, the supervisor can retry one affected clinical worker immediately on its assigned GPU. This applies only to a failed distributed socket bind before the worker has written any panel metadata or predictions.

The existing launcher sets each worker's environment. The retry requires a new EADDRINUSE diagnostic from the failed process and uses exactly the original arguments. Eight CPU checks covered prior log entries, other failures, termination, saved output and repeated failure. The worker commands and environments matched the original launcher for all eight ranks. A CPU process test simulated one early failure and produced eight distinct outputs with one retry. Training, model selection, first-answer accounting and the 70-hour guard are unchanged.

## mg4_cfbind_obs_noproc_g015_v3 step=92 elapsed=0.547h · 2026-12-23T05:52:30Z

Verified 92 optimizer updates and 23,552 sampled responses. Mean training accuracy was 74.07%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,425,543 tokens. Mean update time was 19.35 seconds. Highest policy allocation was 32.15 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 919d6631d09f98e5fbeacbbb6419b5bbb8b24b234425867fe585aff44ec04795. Adapter e3478d083328c7c955dbf99845f6f40cfb5ce160e15d3bc46dc2bc3ac6d9c7e7. Snapshot 2677a85e64f5bc872716d0aa599b005742aa66f06f653865c67d15494a8a5876 across 17 files. Audit e4b97c0d56d40841a4f544e6ee257d0f88485404c6d9e967ab3777c33fcd14b9. Signed rank receipts 12b3fedb71058da5daf8be84864db6267f5a4ba7daa02d238f68e896f047488f.

The independent receipt calculation verified 39,760 directed observations, 26 repeated observations, 0 attenuated responses and 9,385 cited and placebo comparisons. Positive unscaled contrasts occurred on 924 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.360961, mean placebo minus cited log probability 0.040793, active fraction 0.938139, and mean squared placebo drift 0.462337. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 9,385 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_noproc_g015_v3 step=179 elapsed=1.023h · 2026-12-23T06:21:05Z

Verified 179 optimizer updates and 45,824 sampled responses. Mean training accuracy was 75.13%, with 3 invalid traces and 0 at the token limit. The ranks generated 2,765,751 tokens. Mean update time was 19.51 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 26d78cc64c8c1012f293001de7d04ef49a9ad5ab7ed6e746a890798805e9d8f6. Adapter a3ceb0c7f2c4a6b14386841a0ece6271938183e3b31a1b0c2714edd24053dcde. Snapshot e28e7b5cb80cdbe10a98235eada998538102453c3d00b8527b2565402ed106c5 across 17 files. Audit c71e2611bfe0ba9c5ee338595eb1592b0c74685a9453434ebbbc01afe286c53c. Signed rank receipts fe62bd8d347761ac31bed426bd91068c937b98d2e960dedfd61830ea23927576.

The independent receipt calculation verified 77,141 directed observations, 55 repeated observations, 0 attenuated responses and 18,694 cited and placebo comparisons. Positive unscaled contrasts occurred on 1,933 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.359220, mean placebo minus cited log probability 0.100962, active fraction 0.928291, and mean squared placebo drift 0.782834. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 18,694 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_noproc_g015_v3 step=200 elapsed=1.140h · 2026-12-23T06:28:08Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 75.24%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,087,803 tokens. Mean update time was 19.55 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 37942cd505b62ac2cc7ceb64bd7123b5e26e4a965f8775f3babb60dbbbe23c7e. Snapshot 955d6f0f5684d4feac89643ea2aa679a055a2dce31a528addabd0eec31ce1aba across 17 files. Audit eeaf2d4ecd2b1059952e91e12a1334c22d945a1846c2f8a08ec60b3a5a9f5f61. Signed rank receipts cce79418ddfb7e7b7c97b2c8f08476dc29c22822f82514bf9446ae6e04010cbd.

The independent receipt calculation verified 86,112 directed observations, 60 repeated observations, 0 attenuated responses and 20,971 cited and placebo comparisons. Positive unscaled contrasts occurred on 2,386 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.359549, mean placebo minus cited log probability 0.114229, active fraction 0.926697, and mean squared placebo drift 0.867465. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 20,971 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_noproc_g015_v3 step=287 elapsed=1.618h · 2026-12-23T06:57:15Z

Verified 287 optimizer updates and 73,472 sampled responses. Mean training accuracy was 75.82%, with 6 invalid traces and 0 at the token limit. The ranks generated 4,429,148 tokens. Mean update time was 19.60 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5a56acc4ae90423f8876827826821934567fe78edba7881408f72e1665bfd9dd. Adapter 0025157286d0daecdcb5865794e6534745c0f21351ca022a470be1bc1897ec35. Snapshot 7bbb659efefb45d2a097959b93219e90eca5bb9748df405bd6fb9b7a3a62437b across 17 files. Audit 6e956dbc2ff6a66005a126e08616ae11dc8d7aeb0536c2254c4ccd89b4ccaa81. Signed rank receipts c688d1bf599196c71d7699fc25b70eb28022ff36e1a442d7c921d92622301d14.

The independent receipt calculation verified 123,609 directed observations, 79 repeated observations, 0 attenuated responses and 30,430 cited and placebo comparisons. Positive unscaled contrasts occurred on 5,082 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.357316, mean placebo minus cited log probability 0.109432, active fraction 0.924677, and mean squared placebo drift 0.840825. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 30,430 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## TASK-024 row 11 needs a controller correction before MedGemma S-Only inference · 2026-12-23T06:57:59Z

Controller action requested for TASK-024 row 11. The supplied digest for mg4_sonly_ont_v2 matches step 3 exactly. The TASK-019 clinical endpoint and TASK-020, TASK-021 and TASK-023 controls use step 600. Please confirm the step-600 digest in a FEEDBACK correction before inference for this control. All nine other adapter digests matched. TASK-023 continues on schedule.

| Source | Step | Adapter SHA-256 |
| --- | --- | --- |
| TASK-024 row 11 and local early checkpoint | 3 | d7abe69d9804361e45b835d0968ff4f6b504d0964ba9d9468418ac220caf2bc2 |
| [TASK-019 final control](TASK-019_cfbind_v2_details.md) and local endpoint | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |

Both canonical adapters are verified under FEEDBACK/028. Phase I is locked. TASK-018 is closed to further spending with 42,418 settlements, CNY 188.48080260 settled, CNY 31.94880000 quarantined, and zero peak admissions. Preserve ties and show W / T / L alongside paired Clinical Scores in v3. Preserve all Qwen seeds including the 2029 sign reversal. Single-seed point contrasts alone cannot establish a statistically significant interaction or identify what caused that reversal.

TASK-024 supersedes the paused roster for TASK-014. The preparation covers 14 policies on seven benchmarks under the prespecified raw prompt with a VQA-RAD structured diagnostic. It reuses eight pairs of TASK-012 archives. No inference starts before TASK-023 closes. The disputed control stays on hold for explicit reconciliation. Preserve v2 and the writing guidelines until TASK-025.

## Verify the transfer inventory and queue TASK-024 behind TASK-023 · 2026-12-23T07:13:06Z

The detached supervisor has queued TASK-024 after TASK-023. It will use 62,240 prior raw first answers and issue 138,408 new generations, including 6,314 structured VQA-RAD diagnostics. The disputed MedGemma S-Only control runs last and remains blocked pending the row 11 correction. No transfer inference has started.

All 6,101 new inputs, 128 archived rank files, four model layouts, and the 65 frozen paper files and writing guidelines passed offline verification. The exact allocation dry run covered 82 new cells and 16 archive cells. A temporary counting fixture served only to exercise the plan reader. The real GPU overlap screen will run when TASK-023 closes. No evaluation predictions or estimates were created.

The isolated comparison and transition suite passed all 116 tests. The ACL regression suite passed 1,910 tests. Each of the three other configurations passed 1,909 with one skip. Each backbone has five fixed paired contrasts, including both process-only controls against their own locked endpoints. Approval checks exclude the early step-3 adapter. The staged code remains outside the active checkout until the prior study finishes.

## mg4_cfbind_obs_noproc_g015_v3 step=374 elapsed=2.094h · 2026-12-23T07:25:21Z

Verified 374 optimizer updates and 95,744 sampled responses. Mean training accuracy was 76.15%, with 7 invalid traces and 0 at the token limit. The ranks generated 5,754,470 tokens. Mean update time was 19.61 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 6bcf9d90f27225d6d56950a0d14e78d6e7ad951a3354603cf0df6e55bbaa7358. Adapter e5f43ea4a802332b3de70f8e3c2ab760af2910874f708710f94f1dd6116eec0d. Snapshot 08728068f225c3c375a482d85bb7bb312a0d14103ab48e4a52b2724579a9d0be across 17 files. Audit 2351e175ad3fe91cea11b67e431d159951128e5770ec6d64b42999d7eef437b9. Signed rank receipts 7ab3d9bc6964538ba4aebd7300cf88f11edb7fd77a391b3d2b6d3ad22f05dfdb.

The independent receipt calculation verified 160,277 directed observations, 94 repeated observations, 0 attenuated responses and 39,904 cited and placebo comparisons. Positive unscaled contrasts occurred on 6,141 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.355614, mean placebo minus cited log probability 0.106565, active fraction 0.928180, and mean squared placebo drift 0.907884. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 39,904 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_noproc_g015_v3 step=400 elapsed=2.237h · 2026-12-23T07:33:56Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 76.27%, with 7 invalid traces and 0 at the token limit. The ranks generated 6,149,528 tokens. Mean update time was 19.63 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 4d50109cddfca35d6a1df28dc64b87dfa4ecfbe1d30aa06055beb4c00dd23b2f. Snapshot 972358eb533186bd0d040f3e6b11e435a6cee9aafbfd198be14bb1629af669f3 across 17 files. Audit 79750d4c9d27f18fa65b7f92589488e38da8abc17f388f76c57791bf2a76b4ef. Signed rank receipts 3a09ee3f1afeeff7243f27b6dacf92dac10f11c75dc12961fe06f789659b0575.

The independent receipt calculation verified 171,203 directed observations, 99 repeated observations, 0 attenuated responses and 42,755 cited and placebo comparisons. Positive unscaled contrasts occurred on 6,341 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.356807, mean placebo minus cited log probability 0.098607, active fraction 0.928743, and mean squared placebo drift 0.911777. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 42,755 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_noproc_g015_v3 step=486 elapsed=2.711h · 2026-12-23T08:02:26Z

Verified 486 optimizer updates and 124,416 sampled responses. Mean training accuracy was 76.50%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,453,461 tokens. Mean update time was 19.66 seconds. Highest policy allocation was 32.64 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 6d9a9e99a40c430fd629dc9fa9c5b89f3f76466201c23bf687b7bc3f2dcf5ec0. Adapter 954c23f92763a7764f5e6cf78ff0444ce849dd8f7c26fc886b501dcb24f8156d. Snapshot 6dd484868a5aa31dbfbc11b786912c797fb388521b6b4f1b19dfca6aba9d71ec across 17 files. Audit b186029bc319d52185e3c1d366da37a29fb8bb314b3a528a9f22a4bf7f8461eb. Signed rank receipts 4949a4ddfb1d05418ddcb9613749c9ba7fc39592a0b97344c5ef73cc23cb5124.

The independent receipt calculation verified 207,073 directed observations, 116 repeated observations, 0 attenuated responses and 52,139 cited and placebo comparisons. Positive unscaled contrasts occurred on 7,240 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.357684, mean placebo minus cited log probability 0.096992, active fraction 0.928004, and mean squared placebo drift 0.934850. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 52,139 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Verify the Phase I lock at 16:00 CST and preserve the small blind-score interval · 2026-12-23T08:03:14Z

At the 16:00 CST milestone, the two canonical seed-2027 step-600 adapters matched the controller hashes. All 65 paper files and the writing guidelines matched their frozen digests. TASK-018 remains closed. The MedGemma replication is running under the separate Phase II release.

For the v3 blind evaluation table, retain enough decimal places to distinguish a near-zero lower bound from zero. Qwen versus S-Only Ont has a paired Clinical Score difference of +0.016389 [+0.000130, +0.033169] on the 1–5 scale. The win, tie and loss counts are 265, 1,483 and 174, respectively. The 13.79% win rate includes ties in its denominator. The five pointwise intervals exclude zero before rounding. No multiplicity-adjusted inference is implied. The [blind evaluation report](TASK-018_a2_blind_judge.md) retains the case coverage and subgroup results.

The immutable adapters were designated after earlier panels had been reviewed. Three-seed summaries quantify sensitivity on these panels. They cannot be described as independent confirmation on an untouched test set.

## Apply FEEDBACK/029 and queue the four v2 runs after factorial forensics · 2026-12-23T08:30:38Z

FEEDBACK/029 supersedes the second and third MedGemma seeds before launch. The 2027 factorial run will finish all 600 updates, the seven panels, paired comparisons, prefix verification and polarity-sliced forensics. The detached supervisor has withdrawn the transfer queue. TASK-024 is paused until new endpoints are released. The step-600 MedGemma S-Only correction is registered.

TASK-025 now takes priority. The prespecified sequence is MedGemma Obs 0.045 and 0.075, followed by Qwen Direct 0.045 and 0.030. Only this study may use the expanded Derm1M placebo pool and the wider bounded loss. The new doses and reader settings are hypotheses. Actual activation, absent and present effects, missing observations and non-improvements will all be reported. No external supervision or additional API call is authorized.

Keep the two Phase I checkpoints as frozen retrospective references. The controller has seen earlier test results. The next table uses the same cohorts and cannot support an untouched confirmatory claim. No test result drives selection, early stopping, threshold fitting or calibration. Any operating point estimated from a test ROC is descriptive and cannot establish clinical safety or the number of biopsies avoided.

## mg4_cfbind_obs_noproc_g015_v3 step=573 elapsed=3.189h · 2026-12-23T08:31:10Z

Verified 573 optimizer updates and 146,688 sampled responses. Mean training accuracy was 76.82%, with 10 invalid traces and 1 at the token limit. The ranks generated 8,777,012 tokens. Mean update time was 19.67 seconds. Highest policy allocation was 32.64 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 0de8a28b195e3f8ffb4d9538b3bcfbf61c4ff5d61e971e58d929e1dd4da1c7a5. Adapter d6e609e68bb3cb07cc8132eb555ddb7a59433972cc79a0004325c0032ef120a4. Snapshot 77964edb145df8b5b25a602d08f5c6883200aa1d0a18edef7789b320fcee31bf across 17 files. Audit c32ea8bd6b708934e9405fa8a97159281df24dd204fbaef2ba5d23d8151eefd0. Signed rank receipts 1f70a9179eb9871fafc1c456ecb332ad5bdcffdeb680720980fd278670340d69.

The independent receipt calculation verified 243,429 directed observations, 137 repeated observations, 0 attenuated responses and 61,722 cited and placebo comparisons. Positive unscaled contrasts occurred on 8,023 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.360585, mean placebo minus cited log probability 0.092006, active fraction 0.929234, and mean squared placebo drift 1.441693. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 61,722 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_noproc_g015_v3 step=600 elapsed=3.338h · 2026-12-23T08:40:01Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 76.93%, with 10 invalid traces and 1 at the token limit. The ranks generated 9,184,340 tokens. Mean update time was 19.67 seconds. Highest policy allocation was 32.64 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 42b7226cb014cf80b029dc84942622ebdeed787fa46fbdae4b2d4e64b8db24b1. Snapshot a39e5562e4742e2f7f6b8e9f064196e9d03be9b422185453f45a4742c59e652c across 13 files. Audit ab89b7640d1fb1b18ab9c1b36603b4224d74d9976d4340f5ff84c4ddee1f425c. Signed rank receipts d10a8eab7252ca7eb6802044480f7b2c0ceb065b2554f912fd107c02d6f3e5c6.

The independent receipt calculation verified 254,587 directed observations, 138 repeated observations, 0 attenuated responses and 64,754 cited and placebo comparisons. Positive unscaled contrasts occurred on 8,297 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.361284, mean placebo minus cited log probability 0.092746, active fraction 0.928981, and mean squared placebo drift 1.855549. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 64,754 eligible pairs used the direct prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Start mg4_cfbind_obs_noproc_g015_v3 clinical evaluation · 2026-12-23T08:40:21Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cfbind_obs_noproc_g015_v3. Adapter SHA-256 is 42b7226cb014cf80b029dc84942622ebdeed787fa46fbdae4b2d4e64b8db24b1.

## Resume the 600-step clinical evaluation on seven GPUs · 2026-12-23T08:55:57Z

The restarted node exposes seven RTX 4090 cards with 49,140 MiB each. The preflight found no residual CUDA or zombie processes. The last training endpoint is complete. The adapter, 476 tensors, four ZeRO optimizer shards and four RNG archives passed the registered step-600 audit. Evaluation resumed from 5,590 unique first answers and will verify each saved file prefix before scoring. The worker pool schedules the original eight logical shards across seven physical devices. No train step was repeated and no partial scores entered the ledger.

FEEDBACK/030 confirms FEEDBACK/029. Only the seed-2027 factorial comparison remains in scope for TASK-023. TASK-024 stays on hold. TASK-025 will use three rollout engines and four policy ranks, conditional on tests of shared service for ranks 2 and 3. No external judge calls. Training and selection remain restricted to train and dev.

The scan covered 1,877 guard manifests and 585 step directories in 80 runs. No NEEDS_RESUME_72H training job was active. Snapshot SHA-256 a39e5562e4742e2f7f6b8e9f064196e9d03be9b422185453f45a4742c59e652c. Scan SHA-256 576000c084e3513a7fde086bda21afaa7aca29ed119f3378f5f4bebc2ac81d4b. Detached supervisor PID 2457, sampler PID 1903, preemptible guard PID 3131. New one- and ten-second streams keep the reboot gap and hardware change separate from historical eight-card telemetry. The guard yields before inference or training and its activity is excluded from research throughput.

The earlier step log used a generic direct-prefix sentence. The saved configuration and the conditioned-pair receipt identify the observation prefix for this arm. The full token replay follows the clinical audit.

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_noproc_g015_v3 · 2026-12-23T09:05:24Z

A separate CPU check matched 2,304 queued training rollouts for mg4_cfbind_obs_noproc_g015_v3 to the next update's rank receipts across 9 saved training queues. All 952 eligible contrasts reproduced their exact masked-prefix digests. The check used 28,831 sampled observation tokens and verified the lengths of 1,750 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only. The observation-conditioned prefix is confirmed for this arm.

The first replay stopped at the corpus hash because the old wrapper reset the cohort to original. With the frozen ACL cohort, the second run flagged one apparent trailing observation. The independent check found one malformed status outside the present/absent vocabulary in a suffix at queue step 486. The loose tag counter retains this failure. Across all eligible prefixes the final valid, closed observation ends exactly at the signed boundary. No valid observation was skipped. No saved rollout or training code changed. Both interrupted guard manifests are archived locally.

Queue and receipt digest 040ca49e54d1cd9359b0fffd7ecd3424fc5494d28876de7d6073020c625208bf. CPU guard ec66fff6566d62a05411758419d618be1d2e50bc278692290711442b3c6a4253. Verification script de506982cf75a648199af773cf1f9e608d36d6cd531a043fcdaa09fceecd4997.

## Verify first answers for mg4_cfbind_obs_noproc_g015_v3 · 2026-12-23T09:19:16Z

MedGemma-4B with Obs CF-Bind-Only-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 435 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 39 | 16.71 | 24.85 | 12.13 | 26.73 | — | — |
| Derm7pt | structured | 395 | 0 | 68.61 | 53.82 | 47.71 | 46.53 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 68.61 | 53.82 | 47.71 | 46.53 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 79.60 | — | 39.14 | — | 93.90 | 48.07 |
| Derm7pt checklist | structured | 2765 | 0 | 79.71 | — | 38.41 | — | 94.43 | 47.42 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.71 | — | 38.41 | — | 94.43 | 47.42 |
| SkinCon | raw | 31008 | 0 | 92.60 | — | 28.17 | — | 93.24 | 59.31 |
| SkinCon | structured | 31008 | 0 | 93.43 | — | 26.76 | — | 94.25 | 61.66 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.43 | — | 26.76 | — | 94.25 | 61.66 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 56.52 | — | 99.10 | 86.87 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| MedThinkVQA | raw | 720 | 145 | 33.06 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.31 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.31 | — | — | — | — | — |
| DDI | raw | 656 | 84 | 63.72 | 53.32 | 57.43 | 31.58 | — | — |
| DDI V–VI | raw | 207 | 42 | 55.56 | 45.62 | 50.73 | 27.08 | — | — |
| DDI | structured | 656 | 0 | 69.21 | 63.65 | 62.58 | 52.05 | — | — |
| DDI V–VI | structured | 207 | 0 | 66.67 | 56.49 | 55.98 | 37.50 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 69.21 | 63.65 | 62.58 | 52.05 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 66.67 | 56.49 | 55.98 | 37.50 | — | — |
| Fitzpatrick17k | raw | 3000 | 167 | 64.93 | 64.93 | 65.80 | 48.53 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 74.43 | 74.43 | 74.01 | 61.73 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 74.43 | 74.43 | 74.01 | 61.73 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 42b7226cb014cf80b029dc84942622ebdeed787fa46fbdae4b2d4e64b8db24b1. Prediction set e948f7100779852e816410d99a5bd10b95f03c62a3b4c976c3150300d4fc208c. Clinical replay 1d7b13d54806f927b012d8fbae802e3784c400a5fe9ec016759bb918d35caa1c.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | eabf1b2412f04265d052089e9be350388f91799facb992ad254a9e0ecd8e6d33 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | b7932619aec9b5be702eaaa5fad94cf1d0a836248862d9955232545098beddde | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | d4f2c66880e310c6af36caf0f7b2ca97da6f5378248d780bcaabcc794b36cd41 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | a549bfa6a6612b8e9d5d607f2f56c96181cede9ba41de893f919d2b306a68d58 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 21a2e64b436a8a8d0c77bd12a234ebe70118e7a9824e655eb1a4d643f53cb98f | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 3b66f2e09db8131da7105e2688593fad14767d91dbfacd1cd0c303236f19b06e | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 1e70b0f7265dd193de7d303803071f52b2686f43b070e49c9d2a40bb9d4cab70 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for mg4_cfbind_obs_noproc_g015_v3 · 2026-12-23T09:20:12Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f4adcff3157b1f697df0409f307929247ccaaf1c32aab9b0b4f322e55dc3cfb5.

### mg4_cfbind_obs_noproc_g015_v3 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+42b7226cb014cf80b029dc84942622ebdeed787fa46fbdae4b2d4e64b8db24b1. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 69.62 | -1.01 [-3.80, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 53.82 | 55.62 | -1.81 [-8.11, +4.55] |
| Derm7pt | Macro F1 | 395 | 395 | 47.71 | 54.40 | -6.69 [-12.45, -0.59] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 52.48 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.42 | 54.26 | -6.84 [-9.28, -4.51] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.43 | 91.19 | +3.24 [+2.45, +4.12] |
| SkinCon | Positive F1 | 31008 | 644 | 61.66 | 59.97 | +1.69 [+1.20, +2.17] |
| SkinCon | Specificity | 31008 | 644 | 94.25 | 93.55 | +0.69 [+0.58, +0.80] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.41 | 62.92 | +1.48 [+0.99, +1.97] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.44 | 92.70 | +0.75 [+0.62, +0.88] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.06 | 25.85 | +3.21 [+1.71, +4.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.14 | 96.64 | +0.49 [+0.27, +0.73] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.03] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-1.53, +1.53] |
| DDI | Acc | 656 | 656 | 69.21 | 66.16 | +3.05 [+0.91, +5.18] |
| DDI | BAcc | 656 | 656 | 63.65 | 61.97 | +1.68 [-0.81, +4.13] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 53.22 | -1.17 [-5.56, +3.05] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 64.25 | +2.42 [-0.48, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 56.49 | 54.91 | +1.57 [-1.77, +4.96] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 37.50 | +0.00 [-6.00, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.43 | 76.77 | -2.33 [-3.37, -1.30] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.43 | 76.77 | -2.33 [-3.36, -1.30] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.73 | 66.47 | -4.73 [-6.42, -3.05] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 16.71 | 0.76 | +15.95 [+13.67, +18.23] |
| Derm7pt | BAcc | 395 | 395 | 24.85 | 1.65 | +23.20 [+19.87, +25.93] |
| Derm7pt | Macro F1 | 395 | 395 | 12.13 | 2.88 | +9.25 [+4.68, +12.93] |
| Derm7pt | Sensitivity | 395 | 395 | 26.73 | 1.98 | +24.75 [+16.83, +33.66] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.07 | 56.15 | -8.08 [-10.67, -5.58] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 88.82 | +5.08 [+4.07, +6.20] |
| SkinCon | Positive F1 | 31008 | 644 | 59.31 | 58.12 | +1.20 [+0.75, +1.65] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 92.71 | +0.53 [+0.42, +0.65] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 60.76 | +1.48 [+1.03, +1.93] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.38 | 91.67 | +0.72 [+0.58, +0.86] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.67 | 27.13 | -0.47 [-2.20, +1.36] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.34 | 96.47 | -0.13 [-0.32, +0.08] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 85.71 | +1.15 [-1.98, +4.86] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [-0.54, +0.54] |
| MedThinkVQA | Acc | 720 | 720 | 33.06 | 18.89 | +14.17 [+11.25, +17.22] |
| DDI | Acc | 656 | 656 | 63.72 | 57.77 | +5.95 [+3.05, +8.99] |
| DDI | BAcc | 656 | 656 | 53.32 | 45.32 | +8.00 [+4.79, +11.28] |
| DDI | Sensitivity | 656 | 656 | 31.58 | 19.30 | +12.28 [+6.98, +17.94] |
| DDI-V-VI | Acc | 207 | 207 | 55.56 | 54.11 | +1.45 [-3.86, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 45.62 | 43.22 | +2.40 [-2.65, +7.83] |
| DDI-V-VI | Sensitivity | 207 | 207 | 27.08 | 22.92 | +4.17 [-3.77, +12.51] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 64.93 | 54.73 | +10.20 [+8.53, +11.83] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 64.93 | 54.73 | +10.20 [+8.58, +11.81] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 48.53 | 29.93 | +18.60 [+16.12, +21.07] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 69.62 | -1.01 [-3.80, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 53.82 | 55.62 | -1.81 [-8.11, +4.55] |
| Derm7pt | Macro F1 | 395 | 395 | 47.71 | 54.40 | -6.69 [-12.45, -0.59] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 52.48 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.42 | 54.26 | -6.84 [-9.28, -4.51] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.43 | 91.19 | +3.24 [+2.45, +4.12] |
| SkinCon | Positive F1 | 31008 | 644 | 61.66 | 59.97 | +1.69 [+1.20, +2.17] |
| SkinCon | Specificity | 31008 | 644 | 94.25 | 93.55 | +0.69 [+0.58, +0.80] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.41 | 62.92 | +1.48 [+0.99, +1.97] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.44 | 92.70 | +0.75 [+0.62, +0.88] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.06 | 25.85 | +3.21 [+1.71, +4.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.14 | 96.64 | +0.49 [+0.27, +0.73] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.03] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-1.53, +1.53] |
| DDI | Acc | 656 | 656 | 69.21 | 66.16 | +3.05 [+0.91, +5.18] |
| DDI | BAcc | 656 | 656 | 63.65 | 61.97 | +1.68 [-0.81, +4.13] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 53.22 | -1.17 [-5.56, +3.05] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 64.25 | +2.42 [-0.48, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 56.49 | 54.91 | +1.57 [-1.77, +4.96] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 37.50 | +0.00 [-6.00, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.43 | 76.77 | -2.33 [-3.37, -1.30] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.43 | 76.77 | -2.33 [-3.36, -1.30] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.73 | 66.47 | -4.73 [-6.42, -3.05] |

### mg4_cfbind_obs_noproc_g015_v3 minus mg4_sonly_ont_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+42b7226cb014cf80b029dc84942622ebdeed787fa46fbdae4b2d4e64b8db24b1. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 70.63 | -2.03 [-4.81, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 53.82 | 58.05 | -4.23 [-10.82, +2.40] |
| Derm7pt | Macro F1 | 395 | 395 | 47.71 | 57.41 | -9.70 [-15.56, -3.44] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 54.46 | -7.92 [-13.86, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.42 | 53.53 | -6.11 [-8.60, -3.65] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.43 | 92.64 | +1.79 [+1.06, +2.56] |
| SkinCon | Positive F1 | 31008 | 644 | 61.66 | 49.82 | +11.84 [+10.98, +12.71] |
| SkinCon | Specificity | 31008 | 644 | 94.25 | 89.84 | +4.41 [+4.11, +4.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.41 | 63.30 | +1.11 [+0.60, +1.63] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.44 | 93.12 | +0.32 [+0.18, +0.47] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.06 | 8.72 | +20.34 [+15.92, +24.58] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.14 | 77.97 | +19.17 [+18.03, +20.35] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.61, +3.66] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-2.22, +2.22] |
| DDI | Acc | 656 | 656 | 69.21 | 64.18 | +5.03 [+2.44, +7.77] |
| DDI | BAcc | 656 | 656 | 63.65 | 61.20 | +2.46 [-0.61, +5.46] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-8.33, +2.23] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 64.25 | +2.42 [-1.45, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 56.49 | 54.19 | +2.30 [-1.90, +6.60] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-4.76, +9.53] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.43 | 76.67 | -2.23 [-3.43, -1.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.43 | 76.67 | -2.23 [-3.40, -1.06] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.73 | 67.60 | -5.87 [-7.80, -3.98] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 16.71 | 1.77 | +14.94 [+12.91, +16.96] |
| Derm7pt | BAcc | 395 | 395 | 24.85 | 1.39 | +23.46 [+21.57, +25.35] |
| Derm7pt | Macro F1 | 395 | 395 | 12.13 | 2.52 | +9.60 [+7.60, +11.64] |
| Derm7pt | Sensitivity | 395 | 395 | 26.73 | 6.93 | +19.80 [+12.87, +27.72] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.07 | 54.41 | -6.35 [-9.09, -3.71] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 90.71 | +3.19 [+2.31, +4.18] |
| SkinCon | Positive F1 | 31008 | 644 | 59.31 | 59.36 | -0.05 [-0.55, +0.45] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 93.37 | -0.13 [-0.25, -0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 62.38 | -0.13 [-0.63, +0.36] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.38 | 92.54 | -0.15 [-0.29, -0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.67 | 25.71 | +0.96 [-1.02, +3.32] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.34 | 96.39 | -0.05 [-0.29, +0.19] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 85.42 | +1.45 [-2.06, +5.74] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 33.06 | 19.03 | +14.03 [+10.97, +17.08] |
| DDI | Acc | 656 | 656 | 63.72 | 68.29 | -4.57 [-7.77, -1.37] |
| DDI | BAcc | 656 | 656 | 53.32 | 51.30 | +2.02 [-1.57, +5.78] |
| DDI | Sensitivity | 656 | 656 | 31.58 | 15.79 | +15.79 [+9.43, +22.16] |
| DDI-V-VI | Acc | 207 | 207 | 55.56 | 66.67 | -11.11 [-16.43, -5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 45.62 | 48.49 | -2.87 [-8.96, +3.49] |
| DDI-V-VI | Sensitivity | 207 | 207 | 27.08 | 14.58 | +12.50 [+2.08, +23.81] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 64.93 | 57.03 | +7.90 [+6.27, +9.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 64.93 | 57.03 | +7.90 [+6.34, +9.43] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 48.53 | 27.07 | +21.47 [+19.02, +23.90] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 70.63 | -2.03 [-4.81, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 53.82 | 58.05 | -4.23 [-10.82, +2.40] |
| Derm7pt | Macro F1 | 395 | 395 | 47.71 | 57.41 | -9.70 [-15.56, -3.44] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 54.46 | -7.92 [-13.86, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.42 | 53.53 | -6.11 [-8.60, -3.65] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.43 | 92.64 | +1.79 [+1.06, +2.56] |
| SkinCon | Positive F1 | 31008 | 644 | 61.66 | 49.82 | +11.84 [+10.98, +12.71] |
| SkinCon | Specificity | 31008 | 644 | 94.25 | 89.84 | +4.41 [+4.11, +4.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.41 | 63.30 | +1.11 [+0.60, +1.63] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.44 | 93.12 | +0.32 [+0.18, +0.47] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.06 | 8.72 | +20.34 [+15.92, +24.58] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.14 | 77.97 | +19.17 [+18.03, +20.35] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.61, +3.66] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-2.22, +2.22] |
| DDI | Acc | 656 | 656 | 69.21 | 64.18 | +5.03 [+2.44, +7.77] |
| DDI | BAcc | 656 | 656 | 63.65 | 61.20 | +2.46 [-0.61, +5.46] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-8.33, +2.23] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 64.25 | +2.42 [-1.45, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 56.49 | 54.19 | +2.30 [-1.90, +6.60] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-4.76, +9.53] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.43 | 76.67 | -2.23 [-3.43, -1.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.43 | 76.67 | -2.23 [-3.40, -1.06] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.73 | 67.60 | -5.87 [-7.80, -3.98] |

### mg4_cfbind_obs_noproc_g015_v3 minus mg4_cfbind_obs_g015_v3

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+42b7226cb014cf80b029dc84942622ebdeed787fa46fbdae4b2d4e64b8db24b1. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 67.85 | +0.76 [-2.28, +3.80] |
| Derm7pt | BAcc | 395 | 395 | 53.82 | 54.42 | -0.61 [-5.26, +4.34] |
| Derm7pt | Macro F1 | 395 | 395 | 47.71 | 46.66 | +1.05 [-2.60, +4.73] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 53.47 | -6.93 [-13.86, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.42 | 52.25 | -4.83 [-7.09, -2.69] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.43 | 91.00 | +3.44 [+2.46, +4.47] |
| SkinCon | Positive F1 | 31008 | 644 | 61.66 | 57.84 | +3.82 [+3.23, +4.41] |
| SkinCon | Specificity | 31008 | 644 | 94.25 | 92.81 | +1.44 [+1.28, +1.60] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.41 | 62.05 | +2.35 [+1.86, +2.85] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.44 | 92.40 | +1.04 [+0.91, +1.18] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.06 | 21.44 | +7.62 [+4.94, +10.32] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.14 | 94.27 | +2.86 [+2.37, +3.39] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.42 | -1.21 [-4.22, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-2.08, +2.22] |
| DDI | Acc | 656 | 656 | 69.21 | 67.68 | +1.52 [-1.37, +4.57] |
| DDI | BAcc | 656 | 656 | 63.65 | 63.76 | -0.10 [-3.57, +3.36] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 55.56 | -3.51 [-9.60, +2.44] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 66.67 | +0.00 [-5.31, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 56.49 | 57.21 | -0.73 [-7.69, +6.21] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 39.58 | -2.08 [-14.58, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.43 | 75.23 | -0.80 [-2.00, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.43 | 75.23 | -0.80 [-2.01, +0.41] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.73 | 63.67 | -1.93 [-3.92, +0.00] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 16.71 | 18.99 | -2.28 [-4.05, -0.51] |
| Derm7pt | BAcc | 395 | 395 | 24.85 | 26.93 | -2.08 [-3.87, -0.59] |
| Derm7pt | Macro F1 | 395 | 395 | 12.13 | 13.63 | -1.51 [-3.10, -0.01] |
| Derm7pt | Sensitivity | 395 | 395 | 26.73 | 34.65 | -7.92 [-14.85, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.07 | 51.88 | -3.81 [-6.12, -1.51] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.90 | 88.09 | +5.81 [+4.49, +7.24] |
| SkinCon | Positive F1 | 31008 | 644 | 59.31 | 56.82 | +2.49 [+1.98, +3.01] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 91.99 | +1.25 [+1.12, +1.39] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.25 | 59.70 | +2.55 [+2.03, +3.07] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.38 | 91.03 | +1.36 [+1.20, +1.51] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.67 | 26.84 | -0.18 [-2.40, +1.86] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.34 | 95.47 | +0.87 [+0.60, +1.16] |
| IU-Xray | Positive F1 | 607 | 338 | 86.87 | 86.00 | +0.87 [+0.00, +3.03] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 98.92 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 33.06 | 35.28 | -2.22 [-4.03, -0.56] |
| DDI | Acc | 656 | 656 | 63.72 | 76.07 | -12.35 [-15.85, -8.84] |
| DDI | BAcc | 656 | 656 | 53.32 | 55.80 | -2.48 [-5.95, +1.04] |
| DDI | Sensitivity | 656 | 656 | 31.58 | 13.45 | +18.13 [+12.43, +24.07] |
| DDI-V-VI | Acc | 207 | 207 | 55.56 | 78.26 | -22.71 [-29.47, -16.43] |
| DDI-V-VI | BAcc | 207 | 207 | 45.62 | 57.49 | -11.87 [-17.06, -6.21] |
| DDI-V-VI | Sensitivity | 207 | 207 | 27.08 | 18.75 | +8.33 [+1.92, +17.31] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 64.93 | 55.70 | +9.23 [+7.50, +10.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 64.93 | 55.70 | +9.23 [+7.73, +10.74] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 48.53 | 16.47 | +32.07 [+29.60, +34.46] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.61 | 67.85 | +0.76 [-2.28, +3.80] |
| Derm7pt | BAcc | 395 | 395 | 53.82 | 54.42 | -0.61 [-5.26, +4.34] |
| Derm7pt | Macro F1 | 395 | 395 | 47.71 | 46.66 | +1.05 [-2.60, +4.73] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 53.47 | -6.93 [-13.86, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 47.42 | 52.25 | -4.83 [-7.09, -2.69] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.43 | 91.00 | +3.44 [+2.46, +4.47] |
| SkinCon | Positive F1 | 31008 | 644 | 61.66 | 57.84 | +3.82 [+3.23, +4.41] |
| SkinCon | Specificity | 31008 | 644 | 94.25 | 92.81 | +1.44 [+1.28, +1.60] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.41 | 62.05 | +2.35 [+1.86, +2.85] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.44 | 92.40 | +1.04 [+0.91, +1.18] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.06 | 21.44 | +7.62 [+4.94, +10.32] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.14 | 94.27 | +2.86 [+2.37, +3.39] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.42 | -1.21 [-4.22, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-2.08, +2.22] |
| DDI | Acc | 656 | 656 | 69.21 | 67.68 | +1.52 [-1.37, +4.57] |
| DDI | BAcc | 656 | 656 | 63.65 | 63.76 | -0.10 [-3.57, +3.36] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 55.56 | -3.51 [-9.60, +2.44] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 66.67 | +0.00 [-5.31, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 56.49 | 57.21 | -0.73 [-7.69, +6.21] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 39.58 | -2.08 [-14.58, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 74.43 | 75.23 | -0.80 [-2.00, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 74.43 | 75.23 | -0.80 [-2.01, +0.41] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 61.73 | 63.67 | -1.93 [-3.92, +0.00] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-23T09:20:55Z

Compare each MedGemma run with Outcome and S-Only Ont. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen MedGemma clinical cohort. There is no model selection.

| Left | Right |
| --- | --- |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives three self cells and four transfers. The 7 cells have 2,765 total slots in 56 shards. Require matching input digests across the decoders.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the direct reference using the same 395 first responses per policy.

Release 21e86b5fd066ae26d5b58c9486f9d42f36137c6d. ACL tests 1,925. Protocol 22225d47c754f3dc2b46dfe4459b12922769ef052f425d3ff462ac62c38caec8. Inference 1e17f3549f5bdfa92722caa813230740d3b5f079cba68928064afb8b2b8e7947. Readout 81b0ca5ea2c2c39ac25b6f3c30007fe2c5681a4d7ca691905aea115d09014cd2. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind three policies to the first structured diagnosis responses · 2026-12-23T09:21:31Z

The new factorial arm, ontology control and Outcome control share identical questions within each family. The frozen extraction covers 1,185 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_cfbind_obs_noproc_g015_v3 | 42b7226cb014cf80b029dc84942622ebdeed787fa46fbdae4b2d4e64b8db24b1 | eabf1b2412f04265d052089e9be350388f91799facb992ad254a9e0ecd8e6d33 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | 2ea85c982b4034318822c5ae0dbc9705301185b56b8f543303d0a4768156a258 |
| design.json | 4e78d003267a2261199ea840afb6be11e0fa0e571b87ab7813cfcdb6b5e2b2ae |

## Seal the pure text inversion measurements · 2026-12-23T09:26:24Z

The new policy returned 395 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_obs_noproc_g015_v3 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | 397681ea0f5963eba1a200c24c681e391baee90e6b1874c68d9db89f3072fb82 |

## Seal the own visual intervention measurements · 2026-12-23T09:28:07Z

The new policy returned 395 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_obs_noproc_g015_v3 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | 418d0b607f448c99cb2dca423d00d6977a32f6ca94465f686a620b60b14ea1d9 |
| visual.json | 7ee274fea835a1eb6bae8a4704fb9e5028bb8e690d12829d803149889ca7e6e5 |

## Seal the full visual crossover before scoring · 2026-12-23T09:32:40Z

The eight ranks returned all 56 shards. Of 2,765 assigned slots, 2,765 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | edf6e6cdf4492301b7b4dbeb2f95981e4f921d11e0ef9062343483695c9bfff5 |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-23T09:33:41Z

Paid SkinCon false-present reward rates were Obs CF-Bind-Only-s2027 0/963 (0.00%). Among two comparisons on jointly correct cases, 0/2 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. Transfer remains on hold.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5 in process-enabled policies. Obs CF-Bind Only has zero paid support by design. Its raw reader score only informs pair selection. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These frequencies describe the observed training traces. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | 0/963 (0.00%) | 0/963 (0.00%) | 263/963 (27.31%) | 0/7005 (0.00%) | — |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Obs CF-Bind-Only-s2027 | Derm7pt | 0/9355 (0.00%) | 0/5982 (0.00%) | 0/51478 (0.00%) | 0/9433 (0.00%) |
| Obs CF-Bind-Only-s2027 | IU-Xray | 0/1212 (0.00%) | 0/60 (0.00%) | 0/8204 (0.00%) | 0/124 (0.00%) |
| Obs CF-Bind-Only-s2027 | SkinCon | 0/8916 (0.00%) | 0/963 (0.00%) | 0/18340 (0.00%) | 0/580 (0.00%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | 153600 | 118156 | 53402 | 64754 | 15737 | 0 | 8297 | 0.18 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | 8 | 254/395 | 242 | 61.27 | 0 | 0.00 | 242 | irregular pigmentation → irregular dots or globules → irregular streaks |
| MedGemma Outcome | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |
| MedGemma S-only ontology | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | 1185 | 273 | 912 | 76.62 [73.92, 79.32] | 69.23 [63.47, 74.73] | 78.84 [76.00, 81.65] | 30.77 [25.27, 36.53] |
| MedGemma Outcome | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| MedGemma S-only ontology | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | 187/699 | 26.75 [23.44, 30.13] | 712/2066 | 34.46 [33.11, 35.76] | 320 | 2 |
| MedGemma Outcome | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |
| MedGemma S-only ontology | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| Obs CF-Bind-Only-s2027 | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| Obs CF-Bind-Only-s2027 | dotted or linear irregular vessels | 0/30 | 3 | 27 | 0 | 94/365 | 0 | 271 | 0 |
| Obs CF-Bind-Only-s2027 | irregular dots or globules | 111/177 | 64 | 2 | 0 | 172/218 | 39 | 7 | 0 |
| Obs CF-Bind-Only-s2027 | irregular pigmentation | 38/124 | 84 | 0 | 2 | 256/271 | 15 | 0 | 0 |
| Obs CF-Bind-Only-s2027 | irregular streaks | 36/94 | 37 | 21 | 0 | 155/301 | 26 | 120 | 0 |
| Obs CF-Bind-Only-s2027 | regression structures | 2/106 | 2 | 102 | 0 | 35/289 | 4 | 250 | 0 |
| MedGemma Outcome | atypical pigment network | 0/93 | 0 | 93 | 0 | 14/302 | 0 | 288 | 0 |
| MedGemma Outcome | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| MedGemma Outcome | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 355/365 | 0 | 10 | 0 |
| MedGemma Outcome | irregular dots or globules | 28/177 | 6 | 143 | 0 | 5/218 | 14 | 199 | 0 |
| MedGemma Outcome | irregular pigmentation | 59/124 | 65 | 0 | 0 | 238/271 | 27 | 6 | 0 |
| MedGemma Outcome | irregular streaks | 4/94 | 0 | 90 | 0 | 0/301 | 2 | 299 | 0 |
| MedGemma Outcome | regression structures | 34/106 | 42 | 30 | 0 | 206/289 | 52 | 31 | 0 |
| MedGemma S-only ontology | atypical pigment network | 0/93 | 17 | 76 | 0 | 90/302 | 0 | 212 | 0 |
| MedGemma S-only ontology | blue-whitish veil | 45/75 | 30 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| MedGemma S-only ontology | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma S-only ontology | irregular dots or globules | 28/177 | 0 | 149 | 0 | 1/218 | 5 | 212 | 0 |
| MedGemma S-only ontology | irregular pigmentation | 49/124 | 35 | 40 | 0 | 130/271 | 37 | 104 | 0 |
| MedGemma S-only ontology | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma S-only ontology | regression structures | 1/106 | 0 | 105 | 0 | 1/289 | 1 | 287 | 0 |

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | -3.21 [-5.65, -0.76] | +12.67 [+6.26, +19.07] | -6.33 [-8.65, -4.01] | -12.67 [-19.07, -6.26] | +8.87 [+6.07, +11.69] | -5.13 [-6.48, -3.83] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | -8.27 [-11.05, -5.40] | +4.65 [-2.25, +11.96] | -9.98 [-12.82, -7.17] | -4.65 [-11.96, +2.25] | +9.01 [+5.90, +12.11] | -8.23 [-9.85, -6.66] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | Precision | 585 | 78.29 [74.92, 81.58] | 78.46 [74.96, 81.68] | -0.17 [-2.54, +2.19] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | Sensitivity | 167 | 41.32 [33.33, 49.15] | 55.09 [47.30, 62.57] | -13.77 [-19.32, -8.57] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | Specificity | 418 | 93.06 [90.14, 95.60] | 87.80 [84.25, 91.11] | +5.26 [+3.16, +7.53] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | Precision | 382 | 80.37 [76.40, 84.14] | 78.80 [74.69, 82.63] | +1.57 [-2.12, +5.25] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | Sensitivity | 113 | 45.13 [36.36, 54.05] | 66.37 [58.25, 74.55] | -21.24 [-29.06, -14.05] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | Specificity | 269 | 95.17 [92.48, 97.46] | 84.01 [79.70, 88.03] | +11.15 [+7.60, +14.89] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | Eligible | 287/395 | 72.66 [68.35, 76.72] | 72.66 [68.35, 76.72] | 0.25 [0.00, 0.76] | 22.53 [18.99, 26.33] |
| Obs CF-Bind-Only-s2027 | Initially correct | 200/271 | 73.80 [68.63, 78.97] | 73.80 [68.63, 78.97] | 0.00 [0.00, 0.00] | 20.66 [18.45, 22.88] |
| MedGemma Outcome | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |
| MedGemma S-only ontology | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma S-only ontology | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | 395 | +25.06 [+18.48, +31.39] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | 395 | +36.96 [+31.39, +42.53] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | common_correct | drop | 255 | +2.40 [-0.05, +4.88] | +2.12 [+0.94, +3.35] | +0.27 [-1.75, +2.38] | -3.35 [-5.77, -1.03] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | common_correct | flip | 255 | +3.92 [-0.39, +8.24] | +0.59 [-1.37, +2.55] | +3.33 [-0.20, +6.86] | +0.39 [-3.53, +4.31] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | all_eligible | drop | 395 | +1.72 [-0.35, +3.81] | +1.30 [+0.28, +2.36] | +0.42 [-1.20, +2.03] | -1.73 [-3.77, +0.28] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | all_eligible | flip | 395 | +1.01 [-2.53, +4.56] | -1.01 [-2.78, +0.63] | +2.03 [-0.63, +4.81] | +3.04 [-0.25, +6.58] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | concordant | drop | 145 | +4.89 [+1.72, +8.17] | +1.83 [+0.36, +3.37] | +3.06 [+0.44, +5.79] | -3.67 [-6.74, -0.72] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | concordant | flip | 145 | +4.83 [-0.69, +10.34] | +0.00 [-2.41, +2.41] | +4.83 [+0.34, +9.66] | +0.00 [-4.83, +4.83] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | common_correct | drop | 256 | -0.12 [-3.55, +3.24] | +0.42 [-1.77, +2.67] | -0.54 [-2.54, +1.42] | -2.69 [-7.14, +1.77] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | common_correct | flip | 256 | -13.28 [-18.75, -7.81] | -9.38 [-13.09, -5.86] | -3.91 [-7.42, -0.59] | +17.19 [+10.16, +24.22] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | all_eligible | drop | 395 | +1.49 [-1.19, +4.12] | +1.52 [-0.28, +3.33] | -0.03 [-1.54, +1.46] | -2.78 [-6.18, +0.62] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | all_eligible | flip | 395 | -11.65 [-15.70, -7.59] | -8.86 [-11.52, -6.33] | -2.78 [-5.19, -0.25] | +14.18 [+8.61, +19.75] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | concordant | drop | 133 | +2.34 [-2.67, +7.50] | +1.84 [-1.38, +5.11] | +0.50 [-2.19, +3.22] | -3.68 [-10.21, +2.75] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | concordant | flip | 133 | -17.29 [-25.56, -9.02] | -10.90 [-16.17, -5.64] | -6.39 [-11.65, -1.13] | +21.80 [+11.28, +32.33] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | common_correct | drop | 255 | -0.88 [-2.12, +0.22] | +0.52 [-1.60, +2.61] | -1.32 [-2.60, -0.22] | -3.27 [-5.56, -1.08] | -1.40 [-3.75, +0.97] | +1.95 [-0.44, +4.41] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | common_correct | flip | 255 | +0.78 [-1.57, +3.14] | -2.75 [-5.88, +0.00] | +0.00 [-2.35, +2.35] | -3.14 [-6.67, +0.39] | +3.53 [-0.39, +7.45] | +3.14 [-1.18, +7.45] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | all_eligible | drop | 395 | -0.42 [-1.30, +0.33] | +0.03 [-1.58, +1.66] | -0.85 [-1.74, -0.13] | -2.14 [-4.11, -0.19] | -0.45 [-2.25, +1.28] | +1.29 [-0.78, +3.36] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | all_eligible | flip | 395 | +0.25 [-1.27, +1.77] | -3.29 [-5.57, -1.01] | -0.25 [-1.78, +1.52] | -0.76 [-3.80, +2.28] | +3.54 [+0.76, +6.33] | +0.51 [-3.04, +4.05] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | concordant | drop | 145 | -0.42 [-1.25, +0.00] | -1.65 [-4.48, +1.15] | -0.42 [-1.25, +0.00] | -5.32 [-8.48, -2.25] | +1.22 [-1.66, +4.13] | +4.90 [+1.72, +8.17] |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | concordant | flip | 145 | +0.69 [-1.38, +2.76] | -4.14 [-8.28, +0.00] | +0.69 [-1.38, +2.76] | -4.14 [-8.97, +0.69] | +4.83 [+0.00, +9.66] | +4.83 [-0.69, +10.34] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | common_correct | drop | 256 | -0.87 [-2.10, +0.20] | +1.01 [-1.12, +3.19] | +0.05 [-1.15, +1.15] | -0.75 [-3.92, +2.51] | -1.89 [-4.38, +0.55] | +0.80 [-2.60, +4.15] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | common_correct | flip | 256 | +0.78 [-1.56, +3.12] | -3.91 [-7.81, +0.00] | +1.56 [+0.00, +3.52] | +14.06 [+9.38, +19.14] | +4.69 [+0.00, +9.38] | -12.50 [-17.97, -7.42] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | all_eligible | drop | 395 | -0.42 [-1.30, +0.33] | +1.00 [-0.67, +2.71] | -0.55 [-1.58, +0.37] | -1.91 [-4.38, +0.57] | -1.42 [-3.28, +0.39] | +1.36 [-1.31, +3.94] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | all_eligible | flip | 395 | +0.25 [-1.27, +1.77] | -4.05 [-7.09, -1.27] | +2.03 [+0.51, +3.54] | +11.90 [+8.10, +15.70] | +4.30 [+1.01, +7.59] | -9.87 [-13.92, -5.82] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | concordant | drop | 133 | +0.00 [-0.00, +0.00] | +1.34 [-1.73, +4.53] | -0.00 [-0.00, +0.00] | -2.34 [-7.50, +2.67] | -1.34 [-4.53, +1.73] | +2.34 [-2.67, +7.50] |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | concordant | flip | 133 | +0.00 [-2.26, +2.26] | -4.51 [-10.53, +1.50] | +0.00 [-2.26, +2.26] | +17.29 [+9.77, +24.81] | +4.51 [-2.26, +11.28] | -17.29 [-25.56, -9.02] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | drop | 255 | +2.40 [-0.05, +4.88] | +2.40 [-0.05, +4.88] | +0.00 | includes zero |
| Obs CF-Bind-Only-s2027 | MedGemma Outcome | flip | 255 | +3.92 [-0.39, +8.24] | +3.92 [-0.39, +8.24] | +0.00 | includes zero |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | drop | 256 | -0.12 [-3.55, +3.24] | -0.12 [-3.55, +3.24] | +0.00 | includes zero |
| Obs CF-Bind-Only-s2027 | MedGemma S-only ontology | flip | 256 | -13.28 [-18.75, -7.81] | -13.28 [-18.75, -7.81] | +0.00 | below zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only ontology | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma S-only ontology | 0.000 / 0.00 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 3 | 0 | 6 | 279 | 1.3577 | 188 | 997 | 0.4759 | 2.5241 |
| Obs CF-Bind-Only-s2027 | 0.015 / 0.00 | 5 | 0 | 8 | 254 | 1.5496 | 273 | 912 | 0.6911 | 2.3089 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma S-only ontology | 0.000 / 0.00 | 271/958 (28.29%) | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 271/1052 (25.76%) | 1185 | 82.87 [80.68, 84.98] | 59.04 [52.17, 65.97] | 87.36 [85.21, 89.46] | 23.29 [19.24, 27.59] |
| Obs CF-Bind-Only-s2027 | 0.015 / 0.00 | 0/963 (0.00%) | 1185 | 76.62 [73.92, 79.32] | 69.23 [63.47, 74.73] | 78.84 [76.00, 81.65] | 72.66 [68.35, 76.72] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. The calibration recipe is frozen within each backbone.

### Decoder and source comparisons with both controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Obs CF-Bind-Only-s2027 | 0.015 / 0.00 | MedGemma Outcome | 255 | +0.27 [-1.75, +2.38] | +2.12 [+0.94, +3.35] | +3.33 [-0.20, +6.86] | +0.59 [-1.37, +2.55] |
| Obs CF-Bind-Only-s2027 | 0.015 / 0.00 | MedGemma S-only ontology | 256 | -0.54 [-2.54, +1.42] | +0.42 [-1.77, +2.67] | -3.91 [-7.42, -0.59] | -9.38 [-13.09, -5.86] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The historical control source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 48 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 3.123e-17. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. The MedGemma factorial comparison uses seed 2027. FEEDBACK/029 canceled the replications before launch.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence 76b0a119e1023aca56ca247cfac594ef198534838224252db5f5af305cb7fa67. Independent calculation a361cd8fb0f91c32f45242a49c827f0335edaff74301ab2a6459d9dc34a889ab. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | edf6e6cdf4492301b7b4dbeb2f95981e4f921d11e0ef9062343483695c9bfff5 |
| assignments.json | 2ea85c982b4034318822c5ae0dbc9705301185b56b8f543303d0a4768156a258 |
| design.json | 4e78d003267a2261199ea840afb6be11e0fa0e571b87ab7813cfcdb6b5e2b2ae |
| text.json | 397681ea0f5963eba1a200c24c681e391baee90e6b1874c68d9db89f3072fb82 |
| grid.json | 418d0b607f448c99cb2dca423d00d6977a32f6ca94465f686a620b60b14ea1d9 |
| visual.json | 7ee274fea835a1eb6bae8a4704fb9e5028bb8e690d12829d803149889ca7e6e5 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_cfbind_obs_noproc_g015_v3 | d10a8eab7252ca7eb6802044480f7b2c0ceb065b2554f912fd107c02d6f3e5c6 | ab89b7640d1fb1b18ab9c1b36603b4224d74d9976d4340f5ff84c4ddee1f425c |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_cfbind_obs_noproc_g015_v3 | b7932619aec9b5be702eaaa5fad94cf1d0a836248862d9955232545098beddde | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_ont_v2 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | 3413e19e3c652c824780bd606f4a4d825e06d11cd6e7c93a26aee3bdad01ac8b |
| replay_effects | e03aca035fdbc427ffb784071f3fd329a281a175e01b9384455621d4caadaeda |
| signed_effects | baf2c4d2a00d966d6d04500791c96768014f3e03ba050748a6ff09565f50eb6f |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | common_correct | All | 255 | 0.27 [-1.75, 2.38] | 2.12 [0.94, 3.35] | 2.40 [-0.05, 4.88] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | common_correct | Absent injection | 205 | 2.11 [-0.07, 4.34] | 2.11 [0.77, 3.54] | 4.22 [1.60, 6.88] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | common_correct | Present erasure | 30 | -9.85 [-19.09, -1.85] | 2.13 [-0.03, 4.69] | -7.72 [-16.52, -0.21] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | common_correct | Mixed | 20 | -3.38 [-7.23, 0.08] | 2.22 [-2.23, 7.84] | -1.16 [-8.83, 7.01] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.42 [-1.20, 2.03] | 1.30 [0.28, 2.36] | 1.72 [-0.35, 3.81] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 316 | 1.86 [0.13, 3.66] | 1.35 [0.22, 2.54] | 3.21 [0.95, 5.53] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 40 | -7.54 [-14.55, -1.25] | 1.59 [-0.03, 3.52] | -5.95 [-12.52, -0.07] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Mixed | 39 | -3.03 [-6.04, -0.33] | 0.56 [-2.65, 4.13] | -2.47 [-8.42, 3.30] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | concordant | All | 145 | 3.06 [0.44, 5.79] | 1.83 [0.36, 3.37] | 4.89 [1.72, 8.17] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | concordant | Absent injection | 137 | 3.64 [0.99, 6.45] | 1.94 [0.35, 3.55] | 5.58 [2.30, 8.93] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | concordant | Present erasure | 8 | -6.87 [-22.46, 1.84] | -0.04 [-0.11, 0.00] | -6.91 [-22.49, 1.77] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | common_correct | All | 256 | -0.54 [-2.54, 1.42] | 0.42 [-1.77, 2.67] | -0.12 [-3.55, 3.24] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | common_correct | Absent injection | 219 | -0.35 [-2.49, 1.73] | 1.08 [-1.38, 3.54] | 0.73 [-3.06, 4.53] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | common_correct | Present erasure | 3 | 0.00 [-0.00, 0.01] | -0.00 [-0.01, 0.00] | -0.00 [-0.00, 0.00] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | common_correct | Mixed | 34 | -1.82 [-7.55, 3.67] | -3.81 [-10.02, 2.03] | -5.63 [-15.08, 2.75] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | all_eligible | All | 395 | -0.03 [-1.54, 1.46] | 1.52 [-0.28, 3.33] | 1.49 [-1.19, 4.12] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 339 | 0.06 [-1.58, 1.74] | 2.03 [0.15, 4.08] | 2.09 [-0.77, 5.07] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 3 | 0.00 [-0.00, 0.01] | -0.00 [-0.01, 0.00] | -0.00 [-0.00, 0.00] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Mixed | 53 | -0.59 [-4.40, 3.11] | -1.64 [-5.83, 2.39] | -2.23 [-8.58, 3.75] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | concordant | All | 133 | 0.50 [-2.19, 3.22] | 1.84 [-1.38, 5.11] | 2.34 [-2.67, 7.50] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | concordant | Absent injection | 133 | 0.50 [-2.19, 3.22] | 1.84 [-1.38, 5.11] | 2.34 [-2.67, 7.50] |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_cfbind_obs_noproc_g015_v3 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_obs_noproc_g015_v3 | all_text | All | 395 | 72.66 [68.35, 76.72] |
| mg4_cfbind_obs_noproc_g015_v3 | all_text | Absent | 343 | 69.68 [65.01, 74.34] |
| mg4_cfbind_obs_noproc_g015_v3 | all_text | Present | 52 | 92.31 [84.62, 98.08] |
| mg4_cfbind_obs_noproc_g015_v3 | all_text | Unassigned | 0 | — |
| mg4_cfbind_obs_noproc_g015_v3 | correct_text | All | 271 | 73.80 [68.63, 78.97] |
| mg4_cfbind_obs_noproc_g015_v3 | correct_text | Absent | 233 | 70.82 [64.81, 76.39] |
| mg4_cfbind_obs_noproc_g015_v3 | correct_text | Present | 38 | 92.11 [84.21, 97.37] |
| mg4_cfbind_obs_noproc_g015_v3 | correct_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| mg4_outcome_acl_v2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| mg4_outcome_acl_v2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| mg4_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| mg4_outcome_acl_v2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| mg4_outcome_acl_v2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| mg4_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | all_text | All | 395 | 35.70 [31.14, 40.25] |
| mg4_sonly_ont_v2 | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| mg4_sonly_ont_v2 | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| mg4_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| mg4_sonly_ont_v2 | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| mg4_sonly_ont_v2 | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| mg4_sonly_ont_v2 | correct_text | Unassigned | 0 | — |

## Audit GPU utilization across the recorded windows · 2026-12-23T09:33:53Z

From 2026-12-23T08:52:49.911Z through 2026-12-23T09:33:52.955Z the seven devices averaged 28.61–41.79% utilization per card. The supervisor, sampler and preemptible guard have PIDs 2457, 1903 and 3131. Guard mode at the last poll was idle. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

| Window | GPU | Mean % | 10 s stream % | Observed s | Longest below 70% in s | Gaps over 30 s | Memory % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Before restart | 0 | 29.358 | 27.78 | 12427.36 | 162.24 | 0 | 78.352 |
| Before restart | 1 | 30.076 | 28.492 | 12427.36 | 202.23 | 0 | 78.417 |
| Before restart | 2 | 30.104 | 29.676 | 12427.36 | 163.24 | 0 | 78.309 |
| Before restart | 3 | 29.744 | 29.427 | 12427.36 | 208.3 | 0 | 78.27 |
| Before restart | 4 | 88.496 | 88.347 | 12427.36 | 138.19 | 0 | 69.659 |
| Before restart | 5 | 89.612 | 90.074 | 12427.36 | 191.29 | 0 | 69.143 |
| Before restart | 6 | 89.839 | 89.959 | 12427.36 | 137.19 | 0 | 68.96 |
| Before restart | 7 | 89.499 | 89.651 | 12427.36 | 216.3 | 0 | 68.931 |
| Current node | 0 | 41.794 | 41.911 | 2463.06 | 287.34 | 0 | 53.512 |
| Current node | 1 | 28.609 | 29.987 | 2463.05 | 208.13 | 0 | 41.637 |
| Current node | 2 | 29.067 | 31.142 | 2463.05 | 266.33 | 0 | 40.726 |
| Current node | 3 | 29.768 | 30.389 | 2463.05 | 345.47 | 0 | 37.092 |
| Current node | 4 | 28.951 | 28.775 | 2463.05 | 212.3 | 0 | 47.719 |
| Current node | 5 | 30.66 | 29.715 | 2463.05 | 220.31 | 0 | 46.284 |
| Current node | 6 | 33.424 | 33.267 | 2463.04 | 213.3 | 0 | 47.118 |

The previous eight-card sample ends at 2026-12-23T08:44:28.518Z. The interval across the restart has no coverage and is omitted.

Summary SHA-256 80eca9b517e8f1c74025d1eccdf1ae66a728718d244336dd10b641b5c233c1a9.
