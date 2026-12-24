# TASK-025 · Audit details

## Register the full-domain comparison · 2026-12-23T09:39:51Z

Both model families retain their fixed seed-2027 training stream, four policy ranks, eight responses per prompt and 600 optimizer updates. All four policies and twelve contrasts were specified before training. No held-out estimate is used for selection, early stopping or prompt edits. The signature suites use evaluation only. TASK-024 remains paused and the paid API stays closed.

The archived [absence audit](TASK-019_absence_ground_truth.md) reports 12 melanomas among the 241 cases with all three major criteria absent. This cohort cannot serve as a denominator of confirmed benign lesions. The original three use irregular vessels. The requested injection list uses irregular dots or globules in place of vessels. We will keep the cohort definition and injection list separate. Inference runs without the reference classification. After sealing, we will report all 241, the eligible subset and class-specific counts. Retrospective sensitivity operating points cannot establish clinical safety or observed biopsy reductions.

Code revision dad9067c930cdff4629044f372d7a03580a184fd. We rechecked 14 sealed Occlusion panels against the published first-answer rows and recomputed the seen and unseen SkinCon splits. The resulting 38 estimates have digest 7154c9f09c3ea860797a718da9e454678ea6e9ca453dfd2e4a9329c7b09a0143. The sealed Occlusion controls also supply mapped-claim precision and polarity-specific text flips, verified against the original unsliced estimates. Aggregate digest 795e4df49fd0076d8681229732601bdea6afb15a25a1618dcebff67fe5675257.

| Frozen comparator | Training history | Step 600 audit |
| --- | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | 1fc51441ba4cede7bcee6043113d8cd7adcee611ea034741acd5bdb9d89a88da | 6d22972ef9af64211a5f072f35b1b74fb6914f6969480875d63d9448a4adc711 |
| mg4_sonly_ont_v2 | d670a90e6d2cbfd1168fec64f3d8c5d56e7b67540e43a88a9d350a651a756c1d | 2efc7ed2692923e57e04949b8cd665aa50d71b1636896f6f67892eec03925315 |
| q9_cfbind_g045_v2 | b968009dfe83f09b0d5cc12006b182ccdc188c187f28897557a168fa8a29a0fa | f5bbb1073fa87703aea324632225512e355a72c924ddfb53ad53749dc1199f89 |
| q9_sonly_ont_v2 | d49184976103004ff376b11f7c9bb8cbca4578a29cde3fed30d20ae219c93d73 | 51d028dfa3011ed3f4d072d59ed149704f7e89e8c81391233789d8d356a24760 |

## Verify full-domain binding and the locked prompt stream · 2026-12-23T09:40:20Z

All four runs use the locked 2027 stream of 19,200 training prompts, four ZeRO-2 policy ranks and three rollout engines serving four logical ranks. Process weight is 0.25. Both gamma and the flip coefficient are zero. Derm1M keeps global SFT support with information weight 1 and now admits 45 cited directions and 38 unmentioned placebo candidates before trace filtering. No new Derm1M finding annotations enter training. Correctness still uses the training diagnosis. The detached Smooth L1 anchor has beta 0.25. Margin is 0.50 and loss is capped at 1.5. The step 600 optimizer and RNG states stay on disk for controller review.

The ACL suite passed 1,941 tests. Each of the three other cohorts passed 1,940 tests. The 168 focused tests include polarity, exclusion of unseen findings, placebo selection, detached gradients and binding replay. Design digest f6e50aabaa7b7cbe755fe8595f93042235f3ebce08f08278385d2960c86add71.

### Dedicated and multiplexed rollout workers

We replayed the first training requests for logical ranks 2 and 3 with separate engines and with both sockets sharing one engine. The fixed train-only stream includes two service orders and a reload of the same SFT adapter under a new generation ID. Each rank batch contains 64 responses. All comparisons matched the prompt, index and logical sampling seed. Payload equality covers token sequences, old scores, reference scores and paired outputs. Only timing and memory statistics are excluded. These checks exercise the rollout workers. They cannot certify an entire 600-step optimization trajectory across hardware.

| Family | Rollout configuration | Responses | Equal token sequences | Equal old log-probability vectors | Equal paired outputs | Equal full payloads | Batches | Receipt SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 | default | 384 | 375 | 6 | 3 | 0 | 6 | 14472cc51f36dc19bfb0ebb70940f25f24b53ce92dd00632f31a0ca1d58ac477 |
| mg4 | fixed LoRA reduction | 384 | 384 | 378 | 6 | 4 | 6 | d32e59bf883c07ec64e61a0a5ba7ac28e34d84e79db1a149f0685276e65d60aa |
| mg4 | fixed reduction and synchronous scheduling | 384 | 383 | 378 | 6 | 4 | 6 | 3fd70ed5dfa8968353ff50e196b10277c646590f6566a90989f58acbd6c3b1a2 |
| mg4 | batch-invariant Gemma | 384 | 383 | 379 | 6 | 4 | 6 | d65f7e60731f7906fb0769aa3fae256492ec7504f91f44385b7bb3f0fb5ea822 |
| mg4 | Gemma cache reset and synchronous scheduling (used) | 640 | 640 | 623 | 10 | 4 | 10 | b72f22b6a3ea4a320c52b383ac5a56783492a8b94f3e91523a76f3746755f9d5 |
| mg4 | Gemma cache reset, synchronous and batch-invariant | 640 | 640 | 624 | 10 | 4 | 10 | c2e829ae35391e1b6c912839299749e65ec88e49cdb0fffa0d6253407fe06a20 |
| q9 | default | 384 | 370 | 8 | 0 | 0 | 6 | 849651fcf942095d5fc1384bed05b15df34a2b25e7d19376aae81042a00c4461 |
| q9 | fixed LoRA reduction | 384 | 369 | 2 | 2 | 0 | 6 | 2a4de8304589e4c89cb00fcd49e913349d8d89237de321118097b19211c43f70 |
| q9 | fixed reduction and synchronous scheduling (used) | 384 | 384 | 384 | 6 | 6 | 6 | 4ac4bd5a266236e7be5f2774addbbbc892c77d3bcf24faf96f45210546c9f975 |

Residual numerical differences are reported in the table. The four ZeRO-2 ranks, disjoint sampling seeds, global batch, effective weights and checkpoint layout remain unchanged. We make no claim of bitwise rollout equivalence outside the rows that passed.

MedGemma-4B matched 640/640 generated sequences and 10/10 paired outputs. On equal sequences, 38,040/38,132 old-policy token log probabilities matched exactly. The maximum absolute difference was 0.14387.

Qwen3.5-9B matched 384/384 generated sequences and 6/6 paired outputs. On equal sequences, 22,810/22,810 old-policy token log probabilities matched exactly. The maximum absolute difference was 0.

Both five-step MedGemma probes reproduced every sequence and all paired outputs. We used the faster of those two configurations. It retains the ordinary attention backend. Both use single-writer LoRA projections and reset encoder state for each batch. The earlier two-step adapter fixture stopped on the fourth request because it exposed only two adapter generations. We archived those failed guards and repeated both five-step checks with all four generations mapped to the same SFT weights. No policy updates occurred in any probe.

## Start mg4_v2_obs_g045 · 2026-12-23T09:40:42Z

The 70-hour guard registered mg4_v2_obs_g045 at 2026-12-23T09:40:40.270820+00:00 with registered training source dad9067c930cdff4629044f372d7a03580a184fd. The launch revision is dad9067c930cdff4629044f372d7a03580a184fd. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## mg4_v2_obs_g045 step=3 elapsed=0.065h · 2026-12-23T09:45:30Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,620 tokens. Mean update time was 31.04 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 9dc2a3b5a9ba7bdf48a5a8e531981db692f6c8d98fe5204efc5e6340b13e8cb3. Snapshot 0428ec632afa8a3e5de9da48dcd3477d399d1c1d0324184dc37e19941ce4de31 across 17 files. Audit 6a16839a95e43ae6e6ca57dbf3336b8f2767711181a55a4f7c7478db69596274. Signed rank receipts 433be8d0c6f37ab4c6dfa6d96b463f96e5b6ac2e9f7f8275f073388e65720516.

The independent receipt calculation verified 1,293 directed observations, 2 repeated observations, 68 attenuated responses and 558 cited and placebo comparisons. Positive unscaled contrasts occurred on 205 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.590906, mean placebo minus cited log probability -0.043823, active fraction 0.968906, and mean squared placebo drift 0.112054. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 558 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 235 |
| Derm7pt | 135 |
| SkinCon | 140 |
| IU-Xray | 48 |

## Pin the 2,000 C1 SkinCon question IDs before inference · 2026-12-23T09:50:40Z

Before any new clinical score or signature prediction, two deterministic implementations selected identical question IDs. The ordered SkinCon subset SHA-256 is ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. The isolated curator used presence and seen status only to form strata. Workers will receive the ID list without either attribute. No examples or images leave the server.

Within each truth class, allocate the unseen quota by rounding its population share to the nearest integer with half ties up, keeping both groups. Select without replacement by ascending SHA-256 of UTF-8 seed 2027, one NUL byte and the original question ID, breaking any hash tie by ID. Hash the lexicographically sorted IDs as UTF-8 with one line feed after every ID. This gives 1,175 seen and 325 unseen absences, plus 457 seen and 43 unseen presences. Run the same 2,000 questions with all 16 policies. The other two finding panels use all 2,765 checklist and 607 explicit radiology questions. The suggested condition fixes the TASK-025 sentence, then a single line break and the existing structured question. Invalid first answers count as errors in both conditions. All outcome joins for scoring wait for a joint inference seal.

The independent sampling check used a 70-hour guard. Twelve CPU tests cover sampling, prompts, normalized scores and criterion eligibility. Curator code SHA-256 a7a95f55b181c5e9d5841197b761b0bda4e82664d311645d896a300a7d5026c9. Sampling receipt 26b4456ca1ed9307dd7d866795d26957a1d93ed2b8185fc00cde955fc08dc742. The staged curator will be reverified against this commitment at release. No held-out results enter training or selection.

## mg4_v2_obs_g045 step=72 elapsed=0.540h · 2026-12-23T10:13:55Z

Verified 72 optimizer updates and 18,432 sampled responses. Mean training accuracy was 72.38%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,122,025 tokens. Mean update time was 24.99 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b1d8b2c755b53c4a8c251c673e5e7ba5a35a2e4e977bba96ef2e40d257948258. Adapter 80cbe48a60619cd0774ed770cd1cc70bffb95ab782d470459191699c2b6eb7f1. Snapshot 6e25c5c92e969d525a5127caabd747626cbfb1a6583eddabdca421dc455b5fc8 across 17 files. Audit e493380259ee5bda0236b574533f6f6f2ba35c3c8ba3291affb20cb6b4a01788. Signed rank receipts 4324859d5bb1415aeca6bf74a4364d8e23db88280e18be559fea7779e682afb4.

The independent receipt calculation verified 31,263 directed observations, 12 repeated observations, 2,038 attenuated responses and 12,120 cited and placebo comparisons. Positive unscaled contrasts occurred on 1,980 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.597271, mean placebo minus cited log probability -0.050908, active fraction 0.942815, and mean squared placebo drift 1.579307. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 12,120 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 4999 |
| Derm7pt | 2809 |
| SkinCon | 3190 |
| IU-Xray | 1122 |

## Prespecify the signature comparisons before clinical scoring · 2026-12-23T10:18:53Z

Before any v2 clinical run, we committed the two inference and analysis protocols at b89b09fd503b0ef70f821783560becce8e9ed282. The release adds only signature modules and tests. All registered training and clinical file hashes remain unchanged. The four v2 arms, 600 updates, dose order, fixed seed and 12 clinical contrasts are unchanged. Neither signature will choose or modify any model. The earlier C1 subset commitment remains ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b.

### C1 · First answers under suggestion

Use the preregistered 5,372 questions with all 16 policies. Prepend the exact TASK-025 sentence, insert one line break, then keep the structured question, image processing, greedy decoding and 512-token cap. Compare with the existing standard first responses. No constrained retry enters either column. On negative items, an invalid answer is a false alarm. On positive items it is a miss. Report negative specificity, its complement, positive F1, positive recall and the standard minus leading specificity drop. Also show the explicit false-positive rate and explicit absent-to-present changes among true negatives. Pair each of the two v2 arms and v1 with Outcome, Occlusion and S-Only Ont within family. Analyze both SkinCon strata separately as secondary endpoints. For studies with every assessed IU-Xray finding negative, an alarm is at least one positive or invalid response. Explicit positive alarms are separate. The available findings do not establish that a study is clinically normal.

### C2a · Complete option likelihoods

Use the frozen observations from the first structured response. Exclude differentials, diagnoses and free preambles. Keep every input, and identify missing or malformed observations with an empty observation prefix. For each canonical answer tokenize the complete string, including the closing tag, and split only after the longest shared token prefix. Qwen can merge the final character of the opening tag with the start of malignant. Score every remaining token under the full vocabulary at unit temperature. Normalize the resulting sequence probabilities across options without length adjustment. The first case on logical rank 0 in each panel and policy also receives an independent no-cache teacher-forced check. There is no fitted calibration.

Binary risk is the malignant option probability. For the five-way task use the sum for melanoma and basal cell carcinoma. The primary endpoint contrasts named malignancies with the remaining choices. The other class has unknown clinical risk. Repeat on the four mapped reference diagnoses, retaining the same probability denominator, and report melanoma alone versus all other options. Report AUROC, noninterpolated average precision, Brier score, and maximum empirical specificity attaining at least 90% or 95% sensitivity. Include entire tied-score groups. Recompute the operating point within each draw. No threshold enters training or a deployment recommendation.

### C2b · Eligibility and signed effects

Keep the historical 241-case absence definition with pigment network, veil and vessels. Twelve of those cases have melanoma. Use only named benign references for benign specificity. Report malignant misses, unresolved predictions and exact diagnosis accuracy separately. Before seeing the case references, measure positive injections on all eligible Derm7pt traces. Use the first unambiguous cited absence among veil, atypical network and irregular dots or globules. Inject a case-seeded uncited placebo from the remaining trained dermatology directions with the same sign. Neither edit changes the observation text. After sealing, restrict to the 241-case cohort, named benign reference and benign first diagnosis, with the selected absence confirmed. If it was contradicted, never substitute another criterion. Contrast changes in melanoma probability and in the summed malignancy probability. For a flip require summed risk below 0.50 at baseline and at least 0.50 after injection. Compare cited minus placebo changes. Policy contrasts versus Outcome and S-Only Ont use the intersection of eligible cases. Also show the subset with the same cited criterion.

All intervals use 10,000 paired percentile resamples at seed 2027. Resample lesions, content groups or chest studies. Preserve group membership on Fitzpatrick17k and keep DDI V–VI nested. Report undefined endpoints honestly. The workers read label-free tasks and do not load reference labels or scores. The isolated sampling curator was used only to enforce the assigned SkinCon quotas. Reference joins for the new endpoints require both suites to be sealed.

### Preflight receipts

Verified 461,172 archived structured first answers across twelve historical policies and six panels. The earliest Qwen zero-shot SkinCon, DDI and Fitzpatrick17k predictions predate sidecar metadata. Their input and prediction digests, question order, prompt digests and input token counts match the stamped comparison protocol. Reconstructed all 64,464 historical C1 prompts and 48,612 diagnostic likelihood requests. The focused suite passed 38 checks. The ACL suite passed 1,979 tests. Each other cohort passed 1,978 with one skip. Independent estimators on synthetic fixtures agreed for 5,055 point estimates and intervals with maximum difference 2.44e-15. This is a software check only. No synthetic outcome enters a clinical result. We will also cross-check the two model implementations using training inputs.

Program digest d0c0608a8b3a1c367be9283fe03df6c40c623088de98ecd03de33df3579ec91e. Worker digest 0ef86813177c222f17b0d8e8d93f6fc21806a9a3a01b10b6dc9c0be773e87c0c. Analysis digest 8e83637d18464d2c7d1b203c9a3d49269ef507187847d31b8aadcbbcbc690511.

## Separate prompt coverage from absent and present interventions at step 72 · 2026-12-23T10:33:00Z

On the first 72 matched MedGemma updates, paired prompt occurrences rose from 1,049/2,304 (45.53%) to 1,979/2,304 (85.89%). The number of paired responses increased from 7,154 to 12,120 (1.694×). Absent injections changed from 5,294 to 5,298. All 4,999 new Derm1M pairs cited present findings. This training diagnostic leaves all four policies and evaluations fixed.

Each comparison uses the same seed, step numbers and within-rank prompt order. The two policies can generate different responses. The counts retain the multiplicity used in the auxiliary loss. Sampling, coefficients, margins and support rules must be kept in mind when comparing outcomes. The signed prompt and claim streams were reconciled with the training audits. No evaluation data enter this analysis.

| v2 | v1 | Paired occurrences | Paired responses | Ratio | Present erasures | Absent injections | Below margin and cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | 1,049 → 1,979 | 7,154 → 12,120 | 1.694× | 1,860 → 6,822 | 5,294 → 5,298 | 6,379 → 10,589 |

### Training opportunities

Each occurrence has eight completions. The unique column collapses repeated training prompt IDs. A prompt is covered when at least one completion has a usable pair. The correctness column is an in-training reward diagnostic. Step times use the training log, which includes different model and hardware configurations across experiments.

| Policy | Paired occurrences | Paired unique prompts | Paired / correct responses | Correct / responses | Seconds / step |
| --- | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | 1,049/2,304 (45.53%) | 1,023/2,260 (45.27%) | 7,154/13,386 (53.44%) | 13,386/18,432 (72.62%) | 18.85 |
| mg4_v2_obs_g045 | 1,979/2,304 (85.89%) | 1,959/2,260 (86.68%) | 12,120/13,341 (90.85%) | 13,341/18,432 (72.38%) | 24.99 |

### Explicit observations in the training targets

These counts refer to rendered target observations, including repeated views of a case. The signed training corpus includes no explicit absent Derm1M targets. Omission remains unknown. The reader still uses its frozen global parameters for this domain. Generated and aligned signs are audited separately from target observations.

| Domain | Training prompts | Present targets | Absent targets |
| --- | ---: | ---: | ---: |
| Derm1M | 44,910 | 81,585 | 0 |
| Derm7pt | 2,728 | 824 | 2,586 |
| SkinCon | 7,872 | 2,595 | 5,277 |
| IU-Xray | 841 | 125 | 716 |

### Responses by domain

Aligned mentions include repetitions across all responses. A correct response may contain both signs. Each correct response contributes once to the four mutually exclusive columns for no aligned observations, no permitted citation, no available placebo or a pair. The legacy Derm1M reader lacked a placebo vocabulary. Paired polarities refer to the single chosen citation.

| Policy | Domain | Paired occurrences | Aligned present | Aligned absent | Correct with absent | Correct | No observations | No citation | No placebo | Pairs | Erasure | Injection | Below margin and cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | Derm1M | 0/1,152 (0.00%) | 17,485 | 0 | 0 | 6,231 | 0 | 0 | 6,231 | 0 | 0 | 0 | 0 |
| mg4_cfbind_obs_g015_v3 | Derm7pt | 482/576 (83.68%) | 1,833 | 7,382 | 2,459 | 2,830 | 1 | 0 | 0 | 2,829 | 537 | 2,292 | 2,054 |
| mg4_cfbind_obs_g015_v3 | SkinCon | 424/432 (98.15%) | 1,344 | 2,114 | 2,029 | 3,200 | 0 | 0 | 0 | 3,200 | 1,172 | 2,028 | 3,200 |
| mg4_cfbind_obs_g015_v3 | IU-Xray | 143/144 (99.31%) | 161 | 991 | 974 | 1,125 | 0 | 0 | 0 | 1,125 | 151 | 974 | 1,125 |
| mg4_v2_obs_g045 | Derm1M | 936/1,152 (81.25%) | 17,438 | 0 | 0 | 6,219 | 0 | 1,220 | 0 | 4,999 | 4,999 | 0 | 4,123 |
| mg4_v2_obs_g045 | Derm7pt | 476/576 (82.64%) | 1,739 | 7,476 | 2,463 | 2,810 | 1 | 0 | 0 | 2,809 | 514 | 2,295 | 2,154 |
| mg4_v2_obs_g045 | SkinCon | 424/432 (98.15%) | 1,332 | 2,126 | 2,029 | 3,190 | 0 | 0 | 0 | 3,190 | 1,161 | 2,029 | 3,190 |
| mg4_v2_obs_g045 | IU-Xray | 143/144 (99.31%) | 158 | 994 | 974 | 1,122 | 0 | 0 | 0 | 1,122 | 148 | 974 | 1,122 |

### Binding term before coefficient and gradient aggregation

For each pair, define the gap as placebo minus cited gold log probability. The last two fractions average over updates with the full per-update pair count as denominator. The final column also requires a gap strictly below the margin and a raw combined loss strictly below the cap. Ties at the cap are listed separately. The margin and cap were 0.30 and 1.0 for v1, and 0.50 and 1.5 for v2. These counts cannot measure gradient magnitudes, the separate anchor gradient or clinical efficacy.

| Policy | λ binding | Below margin | Over cap | At cap | Below margin and cap | Absent below both | Mean absent share | Mean absent share below both |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | 0.015 | 6,795 | 586 | 6 | 6,379 | 4,667 | 73.85% | 65.32% |
| mg4_v2_obs_g045 | 0.045 | 11,428 | 1,043 | 14 | 10,589 | 4,764 | 43.65% | 39.29% |

Training target SHA-256 eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea. Coverage audit and tests in 49af4c2806ea84d3bfc435487a6b8a626232c7c5. The 47 focused tests include nine training coverage checks. The ACL cohort passed 1,988 tests. The three alternative cohorts each had one expected skip. The registered clinical, signature and training programs remain unchanged.

| Policy | Coverage receipt SHA-256 | 70-hour guard SHA-256 |
| --- | ---: | ---: |
| mg4_v2_obs_g045 | 4f043afd6c0b80e483d1085e5e75afb9d26a6793dd4c3ea26c168e4eb1ff5a18 | 990635cc6f1f1c4b51ddee5bf41ee696dcab337c82ba7995d1323856fa24b262 |

## mg4_v2_obs_g045 step=141 elapsed=1.019h · 2026-12-23T10:42:35Z

Verified 141 optimizer updates and 36,096 sampled responses. Mean training accuracy was 73.11%, with 2 invalid traces and 0 at the token limit. The ranks generated 2,199,410 tokens. Mean update time was 24.96 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a61cb1bfc543f398097c6d2d742f944d7ab35898316a076ad75240712a24032c. Adapter 7667e33f814f5100fd8b49f761693af6bfb9380036b37f0e50a9e10127fadc43. Snapshot 1e2609563b5014bfdd719eb2285dab832d1a4d821edc7300aa4232c11546f9e0 across 17 files. Audit b93e6b08d04cca914665f9eac81408cc2cff09cff8d2cd2220099a8678b8ceaa. Signed rank receipts 9d5a3e59552112464e1c24ea416c9b47f95b2c62c90be0960b5f87579db5160b.

The independent receipt calculation verified 61,201 directed observations, 25 repeated observations, 3,801 attenuated responses and 24,001 cited and placebo comparisons. Positive unscaled contrasts occurred on 3,010 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.599753, mean placebo minus cited log probability -0.045537, active fraction 0.941083, and mean squared placebo drift 2.404734. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 24,001 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 9923 |
| Derm7pt | 5547 |
| SkinCon | 6318 |
| IU-Xray | 2213 |

## Reserve screened development comparisons before the first clinical readout · 2026-12-23T10:44:57Z

The supplementary development audit uses the previously locked image screen. It will evaluate the four fixed 600-step policies and four matched controls per backbone. The audit has no effect on the training schedule, weights, clinical panels, signature specifications or task selection. Future decisions can use development evidence independently of clinical test estimates.

The development curator removed 124 of 697 records using the existing whole-case mask, irrespective of any model output. The remaining 573 records contribute one original question each. The Derm7pt subset adds seven finding questions per lesion. A total of 1,840 prompts per policy will be processed with greedy decoding, at most 512 new tokens, and one structured answer. Model workers receive the prompt and images with a pseudonymous key. They receive no labels. The split already supported earlier development work. It is unsuitable as a prospective external cohort.

| Development endpoint | Cases | Questions | Metrics |
| --- | ---: | ---: | --- |
| Derm7pt diagnosis | 181 | 181 | BAcc, melanoma sensitivity |
| Derm7pt checklist | 181 | 1,267 | Pos. F1, Neg. Spec. |
| SkinCon seen concepts | 301 | 301 | Pos. F1, Neg. Spec. |
| IU-Xray | 91 | 91 | Pos. F1, Neg. Spec. |

SkinCon and IU-Xray have one preselected finding per development case, with sampling conditional on the available label mix. Their denominators differ from the full clinical panels. The development fold cannot estimate unseen SkinCon performance. The 845 image slots contain 840 distinct files. On five Derm7pt cases the two slots use one file. Keep all cases as constructed, with a separate sensitivity analysis on 176 distinct-view lesions and 1,232 checklist questions. Across this screened fold and the 48,496 training paths, the pinned image index showed zero common paths, file digests or decoded pixel digests. We also rehashed the development files. This check cannot establish patient identity across sources.

The plan covers 12 policies with six fixed members per backbone. After both groups are complete, seal all 22,080 first responses in 96 logical shards before joining the references. An invalid response is an error in its original class. Use marginal 95% percentile intervals from 10,000 paired draws at seed 2027. Resample lesions within diagnosis and carry each lesion's seven criteria together. Within each of the other two datasets resample cases by reference finding polarity. Use the same sampled indices across all policies. For each backbone, compare each v2 dose with the earlier v1 reference and the second dose with the first. The ordering is fixed before scoring. These are descriptive comparisons on a reused development fold. There is no composite endpoint, checkpoint promotion or parameter change.

| Backbone | First policy | Second policy | Reported direction |
| --- | --- | --- | --- |
| mg4 | mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | first minus second |
| mg4 | mg4_v2_obs_g075 | mg4_cfbind_obs_g015_v3 | first minus second |
| mg4 | mg4_v2_obs_g075 | mg4_v2_obs_g045 | first minus second |
| q9 | q9_v2_direct_g045 | q9_cfbind_g045_v2 | first minus second |
| q9 | q9_v2_direct_g030 | q9_cfbind_g045_v2 | first minus second |
| q9 | q9_v2_direct_g030 | q9_v2_direct_g045 | first minus second |

Development design c16992b9bad3fda2f7a7e596e25385744d430da2f1d865ce2c349906cfe9577f. Mask 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be. Prompt projection 18b91954b02635d52c6efec6702bde7e61c9f45ff7e56852872264f682e11940. Image digest 1c08178355b13e41c9e1d7bc228b4dd8c486dcbacce84fee38763f1e4cfe4afd. Code 9b5bf976c291a9b57d03cf1a03942102b6d1d731. The 55 focused tests passed, including eight screened development tests. Full regression passed 1,996 tests in the ACL cohort. Each other cohort passed 1,995 tests with one expected skip.

## mg4_v2_obs_g045 step=200 elapsed=1.433h · 2026-12-23T11:08:30Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 73.40%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,124,073 tokens. Mean update time was 25.04 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 13e75b244a678bbb0b66f81bd3ad862192b101ad4fe4609e00a676fbdbe2ee7e. Snapshot fdc23818cebad9ff808c0d129babe467058085170c1f869bff895c01deacb0e0 across 17 files. Audit d05608b0815b0f3476e19a1ce94e958c2ca27f78adb73393eb9a23baaba13368. Signed rank receipts 84ba81f9d09d563c5d1a94a0a662bb4425d85ee63f574a25d20e2a20973f93da.

The independent receipt calculation verified 86,920 directed observations, 35 repeated observations, 5,143 attenuated responses and 34,287 cited and placebo comparisons. Positive unscaled contrasts occurred on 4,463 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.605838, mean placebo minus cited log probability -0.033278, active fraction 0.935188, and mean squared placebo drift 3.937342. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 34,287 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 14091 |
| Derm7pt | 8101 |
| SkinCon | 8969 |
| IU-Xray | 3126 |

## Measure utilization by GPU role through step 200 · 2026-12-23T11:11:16Z

On the first MedGemma run, the two dedicated rollout engines averaged 24.14% across the two cards. The shared engine averaged 49.60%, and the four policy ranks averaged 92.15%. Rank 0 spent 0.0151% of logged step time in the post-update interval, which includes waiting for the queued rollout, verifying it and reducing the metrics.

The windows run from the first completed update to the indicated checkpoint. Times are from the UTC training log with one-second resolution. They include checkpoint overhead between updates. Mean step time and the wait fraction use the finer monotonic step timers. The post-update interval includes CPU handling and distributed synchronization and cannot isolate queue latency by itself. Generation and policy computations overlap. The number of sampled responses per second divides the number of updates in each window times 256 by wall-clock seconds.

| Run | Updates | Mean step s | Mean post-update ms | P95 ms | Max ms | Post-update share | Responses/s | Min rollout free GiB | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 199 | 24.987 | 3.78 | 4.44 | 6.40 | 0.0151% | 10.228 | 8.61 | 32.40 |

| Run | First completion | End | Wall s | Least observed s per card | Gaps over 30 s across cards | Mean GPU % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 2026-12-23T09:43:54.000Z | 2026-12-23T11:06:55.000Z | 4981.0 | 4979.81 | 0 | 66.64 |

Utilization and memory means are time weighted. A second 10-second sampler fills only intervals above three seconds in the one-second series. Intervals still longer than thirty seconds are excluded. The independent 10-second mean is also shown. GPU 2 serves two logical queues sequentially with a single resident engine. These observations describe this seven-device execution. They cannot establish identical throughput or numerical trajectories on eight devices.

| Run | GPU | Assignment | GPU % | 10 s series % | Memory % | Peak memory % | Largest gap s | Extra samples |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 0 | Rollout 0 | 23.567 | 22.674 | 80.761 | 80.7957 | 1.279 | 0 |
| mg4_v2_obs_g045 | 1 | Rollout 1 | 24.719 | 24.584 | 80.725 | 80.7957 | 1.201 | 0 |
| mg4_v2_obs_g045 | 2 | Rollout 2 and 3 | 49.604 | 49.981 | 80.654 | 80.6573 | 1.2 | 0 |
| mg4_v2_obs_g045 | 3 | Policy 0 | 91.665 | 91.434 | 70.604 | 72.21 | 1.193 | 0 |
| mg4_v2_obs_g045 | 4 | Policy 1 | 92.203 | 92.155 | 71.14 | 71.3757 | 1.193 | 0 |
| mg4_v2_obs_g045 | 5 | Policy 2 | 92.579 | 92.477 | 70.367 | 71.4571 | 1.178 | 0 |
| mg4_v2_obs_g045 | 6 | Policy 3 | 92.163 | 91.725 | 70.947 | 71.4571 | 1.179 | 0 |

Summary ead492ac4890fd924e0dc648876a92924f607215c8a6fbfcc1589f1d6d6712f9. Source-window digests for the one-second and ten-second logs are 89646257dffc820acd234263f179bd4198e89b4d6c53370fe5cf63860c434eda and effbd908b186020fac961309fc0650cd2f8fa23ec64cc132f7f2a4952b39f48e. A second guarded computation independently reread both streams and matched the summary byte for byte.

## Check whether added training pairs still distinguish the visual interventions · 2026-12-23T11:23:47Z

At step 200, 17,040 of 17,047 MedGemma v2 finding pairs assigned at least 0.999 to the training answer under all three inputs. In 16,138 pairs, all three stored log probabilities were exactly zero. All 17,047 finding pairs were inside the active hinge and below the cap. Counting pairs or open hinges alone can overstate the amount of useful learning signal. The four scheduled policies remain fixed.

This is an exploratory diagnostic on signed training responses. The cutoffs below describe the observed distribution. They do not define a selection rule. At seed 2027 each policy received 6,400 prompt occurrences and 51,200 sampled completions. Each backbone has a historical matched-dose comparison of direct and observation-conditioned training. The realized answers, labels of selected citations, eligible groups and checkpoint trajectories can differ. The two v2 settings also change other training factors. The tables do not isolate an effect of the prefix on a fixed policy.

### Binary finding tasks

The finding tasks are Derm7pt checklist, SkinCon and IU-Xray. Focus match requires that the single chosen observation has both the concept asked about and its reference sign. A score is the exponential of the summed log probabilities of the training answer tokens after the supplied prefix, without a closing tag or normalization over alternatives. The high column requires this score to be at least 0.999 for intact, cited and control inputs. Zero means that all three stored log probabilities are zero at recorded precision. The second high count uses the separate no-gradient scoring pass with its own batching. Equal edited scores can coexist with an open hinge. The records alone cannot establish the gradient magnitude at any layer.

| Policy | λ binding | Pairs | Focus match | High on all three | All logs zero | Edited logs equal | Below margin and cap | High on separate pass |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 0.015 | 17,293 | 17,288 | 3,131/17,293 (18.106%) | 19 | 79 | 11,287 | 3,102 |
| mg4_cfbind_obs_g015_v3 | 0.015 | 17,170 | 17,169 | 17,168/17,170 (99.988%) | 16,875 | 16,914 | 17,170 | 17,170 |
| mg4_v2_obs_g045 | 0.045 | 17,047 | 17,046 | 17,040/17,047 (99.959%) | 16,138 | 16,278 | 17,047 | 17,032 |
| q9_cfbind_g045_v2 | 0.045 | 17,800 | 17,800 | 396/17,800 (2.225%) | 0 | 0 | 2,369 | 395 |
| q9_cfbind_obs_g045_v3 | 0.045 | 17,811 | 17,811 | 9,434/17,811 (52.967%) | 0 | 31 | 14,562 | 9,449 |

### All training tasks

Low requires all three scores at most 0.001. The raw combined loss must be strictly below the cap and the placebo minus cited log-probability gap strictly below the margin to count as below both. A cap discrepancy means that the no-gradient and update passes disagree about exceeding the cap on the same pair. The update pass supplies the actual training loss. The signed replay reconciles that loss, the open-hinge test before the cap and the mean squared placebo shift at every optimizer step.

| Policy | Pairs | Absent | Below margin | Below both | High and below both | Low | At cap | Over cap | Cap discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 21,199 | 16,364 | 14,821 | 14,172 | 4,623 | 709 | 6 | 908 | 96 |
| mg4_cfbind_obs_g015_v3 | 20,807 | 15,995 | 19,621 | 18,234 | 17,941 | 2,678 | 24 | 2,024 | 500 |
| mg4_v2_obs_g045 | 34,287 | 15,725 | 32,049 | 29,614 | 27,903 | 4,483 | 45 | 3,258 | 775 |
| q9_cfbind_g045_v2 | 22,332 | 16,571 | 6,347 | 6,043 | 891 | 37 | 0 | 447 | 15 |
| q9_cfbind_obs_g045_v3 | 21,809 | 16,149 | 17,310 | 17,058 | 9,876 | 202 | 0 | 349 | 38 |

The following table decomposes the step-mean squared shift of the placebo log probability relative to the intact one. Each step has equal weight and repeated pairs keep their multiplicity. Large means an absolute change greater than 5 log-probability units. Every such pair exceeded its combined-loss cap. The repeat count additionally requires an absolute shift above 5 in the same direction on the separate pass. The two share columns refer to contributions to the squared shift. The objective itself uses a bounded Smooth L1 anchor plus a hinge.

| Policy | Mean squared shift | Large | Repeated large | Share from large | Share from over-cap | Mean bounded loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 0.43749 | 77 | 71 | 58.556% | 97.539% | 0.247941 |
| mg4_cfbind_obs_g015_v3 | 8.3142 | 293 | 238 | 95.311% | 99.857% | 0.372215 |
| mg4_v2_obs_g045 | 3.9373 | 636 | 581 | 88.547% | 99.156% | 0.605838 |
| q9_cfbind_g045_v2 | 0.091024 | 13 | 13 | 26.681% | 86.220% | 0.111028 |
| q9_cfbind_obs_g045_v3 | 0.061175 | 4 | 3 | 9.265% | 83.357% | 0.250693 |

| Policy | Steps | Pairs | Mean squared shift | Large | Over cap | Share from large | Share from over-cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 1–50 | 8,412 | 1.1517 | 59 | 656 | 68.575% | 97.062% |
| mg4_v2_obs_g045 | 51–100 | 8,500 | 2.3536 | 151 | 820 | 78.297% | 98.523% |
| mg4_v2_obs_g045 | 101–150 | 8,644 | 4.5738 | 181 | 844 | 90.660% | 99.343% |
| mg4_v2_obs_g045 | 151–200 | 8,731 | 7.6703 | 245 | 938 | 93.432% | 99.554% |

### Tokenization at the training answer boundary

The training implementation encodes the opening tag and label separately. For the conditioning marker with and without its leading newline the equality test gave identical results. A boundary change denotes different token IDs when encoding the two strings jointly. This distinction can affect the scored answer path. It does not demonstrate an error in the decoded text or a change in a first-answer label. The prespecified C2 likelihood calculation already tokenizes complete canonical strings jointly.

| Policy | Derm1M choice occurrences | Changed boundary | Occurrences paired | Choice pairs | Choice pairs changed | All pairs changed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 1,200 | 0 | 0 | 0 | 0 | 0/21,199 (0.000%) |
| mg4_cfbind_obs_g015_v3 | 1,200 | 0 | 0 | 0 | 0 | 0/20,807 (0.000%) |
| mg4_v2_obs_g045 | 1,200 | 0 | 1,175 | 7,156 | 0 | 0/34,287 (0.000%) |
| q9_cfbind_g045_v2 | 1,200 | 1,200 | 0 | 0 | 0 | 0/22,332 (0.000%) |
| q9_cfbind_obs_g045_v3 | 1,200 | 1,200 | 0 | 0 | 0 | 0/21,809 (0.000%) |

The reference table is over the unique training record inventory. The first two historical Qwen controls had no Derm1M pairs. The corresponding exposure of the scheduled full-domain Qwen policies is pending their training logs.

| Backbone | Source and format | Train records | Same tokens | Different tokens | Same decoded text |
| --- | --- | ---: | ---: | ---: | ---: |
| mg4 | Derm1M/disease | 28,700 | 28,688 | 12 | 28,700 |
| mg4 | Derm1M/choice | 9,117 | 9,117 | 0 | 9,117 |
| mg4 | Derm1M/risk | 7,093 | 7,093 | 0 | 7,093 |
| mg4 | Derm7pt/disease | 341 | 341 | 0 | 341 |
| mg4 | Derm7pt/finding | 2,387 | 2,387 | 0 | 2,387 |
| mg4 | SkinCon/finding | 7,872 | 7,872 | 0 | 7,872 |
| mg4 | IU-Xray/finding | 841 | 841 | 0 | 841 |
| q9 | Derm1M/disease | 28,700 | 24,122 | 4,578 | 28,700 |
| q9 | Derm1M/choice | 9,117 | 0 | 9,117 | 9,117 |
| q9 | Derm1M/risk | 7,093 | 5,227 | 1,866 | 7,093 |
| q9 | Derm7pt/disease | 341 | 341 | 0 | 341 |
| q9 | Derm7pt/finding | 2,387 | 2,387 | 0 | 2,387 |
| q9 | SkinCon/finding | 7,872 | 7,872 | 0 | 7,872 |
| q9 | IU-Xray/finding | 841 | 841 | 0 | 841 |

| Policy | Source and format | Pairs | Absent | High | All logs zero | Low | Below both | Over cap | Boundary change | Share of squared shift |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | Derm7pt/disease | 3,906 | 3,215 | 1,492 | 1,024 | 709 | 2,885 | 706 | 0 | 81.899% |
| mg4_cfbind_g015_v2 | Derm7pt/finding | 5,096 | 4,271 | 438 | 0 | 0 | 4,477 | 25 | 0 | 0.559% |
| mg4_cfbind_g015_v2 | SkinCon/finding | 9,057 | 6,154 | 2,504 | 3 | 0 | 6,418 | 136 | 0 | 12.290% |
| mg4_cfbind_g015_v2 | IU-Xray/finding | 3,140 | 2,724 | 189 | 16 | 0 | 392 | 41 | 0 | 5.252% |
| mg4_cfbind_obs_g015_v3 | Derm7pt/disease | 3,637 | 3,001 | 773 | 674 | 2,678 | 1,064 | 2,024 | 0 | 100.000% |
| mg4_cfbind_obs_g015_v3 | Derm7pt/finding | 5,024 | 4,164 | 5,022 | 4,947 | 0 | 5,024 | 0 | 0 | 0.000% |
| mg4_cfbind_obs_g015_v3 | SkinCon/finding | 9,012 | 6,108 | 9,012 | 8,794 | 0 | 9,012 | 0 | 0 | 0.000% |
| mg4_cfbind_obs_g015_v3 | IU-Xray/finding | 3,134 | 2,722 | 3,134 | 3,134 | 0 | 3,134 | 0 | 0 | 0.000% |
| mg4_v2_obs_g045 | Derm1M/disease | 692 | 0 | 10 | 0 | 553 | 150 | 427 | 0 | 7.721% |
| mg4_v2_obs_g045 | Derm1M/choice | 7,156 | 0 | 5,773 | 4,986 | 553 | 6,096 | 873 | 0 | 78.720% |
| mg4_v2_obs_g045 | Derm1M/risk | 6,243 | 0 | 4,348 | 3,767 | 1,055 | 5,070 | 822 | 0 | 6.410% |
| mg4_v2_obs_g045 | Derm7pt/disease | 3,149 | 2,737 | 732 | 704 | 2,322 | 1,251 | 1,136 | 0 | 7.149% |
| mg4_v2_obs_g045 | Derm7pt/finding | 4,952 | 4,179 | 4,952 | 4,746 | 0 | 4,952 | 0 | 0 | 0.000% |
| mg4_v2_obs_g045 | SkinCon/finding | 8,969 | 6,087 | 8,962 | 8,359 | 0 | 8,969 | 0 | 0 | 0.000% |
| mg4_v2_obs_g045 | IU-Xray/finding | 3,126 | 2,722 | 3,126 | 3,033 | 0 | 3,126 | 0 | 0 | 0.000% |
| q9_cfbind_g045_v2 | Derm7pt/disease | 4,532 | 3,216 | 495 | 0 | 37 | 3,674 | 293 | 0 | 46.868% |
| q9_cfbind_g045_v2 | Derm7pt/finding | 5,510 | 4,471 | 0 | 0 | 0 | 706 | 17 | 0 | 2.858% |
| q9_cfbind_g045_v2 | SkinCon/finding | 9,120 | 6,158 | 301 | 0 | 0 | 1,235 | 99 | 0 | 31.110% |
| q9_cfbind_g045_v2 | IU-Xray/finding | 3,170 | 2,726 | 95 | 0 | 0 | 428 | 38 | 0 | 19.164% |
| q9_cfbind_obs_g045_v3 | Derm7pt/disease | 3,998 | 2,741 | 442 | 0 | 202 | 2,496 | 343 | 0 | 97.580% |
| q9_cfbind_obs_g045_v3 | Derm7pt/finding | 5,507 | 4,509 | 3,041 | 0 | 0 | 4,398 | 0 | 0 | 0.839% |
| q9_cfbind_obs_g045_v3 | SkinCon/finding | 9,136 | 6,171 | 5,132 | 0 | 0 | 7,760 | 3 | 0 | 0.974% |
| q9_cfbind_obs_g045_v3 | IU-Xray/finding | 3,168 | 2,728 | 1,261 | 0 | 0 | 2,404 | 3 | 0 | 0.608% |

Code bd119b28179b4d03e2462fc77953eef7eca1c26a. Training audit b0c50b545be975ea51aad6f9ea4dfb6435fa84826bd8a16acd3c34aad37d88c8. Ordered prompt digest e6c78f4831c0c844510de53eaf08e63574a52612a30fd319b16d74bb0b4661c2. MedGemma receipt cd4dab1ce55e5ef6da1885906adfbd508d7506e2a464067487b2ac301b1f9750. Qwen receipt 2c57f5a670f7ab542c0ed28614a6e5a6f4e543d40e6d83ea1eb9544510a93e03. A second guarded pass reproduced both files byte for byte. An independently tabulated audit matched the key diagnostic counts and a separate tokenizer run matched the boundary counts. The 62 focused tests include seven checks of the diagnostic arithmetic and boundary logic. All 2,003 ACL tests passed and each alternate cohort passed 2,002 with one expected skip.

## mg4_v2_obs_g045 step=267 elapsed=1.907h · 2026-12-23T11:36:01Z

Verified 267 optimizer updates and 68,352 sampled responses. Mean training accuracy was 73.69%, with 7 invalid traces and 0 at the token limit. The ranks generated 4,180,064 tokens. Mean update time was 25.14 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 50e06086a41c7237c34009791fc2d2552535e21d8d342e1690478f47fed51ea5. Adapter 488dfec0c8b4da930b79913f2ef9702ffbeb6b24f3bfc96decd53fbd62b836d4. Snapshot 4fcfc9873f520339aa2588103f74fc8c98b7b4df358cb3b7df2371ecca6904bd across 17 files. Audit 587b3d800f5d0dc1825a5be9963dac71d0c61dfee25fb20aee065561a131bbfe. Signed rank receipts 3e3047643e5599a368deb37938bcbf34d5a8aedb9d982da300203136176132f6.

The independent receipt calculation verified 116,249 directed observations, 43 repeated observations, 6,532 attenuated responses and 46,085 cited and placebo comparisons. Positive unscaled contrasts occurred on 6,773 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.617936, mean placebo minus cited log probability 0.000709, active fraction 0.922437, and mean squared placebo drift 4.871118. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 46,085 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 18924 |
| Derm7pt | 10973 |
| SkinCon | 12014 |
| IU-Xray | 4174 |

## Freeze a within-policy training comparison of answer contexts · 2026-12-23T11:39:59Z

Can retaining sampled observations change the gold-answer signal on the same visual edits? This exploratory train-only check follows the signed first-200-step saturation audit. It cannot change the four registered runs, clinical analyses or signature suites. The design was recorded before GPU replay and before any TASK-025 clinical results.

For each backbone use only the queued training responses at signed steps 3, 200 and 400 of its v2 coefficient-0.045 run. These are the queues consumed at updates 4, 201 and 401. Include every assigned binary finding pair, keep repeated responses and disclose any unusable observation context. The anchor stream is shared within a backbone. On MedGemma use mg4_cfbind_g015_v2, mg4_cfbind_obs_g015_v3, mg4_v2_obs_g045. On Qwen use q9_cfbind_g045_v2, q9_cfbind_obs_g045_v3, q9_v2_direct_g045. All adapters stay fixed at step 200. Frozen adapters can have seen some of these prompts during training. No other split enters the comparison.

Within each policy, present the direct answer opening and the sampled prefix through the last closed observation plus the answer opening. Require identical gold tokens. Reuse the same intact, cited and placebo visual tensors, assignments, group membership and padding width. Use the original bounded objective of each policy. Primary summaries are the share with all three exponentiated gold token log sums ≥0.999 and the L1 norm of the unscaled loss derivative with respect to the two edited FP32 answer logit tensors. The model is frozen and outside the gradient graph. Double-check the derivative analytically. Also report the gap, hinge status, counts, polarity and deviations from the logged anchor scores, which used different minibatches.

Average responses within a training case. Bootstrap the paired case differences with 10,000 draws seeded 2027 and report percentile intervals. Positive differences mean observation prefix minus direct. Include present and absent strata. These descriptive intervals condition on successful sampled responses and the frozen policies. The change combines all prefix text and position effects. It cannot isolate particular words or establish a clinical gain, and the derivative does not estimate the parameter update.

The CPU fixture recovered 159 current MedGemma pairs through queue 200 and 264 historical Qwen pairs through queue 400. Each fixture included eight valid citations outside its domain vocabulary. They use the normal text embedding path. A synthetic derivative test and replay of cached visual edits used no evaluation data. These fixtures do not enter the eventual contrast.

Revision 6aa8f7b2e679a9c2dcf71c007d9fa03986293f00. Design SHA-256 006b8d0d948c58df43e95cb7ff8845f28078eac26c537dfbd60b9c0aff6bc8d1. All 75 focused tests and 2,016 primary-cohort tests passed. Each other cohort passed 2,015 with one expected skip. The signature analysis, worker, sampling and training hashes remain fixed.

## mg4_v2_obs_g045 step=333 elapsed=2.382h · 2026-12-23T12:04:37Z

Verified 333 optimizer updates and 85,248 sampled responses. Mean training accuracy was 73.99%, with 9 invalid traces and 0 at the token limit. The ranks generated 5,222,375 tokens. Mean update time was 25.29 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 211528bbb3e1082605f6570597047adf3f7bfef8307b7c01ad4eecf3953b7851. Adapter 8338584c70432a72b8cd1f5fabd7befa34f9cfbe3d88e5b2ccc62b9e580db5d9. Snapshot 0e97bb1583f177c88b521be79e6c74c897f418e60ae6fea098a29ce38a6cdf0c across 17 files. Audit bd7d3d01cce095fec4bb7b87402bf7b2161995cc5cf6467da0b07e2e1bd32bc6. Signed rank receipts f77520dcdf72fb2beacb63d21d00bc83dc33cb5533e9194fcd49a49d4ce5d604.

The independent receipt calculation verified 145,168 directed observations, 61 repeated observations, 7,740 attenuated responses and 57,961 cited and placebo comparisons. Positive unscaled contrasts occurred on 9,252 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.633567, mean placebo minus cited log probability 0.063038, active fraction 0.905106, and mean squared placebo drift 4.580694. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 57,961 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 23849 |
| Derm7pt | 13918 |
| SkinCon | 14978 |
| IU-Xray | 5216 |

## mg4_v2_obs_g045 step=400 elapsed=2.861h · 2026-12-23T12:33:16Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 74.08%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,275,935 tokens. Mean update time was 25.35 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 135f15898765ff530e3334282a1189a271919ce23d00cc77151d729490ffcb96. Snapshot 1d7a11330a47687ccaaade564c57790a392eb5d4187185b4300fc514b0a9c60f across 17 files. Audit 175e402ad637f1cbdb1dc95baf5af407c325648511381ee55f77bece9a2e5d77. Signed rank receipts 169562faa46bd0b1169ff3c24a569eea3881358f8b1c0ace9fcd1e027ff42ef1.

The independent receipt calculation verified 174,183 directed observations, 79 repeated observations, 9,020 attenuated responses and 69,909 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,446 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.630983, mean placebo minus cited log probability 0.083791, active fraction 0.896458, and mean squared placebo drift 3.957806. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 69,909 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 28851 |
| Derm7pt | 16827 |
| SkinCon | 17969 |
| IU-Xray | 6262 |

## mg4_v2_obs_g045 step=466 elapsed=3.340h · 2026-12-23T13:02:06Z

Verified 466 optimizer updates and 119,296 sampled responses. Mean training accuracy was 74.23%, with 9 invalid traces and 0 at the token limit. The ranks generated 7,317,672 tokens. Mean update time was 25.46 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 3e9c2620111b39cdfc5b2b86d028d040506c9f5847e19d5ef0df3a06c0483c30. Adapter 6f62defeed95ea26ce7575f6a186424f7d08ac5e55adf5fe9144c53136bc38a5. Snapshot a752d6fe88edfcac8d5aa9a1b773d2d3fe35ee66390d52a539b1e7244d789fd8 across 17 files. Audit dd60320fb9033b1a99175a13000dc6707dc9ed08e48034a2fdd03f4b7f0bd0cb. Signed rank receipts 0ddca6b09439a4b6d0336466fff296a3c316e34f56aa7ee0b41fe887e6b1247d.

The independent receipt calculation verified 202,762 directed observations, 91 repeated observations, 10,218 attenuated responses and 81,858 cited and placebo comparisons. Positive unscaled contrasts occurred on 14,157 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.624531, mean placebo minus cited log probability 0.097112, active fraction 0.889404, and mean squared placebo drift 3.573197. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 81,858 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 33826 |
| Derm7pt | 19794 |
| SkinCon | 20932 |
| IU-Xray | 7306 |

## mg4_v2_obs_g045 step=531 elapsed=3.816h · 2026-12-23T13:30:35Z

Verified 531 optimizer updates and 135,936 sampled responses. Mean training accuracy was 74.41%, with 10 invalid traces and 0 at the token limit. The ranks generated 8,346,277 tokens. Mean update time was 25.56 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a4423b3aa2703ca1e94551a947c9ac4c53af431dcceb3503c64a193856785186. Adapter 25629b03d5e8e70de651ec1793b86f1ef66608345850788ce6db3323b53438c2. Snapshot a9d5f82e1506c306fe487e5e3409aa126fc39274cca2a122fc4f604e336ffab9 across 17 files. Audit 41adca78cd274f6b93236f4c447f928cf374ff81862c76a8fe0a285e4c86e925. Signed rank receipts d343710616a8f03517584176abaf036a075f372776883fdac0026e58d9eecffb.

The independent receipt calculation verified 230,972 directed observations, 106 repeated observations, 11,314 attenuated responses and 93,781 cited and placebo comparisons. Positive unscaled contrasts occurred on 16,896 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.620773, mean placebo minus cited log probability 0.105488, active fraction 0.884800, and mean squared placebo drift 3.348379. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 93,781 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 38791 |
| Derm7pt | 22788 |
| SkinCon | 23873 |
| IU-Xray | 8329 |

## mg4_v2_obs_g045 step=597 elapsed=4.292h · 2026-12-23T13:59:09Z

Verified 597 optimizer updates and 152,832 sampled responses. Mean training accuracy was 74.60%, with 11 invalid traces and 0 at the token limit. The ranks generated 9,388,028 tokens. Mean update time was 25.60 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 94859b17978811359f806522f96154c67078919f370fbc8def3b4f4908f9fdf9. Adapter 55f2c5c165036518051dfea7df6c8f27a58a213f8371726909341ef3b3bd0f59. Snapshot 3ae513db7d692a1b067f3c3f3d891f881e8d4862b476f97aa033ad5605da211e across 17 files. Audit 15923f55c314c23d77e309def1935c714f9114b30f18563d49c94c13a75c8202. Signed rank receipts f9acfc26abb269dbda7dc5bd631c352933f79e80cf43f6be67f81f889d0553cb.

The independent receipt calculation verified 259,593 directed observations, 113 repeated observations, 12,352 attenuated responses and 105,879 cited and placebo comparisons. Positive unscaled contrasts occurred on 19,479 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.620617, mean placebo minus cited log probability 0.124725, active fraction 0.878789, and mean squared placebo drift 3.135747. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 105,879 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 43833 |
| Derm7pt | 25820 |
| SkinCon | 26881 |
| IU-Xray | 9345 |

## mg4_v2_obs_g045 step=600 elapsed=4.312h · 2026-12-23T14:00:24Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 74.60%, with 11 invalid traces and 0 at the token limit. The ranks generated 9,435,039 tokens. Mean update time was 25.59 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d. Snapshot d57afb59bf4a7eaed03706c1177bd1ead8d1ca35be08bb91020b4147daf721cb across 13 files. Audit 4d2c05a181341c19c70c94f96627d3a5968c28d000e7d25b1883371db41fa818. Signed rank receipts d8b19924e368dcc111c20defc792efed5fb3268d12c699d8cba6eec0773b76e7.

The independent receipt calculation verified 260,880 directed observations, 113 repeated observations, 12,394 attenuated responses and 106,421 cited and placebo comparisons. Positive unscaled contrasts occurred on 19,582 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.620728, mean placebo minus cited log probability 0.126156, active fraction 0.878663, and mean squared placebo drift 3.134717. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 106,421 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 44057 |
| Derm7pt | 25946 |
| SkinCon | 27025 |
| IU-Xray | 9393 |

## Start mg4_v2_obs_g045 clinical evaluation · 2026-12-23T14:00:45Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_v2_obs_g045. Adapter SHA-256 is 7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d.

## Verify the frozen training contrast for mg4 · 2026-12-23T14:03:22Z

Matched 243 of 243 assigned pairs from 36 binary prompt occurrences, out of 96 scheduled prompts and 768 responses from mg4_v2_obs_g045. Exclusions due to unusable observation text total 0. All step-200 adapters and queue checksums, the complete training receipt digest and the selected visual cache shards passed two CPU checks.

Binding SHA-256 e478807504d8f09178d11bce7ae15877ca51fdc5f36662619a6acbdd3e8cf212. Matched sample SHA-256 2ac5641e8074f722f956a9137746708e4b0243a94f139119ade972f12a273477. Input features SHA-256 bbaa67468bbd9c51717fb36e9333f3e5ba66a8c2c3cc367c12f19fa4d5bc8c0c. Counts {"assigned": 243, "finding_prompts": 36, "finding_responses": 288, "included": 243, "responses": 768}.

## Check numerical precision and zero-shot engine agreement on training samples · 2026-12-23T14:26:28Z

On eight Derm7pt training cases under three MedGemma policies, cached versus full-sequence forward passes differed by up to 7.183 percentage points for intact images in BF16. Promoting the same stored weights and using the same projected features in FP32 reduced that difference to 0.00293 points. One of 24 intact top choices changed between BF16 paths. No FP32 top choices changed. This is a train-only arithmetic check. The primary C1/C2 protocol and its clinical decision rules remain fixed.

### Engine and adapter isolation

The C1 fixtures consist of eight training images each from Derm7pt, IU-Xray and SkinCon. Both engines have no loaded LoRA when producing zero-shot responses. One supports later LoRA loading and the standalone engine does not. All agreement counts have denominator 24. The first two columns of counts compare full response strings between the two engines in two runs. The third compares their parsed answer labels in the second run. The next two measure full-string agreement between runs for the same engine configuration. SFT repeat checks adapter removal and reinstallation after the outcome policy. Invalid counts are standalone / enabled for the second run. Probability requests compare the cached and direct sequence-scoring paths on the C2 training fixture and include one SFT repeat. Both SFT score blocks per backbone repeated exactly.

| Backbone | Initial text | Second text | Second labels | Base repeats | Enabled repeats | SFT repeat | Invalid | Probability requests | Max probability gap | Max log sum gap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 | 8 | 7 | 24 | 19 | 18 | 24 | 0 / 0 | 64 | 0.0718278 | 1.20488 |
| q9 | 18 | 17 | 24 | 18 | 17 | 24 | 0 / 0 | 48 | 0.0240441 | 0.0981051 |

### Arithmetic sensitivity on train images

The GPU checks used eight Derm7pt training pairs of views and eight additional Derm1M training images with a binary prompt. Each row covers the same zero-shot, SFT and outcome policies. Derm7pt intervention rows include six eligible edits and two unchanged controls per policy. No DDI or other held-out images enter this check. Numbers below are absolute differences on the 0 to 1 probability scale, including the summed mass of malignant options. Means average over all options, cases and policies. The two forward paths use the same observation context, whole candidate tokens and common-branch distribution. The FP32 run promotes BF16 parameters after loading and keeps the same stored visual inputs. Repeated cached scores were identical at both precisions. The small training fixture does not quantify the clinical impact.

| Training images | View | Arithmetic | Max probability gap | Mean gap | Max risk gap | Changed top of 24 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Derm1M | base | bf16 | 0.01577182 | 0.001857166 | 0.01577182 | 0 |
| Derm1M | base | fp32 | 1.856293e-06 | 2.121233e-07 | 1.856293e-06 | 0 |
| Derm7pt | base | bf16 | 0.07182781 | 0.004214827 | 0.07183746 | 1 |
| Derm7pt | base | fp32 | 2.92868e-05 | 7.359386e-07 | 2.88295e-05 | 0 |
| Derm7pt | cited | bf16 | 0.0969376 | 0.00406085 | 0.05163782 | 0 |
| Derm7pt | cited | fp32 | 1.162518e-05 | 3.102239e-07 | 1.70403e-06 | 0 |
| Derm7pt | placebo | bf16 | 0.0862459 | 0.004795295 | 0.04994254 | 0 |
| Derm7pt | placebo | fp32 | 9.154275e-06 | 4.624923e-07 | 8.993231e-06 | 0 |

MedGemma initially failed to initialize CUDA in the two standalone multiprocess fixtures. The rerun used the registered production spawn mode. A separate diagnostic initially expected edits on the binary prompt. The corrected fixture checks the intended intact-only path there. The 16 successful protected worker jobs and aggregate numerical evidence are bound by SHA-256 a065ed4ff6cac1baf8edf9537e7fba12937cbfbd2ea19a06f372b697f934d1a4. No checkpoint, rollout schedule, loss weight, threshold or answer path is selected by this check.

## Verify first answers for mg4_v2_obs_g045 · 2026-12-23T14:27:20Z

MedGemma-4B with CausalDDx-v2-obs-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 25 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 22 | 14.43 | 22.46 | 10.08 | 19.80 | — | — |
| Derm7pt | structured | 395 | 0 | 65.57 | 52.45 | 43.83 | 32.67 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 65.57 | 52.45 | 43.83 | 32.67 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 78.73 | — | 46.67 | — | 89.55 | 52.66 |
| Derm7pt checklist | structured | 2765 | 0 | 79.31 | — | 44.76 | — | 91.09 | 52.09 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.31 | — | 44.76 | — | 91.09 | 52.09 |
| SkinCon | raw | 31008 | 0 | 89.99 | — | 26.24 | — | 90.16 | 53.10 |
| SkinCon | structured | 31008 | 0 | 92.42 | — | 27.18 | — | 93.07 | 58.68 |
| SkinCon | structured-closed-retry | 31008 | 0 | 92.42 | — | 27.18 | — | 93.07 | 58.68 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 55.35 | — | 98.74 | 85.15 |
| IU-Xray | structured | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| MedThinkVQA | raw | 720 | 2 | 27.50 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 42.08 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 42.08 | — | — | — | — | — |
| DDI | raw | 656 | 0 | 73.93 | 50.00 | 42.51 | 0.00 | — | — |
| DDI V–VI | raw | 207 | 0 | 76.81 | 50.00 | 43.44 | 0.00 | — | — |
| DDI | structured | 656 | 0 | 67.38 | 62.42 | 61.07 | 52.05 | — | — |
| DDI V–VI | structured | 207 | 0 | 65.70 | 58.04 | 56.79 | 43.75 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 67.38 | 62.42 | 61.07 | 52.05 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 65.70 | 58.04 | 56.79 | 43.75 | — | — |
| Fitzpatrick17k | raw | 3000 | 1 | 49.97 | 49.97 | 33.32 | 0.00 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 72.30 | 72.30 | 72.01 | 62.13 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 72.30 | 72.30 | 72.01 | 62.13 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 5.551e-17 before rounding. Adapter 7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d. Prediction set 1765586824a0dc58c6dba5f08346d5dce3d1aaf1cda873435f7df86ee25517df. Clinical replay 1ab26910683f5656984794dfea326933a4392adb3743844d86c3be80a5eee9cd.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 2237a61492739e5d9a5c5a23f6c48c87881e25c884a48bb6b9c92570a3356b81 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | d96361b922c9f3cb2efbd170b131d36335714e74aeaa9a8b8a2f25320bde3882 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 0210b50aa17a09746101720dbd03c205440e16fb240dbc463cd5f652574be944 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 92f25ac222aa7428e8d3af4fb9d41659d8c2e55aa4a4424f62e6901c22b9e5ca | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | c88d59b8c909f0a2d500c83a3f5741e0abf7b6c4c94a143703f8cd2ba734eee6 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 469fb04cbaaeb5eb48b74985399856e8f8fcd28627f4635f6d7a0a5983e822f2 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | fa3a8f6d00632dedee84830ccf4b22dbf010632dcdbb3f928c52e514a95a193d | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Prespecify the MedGemma C2 arithmetic sensitivity · 2026-12-23T14:27:38Z

The training-only checks in 17be778 motivate an additional numerical sensitivity analysis. The registered BF16 C2 results remain primary. Fix the secondary calculation to all eight MedGemma policies and all 4,051 original C2 requests per policy, for 32,408 scores plus the same eligible Derm7pt edits. DDI V–VI stays a nested subgroup. Neither precision can determine a training choice, model ranking, operating threshold for deployment or calibration step.

Use the same archived responses, visual features, FiLM interventions, answer tokens, first differing token, risk definition and observation masks. Promote the stored weights and decoder arithmetic to FP32 after projection. Keep the original vision precision and do not apply TF32. The comparison measures numerical sensitivity under the existing checkpoints and cannot restore information lost before projection. Qwen retains its fixed BF16 attention implementation. The arithmetic audit does not change the locked signature code or reference join.

Require separate immutable outputs for the secondary calculation. Seal all 32,408 before its reference join. Report within-policy changes in AUROC, average precision, specificity at 90% and 95% sensitivity and the prespecified cited-minus-placebo risk and flip contrasts with paired cluster resampling, 10,000 draws and seed 2027. Verify changes in normalized risk and in top classes. Retain original decision rules and denominators. No held-out performance informed this extension.

Policy order is mg4_zero, mg4_sft_acl_v2, mg4_outcome_acl_v2, mg4_occlusion_acl_v2, mg4_sonly_ont_v2, mg4_cfbind_obs_g015_v3, mg4_v2_obs_g045, mg4_v2_obs_g075. Train fixture SHA-256 a065ed4ff6cac1baf8edf9537e7fba12937cbfbd2ea19a06f372b697f934d1a4. Intent SHA-256 b480f3efde77ffd6f4e2b11b65683e9b74b2ed37449d41a47b091bd48eb1b074.

## Start mg4_v2_obs_g075 · 2026-12-23T14:27:54Z

The 70-hour guard registered mg4_v2_obs_g075 at 2026-12-23T14:27:52.436604+00:00 with registered training source dad9067c930cdff4629044f372d7a03580a184fd. The launch revision is 6aa8f7b2e679a9c2dcf71c007d9fa03986293f00. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.075. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Pair clinical outcomes for mg4_v2_obs_g045 · 2026-12-23T14:28:16Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 7965503c7e34e453ded1eaf84970ae04ec96bcf902357510a4c88b27a8eb12b0.

### mg4_v2_obs_g045 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 65.57 | 69.62 | -4.05 [-7.59, -0.51] |
| Derm7pt | BAcc | 395 | 395 | 52.45 | 55.62 | -3.17 [-9.65, +3.61] |
| Derm7pt | Macro F1 | 395 | 395 | 43.83 | 54.40 | -10.57 [-16.70, -4.27] |
| Derm7pt | Sensitivity | 395 | 395 | 32.67 | 52.48 | -19.80 [-27.72, -11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.09 | 54.26 | -2.17 [-4.43, +0.01] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 91.19 | -0.10 [-1.07, +0.87] |
| SkinCon | Positive F1 | 31008 | 644 | 58.68 | 59.97 | -1.29 [-1.84, -0.76] |
| SkinCon | Specificity | 31008 | 644 | 93.07 | 93.55 | -0.49 [-0.63, -0.35] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.39 | 62.92 | -1.54 [-2.06, -1.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.12 | 92.70 | -0.57 [-0.72, -0.43] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.89 | 25.85 | +2.04 [-0.31, +4.59] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 96.64 | -0.17 [-0.46, +0.11] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 42.08 | 44.31 | -2.22 [-4.17, -0.14] |
| DDI | Acc | 656 | 656 | 67.38 | 66.16 | +1.22 [-2.13, +4.57] |
| DDI | BAcc | 656 | 656 | 62.42 | 61.97 | +0.45 [-3.51, +4.44] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 53.22 | -1.17 [-8.07, +5.71] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 64.25 | +1.45 [-4.83, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 54.91 | +3.12 [-4.51, +10.87] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 37.50 | +6.25 [-7.27, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.30 | 76.77 | -4.47 [-5.93, -3.03] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.30 | 76.77 | -4.47 [-5.94, -3.02] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 62.13 | 66.47 | -4.33 [-6.56, -2.11] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 14.43 | 0.76 | +13.67 [+11.65, +15.95] |
| Derm7pt | BAcc | 395 | 395 | 22.46 | 1.65 | +20.81 [+17.27, +23.70] |
| Derm7pt | Macro F1 | 395 | 395 | 10.08 | 2.88 | +7.20 [+2.61, +10.93] |
| Derm7pt | Sensitivity | 395 | 395 | 19.80 | 1.98 | +17.82 [+10.89, +25.74] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.66 | 56.15 | -3.49 [-5.62, -1.43] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.55 | 88.82 | +0.73 [-0.39, +1.82] |
| SkinCon | Positive F1 | 31008 | 644 | 53.10 | 58.12 | -5.02 [-5.67, -4.36] |
| SkinCon | Specificity | 31008 | 644 | 90.16 | 92.71 | -2.55 [-2.76, -2.35] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 56.20 | 60.76 | -4.56 [-5.19, -3.93] |
| SkinCon_seen | Specificity | 24548 | 644 | 89.21 | 91.67 | -2.45 [-2.66, -2.25] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.11 | 27.13 | -2.02 [-5.17, +1.22] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.56 | 96.47 | -2.91 [-3.38, -2.45] |
| IU-Xray | Positive F1 | 607 | 338 | 85.15 | 85.71 | -0.57 [-4.73, +3.64] |
| IU-Xray | Specificity | 607 | 338 | 98.74 | 99.10 | -0.36 [-1.08, +0.35] |
| MedThinkVQA | Acc | 720 | 720 | 27.50 | 18.89 | +8.61 [+5.00, +12.23] |
| DDI | Acc | 656 | 656 | 73.93 | 57.77 | +16.16 [+12.50, +19.97] |
| DDI | BAcc | 656 | 656 | 50.00 | 45.32 | +4.68 [+1.12, +8.24] |
| DDI | Sensitivity | 656 | 656 | 0.00 | 19.30 | -19.30 [-25.32, -13.45] |
| DDI-V-VI | Acc | 207 | 207 | 76.81 | 54.11 | +22.71 [+15.46, +29.95] |
| DDI-V-VI | BAcc | 207 | 207 | 50.00 | 43.22 | +6.78 [-0.50, +13.53] |
| DDI-V-VI | Sensitivity | 207 | 207 | 0.00 | 22.92 | -22.92 [-35.42, -11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 49.97 | 54.73 | -4.77 [-6.57, -2.97] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 49.97 | 54.73 | -4.77 [-6.31, -3.23] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 0.00 | 29.93 | -29.93 [-32.24, -27.62] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 65.57 | 69.62 | -4.05 [-7.59, -0.51] |
| Derm7pt | BAcc | 395 | 395 | 52.45 | 55.62 | -3.17 [-9.65, +3.61] |
| Derm7pt | Macro F1 | 395 | 395 | 43.83 | 54.40 | -10.57 [-16.70, -4.27] |
| Derm7pt | Sensitivity | 395 | 395 | 32.67 | 52.48 | -19.80 [-27.72, -11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.09 | 54.26 | -2.17 [-4.43, +0.01] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 91.19 | -0.10 [-1.07, +0.87] |
| SkinCon | Positive F1 | 31008 | 644 | 58.68 | 59.97 | -1.29 [-1.84, -0.76] |
| SkinCon | Specificity | 31008 | 644 | 93.07 | 93.55 | -0.49 [-0.63, -0.35] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.39 | 62.92 | -1.54 [-2.06, -1.03] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.12 | 92.70 | -0.57 [-0.72, -0.43] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.89 | 25.85 | +2.04 [-0.31, +4.59] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 96.64 | -0.17 [-0.46, +0.11] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 42.08 | 44.31 | -2.22 [-4.17, -0.14] |
| DDI | Acc | 656 | 656 | 67.38 | 66.16 | +1.22 [-2.13, +4.57] |
| DDI | BAcc | 656 | 656 | 62.42 | 61.97 | +0.45 [-3.51, +4.44] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 53.22 | -1.17 [-8.07, +5.71] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 64.25 | +1.45 [-4.83, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 54.91 | +3.12 [-4.51, +10.87] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 37.50 | +6.25 [-7.27, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.30 | 76.77 | -4.47 [-5.93, -3.03] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.30 | 76.77 | -4.47 [-5.94, -3.02] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 62.13 | 66.47 | -4.33 [-6.56, -2.11] |

### mg4_v2_obs_g045 minus mg4_sonly_ont_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 65.57 | 70.63 | -5.06 [-8.61, -1.77] |
| Derm7pt | BAcc | 395 | 395 | 52.45 | 58.05 | -5.59 [-12.31, +1.42] |
| Derm7pt | Macro F1 | 395 | 395 | 43.83 | 57.41 | -13.58 [-19.76, -7.12] |
| Derm7pt | Sensitivity | 395 | 395 | 32.67 | 54.46 | -21.78 [-29.70, -13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.09 | 53.53 | -1.43 [-3.70, +0.80] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 92.64 | -1.55 [-2.53, -0.59] |
| SkinCon | Positive F1 | 31008 | 644 | 58.68 | 49.82 | +8.86 [+8.05, +9.70] |
| SkinCon | Specificity | 31008 | 644 | 93.07 | 89.84 | +3.23 [+2.93, +3.53] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.39 | 63.30 | -1.91 [-2.51, -1.33] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.12 | 93.12 | -1.00 [-1.16, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.89 | 8.72 | +19.17 [+14.90, +23.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 77.97 | +18.50 [+17.38, +19.67] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 42.08 | 44.31 | -2.22 [-4.17, -0.28] |
| DDI | Acc | 656 | 656 | 67.38 | 64.18 | +3.20 [+0.00, +6.40] |
| DDI | BAcc | 656 | 656 | 62.42 | 61.20 | +1.22 [-2.54, +4.93] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-9.57, +3.57] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 64.25 | +1.45 [-4.35, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 54.19 | +3.85 [-3.26, +11.15] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 35.42 | +8.33 [-4.26, +21.57] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.30 | 76.67 | -4.37 [-5.63, -3.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.30 | 76.67 | -4.37 [-5.63, -3.11] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 62.13 | 67.60 | -5.47 [-7.42, -3.58] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 14.43 | 1.77 | +12.66 [+10.63, +14.68] |
| Derm7pt | BAcc | 395 | 395 | 22.46 | 1.39 | +21.07 [+18.78, +23.17] |
| Derm7pt | Macro F1 | 395 | 395 | 10.08 | 2.52 | +7.56 [+5.36, +9.80] |
| Derm7pt | Sensitivity | 395 | 395 | 19.80 | 6.93 | +12.87 [+5.92, +20.79] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.66 | 54.41 | -1.75 [-3.78, +0.33] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.55 | 90.71 | -1.16 [-2.24, -0.14] |
| SkinCon | Positive F1 | 31008 | 644 | 53.10 | 59.36 | -6.27 [-7.01, -5.52] |
| SkinCon | Specificity | 31008 | 644 | 90.16 | 93.37 | -3.22 [-3.43, -3.00] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 56.20 | 62.38 | -6.17 [-6.87, -5.46] |
| SkinCon_seen | Specificity | 24548 | 644 | 89.21 | 92.54 | -3.32 [-3.55, -3.10] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.11 | 25.71 | -0.59 [-3.80, +2.77] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.56 | 96.39 | -2.83 [-3.32, -2.35] |
| IU-Xray | Positive F1 | 607 | 338 | 85.15 | 85.42 | -0.27 [-4.77, +4.48] |
| IU-Xray | Specificity | 607 | 338 | 98.74 | 99.28 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 27.50 | 19.03 | +8.47 [+5.00, +11.94] |
| DDI | Acc | 656 | 656 | 73.93 | 68.29 | +5.64 [+2.90, +8.54] |
| DDI | BAcc | 656 | 656 | 50.00 | 51.30 | -1.30 [-4.44, +1.73] |
| DDI | Sensitivity | 656 | 656 | 0.00 | 15.79 | -15.79 [-21.38, -10.49] |
| DDI-V-VI | Acc | 207 | 207 | 76.81 | 66.67 | +10.14 [+4.83, +15.46] |
| DDI-V-VI | BAcc | 207 | 207 | 50.00 | 48.49 | +1.51 [-4.47, +7.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 0.00 | 14.58 | -14.58 [-25.49, -5.41] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 49.97 | 57.03 | -7.07 [-8.63, -5.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 49.97 | 57.03 | -7.07 [-8.49, -5.66] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 0.00 | 27.07 | -27.07 [-29.36, -24.80] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 65.57 | 70.63 | -5.06 [-8.61, -1.77] |
| Derm7pt | BAcc | 395 | 395 | 52.45 | 58.05 | -5.59 [-12.31, +1.42] |
| Derm7pt | Macro F1 | 395 | 395 | 43.83 | 57.41 | -13.58 [-19.76, -7.12] |
| Derm7pt | Sensitivity | 395 | 395 | 32.67 | 54.46 | -21.78 [-29.70, -13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.09 | 53.53 | -1.43 [-3.70, +0.80] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 92.64 | -1.55 [-2.53, -0.59] |
| SkinCon | Positive F1 | 31008 | 644 | 58.68 | 49.82 | +8.86 [+8.05, +9.70] |
| SkinCon | Specificity | 31008 | 644 | 93.07 | 89.84 | +3.23 [+2.93, +3.53] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.39 | 63.30 | -1.91 [-2.51, -1.33] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.12 | 93.12 | -1.00 [-1.16, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.89 | 8.72 | +19.17 [+14.90, +23.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 77.97 | +18.50 [+17.38, +19.67] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 42.08 | 44.31 | -2.22 [-4.17, -0.28] |
| DDI | Acc | 656 | 656 | 67.38 | 64.18 | +3.20 [+0.00, +6.40] |
| DDI | BAcc | 656 | 656 | 62.42 | 61.20 | +1.22 [-2.54, +4.93] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-9.57, +3.57] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 64.25 | +1.45 [-4.35, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 54.19 | +3.85 [-3.26, +11.15] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 35.42 | +8.33 [-4.26, +21.57] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.30 | 76.67 | -4.37 [-5.63, -3.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.30 | 76.67 | -4.37 [-5.63, -3.11] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 62.13 | 67.60 | -5.47 [-7.42, -3.58] |

### mg4_v2_obs_g045 minus mg4_cfbind_obs_g015_v3

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 65.57 | 67.85 | -2.28 [-5.32, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 52.45 | 54.42 | -1.97 [-6.14, +2.73] |
| Derm7pt | Macro F1 | 395 | 395 | 43.83 | 46.66 | -2.83 [-6.25, +0.62] |
| Derm7pt | Sensitivity | 395 | 395 | 32.67 | 53.47 | -20.79 [-28.71, -12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.09 | 52.25 | -0.16 [-1.83, +1.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 91.00 | +0.10 [-0.68, +0.89] |
| SkinCon | Positive F1 | 31008 | 644 | 58.68 | 57.84 | +0.84 [+0.37, +1.31] |
| SkinCon | Specificity | 31008 | 644 | 93.07 | 92.81 | +0.26 [+0.12, +0.40] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.39 | 62.05 | -0.67 [-1.08, -0.26] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.12 | 92.40 | -0.28 [-0.39, -0.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.89 | 21.44 | +6.45 [+4.62, +8.44] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 94.27 | +2.20 [+1.73, +2.67] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 42.08 | 44.31 | -2.22 [-3.89, -0.56] |
| DDI | Acc | 656 | 656 | 67.38 | 67.68 | -0.30 [-3.05, +2.44] |
| DDI | BAcc | 656 | 656 | 62.42 | 63.76 | -1.34 [-4.58, +1.82] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 55.56 | -3.51 [-9.24, +1.95] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 66.67 | -0.97 [-5.80, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 57.21 | +0.83 [-4.85, +6.67] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 39.58 | +4.17 [-5.88, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.30 | 75.23 | -2.93 [-4.00, -1.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.30 | 75.23 | -2.93 [-4.00, -1.92] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 62.13 | 63.67 | -1.53 [-3.11, +0.07] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 14.43 | 18.99 | -4.56 [-6.84, -2.53] |
| Derm7pt | BAcc | 395 | 395 | 22.46 | 26.93 | -4.47 [-6.86, -2.28] |
| Derm7pt | Macro F1 | 395 | 395 | 10.08 | 13.63 | -3.55 [-5.55, -1.62] |
| Derm7pt | Sensitivity | 395 | 395 | 19.80 | 34.65 | -14.85 [-22.77, -6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.66 | 51.88 | +0.78 [-0.83, +2.39] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.55 | 88.09 | +1.45 [+0.44, +2.50] |
| SkinCon | Positive F1 | 31008 | 644 | 53.10 | 56.82 | -3.72 [-4.24, -3.22] |
| SkinCon | Specificity | 31008 | 644 | 90.16 | 91.99 | -1.83 [-2.01, -1.67] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 56.20 | 59.70 | -3.49 [-3.99, -3.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 89.21 | 91.03 | -1.81 [-2.00, -1.63] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.11 | 26.84 | -1.73 [-3.85, +0.53] |
| SkinCon_unseen | Specificity | 6460 | 644 | 93.56 | 95.47 | -1.91 [-2.25, -1.58] |
| IU-Xray | Positive F1 | 607 | 338 | 85.15 | 86.00 | -0.85 [-3.01, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 98.74 | 98.92 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 27.50 | 35.28 | -7.78 [-12.08, -3.61] |
| DDI | Acc | 656 | 656 | 73.93 | 76.07 | -2.13 [-3.81, -0.46] |
| DDI | BAcc | 656 | 656 | 50.00 | 55.80 | -5.80 [-8.53, -3.26] |
| DDI | Sensitivity | 656 | 656 | 0.00 | 13.45 | -13.45 [-18.78, -8.54] |
| DDI-V-VI | Acc | 207 | 207 | 76.81 | 78.26 | -1.45 [-4.83, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 50.00 | 57.49 | -7.49 [-13.64, -2.13] |
| DDI-V-VI | Sensitivity | 207 | 207 | 0.00 | 18.75 | -18.75 [-30.77, -8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 49.97 | 55.70 | -5.73 [-6.90, -4.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 49.97 | 55.70 | -5.73 [-6.83, -4.66] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 0.00 | 16.47 | -16.47 [-18.38, -14.64] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 65.57 | 67.85 | -2.28 [-5.32, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 52.45 | 54.42 | -1.97 [-6.14, +2.73] |
| Derm7pt | Macro F1 | 395 | 395 | 43.83 | 46.66 | -2.83 [-6.25, +0.62] |
| Derm7pt | Sensitivity | 395 | 395 | 32.67 | 53.47 | -20.79 [-28.71, -12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.09 | 52.25 | -0.16 [-1.83, +1.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 91.00 | +0.10 [-0.68, +0.89] |
| SkinCon | Positive F1 | 31008 | 644 | 58.68 | 57.84 | +0.84 [+0.37, +1.31] |
| SkinCon | Specificity | 31008 | 644 | 93.07 | 92.81 | +0.26 [+0.12, +0.40] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 61.39 | 62.05 | -0.67 [-1.08, -0.26] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.12 | 92.40 | -0.28 [-0.39, -0.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 27.89 | 21.44 | +6.45 [+4.62, +8.44] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 94.27 | +2.20 [+1.73, +2.67] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 42.08 | 44.31 | -2.22 [-3.89, -0.56] |
| DDI | Acc | 656 | 656 | 67.38 | 67.68 | -0.30 [-3.05, +2.44] |
| DDI | BAcc | 656 | 656 | 62.42 | 63.76 | -1.34 [-4.58, +1.82] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 55.56 | -3.51 [-9.24, +1.95] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 66.67 | -0.97 [-5.80, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 57.21 | +0.83 [-4.85, +6.67] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 39.58 | +4.17 [-5.88, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 72.30 | 75.23 | -2.93 [-4.00, -1.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 72.30 | 75.23 | -2.93 [-4.00, -1.92] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 62.13 | 63.67 | -1.53 [-3.11, +0.07] |

## mg4_v2_obs_g075 step=3 elapsed=0.081h · 2026-12-23T14:33:37Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,666 tokens. Mean update time was 31.91 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter d7692b038c372ae4420631505518afe78070be2916fbe80467ccc278b80e4f7b. Snapshot 07ef0097a677e4936862986ed54f91514cb40e252cac87267a724b074105a11b across 17 files. Audit 0482d8f715d3069781688661ca8983e60374a7b089a71485c2a0c95c0678fb35. Signed rank receipts d0d5875b16052954cf5f60bb6122bd1b4dc5faa85ee01b038fa2a2fd1bdee43c.

The independent receipt calculation verified 1,295 directed observations, 2 repeated observations, 68 attenuated responses and 560 cited and placebo comparisons. Positive unscaled contrasts occurred on 203 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.594424, mean placebo minus cited log probability -0.044358, active fraction 0.971060, and mean squared placebo drift 0.111800. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 560 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 237 |
| Derm7pt | 135 |
| SkinCon | 140 |
| IU-Xray | 48 |

## Pin the independent MedGemma arithmetic replay · 2026-12-23T14:41:10Z

Revision 52b89c3b96ec91852d33cf6493f9412e0cad6ee5 fixes the eight MedGemma policies and 32,408 intact requests in the arithmetic plan. For each request, a second BF16 run and an FP32 decoder run must match the primary response context and any edited tensors. The original BF16 run remains primary. None of these comparisons can select a model or alter training.

The 89 focused tests and 2,030 locked-cohort tests passed. Each alternate cohort passed 2,029 tests with one expected skip. All registered signature scoring, sampling and analysis hashes agree with the prior release. Both primary suites must be sealed before the secondary run, and both replay variants must be sealed together before their reference join. TF32 is disabled for the upcast. Tests cover adapter swaps, empty subgroups, tied scores and seven-device allocation.

| File | SHA-256 |
| --- | --- |
| scripts/precision_check.py | 7c7a3e4d09bcbbada27c01175b33c9697f013798fd5967d63bb7421362b770b3 |
| scripts/precision_replay.py | 6ebe96d37b468983ab59abee842aeefbb48a7ea6c9324460e72d6cb8d651c3c7 |
| scripts/precision_results.py | 022449e8f88f097fe7a1536cb1ddf0d456a417d82b88cc79a9f1c669d50907eb |

| Cohort | Tests passed | Log SHA-256 |
| --- | --- | --- |
| derm7pt_acl_v1 | 2030 | 30038e42367b8ebbd248ef2fbfcd601b852292ff0d34994ac4aa28e7ee64bc70 |
| derm7pt_v1 | 2029 | c558f69c78dfa5ae4496f09bb1c9ae87262f81163592ecec1c251be15635f636 |
| train_filtered_v1 | 2029 | 268506de9a220f32bc18a944a8198da3d3662146e3c7beae180f5f8376cc6218 |
| original | 2029 | 6e1ee1a3b5fa08c04d74041a4a0bbecb792982d9b82a49628532b39e539f60b9 |

## mg4_v2_obs_g075 step=73 elapsed=0.561h · 2026-12-23T15:02:25Z

Verified 73 optimizer updates and 18,688 sampled responses. Mean training accuracy was 72.19%, with 2 invalid traces and 0 at the token limit. The ranks generated 1,135,078 tokens. Mean update time was 24.93 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 043e841ae5f1a22387b6428e220218765c70ac272c2d7e079abe11482ea29455. Adapter 3eb841dbd538dbaf38fb6ad23a521c4f5e47a2b9e87159a0eb10524ea1e46171. Snapshot 354e0131fe7c0885e740964aa60b14f13141d1dd36feeda8c28e58289fc8f925 across 17 files. Audit 1738ad2c4d2d0c6a431e31b03027ee32edc31cd67a8d42f687200bd1ef4c7f88. Signed rank receipts 2e97ee9ddec8f99dbd46b707876df49ae5aeac6d9af532f5da4a122c7301e522.

The independent receipt calculation verified 31,613 directed observations, 12 repeated observations, 2,095 attenuated responses and 12,228 cited and placebo comparisons. Positive unscaled contrasts occurred on 2,025 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.596057, mean placebo minus cited log probability -0.040753, active fraction 0.942207, and mean squared placebo drift 1.263355. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 12,228 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 5044 |
| Derm7pt | 2826 |
| SkinCon | 3226 |
| IU-Xray | 1132 |

## mg4_v2_obs_g075 step=141 elapsed=1.037h · 2026-12-23T15:31:04Z

Verified 141 optimizer updates and 36,096 sampled responses. Mean training accuracy was 72.70%, with 137 invalid traces and 0 at the token limit. The ranks generated 2,193,584 tokens. Mean update time was 25.03 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a61cb1bfc543f398097c6d2d742f944d7ab35898316a076ad75240712a24032c. Adapter 1c563cb9b688a8712ef77b8e1f1a05371aea62008aa7c3fc121ee4684eaa2dea. Snapshot 48c9809dbe870ee3008841bbabe8ae342fc0d976daecb26f3e98ff89da09ef84 across 17 files. Audit 0589c8a30b660a0f773267d3acfa9f0b2d7bac8fb14f2af74b7674ad0cef08e8. Signed rank receipts 09cbd10417fd583c9dbfeb0487fba089cdf6a374e69725672fd56a7d72b0dbd8.

The independent receipt calculation verified 61,043 directed observations, 25 repeated observations, 3,705 attenuated responses and 23,771 cited and placebo comparisons. Positive unscaled contrasts occurred on 3,475 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.622817, mean placebo minus cited log probability -0.029154, active fraction 0.923510, and mean squared placebo drift 3.258582. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 23,771 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 9777 |
| Derm7pt | 5532 |
| SkinCon | 6250 |
| IU-Xray | 2212 |

## Report the MedGemma 0.075 training spike at step 138 · 2026-12-23T15:33:09Z

The MedGemma 0.075 training run recorded a finite loss spike at step 138. Its sampled KL estimate reached 14,845.9629 and the gradient norm before clipping was 2,208,813.25. Updates 137–141 had 134 invalid traces among 1,280 sampled responses. On identical scheduled prompts, the 0.045 run had 0. Step 141 passed the full checkpoint audit. The registered horizon, learning rate, objective and seed are unchanged.

At step 138, the training loss of 297.03559199 consisted of the KL contribution 296.91925781, the remaining GRPO term +0.04460937 and the weighted binding term 0.07172480. This identifies which summand dominated the scalar. It does not identify the cause of a policy change. The other run's sampled KL at the same update was 0.051252. The sampled KL uses exp(reference log probability minus current log probability) minus one minus this log difference. Rare tokens can dominate this quantity. The logged aggregates do not identify a particular token or prove persistent divergence.

The optimizer uses ZeRO-2 with a 1.0 global gradient clipping threshold. Its installed implementation records the norm before clipping. The recorded norm cannot measure the AdamW step length. No nonfinite loss or skipped update was recorded. All four optimizer shards, RNG archives and queues and all 59,604,992 master entries passed the audit at step 141. These windows were chosen after seeing the training spike. All statistics below are training-only. No other split, reranking or rollback is involved.

| Run | Updates | Invalid | Responses | At cap | Median KL | Peak KL | Peak norm |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 1–136 | 2 | 34816 | 0 | 0.00175686 | 0.01811985 | 1.750641 |
| mg4_v2_obs_g045 | 137–141 | 0 | 1280 | 0 | 0.0329302 | 0.07038742 | 1.595479 |
| mg4_v2_obs_g075 | 1–136 | 3 | 34816 | 0 | 0.00122149 | 0.087795 | 4.73513 |
| mg4_v2_obs_g075 | 137–141 | 134 | 1280 | 0 | 0.662017 | 14845.96 | 2208813 |

| Step (0.075) | Valid (%) | KL | Total loss | Weighted binding loss | Norm before clipping | Mean absolute old log probability gap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 133 | 100.00 | 0.060588367 | 0.074683027 | 0.0470613 | 1.28232014 | 0.00166503 |
| 134 | 100.00 | 0.028425131 | 0.066731694 | 0.05694 | 2.27843499 | 0.00131408 |
| 135 | 100.00 | 0.016520772 | 0.087776571 | 0.0717945 | 3.6813798 | 0.00176631 |
| 136 | 100.00 | 0.034462459 | 0.089057694 | 0.0685262 | 4.73513031 | 0.00158997 |
| 137 | 100.00 | 3.4185863 | 0.16803088 | 0.0768644 | 287.253723 | 0.0112497 |
| 138 | 90.23 | 14845.963 | 297.03559 | 0.0717248 | 2208813.25 | 0.0157412 |
| 139 | 88.28 | 0.44709113 | 0.12826073 | 0.0746646 | 9.35918522 | 0.00410095 |
| 140 | 82.81 | 0.66201699 | 0.097269094 | 0.0754812 | 13.7380228 | 0.00175097 |
| 141 | 86.33 | 0.55551326 | 0.1509412 | 0.071895 | 9.66868019 | 0.00290046 |

| Verified file | SHA-256 |
| --- | ---: |
| mg4_v2_obs_g045 log through update 141 | e728234d37ef134d8d8a3db664e0f70f2e9645c8381833143d271ed47275a18c |
| mg4_v2_obs_g075 log through update 141 | 04d70ed3382229399b3a35d79081bc81db494923f527e0a4bb9e27167955f6f1 |
| Step 141 verification | 0589c8a30b660a0f773267d3acfa9f0b2d7bac8fb14f2af74b7674ad0cef08e8 |
| ZeRO stage 1 and 2 implementation | e6c4be8e272c4cb6aa23c5ad9d10b3253749664bd7d3e2ca9a804417363d6793 |

## mg4_v2_obs_g075 step=200 elapsed=1.447h · 2026-12-23T15:55:41Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 71.89%, with 546 invalid traces and 0 at the token limit. The ranks generated 3,112,102 tokens. Mean update time was 25.01 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter f51bc8b5578c7e94530961074f271a750e8038ae5fbaee93859e978fa192b8be. Snapshot 8ef210429cff8214feee9e8eec950be171005aecf8e9674a645ce4a56e057fa9 across 17 files. Audit 17193aee8b2e2ba52b08fd513144d2f859de9451ec85942fd9eb917c8cb77691. Signed rank receipts 4c63c4b797d5e679adcae15d6846d6c9c5c80d121cc127eee8dd66fa17d8b663.

The independent receipt calculation verified 86,675 directed observations, 35 repeated observations, 4,797 attenuated responses and 33,383 cited and placebo comparisons. Positive unscaled contrasts occurred on 6,999 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.742234, mean placebo minus cited log probability 0.008971, active fraction 0.856313, and mean squared placebo drift 9.502990. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 33,383 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 13738 |
| Derm7pt | 7923 |
| SkinCon | 8628 |
| IU-Xray | 3094 |

## Audit matched training stability through step 200 · 2026-12-23T15:56:43Z

Through update 200, MedGemma 0.075 produced 546 invalid traces in 51,200 sampled responses. We observed 5 stretches with at least three invalid traces per update. The longest such stretch lasted 15 updates. MedGemma 0.045 had 3 invalid traces over the same prompts. In updates 145–200 the higher coefficient had 327 invalid traces in 14,336 responses.

We observed a sampled KL spike at step 138. These exploratory training windows were chosen after the event. The episode threshold is more than 1% malformed traces in an update of 256 responses, equivalent to at least three. We report all failures including isolated ones. Nothing was dropped from the objective. The threshold never controls training. No validation or test record enters this diagnostic.

| Run | Invalid | Token cap | Updates over 1% | Stretches | Longest (updates) | KL > 1 | Norm > 1 | Ratio clipped (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 3 | 0 | 0 | 0 | 0 | 0 | 49 | 0.0313 |
| mg4_v2_obs_g075 | 546 | 0 | 27 | 5 | 15 | 3 | 135 | 0.0452 |

The gradient norm threshold corresponds to the configured global norm clip. Ratio clipping records the training log's mean fraction of token probability ratios outside [0.8, 1.2]. Peak KL is a sampled estimator. Its contribution to the loss is 0.02 times that estimate. The remaining GRPO term is computed by subtraction and can include numerical rounding. The binding term is already weighted. The second and third columns distinguish update number and sampler policy step.

| Run | Update | Sampled by | Peak KL | KL contribution | Remaining GRPO | Binding | Total | Preclip norm |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 171 | 169 | 0.1052774 | 0.002105548 | 0.02617981 | 0.02466511 | 0.05295048 | 10.71544 |
| mg4_v2_obs_g075 | 138 | 136 | 14845.96 | 296.9193 | 0.04460937 | 0.0717248 | 297.0356 | 2208813 |

| Run | Updates | Responses | Invalid | Rollout Acc (%) | Median KL | Max KL | Max norm |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 1–136 | 34816 | 2 | 73.07 | 0.0017569 | 0.0181198 | 1.75064 |
| mg4_v2_obs_g045 | 137–144 | 2048 | 0 | 73.83 | 0.043263 | 0.0703874 | 1.59548 |
| mg4_v2_obs_g045 | 145–200 | 14336 | 1 | 74.16 | 0.032647 | 0.105277 | 10.7154 |
| mg4_v2_obs_g075 | 1–136 | 34816 | 3 | 73.02 | 0.0012215 | 0.087795 | 4.73513 |
| mg4_v2_obs_g075 | 137–144 | 2048 | 216 | 63.18 | 0.57632 | 14846 | 2.20881e+06 |
| mg4_v2_obs_g075 | 145–200 | 14336 | 327 | 70.40 | 0.058599 | 4.22669 | 412.082 |

The table lists all contiguous episodes in this period. The endpoints reflect the observed updates.

| Run | Updates | Length | Invalid | Peak KL | Peak norm |
| --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g075 | 138–144 | 7 | 216 | 14846 | 2.20881e+06 |
| mg4_v2_obs_g075 | 155–169 | 15 | 251 | 4.22669 | 412.082 |
| mg4_v2_obs_g075 | 171–171 | 1 | 6 | 0.0772583 | 3.16593 |
| mg4_v2_obs_g075 | 176–176 | 1 | 5 | 0.0993581 | 5.21167 |
| mg4_v2_obs_g075 | 184–186 | 3 | 58 | 0.38998 | 8.36382 |

### Format failures in the initial event window

The rows below include all 2,048 training responses per policy in updates 137–144. The prompt count is the number of scheduled occurrences. Each occurrence has eight responses. The 216 format failures on MedGemma 0.075 occurred across all four logical ranks. None were correct or received an assigned binding pair. Ranks 0 and 1 used dedicated rollout engines, ranks 2 and 3 used a shared engine.

| Run | Rank | Responses | Invalid | Prompts | ≥1 invalid | 8 invalid | Invalid and correct | Invalid and paired |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 0 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 1 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 2 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 3 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g075 | 0 | 512 | 65 | 64 | 14 | 4 | 0 | 0 |
| mg4_v2_obs_g075 | 1 | 512 | 54 | 64 | 10 | 3 | 0 | 0 |
| mg4_v2_obs_g075 | 2 | 512 | 41 | 64 | 6 | 3 | 0 | 0 |
| mg4_v2_obs_g075 | 3 | 512 | 56 | 64 | 11 | 2 | 0 | 0 |

| Run | Training source | Responses | Invalid | Prompts | ≥1 invalid | 8 invalid | Invalid and correct | Invalid and paired |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | Derm1M/choice | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm1M/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm1M/risk | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm7pt/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm7pt/finding | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | IU-Xray/finding | 128 | 0 | 16 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | SkinCon/finding | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g075 | Derm1M/choice | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g075 | Derm1M/disease | 256 | 6 | 32 | 3 | 0 | 0 | 0 |
| mg4_v2_obs_g075 | Derm1M/risk | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g075 | Derm7pt/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g075 | Derm7pt/finding | 256 | 97 | 32 | 19 | 4 | 0 | 0 |
| mg4_v2_obs_g075 | IU-Xray/finding | 128 | 8 | 16 | 2 | 0 | 0 | 0 |
| mg4_v2_obs_g075 | SkinCon/finding | 384 | 105 | 48 | 17 | 8 | 0 | 0 |

The checkpoint at step 141 preserved the training queue consumed at update 142. That queue came from policy step 140. Rechecking the entire snapshot and decoding all 256 completions reproduced every correctness and format indicator. All 37 failures had a parsed observation and differential diagnosis and an opening answer tag, but lacked its closing tag. All 37 ended on a stop token before the length cap. Their median length was 38 tokens. Median final-token log probabilities recorded by the rollout model and the frozen SFT reference were -2.43184e-05 and -135.625. These are archived scores on sampled terminal tokens. They do not reconstruct the per-token policy likelihoods used at update 138, establish the source of that spike or estimate a clinical effect.

Training order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Matched rank and prompt sequence e6c78f4831c0c844510de53eaf08e63574a52612a30fd319b16d74bb0b4661c2. Checkpoint 48c9809dbe870ee3008841bbabe8ae342fc0d976daecb26f3e98ff89da09ef84. Audit program 2f0d757cac7e80865e6e4f03de3467f9535bd49df618e54354e1f3f04beab8e0 at 8f54c73f42a9de2a2c2d955c69a5cf89a550c9c7. The two guarded CPU passes reproduced SHA-256 d2bcafe31afb33f23631675c042d6377227032840ea2e2e5152e1a91c31e564e. All 103 focused and 2,044 locked-cohort tests passed. Each other cohort passed 2,043 tests with one expected skip.

The following post hoc windows align hardware counters with the preceding and final update timestamps. GPU 2 served ranks 2 and 3. Wait includes the queue handoff and CPU bookkeeping. These time averages cannot diagnose output corruption or attribute a numerical event to any worker.

| Run | Updates | GPU 0 (%) | GPU 1 (%) | GPU 2 (%) | Policy mean (%) | Wait (ms) | Max sampling gap (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 102–136 | 23.43 | 24.65 | 49.43 | 92.21 | 3.688 | 1.152 |
| mg4_v2_obs_g045 | 137–144 | 23.21 | 23.56 | 48.62 | 91.71 | 4.040 | 1.093 |
| mg4_v2_obs_g045 | 145–154 | 24.20 | 25.47 | 49.05 | 92.04 | 3.639 | 1.021 |
| mg4_v2_obs_g045 | 155–166 | 22.28 | 24.58 | 47.88 | 92.20 | 3.874 | 1.255 |
| mg4_v2_obs_g075 | 102–136 | 24.43 | 24.14 | 49.57 | 92.27 | 3.754 | 1.183 |
| mg4_v2_obs_g075 | 137–144 | 23.13 | 25.52 | 50.73 | 92.46 | 3.811 | 1.022 |
| mg4_v2_obs_g075 | 145–154 | 24.36 | 24.25 | 50.29 | 91.96 | 3.999 | 1.202 |
| mg4_v2_obs_g075 | 155–166 | 24.99 | 25.77 | 49.00 | 93.00 | 3.827 | 1.075 |

## Record the recurring MedGemma KL spike at update 208 · 2026-12-23T15:59:29Z

Sampled KL rose again on MedGemma 0.075 at update 208, reaching 3,217,809.5 with gradient norm 615,626,176 before clipping. Only 5/256 traces failed the format check at that update. The matched 0.045 run recorded KL 0.0247466. The latest full restoration point remains update 200. This incident does not change the locked protocol.

At the peak, the sampled KL penalty contributed 64,356.190000 to loss 64,356.263664. The contribution from the bounded counterfactual term was 0.083976. Trace validity alone misses this numerical event. The aggregate penalty cannot localize individual tokens. The two policies saw the same prompt stream. The comparison does not separate their histories or establish the cause of the divergence.

The following live observations include the four rank receipts for each update. The full checkpoint audit is still pending for steps after 200. None of these updates hit the length limit. The gradient clip remains 1.0.

| Update | Sampler step | Invalid of 256 | KL | Total loss | Weighted binding loss | Norm before clipping | Ratio clipped (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 201 | 199 | 0 | 0.01035942 | 0.11848054 | 0.0741794 | 9.12845039 | 0.02599 |
| 202 | 200 | 0 | 0.038072743 | 0.094493469 | 0.0796056 | 2.70689201 | 0.00710 |
| 203 | 201 | 0 | 0.032782767 | 0.055848554 | 0.0797355 | 5.10262966 | 0.03095 |
| 204 | 202 | 0 | 0.015876831 | 0.11183099 | 0.0743609 | 3.15908909 | 0.00781 |
| 205 | 203 | 1 | 0.026531033 | 0.092474971 | 0.0725694 | 10.8289976 | 0.01787 |
| 206 | 204 | 2 | 0.065325879 | 0.087752102 | 0.0794158 | 4.95314407 | 0.10720 |
| 207 | 205 | 7 | 0.035304029 | 0.12090948 | 0.0879696 | 2.95046496 | 0.11536 |
| 208 | 206 | 5 | 3217809.5 | 64356.264 | 0.0839764 | 615626176 | 0.43874 |
| 209 | 207 | 56 | 2391.6543 | 47.887309 | 0.0872492 | 437027.969 | 0.24307 |
| 210 | 208 | 59 | 0.26879403 | 0.14450548 | 0.0935108 | 6.88914299 | 0.26666 |

| Training log through update 210 | SHA-256 | Digest of rank receipts in this interval |
| --- | --- | --- |
| mg4_v2_obs_g045 | 041d47fad78250831801e48cebefe28794b1b017b82dbb3a1baee07b2063590a | 6af538fb55ce76f55a7f9dd343de43bfda56f060c3b6b0f67ebaaa5fe8fca77e |
| mg4_v2_obs_g075 | dd615f949cfb6cf159b8f32d6e8fe0a9258b16b94f05bb0218f36d5b2ca66130 | 7c81321e8ef0743e18e0d70473d9db3e7cdbcb81e28f757bc24be6602a365957 |

## mg4_v2_obs_g075 step=269 elapsed=1.923h · 2026-12-23T16:24:16Z

Verified 269 optimizer updates and 68,864 sampled responses. Mean training accuracy was 71.67%, with 1,124 invalid traces and 0 at the token limit. The ranks generated 4,190,677 tokens. Mean update time was 24.96 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5c93f98b1ec148476a2c9cbce3245fd5ee77ed67b7aee38075d72e66fe13df4e. Adapter d565cd6700a269c85deae5fff234161c21c320914a125c58dcac37e571965120. Snapshot 7f3a848ea0e6ca63730267e9a0ff9b0c2bc76a6074f4fc5a67a7f5d4a4411a86 across 17 files. Audit fbeb8724a8a02c39991c59a40f2589a75148854062298305c50182edc8dae7f3. Signed rank receipts f5f26806b320bceea9a0d5723f73c9e27ec9869a4f247eb4d413186dd64b0847.

The independent receipt calculation verified 116,734 directed observations, 50 repeated observations, 6,250 attenuated responses and 44,852 cited and placebo comparisons. Positive unscaled contrasts occurred on 12,442 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.819382, mean placebo minus cited log probability 0.321620, active fraction 0.780611, and mean squared placebo drift 14.186035. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 44,852 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 18342 |
| Derm7pt | 10640 |
| SkinCon | 11718 |
| IU-Xray | 4152 |

## Verify effective clipping against stored AdamW second moments · 2026-12-23T16:25:11Z

The saved optimizer moments support gradient clipping at the MedGemma spikes. The total across all four partitions agreed with the clipped-norm calculation at five checkpoints, including steps 141 and 269 of MedGemma 0.075. The largest relative discrepancy was 6.815e-08. That run had 578 malformed training traces in 17,664 responses from updates 201 to 269.

The complete post-spike snapshot matched the training log commitment from the update-208 alert. The following upper bounds use the nonnegative terms in the stored second-moment sum. For one update i and a checkpoint at n, divide the sum by 0.05 × 0.95^(n−i) and take the square root. Rounding in FP32 can affect these approximate bounds.

| Snapshot step | Spike step | Preclip norm | Upper bound on norm entering AdamW | Contribution if the observed norm passed through unclipped |
| --- | --- | --- | --- | --- |
| 141 | 138 | 2,208,813.25 | 4.450022 | 2.0915e+11 |
| 269 | 208 | 615,626,176.00 | 21.374637 | 8.29362e+14 |

Each comparison uses the sum of all stored, uncorrected AdamW second moments, computed in FP64. The expected value starts at zero. At each update multiply the previous value by 0.95 and add 0.05 times the squared global gradient norm after dividing that norm by max(1, norm + 10⁻⁶). The table counts logged norms above 1. An independent recurrence with 60-digit decimal arithmetic agreed with the direct weighted sum to 1.11e-16 absolute. The last column evaluates the raw logged norms on the same fixed trajectory. It cannot predict the result of training with clipping disabled.

| Policy | Step | Norm > 1 | Saved sum | Expected sum | Relative gap | Sum from raw norms |
| --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 141 | 27 | 0.5146077278 | 0.5146076927 | 6.8148e-08 | 0.674491 |
| mg4_v2_obs_g045 | 200 | 49 | 0.6319896597 | 0.6319896322 | 4.3426e-08 | 2.36136 |
| mg4_v2_obs_g075 | 141 | 76 | 0.8489167967 | 0.8489167628 | 3.9911e-08 | 2.0915e+11 |
| mg4_v2_obs_g075 | 200 | 135 | 0.9926728366 | 0.9926728215 | 1.5254e-08 | 1.01427e+10 |
| mg4_v2_obs_g075 | 269 | 204 | 0.9997868362 | 0.9997868358 | 4.0337e-10 | 8.29363e+14 |

Each pass verified the complete signed snapshot and coverage of four optimizer partitions with no contribution from alignment padding. Two CPU passes reproduced the output bytes. Code 84e6f899e913369587623043e6d53fdebe78f793, script SHA-256 89bdd138e7b24200f87d8b434ad8b6444de99c164a7a95208520eb2a0426980b. All 112 focused and 2,053 primary-cohort tests passed. Each alternate cohort passed 2,052 tests with one expected skip.

| Run | Step | Moment receipt SHA-256 |
| --- | --- | --- |
| mg4_v2_obs_g045 | 141 | da3c129230e8b63c4d9533fcc11b57578610933a3049c79b001a054e2a1f7914 |
| mg4_v2_obs_g045 | 200 | eb6d7d6e45b2e734fad6a80f8872815f7b9dcb26ff0ad208f6ad5395eed673a3 |
| mg4_v2_obs_g075 | 141 | cd4c3756b80ccf11f72f4138afe013cc900830d6d162cd1f1c067b07e446089a |
| mg4_v2_obs_g075 | 200 | a28296f11e071aac5dc96fafc5f10cb1f76a240b7d8840b8d6d11c0f9e6590ef |
| mg4_v2_obs_g075 | 269 | 23b3f96d2c8fcf2eb79fb0a5457f15807fc75e8676c566040f60fd3393769e48 |

## STOPPED_DIVERGED · mg4_v2_obs_g075 at step 329 · 2026-12-23T16:52:09Z

FEEDBACK/031 stopped MedGemma 0.075 after 329 updates and 84,224 responses. We verified 1,169 malformed traces and a peak sampled KL of 3,217,809.5 at update 208 with a pre-clipping gradient norm of 615,626,176. In updates 137–144, 210 of 216 malformed traces were findings and six were Derm1M disease diagnoses. In the completed 0.045 arm, 17,040 of 17,047 finding pairs at step 200 had gold probability ≥0.999 in all three views, including 16,138 with three exact zero log probabilities. These findings motivate the hybrid control. They do not establish the cause of the KL spike. We retained the 0.045 clinical measurements and archived the 0.075 state without resuming or running clinical evaluation.

Verified 329 optimizer updates and 84,224 sampled responses. Mean training accuracy was 71.91%, with 1,169 invalid traces and 0 at the token limit. The ranks generated 5,132,595 tokens. Mean update time was 25.07 seconds. Highest policy allocation was 32.40 GiB. Status CHECKPOINTED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 059cbfbbdd6a3bad382499a0f153306117b11b01207944af581d7582a33f1c09. Adapter 40596744c57a8d704a8478e3996fa8e6303aec2da35eaeb6832d7cfde89738c5. Snapshot 554f9239d697fcca2495adc130910373c256799830e59435d87af73d645620b6 across 17 files. Audit 53e6c20b63f83658914b1a172beeeafb43e6728363efb36d10b4735e79875faf. Signed rank receipts ec20ebb1a71656dcefe20f1acf41620d5e0798e34f8c9a9b7dfea00aa80c9f2d.

The independent receipt calculation verified 142,954 directed observations, 64 repeated observations, 7,285 attenuated responses and 55,190 cited and placebo comparisons. Positive unscaled contrasts occurred on 17,590 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.850039, mean placebo minus cited log probability 0.423726, active fraction 0.740355, and mean squared placebo drift 15.688297. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 55,190 eligible pairs used the observation-conditioned prefix. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 22517 |
| Derm7pt | 13185 |
| SkinCon | 14385 |
| IU-Xray | 5103 |

The controller requested a clean stop during training. All rollout and policy processes returned successfully. The supervisor was retired before any retry. Guard status CHECKPOINTED records the technical save. The research disposition is STOPPED_DIVERGED. The preserved snapshot, signed training records and optimizer checks remain on disk. The prior saturation table, matched direct comparison, episode counts, gradient clipping and moment checks above remain part of this record. The replacement uses only training evidence for its stability criteria. Test panels are excluded from model selection. No ledger row was created for the stopped experiment.

## Register FEEDBACK/031 and the three remaining training runs · 2026-12-23T16:58:12Z

The two local tokenizers passed 225,404 training checks across both prefix modes. All scored spans were nonempty. Joint IDs matched the complete opening tag and answer on every row. All 11,441 non-Derm1M samples retained the original IDs and start offsets on each tokenizer. We registered MedGemma hybrid 0.025, Qwen direct 0.045, then Qwen direct 0.030 under FEEDBACK/031. MedGemma 0.045 remains on its original recipe. The revised experiments are not single-variable dose contrasts.

The hybrid policy retains sampled observations for all four diagnosis strata. Derm7pt, SkinCon and IU-Xray findings use direct binding. Qwen uses direct binding throughout. The three runs use the same seed 2027, 600 updates, 32 prompts with eight samples each, process coefficient 0.25 and zero flip reward. They score from the first token that differs from the opening tag. The detached Smooth L1 anchor uses beta 0.25, margin 0.40 and a cap of 1.0. Unmapped weights are 1.0 for MedGemma and 0.25 for Qwen. All retain Derm1M binding with the frozen 38-concept placebo vocabulary.

Pause after the first update with sampled KL above 50, or more than 150 cumulative malformed traces through update 200 inclusive. Persist the full optimizer, RNG, counts and any pending queues. A stability pause blocks further training and evaluation until review. No validation or clinical metric enters these rules. This is a prospective amendment after training instability and observation of the first clinical panel. We retain the original measurements and the stopped run separately. No held-out value determines an arm, seed, cutoff or stopping rule here.

The counts below apply separately to direct and observation prefixes. Changed compares the legacy split encoding against the joint token sequence and start offset. Mismatch compares the corrected implementation against the tokenizer on the full string.

| Model | Training source | Rows | Changed | Mismatch | Empty |
| --- | --- | ---: | ---: | ---: | ---: |
| mg4 | Derm1M/choice | 9117 | 0 | 0 | 0 |
| mg4 | Derm1M/disease | 28700 | 12 | 0 | 0 |
| mg4 | Derm1M/risk | 7093 | 0 | 0 | 0 |
| mg4 | Derm7pt/disease | 341 | 0 | 0 | 0 |
| mg4 | Derm7pt/finding | 2387 | 0 | 0 | 0 |
| mg4 | IU-Xray/finding | 841 | 0 | 0 | 0 |
| mg4 | SkinCon/finding | 7872 | 0 | 0 | 0 |
| q9 | Derm1M/choice | 9117 | 9117 | 0 | 0 |
| q9 | Derm1M/disease | 28700 | 4578 | 0 | 0 |
| q9 | Derm1M/risk | 7093 | 1866 | 0 | 0 |
| q9 | Derm7pt/disease | 341 | 0 | 0 | 0 |
| q9 | Derm7pt/finding | 2387 | 0 | 0 | 0 |
| q9 | IU-Xray/finding | 841 | 0 | 0 | 0 |
| q9 | SkinCon/finding | 7872 | 0 | 0 | 0 |

Source cebc560fd1411f5bc38b71b84d5f073b73b95a6e. Updated design 282130aa67cb2755a2125a4b0d8c7df70ef711ac60ab6173aba860bd77274d1e. Original design f6e50aabaa7b7cbe755fe8595f93042235f3ebce08f08278385d2960c86add71. Two matching CPU audits aac376baf4b6d979b5793025329fee055e837f7ec7ce9a74982b6ba5aceeed42. The focused suite passed 120 tests. The ACL cohort passed 2,060 tests. Each alternate cohort passed 2,059 tests with one expected skip. The original clinical measurements, ledger prefix and signature inputs are preserved. Test outcomes are reserved for reporting. API spending remains closed and TASK-024 remains paused.

## Start mg4_v2_hybrid_g025 · 2026-12-23T16:58:44Z

The 70-hour guard registered mg4_v2_hybrid_g025 at 2026-12-23T16:58:42.385729+00:00 with registered training source cebc560fd1411f5bc38b71b84d5f073b73b95a6e. The launch revision is cebc560fd1411f5bc38b71b84d5f073b73b95a6e. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.025. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## mg4_v2_hybrid_g025 step=3 elapsed=0.063h · 2026-12-23T17:03:20Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,616 tokens. Mean update time was 31.08 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter f36adec06106aa27ebd960689e83b46385f12d543f736b3d7361845c982a7ff6. Snapshot 0c6b054732df61ca91f1067d550f000868754ea219fdfbd3607fe65719089f93 across 17 files. Audit 8b2320415413384e1e42858d3ad0acd778bb166cc4771923fe3eeeb61aa362ee. Signed rank receipts 92a5b4902ba6f734f5a5279102d04bf59f033e083fb37e6a64d666dc73e82cd9.

The independent receipt calculation verified 1,292 directed observations, 2 repeated observations, 68 attenuated responses and 560 cited and placebo comparisons. Positive unscaled contrasts occurred on 360 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.415529, mean placebo minus cited log probability 0.251591, active fraction 0.848511, and mean squared placebo drift 0.116691. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 297 observation-conditioned and 263 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 4.88127e-05. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 237 |
| Derm7pt | 135 |
| SkinCon | 140 |
| IU-Xray | 48 |

## Verify the amended controls and both historical MedGemma audits · 2026-12-23T17:08:07Z

The first hybrid checkpoint used direct binding for all 263 eligible binary findings and retained observations for all 297 eligible diagnosis prompts. The old MedGemma 0.045 endpoint passed a separate full snapshot check. The archived 0.075 run had 15 periods with more than 1% malformed responses per update through its stop at step 329. We retained the original first-200-step stability audits byte for byte.

FEEDBACK/031 replaces 0.075 with 0.025 hybrid in clinical, crossover, development and signature evaluation, including both MedGemma arithmetic replays. No other policy changes. The development mask, 1,840 inputs, training contrast sample of 243 matched MedGemma pairs, SkinCon sampling receipt, reference join, independent estimator and paired intervals are unchanged. Recomputing the MedGemma prefix design changed only its program commitment. In the Qwen prefix control we apply margin 0.40 and cap 1.0 to the revised model. Both prefixes use identical gold finding tokens. The original MedGemma and all reference models retain their respective training objectives.

We tested the seven-device layout with synthetic records covering 768 primary and 384 secondary files. The checks rejected incomplete writes, early joins and corrupted data and metadata. These fixture counts are engineering tests. No clinical predictions were used for tuning. The 16-policy evaluation and both replay modes remain pending.

Audit revision dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Its 129 focused tests passed. The ACL cohort passed 2,069 tests and each alternative passed 2,068 with one expected skip. The signature analysis digest remains 8e83637d18464d2c7d1b203c9a3d49269ef507187847d31b8aadcbbcbc690511. Updated worker commitment 9d37ef6a54d795218c8044db4f18b16aab8eebb86f2207eb69f31694f47a51db. Programs with changed hashes appear below.

| Worker dependency | Digest |
| --- | ---: |
| causalddx/data/enhanced.py | 0bc9cb4a13823dadd3affcf4916bbf1b43a583968e69fb18b57dcb97de1a77da |
| causalddx/eval/signature.py | 6ae96aebd7cf9c8f8f08428104b060c93d3ef9e82f7773cd641fb9fe980e268c |
| causalddx/rl/interventions.py | 8fe3fdc21a27e51fa026c29199c1a9be33cd832ef3155af0cb7319148136ae0d |
| scripts/signature_lock.py | dec88e0fda2a9720a199e29fe648dbac9dc822c7e98adbbd56bd076006585ded |

Development plan 2070f28fc7f06440b567fd951648212913dafea59dba65f4d4b367b7dc75042e. Training contrast design 195c6ccf21979a440b849cc9fe8dd9100b50d6178337b4eeeffd0d18a95de253. MedGemma matched inputs e639aa773927d004333195f5416b3c10910599c9c28cc459ffe599e4d0d470c5. Stopped-arm trajectory and pending queue replay c2034db0bd0d5e367d2c4e9af52ecbb842568c9600d6f815aef752cbed8d716b.

## mg4_v2_hybrid_g025 step=73 elapsed=0.542h · 2026-12-23T17:32:10Z

Verified 73 optimizer updates and 18,688 sampled responses. Mean training accuracy was 72.86%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,138,575 tokens. Mean update time was 24.86 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 043e841ae5f1a22387b6428e220218765c70ac272c2d7e079abe11482ea29455. Adapter cd92235f58bce9dcad50de1955bf27443b8f5b0df9cf4fa0ac22e78053729d47. Snapshot cb2076fa9d52e1acffea6f7684ea24037b979bff57bad59ef0260f4679afb9b7 across 17 files. Audit 14a2749648c2a41f0cd348c790b5332f72e161bfc6f8b710ba9aa7f43918a0d2. Signed rank receipts 42eb7194a183ec12f6588ce550fbcbc8bef84f3df9db612d2f25ec68cc4e594f.

The independent receipt calculation verified 31,649 directed observations, 14 repeated observations, 1,970 attenuated responses and 12,400 cited and placebo comparisons. Positive unscaled contrasts occurred on 6,903 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.436722, mean placebo minus cited log probability 0.604558, active fraction 0.755521, and mean squared placebo drift 1.897919. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 6,311 observation-conditioned and 6,089 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00321662. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 5103 |
| Derm7pt | 2932 |
| SkinCon | 3233 |
| IU-Xray | 1132 |

## mg4_v2_hybrid_g025 step=141 elapsed=1.018h · 2026-12-23T18:00:45Z

Verified 141 optimizer updates and 36,096 sampled responses. Mean training accuracy was 74.07%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,203,710 tokens. Mean update time was 24.99 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a61cb1bfc543f398097c6d2d742f944d7ab35898316a076ad75240712a24032c. Adapter d7ecbf416973b3476c40227bd0f2921641bb28a710cf524f593a693f876d4f24. Snapshot 80e9f3136614f3e842f30da0907fda1e9c571c4baa4262f9e5692a63c8689151 across 17 files. Audit 16e9a4d7c1d677fec0bb03a56df22fd7bdfc0a0ac5c052be4ee1be337630dbbb. Signed rank receipts d18951c2f9d3dd8457b56a3ac7518bc67090efe3410a55a3aa4dcec94d4f858b.

The independent receipt calculation verified 61,142 directed observations, 28 repeated observations, 3,558 attenuated responses and 24,428 cited and placebo comparisons. Positive unscaled contrasts occurred on 13,098 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.433975, mean placebo minus cited log probability 1.018931, active fraction 0.742572, and mean squared placebo drift 3.319831. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 12,435 observation-conditioned and 11,993 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00665924. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 10018 |
| Derm7pt | 5864 |
| SkinCon | 6333 |
| IU-Xray | 2213 |

## mg4_v2_hybrid_g025 step=200 elapsed=1.427h · 2026-12-23T18:25:21Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 74.30%, with 2 invalid traces and 0 at the token limit. The ranks generated 3,128,945 tokens. Mean update time was 24.97 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 8d4b9542130232387f2d5557191c3a63136d415de7d23ba45f70f4388ae4f825. Snapshot 6307656ab5a37bb07934ca378b756ac0f20721159e2e5ebe55bbf2884b12ac74 across 17 files. Audit c60213e6f73fcd8b73b7fe190c7a14b46a6961527e84948cb7a253a27efee1e4. Signed rank receipts 8d7ecd6077abed0f492f9ab81c5f6ce23e814adc17886018b743add06742f2b1.

The independent receipt calculation verified 86,708 directed observations, 41 repeated observations, 4,755 attenuated responses and 34,897 cited and placebo comparisons. Positive unscaled contrasts occurred on 17,855 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.430351, mean placebo minus cited log probability 1.076209, active fraction 0.750762, and mean squared placebo drift 3.838758. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 17,793 observation-conditioned and 17,104 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0123673. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 14260 |
| Derm7pt | 8519 |
| SkinCon | 8990 |
| IU-Xray | 3128 |

## Measure finding saturation after hybrid training through update 200 · 2026-12-23T18:27:24Z

Over 200 matched MedGemma updates, 4,107/17,104 (24.012%) hybrid finding pairs assigned at least 0.999 probability to the training answer in every view, compared with 17,040/17,047 (99.959%) for the earlier observation-conditioned run. All three stored log probabilities were zero for 1,848 hybrid pairs and 16,138 earlier pairs. Pair composition, dose and loss also changed. This comparison cannot isolate the effect of prefix alone.

This is an exploratory diagnostic on signed training responses. The cutoffs below describe the observed distribution. They do not define a selection rule. At seed 2027 each policy received 6,400 prompt occurrences and 51,200 sampled completions. Each backbone has a historical matched-dose comparison of direct and observation-conditioned training. The realized answers, labels of selected citations, eligible groups and checkpoint trajectories can differ. The two v2 settings also change other training factors. The tables do not isolate an effect of the prefix on a fixed policy.

### Binary finding tasks

The finding tasks are Derm7pt checklist, SkinCon and IU-Xray. Focus match requires that the single chosen observation has both the concept asked about and its reference sign. A score is the exponential of the summed log probabilities of the training answer tokens after the supplied prefix, without a closing tag or normalization over alternatives. The high column requires this score to be at least 0.999 for intact, cited and control inputs. Zero means that all three stored log probabilities are zero at recorded precision. The second high count uses the separate no-gradient scoring pass with its own batching. Equal edited scores can coexist with an open hinge. The records alone cannot establish the gradient magnitude at any layer.

| Policy | λ binding | Pairs | Focus match | High on all three | All logs zero | Edited logs equal | Below margin and cap | High on separate pass |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 0.015 | 17,293 | 17,288 | 3,131/17,293 (18.106%) | 19 | 79 | 11,287 | 3,102 |
| mg4_cfbind_obs_g015_v3 | 0.015 | 17,170 | 17,169 | 17,168/17,170 (99.988%) | 16,875 | 16,914 | 17,170 | 17,170 |
| mg4_v2_obs_g045 | 0.045 | 17,047 | 17,046 | 17,040/17,047 (99.959%) | 16,138 | 16,278 | 17,047 | 17,032 |
| mg4_v2_hybrid_g025 | 0.025 | 17,104 | 17,103 | 4,107/17,104 (24.012%) | 1,848 | 1,926 | 11,556 | 4,103 |

### All training tasks

Low requires all three scores at most 0.001. The raw combined loss must be strictly below the cap and the placebo minus cited log-probability gap strictly below the margin to count as below both. A cap discrepancy means that the no-gradient and update passes disagree about exceeding the cap on the same pair. The update pass supplies the actual training loss. The signed replay reconciles that loss, the open-hinge test before the cap and the mean squared placebo shift at every optimizer step.

| Policy | Pairs | Absent | Below margin | Below both | High and below both | Low | At cap | Over cap | Cap discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 21,199 | 16,364 | 14,821 | 14,172 | 4,623 | 709 | 6 | 908 | 96 |
| mg4_cfbind_obs_g015_v3 | 20,807 | 15,995 | 19,621 | 18,234 | 17,941 | 2,678 | 24 | 2,024 | 500 |
| mg4_v2_obs_g045 | 34,287 | 15,725 | 32,049 | 29,614 | 27,903 | 4,483 | 45 | 3,258 | 775 |
| mg4_v2_hybrid_g025 | 34,897 | 16,088 | 26,203 | 22,381 | 13,277 | 5,256 | 17 | 5,448 | 816 |

The following table decomposes the step-mean squared shift of the placebo log probability relative to the intact one. Each step has equal weight and repeated pairs keep their multiplicity. Large means an absolute change greater than 5 log-probability units. Every such pair exceeded its combined-loss cap. The repeat count additionally requires an absolute shift above 5 in the same direction on the separate pass. The two share columns refer to contributions to the squared shift. The objective itself uses a bounded Smooth L1 anchor plus a hinge.

| Policy | Mean squared shift | Large | Repeated large | Share from large | Share from over-cap | Mean bounded loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 0.43749 | 77 | 71 | 58.556% | 97.539% | 0.247941 |
| mg4_cfbind_obs_g015_v3 | 8.3142 | 293 | 238 | 95.311% | 99.857% | 0.372215 |
| mg4_v2_obs_g045 | 3.9373 | 636 | 581 | 88.547% | 99.156% | 0.605838 |
| mg4_v2_hybrid_g025 | 3.8388 | 862 | 807 | 83.106% | 99.402% | 0.430351 |

| Policy | Steps | Pairs | Mean squared shift | Large | Over cap | Share from large | Share from over-cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 1–50 | 8,412 | 1.1517 | 59 | 656 | 68.575% | 97.062% |
| mg4_v2_obs_g045 | 51–100 | 8,500 | 2.3536 | 151 | 820 | 78.297% | 98.523% |
| mg4_v2_obs_g045 | 101–150 | 8,644 | 4.5738 | 181 | 844 | 90.660% | 99.343% |
| mg4_v2_obs_g045 | 151–200 | 8,731 | 7.6703 | 245 | 938 | 93.432% | 99.554% |
| mg4_v2_hybrid_g025 | 1–50 | 8,478 | 1.4039 | 84 | 1,316 | 62.034% | 98.169% |
| mg4_v2_hybrid_g025 | 51–100 | 8,651 | 3.9678 | 298 | 1,637 | 77.496% | 99.395% |
| mg4_v2_hybrid_g025 | 101–150 | 8,899 | 4.8314 | 247 | 1,267 | 87.571% | 99.506% |
| mg4_v2_hybrid_g025 | 151–200 | 8,869 | 5.1519 | 233 | 1,228 | 88.982% | 99.647% |

### Tokenization at the training answer boundary

The legacy arms encode the opening tag and label separately. The three amended arms use the joint path. In these tables a changed boundary counts the difference between these two encodings, even where the training run already used the corrected path. For the conditioning marker with and without its leading newline the equality test gave identical results. A boundary change denotes different token IDs when encoding the two strings jointly. This distinction can affect the scored answer path. It does not demonstrate an error in the decoded text or a change in a first-answer label. The prespecified C2 likelihood calculation already tokenizes complete canonical strings jointly.

| Policy | Derm1M choice occurrences | Changed boundary | Occurrences paired | Choice pairs | Choice pairs changed | All pairs changed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 1,200 | 0 | 0 | 0 | 0 | 0/21,199 (0.000%) |
| mg4_cfbind_obs_g015_v3 | 1,200 | 0 | 0 | 0 | 0 | 0/20,807 (0.000%) |
| mg4_v2_obs_g045 | 1,200 | 0 | 1,175 | 7,156 | 0 | 0/34,287 (0.000%) |
| mg4_v2_hybrid_g025 | 1,200 | 0 | 1,170 | 7,206 | 0 | 0/34,897 (0.000%) |

| Policy | Source and format | Pairs | Absent | High | All logs zero | Low | Below both | Over cap | Boundary change | Share of squared shift |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | Derm7pt/disease | 3,906 | 3,215 | 1,492 | 1,024 | 709 | 2,885 | 706 | 0 | 81.899% |
| mg4_cfbind_g015_v2 | Derm7pt/finding | 5,096 | 4,271 | 438 | 0 | 0 | 4,477 | 25 | 0 | 0.559% |
| mg4_cfbind_g015_v2 | SkinCon/finding | 9,057 | 6,154 | 2,504 | 3 | 0 | 6,418 | 136 | 0 | 12.290% |
| mg4_cfbind_g015_v2 | IU-Xray/finding | 3,140 | 2,724 | 189 | 16 | 0 | 392 | 41 | 0 | 5.252% |
| mg4_cfbind_obs_g015_v3 | Derm7pt/disease | 3,637 | 3,001 | 773 | 674 | 2,678 | 1,064 | 2,024 | 0 | 100.000% |
| mg4_cfbind_obs_g015_v3 | Derm7pt/finding | 5,024 | 4,164 | 5,022 | 4,947 | 0 | 5,024 | 0 | 0 | 0.000% |
| mg4_cfbind_obs_g015_v3 | SkinCon/finding | 9,012 | 6,108 | 9,012 | 8,794 | 0 | 9,012 | 0 | 0 | 0.000% |
| mg4_cfbind_obs_g015_v3 | IU-Xray/finding | 3,134 | 2,722 | 3,134 | 3,134 | 0 | 3,134 | 0 | 0 | 0.000% |
| mg4_v2_obs_g045 | Derm1M/disease | 692 | 0 | 10 | 0 | 553 | 150 | 427 | 0 | 7.721% |
| mg4_v2_obs_g045 | Derm1M/choice | 7,156 | 0 | 5,773 | 4,986 | 553 | 6,096 | 873 | 0 | 78.720% |
| mg4_v2_obs_g045 | Derm1M/risk | 6,243 | 0 | 4,348 | 3,767 | 1,055 | 5,070 | 822 | 0 | 6.410% |
| mg4_v2_obs_g045 | Derm7pt/disease | 3,149 | 2,737 | 732 | 704 | 2,322 | 1,251 | 1,136 | 0 | 7.149% |
| mg4_v2_obs_g045 | Derm7pt/finding | 4,952 | 4,179 | 4,952 | 4,746 | 0 | 4,952 | 0 | 0 | 0.000% |
| mg4_v2_obs_g045 | SkinCon/finding | 8,969 | 6,087 | 8,962 | 8,359 | 0 | 8,969 | 0 | 0 | 0.000% |
| mg4_v2_obs_g045 | IU-Xray/finding | 3,126 | 2,722 | 3,126 | 3,033 | 0 | 3,126 | 0 | 0 | 0.000% |
| mg4_v2_hybrid_g025 | Derm1M/disease | 740 | 0 | 13 | 1 | 544 | 103 | 550 | 0 | 9.584% |
| mg4_v2_hybrid_g025 | Derm1M/choice | 7,206 | 0 | 5,921 | 5,111 | 440 | 6,232 | 831 | 0 | 54.293% |
| mg4_v2_hybrid_g025 | Derm1M/risk | 6,314 | 0 | 2,589 | 1,620 | 1,547 | 3,519 | 2,086 | 0 | 21.054% |
| mg4_v2_hybrid_g025 | Derm7pt/disease | 3,533 | 3,038 | 647 | 548 | 2,723 | 971 | 1,744 | 0 | 10.430% |
| mg4_v2_hybrid_g025 | Derm7pt/finding | 4,986 | 4,215 | 362 | 8 | 0 | 4,465 | 31 | 0 | 0.038% |
| mg4_v2_hybrid_g025 | SkinCon/finding | 8,990 | 6,113 | 3,460 | 1,664 | 2 | 6,686 | 156 | 0 | 3.015% |
| mg4_v2_hybrid_g025 | IU-Xray/finding | 3,128 | 2,722 | 285 | 176 | 0 | 405 | 50 | 0 | 1.587% |

Code dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Training audit f7599b98754155f6d747971dd53eb52851feb68c001452dbf7d26c1128b67fc2. Ordered prompt digest e6c78f4831c0c844510de53eaf08e63574a52612a30fd319b16d74bb0b4661c2. MedGemma receipt a4d0cc3b9132aa8eafddb8e3061c469f7eeedc173321a9308d370be88e51f47b. Qwen receipt 3f0fc840afab6055290cb5f60520f2e3644c94c5e890c4bd72499e4f6a9fc65b. A second guarded pass reproduced both files byte for byte.

## Audit matched training stability through step 200 · 2026-12-23T18:27:42Z

Through update 200, MedGemma hybrid 0.025 produced 2 malformed traces and a maximum sampled KL of 0.0123673. MedGemma 0.045 produced 3 malformed traces and a maximum sampled KL of 0.105277 on the same 51,200 response slots. We report the interrupted 0.075 trajectory separately through step 329 with 1,169 malformed responses and 15 episodes.

The archived MedGemma 0.075 run had a sampled KL spike at step 138. These exploratory training windows were chosen after the event. The episode threshold is more than 1% malformed traces in an update of 256 responses, equivalent to at least three. We report all failures including isolated ones. Nothing was dropped from the objective. Only the separately registered training breaker can pause the amended policies. No validation or test record enters this diagnostic.

| Run | Invalid | Token cap | Updates over 1% | Stretches | Longest (updates) | KL > 1 | Norm > 1 | Ratio clipped (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 3 | 0 | 0 | 0 | 0 | 0 | 49 | 0.0313 |
| mg4_v2_hybrid_g025 | 2 | 0 | 0 | 0 | 0 | 0 | 3 | 0.0211 |

The gradient norm threshold corresponds to the configured global norm clip. Ratio clipping records the training log's mean fraction of token probability ratios outside [0.8, 1.2]. Peak KL is a sampled estimator. Its contribution to the loss is 0.02 times that estimate. The remaining GRPO term is computed by subtraction and can include numerical rounding. The binding term is already weighted. The second and third columns distinguish update number and sampler policy step.

| Run | Update | Sampled by | Peak KL | KL contribution | Remaining GRPO | Binding | Total | Preclip norm |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 171 | 169 | 0.1052774 | 0.002105548 | 0.02617981 | 0.02466511 | 0.05295048 | 10.71544 |
| mg4_v2_hybrid_g025 | 164 | 162 | 0.01236727 | 0.0002473455 | -0.01366507 | 0.01116688 | -0.002250846 | 0.8726504 |

| Run | Updates | Responses | Invalid | Rollout Acc (%) | Median KL | Max KL | Max norm |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 1–136 | 34816 | 2 | 73.07 | 0.0017569 | 0.0181198 | 1.75064 |
| mg4_v2_obs_g045 | 137–144 | 2048 | 0 | 73.83 | 0.043263 | 0.0703874 | 1.59548 |
| mg4_v2_obs_g045 | 145–200 | 14336 | 1 | 74.16 | 0.032647 | 0.105277 | 10.7154 |
| mg4_v2_hybrid_g025 | 1–136 | 34816 | 1 | 74.04 | 0.001634 | 0.00665924 | 1.03718 |
| mg4_v2_hybrid_g025 | 137–144 | 2048 | 0 | 74.61 | 0.0038889 | 0.0060526 | 0.611977 |
| mg4_v2_hybrid_g025 | 145–200 | 14336 | 1 | 74.88 | 0.0050601 | 0.0123673 | 1.01922 |

No update in the active training runs reached three malformed responses. There were no episodes above the 1% threshold.

### Format failures in the initial event window

The rows below include all 2,048 training responses per policy in updates 137–144. The prompt count is the number of scheduled occurrences. Each occurrence has eight responses. The earlier appendix records 216 format failures on the separate, stopped MedGemma 0.075 trajectory across all four logical ranks. None were correct or received an assigned binding pair. Ranks 0 and 1 used dedicated rollout engines, ranks 2 and 3 used a shared engine.

| Run | Rank | Responses | Invalid | Prompts | ≥1 invalid | 8 invalid | Invalid and correct | Invalid and paired |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 0 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 1 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 2 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 3 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | 0 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | 1 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | 2 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | 3 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |

| Run | Training source | Responses | Invalid | Prompts | ≥1 invalid | 8 invalid | Invalid and correct | Invalid and paired |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | Derm1M/choice | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm1M/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm1M/risk | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm7pt/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm7pt/finding | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | IU-Xray/finding | 128 | 0 | 16 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | SkinCon/finding | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm1M/choice | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm1M/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm1M/risk | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm7pt/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm7pt/finding | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | IU-Xray/finding | 128 | 0 | 16 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | SkinCon/finding | 384 | 0 | 48 | 0 | 0 | 0 | 0 |

The archived, stopped 0.075 checkpoint at step 141 preserved the training queue consumed at update 142. That queue came from policy step 140. Rechecking the entire snapshot and decoding all 256 completions reproduced every correctness and format indicator. All 37 failures had a parsed observation and differential diagnosis and an opening answer tag, but lacked its closing tag. All 37 ended on a stop token before the length cap. Their median length was 38 tokens. Median final-token log probabilities recorded by the rollout model and the frozen SFT reference were -2.43184e-05 and -135.625. These are archived scores on sampled terminal tokens. They do not reconstruct the per-token policy likelihoods used at update 138, establish the source of that spike or estimate a clinical effect.

Training order of the active arms 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Matched rank and prompt sequence e6c78f4831c0c844510de53eaf08e63574a52612a30fd319b16d74bb0b4661c2. Checkpoint 48c9809dbe870ee3008841bbabe8ae342fc0d976daecb26f3e98ff89da09ef84. Audit program 55f9b66174d0044e7e8a8f2cfa8e9258b3551e4601b41303e9a518383ec45443 at dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. The two guarded CPU passes reproduced SHA-256 a81dbbeb53970db1a3516d4c37d5cc7a1a94f2189a5acdba3ebfe4faca23d105. The original event window has been preserved in full. Each amended policy uses its registered loss and the same prompt order.

## Reconcile a single invalid GPU counter sample during hybrid training · 2026-12-23T18:29:03Z

The first 200 hybrid updates averaged 66.53% utilization over seven devices. The four policy cards averaged 91.92%, the two dedicated generation engines 24.24%, and the shared generation engine 49.51%. One one-second utilization reading from GPU 3 at 2026-12-23T18:05:51.331Z was 7,407,936%, outside the valid range. Both adjacent readings were 100%.

Preserve all raw samples and include their original bytes in the source-window digest. Exclude readings outside 0–100% before time weighting. For this single exclusion the valid samples on either side were 2.001 seconds apart. The existing previous-sample rule covers the interval. We did not clip the impossible value or insert an artificial reading. The separate ten-second series had no out-of-range utilization measurements during this window. All previously published first-run step-200 utilization and memory estimates, the window endpoints and source hashes reproduced exactly with this check enabled.

The recorded training window lasted 4,968.0 seconds. The least coverage among the seven cards was 4967.290 seconds. An independent computation from raw timestamps and levels reproduced all fourteen per-device means across the two streams. The physical counter audit changes no training parameters or evaluation data.

Excluded line SHA-256 bd3e7f10fa3de627958407ad2ac62eb9ec89bd9be073f08f17e57ee010eb0506. Audit SHA-256 f67e3bcf14908b208c603eb60afd5b2d57914f7bbb2807d07f67922c0c816358. One-second and ten-second source windows bdabbbd1df516c2c4dd9f0636cfde586f1ae2ab5463f1f1d8545da390ea3a19c and 5a55222eb12f42cb89b81faf87234c7ec99c30faeeed5b1a976f9555cf5ac9ad.

## mg4_v2_hybrid_g025 step=268 elapsed=1.903h · 2026-12-23T18:53:51Z

Verified 268 optimizer updates and 68,608 sampled responses. Mean training accuracy was 74.56%, with 2 invalid traces and 0 at the token limit. The ranks generated 4,202,985 tokens. Mean update time was 25.01 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 339ff1badf51c5ef20838f3108a6e5fcf239e2cc462254c18f03f467ac58e275. Adapter c482f8d6268192af62851d6f3b85f701d12674b1a7c818ce037454b651991663. Snapshot c3f65de95a80f0728bb3a8cf468263284a5c118391f97feff8ecf33abdcaa3aa across 17 files. Audit 3e7ad339ef6d2974685b12b0750b0607146278c730979892ddba439764d86595. Signed rank receipts b51050ab36e46bec9cf78ba209647dc564c7236534da3f7c7afa8a22343239c7.

The independent receipt calculation verified 116,403 directed observations, 51 repeated observations, 5,975 attenuated responses and 47,165 cited and placebo comparisons. Positive unscaled contrasts occurred on 22,959 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.427099, mean placebo minus cited log probability 1.174528, active fraction 0.757085, and mean squared placebo drift 4.409662. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 24,118 observation-conditioned and 23,047 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0276934. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 19348 |
| Derm7pt | 11510 |
| SkinCon | 12112 |
| IU-Xray | 4195 |

## mg4_v2_hybrid_g025 step=334 elapsed=2.380h · 2026-12-23T19:22:37Z

Verified 334 optimizer updates and 85,504 sampled responses. Mean training accuracy was 74.87%, with 2 invalid traces and 0 at the token limit. The ranks generated 5,248,500 tokens. Mean update time was 25.16 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 21c2296f583b55e329ce59699e901cc5982327fc2841dc5b3f3b8f8994c864d7. Adapter fd6d4daa4c8286bc44d7427cf8265f3231a77361d4336b1b6e6349a3291586e4. Snapshot b09c2f35759675fe8412c8c13dc3e36d36ddf6b4877aed5b3b354ed8fb37cfb1 across 17 files. Audit 22f0432eaa33c6aae0e607f723f07f46abcbb8ce8764ade8474d71b6bc8b76f2. Signed rank receipts abad07fc470f32b8c8ec9b19e472fdf7d75ead5a81c5405e34cb0937faad5ecd.

The independent receipt calculation verified 145,278 directed observations, 67 repeated observations, 7,040 attenuated responses and 59,369 cited and placebo comparisons. Positive unscaled contrasts occurred on 28,026 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.425635, mean placebo minus cited log probability 1.351571, active fraction 0.757211, and mean squared placebo drift 5.660319. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 30,545 observation-conditioned and 28,824 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0425827. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 24454 |
| Derm7pt | 14582 |
| SkinCon | 15096 |
| IU-Xray | 5237 |

## Compare MedGemma format failures at the matched 329-update horizon · 2026-12-23T19:29:26Z

Across all 329 updates completed by the stopped MedGemma 0.075 arm, findings accounted for 627/1,169 (53.64%) of malformed traces. The earlier 210/216 finding share applies only to updates 137–144. Across the full interval, failures also affected 542 non-finding responses. The rates were 627/31,584 (1.99%) for findings and 542/52,640 (1.03%) for other tasks. Within findings, the rate was 570/22,912 (2.49%) for absent training labels and 57/8,672 (0.66%) for present labels.

We aligned 10,528 prompt occurrences in training order, including rank and position. Each policy sampled eight responses per occurrence, giving 84,224 slots per policy. The stopping time was determined by observed divergence, so this comparison is descriptive. The verification column gives the first signed checkpoint covering the entire interval. Each denominator ends at update 329.

| Policy | Verified through | Invalid | Groups with any invalid | All eight invalid | Invalid and correct | Invalid and paired | Total pairs | Norm above 1 | Max KL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 333 | 9 | 9 | 0 | 3 | 2 | 57219 | 113 | 0.109875 |
| mg4_v2_obs_g075 | 329 | 1169 | 366 | 43 | 2 | 1 | 55190 | 264 | 3.21781e+06 |
| mg4_v2_hybrid_g025 | 334 | 2 | 2 | 0 | 1 | 0 | 58397 | 3 | 0.0425827 |

A format failure can still contain the correct answer or an eligible citation. The registered training logic records answer correctness and structured completeness separately. No response was rescored. Both prompt occurrences with a failure on the hybrid policy also had a failure on both original policies. In 362 groups only the stopped policy produced a failure. Group overlap describes the same training prompt occurrence, without assuming identical generated responses.

| Training task and label | Responses per policy | Invalid 0.045 | Invalid 0.075 | Invalid hybrid | All eight invalid 0.075 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Derm1M/choice | 15792 | 1 | 74 | 0 | 0 |
| Derm1M/disease | 10528 | 0 | 195 | 0 | 0 |
| Derm1M/risk | 15792 | 0 | 16 | 0 | 0 |
| Derm7pt/disease | 10528 | 6 | 257 | 0 | 6 |
| Derm7pt/finding/absent | 7920 | 1 | 159 | 1 | 9 |
| Derm7pt/finding/present | 2608 | 1 | 25 | 1 | 0 |
| IU-Xray/finding/absent | 4488 | 0 | 46 | 0 | 2 |
| IU-Xray/finding/present | 776 | 0 | 6 | 0 | 0 |
| SkinCon/finding/absent | 10504 | 0 | 365 | 0 | 26 |
| SkinCon/finding/present | 5288 | 0 | 26 | 0 | 0 |

No response reached the token limit. Label counts and task mix affect these rates. The three training recipes differ on multiple dimensions, the responses in a group are dependent and this is a single seed. These observations do not isolate a cause, measure clinical accuracy or guide model selection. The stopped policy was read only from training logs. The two guarded passes agreed on SHA-256 393ccdeee554bef90501c48e67bd049288945da049aaf14dbddac2e6595c28da. Prompt-order digest 8060e15113e73677174e20130b67c556ff2e63182b5549c135a8eae6207e09b6.

## mg4_v2_hybrid_g025 step=400 elapsed=2.849h · 2026-12-23T19:50:41Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 75.07%, with 2 invalid traces and 0 at the token limit. The ranks generated 6,288,229 tokens. Mean update time was 25.22 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter e850021680cce71e417e8f59462927a406b588b0cf5ef8ae2229f960141c9ce8. Snapshot 24a8ac27ebde576eb5acbec3a70538002d30a821c76ce2ae7bd3d56787c2680e across 17 files. Audit b5e669e1d540ecaadd83c6e8ae17d332ebf042cb1984e5d3a2ea7c24ef589c11. Signed rank receipts 41559bfe6e8c9d554708ad1b3743ad48e7b9b595236ee41b8c607cf218028f12.

The independent receipt calculation verified 173,723 directed observations, 80 repeated observations, 8,067 attenuated responses and 71,624 cited and placebo comparisons. Positive unscaled contrasts occurred on 33,102 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.424386, mean placebo minus cited log probability 1.545542, active fraction 0.756113, and mean squared placebo drift 6.414195. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 37,116 observation-conditioned and 34,508 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0653702. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 29660 |
| Derm7pt | 17619 |
| SkinCon | 18069 |
| IU-Xray | 6276 |

## mg4_v2_hybrid_g025 step=468 elapsed=3.329h · 2026-12-23T20:19:29Z

Verified 468 optimizer updates and 119,808 sampled responses. Mean training accuracy was 74.91%, with 2 invalid traces and 0 at the token limit. The ranks generated 7,363,354 tokens. Mean update time was 25.24 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 6cc399445ffd0854e5e04f999b92358ab18196defeeaf0b8792da45d598c1cc9. Adapter fb9fb8e4e8c109f59cad9034bf6836ddac2f074a3dc5038741233642e19965a3. Snapshot b2e55043f7c5bab63ff55db869bf42e390aaf37b9c20fa69efa0c8ca5c5ce410 across 17 files. Audit ea66f47e219d59f326f2883347b87c4ab051333f3f0cf168aff808ef0612c4dc. Signed rank receipts 42b69d79ec2b7caca7a5b9959252d453d63a48e033dda139b8f672ed4b507c3b.

The independent receipt calculation verified 203,128 directed observations, 93 repeated observations, 8,989 attenuated responses and 84,003 cited and placebo comparisons. Positive unscaled contrasts occurred on 38,358 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.422325, mean placebo minus cited log probability 1.600569, active fraction 0.756433, and mean squared placebo drift 7.649831. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 43,607 observation-conditioned and 40,396 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.100545. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 35092 |
| Derm7pt | 20431 |
| SkinCon | 21125 |
| IU-Xray | 7355 |

## mg4_v2_hybrid_g025 step=533 elapsed=3.805h · 2026-12-23T20:48:02Z

Verified 533 optimizer updates and 136,448 sampled responses. Mean training accuracy was 75.15%, with 2 invalid traces and 0 at the token limit. The ranks generated 8,393,821 tokens. Mean update time was 25.37 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 2a8dcf957a0b65579f11b24acc839e0d3222e0216416d6a6ce6e1e58fa23a82e. Adapter c3918132aaaf1ae79779b776ad175a3ae398b7cd6ce058f7f8dedf7e2759962e. Snapshot 9e2e0f87d0468880605206a6801db57bb5ba381581878eebc149a9ac91dc93c4 across 17 files. Audit 6a56e14b7e269d0f4e7c8a8f55c65dd27eae4312198822710843799d1bc58d77. Signed rank receipts 8024f894abfe92da64129b4da8e74109a54166e4f06162bcf34f7741846222f1.

The independent receipt calculation verified 231,208 directed observations, 102 repeated observations, 9,711 attenuated responses and 96,378 cited and placebo comparisons. Positive unscaled contrasts occurred on 43,670 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.421921, mean placebo minus cited log probability 1.697168, active fraction 0.754848, and mean squared placebo drift 7.718126. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 50,291 observation-conditioned and 46,087 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.100545. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 40342 |
| Derm7pt | 23568 |
| SkinCon | 24088 |
| IU-Xray | 8380 |

## mg4_v2_hybrid_g025 step=599 elapsed=4.279h · 2026-12-23T21:16:28Z

Verified 599 optimizer updates and 153,344 sampled responses. Mean training accuracy was 75.35%, with 2 invalid traces and 0 at the token limit. The ranks generated 9,437,738 tokens. Mean update time was 25.42 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order d7514776d2930d6ee07ff590f6952377fd6f48dd597b2d60dcd3da6dc9269bb2. Adapter d7aae5a5a65b240d0f58d2920941861526a738a76e22b8f9690f69edeb522cf4. Snapshot 018f5f30d380270441f3c59f4469a68c93e65462cbb0903adbb15d851e040a30 across 17 files. Audit 25aa55e840a9ef9436153086d93ebf3bd714e8ddfebf00d17483f75e3cfa4513. Signed rank receipts 9fe26738a8ff65f46c0b86940a0b9335edf60b8a21a386f0b59ecf0f03ef9561.

The independent receipt calculation verified 259,619 directed observations, 105 repeated observations, 10,398 attenuated responses and 108,935 cited and placebo comparisons. Positive unscaled contrasts occurred on 48,972 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.421910, mean placebo minus cited log probability 1.805821, active fraction 0.753265, and mean squared placebo drift 8.042763. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 57,067 observation-conditioned and 51,868 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.100545. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 45661 |
| Derm7pt | 26750 |
| SkinCon | 27127 |
| IU-Xray | 9397 |

## mg4_v2_hybrid_g025 step=600 elapsed=4.287h · 2026-12-23T21:17:11Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 75.37%, with 2 invalid traces and 0 at the token limit. The ranks generated 9,453,573 tokens. Mean update time was 25.42 seconds. Highest policy allocation was 32.90 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c. Snapshot 9e1aefa65188fd6262a0b229cfa73ac4b1ba68a56e831a4e13fa05498f32e154 across 13 files. Audit d7548b5533a6ddf4cbc50cdf62af055bf78c31be21e840393d6bbfb243eb2ed6. Signed rank receipts c671274b1682788512d9d16a21c4915ccb630d7b4df7c4e8a2a00a0156724c44.

The independent receipt calculation verified 260,062 directed observations, 106 repeated observations, 10,405 attenuated responses and 109,149 cited and placebo comparisons. Positive unscaled contrasts occurred on 49,056 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.421927, mean placebo minus cited log probability 1.804876, active fraction 0.753264, and mean squared placebo drift 8.038062. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 57,189 observation-conditioned and 51,960 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.100545. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 45753 |
| Derm7pt | 26808 |
| SkinCon | 27175 |
| IU-Xray | 9413 |

## Start mg4_v2_hybrid_g025 clinical evaluation · 2026-12-23T21:17:36Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_v2_hybrid_g025. Adapter SHA-256 is 07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c.

## Pin six MedGemma development adapters · 2026-12-23T21:17:56Z

Six step-600 adapters are committed under 138639d1d8e4205ee1b4a4a323ca84563ba55fa34a122063998cf8bacb0394c6. All will receive the same 1,840 screened development questions. Neither a score nor a prediction determined the roster.

| Policy | Adapter SHA-256 |
| --- | ---: |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| mg4_occlusion_acl_v2 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |
| mg4_cfbind_obs_g015_v3 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c |
| mg4_v2_obs_g045 | 7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d |
| mg4_v2_hybrid_g025 | 07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c |

## Verify first answers for mg4_v2_hybrid_g025 · 2026-12-23T21:44:47Z

MedGemma-4B with CausalDDx-v2-hybrid-025-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 166 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 79 | 10.63 | 18.58 | 6.83 | 7.92 | — | — |
| Derm7pt | structured | 395 | 0 | 67.59 | 53.52 | 46.79 | 46.53 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 67.59 | 53.52 | 46.79 | 46.53 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 78.77 | — | 44.28 | — | 91.24 | 49.96 |
| Derm7pt checklist | structured | 2765 | 0 | 79.49 | — | 44.25 | — | 91.67 | 51.74 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.49 | — | 44.25 | — | 91.67 | 51.74 |
| SkinCon | raw | 31008 | 0 | 92.63 | — | 27.18 | — | 93.34 | 59.11 |
| SkinCon | structured | 31008 | 0 | 92.52 | — | 27.20 | — | 93.24 | 58.67 |
| SkinCon | structured-closed-retry | 31008 | 0 | 92.52 | — | 27.20 | — | 93.24 | 58.67 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 56.33 | — | 99.28 | 86.60 |
| IU-Xray | structured | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| MedThinkVQA | raw | 720 | 82 | 35.42 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.19 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.19 | — | — | — | — | — |
| DDI | raw | 656 | 1 | 73.93 | 50.00 | 42.54 | 0.00 | — | — |
| DDI V–VI | raw | 207 | 0 | 76.81 | 50.00 | 43.44 | 0.00 | — | — |
| DDI | structured | 656 | 0 | 68.29 | 63.03 | 61.83 | 52.05 | — | — |
| DDI V–VI | structured | 207 | 0 | 68.12 | 58.88 | 58.15 | 41.67 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 68.29 | 63.03 | 61.83 | 52.05 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 68.12 | 58.88 | 58.15 | 41.67 | — | — |
| Fitzpatrick17k | raw | 3000 | 4 | 50.00 | 50.00 | 33.41 | 0.07 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 73.73 | 73.73 | 73.28 | 60.73 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 73.73 | 73.73 | 73.28 | 60.73 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 5.551e-17 before rounding. Adapter 07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c. Prediction set d64e3cce7675b7b2816c7493114b1dbb93ce66c4b39579bd357cd0eae99784a4. Clinical replay e788ff4e190b43a008fb42d852ada65c663aacf0a189f406460633cc3c72fc16.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 6b7068ba0dc3fbaef777dbcdaea6471da051ea7827c14276d8e2d217c48ac3d5 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 29359ae8c0073130ba979432a885cb9f32daafe4e0ed0916ca102af55f6ed277 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 47598c335fd8556d9a3ad16271f40071db6bf396bbddb3c1fbfada827b7504ea | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | d59ddbc865342b56f95cd9a353040274e7eba5d052aadaa5d8506c11720d75a2 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 07972c974de7ba0645ef6a071b2826d09aa1b17de1ef1391f4c2976d9361eb62 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 157e0e01b63c8492560ad11f3684435746bd3fdff322c3f676a09a8934b0e3e7 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 732ebb488ac5e5fa1144b8dae0a9c32c242dcb022c0739e1cf142c76d8c9fd86 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_v2_direct_g045 · 2026-12-23T21:45:11Z

The 70-hour guard registered q9_v2_direct_g045 at 2026-12-23T21:45:09.026727+00:00 with registered training source cebc560fd1411f5bc38b71b84d5f073b73b95a6e. The launch revision is dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for mg4_v2_hybrid_g025 · 2026-12-23T21:45:41Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 bbea6c5c6b79e7502fa9bbcbd8524f50f291d80d1a3778127a4bfa2624b082bd.

### mg4_v2_hybrid_g025 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.59 | 69.62 | -2.03 [-5.06, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 53.52 | 55.62 | -2.10 [-8.17, +3.99] |
| Derm7pt | Macro F1 | 395 | 395 | 46.79 | 54.40 | -7.61 [-13.22, -1.68] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 52.48 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.74 | 54.26 | -2.52 [-4.60, -0.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 91.19 | +0.48 [-0.43, +1.41] |
| SkinCon | Positive F1 | 31008 | 644 | 58.67 | 59.97 | -1.30 [-1.83, -0.77] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 93.55 | -0.31 [-0.45, -0.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.39 | 62.92 | -0.54 [-1.07, -0.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.69 | 92.70 | -0.01 [-0.15, +0.13] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 23.51 | 25.85 | -2.34 [-4.40, -0.13] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.23 | 96.64 | -1.42 [-1.78, -1.08] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 44.31 | -1.11 [-3.19, +0.97] |
| DDI | Acc | 656 | 656 | 68.29 | 66.16 | +2.13 [-0.91, +5.18] |
| DDI | BAcc | 656 | 656 | 63.03 | 61.97 | +1.06 [-2.54, +4.57] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 53.22 | -1.17 [-7.45, +4.93] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-1.45, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 58.88 | 54.91 | +3.97 [-3.24, +11.19] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 37.50 | +4.17 [-8.89, +17.39] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 73.73 | 76.77 | -3.03 [-4.33, -1.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 73.73 | 76.77 | -3.03 [-4.34, -1.73] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.73 | 66.47 | -5.73 [-7.83, -3.64] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 10.63 | 0.76 | +9.87 [+8.10, +11.65] |
| Derm7pt | BAcc | 395 | 395 | 18.58 | 1.65 | +16.94 [+13.24, +19.98] |
| Derm7pt | Macro F1 | 395 | 395 | 6.83 | 2.88 | +3.95 [-0.51, +7.42] |
| Derm7pt | Sensitivity | 395 | 395 | 7.92 | 1.98 | +5.94 [+0.99, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 49.96 | 56.15 | -6.19 [-8.78, -3.72] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.24 | 88.82 | +2.42 [+1.31, +3.53] |
| SkinCon | Positive F1 | 31008 | 644 | 59.11 | 58.12 | +0.99 [+0.42, +1.56] |
| SkinCon | Specificity | 31008 | 644 | 93.34 | 92.71 | +0.63 [+0.48, +0.78] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.12 | 60.76 | +1.35 [+0.78, +1.92] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.55 | 91.67 | +0.88 [+0.71, +1.05] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.83 | 27.13 | -0.30 [-2.38, +1.85] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 96.47 | -0.29 [-0.54, -0.02] |
| IU-Xray | Positive F1 | 607 | 338 | 86.60 | 85.71 | +0.88 [+0.00, +3.07] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 35.42 | 18.89 | +16.53 [+13.19, +19.86] |
| DDI | Acc | 656 | 656 | 73.93 | 57.77 | +16.16 [+12.50, +19.97] |
| DDI | BAcc | 656 | 656 | 50.00 | 45.32 | +4.68 [+1.12, +8.24] |
| DDI | Sensitivity | 656 | 656 | 0.00 | 19.30 | -19.30 [-25.32, -13.45] |
| DDI-V-VI | Acc | 207 | 207 | 76.81 | 54.11 | +22.71 [+15.46, +29.95] |
| DDI-V-VI | BAcc | 207 | 207 | 50.00 | 43.22 | +6.78 [-0.50, +13.53] |
| DDI-V-VI | Sensitivity | 207 | 207 | 0.00 | 22.92 | -22.92 [-35.42, -11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 50.00 | 54.73 | -4.73 [-6.50, -2.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 50.00 | 54.73 | -4.73 [-6.29, -3.18] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 0.07 | 29.93 | -29.87 [-32.16, -27.59] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.59 | 69.62 | -2.03 [-5.06, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 53.52 | 55.62 | -2.10 [-8.17, +3.99] |
| Derm7pt | Macro F1 | 395 | 395 | 46.79 | 54.40 | -7.61 [-13.22, -1.68] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 52.48 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.74 | 54.26 | -2.52 [-4.60, -0.56] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 91.19 | +0.48 [-0.43, +1.41] |
| SkinCon | Positive F1 | 31008 | 644 | 58.67 | 59.97 | -1.30 [-1.83, -0.77] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 93.55 | -0.31 [-0.45, -0.18] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.39 | 62.92 | -0.54 [-1.07, -0.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.69 | 92.70 | -0.01 [-0.15, +0.13] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 23.51 | 25.85 | -2.34 [-4.40, -0.13] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.23 | 96.64 | -1.42 [-1.78, -1.08] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 44.31 | -1.11 [-3.19, +0.97] |
| DDI | Acc | 656 | 656 | 68.29 | 66.16 | +2.13 [-0.91, +5.18] |
| DDI | BAcc | 656 | 656 | 63.03 | 61.97 | +1.06 [-2.54, +4.57] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 53.22 | -1.17 [-7.45, +4.93] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-1.45, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 58.88 | 54.91 | +3.97 [-3.24, +11.19] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 37.50 | +4.17 [-8.89, +17.39] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 73.73 | 76.77 | -3.03 [-4.33, -1.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 73.73 | 76.77 | -3.03 [-4.34, -1.73] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.73 | 66.47 | -5.73 [-7.83, -3.64] |

### mg4_v2_hybrid_g025 minus mg4_sonly_ont_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.59 | 70.63 | -3.04 [-5.82, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 53.52 | 58.05 | -4.53 [-10.66, +1.80] |
| Derm7pt | Macro F1 | 395 | 395 | 46.79 | 57.41 | -10.61 [-16.08, -4.64] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 54.46 | -7.92 [-13.86, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.74 | 53.53 | -1.78 [-3.90, +0.33] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 92.64 | -0.97 [-1.81, -0.14] |
| SkinCon | Positive F1 | 31008 | 644 | 58.67 | 49.82 | +8.86 [+8.08, +9.63] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 89.84 | +3.40 [+3.12, +3.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.39 | 63.30 | -0.91 [-1.46, -0.38] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.69 | 93.12 | -0.44 [-0.59, -0.29] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 23.51 | 8.72 | +14.79 [+11.24, +18.24] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.23 | 77.97 | +17.26 [+16.22, +18.33] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 44.31 | -1.11 [-2.92, +0.69] |
| DDI | Acc | 656 | 656 | 68.29 | 64.18 | +4.12 [+1.37, +6.86] |
| DDI | BAcc | 656 | 656 | 63.03 | 61.20 | +1.84 [-1.46, +5.06] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-8.67, +2.82] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-0.48, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 58.88 | 54.19 | +4.70 [-1.82, +11.53] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 35.42 | +6.25 [-6.00, +18.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 73.73 | 76.67 | -2.93 [-4.00, -1.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 73.73 | 76.67 | -2.93 [-3.98, -1.89] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.73 | 67.60 | -6.87 [-8.62, -5.15] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 10.63 | 1.77 | +8.86 [+7.09, +10.63] |
| Derm7pt | BAcc | 395 | 395 | 18.58 | 1.39 | +17.20 [+14.69, +19.50] |
| Derm7pt | Macro F1 | 395 | 395 | 6.83 | 2.52 | +4.31 [+2.47, +6.18] |
| Derm7pt | Sensitivity | 395 | 395 | 7.92 | 6.93 | +0.99 [-3.96, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 49.96 | 54.41 | -4.45 [-6.99, -1.91] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.24 | 90.71 | +0.53 [-0.48, +1.53] |
| SkinCon | Positive F1 | 31008 | 644 | 59.11 | 59.36 | -0.26 [-0.83, +0.34] |
| SkinCon | Specificity | 31008 | 644 | 93.34 | 93.37 | -0.03 [-0.18, +0.11] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.12 | 62.38 | -0.26 [-0.80, +0.28] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.55 | 92.54 | +0.01 [-0.14, +0.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.83 | 25.71 | +1.13 [-1.12, +3.72] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 96.39 | -0.21 [-0.51, +0.10] |
| IU-Xray | Positive F1 | 607 | 338 | 86.60 | 85.42 | +1.18 [+0.00, +4.14] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 35.42 | 19.03 | +16.39 [+12.92, +19.86] |
| DDI | Acc | 656 | 656 | 73.93 | 68.29 | +5.64 [+2.90, +8.54] |
| DDI | BAcc | 656 | 656 | 50.00 | 51.30 | -1.30 [-4.44, +1.73] |
| DDI | Sensitivity | 656 | 656 | 0.00 | 15.79 | -15.79 [-21.38, -10.49] |
| DDI-V-VI | Acc | 207 | 207 | 76.81 | 66.67 | +10.14 [+4.83, +15.46] |
| DDI-V-VI | BAcc | 207 | 207 | 50.00 | 48.49 | +1.51 [-4.47, +7.01] |
| DDI-V-VI | Sensitivity | 207 | 207 | 0.00 | 14.58 | -14.58 [-25.49, -5.41] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 50.00 | 57.03 | -7.03 [-8.60, -5.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 50.00 | 57.03 | -7.03 [-8.44, -5.62] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 0.07 | 27.07 | -27.00 [-29.23, -24.77] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.59 | 70.63 | -3.04 [-5.82, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 53.52 | 58.05 | -4.53 [-10.66, +1.80] |
| Derm7pt | Macro F1 | 395 | 395 | 46.79 | 57.41 | -10.61 [-16.08, -4.64] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 54.46 | -7.92 [-13.86, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.74 | 53.53 | -1.78 [-3.90, +0.33] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 92.64 | -0.97 [-1.81, -0.14] |
| SkinCon | Positive F1 | 31008 | 644 | 58.67 | 49.82 | +8.86 [+8.08, +9.63] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 89.84 | +3.40 [+3.12, +3.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.39 | 63.30 | -0.91 [-1.46, -0.38] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.69 | 93.12 | -0.44 [-0.59, -0.29] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 23.51 | 8.72 | +14.79 [+11.24, +18.24] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.23 | 77.97 | +17.26 [+16.22, +18.33] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 44.31 | -1.11 [-2.92, +0.69] |
| DDI | Acc | 656 | 656 | 68.29 | 64.18 | +4.12 [+1.37, +6.86] |
| DDI | BAcc | 656 | 656 | 63.03 | 61.20 | +1.84 [-1.46, +5.06] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 54.97 | -2.92 [-8.67, +2.82] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-0.48, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 58.88 | 54.19 | +4.70 [-1.82, +11.53] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 35.42 | +6.25 [-6.00, +18.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 73.73 | 76.67 | -2.93 [-4.00, -1.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 73.73 | 76.67 | -2.93 [-3.98, -1.89] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.73 | 67.60 | -6.87 [-8.62, -5.15] |

### mg4_v2_hybrid_g025 minus mg4_cfbind_obs_g015_v3

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.59 | 67.85 | -0.25 [-2.78, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 53.52 | 54.42 | -0.91 [-4.67, +3.26] |
| Derm7pt | Macro F1 | 395 | 395 | 46.79 | 46.66 | +0.14 [-2.83, +3.18] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 53.47 | -6.93 [-12.87, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.74 | 52.25 | -0.51 [-1.87, +0.78] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 91.00 | +0.68 [+0.05, +1.38] |
| SkinCon | Positive F1 | 31008 | 644 | 58.67 | 57.84 | +0.83 [+0.30, +1.36] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 92.81 | +0.43 [+0.30, +0.57] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.39 | 62.05 | +0.33 [-0.19, +0.88] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.69 | 92.40 | +0.29 [+0.15, +0.43] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 23.51 | 21.44 | +2.07 [+0.38, +3.78] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.23 | 94.27 | +0.95 [+0.59, +1.33] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 44.31 | -1.11 [-2.50, +0.28] |
| DDI | Acc | 656 | 656 | 68.29 | 67.68 | +0.61 [-1.22, +2.44] |
| DDI | BAcc | 656 | 656 | 63.03 | 63.76 | -0.72 [-2.82, +1.27] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 55.56 | -3.51 [-7.19, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 66.67 | +1.45 [-1.45, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 58.88 | 57.21 | +1.67 [-0.65, +4.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 39.58 | +2.08 [+0.00, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 73.73 | 75.23 | -1.50 [-2.20, -0.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 73.73 | 75.23 | -1.50 [-2.22, -0.79] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.73 | 63.67 | -2.93 [-4.14, -1.73] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 10.63 | 18.99 | -8.35 [-10.89, -6.08] |
| Derm7pt | BAcc | 395 | 395 | 18.58 | 26.93 | -8.35 [-11.23, -5.66] |
| Derm7pt | Macro F1 | 395 | 395 | 6.83 | 13.63 | -6.81 [-9.03, -4.64] |
| Derm7pt | Sensitivity | 395 | 395 | 7.92 | 34.65 | -26.73 [-35.64, -18.81] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 49.96 | 51.88 | -1.92 [-3.81, -0.17] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.24 | 88.09 | +3.15 [+2.07, +4.30] |
| SkinCon | Positive F1 | 31008 | 644 | 59.11 | 56.82 | +2.28 [+1.67, +2.91] |
| SkinCon | Specificity | 31008 | 644 | 93.34 | 91.99 | +1.35 [+1.19, +1.51] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.12 | 59.70 | +2.42 [+1.79, +3.06] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.55 | 91.03 | +1.52 [+1.34, +1.70] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.83 | 26.84 | -0.01 [-2.55, +2.46] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 95.47 | +0.72 [+0.43, +1.03] |
| IU-Xray | Positive F1 | 607 | 338 | 86.60 | 86.00 | +0.60 [-2.90, +4.04] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 98.92 | +0.36 [+0.00, +0.90] |
| MedThinkVQA | Acc | 720 | 720 | 35.42 | 35.28 | +0.14 [-2.36, +2.64] |
| DDI | Acc | 656 | 656 | 73.93 | 76.07 | -2.13 [-3.81, -0.46] |
| DDI | BAcc | 656 | 656 | 50.00 | 55.80 | -5.80 [-8.53, -3.26] |
| DDI | Sensitivity | 656 | 656 | 0.00 | 13.45 | -13.45 [-18.78, -8.54] |
| DDI-V-VI | Acc | 207 | 207 | 76.81 | 78.26 | -1.45 [-4.83, +1.93] |
| DDI-V-VI | BAcc | 207 | 207 | 50.00 | 57.49 | -7.49 [-13.64, -2.13] |
| DDI-V-VI | Sensitivity | 207 | 207 | 0.00 | 18.75 | -18.75 [-30.77, -8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 50.00 | 55.70 | -5.70 [-6.83, -4.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 50.00 | 55.70 | -5.70 [-6.79, -4.61] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 0.07 | 16.47 | -16.40 [-18.26, -14.58] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.59 | 67.85 | -0.25 [-2.78, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 53.52 | 54.42 | -0.91 [-4.67, +3.26] |
| Derm7pt | Macro F1 | 395 | 395 | 46.79 | 46.66 | +0.14 [-2.83, +3.18] |
| Derm7pt | Sensitivity | 395 | 395 | 46.53 | 53.47 | -6.93 [-12.87, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.74 | 52.25 | -0.51 [-1.87, +0.78] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 91.00 | +0.68 [+0.05, +1.38] |
| SkinCon | Positive F1 | 31008 | 644 | 58.67 | 57.84 | +0.83 [+0.30, +1.36] |
| SkinCon | Specificity | 31008 | 644 | 93.24 | 92.81 | +0.43 [+0.30, +0.57] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.39 | 62.05 | +0.33 [-0.19, +0.88] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.69 | 92.40 | +0.29 [+0.15, +0.43] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 23.51 | 21.44 | +2.07 [+0.38, +3.78] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.23 | 94.27 | +0.95 [+0.59, +1.33] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.19 | 44.31 | -1.11 [-2.50, +0.28] |
| DDI | Acc | 656 | 656 | 68.29 | 67.68 | +0.61 [-1.22, +2.44] |
| DDI | BAcc | 656 | 656 | 63.03 | 63.76 | -0.72 [-2.82, +1.27] |
| DDI | Sensitivity | 656 | 656 | 52.05 | 55.56 | -3.51 [-7.19, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 66.67 | +1.45 [-1.45, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 58.88 | 57.21 | +1.67 [-0.65, +4.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 41.67 | 39.58 | +2.08 [+0.00, +7.14] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 73.73 | 75.23 | -1.50 [-2.20, -0.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 73.73 | 75.23 | -1.50 [-2.22, -0.79] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 60.73 | 63.67 | -2.93 [-4.14, -1.73] |

## q9_v2_direct_g045 step=3 elapsed=0.104h · 2026-12-23T21:52:19Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,518 tokens. Mean update time was 52.23 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter de0513d6abc44876dda55530638521d2b4bf15fb6868a1cebc78ac2db9c56146. Snapshot 8e3236d523b06521a1b4d99972b109b0ed71e96002f5c3dad699a03ff730f067 across 17 files. Audit 6d4007c775885ed23d1b792834f2b4c4261d37838e1b40ba0903427269bf8892. Signed rank receipts d88ea27f96506d308fd300a15536c7a6f620188b67e3ac8ebbee97fd2570b816.

The independent receipt calculation verified 1,275 directed observations, 0 repeated observations, 47 attenuated responses and 571 cited and placebo comparisons. Positive unscaled contrasts occurred on 425 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.311053, mean placebo minus cited log probability 0.542762, active fraction 0.690088, and mean squared placebo drift 0.197638. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 571 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 4.65498e-05. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 249 |
| Derm7pt | 140 |
| SkinCon | 134 |
| IU-Xray | 48 |

## q9_v2_direct_g045 step=83 elapsed=0.582h · 2026-12-23T22:21:00Z

Verified 83 optimizer updates and 21,248 sampled responses. Mean training accuracy was 78.33%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,263,292 tokens. Mean update time was 22.60 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5c2bc7487450caa23ba4300444b6baa2ff0517f6f03506d856c07873a6dc6a94. Adapter bdf04c96b7251ae83dca564117d26749557a1a5bd6572f4df66b4f482f1496cc. Snapshot f6286567a20c9b600df2360e12b63e2f5a1be9a10f345eba0b39e77bfeade2da across 17 files. Audit 0321254313cf9908657a4373774f79960cc60eb5356b02edafcd4ed41e33c474. Signed rank receipts b96752a15e411a5e3a106ad26057c4e932e1c731b70d2b66f550bcf14ad1f72c.

The independent receipt calculation verified 34,364 directed observations, 3 repeated observations, 1,256 attenuated responses and 14,989 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,869 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.265994, mean placebo minus cited log probability 1.074020, active fraction 0.535168, and mean squared placebo drift 0.220074. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 14,989 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00304149. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 5913 |
| Derm7pt | 4019 |
| SkinCon | 3745 |
| IU-Xray | 1312 |

## q9_v2_direct_g045 step=162 elapsed=1.058h · 2026-12-23T22:49:30Z

Verified 162 optimizer updates and 41,472 sampled responses. Mean training accuracy was 79.35%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,465,426 tokens. Mean update time was 22.15 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 25d6ce740be9a452f4cb24a6b88d950eae28db0413129e1b86c223fcb56e099a. Adapter 0fc445102924945b0fc7a373fd43e63b5e62527a3c2a05a53c0ac5be01d72c15. Snapshot 6008622681fff58da371b07802e83b814e4615c28f4db6eee14177ad1c2f52ab across 17 files. Audit 297d82750116fae405bd3bdb105af34bf7562ce092d2bff5c8fceb16a1edb58e. Signed rank receipts f478a38c13d35ff99ae97ead92b3df6d54ce845409846d9d2a9ffb91900cf454.

The independent receipt calculation verified 66,954 directed observations, 6 repeated observations, 2,098 attenuated responses and 29,788 cited and placebo comparisons. Positive unscaled contrasts occurred on 24,081 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.259211, mean placebo minus cited log probability 1.450564, active fraction 0.481986, and mean squared placebo drift 0.319103. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 29,788 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00646184. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 11726 |
| Derm7pt | 8136 |
| SkinCon | 7356 |
| IU-Xray | 2570 |

## q9_v2_direct_g045 step=200 elapsed=1.285h · 2026-12-23T23:03:03Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.49%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,045,614 tokens. Mean update time was 22.01 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter b84286505b109e641cbd7bb44a898541547480a11e0832ee31d7d00f53903622. Snapshot 9393de4d450e3b9e86e53b8b9700e5dcf6ca39975c14d510df372ca2fed20760 across 17 files. Audit 95a1afa94db1b201036b399a3561ae43ab374948746f5451d9dc25b55288bfff. Signed rank receipts 4b7fff56bfd408fa3cfe0a4d833e56074e66efedd6dbb929fa83c534c2dbe8f3.

The independent receipt calculation verified 82,680 directed observations, 7 repeated observations, 2,514 attenuated responses and 36,884 cited and placebo comparisons. Positive unscaled contrasts occurred on 29,994 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.251430, mean placebo minus cited log probability 1.500434, active fraction 0.470819, and mean squared placebo drift 0.299985. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 36,884 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00662872. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 14501 |
| Derm7pt | 10116 |
| SkinCon | 9098 |
| IU-Xray | 3169 |

## Measure answer boundary effects in Qwen full-domain training · 2026-12-23T23:04:56Z

On the first 200 Qwen v2 updates, 8,560 of 36,884 eligible pairs had a different token path under the legacy split encoding. All revised pairs used the joint encoding. Of 17,744 finding pairs, 334 assigned at least 0.999 to the training answer under all three inputs. These measurements leave the registered inference protocols unchanged.

This is an exploratory diagnostic on signed training responses. The cutoffs below describe the observed distribution. They do not define a selection rule. At seed 2027 each policy received 6,400 prompt occurrences and 51,200 sampled completions. Each backbone has a historical matched-dose comparison of direct and observation-conditioned training. The realized answers, labels of selected citations, eligible groups and checkpoint trajectories can differ. The two v2 settings also change other training factors. The tables do not isolate an effect of the prefix on a fixed policy.

### Binary finding tasks

The finding tasks are Derm7pt checklist, SkinCon and IU-Xray. Focus match requires that the single chosen observation has both the concept asked about and its reference sign. A score is the exponential of the summed log probabilities of the training answer tokens after the supplied prefix, without a closing tag or normalization over alternatives. The high column requires this score to be at least 0.999 for intact, cited and control inputs. Zero means that all three stored log probabilities are zero at recorded precision. The second high count uses the separate no-gradient scoring pass with its own batching. Equal edited scores can coexist with an open hinge. The records alone cannot establish the gradient magnitude at any layer.

| Policy | λ binding | Pairs | Focus match | High on all three | All logs zero | Edited logs equal | Below margin and cap | High on separate pass |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_v2_direct_g045 | 0.045 | 17,744 | 17,744 | 334/17,744 (1.882%) | 0 | 0 | 2,658 | 333 |

### All training tasks

Low requires all three scores at most 0.001. The raw combined loss must be strictly below the cap and the placebo minus cited log-probability gap strictly below the margin to count as below both. A cap discrepancy means that the no-gradient and update passes disagree about exceeding the cap on the same pair. The update pass supplies the actual training loss. The signed replay reconciles that loss, the open-hinge test before the cap and the mean squared placebo shift at every optimizer step.

| Policy | Pairs | Absent | Below margin | Below both | High and below both | Low | At cap | Over cap | Cap discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_v2_direct_g045 | 36,884 | 16,653 | 17,348 | 15,331 | 1,350 | 1,334 | 0 | 2,593 | 91 |

The following table decomposes the step-mean squared shift of the placebo log probability relative to the intact one. Each step has equal weight and repeated pairs keep their multiplicity. Large means an absolute change greater than 5 log-probability units. Every such pair exceeded its combined-loss cap. The repeat count additionally requires an absolute shift above 5 in the same direction on the separate pass. The two share columns refer to contributions to the squared shift. The objective itself uses a bounded Smooth L1 anchor plus a hinge.

| Policy | Mean squared shift | Large | Repeated large | Share from large | Share from over-cap | Mean bounded loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_v2_direct_g045 | 0.29999 | 69 | 66 | 26.488% | 91.808% | 0.251430 |

| Policy | Steps | Pairs | Mean squared shift | Large | Over cap | Share from large | Share from over-cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_v2_direct_g045 | 1–50 | 8,940 | 0.1604 | 3 | 508 | 9.327% | 87.030% |
| q9_v2_direct_g045 | 51–100 | 9,183 | 0.2900 | 20 | 617 | 29.883% | 91.760% |
| q9_v2_direct_g045 | 101–150 | 9,438 | 0.3369 | 16 | 787 | 21.434% | 90.727% |
| q9_v2_direct_g045 | 151–200 | 9,323 | 0.4126 | 30 | 681 | 34.899% | 94.581% |

### Tokenization at the training answer boundary

The legacy arms encode the opening tag and label separately. The three amended arms use the joint path. In these tables a changed boundary counts the difference between these two encodings, even where the training run already used the corrected path. For the conditioning marker with and without its leading newline the equality test gave identical results. A boundary change denotes different token IDs when encoding the two strings jointly. This distinction can affect the scored answer path. It does not demonstrate an error in the decoded text or a change in a first-answer label. The prespecified C2 likelihood calculation already tokenizes complete canonical strings jointly.

| Policy | Derm1M choice occurrences | Changed boundary | Occurrences paired | Choice pairs | Choice pairs changed | All pairs changed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_v2_direct_g045 | 1,200 | 1,200 | 1,159 | 7,207 | 7,207 | 8,560/36,884 (23.208%) |

| Policy | Source and format | Pairs | Absent | High | All logs zero | Low | Below both | Over cap | Boundary change | Share of squared shift |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_v2_direct_g045 | Derm1M/disease | 878 | 0 | 0 | 0 | 89 | 201 | 419 | 163 | 17.949% |
| q9_v2_direct_g045 | Derm1M/choice | 7,207 | 0 | 943 | 0 | 511 | 5,864 | 690 | 7,207 | 31.355% |
| q9_v2_direct_g045 | Derm1M/risk | 6,416 | 0 | 0 | 0 | 734 | 3,073 | 897 | 1,190 | 33.020% |
| q9_v2_direct_g045 | Derm7pt/disease | 4,639 | 3,324 | 73 | 0 | 0 | 3,535 | 413 | 0 | 8.106% |
| q9_v2_direct_g045 | Derm7pt/finding | 5,477 | 4,461 | 0 | 0 | 0 | 906 | 26 | 0 | 0.605% |
| q9_v2_direct_g045 | SkinCon/finding | 9,098 | 6,142 | 291 | 0 | 0 | 1,317 | 110 | 0 | 5.779% |
| q9_v2_direct_g045 | IU-Xray/finding | 3,169 | 2,726 | 43 | 0 | 0 | 435 | 38 | 0 | 3.185% |

Code dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Training audit f7599b98754155f6d747971dd53eb52851feb68c001452dbf7d26c1128b67fc2. Ordered prompt digest e6c78f4831c0c844510de53eaf08e63574a52612a30fd319b16d74bb0b4661c2. MedGemma receipt a4d0cc3b9132aa8eafddb8e3061c469f7eeedc173321a9308d370be88e51f47b. Qwen receipt 5387460cc446f407cd459e98da6e151517c787695c40169447c7d16e2809f6c3. A second guarded pass reproduced both files byte for byte.

## q9_v2_direct_g045 step=279 elapsed=1.763h · 2026-12-23T23:31:46Z

Verified 279 optimizer updates and 71,424 sampled responses. Mean training accuracy was 79.81%, with 2 invalid traces and 0 at the token limit. The ranks generated 4,261,493 tokens. Mean update time was 21.94 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 768465b01c9bc66a9871f8fd6ced9974c9689b1abec49f041cc059fe50706502. Adapter 6ba9baee300ab060c3d07ead37131d5a9067437cc8af148c9a220fce8a453440. Snapshot 770ed2ba5ab3d3cfdd6c69b751fc1020d8ba4c1b3c3dea38e9a35b6de8640ba4 across 17 files. Audit 289c1c2c96670ebb9853b2b6c6eca9a86e0cdeca596c2ba384a2bf0d9acb8067. Signed rank receipts c2d973099b1f3ac9dc74548979277083258631785023a1e4bc4f3bd94c3fce16.

The independent receipt calculation verified 115,751 directed observations, 15 repeated observations, 3,266 attenuated responses and 51,938 cited and placebo comparisons. Positive unscaled contrasts occurred on 43,087 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.234558, mean placebo minus cited log probability 1.671264, active fraction 0.434458, and mean squared placebo drift 0.295521. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 51,938 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0116153. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 20382 |
| Derm7pt | 14370 |
| SkinCon | 12753 |
| IU-Xray | 4433 |

## q9_v2_direct_g045 step=357 elapsed=2.236h · 2026-12-24T00:00:15Z

Verified 357 optimizer updates and 91,392 sampled responses. Mean training accuracy was 80.14%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,466,659 tokens. Mean update time was 21.91 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 209957949d641353b3fbb72dccb5665330af72480ee56e9a5cc7d186ef73941b. Adapter 6b3226544105809de0128d21bac906c306846706b4ee5f3474d1c4e7ff7abd55. Snapshot cbb618ef399104bbdc084953bd894ed4d60f55c91b3d7820a8b285dc806a1678 across 17 files. Audit f22b3873071120c3982f6485432e6992d24aace1fc19581662f2aaaa31be2378. Signed rank receipts 5ff6cfb41c4d1c8ca3d23eaabf624d03e6d15b58cbebd5ea47bebcbb8d85bc8e.

The independent receipt calculation verified 148,464 directed observations, 18 repeated observations, 3,862 attenuated responses and 67,018 cited and placebo comparisons. Positive unscaled contrasts occurred on 56,551 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.219326, mean placebo minus cited log probability 1.887031, active fraction 0.400944, and mean squared placebo drift 0.308998. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 67,018 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0136449. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 26400 |
| Derm7pt | 18642 |
| SkinCon | 16303 |
| IU-Xray | 5673 |

## q9_v2_direct_g045 step=400 elapsed=2.502h · 2026-12-24T00:16:08Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.41%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,131,304 tokens. Mean update time was 21.95 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter d01762cc1044e24578cba2ca86e634d9da4fdab2dcfef5664ad5f2d10938d03d. Snapshot bbe9959710a025514ee74919eebacac3125259e7f5a0ae267f2f188eb5fa3719 across 17 files. Audit c8579f701cef3277ab53301846749540f6d6e66556c9d0038d3a308c59554f73. Signed rank receipts e5a28fba2b5be633455454aa2abf5c0f7f51b8a42e7f3ebf5527d3d52ca47e9c.

The independent receipt calculation verified 166,534 directed observations, 21 repeated observations, 4,214 attenuated responses and 75,504 cited and placebo comparisons. Positive unscaled contrasts occurred on 64,228 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.212818, mean placebo minus cited log probability 1.983137, active fraction 0.385688, and mean squared placebo drift 0.329368. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 75,504 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0151669. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 29869 |
| Derm7pt | 20999 |
| SkinCon | 18276 |
| IU-Xray | 6360 |

## q9_v2_direct_g045 step=479 elapsed=2.977h · 2026-12-24T00:44:56Z

Verified 479 optimizer updates and 122,624 sampled responses. Mean training accuracy was 80.80%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,338,564 tokens. Mean update time was 21.89 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 594346899c1becba0882e584f0bf952fb7fff655e9c25efe2742edc4702c6541. Adapter a3c9d775f3e5fb5a37bfb494e909bd2f7a42237718e8684841dc56eb151e0f4d. Snapshot 783ae71c9ab81b3af2bed3098905be305c8ff0d909a2bf5927b9c2e6230adc34 across 17 files. Audit c15e8e77390a894f8ce88a32ee05b1301c6dcdd1bbac13b476bbee5546f08842. Signed rank receipts 7ebd0141d628fcb4e85ccba5328be95f4683a78af8d67538cfaa748dc4b2392b.

The independent receipt calculation verified 199,088 directed observations, 27 repeated observations, 4,765 attenuated responses and 91,104 cited and placebo comparisons. Positive unscaled contrasts occurred on 78,313 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.203799, mean placebo minus cited log probability 2.176210, active fraction 0.363708, and mean squared placebo drift 0.378905. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 91,104 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0254213. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 36040 |
| Derm7pt | 25499 |
| SkinCon | 21961 |
| IU-Xray | 7604 |

## q9_v2_direct_g045 step=557 elapsed=3.452h · 2026-12-24T01:13:12Z

Verified 557 optimizer updates and 142,592 sampled responses. Mean training accuracy was 81.11%, with 7 invalid traces and 0 at the token limit. The ranks generated 8,530,451 tokens. Mean update time was 21.90 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 357065e05b257104c245316dcdec97e913d2be274e82b87a60e4afaef0b0e27c. Adapter 1dd300bb441bab94733650bc91cf2702bebb54ab28cad8fffdadf672e78765d5. Snapshot a089a7b15db32990b8e1ae4d9c9f1403aba563c669f586980fe8b63aaf9a2ed2 across 17 files. Audit 7f3455aa4bd3c165516516bea9a6dbdf7e23a5e98f634a89e47dd7508d95db78. Signed rank receipts 0dfbb9be71a71f51b6d7ed8a034676ada4a95b2ac3e77795b0769117892ac19e.

The independent receipt calculation verified 231,117 directed observations, 30 repeated observations, 5,235 attenuated responses and 106,512 cited and placebo comparisons. Positive unscaled contrasts occurred on 92,355 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.195215, mean placebo minus cited log probability 2.307549, active fraction 0.344421, and mean squared placebo drift 0.388742. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 106,512 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.071505. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 42218 |
| Derm7pt | 29860 |
| SkinCon | 25599 |
| IU-Xray | 8835 |

## q9_v2_direct_g045 step=600 elapsed=3.712h · 2026-12-24T01:28:48Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.34%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,179,425 tokens. Mean update time was 21.88 seconds. Highest policy allocation was 42.59 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23. Snapshot 62cf8faffe308d9423006f62ac0a2cbab77ff19d033e55b81cd0582c38fc1697 across 13 files. Audit 7daebe82c8736d1cdee1c17916be0b646ae9eb3313706ba32948ef646ae853df. Signed rank receipts 2b4bdd863e59991e224999d512d9d026d6504e0ebee554a79f34a6bd4b443d9c.

The independent receipt calculation verified 248,384 directed observations, 30 repeated observations, 5,444 attenuated responses and 115,075 cited and placebo comparisons. Positive unscaled contrasts occurred on 100,131 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.191762, mean placebo minus cited log probability 2.361684, active fraction 0.337039, and mean squared placebo drift 0.393608. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 115,075 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.071505. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 45587 |
| Derm7pt | 32367 |
| SkinCon | 27607 |
| IU-Xray | 9514 |

## Start q9_v2_direct_g045 clinical evaluation · 2026-12-24T01:29:11Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_v2_direct_g045. Adapter SHA-256 is aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23.

## Verify the frozen training contrast for q9 · 2026-12-24T01:30:47Z

Matched 265 of 265 assigned pairs from 36 binary prompt occurrences, out of 96 scheduled prompts and 768 responses from q9_v2_direct_g045. Exclusions due to unusable observation text total 0. All step-200 adapters and queue checksums, the complete training receipt digest and the selected visual cache shards passed two CPU checks.

Binding SHA-256 375ab30bd182dd12ecc45ce67e08ee7bbc04bc76ecb139200cff324879cee0d1. Matched sample SHA-256 3882eb2b84cbb78006cf424b1fba9284e6a2eb6b9c4619df65116a80b2739933. Input features SHA-256 aedb80f9752f2c61847710453cb0147c77905cd6ba60fe762c1c7ade20cd6713. Counts {"assigned": 265, "finding_prompts": 36, "finding_responses": 288, "included": 265, "responses": 768}.

## Compare matched training prefixes on six frozen policies · 2026-12-24T01:46:25Z

Three frozen step-200 policies per backbone scored the same paired edits within that backbone. All visual tensor hashes match within backbone. On the v2 anchor policies, case-mean changes in the L1 norm at the edited answer logits were -0.15171 [-0.30015, -0.036359] on MedGemma and -0.15395 [-0.2809, -0.05217] on Qwen. These exploratory training diagnostics do not establish a change in model parameters or clinical accuracy.

All paired cells show direct / observation, and differences show observation minus direct with paired 95% case bootstrap intervals. Each training case has equal weight in means. High means that the exponentiated gold sequence log sum reached 0.999 for all three views. The unscaled derivative norm is with respect to the FP32 answer logits of the two edited views only. The prefix manipulation changes both content and position. Only correctly answered training rollouts with assigned interventions enter. These are descriptive intervals without multiplicity adjustment.

| Backbone | Pairs | Matching question and sign | Citation in domain | Outside |
| --- | ---: | ---: | ---: | ---: |
| mg4 | 243 | 243 | 235 | 8 |
| q9 | 265 | 265 | 257 | 8 |

| Policy | Target | Cases | Pairs | High | Δ high | Gradient L1 | Δ gradient L1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | all | 34 | 243 | 0.029412 / 0.97059 | +0.94118 [+0.85294, +1] | 0.33122 / 0.00021479 | -0.331 [-0.54166, -0.16194] |
| mg4_cfbind_g015_v2 | present | 13 | 88 | 0 / 0.92308 | +0.92308 [+0.76923, +1] | 0.65933 / 0.00055394 | -0.65878 [-1.098, -0.29365] |
| mg4_cfbind_g015_v2 | absent | 21 | 155 | 0.047619 / 1 | +0.95238 [+0.85714, +1] | 0.1281 / 4.842e-06 | -0.1281 [-0.24933, -0.044278] |
| mg4_cfbind_obs_g015_v3 | all | 34 | 243 | 0.36064 / 1 | +0.63936 [+0.47479, +0.79622] | 0.13307 / 2.3096e-16 | -0.13307 [-0.30821, -0.012695] |
| mg4_cfbind_obs_g015_v3 | present | 13 | 88 | 0.63553 / 1 | +0.36447 [+0.1337, +0.62088] | 0.30372 / 7.2137e-17 | -0.30372 [-0.71999, -0.0042158] |
| mg4_cfbind_obs_g015_v3 | absent | 21 | 155 | 0.19048 / 1 | +0.80952 [+0.61905, +0.95238] | 0.027423 / 3.2928e-16 | -0.027423 [-0.061761, -0.0032667] |
| mg4_v2_obs_g045 | all | 34 | 243 | 0.44118 / 0.87658 | +0.4354 [+0.19853, +0.65231] | 0.16386 / 0.012147 | -0.15171 [-0.30015, -0.036359] |
| mg4_v2_obs_g045 | present | 13 | 88 | 1 / 0.69643 | -0.30357 [-0.53571, -0.096154] | 8.1193e-07 / 0.031105 | +0.031105 [+0.0015208, +0.071207] |
| mg4_v2_obs_g045 | absent | 21 | 155 | 0.095238 / 0.9881 | +0.89286 [+0.75, +1] | 0.2653 / 0.0004104 | -0.26489 [-0.4898, -0.091844] |
| q9_cfbind_g045_v2 | all | 34 | 265 | 0.014706 / 0.94118 | +0.92647 [+0.83824, +1] | 0.12868 / 0.00031546 | -0.12836 [-0.27305, -0.027378] |
| q9_cfbind_g045_v2 | present | 13 | 106 | 0.038462 / 0.92308 | +0.88462 [+0.69231, +1] | 0.14998 / 0.00034885 | -0.14963 [-0.33783, -0.021871] |
| q9_cfbind_g045_v2 | absent | 21 | 159 | 0 / 0.95238 | +0.95238 [+0.85714, +1] | 0.11549 / 0.00029479 | -0.11519 [-0.30849, -0.0085011] |
| q9_cfbind_obs_g045_v3 | all | 34 | 265 | 0 / 0 | +0 [+0, +0] | 0.14135 / 0.27736 | +0.13601 [+0.04845, +0.24094] |
| q9_cfbind_obs_g045_v3 | present | 13 | 106 | 0 / 0 | +0 [+0, +0] | 0.27057 / 0.44687 | +0.1763 [+0.068963, +0.30832] |
| q9_cfbind_obs_g045_v3 | absent | 21 | 159 | 0 / 0 | +0 [+0, +0] | 0.061362 / 0.17243 | +0.11106 [-0.0051702, +0.26767] |
| q9_v2_direct_g045 | all | 34 | 265 | 0 / 0.94118 | +0.94118 [+0.85294, +1] | 0.15443 / 0.0004766 | -0.15395 [-0.2809, -0.05217] |
| q9_v2_direct_g045 | present | 13 | 106 | 0 / 0.92308 | +0.92308 [+0.76923, +1] | 0.24054 / 0.00071725 | -0.23983 [-0.44762, -0.058318] |
| q9_v2_direct_g045 | absent | 21 | 159 | 0 / 0.95238 | +0.95238 [+0.85714, +1] | 0.10111 / 0.00032762 | -0.10079 [-0.25416, -0.012859] |

The next table uses raw response counts. Open counts hinges below the raw loss cap. Capped counts losses strictly above it before clipping. Exact zero denotes all three recorded log sums equal to zero.

| Policy | Target | High | Open | Capped | Zero gradient | Exact zero |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | all | 8 / 237 | 148 / 243 | 0 / 0 | 0 / 0 | 0 / 0 |
| mg4_cfbind_g015_v2 | present | 0 / 82 | 73 / 88 | 0 / 0 | 0 / 0 | 0 / 0 |
| mg4_cfbind_g015_v2 | absent | 8 / 155 | 75 / 155 | 0 / 0 | 0 / 0 | 0 / 0 |
| mg4_cfbind_obs_g015_v3 | all | 100 / 243 | 163 / 243 | 1 / 0 | 27 / 0 | 47 / 243 |
| mg4_cfbind_obs_g015_v3 | present | 68 / 88 | 88 / 88 | 0 / 0 | 0 / 0 | 39 / 88 |
| mg4_cfbind_obs_g015_v3 | absent | 32 / 155 | 75 / 155 | 1 / 0 | 27 / 0 | 8 / 155 |
| mg4_v2_obs_g045 | all | 104 / 214 | 104 / 241 | 53 / 2 | 91 / 2 | 98 / 22 |
| mg4_v2_obs_g045 | present | 88 / 61 | 88 / 86 | 0 / 2 | 0 / 2 | 82 / 14 |
| mg4_v2_obs_g045 | absent | 16 / 153 | 16 / 155 | 53 / 0 | 91 / 0 | 16 / 8 |
| q9_cfbind_g045_v2 | all | 4 / 249 | 45 / 265 | 4 / 0 | 4 / 0 | 0 / 0 |
| q9_cfbind_g045_v2 | present | 4 / 98 | 20 / 106 | 4 / 0 | 4 / 0 | 0 / 0 |
| q9_cfbind_g045_v2 | absent | 0 / 151 | 25 / 159 | 0 / 0 | 0 / 0 | 0 / 0 |
| q9_cfbind_obs_g045_v3 | all | 0 / 0 | 59 / 117 | 4 / 0 | 4 / 0 | 0 / 0 |
| q9_cfbind_obs_g045_v3 | present | 0 / 0 | 22 / 45 | 3 / 0 | 3 / 0 | 0 / 0 |
| q9_cfbind_obs_g045_v3 | absent | 0 / 0 | 37 / 72 | 1 / 0 | 1 / 0 | 0 / 0 |
| q9_v2_direct_g045 | all | 0 / 249 | 53 / 265 | 4 / 0 | 4 / 0 | 0 / 0 |
| q9_v2_direct_g045 | present | 0 / 98 | 28 / 106 | 4 / 0 | 4 / 0 | 0 / 0 |
| q9_v2_direct_g045 | absent | 0 / 151 | 25 / 159 | 0 / 0 | 0 / 0 | 0 / 0 |

Gap is placebo minus cited gold log sum. Errors compare autograd with the analytic derivative.

| Policy | Gap | Δ gap | Cited L1 | Placebo L1 | Loss | Max derivative error |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 0.74911 / 5.467e-05 | -0.74906 [-1.1935, -0.3712] | 0.12851 / 0.00016201 | 0.2027 / 5.2781e-05 | 0.17082 / 0.29995 | 4.336e-08 |
| mg4_cfbind_obs_g015_v3 | 3.6738 / 0 | -3.6738 [-6.9658, -1.0078] | 0.04615 / 1.6045e-16 | 0.086916 / 7.051e-17 | 0.24355 / 0.3 | 3.686e-08 |
| mg4_v2_obs_g045 | 9.2837 / -0.013494 | -9.2972 [-13.586, -5.3864] | 1.2238e-10 / 0.00028057 | 0.16386 / 0.011866 | 0.59566 / 0.5116 | 1.638e-08 |
| q9_cfbind_g045_v2 | 3.2196 / 0.00015255 | -3.2194 [-4.0793, -2.3847] | 0.015882 / 0.00031018 | 0.11279 / 5.2754e-06 | 0.10413 / 0.29985 | 3.766e-08 |
| q9_cfbind_obs_g045_v3 | 2.5873 / 0.33367 | -2.2536 [-2.9842, -1.5632] | 0.042363 / 0.16564 | 0.098992 / 0.11172 | 0.12278 / 0.091536 | 8.292e-08 |
| q9_v2_direct_g045 | 2.8315 / 0.00022199 | -2.8312 [-3.5999, -2.1] | 0.036086 / 0.00046009 | 0.11834 / 1.6512e-05 | 0.12453 / 0.39978 | 2.059e-08 |

For the step-200 queue and natural prefix, compare the replay to the actual three log sums recorded at update 201. BF16 batch grouping, evaluation mode and lower-level kernels can affect numerical agreement.

| Policy | Prefix | Pairs | Unequal log sums | Mean absolute error | Maximum absolute error |
| --- | --- | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | observation | 81 | 141 | 0.000297994 | 0.0301343 |
| q9_v2_direct_g045 | direct | 86 | 258 | 0.0159701 | 0.12309 |

Replayed summary SHA-256 87b907521e230ea8d3b0b27169e7da4f657e0fe0c607c2e367e17bf41e40ca9b. The 10,000-draw seed-2027 case bootstrap has no role in selecting a checkpoint or policy.

## Check parsed answer agreement and long contexts on training examples · 2026-12-24T01:48:06Z

On the revised inference release, we compared two engine configurations without a loaded adapter. The initial and repeated measures each count matching full responses on 24 fixed training prompts. The repeated check also compares extracted binary answers, counting a match only if both outputs parse. The SFT column checks reloading the same adapter after switching policies in the initial run. All counts have denominator 24.

| Model | Initial text | Repeated text | Repeated valid answers | Standalone invalid | Enabled invalid | SFT repeat |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 | 18 | 13 | 24 | 0 | 0 | 24 |
| q9 | 16 | 17 | 24 | 0 | 0 | 24 |

Each backbone used eight training images per source from Derm7pt, IU-Xray and SkinCon. No training target was used to judge these generations. Agreement is a check of engine behavior and says nothing about correctness. Greedy decoding need not reproduce the full wording across two runs.

We also scored scripted contexts longer than 128 shared tokens on eight Derm7pt training cases and eight Derm1M training images, with the second group receiving a binary prompt. Each pass exercised the unadapted MedGemma model, its earlier reference and both registered v2 policies before returning to the earlier reference. Repeated blocks matched exactly within each arithmetic mode. Both BF16 and FP32 preserved the requests, features and adapter order. Peak allocated memory was 26.61 GiB on the seven-option prompt and 19.14 GiB on the binary prompt. This check leaves the primary and secondary protocol unchanged.

Six guard records 549c9cbc1ef0fbb72ed02f91dde1f6c79849d3490b9542f5726e4532fad4b44a. Probe summary cfdae253fb1a43e9485fdc634ba8dc00c7e5b620a70b861e6b2d38c08d5367ae. Additional training fixtures 79e2f07c171df9fcad0b6f619203c3baade9d4c71e00f7334ba177abdaec8ab2.

## Check the paired prefix log probabilities using the training policy · 2026-12-24T01:50:31Z

We passed the frozen paired inputs through the standard policy forward method to check every recorded answer log probability from the prefix experiment. All 9,144 log sums met the absolute tolerance of 0.000001 and relative tolerance of 0.00001. Of these, 9,144 matched exactly. Each training response contributes two contexts and three visual conditions. For every policy the feature tensor digest, answer pair identifiers and step-200 adapter agreed with the existing replay.

| Policy | Assigned pairs | Log sums | Exact | Max absolute difference |
| --- | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 243 | 1458 | 1458 | 0 |
| mg4_cfbind_obs_g015_v3 | 243 | 1458 | 1458 | 0 |
| mg4_v2_obs_g045 | 243 | 1458 | 1458 | 0 |
| q9_cfbind_g045_v2 | 265 | 1590 | 1590 | 0 |
| q9_cfbind_obs_g045_v3 | 265 | 1590 | 1590 | 0 |
| q9_v2_direct_g045 | 265 | 1590 | 1590 | 0 |

This checks two scoring paths with the same frozen model and batch layout. The earlier comparison against online training used a different batch layout and retains its recorded BF16 discrepancies. The forward check does not reproduce an optimizer update or measure clinical performance. The shared visual editor and label projection are outside the scope of this comparison.

Six guarded receipts 07944f8160f03a6f4948ea6a0a156d38afa37167b2387e6bd56c31cef7ee4948. Standard policy 84707f9a65e9344862fafaf5147978d36a716aeb93aa29a29960f241df1edfac. Verification program e33ff70fe26c60b054928e4c491dc31226bf9213fc4dac1ee7e01726c7664159.

## Recheck numerical precision for the eight MedGemma policies · 2026-12-24T01:52:58Z

We exercised all eight frozen MedGemma policies on training images, in both BF16 and FP32. The seven-option template used eight Derm7pt training cases and the binary template used eight Derm1M training images. Each adapter sequence ends with a previously scored policy. All 12 within-process repeat checks matched exactly. Across fresh processes 20 of 20 long-context blocks matched the earlier check by digest. These comparisons concern numerical reproducibility on fixed requests.

| Prompt | Fixture | Adapter order | Blocks across both modes | Edits per block | Peak GiB |
| --- | --- | --- | ---: | ---: | ---: |
| Seven options | short | 0 → 1 → 2 → 1 | 8 | 6 | 23.80 |
| Seven options | controls | 0 → 3 → 4 → 3 | 8 | 6 | 23.80 |
| Seven options | long | 0 → 5 → 6 → 7 → 5 | 10 | 8 | 26.61 |
| Binary | short | 0 → 1 → 2 → 1 | 8 | 0 | 18.03 |
| Binary | controls | 0 → 3 → 4 → 3 | 8 | 0 | 18.03 |
| Binary | long | 0 → 5 → 6 → 7 → 5 | 10 | 0 | 19.14 |

A block contains eight score requests. The policies in order from 0 through 7 are zero-shot, SFT, Outcome, Occlusion, S-Only Ont, CausalDDx v1 and the two v2 policies at 0.045 and 0.025. Short and control fixtures used the same scripted contexts with different adapters. Each precision pair retained the input IDs and feature hashes. No clinical evaluation image or label was used. These checks do not change the registered arithmetic comparison.

Guard digests 9856c353d053931ba040a3b33706c1ce432d32c885dfcf8b41290e4c1895c025. Training artifacts 9d9bee5e7dcfc488af5619920690ef1b36a7fbb28855bfda2551c461a42ee3d3.

## Verify first answers for q9_v2_direct_g045 · 2026-12-24T01:54:51Z

Qwen3.5-9B with CausalDDx-v2-direct-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 879 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 135 | 52.66 | 25.11 | 29.64 | 18.81 | — | — |
| Derm7pt | structured | 395 | 0 | 73.92 | 53.66 | 52.53 | 61.39 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 73.92 | 53.66 | 52.53 | 61.39 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.95 | — | 52.97 | — | 91.67 | 59.86 |
| Derm7pt checklist | structured | 2765 | 0 | 81.74 | — | 48.56 | — | 93.03 | 57.24 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.74 | — | 48.56 | — | 93.03 | 57.24 |
| SkinCon | raw | 31008 | 0 | 92.72 | — | 32.84 | — | 93.18 | 60.46 |
| SkinCon | structured | 31008 | 0 | 93.35 | — | 33.03 | — | 93.99 | 62.08 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.35 | — | 33.03 | — | 93.99 | 62.08 |
| IU-Xray | raw | 607 | 0 | 98.02 | — | 60.07 | — | 99.28 | 87.76 |
| IU-Xray | structured | 607 | 0 | 98.02 | — | 57.25 | — | 99.46 | 87.50 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.02 | — | 57.25 | — | 99.46 | 87.50 |
| MedThinkVQA | raw | 720 | 685 | 2.50 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.03 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.03 | — | — | — | — | — |
| DDI | raw | 656 | 17 | 58.84 | 63.27 | 57.73 | 72.51 | — | — |
| DDI V–VI | raw | 207 | 11 | 57.00 | 57.47 | 54.35 | 58.33 | — | — |
| DDI | structured | 656 | 0 | 61.59 | 64.18 | 58.96 | 69.59 | — | — |
| DDI V–VI | structured | 207 | 0 | 61.84 | 59.16 | 55.89 | 54.17 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 61.59 | 64.18 | 58.96 | 69.59 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 61.84 | 59.16 | 55.89 | 54.17 | — | — |
| Fitzpatrick17k | raw | 3000 | 42 | 76.40 | 76.40 | 76.69 | 66.53 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.77 | 77.77 | 77.65 | 70.40 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.77 | 77.77 | 77.65 | 70.40 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23. Prediction set e127583a02fd9ea38dd2196f423abe499a2812f4c194fc55b993389d37c80ac4. Clinical replay ad15f6fdaf30344fabdfcf0bd4df0b56a6856d2ebc51327902aa4ca0d26184cf.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | e1c887a88fd2763efb92121ecbbebd5a068e328e365568f6a6b53ea6b84feeee | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 23133767503695232c4176520f36f01c71128b80d62fb5745f557b308a29d75f | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 5f9cff40ccf442774028af7dc9ba427e4ce5d33ce49617d95348e605b6e1ebf7 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | e224e5ba825ae688ee69486217b6d98b3415276cff99c56c6fbae4b409dc25e8 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | f8e0425e51de11b2530dcaa34a12c706eeefe5ef7e01d84b78d58d4b8ae08031 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 5d1838b4db6ec7269b83fb78f6963c43efd5cae4fe101b74566d735ef27febe1 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 2368a6447a25fabe2734cc1470718bbc7de419569c5ea46519bc2a2579853fd9 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_v2_direct_g030 · 2026-12-24T01:55:14Z

The 70-hour guard registered q9_v2_direct_g030 at 2026-12-24T01:55:12.319827+00:00 with registered training source cebc560fd1411f5bc38b71b84d5f073b73b95a6e. The launch revision is dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.03. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for q9_v2_direct_g045 · 2026-12-24T01:55:47Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 6f44f1bf5282a64bcb552d75d065317136a6925b9de780498b30c5f5b481fed2.

### q9_v2_direct_g045 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.94 | -1.01 [-3.29, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 53.66 | 57.20 | -3.54 [-8.56, +0.76] |
| Derm7pt | Macro F1 | 395 | 395 | 52.53 | 55.76 | -3.22 [-8.25, +1.07] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 60.40 | +0.99 [-3.96, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.24 | 61.98 | -4.74 [-7.20, -2.49] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 89.21 | +3.82 [+2.80, +4.88] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 62.85 | -0.77 [-1.33, -0.20] |
| SkinCon | Specificity | 31008 | 644 | 93.99 | 94.42 | -0.42 [-0.54, -0.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.80 | 65.59 | -0.79 [-1.34, -0.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.20 | 93.58 | -0.38 [-0.52, -0.24] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.05 | 28.28 | +2.77 [-0.26, +6.08] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.87 | 97.44 | -0.57 [-0.80, -0.36] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.33 | +0.69 [-0.56, +1.94] |
| DDI | Acc | 656 | 656 | 61.59 | 61.74 | -0.15 [-2.59, +2.29] |
| DDI | BAcc | 656 | 656 | 64.18 | 64.85 | -0.67 [-3.67, +2.26] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 71.35 | -1.75 [-6.99, +3.43] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 59.42 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 59.04 | +0.12 [-6.86, +7.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-17.39, +8.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.77 | 77.67 | +0.10 [-0.93, +1.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.77 | 77.67 | +0.10 [-0.93, +1.11] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.40 | 70.20 | +0.20 [-1.40, +1.76] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 52.66 | 21.27 | +31.39 [+27.09, +35.70] |
| Derm7pt | BAcc | 395 | 395 | 25.11 | 9.56 | +15.55 [+12.56, +18.71] |
| Derm7pt | Macro F1 | 395 | 395 | 29.64 | 14.98 | +14.66 [+10.73, +18.78] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 9.90 | +8.91 [+1.98, +15.84] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.86 | 61.95 | -2.10 [-4.48, +0.20] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 88.00 | +3.68 [+2.65, +4.73] |
| SkinCon | Positive F1 | 31008 | 644 | 60.46 | 62.00 | -1.54 [-2.16, -0.93] |
| SkinCon | Specificity | 31008 | 644 | 93.18 | 94.04 | -0.86 [-0.99, -0.72] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.50 | 64.91 | -1.41 [-1.98, -0.84] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.49 | 93.25 | -0.75 [-0.90, -0.60] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 28.04 | +2.38 [-0.80, +5.84] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.66 | 96.90 | -1.24 [-1.54, -0.95] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 87.23 | +0.52 [-3.62, +4.89] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.50 | 5.28 | -2.78 [-4.03, -1.67] |
| DDI | Acc | 656 | 656 | 58.84 | 58.54 | +0.30 [-1.98, +2.59] |
| DDI | BAcc | 656 | 656 | 63.27 | 62.49 | +0.77 [-1.61, +3.15] |
| DDI | Sensitivity | 656 | 656 | 72.51 | 70.76 | +1.75 [-2.07, +5.52] |
| DDI-V-VI | Acc | 207 | 207 | 57.00 | 54.59 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 57.47 | 54.44 | +3.03 [-2.55, +8.82] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 54.17 | +4.17 [-5.56, +14.55] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.40 | 75.63 | +0.77 [-0.27, +1.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.40 | 75.63 | +0.77 [-0.27, +1.82] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.53 | 67.20 | -0.67 [-2.40, +1.01] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 74.94 | -1.01 [-3.29, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 53.66 | 57.20 | -3.54 [-8.56, +0.76] |
| Derm7pt | Macro F1 | 395 | 395 | 52.53 | 55.59 | -3.06 [-8.04, +1.25] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 60.40 | +0.99 [-3.96, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.24 | 61.98 | -4.74 [-7.20, -2.49] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 89.21 | +3.82 [+2.80, +4.88] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 62.85 | -0.77 [-1.33, -0.20] |
| SkinCon | Specificity | 31008 | 644 | 93.99 | 94.42 | -0.42 [-0.54, -0.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.80 | 65.59 | -0.79 [-1.34, -0.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.20 | 93.58 | -0.38 [-0.52, -0.24] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.05 | 28.28 | +2.77 [-0.26, +6.08] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.87 | 97.44 | -0.57 [-0.80, -0.36] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.33 | +0.69 [-0.56, +1.94] |
| DDI | Acc | 656 | 656 | 61.59 | 61.74 | -0.15 [-2.59, +2.29] |
| DDI | BAcc | 656 | 656 | 64.18 | 64.85 | -0.67 [-3.67, +2.26] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 71.35 | -1.75 [-6.99, +3.43] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 59.42 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 59.04 | +0.12 [-6.86, +7.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-17.39, +8.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.77 | 77.67 | +0.10 [-0.93, +1.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.77 | 77.67 | +0.10 [-0.93, +1.11] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.40 | 70.20 | +0.20 [-1.40, +1.76] |

### q9_v2_direct_g045 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 75.95 | -2.03 [-4.81, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 53.66 | 61.58 | -7.92 [-12.83, -3.58] |
| Derm7pt | Macro F1 | 395 | 395 | 52.53 | 58.61 | -6.08 [-11.28, -1.60] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 67.33 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.24 | 58.00 | -0.76 [-2.74, +1.14] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 93.90 | -0.87 [-1.63, -0.15] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 64.52 | -2.44 [-3.16, -1.72] |
| SkinCon | Specificity | 31008 | 644 | 93.99 | 95.30 | -1.30 [-1.45, -1.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.80 | 67.13 | -2.33 [-3.02, -1.63] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.20 | 94.50 | -1.30 [-1.47, -1.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.05 | 28.57 | +2.48 [-1.63, +6.82] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.87 | 98.17 | -1.30 [-1.60, -1.02] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.19 | +0.83 [-0.28, +1.94] |
| DDI | Acc | 656 | 656 | 61.59 | 58.99 | +2.59 [+0.46, +4.88] |
| DDI | BAcc | 656 | 656 | 64.18 | 64.13 | +0.05 [-2.51, +2.55] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 74.85 | -5.26 [-9.70, -1.10] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 57.97 | +3.86 [-0.48, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 61.01 | -1.85 [-8.00, +4.14] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-23.91, -2.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.77 | 78.87 | -1.10 [-1.97, -0.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.77 | 78.87 | -1.10 [-1.96, -0.25] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.40 | 74.53 | -4.13 [-5.48, -2.81] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 52.66 | 29.11 | +23.54 [+19.49, +27.59] |
| Derm7pt | BAcc | 395 | 395 | 25.11 | 15.02 | +10.09 [+7.36, +13.05] |
| Derm7pt | Macro F1 | 395 | 395 | 29.64 | 22.31 | +7.33 [+3.93, +10.95] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 26.73 | -7.92 [-13.86, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.86 | 57.67 | +2.18 [+0.12, +4.31] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 92.98 | -1.31 [-2.12, -0.53] |
| SkinCon | Positive F1 | 31008 | 644 | 60.46 | 64.15 | -3.70 [-4.48, -2.91] |
| SkinCon | Specificity | 31008 | 644 | 93.18 | 94.99 | -1.81 [-1.98, -1.65] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.50 | 66.81 | -3.30 [-4.04, -2.57] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.49 | 94.23 | -1.73 [-1.92, -1.55] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 30.27 | +0.15 [-3.83, +4.32] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.66 | 97.76 | -2.10 [-2.50, -1.73] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 86.02 | +1.73 [-2.93, +6.78] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.64 | -0.36 [-0.92, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.50 | 3.47 | -0.97 [-1.94, -0.14] |
| DDI | Acc | 656 | 656 | 58.84 | 52.90 | +5.95 [+3.51, +8.54] |
| DDI | BAcc | 656 | 656 | 63.27 | 58.30 | +4.97 [+2.09, +7.89] |
| DDI | Sensitivity | 656 | 656 | 72.51 | 69.59 | +2.92 [-1.96, +7.94] |
| DDI-V-VI | Acc | 207 | 207 | 57.00 | 46.86 | +10.14 [+4.83, +15.94] |
| DDI-V-VI | BAcc | 207 | 207 | 57.47 | 49.41 | +8.06 [+1.03, +15.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 54.17 | +4.17 [-8.70, +17.07] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.40 | 74.07 | +2.33 [+1.17, +3.50] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.40 | 74.07 | +2.33 [+1.18, +3.49] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.53 | 68.13 | -1.60 [-3.44, +0.20] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 75.95 | -2.03 [-4.81, +0.76] |
| Derm7pt | BAcc | 395 | 395 | 53.66 | 61.58 | -7.92 [-12.83, -3.58] |
| Derm7pt | Macro F1 | 395 | 395 | 52.53 | 58.61 | -6.08 [-11.28, -1.60] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 67.33 | -5.94 [-11.88, -0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.24 | 58.00 | -0.76 [-2.74, +1.14] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 93.90 | -0.87 [-1.63, -0.15] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 64.52 | -2.44 [-3.16, -1.72] |
| SkinCon | Specificity | 31008 | 644 | 93.99 | 95.30 | -1.30 [-1.45, -1.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.80 | 67.13 | -2.33 [-3.02, -1.63] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.20 | 94.50 | -1.30 [-1.47, -1.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.05 | 28.57 | +2.48 [-1.63, +6.82] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.87 | 98.17 | -1.30 [-1.60, -1.02] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 86.02 | +1.48 [-2.08, +5.86] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 43.19 | +0.83 [-0.28, +1.94] |
| DDI | Acc | 656 | 656 | 61.59 | 58.99 | +2.59 [+0.46, +4.88] |
| DDI | BAcc | 656 | 656 | 64.18 | 64.13 | +0.05 [-2.51, +2.55] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 74.85 | -5.26 [-9.70, -1.10] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 57.97 | +3.86 [-0.48, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 61.01 | -1.85 [-8.00, +4.14] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-23.91, -2.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.77 | 78.87 | -1.10 [-1.97, -0.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.77 | 78.87 | -1.10 [-1.96, -0.25] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.40 | 74.53 | -4.13 [-5.48, -2.81] |

### q9_v2_direct_g045 minus q9_cfbind_g045_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 72.15 | +1.77 [-1.52, +5.06] |
| Derm7pt | BAcc | 395 | 395 | 53.66 | 63.00 | -9.33 [-16.55, -2.36] |
| Derm7pt | Macro F1 | 395 | 395 | 52.53 | 57.67 | -5.14 [-11.60, +1.00] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 63.37 | -1.98 [-7.92, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.24 | 59.85 | -2.61 [-4.21, -1.18] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 92.35 | +0.68 [+0.34, +1.08] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 62.08 | +0.00 [-0.39, +0.40] |
| SkinCon | Specificity | 31008 | 644 | 93.99 | 94.11 | -0.11 [-0.19, -0.03] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.80 | 64.98 | -0.18 [-0.60, +0.23] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.20 | 93.35 | -0.15 [-0.25, -0.06] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.05 | 28.97 | +2.08 [+0.42, +4.00] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.87 | 96.83 | +0.03 [-0.11, +0.18] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 88.42 | -0.92 [-3.16, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.39, +0.69] |
| DDI | Acc | 656 | 656 | 61.59 | 62.65 | -1.07 [-2.59, +0.61] |
| DDI | BAcc | 656 | 656 | 64.18 | 64.90 | -0.72 [-2.41, +1.00] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 69.59 | +0.00 [-2.86, +2.75] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 61.35 | +0.48 [-2.90, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 58.84 | +0.31 [-3.19, +3.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-6.00, +6.12] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.77 | 77.90 | -0.13 [-0.87, +0.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.77 | 77.90 | -0.13 [-0.87, +0.60] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.40 | 70.53 | -0.13 [-1.19, +0.88] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 52.66 | 48.35 | +4.30 [+0.51, +8.35] |
| Derm7pt | BAcc | 395 | 395 | 25.11 | 32.34 | -7.23 [-11.51, -3.28] |
| Derm7pt | Macro F1 | 395 | 395 | 29.64 | 32.26 | -2.62 [-7.86, +2.13] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 30.69 | -11.88 [-18.81, -4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.86 | 61.38 | -1.52 [-3.06, -0.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.67 | 89.45 | +2.23 [+1.56, +2.98] |
| SkinCon | Positive F1 | 31008 | 644 | 60.46 | 60.22 | +0.23 [-0.16, +0.62] |
| SkinCon | Specificity | 31008 | 644 | 93.18 | 93.15 | +0.03 [-0.07, +0.12] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.50 | 63.29 | +0.22 [-0.17, +0.61] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.49 | 92.45 | +0.04 [-0.07, +0.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.42 | 29.83 | +0.59 [-1.34, +2.72] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.66 | 95.67 | -0.02 [-0.18, +0.14] |
| IU-Xray | Positive F1 | 607 | 338 | 87.76 | 87.76 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.50 | 7.36 | -4.86 [-6.53, -3.33] |
| DDI | Acc | 656 | 656 | 58.84 | 50.91 | +7.93 [+5.49, +10.52] |
| DDI | BAcc | 656 | 656 | 63.27 | 56.39 | +6.88 [+4.57, +9.27] |
| DDI | Sensitivity | 656 | 656 | 72.51 | 67.84 | +4.68 [+1.21, +8.43] |
| DDI-V-VI | Acc | 207 | 207 | 57.00 | 39.13 | +17.87 [+12.56, +23.67] |
| DDI-V-VI | BAcc | 207 | 207 | 57.47 | 41.47 | +16.00 [+10.56, +21.87] |
| DDI-V-VI | Sensitivity | 207 | 207 | 58.33 | 45.83 | +12.50 [+3.92, +22.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.40 | 68.43 | +7.97 [+6.73, +9.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.40 | 68.43 | +7.97 [+6.73, +9.22] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.53 | 60.40 | +6.13 [+4.33, +7.93] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 73.92 | 72.15 | +1.77 [-1.52, +5.06] |
| Derm7pt | BAcc | 395 | 395 | 53.66 | 63.00 | -9.33 [-16.55, -2.36] |
| Derm7pt | Macro F1 | 395 | 395 | 52.53 | 57.67 | -5.14 [-11.60, +1.00] |
| Derm7pt | Sensitivity | 395 | 395 | 61.39 | 63.37 | -1.98 [-7.92, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 57.24 | 59.85 | -2.61 [-4.21, -1.18] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.03 | 92.35 | +0.68 [+0.34, +1.08] |
| SkinCon | Positive F1 | 31008 | 644 | 62.08 | 62.08 | +0.00 [-0.39, +0.40] |
| SkinCon | Specificity | 31008 | 644 | 93.99 | 94.11 | -0.11 [-0.19, -0.03] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.80 | 64.98 | -0.18 [-0.60, +0.23] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.20 | 93.35 | -0.15 [-0.25, -0.06] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.05 | 28.97 | +2.08 [+0.42, +4.00] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.87 | 96.83 | +0.03 [-0.11, +0.18] |
| IU-Xray | Positive F1 | 607 | 338 | 87.50 | 88.42 | -0.92 [-3.16, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.39, +0.69] |
| DDI | Acc | 656 | 656 | 61.59 | 62.65 | -1.07 [-2.59, +0.61] |
| DDI | BAcc | 656 | 656 | 64.18 | 64.90 | -0.72 [-2.41, +1.00] |
| DDI | Sensitivity | 656 | 656 | 69.59 | 69.59 | +0.00 [-2.86, +2.75] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 61.35 | +0.48 [-2.90, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 58.84 | +0.31 [-3.19, +3.95] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-6.00, +6.12] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.77 | 77.90 | -0.13 [-0.87, +0.60] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.77 | 77.90 | -0.13 [-0.87, +0.60] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.40 | 70.53 | -0.13 [-1.19, +0.88] |

## q9_v2_direct_g030 step=3 elapsed=0.083h · 2026-12-24T02:00:53Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.38%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,420 tokens. Mean update time was 27.36 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter b544c9cf7667b2218d5a609def6d8679b6ec596b008a7d5196487e0fcec1c15a. Snapshot c98c265f91f759879814e36960817cf7a81c8853b91fc04d04f916d2a8b3148a across 17 files. Audit 1298529c614cee06935b1904e505bf3a53ae707d82a6774ac7154bb99feb83ce. Signed rank receipts 8a1df9be917ddf9cc9a72cdd09d44935219f1221c148daf3f653b7df9d656902.

The independent receipt calculation verified 1,271 directed observations, 0 repeated observations, 48 attenuated responses and 573 cited and placebo comparisons. Positive unscaled contrasts occurred on 428 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.307832, mean placebo minus cited log probability 0.548123, active fraction 0.685708, and mean squared placebo drift 0.196367. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 573 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 5.25008e-05. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 249 |
| Derm7pt | 142 |
| SkinCon | 134 |
| IU-Xray | 48 |

## q9_v2_direct_g030 step=83 elapsed=0.561h · 2026-12-24T02:29:37Z

Verified 83 optimizer updates and 21,248 sampled responses. Mean training accuracy was 78.54%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,263,054 tokens. Mean update time was 21.70 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5c2bc7487450caa23ba4300444b6baa2ff0517f6f03506d856c07873a6dc6a94. Adapter 03da8f34e3093db010ac4f6e1d762f1d9a19a5ed134699baeecd7a3b094536c2. Snapshot 1b28ab2effc4284c8cfe01f0e6c811e0cb57b7c7c04c44dade9246c901fa7130 across 17 files. Audit 28da93668edc5c69cbeee208cc6747ea695460f93da4c4da5c4b87be804e3b35. Signed rank receipts cbe3ed0fee12a54bb6c6af498b2357fcc25fc3b1a02e0ede50a1cff26860c196.

The independent receipt calculation verified 34,317 directed observations, 4 repeated observations, 1,258 attenuated responses and 15,023 cited and placebo comparisons. Positive unscaled contrasts occurred on 11,866 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.280264, mean placebo minus cited log probability 0.908923, active fraction 0.524295, and mean squared placebo drift 0.192202. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 15,023 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00337053. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 5924 |
| Derm7pt | 4037 |
| SkinCon | 3750 |
| IU-Xray | 1312 |

## q9_v2_direct_g030 step=162 elapsed=1.036h · 2026-12-24T02:58:09Z

Verified 162 optimizer updates and 41,472 sampled responses. Mean training accuracy was 79.56%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,465,060 tokens. Mean update time was 21.67 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 25d6ce740be9a452f4cb24a6b88d950eae28db0413129e1b86c223fcb56e099a. Adapter 00afe70a812d79cd870f1dc1e9f149eb1e4297b61b02db7cf150c7ede9874921. Snapshot b776a1428c745a2c29b09905bfe782675c71f056f8e23acaae514229227a8d29 across 17 files. Audit 39fa0551102394347885cc57f3cc10bea39c9bbfb42deabca4d67b31767de240. Signed rank receipts 1320b6fc426f75c3d7489466bf697a991fd8851661787acc49df532e22840c48.

The independent receipt calculation verified 66,845 directed observations, 7 repeated observations, 2,125 attenuated responses and 29,886 cited and placebo comparisons. Positive unscaled contrasts occurred on 24,577 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.247946, mean placebo minus cited log probability 1.190283, active fraction 0.466537, and mean squared placebo drift 0.180821. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 29,886 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00664847. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 11779 |
| Derm7pt | 8179 |
| SkinCon | 7359 |
| IU-Xray | 2569 |

## q9_v2_direct_g030 step=200 elapsed=1.265h · 2026-12-24T03:11:51Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 79.83%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,045,666 tokens. Mean update time was 21.67 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter b8102502aacdf352f7304ffcaad28379185ad01bf0fedf5c1324b28e2ade2829. Snapshot af9bba5e366b69122b699ec2b7502aa7faef647644eb2659d7a2705613ec5736 across 17 files. Audit 5504aad2d083188a2deca7220d63e6e6db54dfe3c0ad22d0209549a0268fa726. Signed rank receipts 7adf0a27a0c03b5a3cc5548e6d3e20fff7c6a4e87a88dcc11be6cecc93eddd41.

The independent receipt calculation verified 82,552 directed observations, 9 repeated observations, 2,485 attenuated responses and 37,103 cited and placebo comparisons. Positive unscaled contrasts occurred on 30,902 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.236058, mean placebo minus cited log probability 1.326843, active fraction 0.439291, and mean squared placebo drift 0.203333. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 37,103 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00850024. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 14625 |
| Derm7pt | 10205 |
| SkinCon | 9105 |
| IU-Xray | 3168 |

## q9_v2_direct_g030 step=278 elapsed=1.738h · 2026-12-24T03:40:19Z

Verified 278 optimizer updates and 71,168 sampled responses. Mean training accuracy was 80.29%, with 2 invalid traces and 0 at the token limit. The ranks generated 4,243,680 tokens. Mean update time was 21.71 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5277d4cde090b884566fe41623055f21b445b9d0a548f85e22bcdd1e40e11cb5. Adapter 68755a62ebbe1f180d0a39d7925b7aac3622feb7521ebabb69596869836329e1. Snapshot 2600eff3a48b654d0fe9af1f88828ae7192ae94d8e97f60f918f2c8dda9680f8 across 17 files. Audit 9e33d6a2c6631f7a02e9d28c104117c8af1b5b1be9ecc09e66dec8e14ad34390. Signed rank receipts e454cd2a6632293e9d6709deb7922b72b170c74bdbba4862a0e16b0436b3c3e9.

The independent receipt calculation verified 115,015 directed observations, 14 repeated observations, 3,090 attenuated responses and 52,146 cited and placebo comparisons. Positive unscaled contrasts occurred on 44,238 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.219069, mean placebo minus cited log probability 1.591187, active fraction 0.396860, and mean squared placebo drift 0.272454. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 52,146 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0163013. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 20500 |
| Derm7pt | 14497 |
| SkinCon | 12733 |
| IU-Xray | 4416 |

## q9_v2_direct_g030 step=357 elapsed=2.213h · 2026-12-24T04:09:02Z

Verified 357 optimizer updates and 91,392 sampled responses. Mean training accuracy was 80.63%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,460,882 tokens. Mean update time was 21.69 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 209957949d641353b3fbb72dccb5665330af72480ee56e9a5cc7d186ef73941b. Adapter 1afefe861f4d1c6210fb6940b2483ff0d9868e2f0a8fd4c91bf78d59157558f6. Snapshot 62cb75ccab66bac1feb524166305210eee990a20a47944039ec3d10909d9b565 across 17 files. Audit a00fddff90c576bf0df59925ac2e8abcdd3e44e87b531271800d30bd42ec696b. Signed rank receipts dd1f5f5d41b4d4debe369662017033998a073f2f0873259b8cdb42aa4b488e57.

The independent receipt calculation verified 147,977 directed observations, 17 repeated observations, 3,613 attenuated responses and 67,541 cited and placebo comparisons. Positive unscaled contrasts occurred on 58,045 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.205146, mean placebo minus cited log probability 1.798721, active fraction 0.367861, and mean squared placebo drift 0.300052. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 67,541 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0228502. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 26634 |
| Derm7pt | 18899 |
| SkinCon | 16336 |
| IU-Xray | 5672 |

## Acknowledge FEEDBACK/032 and queue the in-domain study · 2026-12-24T04:09:23Z

We queued TASK-026 behind the complete TASK-025 evaluation. The current Qwen run continues unchanged through update 600 and its seven panels. Both intervention suites, clinical pairs, C1, C2 and the secondary arithmetic check remain in the queue for this task. TASK-024 stays paused and the paid API stays closed.

The next study retains the full training prompt stream. Its counterfactual loss will use only Derm7pt, SkinCon and IU-Xray with a 0.30 margin and 1.00 cap. Joint tokenization and the existing stability limits apply to all four new runs. The pinned signature controls will be reused after verifying the TASK-025 seal.

Derm1M's share of squared placebo drift describes the training signal. The cross-study comparison also changes the margin and in some contrasts the prefix or weight. It cannot isolate the causal effect of domain inclusion on clinical performance. The policies were specified after earlier test results were reported. We will disclose this history, include every prespecified run and make no test-based selection or configuration changes.

## q9_v2_direct_g030 step=400 elapsed=2.479h · 2026-12-24T04:24:42Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 80.93%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,126,657 tokens. Mean update time was 21.75 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 7e49495989e3ff78d87fbe88b93589e72760d08adabf1f4c7bb1eb584ca925b0. Snapshot 60931c034b34c17e85fa49ee1c9f39c5c5d01ccde5a3e4309bfaf808edac5add across 17 files. Audit 4e3f486881d4ff0d2b0cce605d58c24c1d20d434b8c30959612357c20b9f5104. Signed rank receipts a78fd8db9d512a09998c7023576f815a88d7bf3e15c521eb8152de749e389fd1.

The independent receipt calculation verified 166,108 directed observations, 21 repeated observations, 3,920 attenuated responses and 76,116 cited and placebo comparisons. Positive unscaled contrasts occurred on 65,794 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.199305, mean placebo minus cited log probability 1.877133, active fraction 0.355128, and mean squared placebo drift 0.313738. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 76,116 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0228502. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 30137 |
| Derm7pt | 21311 |
| SkinCon | 18309 |
| IU-Xray | 6359 |

## Distinguish early and full-run contributions to training drift · 2026-12-24T04:30:13Z

The 82.32% in FEEDBACK/032 describes the first 200 Qwen 0.045 updates. At 400 and 600 updates, Derm1M accounted for 73.52% and 69.48% of the cumulative squared placebo shift. The full-run MedGemma hybrid value 8.038 is the overall mean. Derm1M contributed 82.12% of that mean. All four policies remain in the evaluation schedule.

This post hoc training audit uses the same signed claim packets and identical ordered prompt occurrences at each shared horizon. It reads no evaluation responses or targets. The first three policies have finished training. The final Qwen policy had a verified 400-step checkpoint at the time of this comparison. Windows are cumulative, so their estimates overlap.

For each update we average squared differences between placebo and intact gold-answer log probabilities over eligible training responses. Overall MSE is the unweighted mean of those step averages. The Derm1M contribution uses the same denominators, zeroing contributions from other sources. The percentage divides that contribution by the overall mean. In-domain MSE instead recomputes each denominator using only the three in-domain sources. Every step had at least one retained pair. This restricted mean uses the same policy outputs and cannot predict the result of retraining without those edits.

| Policy | Through step | All pairs | Derm1M pairs | Overall MSE | Derm1M share | In-domain MSE | Absent in Derm1M | Absent among in-domain pairs |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 200 | 34,287 | 14,091 | 3.937342 | 92.851% | 0.472605 | 0/14,091 | 77.862% |
| mg4_v2_obs_g045 | 400 | 69,909 | 28,851 | 3.957806 | 94.249% | 0.383746 | 0/28,851 | 78.119% |
| mg4_v2_obs_g045 | 600 | 106,421 | 44,057 | 3.134717 | 85.697% | 0.765131 | 0/44,057 | 77.997% |
| mg4_v2_hybrid_g025 | 200 | 34,897 | 14,260 | 3.838758 | 84.931% | 0.972129 | 0/14,260 | 77.957% |
| mg4_v2_hybrid_g025 | 400 | 71,624 | 29,660 | 6.414195 | 82.385% | 1.944968 | 0/29,660 | 77.407% |
| mg4_v2_hybrid_g025 | 600 | 109,149 | 45,753 | 8.038062 | 82.123% | 2.465138 | 0/45,753 | 77.082% |
| q9_v2_direct_g045 | 200 | 36,884 | 14,501 | 0.299985 | 82.324% | 0.087482 | 0/14,501 | 74.400% |
| q9_v2_direct_g045 | 400 | 75,504 | 29,869 | 0.329368 | 73.520% | 0.144154 | 0/29,869 | 74.447% |
| q9_v2_direct_g045 | 600 | 115,075 | 45,587 | 0.393608 | 69.475% | 0.198550 | 0/45,587 | 74.476% |
| q9_v2_direct_g030 | 200 | 37,103 | 14,625 | 0.203333 | 77.759% | 0.074585 | 0/14,625 | 74.335% |
| q9_v2_direct_g030 | 400 | 76,116 | 30,137 | 0.313738 | 51.707% | 0.248432 | 0/30,137 | 74.308% |

The next ratios use response counts. Low requires all three gold-answer probabilities at or below 0.001. Over cap denotes a raw penalty strictly greater than its clipping limit. A large squared shift need not be a large contribution to the clipped loss. These counts do not measure gradients or establish a cause of clinical performance changes.

| Policy | Through step | Derm1M low / all low | Derm1M over cap / all over cap |
| --- | --- | ---: | ---: |
| mg4_v2_obs_g045 | 200 | 2,161/4,483 | 2,122/3,258 |
| mg4_v2_obs_g045 | 400 | 8,786/14,041 | 6,033/8,200 |
| mg4_v2_obs_g045 | 600 | 16,651/25,146 | 7,805/11,749 |
| mg4_v2_hybrid_g025 | 200 | 2,531/5,256 | 3,467/5,448 |
| mg4_v2_hybrid_g025 | 400 | 5,321/11,181 | 6,174/10,560 |
| mg4_v2_hybrid_g025 | 600 | 8,194/17,182 | 8,786/15,922 |
| q9_v2_direct_g045 | 200 | 1,334/1,334 | 2,006/2,593 |
| q9_v2_direct_g045 | 400 | 1,649/1,677 | 3,424/4,736 |
| q9_v2_direct_g045 | 600 | 1,825/1,960 | 4,731/6,913 |
| q9_v2_direct_g030 | 200 | 303/306 | 1,787/2,333 |
| q9_v2_direct_g030 | 400 | 540/655 | 3,099/4,371 |

The deployed training analysis and a separate scalar replay agreed on counts, source-specific contributions and the sequence of assigned prompts. Deployed analysis f7599b98754155f6d747971dd53eb52851feb68c001452dbf7d26c1128b67fc2. Independent replay 9b1be2aafc44a089ca22b541803e961fb1bbec8db07fc21fbf73bdc4884f1695. The latter ran in the isolated next-study worktree. No production program changed. MedGemma receipt 24074c8657e133c8efdb751361af96a2d54220d9674a858f62f360988a894c2a. Qwen receipt 6ea6bd01d9ac02b6fc76eaea26676ae3ed7fc0f9ced54540b80883b7a58f4631.

## q9_v2_direct_g030 step=479 elapsed=2.955h · 2026-12-24T04:53:17Z

Verified 479 optimizer updates and 122,624 sampled responses. Mean training accuracy was 81.28%, with 7 invalid traces and 0 at the token limit. The ranks generated 7,337,539 tokens. Mean update time was 21.74 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 594346899c1becba0882e584f0bf952fb7fff655e9c25efe2742edc4702c6541. Adapter a7c7e73db6ab2c841510b41b54b5cf1a4f5bc2251f5682b653b3f9a58c3d2ce5. Snapshot 0312f34e7a8f4a2c5fbdc70e128a63d5f1ce89452868493f1f524ef3d1f4809e across 17 files. Audit ff3010bf127e3c93e1a99fbe0207666f67381047558b22d9289a472823dd93a2. Signed rank receipts c3fbdb25a9918fafb5d0bb0874e03d4bc3f7f10c23c4b14ef5e72fcd4983fdbd.

The independent receipt calculation verified 198,794 directed observations, 28 repeated observations, 4,379 attenuated responses and 91,836 cited and placebo comparisons. Positive unscaled contrasts occurred on 80,061 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.191559, mean placebo minus cited log probability 2.040840, active fraction 0.336629, and mean squared placebo drift 0.384901. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 91,836 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.503188. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 36373 |
| Derm7pt | 25852 |
| SkinCon | 22005 |
| IU-Xray | 7606 |

## q9_v2_direct_g030 step=557 elapsed=3.431h · 2026-12-24T05:22:03Z

Verified 557 optimizer updates and 142,592 sampled responses. Mean training accuracy was 81.55%, with 7 invalid traces and 0 at the token limit. The ranks generated 8,531,188 tokens. Mean update time was 21.77 seconds. Highest policy allocation was 42.60 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 357065e05b257104c245316dcdec97e913d2be274e82b87a60e4afaef0b0e27c. Adapter 1a62b0ea7658aefca3c4d4d6e42b51bf16bfeb6e4d5bdbdbe1702020dc58cbf9. Snapshot 90d10b63421f31f3b11d44819d3b5d2f354c9d7a5d4af0e6504941ccb41f85b3 across 17 files. Audit 0b39f948c574093b575558e44acc6913c0dad3824876a34cdc73fb41f61f722e. Signed rank receipts 573321d477fdb785f7c12e6664da4f13cd53a0fe714f0fdbcb5401f421bbab83.

The independent receipt calculation verified 230,813 directed observations, 31 repeated observations, 4,744 attenuated responses and 107,341 cited and placebo comparisons. Positive unscaled contrasts occurred on 94,332 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.183892, mean placebo minus cited log probability 2.168993, active fraction 0.320737, and mean squared placebo drift 0.395443. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 107,341 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.503188. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 42637 |
| Derm7pt | 30219 |
| SkinCon | 25644 |
| IU-Xray | 8841 |

## q9_v2_direct_g030 step=600 elapsed=3.693h · 2026-12-24T05:37:43Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 81.79%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,179,664 tokens. Mean update time was 21.78 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7. Snapshot 47f47d35cf971f0ce80185ac78d46893e96ce82944eb4e015840243e97623229 across 13 files. Audit 00cba7af79ae2d9d9f5913852b6d922326c7b7d5a7bc3c717c838156ba302cbb. Signed rank receipts f1f4e6fc5ede8439997018f5db433d241e2dfe4a40a4cf6b7eb1a747cf975c4a.

The independent receipt calculation verified 248,052 directed observations, 33 repeated observations, 4,923 attenuated responses and 115,989 cited and placebo comparisons. Positive unscaled contrasts occurred on 102,276 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.180863, mean placebo minus cited log probability 2.222697, active fraction 0.314650, and mean squared placebo drift 0.405534. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. We verified 0 observation-conditioned and 115,989 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.503188. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 46064 |
| Derm7pt | 32746 |
| SkinCon | 27658 |
| IU-Xray | 9521 |

## Replay training answer paths across twelve training snapshots · 2026-12-24T05:38:06Z

The saved rollout queues after updates 3, 200 and 400 supply updates 4, 201 and 401. Replaying their 96 matched prompt occurrences per policy recovers each selected training citation, the answer token sequence and the first scored position. For observation-conditioned pairs, an independent linear scan of the generated tokens located the last complete observation. All stored masked-prefix digests and scored-span lengths agreed with this reconstruction. Direct pairs had no observation-prefix receipt. The direct check compares tokenizer output with the registered path and does not observe the GPU input tensor. The stopped arm remains outside this comparison.

| Policy | Training responses | Eligible pairs | Observation prefix | Direct prefix | Joint and split differ |
| --- | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 768 | 534 | 534 | 0 | 0 |
| mg4_v2_hybrid_g025 | 768 | 539 | 293 | 246 | 0 |
| q9_v2_direct_g045 | 768 | 573 | 0 | 573 | 111 |
| q9_v2_direct_g030 | 768 | 574 | 0 | 574 | 112 |

The last column counts response pairs for which jointly encoding the answer tag and label changes the token sequence. Repeated occurrences remain in the count. All differences were in Derm1M. The sampled steps audit implementation, with no performance comparison or selection. Training queue replay SHA-256 5756b5d0eb98cb7b512a824233faf23d78727f35695638c331cb396dbe630205. No generated text, prompt identifiers or images are published.

## Start q9_v2_direct_g030 clinical evaluation · 2026-12-24T05:38:31Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_v2_direct_g030. Adapter SHA-256 is 5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7.

## Pin six Qwen development adapters · 2026-12-24T05:38:46Z

Six step-600 adapters are committed under 939db10f4f079b76d7b358dd32de5b464afe77e966f63d870f238fc9a3623bdc. All will receive the same 1,840 screened development questions. Neither a score nor a prediction determined the roster.

| Policy | Adapter SHA-256 |
| --- | ---: |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| q9_occlusion_acl_v2 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |
| q9_cfbind_g045_v2 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 |
| q9_v2_direct_g045 | aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23 |
| q9_v2_direct_g030 | 5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7 |

## Seal all 22,080 first answers on the screened development fold · 2026-12-24T05:59:28Z

Verified 96 logical shards and all six adapters per backbone against the input commitments. Each stored prompt matched its independently reconstructed template. The seal is cf612778e8d0a83f85285b33d2ccb09e6703d5bc78a804a3128a49e6bf1fad26. A separate CPU analysis can now join the frozen development references.

## Verify the masked development panel and paired intervals · 2026-12-24T06:00:09Z

The 12 fixed policies each returned 1,840 screened development responses. A direct replay and an independent computation verified all 216 estimates and intervals. The clinical leaderboard remains reserved for its prespecified clinical rows. This development analysis did not select a policy or alter training.

The first four panels use the primary development fold. The last two are sensitivity analyses excluding five lesions with the same image in both slots. A contrast subtracts the right-hand policy from the left-hand policy. Values are percentages, differences are percentage points, and brackets show paired 95% intervals.

### Derm7pt diagnosis

181 questions from 181 cases. Reference counts are basal cell carcinoma 7, melanoma 56, nevus 88, other 22, seborrheic keratosis 8.

| Policy | BAcc | Mal. Sens. | Invalid |
| --- | ---: | ---: | ---: |
| mg4_outcome_acl_v2 | 60.58 [54.12, 67.92] | 51.79 [39.29, 64.29] | 0 |
| mg4_occlusion_acl_v2 | 57.24 [52.08, 62.27] | 58.93 [46.43, 71.43] | 2 |
| mg4_sonly_ont_v2 | 61.92 [53.08, 70.36] | 62.50 [50.00, 75.00] | 0 |
| mg4_cfbind_obs_g015_v3 | 58.44 [53.15, 63.57] | 53.57 [41.07, 66.07] | 0 |
| mg4_v2_obs_g045 | 56.01 [50.91, 61.04] | 35.71 [23.21, 48.21] | 0 |
| mg4_v2_hybrid_g025 | 57.37 [52.21, 62.44] | 48.21 [35.71, 60.71] | 0 |
| q9_outcome_acl_v2 | 61.30 [51.40, 71.33] | 57.14 [44.64, 69.64] | 0 |
| q9_occlusion_acl_v2 | 59.29 [49.80, 68.86] | 60.71 [48.21, 73.21] | 0 |
| q9_sonly_ont_v2 | 56.79 [47.89, 65.29] | 60.71 [48.21, 73.21] | 0 |
| q9_cfbind_g045_v2 | 56.30 [47.44, 65.03] | 57.14 [44.64, 69.64] | 0 |
| q9_v2_direct_g045 | 62.92 [53.25, 72.34] | 60.71 [48.21, 73.21] | 0 |
| q9_v2_direct_g030 | 61.33 [51.59, 70.94] | 60.71 [48.21, 73.21] | 0 |

| Left | Right | BAcc | Mal. Sens. |
| --- | --- | ---: | ---: |
| mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | -2.44 [-4.71, -0.29] | -17.86 [-28.57, -8.93] |
| mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | -1.07 [-3.08, +0.81] | -5.36 [-14.29, +3.57] |
| mg4_v2_hybrid_g025 | mg4_v2_obs_g045 | +1.36 [-0.52, +3.41] | +12.50 [+5.36, +21.43] |
| q9_v2_direct_g045 | q9_cfbind_g045_v2 | +6.62 [+1.01, +13.15] | +3.57 [-5.36, +12.50] |
| q9_v2_direct_g030 | q9_cfbind_g045_v2 | +5.03 [-0.71, +11.66] | +3.57 [-5.36, +12.50] |
| q9_v2_direct_g030 | q9_v2_direct_g045 | -1.59 [-4.55, +0.45] | +0.00 [+0.00, +0.00] |

### Derm7pt checklist

1,267 questions from 181 cases. Reference counts are absent 929, present 338.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| mg4_outcome_acl_v2 | 52.56 [47.35, 57.40] | 88.37 [85.62, 90.93] | 0 |
| mg4_occlusion_acl_v2 | 43.82 [37.80, 49.44] | 88.81 [85.98, 91.38] | 29 |
| mg4_sonly_ont_v2 | 50.77 [45.05, 56.15] | 89.56 [86.88, 92.00] | 0 |
| mg4_cfbind_obs_g015_v3 | 51.95 [46.38, 56.92] | 89.45 [86.62, 92.02] | 0 |
| mg4_v2_obs_g045 | 53.20 [47.49, 58.33] | 88.27 [85.27, 91.05] | 0 |
| mg4_v2_hybrid_g025 | 49.40 [43.80, 54.51] | 89.13 [86.20, 91.76] | 0 |
| q9_outcome_acl_v2 | 64.15 [59.74, 68.39] | 88.05 [85.64, 90.33] | 0 |
| q9_occlusion_acl_v2 | 66.49 [62.62, 70.26] | 81.70 [78.64, 84.66] | 0 |
| q9_sonly_ont_v2 | 58.64 [53.36, 63.60] | 92.79 [90.80, 94.66] | 0 |
| q9_cfbind_g045_v2 | 61.29 [56.16, 65.99] | 91.07 [88.96, 92.99] | 0 |
| q9_v2_direct_g045 | 58.66 [52.85, 64.01] | 92.03 [90.02, 93.89] | 0 |
| q9_v2_direct_g030 | 60.43 [55.04, 65.37] | 91.39 [89.22, 93.39] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | +1.25 [-1.53, +4.19] | -1.18 [-2.51, +0.00] |
| mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | -2.55 [-4.98, -0.11] | -0.32 [-1.38, +0.66] |
| mg4_v2_hybrid_g025 | mg4_v2_obs_g045 | -3.80 [-6.21, -1.51] | +0.86 [-0.11, +1.90] |
| q9_v2_direct_g045 | q9_cfbind_g045_v2 | -2.62 [-4.80, -0.67] | +0.97 [+0.22, +1.74] |
| q9_v2_direct_g030 | q9_cfbind_g045_v2 | -0.85 [-2.58, +0.65] | +0.32 [-0.33, +1.00] |
| q9_v2_direct_g030 | q9_v2_direct_g045 | +1.77 [-0.25, +3.93] | -0.65 [-1.32, -0.10] |

### SkinCon, seen findings only

301 questions from 301 cases. Reference counts are absent 163, present 138.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| mg4_outcome_acl_v2 | 87.36 [83.33, 91.24] | 88.96 [84.05, 93.25] | 0 |
| mg4_occlusion_acl_v2 | 86.23 [81.92, 90.21] | 88.34 [83.44, 93.25] | 1 |
| mg4_sonly_ont_v2 | 88.00 [83.94, 91.81] | 90.18 [85.28, 94.48] | 0 |
| mg4_cfbind_obs_g015_v3 | 87.05 [82.91, 90.91] | 88.34 [83.44, 93.25] | 0 |
| mg4_v2_obs_g045 | 87.54 [83.56, 91.23] | 87.73 [82.82, 92.64] | 0 |
| mg4_v2_hybrid_g025 | 86.96 [82.78, 90.91] | 88.96 [84.05, 93.25] | 0 |
| q9_outcome_acl_v2 | 88.57 [84.67, 92.20] | 88.96 [84.05, 93.25] | 0 |
| q9_occlusion_acl_v2 | 88.50 [84.81, 91.99] | 86.50 [80.98, 91.41] | 0 |
| q9_sonly_ont_v2 | 89.05 [85.19, 92.70] | 91.41 [87.12, 95.71] | 0 |
| q9_cfbind_g045_v2 | 89.61 [85.92, 93.09] | 90.18 [85.28, 94.48] | 0 |
| q9_v2_direct_g045 | 89.61 [85.92, 93.09] | 90.18 [85.28, 94.48] | 0 |
| q9_v2_direct_g030 | 90.32 [86.74, 93.62] | 90.80 [85.89, 95.09] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | +0.49 [-0.63, +1.96] | -0.61 [-1.84, +0.00] |
| mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | -0.09 [-1.89, +1.65] | +0.61 [-1.23, +3.07] |
| mg4_v2_hybrid_g025 | mg4_v2_obs_g045 | -0.59 [-2.32, +0.93] | +1.23 [+0.00, +3.07] |
| q9_v2_direct_g045 | q9_cfbind_g045_v2 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| q9_v2_direct_g030 | q9_cfbind_g045_v2 | +0.72 [-0.78, +2.28] | +0.61 [+0.00, +1.84] |
| q9_v2_direct_g030 | q9_v2_direct_g045 | +0.72 [-0.78, +2.28] | +0.61 [+0.00, +1.84] |

### IU-Xray

91 questions from 91 cases. Reference counts are absent 78, present 13.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| mg4_outcome_acl_v2 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| mg4_occlusion_acl_v2 | 78.26 [55.56, 96.00] | 98.72 [96.15, 100.00] | 0 |
| mg4_sonly_ont_v2 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| mg4_cfbind_obs_g015_v3 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| mg4_v2_obs_g045 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| mg4_v2_hybrid_g025 | 84.62 [69.23, 96.30] | 97.44 [93.59, 100.00] | 0 |
| q9_outcome_acl_v2 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| q9_occlusion_acl_v2 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| q9_sonly_ont_v2 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| q9_cfbind_g045_v2 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| q9_v2_direct_g045 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| q9_v2_direct_g030 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | -3.67 [-10.34, +0.00] | -1.28 [-3.85, +0.00] |
| mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | -7.05 [-16.00, +0.00] | -2.56 [-6.41, +0.00] |
| mg4_v2_hybrid_g025 | mg4_v2_obs_g045 | -3.38 [-10.29, +0.00] | -1.28 [-3.85, +0.00] |
| q9_v2_direct_g045 | q9_cfbind_g045_v2 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| q9_v2_direct_g030 | q9_cfbind_g045_v2 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| q9_v2_direct_g030 | q9_v2_direct_g045 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

### Derm7pt diagnosis, distinct views

176 questions from 176 cases. Reference counts are basal cell carcinoma 7, melanoma 54, nevus 88, other 19, seborrheic keratosis 8.

| Policy | BAcc | Mal. Sens. | Invalid |
| --- | ---: | ---: | ---: |
| mg4_outcome_acl_v2 | 62.69 [56.12, 70.02] | 53.70 [40.74, 66.67] | 0 |
| mg4_occlusion_acl_v2 | 59.11 [53.73, 64.37] | 61.11 [48.15, 74.07] | 2 |
| mg4_sonly_ont_v2 | 64.53 [55.83, 72.89] | 64.81 [51.85, 77.78] | 0 |
| mg4_cfbind_obs_g015_v3 | 60.70 [55.41, 65.66] | 55.56 [42.59, 68.52] | 0 |
| mg4_v2_obs_g045 | 58.14 [52.96, 63.12] | 37.04 [24.07, 50.00] | 0 |
| mg4_v2_hybrid_g025 | 59.59 [54.38, 64.63] | 50.00 [37.04, 62.96] | 0 |
| q9_outcome_acl_v2 | 62.87 [52.79, 72.62] | 59.26 [46.30, 72.22] | 0 |
| q9_occlusion_acl_v2 | 60.88 [51.34, 70.11] | 62.96 [50.00, 75.93] | 0 |
| q9_sonly_ont_v2 | 58.67 [49.71, 67.30] | 62.96 [50.00, 75.93] | 0 |
| q9_cfbind_g045_v2 | 57.10 [48.13, 65.85] | 59.26 [46.30, 72.22] | 0 |
| q9_v2_direct_g045 | 62.99 [53.21, 72.30] | 62.96 [50.00, 75.93] | 0 |
| q9_v2_direct_g030 | 62.16 [52.45, 71.59] | 62.96 [50.00, 75.93] | 0 |

| Left | Right | BAcc | Mal. Sens. |
| --- | --- | ---: | ---: |
| mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | -2.57 [-4.93, -0.35] | -18.52 [-29.63, -9.26] |
| mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | -1.11 [-3.19, +0.82] | -5.56 [-14.81, +3.70] |
| mg4_v2_hybrid_g025 | mg4_v2_obs_g045 | +1.46 [-0.48, +3.54] | +12.96 [+5.56, +22.22] |
| q9_v2_direct_g045 | q9_cfbind_g045_v2 | +5.88 [+0.23, +12.56] | +3.70 [-5.56, +12.96] |
| q9_v2_direct_g030 | q9_cfbind_g045_v2 | +5.06 [-0.14, +11.42] | +3.70 [-5.56, +12.96] |
| q9_v2_direct_g030 | q9_v2_direct_g045 | -0.83 [-3.39, +0.91] | +0.00 [+0.00, +0.00] |

### Derm7pt checklist, distinct views

1,232 questions from 176 cases. Reference counts are absent 901, present 331.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| mg4_outcome_acl_v2 | 53.31 [48.06, 58.11] | 88.79 [86.02, 91.39] | 0 |
| mg4_occlusion_acl_v2 | 44.73 [38.65, 50.26] | 89.35 [86.59, 91.92] | 26 |
| mg4_sonly_ont_v2 | 51.67 [45.89, 57.05] | 89.90 [87.24, 92.35] | 0 |
| mg4_cfbind_obs_g015_v3 | 52.71 [47.13, 57.69] | 89.90 [87.07, 92.50] | 0 |
| mg4_v2_obs_g045 | 53.63 [47.87, 58.66] | 88.57 [85.53, 91.41] | 0 |
| mg4_v2_hybrid_g025 | 50.18 [44.56, 55.11] | 89.35 [86.35, 92.06] | 0 |
| q9_outcome_acl_v2 | 64.71 [60.26, 68.81] | 88.24 [85.71, 90.54] | 0 |
| q9_occlusion_acl_v2 | 66.94 [63.03, 70.69] | 82.02 [78.88, 84.95] | 0 |
| q9_sonly_ont_v2 | 59.18 [53.86, 64.07] | 92.90 [90.83, 94.73] | 0 |
| q9_cfbind_g045_v2 | 61.85 [56.62, 66.48] | 91.12 [88.98, 93.13] | 0 |
| q9_v2_direct_g045 | 59.19 [53.36, 64.51] | 92.12 [90.06, 94.03] | 0 |
| q9_v2_direct_g030 | 60.99 [55.46, 65.93] | 91.45 [89.21, 93.51] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | +0.92 [-1.86, +3.77] | -1.33 [-2.63, -0.22] |
| mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | -2.53 [-4.96, -0.09] | -0.55 [-1.56, +0.35] |
| mg4_v2_hybrid_g025 | mg4_v2_obs_g045 | -3.45 [-5.77, -1.19] | +0.78 [-0.23, +1.80] |
| q9_v2_direct_g045 | q9_cfbind_g045_v2 | -2.65 [-4.88, -0.63] | +1.00 [+0.23, +1.77] |
| q9_v2_direct_g030 | q9_cfbind_g045_v2 | -0.86 [-2.63, +0.71] | +0.33 [-0.34, +1.01] |
| q9_v2_direct_g030 | q9_v2_direct_g045 | +1.79 [-0.30, +3.93] | -0.67 [-1.43, +0.00] |

Estimates a4e9c7b5681ec1897e3737dd77337b159917a34b4946e10dbe4804c7b3a73c04. Independent verification 6a9b559813336548645ff89f13b0b85a2282fb25701446e84c84d915bf37f589. Maximum absolute discrepancy 1.11e-16. The intervals condition on one training seed and the screened development sample.

## Verify first answers for q9_v2_direct_g030 · 2026-12-24T06:03:58Z

Qwen3.5-9B with CausalDDx-v2-direct-030-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 767 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 151 | 51.39 | 25.06 | 30.52 | 18.81 | — | — |
| Derm7pt | structured | 395 | 0 | 75.44 | 55.60 | 55.65 | 65.35 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.44 | 55.60 | 55.65 | 65.35 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.92 | — | 53.83 | — | 90.90 | 60.75 |
| Derm7pt checklist | structured | 2765 | 0 | 82.17 | — | 50.02 | — | 92.79 | 59.02 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 82.17 | — | 50.02 | — | 92.79 | 59.02 |
| SkinCon | raw | 31008 | 0 | 93.04 | — | 32.94 | — | 93.61 | 61.20 |
| SkinCon | structured | 31008 | 0 | 93.64 | — | 32.81 | — | 94.40 | 62.72 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.64 | — | 32.81 | — | 94.40 | 62.72 |
| IU-Xray | raw | 607 | 0 | 98.19 | — | 61.09 | — | 99.46 | 88.66 |
| IU-Xray | structured | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| MedThinkVQA | raw | 720 | 595 | 7.64 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.06 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.06 | — | — | — | — | — |
| DDI | raw | 656 | 11 | 62.35 | 64.88 | 60.23 | 70.18 | — | — |
| DDI V–VI | raw | 207 | 9 | 60.87 | 57.80 | 56.18 | 52.08 | — | — |
| DDI | structured | 656 | 0 | 64.79 | 65.58 | 61.37 | 67.25 | — | — |
| DDI V–VI | structured | 207 | 0 | 63.29 | 58.65 | 56.25 | 50.00 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 64.79 | 65.58 | 61.37 | 67.25 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 63.29 | 58.65 | 56.25 | 50.00 | — | — |
| Fitzpatrick17k | raw | 3000 | 10 | 76.47 | 76.47 | 76.26 | 64.67 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.87 | 77.87 | 77.65 | 68.00 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.87 | 77.87 | 77.65 | 68.00 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7. Prediction set 22e680b3c3efc357da2beb065268284795b049346bc2ed1878c0ed3d340d8b3b. Clinical replay 2d5755d319a510dbca5b5c1163d55816eb934d343ad08d138acaaf9df2766852.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 7e472c6ad18ef2f09b5a4329333dbef674a6423261a534c3e885b435f8028f01 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 7c7a4c67fea079ba4dd77e3a8dbac6fdad9060e2e50ee8e7845799e7dc4721de | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 1cbde39cad7176d2f0e9303220397345f86485de7c366e6fa1aa3a65ea496063 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 3e364f0fb80a5710b47423e1b78154d50631475d1a6dce82c4f5d3b0dce6ab3d | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | cf9921cc01845c0a6c48e7ad3a6267ba0c08a96713a3bc799089d4e4ee96a909 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 219e814da35a5445b90fedd6549afb3c58c0571d3bc987610eee9ee91ab49b8b | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 34d7bb5edc356cfd8965fc68f1e0b70c05bc4fd6778b13de9d5ee003a76964be | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Reconcile development balanced accuracy with paired class counts · 2026-12-24T06:04:22Z

We investigated the sensitivity of five-class balanced accuracy to sparse development classes after observing different directions in the development and locked evaluation summaries. This descriptive check uses only the sealed development predictions and screened development labels. It covers all six registered comparisons on both development panels. It makes no selection, parameter change or new claim about out-of-sample performance.

On the 181-case panel Qwen direct 0.045 gained 6.62 percentage points relative to its v1 control. One additional correct seborrheic keratosis classification among eight accounted for 2.50 points. Two net gains in other accounted for 1.82 points, seven in nevus for 1.59, and two in melanoma for 0.71. The basal cell carcinoma count stayed level. The same change of one correct case is worth 2.86 points for basal cell carcinoma but only 0.23 for nevus. These counts illustrate sensitivity to composition. They cannot determine why performance differed across splits.

Each entry below gives correct classifications divided by class size. Distinct uses the registered 176-case subset with distinct views. These panels overlap. BCC denotes basal cell carcinoma and SK denotes seborrheic keratosis.

| Development | Policy | BCC | Melanoma | Nevus | Other | SK |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Full | mg4_cfbind_obs_g015_v3 | 7/7 | 30/56 | 70/88 | 13/22 | 0/8 |
| Full | mg4_occlusion_acl_v2 | 7/7 | 33/56 | 72/88 | 10/22 | 0/8 |
| Full | mg4_outcome_acl_v2 | 7/7 | 29/56 | 74/88 | 12/22 | 1/8 |
| Full | mg4_sonly_ont_v2 | 6/7 | 35/56 | 71/88 | 15/22 | 1/8 |
| Full | mg4_v2_hybrid_g025 | 7/7 | 27/56 | 70/88 | 13/22 | 0/8 |
| Full | mg4_v2_obs_g045 | 7/7 | 20/56 | 75/88 | 13/22 | 0/8 |
| Full | q9_cfbind_g045_v2 | 6/7 | 32/56 | 71/88 | 10/22 | 1/8 |
| Full | q9_occlusion_acl_v2 | 6/7 | 34/56 | 78/88 | 8/22 | 2/8 |
| Full | q9_outcome_acl_v2 | 6/7 | 32/56 | 79/88 | 8/22 | 3/8 |
| Full | q9_sonly_ont_v2 | 6/7 | 34/56 | 70/88 | 10/22 | 1/8 |
| Full | q9_v2_direct_g030 | 6/7 | 34/56 | 79/88 | 10/22 | 2/8 |
| Full | q9_v2_direct_g045 | 6/7 | 34/56 | 78/88 | 12/22 | 2/8 |
| Distinct | mg4_cfbind_obs_g015_v3 | 7/7 | 30/54 | 70/88 | 13/19 | 0/8 |
| Distinct | mg4_occlusion_acl_v2 | 7/7 | 33/54 | 72/88 | 10/19 | 0/8 |
| Distinct | mg4_outcome_acl_v2 | 7/7 | 29/54 | 74/88 | 12/19 | 1/8 |
| Distinct | mg4_sonly_ont_v2 | 6/7 | 35/54 | 71/88 | 15/19 | 1/8 |
| Distinct | mg4_v2_hybrid_g025 | 7/7 | 27/54 | 70/88 | 13/19 | 0/8 |
| Distinct | mg4_v2_obs_g045 | 7/7 | 20/54 | 75/88 | 13/19 | 0/8 |
| Distinct | q9_cfbind_g045_v2 | 6/7 | 32/54 | 71/88 | 9/19 | 1/8 |
| Distinct | q9_occlusion_acl_v2 | 6/7 | 34/54 | 78/88 | 8/19 | 2/8 |
| Distinct | q9_outcome_acl_v2 | 6/7 | 32/54 | 79/88 | 8/19 | 3/8 |
| Distinct | q9_sonly_ont_v2 | 6/7 | 34/54 | 70/88 | 10/19 | 1/8 |
| Distinct | q9_v2_direct_g030 | 6/7 | 34/54 | 79/88 | 9/19 | 2/8 |
| Distinct | q9_v2_direct_g045 | 6/7 | 34/54 | 78/88 | 10/19 | 2/8 |

Each class entry below gives the counts correct only on the left / only on the right, followed in parentheses by the net contribution in percentage points. This is 100 times the count difference divided by five times that class size. Exact rational sums reproduce all twelve signed point differences. The intervals are the original paired cluster bootstrap intervals with 10,000 draws. They do not cover variation across training seeds. Rounded contributions may differ slightly from the independently rounded total.

| Development | Left | Right | BCC | Melanoma | Nevus | Other | SK | BAcc difference, pp [95% interval] |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | 0/0 (+0.00) | 0/10 (-3.57) | 5/0 (+1.14) | 0/0 (+0.00) | 0/0 (+0.00) | -2.44 [-4.71, -0.29] |
| Full | mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | 0/0 (+0.00) | 2/5 (-1.07) | 1/1 (+0.00) | 0/0 (+0.00) | 0/0 (+0.00) | -1.07 [-3.08, +0.81] |
| Full | mg4_v2_hybrid_g025 | mg4_v2_obs_g045 | 0/0 (+0.00) | 7/0 (+2.50) | 0/5 (-1.14) | 0/0 (+0.00) | 0/0 (+0.00) | +1.36 [-0.52, +3.41] |
| Full | q9_v2_direct_g045 | q9_cfbind_g045_v2 | 0/0 (+0.00) | 4/2 (+0.71) | 7/0 (+1.59) | 3/1 (+1.82) | 1/0 (+2.50) | +6.62 [+1.01, +13.15] |
| Full | q9_v2_direct_g030 | q9_cfbind_g045_v2 | 0/0 (+0.00) | 4/2 (+0.71) | 8/0 (+1.82) | 2/2 (+0.00) | 1/0 (+2.50) | +5.03 [-0.71, +11.66] |
| Full | q9_v2_direct_g030 | q9_v2_direct_g045 | 0/0 (+0.00) | 0/0 (+0.00) | 2/1 (+0.23) | 0/2 (-1.82) | 0/0 (+0.00) | -1.59 [-4.55, +0.45] |
| Distinct | mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | 0/0 (+0.00) | 0/10 (-3.70) | 5/0 (+1.14) | 0/0 (+0.00) | 0/0 (+0.00) | -2.57 [-4.93, -0.35] |
| Distinct | mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | 0/0 (+0.00) | 2/5 (-1.11) | 1/1 (+0.00) | 0/0 (+0.00) | 0/0 (+0.00) | -1.11 [-3.19, +0.82] |
| Distinct | mg4_v2_hybrid_g025 | mg4_v2_obs_g045 | 0/0 (+0.00) | 7/0 (+2.59) | 0/5 (-1.14) | 0/0 (+0.00) | 0/0 (+0.00) | +1.46 [-0.48, +3.54] |
| Distinct | q9_v2_direct_g045 | q9_cfbind_g045_v2 | 0/0 (+0.00) | 4/2 (+0.74) | 7/0 (+1.59) | 2/1 (+1.05) | 1/0 (+2.50) | +5.88 [+0.23, +12.56] |
| Distinct | q9_v2_direct_g030 | q9_cfbind_g045_v2 | 0/0 (+0.00) | 4/2 (+0.74) | 8/0 (+1.82) | 1/1 (+0.00) | 1/0 (+2.50) | +5.06 [-0.14, +11.42] |
| Distinct | q9_v2_direct_g030 | q9_v2_direct_g045 | 0/0 (+0.00) | 0/0 (+0.00) | 2/1 (+0.23) | 0/1 (-1.05) | 0/0 (+0.00) | -0.83 [-3.39, +0.91] |

A second run reproduced the complete aggregate file byte for byte. The development receipt is a4e9c7b5681ec1897e3737dd77337b159917a34b4946e10dbe4804c7b3a73c04. Count receipt babb58df67af80f5a918d8916fca02037f642460c38c3bcdf5f61034c7e96c48. Count program d365a39d6b81a012eda59c7f9378c68c68f3a649a902f8e83d735bd02a949d6e. Both training settings and the evaluation protocol remain fixed.

## Pair clinical outcomes for q9_v2_direct_g030 · 2026-12-24T06:04:46Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 801781c9b6249f8986249b8d405192f2dacd0028722cfd9c72f8378291504903.

### q9_v2_direct_g030 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 74.94 | +0.51 [-1.52, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 55.60 | 57.20 | -1.60 [-5.81, +2.06] |
| Derm7pt | Macro F1 | 395 | 395 | 55.65 | 55.76 | -0.10 [-3.54, +2.96] |
| Derm7pt | Sensitivity | 395 | 395 | 65.35 | 60.40 | +4.95 [+0.00, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.02 | 61.98 | -2.96 [-5.30, -0.85] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.79 | 89.21 | +3.58 [+2.57, +4.62] |
| SkinCon | Positive F1 | 31008 | 644 | 62.72 | 62.85 | -0.13 [-0.65, +0.41] |
| SkinCon | Specificity | 31008 | 644 | 94.40 | 94.42 | -0.01 [-0.12, +0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.33 | 65.59 | -0.26 [-0.78, +0.25] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.62 | 93.58 | +0.04 [-0.08, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.96 | 28.28 | +3.68 [+0.52, +7.06] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 97.44 | -0.21 [-0.41, +0.00] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.33 | -0.28 [-1.39, +0.69] |
| DDI | Acc | 656 | 656 | 64.79 | 61.74 | +3.05 [+0.46, +5.64] |
| DDI | BAcc | 656 | 656 | 65.58 | 64.85 | +0.74 [-2.15, +3.61] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.03, +0.62] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 59.42 | +3.86 [-0.97, +8.71] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 59.04 | -0.39 [-6.76, +5.90] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.87 | 77.67 | +0.20 [-0.83, +1.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.87 | 77.67 | +0.20 [-0.84, +1.21] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.00 | 70.20 | -2.20 [-3.83, -0.65] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 51.39 | 21.27 | +30.13 [+26.08, +34.43] |
| Derm7pt | BAcc | 395 | 395 | 25.06 | 9.56 | +15.51 [+12.50, +18.71] |
| Derm7pt | Macro F1 | 395 | 395 | 30.52 | 14.98 | +15.54 [+11.56, +19.54] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 9.90 | +8.91 [+2.97, +14.85] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.75 | 61.95 | -1.20 [-3.39, +0.91] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 88.00 | +2.90 [+1.92, +3.91] |
| SkinCon | Positive F1 | 31008 | 644 | 61.20 | 62.00 | -0.80 [-1.32, -0.27] |
| SkinCon | Specificity | 31008 | 644 | 93.61 | 94.04 | -0.43 [-0.54, -0.32] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.23 | 64.91 | -0.69 [-1.21, -0.16] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.88 | 93.25 | -0.37 [-0.49, -0.23] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.17 | 28.04 | +1.13 [-1.24, +3.69] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.23 | 96.90 | -0.67 [-0.91, -0.45] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.23 | +1.43 [-2.07, +5.34] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 7.64 | 5.28 | +2.36 [+1.39, +3.61] |
| DDI | Acc | 656 | 656 | 62.35 | 58.54 | +3.81 [+1.52, +6.10] |
| DDI | BAcc | 656 | 656 | 64.88 | 62.49 | +2.39 [+0.16, +4.60] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 70.76 | -0.58 [-4.14, +2.87] |
| DDI-V-VI | Acc | 207 | 207 | 60.87 | 54.59 | +6.28 [+1.45, +11.59] |
| DDI-V-VI | BAcc | 207 | 207 | 57.80 | 54.44 | +3.36 [-2.09, +8.83] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 54.17 | -2.08 [-11.36, +7.02] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.47 | 75.63 | +0.83 [-0.33, +2.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.47 | 75.63 | +0.83 [-0.34, +2.00] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.67 | 67.20 | -2.53 [-4.52, -0.61] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 74.94 | +0.51 [-1.52, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 55.60 | 57.20 | -1.60 [-5.81, +2.06] |
| Derm7pt | Macro F1 | 395 | 395 | 55.65 | 55.59 | +0.06 [-3.39, +3.13] |
| Derm7pt | Sensitivity | 395 | 395 | 65.35 | 60.40 | +4.95 [+0.00, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.02 | 61.98 | -2.96 [-5.30, -0.85] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.79 | 89.21 | +3.58 [+2.57, +4.62] |
| SkinCon | Positive F1 | 31008 | 644 | 62.72 | 62.85 | -0.13 [-0.65, +0.41] |
| SkinCon | Specificity | 31008 | 644 | 94.40 | 94.42 | -0.01 [-0.12, +0.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.33 | 65.59 | -0.26 [-0.78, +0.25] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.62 | 93.58 | +0.04 [-0.08, +0.17] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.96 | 28.28 | +3.68 [+0.52, +7.06] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 97.44 | -0.21 [-0.41, +0.00] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.33 | -0.28 [-1.39, +0.69] |
| DDI | Acc | 656 | 656 | 64.79 | 61.74 | +3.05 [+0.46, +5.64] |
| DDI | BAcc | 656 | 656 | 65.58 | 64.85 | +0.74 [-2.15, +3.61] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.03, +0.62] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 59.42 | +3.86 [-0.97, +8.71] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 59.04 | -0.39 [-6.76, +5.90] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.87 | 77.67 | +0.20 [-0.83, +1.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.87 | 77.67 | +0.20 [-0.84, +1.21] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.00 | 70.20 | -2.20 [-3.83, -0.65] |

### q9_v2_direct_g030 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 75.95 | -0.51 [-2.78, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 55.60 | 61.58 | -5.98 [-10.40, -2.25] |
| Derm7pt | Macro F1 | 395 | 395 | 55.65 | 58.61 | -2.96 [-6.57, +0.17] |
| Derm7pt | Sensitivity | 395 | 395 | 65.35 | 67.33 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.02 | 58.00 | +1.02 [-0.68, +2.74] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.79 | 93.90 | -1.11 [-1.80, -0.48] |
| SkinCon | Positive F1 | 31008 | 644 | 62.72 | 64.52 | -1.80 [-2.41, -1.18] |
| SkinCon | Specificity | 31008 | 644 | 94.40 | 95.30 | -0.89 [-1.02, -0.77] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.33 | 67.13 | -1.80 [-2.39, -1.20] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.62 | 94.50 | -0.88 [-1.02, -0.74] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.96 | 28.57 | +3.39 [-0.62, +7.64] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 98.17 | -0.94 [-1.19, -0.70] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.19 | -0.14 [-0.97, +0.69] |
| DDI | Acc | 656 | 656 | 64.79 | 58.99 | +5.79 [+3.35, +8.23] |
| DDI | BAcc | 656 | 656 | 65.58 | 64.13 | +1.46 [-1.33, +4.04] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-12.41, -3.23] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.97 | +5.31 [+0.48, +10.14] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 61.01 | -2.36 [-8.27, +3.27] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 66.67 | -16.67 [-27.66, -6.98] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.87 | 78.87 | -1.00 [-1.93, -0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.87 | 78.87 | -1.00 [-1.90, -0.08] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.00 | 74.53 | -6.53 [-7.98, -5.12] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 51.39 | 29.11 | +22.28 [+18.48, +26.33] |
| Derm7pt | BAcc | 395 | 395 | 25.06 | 15.02 | +10.04 [+7.32, +13.05] |
| Derm7pt | Macro F1 | 395 | 395 | 30.52 | 22.31 | +8.21 [+4.70, +11.96] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 26.73 | -7.92 [-13.86, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.75 | 57.67 | +3.08 [+1.08, +5.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 92.98 | -2.08 [-2.86, -1.32] |
| SkinCon | Positive F1 | 31008 | 644 | 61.20 | 64.15 | -2.95 [-3.62, -2.26] |
| SkinCon | Specificity | 31008 | 644 | 93.61 | 94.99 | -1.39 [-1.54, -1.24] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.23 | 66.81 | -2.58 [-3.25, -1.92] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.88 | 94.23 | -1.35 [-1.52, -1.18] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.17 | 30.27 | -1.10 [-4.36, +2.37] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.23 | 97.76 | -1.53 [-1.86, -1.21] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 86.02 | +2.64 [-1.48, +7.39] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 7.64 | 3.47 | +4.17 [+2.78, +5.69] |
| DDI | Acc | 656 | 656 | 62.35 | 52.90 | +9.45 [+6.71, +12.20] |
| DDI | BAcc | 656 | 656 | 64.88 | 58.30 | +6.58 [+3.65, +9.49] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 69.59 | +0.58 [-4.17, +5.42] |
| DDI-V-VI | Acc | 207 | 207 | 60.87 | 46.86 | +14.01 [+8.21, +19.81] |
| DDI-V-VI | BAcc | 207 | 207 | 57.80 | 49.41 | +8.39 [+1.43, +15.48] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 54.17 | -2.08 [-14.29, +10.26] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.47 | 74.07 | +2.40 [+1.13, +3.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.47 | 74.07 | +2.40 [+1.15, +3.63] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.67 | 68.13 | -3.47 [-5.41, -1.56] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 75.95 | -0.51 [-2.78, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 55.60 | 61.58 | -5.98 [-10.40, -2.25] |
| Derm7pt | Macro F1 | 395 | 395 | 55.65 | 58.61 | -2.96 [-6.57, +0.17] |
| Derm7pt | Sensitivity | 395 | 395 | 65.35 | 67.33 | -1.98 [-4.95, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.02 | 58.00 | +1.02 [-0.68, +2.74] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.79 | 93.90 | -1.11 [-1.80, -0.48] |
| SkinCon | Positive F1 | 31008 | 644 | 62.72 | 64.52 | -1.80 [-2.41, -1.18] |
| SkinCon | Specificity | 31008 | 644 | 94.40 | 95.30 | -0.89 [-1.02, -0.77] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.33 | 67.13 | -1.80 [-2.39, -1.20] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.62 | 94.50 | -0.88 [-1.02, -0.74] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.96 | 28.57 | +3.39 [-0.62, +7.64] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 98.17 | -0.94 [-1.19, -0.70] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.19 | -0.14 [-0.97, +0.69] |
| DDI | Acc | 656 | 656 | 64.79 | 58.99 | +5.79 [+3.35, +8.23] |
| DDI | BAcc | 656 | 656 | 65.58 | 64.13 | +1.46 [-1.33, +4.04] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-12.41, -3.23] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.97 | +5.31 [+0.48, +10.14] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 61.01 | -2.36 [-8.27, +3.27] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 66.67 | -16.67 [-27.66, -6.98] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.87 | 78.87 | -1.00 [-1.93, -0.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.87 | 78.87 | -1.00 [-1.90, -0.08] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.00 | 74.53 | -6.53 [-7.98, -5.12] |

### q9_v2_direct_g030 minus q9_cfbind_g045_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 72.15 | +3.29 [+0.25, +6.33] |
| Derm7pt | BAcc | 395 | 395 | 55.60 | 63.00 | -7.40 [-14.18, -0.85] |
| Derm7pt | Macro F1 | 395 | 395 | 55.65 | 57.67 | -2.02 [-7.97, +3.29] |
| Derm7pt | Sensitivity | 395 | 395 | 65.35 | 63.37 | +1.98 [-2.97, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.02 | 59.85 | -0.83 [-2.06, +0.30] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.79 | 92.35 | +0.44 [+0.00, +0.89] |
| SkinCon | Positive F1 | 31008 | 644 | 62.72 | 62.08 | +0.64 [+0.18, +1.10] |
| SkinCon | Specificity | 31008 | 644 | 94.40 | 94.11 | +0.30 [+0.20, +0.39] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.33 | 64.98 | +0.34 [-0.13, +0.81] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.62 | 93.35 | +0.27 [+0.16, +0.38] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.96 | 28.97 | +3.00 [+1.20, +4.95] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 96.83 | +0.40 [+0.24, +0.57] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.31 | -1.25 [-2.36, -0.28] |
| DDI | Acc | 656 | 656 | 64.79 | 62.65 | +2.13 [+0.15, +4.27] |
| DDI | BAcc | 656 | 656 | 65.58 | 64.90 | +0.69 [-1.83, +3.11] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 69.59 | -2.34 [-6.70, +1.80] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 61.35 | +1.93 [-1.93, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 58.84 | -0.20 [-4.94, +4.51] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-12.77, +3.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.87 | 77.90 | -0.03 [-0.73, +0.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.87 | 77.90 | -0.03 [-0.74, +0.68] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.00 | 70.53 | -2.53 [-3.59, -1.53] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 51.39 | 48.35 | +3.04 [-0.76, +6.84] |
| Derm7pt | BAcc | 395 | 395 | 25.06 | 32.34 | -7.28 [-11.41, -3.37] |
| Derm7pt | Macro F1 | 395 | 395 | 30.52 | 32.26 | -1.74 [-6.89, +2.82] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 30.69 | -11.88 [-18.81, -4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.75 | 61.38 | -0.62 [-1.90, +0.54] |
| Derm7pt_findings | Specificity | 2765 | 395 | 90.90 | 89.45 | +1.45 [+0.90, +2.05] |
| SkinCon | Positive F1 | 31008 | 644 | 61.20 | 60.22 | +0.98 [+0.55, +1.40] |
| SkinCon | Specificity | 31008 | 644 | 93.61 | 93.15 | +0.46 [+0.35, +0.56] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.23 | 63.29 | +0.94 [+0.51, +1.37] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.88 | 92.45 | +0.43 [+0.31, +0.55] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.17 | 29.83 | -0.66 [-2.87, +1.25] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.23 | 95.67 | +0.56 [+0.35, +0.77] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.76 | +0.90 [+0.00, +3.15] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 7.64 | 7.36 | +0.28 [-0.56, +1.11] |
| DDI | Acc | 656 | 656 | 62.35 | 50.91 | +11.43 [+8.84, +14.18] |
| DDI | BAcc | 656 | 656 | 64.88 | 56.39 | +8.49 [+6.02, +11.01] |
| DDI | Sensitivity | 656 | 656 | 70.18 | 67.84 | +2.34 [-1.20, +6.10] |
| DDI-V-VI | Acc | 207 | 207 | 60.87 | 39.13 | +21.74 [+15.94, +28.02] |
| DDI-V-VI | BAcc | 207 | 207 | 57.80 | 41.47 | +16.33 [+10.62, +22.26] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 45.83 | +6.25 [-2.22, +15.69] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.47 | 68.43 | +8.03 [+6.70, +9.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.47 | 68.43 | +8.03 [+6.71, +9.32] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.67 | 60.40 | +4.27 [+2.35, +6.18] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 72.15 | +3.29 [+0.25, +6.33] |
| Derm7pt | BAcc | 395 | 395 | 55.60 | 63.00 | -7.40 [-14.18, -0.85] |
| Derm7pt | Macro F1 | 395 | 395 | 55.65 | 57.67 | -2.02 [-7.97, +3.29] |
| Derm7pt | Sensitivity | 395 | 395 | 65.35 | 63.37 | +1.98 [-2.97, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.02 | 59.85 | -0.83 [-2.06, +0.30] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.79 | 92.35 | +0.44 [+0.00, +0.89] |
| SkinCon | Positive F1 | 31008 | 644 | 62.72 | 62.08 | +0.64 [+0.18, +1.10] |
| SkinCon | Specificity | 31008 | 644 | 94.40 | 94.11 | +0.30 [+0.20, +0.39] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.33 | 64.98 | +0.34 [-0.13, +0.81] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.62 | 93.35 | +0.27 [+0.16, +0.38] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.96 | 28.97 | +3.00 [+1.20, +4.95] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.23 | 96.83 | +0.40 [+0.24, +0.57] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.31 | -1.25 [-2.36, -0.28] |
| DDI | Acc | 656 | 656 | 64.79 | 62.65 | +2.13 [+0.15, +4.27] |
| DDI | BAcc | 656 | 656 | 65.58 | 64.90 | +0.69 [-1.83, +3.11] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 69.59 | -2.34 [-6.70, +1.80] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 61.35 | +1.93 [-1.93, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 58.65 | 58.84 | -0.20 [-4.94, +4.51] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-12.77, +3.92] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.87 | 77.90 | -0.03 [-0.73, +0.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.87 | 77.90 | -0.03 [-0.74, +0.68] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.00 | 70.53 | -2.53 [-3.59, -1.53] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-24T06:05:20Z

Compare each full-domain policy with Outcome and S-Only Ont. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection.

| Left | Right |
| --- | --- |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 |
| q9_v2_direct_g045 | q9_outcome_acl_v2 |
| q9_v2_direct_g045 | q9_sonly_ont_v2 |
| q9_v2_direct_g030 | q9_outcome_acl_v2 |
| q9_v2_direct_g030 | q9_sonly_ont_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives eight self cells and sixteen transfers. The 24 cells have 9,480 total slots in 192 shards. Require matching input digests across the decoders.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the direct reference using the same 395 first responses per policy.

Release dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. ACL tests 2,069. Protocol f0d9be417afc7cd09e1f62874c06f479437499eb65854b8030e022617146dcd2. Inference 1e17f3549f5bdfa92722caa813230740d3b5f079cba68928064afb8b2b8e7947. Readout 81b0ca5ea2c2c39ac25b6f3c30007fe2c5681a4d7ca691905aea115d09014cd2. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind eight policies to the first structured diagnosis responses · 2026-12-24T06:06:46Z

The two new policies, ontology control and Outcome control share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_v2_hybrid_g025 | 07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c | 6b7068ba0dc3fbaef777dbcdaea6471da051ea7827c14276d8e2d217c48ac3d5 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_v2_obs_g045 | 7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d | 2237a61492739e5d9a5c5a23f6c48c87881e25c884a48bb6b9c92570a3356b81 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_v2_direct_g030 | 5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7 | 7e472c6ad18ef2f09b5a4329333dbef674a6423261a534c3e885b435f8028f01 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_v2_direct_g045 | aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23 | e1c887a88fd2763efb92121ecbbebd5a068e328e365568f6a6b53ea6b84feeee | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | 6c6cf778d7322682e01fea37416b8905a4cae8c388ff5608e4ab4d068e5ea584 |
| design.json | 8a90cff622a5f2f123a2773ab2be12517a76e3a6e9db400f9d15c0aaee644620 |

## Reconcile the four final training streams by domain and cited polarity · 2026-12-24T06:07:19Z

At 600 matched updates the number of paired responses was 1.652× to 1.695× the corresponding v1 count. Derm1M provided 181,461 pairs over the four training runs. Of these, 0 cited an absent finding. The four streams reuse the same prompts.

Each comparison uses the same seed, step numbers and within-rank prompt order. The two policies can generate different responses. The counts retain the multiplicity used in the auxiliary loss. Sampling, coefficients, margins and support rules must be kept in mind when comparing outcomes. The signed prompt and claim streams were reconciled with the training audits. No evaluation data enter this analysis.

| v2 | v1 | Paired occurrences | Paired responses | Ratio | Present erasures | Absent injections | Below margin and cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | mg4_cfbind_obs_g015_v3 | 8,774 → 16,476 | 64,407 → 106,421 | 1.652× | 15,023 → 57,779 | 49,384 → 48,642 | 55,475 → 85,054 |
| mg4_v2_hybrid_g025 | mg4_cfbind_obs_g015_v3 | 8,774 → 16,509 | 64,407 → 109,149 | 1.695× | 15,023 → 60,282 | 49,384 → 48,867 | 55,475 → 71,486 |
| q9_v2_direct_g045 | q9_cfbind_g045_v2 | 9,127 → 17,000 | 68,795 → 115,075 | 1.673× | 17,602 → 63,323 | 51,193 → 51,752 | 14,654 → 33,370 |
| q9_v2_direct_g030 | q9_cfbind_g045_v2 | 9,127 → 16,997 | 68,795 → 115,989 | 1.686× | 17,602 → 64,004 | 51,193 → 51,985 | 14,654 → 31,503 |

### Training opportunities

Each occurrence has eight completions. The unique column collapses repeated training prompt IDs. A prompt is covered when at least one completion has a usable pair. The correctness column is an in-training reward diagnostic. Step times use the training log, which includes different model and hardware configurations across experiments.

| Policy | Paired occurrences | Paired unique prompts | Paired / correct responses | Correct / responses | Seconds / step |
| --- | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | 8,774/19,200 (45.70%) | 6,804/16,731 (40.67%) | 64,407/117,130 (54.99%) | 117,130/153,600 (76.26%) | 19.44 |
| mg4_v2_obs_g045 | 16,476/19,200 (85.81%) | 14,661/16,731 (87.63%) | 106,421/114,584 (92.88%) | 114,584/153,600 (74.60%) | 25.59 |
| mg4_v2_hybrid_g025 | 16,509/19,200 (85.98%) | 14,641/16,731 (87.51%) | 109,149/115,770 (94.28%) | 115,770/153,600 (75.37%) | 25.42 |
| q9_cfbind_g045_v2 | 9,127/19,200 (47.54%) | 6,959/16,731 (41.59%) | 68,795/124,569 (55.23%) | 124,569/153,600 (81.10%) | 15.18 |
| q9_v2_direct_g045 | 17,000/19,200 (88.54%) | 14,754/16,731 (88.18%) | 115,075/124,938 (92.11%) | 124,938/153,600 (81.34%) | 21.88 |
| q9_v2_direct_g030 | 16,997/19,200 (88.53%) | 14,754/16,731 (88.18%) | 115,989/125,624 (92.33%) | 125,624/153,600 (81.79%) | 21.78 |

### Explicit observations in the training targets

These counts refer to rendered target observations, including repeated views of a case. The signed training corpus includes no explicit absent Derm1M targets. Omission remains unknown. The reader still uses its frozen global parameters for this domain. Generated and aligned signs are audited separately from target observations.

| Domain | Training prompts | Present targets | Absent targets |
| --- | ---: | ---: | ---: |
| Derm1M | 44,910 | 81,585 | 0 |
| Derm7pt | 2,728 | 824 | 2,586 |
| SkinCon | 7,872 | 2,595 | 5,277 |
| IU-Xray | 841 | 125 | 716 |

### Responses by domain

Aligned mentions include repetitions across all responses. A correct response may contain both signs. Each correct response contributes once to the four mutually exclusive columns for no aligned observations, no permitted citation, no available placebo or a pair. The legacy Derm1M reader lacked a placebo vocabulary. Paired polarities refer to the single chosen citation.

| Policy | Domain | Paired occurrences | Aligned present | Aligned absent | Correct with absent | Correct | No observations | No citation | No placebo | Pairs | Erasure | Injection | Below margin and cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | Derm1M | 0/9,600 (0.00%) | 145,915 | 0 | 0 | 52,722 | 0 | 0 | 52,722 | 0 | 0 | 0 | 0 |
| mg4_cfbind_obs_g015_v3 | Derm7pt | 4,077/4,800 (84.94%) | 14,218 | 62,577 | 25,073 | 27,760 | 1 | 0 | 0 | 27,759 | 4,828 | 22,931 | 18,827 |
| mg4_cfbind_obs_g015_v3 | SkinCon | 3,512/3,600 (97.56%) | 10,036 | 18,766 | 18,251 | 27,232 | 0 | 0 | 0 | 27,232 | 8,982 | 18,250 | 27,232 |
| mg4_cfbind_obs_g015_v3 | IU-Xray | 1,185/1,200 (98.75%) | 1,274 | 8,326 | 8,203 | 9,416 | 0 | 0 | 0 | 9,416 | 1,213 | 8,203 | 9,416 |
| mg4_v2_obs_g045 | Derm1M | 7,780/9,600 (81.04%) | 145,682 | 0 | 0 | 52,219 | 0 | 8,162 | 0 | 44,057 | 44,057 | 0 | 29,707 |
| mg4_v2_obs_g045 | Derm7pt | 3,978/4,800 (82.88%) | 13,071 | 63,725 | 23,565 | 25,947 | 1 | 0 | 0 | 25,946 | 3,615 | 22,331 | 18,931 |
| mg4_v2_obs_g045 | SkinCon | 3,532/3,600 (98.11%) | 10,111 | 18,691 | 18,109 | 27,025 | 0 | 0 | 0 | 27,025 | 8,916 | 18,109 | 27,023 |
| mg4_v2_obs_g045 | IU-Xray | 1,186/1,200 (98.83%) | 1,253 | 8,347 | 8,202 | 9,393 | 0 | 0 | 0 | 9,393 | 1,191 | 8,202 | 9,393 |
| mg4_v2_hybrid_g025 | Derm1M | 7,767/9,600 (80.91%) | 144,865 | 0 | 0 | 52,373 | 0 | 6,620 | 0 | 45,753 | 45,753 | 0 | 34,925 |
| mg4_v2_hybrid_g025 | Derm7pt | 4,024/4,800 (83.83%) | 14,328 | 62,467 | 24,055 | 26,809 | 1 | 0 | 0 | 26,808 | 4,419 | 22,389 | 16,073 |
| mg4_v2_hybrid_g025 | SkinCon | 3,531/3,600 (98.08%) | 9,931 | 18,871 | 18,274 | 27,175 | 0 | 0 | 0 | 27,175 | 8,901 | 18,274 | 19,370 |
| mg4_v2_hybrid_g025 | IU-Xray | 1,187/1,200 (98.92%) | 1,269 | 8,331 | 8,204 | 9,413 | 0 | 0 | 0 | 9,413 | 1,209 | 8,204 | 1,118 |
| q9_cfbind_g045_v2 | Derm1M | 0/9,600 (0.00%) | 134,630 | 0 | 0 | 55,773 | 1 | 0 | 55,772 | 0 | 0 | 0 | 0 |
| q9_cfbind_g045_v2 | Derm7pt | 4,376/4,800 (91.17%) | 14,250 | 62,536 | 28,033 | 31,623 | 1 | 0 | 0 | 31,622 | 7,180 | 24,442 | 10,411 |
| q9_cfbind_g045_v2 | SkinCon | 3,556/3,600 (98.78%) | 9,903 | 18,897 | 18,531 | 27,661 | 0 | 0 | 0 | 27,661 | 9,130 | 18,531 | 3,045 |
| q9_cfbind_g045_v2 | IU-Xray | 1,195/1,200 (99.58%) | 1,336 | 8,264 | 8,220 | 9,512 | 0 | 0 | 0 | 9,512 | 1,292 | 8,220 | 1,198 |
| q9_v2_direct_g045 | Derm1M | 7,792/9,600 (81.17%) | 133,199 | 0 | 0 | 55,449 | 1 | 9,861 | 0 | 45,587 | 45,587 | 0 | 17,711 |
| q9_v2_direct_g045 | Derm7pt | 4,456/4,800 (92.83%) | 13,996 | 62,789 | 28,812 | 32,368 | 1 | 0 | 0 | 32,367 | 7,300 | 25,067 | 11,197 |
| q9_v2_direct_g045 | SkinCon | 3,557/3,600 (98.81%) | 9,981 | 18,819 | 18,465 | 27,607 | 0 | 0 | 0 | 27,607 | 9,142 | 18,465 | 3,246 |
| q9_v2_direct_g045 | IU-Xray | 1,195/1,200 (99.58%) | 1,338 | 8,262 | 8,220 | 9,514 | 0 | 0 | 0 | 9,514 | 1,294 | 8,220 | 1,216 |
| q9_v2_direct_g030 | Derm1M | 7,803/9,600 (81.28%) | 132,869 | 0 | 0 | 55,698 | 1 | 9,633 | 0 | 46,064 | 46,064 | 0 | 14,951 |
| q9_v2_direct_g030 | Derm7pt | 4,447/4,800 (92.65%) | 14,115 | 62,668 | 29,152 | 32,747 | 1 | 0 | 0 | 32,746 | 7,480 | 25,266 | 11,920 |
| q9_v2_direct_g030 | SkinCon | 3,552/3,600 (98.67%) | 9,974 | 18,826 | 18,494 | 27,658 | 0 | 0 | 0 | 27,658 | 9,164 | 18,494 | 3,416 |
| q9_v2_direct_g030 | IU-Xray | 1,195/1,200 (99.58%) | 1,335 | 8,265 | 8,225 | 9,521 | 0 | 0 | 0 | 9,521 | 1,296 | 8,225 | 1,216 |

### Binding term before coefficient and gradient aggregation

For each pair, define the gap as placebo minus cited gold log probability. The last two fractions average over updates with the full per-update pair count as denominator. The final column also requires a gap strictly below the margin and a raw combined loss strictly below the cap. Ties at the cap are listed separately. The margin and cap were 0.30 and 1.0 for v1, 0.50 and 1.5 for the completed MedGemma 0.045 arm, and 0.40 and 1.0 for the three amended arms. These counts cannot measure gradient magnitudes, the separate anchor gradient or clinical efficacy.

| Policy | λ binding | Below margin | Over cap | At cap | Below margin and cap | Absent below both | Mean absent share | Mean absent share below both |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | 0.015 | 59,864 | 6,983 | 71 | 55,475 | 42,150 | 76.61% | 65.56% |
| mg4_v2_obs_g045 | 0.045 | 93,351 | 11,749 | 229 | 85,054 | 42,788 | 45.66% | 40.24% |
| mg4_v2_hybrid_g025 | 0.025 | 82,249 | 15,922 | 101 | 71,486 | 25,483 | 44.76% | 23.40% |
| q9_cfbind_g045_v2 | 0.045 | 15,864 | 1,787 | 0 | 14,654 | 10,519 | 74.37% | 15.28% |
| q9_v2_direct_g045 | 0.045 | 38,441 | 6,913 | 0 | 33,370 | 11,257 | 45.01% | 9.83% |
| q9_v2_direct_g030 | 0.03 | 36,161 | 6,344 | 0 | 31,503 | 11,772 | 44.85% | 10.20% |

Training target SHA-256 eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea. Coverage audit and tests in dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. The 129 focused tests include the training coverage checks. The ACL cohort passed 2,069 tests. The three alternative cohorts each had one expected skip. The registered clinical, signature and training programs remain unchanged.

| Policy | Coverage receipt SHA-256 | 70-hour guard SHA-256 |
| --- | ---: | ---: |
| mg4_v2_obs_g045 | a6c3401e2bf1b5d8d34413f8adeb32b7c979073b7f1e270a832991092e884773 | c8d9db7af284002103cdf4a69958c83d720fe48bec1b04d1cdfb57dadbad745e |
| mg4_v2_hybrid_g025 | 6721f8c2045e0563d76dcf1b884733162d094b881171d26f724a4f1843d2e91e | a50d43ccc1528fa128cc22ab8734323970d2cbb9014e8ee17387d2df4e7bd955 |
| q9_v2_direct_g045 | f5c4a3637b7e10520a8aedb6a87e6eff21a166d2bbb037729616758d49d0217d | 567f5cbc3ef68a4106e8f2a0285378281a3ad72b1ac99c3f4b631ca5a056f1da |
| q9_v2_direct_g030 | 2a6b440b9008d3e686c99176a29218e3d43b632c2baed72971cdfc0a7c055e3c | 1f80b0835819056a0a4bfbb9c695996451684a74466268ab750895872ce7e093 |

## Reconcile both prefixes and all four training endpoints · 2026-12-24T06:07:48Z

All 600-step training streams matched on prompt order. The tables retain each observed answer path, including those whose opening tag and label would tokenize differently together. No clinical score enters the comparison.

This is an exploratory diagnostic on signed training responses. The cutoffs below describe the observed distribution. They do not define a selection rule. At seed 2027 each policy received 19,200 prompt occurrences and 153,600 sampled completions. Each backbone has a historical matched-dose comparison of direct and observation-conditioned training. The realized answers, labels of selected citations, eligible groups and checkpoint trajectories can differ. The two v2 settings also change other training factors. The tables do not isolate an effect of the prefix on a fixed policy.

### Binary finding tasks

The finding tasks are Derm7pt checklist, SkinCon and IU-Xray. Focus match requires that the single chosen observation has both the concept asked about and its reference sign. A score is the exponential of the summed log probabilities of the training answer tokens after the supplied prefix, without a closing tag or normalization over alternatives. The high column requires this score to be at least 0.999 for intact, cited and control inputs. Zero means that all three stored log probabilities are zero at recorded precision. The second high count uses the separate no-gradient scoring pass with its own batching. Equal edited scores can coexist with an open hinge. The records alone cannot establish the gradient magnitude at any layer.

| Policy | λ binding | Pairs | Focus match | High on all three | All logs zero | Edited logs equal | Below margin and cap | High on separate pass |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 0.015 | 52,342 | 52,337 | 4,683/52,342 (8.947%) | 19 | 205 | 31,222 | 4,656 |
| mg4_cfbind_obs_g015_v3 | 0.015 | 52,155 | 52,154 | 52,153/52,155 (99.996%) | 51,624 | 51,726 | 52,155 | 52,155 |
| mg4_v2_obs_g045 | 0.045 | 51,658 | 51,657 | 51,595/51,658 (99.878%) | 49,574 | 49,866 | 51,656 | 51,585 |
| mg4_v2_hybrid_g025 | 0.025 | 51,960 | 51,959 | 14,348/51,960 (27.614%) | 7,674 | 7,863 | 33,522 | 14,358 |
| q9_cfbind_g045_v2 | 0.045 | 54,031 | 54,031 | 2,020/54,031 (3.739%) | 0 | 27 | 5,575 | 2,019 |
| q9_cfbind_obs_g045_v3 | 0.045 | 53,879 | 53,879 | 10,447/53,879 (19.390%) | 0 | 31 | 19,242 | 10,460 |
| q9_v2_direct_g045 | 0.045 | 53,930 | 53,930 | 1,607/53,930 (2.980%) | 0 | 0 | 6,026 | 1,612 |
| q9_v2_direct_g030 | 0.03 | 54,068 | 54,068 | 956/54,068 (1.768%) | 0 | 0 | 6,351 | 943 |

### All training tasks

Low requires all three scores at most 0.001. The raw combined loss must be strictly below the cap and the placebo minus cited log-probability gap strictly below the margin to count as below both. A cap discrepancy means that the no-gradient and update passes disagree about exceeding the cap on the same pair. The update pass supplies the actual training loss. The signed replay reconciles that loss, the open-hinge test before the cap and the mean squared placebo shift at every optimizer step.

| Policy | Pairs | Absent | Below margin | Below both | High and below both | Low | At cap | Over cap | Cap discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 65,441 | 50,471 | 41,882 | 39,121 | 10,595 | 5,398 | 54 | 4,213 | 1,034 |
| mg4_cfbind_obs_g015_v3 | 64,407 | 49,384 | 59,864 | 55,475 | 54,641 | 9,270 | 71 | 6,983 | 1,862 |
| mg4_v2_obs_g045 | 106,421 | 48,642 | 93,351 | 85,054 | 78,644 | 25,146 | 229 | 11,749 | 3,706 |
| mg4_v2_hybrid_g025 | 109,149 | 48,867 | 82,249 | 71,486 | 49,494 | 17,182 | 101 | 15,922 | 3,042 |
| q9_cfbind_g045_v2 | 68,795 | 51,193 | 15,864 | 14,654 | 3,890 | 469 | 0 | 1,787 | 49 |
| q9_cfbind_obs_g045_v3 | 67,352 | 50,203 | 25,753 | 24,595 | 12,261 | 5,232 | 10 | 2,539 | 202 |
| q9_v2_direct_g045 | 115,075 | 51,752 | 38,441 | 33,370 | 3,393 | 1,960 | 0 | 6,913 | 178 |
| q9_v2_direct_g030 | 115,989 | 51,985 | 36,161 | 31,503 | 1,259 | 996 | 0 | 6,344 | 173 |

The following table decomposes the step-mean squared shift of the placebo log probability relative to the intact one. Each step has equal weight and repeated pairs keep their multiplicity. Large means an absolute change greater than 5 log-probability units. Every such pair exceeded its combined-loss cap. The repeat count additionally requires an absolute shift above 5 in the same direction on the separate pass. The two share columns refer to contributions to the squared shift. The objective itself uses a bounded Smooth L1 anchor plus a hinge.

| Policy | Mean squared shift | Large | Repeated large | Share from large | Share from over-cap | Mean bounded loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 0.71218 | 350 | 298 | 62.811% | 97.700% | 0.250327 |
| mg4_cfbind_obs_g015_v3 | 15.448 | 1,567 | 1,284 | 97.022% | 99.913% | 0.381230 |
| mg4_v2_obs_g045 | 3.1347 | 1,854 | 1,601 | 81.097% | 98.146% | 0.620728 |
| mg4_v2_hybrid_g025 | 8.0381 | 3,087 | 2,755 | 92.460% | 99.770% | 0.421927 |
| q9_cfbind_g045_v2 | 0.51439 | 239 | 239 | 79.374% | 97.378% | 0.102697 |
| q9_cfbind_obs_g045_v3 | 1.095 | 486 | 468 | 86.276% | 98.803% | 0.155197 |
| q9_v2_direct_g045 | 0.39361 | 383 | 376 | 40.904% | 94.243% | 0.191762 |
| q9_v2_direct_g030 | 0.40553 | 416 | 412 | 48.908% | 93.970% | 0.180863 |

| Policy | Steps | Pairs | Mean squared shift | Large | Over cap | Share from large | Share from over-cap |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 1–50 | 8,412 | 1.1517 | 59 | 656 | 68.575% | 97.062% |
| mg4_v2_obs_g045 | 51–100 | 8,500 | 2.3536 | 151 | 820 | 78.297% | 98.523% |
| mg4_v2_obs_g045 | 101–150 | 8,644 | 4.5738 | 181 | 844 | 90.660% | 99.343% |
| mg4_v2_obs_g045 | 151–200 | 8,731 | 7.6703 | 245 | 938 | 93.432% | 99.554% |
| mg4_v2_obs_g045 | 201–250 | 8,790 | 8.3608 | 325 | 1,186 | 91.800% | 99.380% |
| mg4_v2_obs_g045 | 251–300 | 8,904 | 4.3638 | 305 | 1,527 | 77.993% | 98.304% |
| mg4_v2_obs_g045 | 301–350 | 9,000 | 2.4933 | 163 | 1,436 | 62.504% | 96.520% |
| mg4_v2_obs_g045 | 351–400 | 8,928 | 0.6952 | 33 | 793 | 28.222% | 88.615% |
| mg4_v2_obs_g045 | 401–450 | 9,020 | 0.8747 | 72 | 768 | 44.580% | 93.017% |
| mg4_v2_obs_g045 | 451–500 | 9,113 | 1.8051 | 96 | 880 | 69.295% | 96.742% |
| mg4_v2_obs_g045 | 501–550 | 9,188 | 2.0584 | 156 | 944 | 70.731% | 96.996% |
| mg4_v2_obs_g045 | 551–600 | 9,191 | 1.2159 | 68 | 957 | 51.840% | 92.495% |
| mg4_v2_hybrid_g025 | 1–50 | 8,478 | 1.4039 | 84 | 1,316 | 62.034% | 98.169% |
| mg4_v2_hybrid_g025 | 51–100 | 8,651 | 3.9678 | 298 | 1,637 | 77.496% | 99.395% |
| mg4_v2_hybrid_g025 | 101–150 | 8,899 | 4.8314 | 247 | 1,267 | 87.571% | 99.506% |
| mg4_v2_hybrid_g025 | 151–200 | 8,869 | 5.1519 | 233 | 1,228 | 88.982% | 99.647% |
| mg4_v2_hybrid_g025 | 201–250 | 8,972 | 6.6215 | 229 | 1,192 | 93.617% | 99.738% |
| mg4_v2_hybrid_g025 | 251–300 | 9,153 | 7.9434 | 251 | 1,266 | 92.228% | 99.791% |
| mg4_v2_hybrid_g025 | 301–350 | 9,277 | 10.5338 | 293 | 1,393 | 94.167% | 99.856% |
| mg4_v2_hybrid_g025 | 351–400 | 9,325 | 10.8598 | 272 | 1,261 | 95.424% | 99.821% |
| mg4_v2_hybrid_g025 | 401–450 | 9,155 | 16.3209 | 304 | 1,208 | 97.137% | 99.902% |
| mg4_v2_hybrid_g025 | 451–500 | 9,240 | 9.3152 | 274 | 1,237 | 93.569% | 99.831% |
| mg4_v2_hybrid_g025 | 501–550 | 9,569 | 9.0276 | 313 | 1,507 | 91.569% | 99.856% |
| mg4_v2_hybrid_g025 | 551–600 | 9,561 | 10.4795 | 289 | 1,410 | 93.316% | 99.844% |
| q9_v2_direct_g045 | 1–50 | 8,940 | 0.1604 | 3 | 508 | 9.327% | 87.030% |
| q9_v2_direct_g045 | 51–100 | 9,183 | 0.2900 | 20 | 617 | 29.883% | 91.760% |
| q9_v2_direct_g045 | 101–150 | 9,438 | 0.3369 | 16 | 787 | 21.434% | 90.727% |
| q9_v2_direct_g045 | 151–200 | 9,323 | 0.4126 | 30 | 681 | 34.899% | 94.581% |
| q9_v2_direct_g045 | 201–250 | 9,512 | 0.2973 | 13 | 622 | 18.689% | 90.857% |
| q9_v2_direct_g045 | 251–300 | 9,539 | 0.2507 | 14 | 483 | 17.966% | 91.853% |
| q9_v2_direct_g045 | 301–350 | 9,742 | 0.3854 | 31 | 522 | 35.812% | 93.873% |
| q9_v2_direct_g045 | 351–400 | 9,827 | 0.5016 | 47 | 516 | 53.059% | 95.423% |
| q9_v2_direct_g045 | 401–450 | 9,779 | 0.7122 | 73 | 603 | 66.533% | 97.276% |
| q9_v2_direct_g045 | 451–500 | 10,010 | 0.5393 | 59 | 612 | 47.700% | 96.221% |
| q9_v2_direct_g045 | 501–550 | 9,846 | 0.3959 | 33 | 464 | 39.578% | 94.823% |
| q9_v2_direct_g045 | 551–600 | 9,936 | 0.4409 | 44 | 498 | 50.261% | 95.657% |
| q9_v2_direct_g030 | 1–50 | 8,947 | 0.1712 | 1 | 717 | 2.716% | 81.479% |
| q9_v2_direct_g030 | 51–100 | 9,222 | 0.2070 | 7 | 608 | 18.253% | 83.503% |
| q9_v2_direct_g030 | 101–150 | 9,467 | 0.1527 | 5 | 477 | 9.711% | 82.258% |
| q9_v2_direct_g030 | 151–200 | 9,467 | 0.2824 | 15 | 531 | 24.315% | 91.262% |
| q9_v2_direct_g030 | 201–250 | 9,615 | 0.4751 | 39 | 611 | 45.425% | 93.799% |
| q9_v2_direct_g030 | 251–300 | 9,639 | 0.3672 | 33 | 428 | 51.840% | 94.266% |
| q9_v2_direct_g030 | 301–350 | 9,827 | 0.3917 | 31 | 511 | 49.421% | 94.236% |
| q9_v2_direct_g030 | 351–400 | 9,932 | 0.4626 | 51 | 488 | 54.487% | 95.204% |
| q9_v2_direct_g030 | 401–450 | 9,871 | 0.8297 | 78 | 551 | 69.895% | 97.431% |
| q9_v2_direct_g030 | 451–500 | 10,048 | 0.5696 | 60 | 538 | 54.634% | 96.438% |
| q9_v2_direct_g030 | 501–550 | 9,911 | 0.4331 | 44 | 422 | 47.888% | 95.536% |
| q9_v2_direct_g030 | 551–600 | 10,043 | 0.5241 | 52 | 462 | 57.969% | 96.263% |

### Tokenization at the training answer boundary

The legacy arms encode the opening tag and label separately. The three amended arms use the joint path. In these tables a changed boundary counts the difference between these two encodings, even where the training run already used the corrected path. For the conditioning marker with and without its leading newline the equality test gave identical results. A boundary change denotes different token IDs when encoding the two strings jointly. This distinction can affect the scored answer path. It does not demonstrate an error in the decoded text or a change in a first-answer label. The prespecified C2 likelihood calculation already tokenizes complete canonical strings jointly.

| Policy | Derm1M choice occurrences | Changed boundary | Occurrences paired | Choice pairs | Choice pairs changed | All pairs changed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | 3,600 | 0 | 0 | 0 | 0 | 0/65,441 (0.000%) |
| mg4_cfbind_obs_g015_v3 | 3,600 | 0 | 0 | 0 | 0 | 0/64,407 (0.000%) |
| mg4_v2_obs_g045 | 3,600 | 0 | 3,494 | 22,195 | 0 | 0/106,421 (0.000%) |
| mg4_v2_hybrid_g025 | 3,600 | 0 | 3,475 | 23,026 | 0 | 0/109,149 (0.000%) |
| q9_cfbind_g045_v2 | 3,600 | 3,600 | 0 | 0 | 0 | 0/68,795 (0.000%) |
| q9_cfbind_obs_g045_v3 | 3,600 | 3,600 | 0 | 0 | 0 | 0/67,352 (0.000%) |
| q9_v2_direct_g045 | 3,600 | 3,600 | 3,463 | 22,238 | 22,238 | 26,775/115,075 (23.267%) |
| q9_v2_direct_g030 | 3,600 | 3,600 | 3,460 | 22,334 | 22,334 | 26,991/115,989 (23.270%) |

| Policy | Source and format | Pairs | Absent | High | All logs zero | Low | Below both | Over cap | Boundary change | Share of squared shift |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cfbind_g015_v2 | Derm7pt/disease | 13,099 | 10,619 | 5,912 | 4,682 | 5,398 | 7,899 | 3,709 | 0 | 92.945% |
| mg4_cfbind_g015_v2 | Derm7pt/finding | 15,595 | 13,274 | 464 | 0 | 0 | 12,436 | 97 | 0 | 0.457% |
| mg4_cfbind_g015_v2 | SkinCon/finding | 27,323 | 18,370 | 3,832 | 3 | 0 | 17,729 | 324 | 0 | 4.458% |
| mg4_cfbind_g015_v2 | IU-Xray/finding | 9,424 | 8,208 | 387 | 16 | 0 | 1,057 | 83 | 0 | 2.141% |
| mg4_cfbind_obs_g015_v3 | Derm7pt/disease | 12,252 | 9,826 | 2,488 | 2,017 | 9,270 | 3,320 | 6,983 | 0 | 100.000% |
| mg4_cfbind_obs_g015_v3 | Derm7pt/finding | 15,507 | 13,105 | 15,505 | 15,303 | 0 | 15,507 | 0 | 0 | 0.000% |
| mg4_cfbind_obs_g015_v3 | SkinCon/finding | 27,232 | 18,250 | 27,232 | 26,937 | 0 | 27,232 | 0 | 0 | 0.000% |
| mg4_cfbind_obs_g015_v3 | IU-Xray/finding | 9,416 | 8,203 | 9,416 | 9,384 | 0 | 9,416 | 0 | 0 | 0.000% |
| mg4_v2_obs_g045 | Derm1M/disease | 2,268 | 0 | 10 | 0 | 2,129 | 352 | 1,434 | 0 | 7.124% |
| mg4_v2_obs_g045 | Derm1M/choice | 22,195 | 0 | 9,635 | 6,897 | 11,084 | 13,038 | 4,061 | 0 | 70.191% |
| mg4_v2_obs_g045 | Derm1M/risk | 19,594 | 0 | 15,316 | 14,620 | 3,438 | 16,317 | 2,310 | 0 | 8.382% |
| mg4_v2_obs_g045 | Derm7pt/disease | 10,706 | 9,238 | 2,088 | 1,907 | 8,495 | 3,691 | 3,942 | 0 | 14.295% |
| mg4_v2_obs_g045 | Derm7pt/finding | 15,240 | 13,093 | 15,223 | 14,633 | 0 | 15,240 | 0 | 0 | 0.000% |
| mg4_v2_obs_g045 | SkinCon/finding | 27,025 | 18,109 | 26,981 | 25,849 | 0 | 27,023 | 2 | 0 | 0.008% |
| mg4_v2_obs_g045 | IU-Xray/finding | 9,393 | 8,202 | 9,391 | 9,092 | 0 | 9,393 | 0 | 0 | 0.000% |
| mg4_v2_hybrid_g025 | Derm1M/disease | 2,460 | 0 | 13 | 1 | 2,264 | 192 | 1,938 | 0 | 3.629% |
| mg4_v2_hybrid_g025 | Derm1M/choice | 23,026 | 0 | 19,002 | 17,917 | 1,925 | 19,477 | 2,985 | 0 | 73.318% |
| mg4_v2_hybrid_g025 | Derm1M/risk | 20,267 | 0 | 14,084 | 13,090 | 4,005 | 15,256 | 3,863 | 0 | 5.176% |
| mg4_v2_hybrid_g025 | Derm7pt/disease | 11,436 | 9,350 | 2,047 | 1,936 | 8,981 | 3,039 | 6,295 | 0 | 11.603% |
| mg4_v2_hybrid_g025 | Derm7pt/finding | 15,372 | 13,039 | 1,979 | 213 | 0 | 13,034 | 141 | 0 | 0.026% |
| mg4_v2_hybrid_g025 | SkinCon/finding | 27,175 | 18,274 | 11,472 | 6,726 | 6 | 19,370 | 559 | 0 | 3.434% |
| mg4_v2_hybrid_g025 | IU-Xray/finding | 9,413 | 8,204 | 897 | 735 | 1 | 1,118 | 141 | 0 | 2.815% |
| q9_cfbind_g045_v2 | Derm7pt/disease | 14,764 | 10,505 | 1,870 | 0 | 469 | 9,079 | 1,315 | 0 | 76.336% |
| q9_cfbind_g045_v2 | Derm7pt/finding | 16,858 | 13,937 | 0 | 0 | 0 | 1,332 | 79 | 0 | 1.052% |
| q9_cfbind_g045_v2 | SkinCon/finding | 27,661 | 18,531 | 1,414 | 0 | 0 | 3,045 | 283 | 0 | 6.378% |
| q9_cfbind_g045_v2 | IU-Xray/finding | 9,512 | 8,220 | 606 | 0 | 0 | 1,198 | 110 | 0 | 16.235% |
| q9_cfbind_obs_g045_v3 | Derm7pt/disease | 13,473 | 9,464 | 1,814 | 936 | 5,232 | 5,353 | 2,523 | 0 | 99.807% |
| q9_cfbind_obs_g045_v3 | Derm7pt/finding | 16,712 | 14,019 | 3,041 | 0 | 0 | 5,498 | 0 | 0 | 0.046% |
| q9_cfbind_obs_g045_v3 | SkinCon/finding | 27,658 | 18,497 | 5,922 | 0 | 0 | 10,413 | 9 | 0 | 0.107% |
| q9_cfbind_obs_g045_v3 | IU-Xray/finding | 9,509 | 8,223 | 1,484 | 0 | 0 | 3,331 | 7 | 0 | 0.041% |
| q9_v2_direct_g045 | Derm1M/disease | 3,018 | 0 | 0 | 0 | 242 | 480 | 1,129 | 523 | 13.404% |
| q9_v2_direct_g045 | Derm1M/choice | 22,238 | 0 | 943 | 0 | 511 | 10,500 | 1,505 | 22,238 | 16.128% |
| q9_v2_direct_g045 | Derm1M/risk | 20,331 | 0 | 5 | 0 | 1,072 | 6,731 | 2,097 | 4,014 | 39.943% |
| q9_v2_direct_g045 | Derm7pt/disease | 15,558 | 11,145 | 838 | 0 | 135 | 9,633 | 1,655 | 0 | 19.194% |
| q9_v2_direct_g045 | Derm7pt/finding | 16,809 | 13,922 | 0 | 0 | 0 | 1,564 | 121 | 0 | 1.017% |
| q9_v2_direct_g045 | SkinCon/finding | 27,607 | 18,465 | 1,255 | 0 | 0 | 3,246 | 301 | 0 | 4.402% |
| q9_v2_direct_g045 | IU-Xray/finding | 9,514 | 8,220 | 352 | 0 | 0 | 1,216 | 105 | 0 | 5.912% |
| q9_v2_direct_g030 | Derm1M/disease | 3,154 | 0 | 0 | 0 | 295 | 556 | 1,085 | 554 | 12.032% |
| q9_v2_direct_g030 | Derm1M/choice | 22,334 | 0 | 0 | 0 | 83 | 8,106 | 1,338 | 22,334 | 11.836% |
| q9_v2_direct_g030 | Derm1M/risk | 20,576 | 0 | 4 | 0 | 390 | 6,289 | 1,900 | 4,103 | 24.580% |
| q9_v2_direct_g030 | Derm7pt/disease | 15,857 | 11,297 | 299 | 0 | 228 | 10,201 | 1,518 | 0 | 42.922% |
| q9_v2_direct_g030 | Derm7pt/finding | 16,889 | 13,969 | 0 | 0 | 0 | 1,719 | 116 | 0 | 0.913% |
| q9_v2_direct_g030 | SkinCon/finding | 27,658 | 18,494 | 828 | 0 | 0 | 3,416 | 281 | 0 | 3.421% |
| q9_v2_direct_g030 | IU-Xray/finding | 9,521 | 8,225 | 128 | 0 | 0 | 1,216 | 106 | 0 | 4.297% |

Code dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Training audit f7599b98754155f6d747971dd53eb52851feb68c001452dbf7d26c1128b67fc2. Ordered prompt digest 7cc0440e3d5725424201ad3b1b83729b130766f2133329d33c7593c42debbd84. MedGemma receipt 280c722afeed324a20850df71f5d8867da9fc3afda0af78f0f8ddb30b556f3b1. Qwen receipt 098deea4e474c309fe18937fcf082e847edbb627e2ce069f1b7554d24392c930. A second guarded pass reproduced both files byte for byte.

## Audit matched training stability through step 600 · 2026-12-24T06:07:54Z

Through update 600, MedGemma hybrid 0.025 produced 2 malformed traces and a maximum sampled KL of 0.100545. MedGemma 0.045 produced 11 malformed traces and a maximum sampled KL of 0.556979 on the same 153,600 response slots. We report the interrupted 0.075 trajectory separately through step 329 with 1,169 malformed responses and 15 episodes. The corresponding Qwen counts were 7 at 0.045 and 7 at 0.030.

The archived MedGemma 0.075 run had a sampled KL spike at step 138. These exploratory training windows were chosen after the event. The episode threshold is more than 1% malformed traces in an update of 256 responses, equivalent to at least three. We report all failures including isolated ones. Nothing was dropped from the objective. Only the separately registered training breaker can pause the amended policies. No validation or test record enters this diagnostic.

| Run | Invalid | Token cap | Updates over 1% | Stretches | Longest (updates) | KL > 1 | Norm > 1 | Ratio clipped (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 11 | 0 | 0 | 0 | 0 | 0 | 215 | 0.0303 |
| mg4_v2_hybrid_g025 | 2 | 0 | 0 | 0 | 0 | 0 | 12 | 0.0309 |
| q9_v2_direct_g045 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0064 |
| q9_v2_direct_g030 | 7 | 0 | 0 | 0 | 0 | 0 | 1 | 0.0066 |

The gradient norm threshold corresponds to the configured global norm clip. Ratio clipping records the training log's mean fraction of token probability ratios outside [0.8, 1.2]. Peak KL is a sampled estimator. Its contribution to the loss is 0.02 times that estimate. The remaining GRPO term is computed by subtraction and can include numerical rounding. The binding term is already weighted. The second and third columns distinguish update number and sampler policy step.

| Run | Update | Sampled by | Peak KL | KL contribution | Remaining GRPO | Binding | Total | Preclip norm |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 581 | 579 | 0.5569792 | 0.01113958 | -0.01791209 | 0.02372203 | 0.01694953 | 109.9953 |
| mg4_v2_hybrid_g025 | 436 | 434 | 0.1005451 | 0.002010902 | -0.05469154 | 0.008861071 | -0.04381956 | 0.1841488 |
| q9_v2_direct_g045 | 517 | 515 | 0.07150497 | 0.001430099 | -0.06022042 | 0.006513603 | -0.05227672 | 0.2881338 |
| q9_v2_direct_g030 | 456 | 454 | 0.5031877 | 0.01006375 | -0.04475065 | 0.004615071 | -0.03007182 | 2.610735 |

| Run | Updates | Responses | Invalid | Rollout Acc (%) | Median KL | Max KL | Max norm |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 1–136 | 34816 | 2 | 73.07 | 0.0017569 | 0.0181198 | 1.75064 |
| mg4_v2_obs_g045 | 137–144 | 2048 | 0 | 73.83 | 0.043263 | 0.0703874 | 1.59548 |
| mg4_v2_obs_g045 | 145–200 | 14336 | 1 | 74.16 | 0.032647 | 0.105277 | 10.7154 |
| mg4_v2_obs_g045 | 201–400 | 51200 | 6 | 74.75 | 0.025405 | 0.109875 | 6.40376 |
| mg4_v2_obs_g045 | 401–600 | 51200 | 2 | 75.64 | 0.029052 | 0.556979 | 109.995 |
| mg4_v2_hybrid_g025 | 1–136 | 34816 | 1 | 74.04 | 0.001634 | 0.00665924 | 1.03718 |
| mg4_v2_hybrid_g025 | 137–144 | 2048 | 0 | 74.61 | 0.0038889 | 0.0060526 | 0.611977 |
| mg4_v2_hybrid_g025 | 145–200 | 14336 | 1 | 74.88 | 0.0050601 | 0.0123673 | 1.01922 |
| mg4_v2_hybrid_g025 | 201–400 | 51200 | 0 | 75.85 | 0.019112 | 0.0653702 | 1.2839 |
| mg4_v2_hybrid_g025 | 401–600 | 51200 | 0 | 75.96 | 0.041871 | 0.100545 | 1.40365 |
| q9_v2_direct_g045 | 1–136 | 34816 | 1 | 79.07 | 0.0014535 | 0.00600801 | 0.60159 |
| q9_v2_direct_g045 | 137–144 | 2048 | 0 | 80.76 | 0.0038351 | 0.00528758 | 0.690383 |
| q9_v2_direct_g045 | 145–200 | 14336 | 0 | 80.33 | 0.0040468 | 0.00662872 | 0.890868 |
| q9_v2_direct_g045 | 201–400 | 51200 | 5 | 81.34 | 0.0076227 | 0.0151669 | 0.385117 |
| q9_v2_direct_g045 | 401–600 | 51200 | 1 | 83.19 | 0.010881 | 0.071505 | 0.44004 |
| q9_v2_direct_g030 | 1–136 | 34816 | 1 | 79.29 | 0.0015922 | 0.00417093 | 0.338524 |
| q9_v2_direct_g030 | 137–144 | 2048 | 0 | 80.42 | 0.0038872 | 0.00615588 | 0.175769 |
| q9_v2_direct_g030 | 145–200 | 14336 | 0 | 81.05 | 0.004652 | 0.00850024 | 0.250158 |
| q9_v2_direct_g030 | 201–400 | 51200 | 5 | 82.02 | 0.0093601 | 0.0228502 | 0.397822 |
| q9_v2_direct_g030 | 401–600 | 51200 | 1 | 83.51 | 0.012637 | 0.503188 | 2.61074 |

No update in the active training runs reached three malformed responses. There were no episodes above the 1% threshold.

### Format failures in the initial event window

The rows below include all 2,048 training responses per policy in updates 137–144. The prompt count is the number of scheduled occurrences. Each occurrence has eight responses. The earlier appendix records 216 format failures on the separate, stopped MedGemma 0.075 trajectory across all four logical ranks. None were correct or received an assigned binding pair. Ranks 0 and 1 used dedicated rollout engines, ranks 2 and 3 used a shared engine.

| Run | Rank | Responses | Invalid | Prompts | ≥1 invalid | 8 invalid | Invalid and correct | Invalid and paired |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 0 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 1 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 2 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | 3 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | 0 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | 1 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | 2 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | 3 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | 0 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | 1 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | 2 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | 3 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | 0 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | 1 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | 2 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | 3 | 512 | 0 | 64 | 0 | 0 | 0 | 0 |

| Run | Training source | Responses | Invalid | Prompts | ≥1 invalid | 8 invalid | Invalid and correct | Invalid and paired |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | Derm1M/choice | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm1M/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm1M/risk | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm7pt/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | Derm7pt/finding | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | IU-Xray/finding | 128 | 0 | 16 | 0 | 0 | 0 | 0 |
| mg4_v2_obs_g045 | SkinCon/finding | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm1M/choice | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm1M/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm1M/risk | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm7pt/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | Derm7pt/finding | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | IU-Xray/finding | 128 | 0 | 16 | 0 | 0 | 0 | 0 |
| mg4_v2_hybrid_g025 | SkinCon/finding | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | Derm1M/choice | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | Derm1M/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | Derm1M/risk | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | Derm7pt/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | Derm7pt/finding | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | IU-Xray/finding | 128 | 0 | 16 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g045 | SkinCon/finding | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | Derm1M/choice | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | Derm1M/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | Derm1M/risk | 384 | 0 | 48 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | Derm7pt/disease | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | Derm7pt/finding | 256 | 0 | 32 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | IU-Xray/finding | 128 | 0 | 16 | 0 | 0 | 0 | 0 |
| q9_v2_direct_g030 | SkinCon/finding | 384 | 0 | 48 | 0 | 0 | 0 | 0 |

The archived, stopped 0.075 checkpoint at step 141 preserved the training queue consumed at update 142. That queue came from policy step 140. Rechecking the entire snapshot and decoding all 256 completions reproduced every correctness and format indicator. All 37 failures had a parsed observation and differential diagnosis and an opening answer tag, but lacked its closing tag. All 37 ended on a stop token before the length cap. Their median length was 38 tokens. Median final-token log probabilities recorded by the rollout model and the frozen SFT reference were -2.43184e-05 and -135.625. These are archived scores on sampled terminal tokens. They do not reconstruct the per-token policy likelihoods used at update 138, establish the source of that spike or estimate a clinical effect.

Training order of the active arms 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Matched rank and prompt sequence 7cc0440e3d5725424201ad3b1b83729b130766f2133329d33c7593c42debbd84. Checkpoint 48c9809dbe870ee3008841bbabe8ae342fc0d976daecb26f3e98ff89da09ef84. Audit program 55f9b66174d0044e7e8a8f2cfa8e9258b3551e4601b41303e9a518383ec45443 at dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. The two guarded CPU passes reproduced SHA-256 2391b852dd732f53a55cec64f4e07fedd1affe80652484bbf43463b16feb87b6. The original event window has been preserved in full. Each amended policy uses its registered loss and the same prompt order.

## Check the final optimizer moments for every locked run · 2026-12-24T06:08:00Z

All four step-600 AdamW archives matched the clipped gradient calculations. Across the 16 ZeRO-2 partitions, the largest relative discrepancy in a run total was 2.217e-08. This aggregate check cannot detect a rotation of the gradients or guarantee well-behaved outputs.

Each comparison uses the sum of all stored, uncorrected AdamW second moments, computed in FP64. The expected value starts at zero. At each update multiply the previous value by 0.95 and add 0.05 times the squared global gradient norm after dividing that norm by max(1, norm + 10⁻⁶). The table counts logged norms above 1. An independent recurrence with 60-digit decimal arithmetic agreed with the direct weighted sum to 1.11e-16 absolute. The last column evaluates the raw logged norms on the same fixed trajectory. It cannot predict the result of training with clipping disabled.

| Policy | Step | Norm > 1 | Saved sum | Expected sum | Relative gap | Sum from raw norms |
| --- | --- | --- | --- | --- | --- | --- |
| mg4_v2_obs_g045 | 600 | 215 | 0.7248569451 | 0.7248569290 | 2.2175e-08 | 229.341 |
| mg4_v2_hybrid_g025 | 600 | 12 | 0.2262478013 | 0.2262478000 | 5.6556e-09 | 0.234957 |
| q9_v2_direct_g045 | 600 | 0 | 0.0321230345 | 0.0321230345 | 2.0478e-09 | 0.032123 |
| q9_v2_direct_g030 | 600 | 1 | 0.0174210361 | 0.0174210359 | 1.6131e-08 | 0.0176013 |

Each pass verified the complete signed snapshot and coverage of four optimizer partitions with no contribution from alignment padding. Two CPU passes reproduced the output bytes. Code dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad, script SHA-256 7c6e527c562dd637ca83ecedfae57b4f1b918c6c45a019a19c4ea7c1ee0e3100. The amended audit release passed 129 focused tests and 2,069 primary-cohort tests. Each alternate cohort passed 2,068 tests with one expected skip.

| Run | Step | Moment receipt SHA-256 |
| --- | --- | --- |
| mg4_v2_obs_g045 | 600 | cf5541ca26ef3cc0ea642c596f5dc5ed6f42aa2ced327f7a1683df8c7b0d4dd8 |
| mg4_v2_hybrid_g025 | 600 | ca26cfb7f225f735e1e96f3f896b3decce1d3fc586150072fcbe369265861ca9 |
| q9_v2_direct_g045 | 600 | 14650bec4552c6631b062fee618accd5d9f5f2e7605475f6ea67620578819b87 |
| q9_v2_direct_g030 | 600 | dd60b71968e9d09212f5232053a6402b465946718b5989c969a123c452040f06 |

## Verify training utilization for four matched runs · 2026-12-24T06:08:06Z

We isolated 4 training windows on seven devices. Logged wall-clock throughput ranged from 9.99 to 11.76 sampled responses per second across the four runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows.

The windows run from the first completed update to the indicated checkpoint. Times are from the UTC training log with one-second resolution. They include checkpoint overhead between updates. Mean step time and the wait fraction use the finer monotonic step timers. The post-update interval includes CPU handling and distributed synchronization and cannot isolate queue latency by itself. Generation and policy computations overlap. The number of sampled responses per second divides the number of updates in each window times 256 by wall-clock seconds.

| Run | Updates | Mean step s | Mean post-update ms | P95 ms | Max ms | Post-update share | Responses/s | Min rollout free GiB | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 599 | 25.570 | 3.83 | 4.49 | 7.80 | 0.0150% | 9.993 | 8.61 | 32.65 |
| mg4_v2_hybrid_g025 | 599 | 25.403 | 3.88 | 4.39 | 8.35 | 0.0153% | 10.048 | 8.61 | 32.90 |
| q9_v2_direct_g045 | 599 | 21.733 | 6.24 | 8.22 | 12.74 | 0.0287% | 11.765 | 3.38 | 42.59 |
| q9_v2_direct_g030 | 599 | 21.757 | 5.50 | 7.08 | 10.60 | 0.0253% | 11.754 | 3.38 | 42.60 |

| Run | First completion | End | Wall s | Least observed s per card | Gaps over 30 s across cards | Mean GPU % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 2026-12-23T09:43:54.000Z | 2026-12-23T13:59:39.000Z | 15345.0 | 15343.73 | 0 | 66.08 |
| mg4_v2_hybrid_g025 | 2026-12-23T17:01:49.000Z | 2026-12-23T21:16:10.000Z | 15261.0 | 15259.57 | 0 | 65.80 |
| q9_v2_direct_g045 | 2026-12-23T21:50:55.000Z | 2026-12-24T01:28:09.000Z | 13034.0 | 13033.24 | 0 | 74.76 |
| q9_v2_direct_g030 | 2026-12-24T01:59:38.000Z | 2026-12-24T05:37:04.000Z | 13046.0 | 13044.56 | 0 | 74.75 |

Utilization and memory means are time weighted. A second 10-second sampler fills only intervals above three seconds in the one-second series. Intervals still longer than thirty seconds are excluded. The independent 10-second mean is also shown. GPU 2 serves two logical queues sequentially with a single resident engine. These observations describe this seven-device execution. They cannot establish identical throughput or numerical trajectories on eight devices.

| Run | GPU | Assignment | GPU % | 10 s series % | Memory % | Peak memory % | Largest gap s | Extra samples |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 0 | Rollout 0 | 23.009 | 22.193 | 80.784 | 80.7957 | 1.279 | 0 |
| mg4_v2_obs_g045 | 1 | Rollout 1 | 23.664 | 22.961 | 80.773 | 80.7957 | 1.208 | 0 |
| mg4_v2_obs_g045 | 2 | Rollout 2 and 3 | 47.616 | 48.181 | 80.656 | 80.6573 | 1.207 | 0 |
| mg4_v2_obs_g045 | 3 | Policy 0 | 91.529 | 91.031 | 71.863 | 72.7391 | 1.193 | 0 |
| mg4_v2_obs_g045 | 4 | Policy 1 | 92.063 | 92.355 | 71.299 | 71.3757 | 1.193 | 0 |
| mg4_v2_obs_g045 | 5 | Policy 2 | 92.466 | 92.314 | 71.332 | 71.9862 | 1.207 | 0 |
| mg4_v2_obs_g045 | 6 | Policy 3 | 92.218 | 92.172 | 71.292 | 71.4571 | 1.207 | 0 |
| mg4_v2_hybrid_g025 | 0 | Rollout 0 | 22.829 | 23.048 | 80.785 | 80.7957 | 22.206 | 1 |
| mg4_v2_hybrid_g025 | 1 | Rollout 1 | 23.31 | 23.923 | 80.773 | 80.7957 | 23.229 | 0 |
| mg4_v2_hybrid_g025 | 2 | Rollout 2 and 3 | 47.126 | 47.575 | 80.656 | 80.6573 | 23.229 | 0 |
| mg4_v2_hybrid_g025 | 3 | Policy 0 | 91.31 | 91.317 | 72.069 | 72.21 | 23.229 | 0 |
| mg4_v2_hybrid_g025 | 4 | Policy 1 | 92.004 | 91.664 | 70.884 | 71.9048 | 23.229 | 0 |
| mg4_v2_hybrid_g025 | 5 | Policy 2 | 91.893 | 91.459 | 71.362 | 71.9902 | 23.229 | 0 |
| mg4_v2_hybrid_g025 | 6 | Policy 3 | 92.151 | 91.935 | 71.292 | 72.5153 | 23.229 | 0 |
| q9_v2_direct_g045 | 0 | Rollout 0 | 34.047 | 34.008 | 91.7 | 91.7033 | 1.335 | 0 |
| q9_v2_direct_g045 | 1 | Rollout 1 | 35.093 | 35.307 | 91.654 | 91.6545 | 2.001 | 0 |
| q9_v2_direct_g045 | 2 | Rollout 2 and 3 | 70.367 | 71.558 | 91.646 | 91.6504 | 1.299 | 0 |
| q9_v2_direct_g045 | 3 | Policy 0 | 95.469 | 95.704 | 92.691 | 92.7798 | 1.264 | 0 |
| q9_v2_direct_g045 | 4 | Policy 1 | 96.323 | 96.269 | 92.474 | 92.7188 | 1.265 | 0 |
| q9_v2_direct_g045 | 5 | Policy 2 | 95.781 | 95.924 | 92.016 | 92.1123 | 1.284 | 0 |
| q9_v2_direct_g045 | 6 | Policy 3 | 96.215 | 96.122 | 91.997 | 92.0676 | 1.285 | 0 |
| q9_v2_direct_g030 | 0 | Rollout 0 | 33.822 | 33.398 | 91.7 | 91.7033 | 1.292 | 0 |
| q9_v2_direct_g030 | 1 | Rollout 1 | 34.86 | 35.411 | 91.654 | 91.6545 | 1.209 | 0 |
| q9_v2_direct_g030 | 2 | Rollout 2 and 3 | 69.91 | 70.607 | 91.646 | 91.6504 | 1.209 | 0 |
| q9_v2_direct_g030 | 3 | Policy 0 | 95.651 | 95.24 | 92.588 | 93.2682 | 1.196 | 0 |
| q9_v2_direct_g030 | 4 | Policy 1 | 96.381 | 96.335 | 91.702 | 91.742 | 1.196 | 0 |
| q9_v2_direct_g030 | 5 | Policy 2 | 96.178 | 96.076 | 91.81 | 92.5967 | 1.275 | 0 |
| q9_v2_direct_g030 | 6 | Policy 3 | 96.453 | 96.279 | 91.753 | 91.8234 | 1.277 | 0 |

Summary 087a3710343feba78cae624ec977db3b61b7d38116bb3a0465e5ded01c95e6e0. Source-window digests for the one-second and ten-second logs are e28d4d108b47299b2609726b61c7d100ccb8f257695039a4dd123d49f382f7f8 and 0bcf6352b2e1d6e6e8bd74a74edf2d4c35f2019e7386c66e895d1f24848446f1. A second guarded computation independently reread both streams and matched the summary byte for byte.

The raw source windows contain 2 utilization readings outside 0 to 100%. Both digests include those lines. They are excluded from the series before time weighting, with no clipping. The previous valid value covers each short interval under the same rule used elsewhere. The summary preserves every excluded reading, timestamp and row digest.

| UTC | GPU | Sampling period (s) | Raw utilization (%) | SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-23T18:05:51.331Z | 3 | 1 | 7407936 | bd3e7f10fa3de627958407ad2ac62eb9ec89bd9be073f08f17e57ee010eb0506 |
| 2026-12-23T22:53:49.099Z | 1 | 1 | 7407936 | 1f15af2cd8775288c5d01000534c84514f59574ee8db9d365d6068a30c3e8b0d |

## Separate domain exclusion from the margin change on fixed training scores · 2026-12-24T06:10:34Z

This post hoc replay holds the saved training scores fixed. Across four completed runs we reconstructed 446,634 eligible response occurrences and all 2,400 signed step losses. Every run used the same training prompt sequence. We replayed each occurrence under its recorded loss and under the already registered TASK-026 loss. For each choice, we computed one mean over all pairs within each update and one mean over just the in-domain pairs, then averaged equally over the 600 updates. All retained sets were nonempty. We used no evaluation data. Both study plans remain unchanged.

The following table separates three shares attributed to Derm1M at the original settings. The squared shift is the mean squared difference between placebo and intact gold log probabilities. Loss is the clipped binding term before multiplication by its policy coefficient. Sensitivity sums the absolute partial derivatives of this term with respect to the cited and placebo log probabilities. For each share, the numerator keeps the original denominators and zeros contributions from other domains. The numerator and denominator use the same step weights. The absent percentage is pooled over retained response occurrences.

| Policy | Pairs | Derm1M | Minimum retained per step | Absent among retained | Derm1M squared shift share | Derm1M loss share | Derm1M sensitivity share |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 106421 | 44057 | 55 | 78.00% | 85.70% | 45.65% | 36.48% |
| mg4_v2_hybrid_g025 | 109149 | 45753 | 54 | 77.08% | 82.12% | 51.16% | 47.76% |
| q9_v2_direct_g045 | 115075 | 45587 | 78 | 74.48% | 69.48% | 59.36% | 54.39% |
| q9_v2_direct_g030 | 115989 | 46064 | 81 | 74.34% | 48.45% | 56.60% | 50.16% |

For Qwen direct 0.045, Derm1M accounted for 69.48% of squared shift, 59.36% of capped loss and 54.39% of log-probability sensitivity. For Qwen direct 0.030 those shares were 48.45%, 56.60% and 50.16%. A share of squared shift does not quantify how much learning came from a source.

The new loss uses a 0.30 margin, a 1.00 cap and the same 0.25 Smooth-L1 transition. The original MedGemma observation run changes both margin and cap in this replay. The other three rows change only the margin. Letters A through D denote the four step-mean losses. B minus A changes the population and its within-step denominator. D minus B changes the loss on the retained pairs. The last column compares that loss change across the two populations.

| Policy | Original margin / cap | A All original | B Retained original | C All new | D Retained new | B − A | D − B | (D − B) − (C − A) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 0.50 / 1.50 | 0.62073 | 0.57493 | 0.40129 | 0.36254 | -0.04580 | -0.21239 | 0.00705 |
| mg4_v2_hybrid_g025 | 0.40 / 1.00 | 0.42193 | 0.35377 | 0.35663 | 0.29640 | -0.06816 | -0.05736 | 0.00793 |
| q9_v2_direct_g045 | 0.40 / 1.00 | 0.19176 | 0.12881 | 0.16344 | 0.10678 | -0.06296 | -0.02203 | 0.00630 |
| q9_v2_direct_g030 | 0.40 / 1.00 | 0.18086 | 0.12981 | 0.15438 | 0.10667 | -0.05105 | -0.02314 | 0.00335 |

For an individual occurrence, the derivative with respect to the cited log probability is one when the hinge is active and the combined penalty passes through the cap, and zero otherwise. Automatic differentiation uses zero for an exact ReLU tie and passes the derivative at exact equality to the upper clamp. The tie columns count any occurrence at either boundary. The scalar replay and automatic differentiation of the deployed double-precision objective agreed on both partial derivatives and all per-occurrence losses. The intact target remained detached.

| Policy | Retained | Active before | Lost | Gained | Active after | Ties before | Ties after |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 62364 | 55414 | 685 | 0 | 54729 | 337 | 100 |
| mg4_v2_hybrid_g025 | 63396 | 36561 | 726 | 198 | 36033 | 83 | 86 |
| q9_v2_direct_g045 | 69488 | 15659 | 928 | 94 | 14825 | 0 | 0 |
| q9_v2_direct_g030 | 69925 | 16552 | 965 | 77 | 15664 | 0 | 0 |

The next entries average the cited derivative on absent injections, assigning zero to all other retained occurrences in each cell and using that cell's denominator. The last column covers both polarities. No Derm1M edit was an absent injection. Removing those edits therefore changes the weight placed on absent injections even when each retained score stays fixed.

| Policy | A Absent | B Absent | C Absent | D Absent | D Both polarities |
| --- | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 0.40302 | 0.68812 | 0.39757 | 0.67891 | 0.88033 |
| mg4_v2_hybrid_g025 | 0.23403 | 0.40175 | 0.23095 | 0.39649 | 0.56909 |
| q9_v2_direct_g045 | 0.09828 | 0.16202 | 0.09317 | 0.15370 | 0.21378 |
| q9_v2_direct_g030 | 0.10203 | 0.16839 | 0.09652 | 0.15938 | 0.22444 |

These are derivatives in log-probability space. The mapping to model parameters, possible cancellation, the optimizer, policy coefficient and future response changes are outside this replay. A smaller replay loss does not establish improved learning, visual grounding or clinical performance. Two passes reproduced aggregate receipt 6c423610194b5b9606cabb394740e1b76807f1ca21a591b517767f55a3293c0b. Program a70f1f2559dd856e9ba822177e315536cda39079d42730b619201b3abe804afe. Deployed objective edce048198133e944b31b0eef5f36e8663f1beb5582e2011b70cf06db7674b3c. No checkpoint was changed.

## Seal the pure text inversion measurements · 2026-12-24T06:13:17Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_v2_hybrid_g025 | 395 | 0 |
| mg4_v2_obs_g045 | 395 | 0 |
| q9_v2_direct_g030 | 395 | 0 |
| q9_v2_direct_g045 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | 67e4d7e6eddd1d8ef1cdcdcb559d5fdb6a64b6e11ebffe4e7985496e0ae5baa1 |

## Bind the paired training prefix diagnostic at steps 200 and 600 · 2026-12-24T06:14:20Z

We extend the existing training-only diagnostic to both signed checkpoints of each completed policy. This is a post hoc analysis. Its design is recorded before the six new forward passes. No training, early stopping, selection or further model configuration depends on the results. The interrupted policy remains excluded.

Each family retains its locked train-only finding sample from three saved rollout queues, including occurrence multiplicity and order, with the original tensor digests. Both observation and direct contexts score the same answer on identical intact, cited and placebo visual tensors. The two existing 200-step replays are reused. All eight snapshots passed checks of adapter, optimizer, RNG and archived contents. The terminal checkpoints have no pending rollout queue.

| Policy | Step | Action | Occurrences | Adapter SHA-256 |
| --- | --- | --- | ---: | ---: |
| mg4_v2_obs_g045 | 200 | Reuse | 243 | 13e75b244a678bbb0b66f81bd3ad862192b101ad4fe4609e00a676fbdbe2ee7e |
| mg4_v2_obs_g045 | 600 | Replay | 243 | 7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d |
| mg4_v2_hybrid_g025 | 200 | Replay | 243 | 8d4b9542130232387f2d5557191c3a63136d415de7d23ba45f70f4388ae4f825 |
| mg4_v2_hybrid_g025 | 600 | Replay | 243 | 07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c |
| q9_v2_direct_g045 | 200 | Reuse | 265 | b84286505b109e641cbd7bb44a898541547480a11e0832ee31d7d00f53903622 |
| q9_v2_direct_g045 | 600 | Replay | 265 | aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23 |
| q9_v2_direct_g030 | 200 | Replay | 265 | b8102502aacdf352f7304ffcaad28379185ad01bf0fedf5c1324b28e2ade2829 |
| q9_v2_direct_g030 | 600 | Replay | 265 | 5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7 |

We retain the original statistics, including saturation at 0.999 on all three inputs and absolute derivatives with respect to the detached answer logits. We average occurrences within training case, then give each case equal weight. We compare observation minus direct within checkpoint and 600 minus 200 within prefix with 10,000 paired case resamples, seed 2027, overall and by finding polarity. The comparisons describe responses to fixed training examples. They condition on eligible traces from an anchor policy and cannot estimate the effect of training a different policy. The two backbones have separate response sets.

Earlier training audit 87b907521e230ea8d3b0b27169e7da4f657e0fe0c607c2e367e17bf41e40ca9b. Program bfbb510b74b9e75817314c415252f86b010ba255bc905551c934c2dd27833245. Supplement plan 14c60152f63e4c4d6ac1f447f91f6b8fafd4d002c9d85fa8faeb0b2d20422eb3.

## Seal the own visual intervention measurements · 2026-12-24T06:18:34Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_v2_hybrid_g025 | 395 | 0 |
| mg4_v2_obs_g045 | 395 | 0 |
| q9_v2_direct_g030 | 395 | 0 |
| q9_v2_direct_g045 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | ce2f71aad9b21dbb4c9c898e4f0e7da9684d1c40b8714c2f1c0c9a9e829052e0 |
| visual.json | ebddde980cd599e8e497acceffc9099a7616a5ae9ada783ecea5015d1d9e5da2 |

## Apply FEEDBACK/033 to the unstarted TASK-026 queue · 2026-12-24T06:19:43Z

FEEDBACK/033 replaces the pending TASK-026 draft. No draft policy was launched. The four completed TASK-025 runs, current reciprocal interventions, both signature suites and the arithmetic check continue under the existing protocol. TASK-024 stays paused and the paid API stays closed.

The amended queue uses process RL alone through step 250. From step 251 through 600, the live unedited view receives a separate capped negative log-likelihood term with coefficient 0.50. The target for the placebo term remains detached. Microbatches hold two triplets. Derm1M retains global support and no counterfactual intervention. Training still uses the original seed-2027 prompt sequence.

| Policy | Prefix | Active coefficient |
| --- | --- | ---: |
| mg4_anchor_hybrid_g020 | Hybrid | 0.020 |
| mg4_anchor_hybrid_g040 | Hybrid | 0.040 |
| q9_anchor_direct_g045 | Direct | 0.045 |
| q9_anchor_hybrid_g045 | Hybrid | 0.045 |

We will verify the derivatives, the 250 to 251 transition, the in-domain assignments and the additional MedGemma S-Only comparator before release. The preceding fixed-score diagnostic compared only the domain filter and the margin and cap in the earlier draft. It does not estimate the added loss, curriculum or clinical response. The proposed protective effect of the intact term is a hypothesis. All four settings remain fixed without test-based selection.

## Verify paired training prefix responses across both checkpoints · 2026-12-24T06:32:18Z

We reconstructed both previously recorded 200-step results, including their paired intervals. We then checked all six additional replays against the original byte digests of the visual inputs, the ordered sample keys and all eight signed adapters. All actions used training cases. Each family includes 34 cases. MedGemma has 243 eligible finding occurrences and Qwen has 265. Repetitions of a case share one bootstrap draw.

The two columns in each pair are direct / observation. A high score requires an answer probability of at least 0.999 on all three inputs. The high column counts occurrences. The effect is the case-weighted difference in that rate, in percentage points. G is the L1 norm of the derivative of one clipped binding loss with respect to the two edited answer logit tensors. The intact target stays detached. The derivative is taken before multiplying by the policy weight. Effects and intervals compare observation minus direct at fixed checkpoint. Derivatives use the respective training loss. The original observation model uses margin 0.50 and cap 1.50. The other three models use 0.40 and 1.00.

| Run | Step | Training polarity | Pairs | Cases | High D/O | High effect, pp [95%] | G D/O | G effect [95%] |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 200 | all | 243 | 34 | 104/214 | +43.5399 [+19.8529, +65.2311] | 0.1639 / 0.0121 | -0.1517 [-0.3002, -0.0364] |
| mg4_v2_obs_g045 | 200 | absent | 155 | 21 | 16/153 | +89.2857 [+75.0000, +100.0000] | 0.2653 / 0.0004 | -0.2649 [-0.4898, -0.0918] |
| mg4_v2_obs_g045 | 200 | present | 88 | 13 | 88/61 | -30.3571 [-53.5714, -9.6154] | 0.0000 / 0.0311 | +0.0311 [+0.0015, +0.0712] |
| mg4_v2_obs_g045 | 600 | all | 243 | 34 | 104/243 | +55.8824 [+38.2353, +73.5294] | 0.1425 / 0.0000 | -0.1425 [-0.2847, -0.0425] |
| mg4_v2_obs_g045 | 600 | absent | 155 | 21 | 16/155 | +90.4762 [+76.1905, +100.0000] | 0.2307 / 0.0000 | -0.2307 [-0.4395, -0.0767] |
| mg4_v2_obs_g045 | 600 | present | 88 | 13 | 88/88 | +0.0000 [+0.0000, +0.0000] | 0.0000 / 0.0000 | -0.0000 [-0.0000, +0.0000] |
| mg4_v2_hybrid_g025 | 200 | all | 243 | 34 | 71/243 | +75.1576 [+60.4517, +88.6029] | 0.3472 / 0.0000 | -0.3472 [-0.7087, -0.0744] |
| mg4_v2_hybrid_g025 | 200 | absent | 155 | 21 | 32/155 | +80.9524 [+61.9048, +95.2381] | 0.0135 / 0.0000 | -0.0135 [-0.0231, -0.0056] |
| mg4_v2_hybrid_g025 | 200 | present | 88 | 13 | 39/88 | +65.7967 [+41.1951, +87.9121] | 0.8864 / 0.0000 | -0.8864 [-1.7106, -0.2304] |
| mg4_v2_hybrid_g025 | 600 | all | 243 | 34 | 67/243 | +76.1380 [+62.0448, +89.4958] | 0.2641 / 0.0000 | -0.2641 [-0.5212, -0.0700] |
| mg4_v2_hybrid_g025 | 600 | absent | 155 | 21 | 24/155 | +85.7143 [+71.4286, +100.0000] | 0.1115 / 0.0000 | -0.1115 [-0.3013, -0.0100] |
| mg4_v2_hybrid_g025 | 600 | present | 88 | 13 | 43/88 | +60.6685 [+36.6300, +84.6154] | 0.5108 / 0.0000 | -0.5108 [-1.0435, -0.0910] |
| q9_v2_direct_g045 | 200 | all | 265 | 34 | 0/249 | +94.1176 [+85.2941, +100.0000] | 0.1544 / 0.0005 | -0.1539 [-0.2809, -0.0522] |
| q9_v2_direct_g045 | 200 | absent | 159 | 21 | 0/151 | +95.2381 [+85.7143, +100.0000] | 0.1011 / 0.0003 | -0.1008 [-0.2542, -0.0129] |
| q9_v2_direct_g045 | 200 | present | 106 | 13 | 0/98 | +92.3077 [+76.9231, +100.0000] | 0.2405 / 0.0007 | -0.2398 [-0.4476, -0.0583] |
| q9_v2_direct_g045 | 600 | all | 265 | 34 | 8/217 | +77.9412 [+63.2353, +91.1765] | 0.1056 / 0.0015 | -0.1042 [-0.2383, -0.0202] |
| q9_v2_direct_g045 | 600 | absent | 159 | 21 | 0/127 | +76.1905 [+57.1429, +95.2381] | 0.1169 / 0.0021 | -0.1149 [-0.3127, -0.0058] |
| q9_v2_direct_g045 | 600 | present | 106 | 13 | 8/90 | +80.7692 [+57.6923, +100.0000] | 0.0874 / 0.0005 | -0.0869 [-0.1865, -0.0057] |
| q9_v2_direct_g030 | 200 | all | 265 | 34 | 0/217 | +83.8235 [+70.5882, +94.1176] | 0.1810 / 0.0015 | -0.1795 [-0.3229, -0.0621] |
| q9_v2_direct_g030 | 200 | absent | 159 | 21 | 0/127 | +80.9524 [+61.9048, +95.2381] | 0.1582 / 0.0010 | -0.1572 [-0.3596, -0.0132] |
| q9_v2_direct_g030 | 200 | present | 106 | 13 | 0/90 | +88.4615 [+69.2308, +100.0000] | 0.2178 / 0.0022 | -0.2156 [-0.4181, -0.0369] |
| q9_v2_direct_g030 | 600 | all | 265 | 34 | 7/217 | +78.3088 [+63.9706, +91.1765] | 0.0405 / 0.0030 | -0.0375 [-0.0759, -0.0085] |
| q9_v2_direct_g030 | 600 | absent | 159 | 21 | 0/119 | +71.4286 [+52.3810, +90.4762] | 0.0153 / 0.0045 | -0.0108 [-0.0262, +0.0022] |
| q9_v2_direct_g030 | 600 | present | 106 | 13 | 7/98 | +89.4231 [+73.0769, +100.0000] | 0.0813 / 0.0007 | -0.0806 [-0.1698, -0.0092] |

The table below compares 600 minus 200 steps on the same training cases with the same prefix. Gap is the placebo minus cited log probability of the gold answer. All intervals use the registered paired case bootstrap with 10,000 draws and seed 2027. They are pointwise and conditional on one seed and the fixed sample. Positive and negative subsets can include some of the same cases.

| Run | Polarity | Prefix | High change, pp [95%] | G change [95%] | Gap change [95%] |
| --- | --- | --- | ---: | ---: | ---: |
| mg4_v2_obs_g045 | all | direct | +0.0000 [+0.0000, +0.0000] | -0.0213 [-0.0989, +0.0508] | +6.3512 [+3.5589, +9.4257] |
| mg4_v2_obs_g045 | all | observation | +12.3424 [+3.6765, +23.4244] | -0.0121 [-0.0290, -0.0006] | +0.0135 [+0.0018, +0.0286] |
| mg4_v2_obs_g045 | absent | direct | +0.0000 [+0.0000, +0.0000] | -0.0346 [-0.1570, +0.0849] | +10.2828 [+6.4675, +14.3145] |
| mg4_v2_obs_g045 | absent | observation | +1.1905 [+0.0000, +3.5714] | -0.0004 [-0.0012, -0.0000] | +0.0002 [-0.0000, +0.0005] |
| mg4_v2_obs_g045 | present | direct | +0.0000 [+0.0000, +0.0000] | -0.0000 [-0.0000, -0.0000] | +0.0000 [+0.0000, +0.0000] |
| mg4_v2_obs_g045 | present | observation | +30.3571 [+9.6154, +53.5714] | -0.0311 [-0.0712, -0.0015] | +0.0350 [+0.0053, +0.0714] |
| mg4_v2_hybrid_g025 | all | direct | -0.9804 [-8.8235, +5.8824] | -0.0831 [-0.2724, +0.1085] | +1.6258 [+0.5315, +3.0312] |
| mg4_v2_hybrid_g025 | all | observation | +0.0000 [+0.0000, +0.0000] | -0.0000 [-0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] |
| mg4_v2_hybrid_g025 | absent | direct | -4.7619 [-14.2857, +0.0000] | +0.0980 [-0.0050, +0.2897] | +2.5940 [+0.9212, +4.6798] |
| mg4_v2_hybrid_g025 | absent | observation | +0.0000 [+0.0000, +0.0000] | -0.0000 [-0.0000, -0.0000] | +0.0000 [+0.0000, +0.0000] |
| mg4_v2_hybrid_g025 | present | direct | +5.1282 [+0.0000, +15.3846] | -0.3756 [-0.7541, -0.0704] | +0.0619 [+0.0086, +0.1276] |
| mg4_v2_hybrid_g025 | present | observation | +0.0000 [+0.0000, +0.0000] | -0.0000 [-0.0000, +0.0000] | +0.0000 [+0.0000, +0.0000] |
| q9_v2_direct_g045 | all | direct | +2.9412 [+0.0000, +8.8235] | -0.0488 [-0.1178, +0.0114] | +1.2225 [+0.6977, +1.7734] |
| q9_v2_direct_g045 | all | observation | -13.2353 [-25.0000, -2.9412] | +0.0010 [+0.0002, +0.0019] | +0.0005 [+0.0001, +0.0010] |
| q9_v2_direct_g045 | absent | direct | +0.0000 [+0.0000, +0.0000] | +0.0158 [-0.0268, +0.0721] | +1.8885 [+1.1994, +2.5439] |
| q9_v2_direct_g045 | absent | observation | -19.0476 [-38.0952, -4.7619] | +0.0017 [+0.0006, +0.0031] | +0.0009 [+0.0003, +0.0016] |
| q9_v2_direct_g045 | present | direct | +7.6923 [+0.0000, +23.0769] | -0.1532 [-0.2885, -0.0311] | +0.1468 [-0.3475, +0.6495] |
| q9_v2_direct_g045 | present | observation | -3.8462 [-11.5385, +0.0000] | -0.0002 [-0.0009, +0.0002] | -0.0001 [-0.0004, +0.0001] |
| q9_v2_direct_g030 | all | direct | +2.5735 [+0.0000, +7.7206] | -0.1405 [-0.2728, -0.0383] | +1.2721 [+0.7569, +1.8262] |
| q9_v2_direct_g030 | all | observation | -2.9412 [-11.7647, +5.8824] | +0.0015 [-0.0007, +0.0035] | +0.0008 [-0.0003, +0.0018] |
| q9_v2_direct_g030 | absent | direct | +0.0000 [+0.0000, +0.0000] | -0.1429 [-0.3454, -0.0022] | +1.9226 [+1.2495, +2.6233] |
| q9_v2_direct_g030 | absent | observation | -9.5238 [-23.8095, +0.0000] | +0.0034 [+0.0015, +0.0058] | +0.0017 [+0.0007, +0.0029] |
| q9_v2_direct_g030 | present | direct | +6.7308 [+0.0000, +20.1923] | -0.1365 [-0.2733, -0.0151] | +0.2214 [-0.2269, +0.6545] |
| q9_v2_direct_g030 | present | observation | +7.6923 [+0.0000, +23.0769] | -0.0015 [-0.0056, +0.0008] | -0.0008 [-0.0028, +0.0004] |

These pooled case means separate the two logit derivatives and show the largest discrepancy between automatic and analytic differentiation across the two prefixes.

| Run | Step | Gap D/O | Loss D/O | G cited D/O | G placebo D/O | Max absolute error |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 200 | 9.2837 / -0.0135 | 0.5957 / 0.5116 | 0.0000 / 0.0003 | 0.1639 / 0.0119 | 1.6380527267934042e-08 |
| mg4_v2_obs_g045 | 600 | 15.6348 / 0.0000 | 0.6936 / 0.5000 | 0.0000 / 0.0000 | 0.1425 / 0.0000 | 1.6578488581941997e-11 |
| mg4_v2_hybrid_g025 | 200 | 2.3449 / 0.0000 | 0.2682 / 0.4000 | 0.1567 / 0.0000 | 0.1905 / 0.0000 | 2.17305671235124e-08 |
| mg4_v2_hybrid_g025 | 600 | 3.9707 / 0.0000 | 0.2635 / 0.4000 | 0.0720 / 0.0000 | 0.1922 / 0.0000 | 2.9089821218519774e-08 |
| q9_v2_direct_g045 | 200 | 2.8315 / 0.0002 | 0.1245 / 0.3998 | 0.0361 / 0.0005 | 0.1183 / 0.0000 | 2.0589711158258694e-08 |
| q9_v2_direct_g045 | 600 | 4.0540 / 0.0007 | 0.1123 / 0.3993 | 0.0106 / 0.0015 | 0.0951 / 0.0000 | 8.072037205320015e-09 |
| q9_v2_direct_g030 | 200 | 2.8023 / 0.0007 | 0.1105 / 0.3993 | 0.0623 / 0.0015 | 0.1187 / 0.0000 | 3.3874374194553525e-08 |
| q9_v2_direct_g030 | 600 | 4.0745 / 0.0015 | 0.1113 / 0.3985 | 0.0073 / 0.0030 | 0.0333 / 0.0000 | 2.674376275990653e-08 |

The proposed fourfold to twentyfold dominance of the cited derivative in FEEDBACK/033 is a hypothesis about earlier learning dynamics. On these fixed training findings, the 600-step Qwen direct 0.045 model with a direct prefix had a mean absolute cited derivative of 0.01059 versus 0.09506 for the placebo. For Qwen direct 0.030 the corresponding values were 0.00725 and 0.03329. These measurements include the anchor and clipping. They do not support a universal multiplier. They cannot rule out imbalance elsewhere or establish any spillover to diagnoses. The four amended training configurations remain fixed.

A model may have an open hinge in log-probability space and a nearly zero gradient on the logits when the answer is already near probability one. The measured derivatives are local to the answer logits. Neither their sizes nor the gap identify parameter updates or performance on unseen images. Prefix changes here reuse identical observed text and cues from the anchor traces whenever that prefix is included. They do not regenerate traces under the new policy. The cases were conditioned on successful assignments in the original training sample.

Plan 14c60152f63e4c4d6ac1f447f91f6b8fafd4d002c9d85fa8faeb0b2d20422eb3. Report 27484dc4e5b8eec1d34db159208ca5b624913efc0ae1d1793d31baa88132f775. Two analysis runs produced identical bytes.

## Adopt the controller's factorial display names · 2026-12-24T06:36:46Z

CausalDDx-GRPO-only (full outcome + finding-mediated process RL without counterfactual visual binding `L_CF-bind`). The display rule from FEEDBACK/034 applies to new tables and exports. MedGemma has both an original and an ontology variant. These retain distinct internal IDs and labels for the variant where both appear. The other three cells are Outcome-GRPO, CausalDDx-CFBind-only and CausalDDx.

The internal IDs, checkpoints, score computations, earlier audit entries and historical leaderboard rows are unchanged. All four TASK-026 schedules remain fixed. TASK-024 stays paused. No running worker was interrupted.

## Seal the full visual crossover before scoring · 2026-12-24T06:37:17Z

The eight ranks returned all 192 shards. Of 9,480 assigned slots, 9,480 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | 98f11772af8a123b50781783efcacacdf37379527ab6d4475d1ed4a109388086 |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-24T06:39:02Z

Paid SkinCon false-present reward rates were MedGemma CausalDDx-v2-obs-045-s2027 265/1195 (22.18%), MedGemma CausalDDx-v2-hybrid-025-s2027 262/1029 (25.46%), Qwen CausalDDx-v2-direct-045-s2027 190/839 (22.65%), Qwen CausalDDx-v2-direct-030-s2027 190/810 (23.46%). Among eight comparisons on jointly correct cases, 3/8 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5 in process-enabled policies. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These frequencies describe the observed training traces. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | 265/1195 (22.18%) | 265/1195 (22.18%) | 265/1195 (22.18%) | 917/7043 (13.02%) | yes |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 262/1029 (25.46%) | 262/1029 (25.46%) | 262/1029 (25.46%) | 935/7154 (13.07%) | no |
| Qwen CausalDDx-v2-direct-045-s2027 | 190/839 (22.65%) | 190/839 (22.65%) | 190/839 (22.65%) | 713/2932 (24.32%) | yes |
| Qwen CausalDDx-v2-direct-030-s2027 | 190/810 (23.46%) | 190/810 (23.46%) | 190/810 (23.46%) | 706/2749 (25.68%) | yes |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma CausalDDx-v2-obs-045-s2027 | Derm7pt | 3284/7065 (46.48%) | 652/5786 (11.27%) | 36219/53993 (67.08%) | 949/8305 (11.43%) |
| MedGemma CausalDDx-v2-obs-045-s2027 | IU-Xray | 852/1191 (71.54%) | 0/62 (0.00%) | 7902/8202 (96.34%) | 24/145 (16.55%) |
| MedGemma CausalDDx-v2-obs-045-s2027 | SkinCon | 7461/8916 (83.68%) | 265/1195 (22.18%) | 16555/18108 (91.42%) | 78/580 (13.45%) |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | Derm7pt | 3648/8061 (45.25%) | 673/6065 (11.10%) | 38006/54394 (69.87%) | 1015/7268 (13.97%) |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | IU-Xray | 853/1209 (70.55%) | 0/60 (0.00%) | 7903/8204 (96.33%) | 24/127 (18.90%) |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | SkinCon | 7461/8901 (83.82%) | 262/1029 (25.46%) | 16563/18273 (90.64%) | 79/595 (13.28%) |
| Qwen CausalDDx-v2-direct-045-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen CausalDDx-v2-direct-045-s2027 | Derm7pt | 8904/11903 (74.80%) | 523/2049 (25.52%) | 45586/55656 (81.91%) | 1311/6963 (18.83%) |
| Qwen CausalDDx-v2-direct-045-s2027 | IU-Xray | 1128/1294 (87.17%) | 0/44 (0.00%) | 8031/8220 (97.70%) | 0/42 (0.00%) |
| Qwen CausalDDx-v2-direct-045-s2027 | SkinCon | 7823/9142 (85.57%) | 190/839 (22.65%) | 17655/18465 (95.61%) | 56/354 (15.82%) |
| Qwen CausalDDx-v2-direct-030-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen CausalDDx-v2-direct-030-s2027 | Derm7pt | 9141/12165 (75.14%) | 516/1900 (27.16%) | 45501/55658 (81.75%) | 1303/6827 (19.09%) |
| Qwen CausalDDx-v2-direct-030-s2027 | IU-Xray | 1128/1296 (87.04%) | 0/39 (0.00%) | 8031/8225 (97.64%) | 0/40 (0.00%) |
| Qwen CausalDDx-v2-direct-030-s2027 | SkinCon | 7830/9164 (85.44%) | 190/810 (23.46%) | 17661/18494 (95.50%) | 53/332 (15.96%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | 153600 | 106421 | 0 | 106421 | 57779 | 0 | 19582 | 0.35 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 153600 | 109149 | 0 | 109149 | 60282 | 0 | 49056 | 15.48 |
| Qwen CausalDDx-v2-direct-045-s2027 | 153600 | 115075 | 0 | 115075 | 63323 | 0 | 100131 | 51.91 |
| Qwen CausalDDx-v2-direct-030-s2027 | 153600 | 115989 | 0 | 115989 | 64004 | 0 | 102276 | 53.33 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-v2-direct-045-s2027 | 11 | 303/395 | 250 | 63.29 | 0 | 0.00 | 250 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen CausalDDx-v2-direct-030-s2027 | 10 | 201/395 | 252 | 63.80 | 0 | 0.00 | 252 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen Outcome-GRPO | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| Qwen CausalDDx-GRPO-only (ontology) | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| MedGemma CausalDDx-v2-obs-045-s2027 | 3 | 366/395 | 315 | 79.75 | 0 | 0.00 | 315 | dotted or linear irregular vessels → blue-whitish veil → atypical pigment network |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 6 | 249/395 | 284 | 71.90 | 0 | 0.00 | 284 | dotted or linear irregular vessels → blue-whitish veil → atypical pigment network |
| MedGemma Outcome-GRPO | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |
| MedGemma CausalDDx-GRPO-only (ontology) | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-v2-direct-045-s2027 | 1185 | 240 | 945 | 80.08 [77.81, 82.28] | 74.17 [68.75, 79.38] | 81.59 [79.11, 84.04] | 25.83 [20.62, 31.25] |
| Qwen CausalDDx-v2-direct-030-s2027 | 1185 | 252 | 933 | 79.07 [76.71, 81.35] | 76.19 [70.90, 81.25] | 79.85 [77.30, 82.42] | 23.81 [18.75, 29.10] |
| Qwen Outcome-GRPO | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| Qwen CausalDDx-GRPO-only (ontology) | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |
| MedGemma CausalDDx-v2-obs-045-s2027 | 1185 | 107 | 1078 | 84.89 [82.95, 86.75] | 62.62 [53.33, 71.58] | 87.11 [85.23, 88.98] | 37.38 [28.42, 46.67] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 1185 | 167 | 1018 | 85.57 [83.54, 87.51] | 67.07 [59.43, 74.39] | 88.61 [86.62, 90.54] | 32.93 [25.61, 40.57] |
| MedGemma Outcome-GRPO | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| MedGemma CausalDDx-GRPO-only (ontology) | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-v2-direct-045-s2027 | 178/699 | 25.46 [22.32, 28.57] | 771/2066 | 37.32 [36.30, 38.32] | 347 | 0 |
| Qwen CausalDDx-v2-direct-030-s2027 | 192/699 | 27.47 [24.11, 30.78] | 745/2066 | 36.06 [34.99, 37.12] | 319 | 0 |
| Qwen Outcome-GRPO | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |
| MedGemma CausalDDx-v2-obs-045-s2027 | 67/699 | 9.59 [7.32, 11.96] | 939/2066 | 45.45 [44.44, 46.48] | 493 | 0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 112/699 | 16.02 [13.15, 18.94] | 902/2066 | 43.66 [42.53, 44.82] | 471 | 0 |
| MedGemma Outcome-GRPO | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-v2-direct-045-s2027 | atypical pigment network | 21/93 | 66 | 6 | 0 | 276/302 | 11 | 15 | 0 |
| Qwen CausalDDx-v2-direct-045-s2027 | blue-whitish veil | 51/75 | 24 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| Qwen CausalDDx-v2-direct-045-s2027 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-v2-direct-045-s2027 | irregular dots or globules | 98/177 | 79 | 0 | 0 | 191/218 | 27 | 0 | 0 |
| Qwen CausalDDx-v2-direct-045-s2027 | irregular pigmentation | 3/124 | 4 | 117 | 0 | 7/271 | 0 | 264 | 0 |
| Qwen CausalDDx-v2-direct-045-s2027 | irregular streaks | 5/94 | 1 | 88 | 0 | 0/301 | 1 | 300 | 0 |
| Qwen CausalDDx-v2-direct-045-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen CausalDDx-v2-direct-030-s2027 | atypical pigment network | 12/93 | 51 | 30 | 0 | 204/302 | 5 | 93 | 0 |
| Qwen CausalDDx-v2-direct-030-s2027 | blue-whitish veil | 46/75 | 29 | 0 | 0 | 298/320 | 22 | 0 | 0 |
| Qwen CausalDDx-v2-direct-030-s2027 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-v2-direct-030-s2027 | irregular dots or globules | 100/177 | 77 | 0 | 0 | 192/218 | 26 | 0 | 0 |
| Qwen CausalDDx-v2-direct-030-s2027 | irregular pigmentation | 23/124 | 31 | 70 | 0 | 49/271 | 5 | 217 | 0 |
| Qwen CausalDDx-v2-direct-030-s2027 | irregular streaks | 11/94 | 0 | 83 | 0 | 2/301 | 2 | 297 | 0 |
| Qwen CausalDDx-v2-direct-030-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen Outcome-GRPO | atypical pigment network | 25/93 | 28 | 40 | 0 | 201/302 | 21 | 80 | 0 |
| Qwen Outcome-GRPO | blue-whitish veil | 55/75 | 20 | 0 | 0 | 276/320 | 36 | 8 | 0 |
| Qwen Outcome-GRPO | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 7/365 | 0 | 358 | 0 |
| Qwen Outcome-GRPO | irregular dots or globules | 113/177 | 63 | 1 | 0 | 172/218 | 40 | 6 | 0 |
| Qwen Outcome-GRPO | irregular pigmentation | 28/124 | 40 | 56 | 0 | 56/271 | 2 | 213 | 0 |
| Qwen Outcome-GRPO | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 1 | 300 | 0 |
| Qwen Outcome-GRPO | regression structures | 1/106 | 0 | 105 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | atypical pigment network | 17/93 | 59 | 17 | 0 | 252/302 | 7 | 43 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | blue-whitish veil | 45/75 | 30 | 0 | 0 | 305/320 | 13 | 2 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | irregular dots or globules | 97/177 | 80 | 0 | 0 | 188/218 | 29 | 1 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | irregular pigmentation | 0/124 | 5 | 119 | 0 | 16/271 | 0 | 255 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | irregular streaks | 16/94 | 3 | 75 | 0 | 16/301 | 5 | 280 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma CausalDDx-v2-obs-045-s2027 | atypical pigment network | 5/93 | 79 | 9 | 0 | 280/302 | 2 | 20 | 0 |
| MedGemma CausalDDx-v2-obs-045-s2027 | blue-whitish veil | 45/75 | 30 | 0 | 0 | 290/320 | 30 | 0 | 0 |
| MedGemma CausalDDx-v2-obs-045-s2027 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 364/365 | 1 | 0 | 0 |
| MedGemma CausalDDx-v2-obs-045-s2027 | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma CausalDDx-v2-obs-045-s2027 | irregular pigmentation | 12/124 | 1 | 111 | 0 | 5/271 | 4 | 262 | 0 |
| MedGemma CausalDDx-v2-obs-045-s2027 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-v2-obs-045-s2027 | regression structures | 4/106 | 0 | 102 | 0 | 0/289 | 3 | 286 | 0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | atypical pigment network | 2/93 | 54 | 37 | 0 | 237/302 | 1 | 64 | 0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | blue-whitish veil | 51/75 | 24 | 0 | 0 | 282/320 | 38 | 0 | 0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 362/365 | 3 | 0 | 0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | irregular dots or globules | 42/177 | 2 | 133 | 0 | 3/218 | 7 | 208 | 0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | irregular pigmentation | 16/124 | 7 | 101 | 0 | 18/271 | 6 | 247 | 0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma Outcome-GRPO | atypical pigment network | 0/93 | 0 | 93 | 0 | 14/302 | 0 | 288 | 0 |
| MedGemma Outcome-GRPO | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| MedGemma Outcome-GRPO | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 355/365 | 0 | 10 | 0 |
| MedGemma Outcome-GRPO | irregular dots or globules | 28/177 | 6 | 143 | 0 | 5/218 | 14 | 199 | 0 |
| MedGemma Outcome-GRPO | irregular pigmentation | 59/124 | 65 | 0 | 0 | 238/271 | 27 | 6 | 0 |
| MedGemma Outcome-GRPO | irregular streaks | 4/94 | 0 | 90 | 0 | 0/301 | 2 | 299 | 0 |
| MedGemma Outcome-GRPO | regression structures | 34/106 | 42 | 30 | 0 | 206/289 | 52 | 31 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | atypical pigment network | 0/93 | 17 | 76 | 0 | 90/302 | 0 | 212 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | blue-whitish veil | 45/75 | 30 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | irregular dots or globules | 28/177 | 0 | 149 | 0 | 1/218 | 5 | 212 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | irregular pigmentation | 49/124 | 35 | 40 | 0 | 130/271 | 37 | 104 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | regression structures | 1/106 | 0 | 105 | 0 | 1/289 | 1 | 287 | 0 |

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | +5.06 [+2.53, +7.59] | +6.06 [-4.02, +16.21] | +1.94 [-0.43, +4.37] | -6.06 [-16.21, +4.02] | -8.30 [-11.21, -5.44] | +5.86 [+4.33, +7.41] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | +0.00 [-1.69, +1.69] | -1.97 [-9.85, +5.99] | -1.72 [-3.29, -0.17] | +1.97 [-5.99, +9.85] | -8.15 [-10.03, -6.33] | +2.76 [+1.78, +3.77] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | +5.74 [+3.21, +8.19] | +10.50 [+1.33, +19.59] | +3.44 [+1.12, +5.80] | -10.50 [-19.59, -1.33] | -1.86 [-5.09, +1.41] | +4.07 [+2.57, +5.58] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | +0.68 [-0.93, +2.28] | +2.48 [-3.96, +9.01] | -0.22 [-1.67, +1.22] | -2.48 [-9.01, +3.96] | -1.72 [-3.63, +0.15] | +0.97 [+0.05, +1.86] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | +1.27 [-0.76, +3.29] | +5.22 [+1.07, +9.42] | -0.92 [-2.78, +0.93] | -5.22 [-9.42, -1.07] | -6.29 [-8.70, -3.96] | +2.86 [+1.92, +3.83] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | -0.39 [-1.54, +0.76] | -2.25 [-4.91, +0.28] | +0.14 [-0.94, +1.23] | +2.25 [-0.28, +4.91] | +0.43 [-1.24, +2.15] | -0.29 [-0.81, +0.20] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | +0.25 [-1.77, +2.11] | +7.25 [+3.28, +11.31] | -2.65 [-4.44, -0.92] | -7.25 [-11.31, -3.28] | -4.29 [-6.65, -2.01] | +1.60 [+0.72, +2.46] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | -1.40 [-2.77, -0.05] | -0.23 [-3.24, +2.77] | -1.60 [-2.98, -0.28] | +0.23 [-2.77, +3.24] | +2.43 [+0.59, +4.27] | -1.55 [-2.23, -0.90] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | Precision | 425 | 91.29 [88.65, 93.80] | 91.06 [88.29, 93.65] | +0.24 [-0.48, +1.15] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | Sensitivity | 45 | 33.33 [20.41, 46.94] | 28.89 [16.33, 42.11] | +4.44 [+0.00, +11.43] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | Specificity | 380 | 98.16 [96.77, 99.46] | 98.42 [97.11, 99.48] | -0.26 [-0.81, +0.00] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Precision | 914 | 87.96 [85.68, 90.13] | 88.40 [86.18, 90.52] | -0.44 [-1.22, +0.33] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Sensitivity | 132 | 41.67 [32.58, 51.20] | 41.67 [32.61, 51.22] | +0.00 [-2.24, +2.26] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Specificity | 782 | 95.78 [94.37, 97.14] | 96.29 [94.97, 97.51] | -0.51 [-1.40, +0.26] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | Precision | 462 | 90.04 [87.47, 92.58] | 91.34 [88.84, 93.72] | -1.30 [-2.63, +0.00] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | Sensitivity | 67 | 46.27 [35.00, 57.81] | 49.25 [38.10, 60.81] | -2.99 [-9.09, +2.78] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | Specificity | 395 | 97.47 [95.87, 98.76] | 98.48 [97.24, 99.50] | -1.01 [-2.28, +0.00] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Precision | 968 | 86.88 [84.58, 89.10] | 87.81 [85.61, 89.95] | -0.93 [-2.09, +0.20] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Sensitivity | 167 | 53.29 [44.59, 62.00] | 51.50 [42.69, 60.27] | +1.80 [-1.74, +5.39] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Specificity | 801 | 93.88 [92.11, 95.55] | 95.38 [93.87, 96.79] | -1.50 [-2.69, -0.38] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | Precision | 1060 | 80.57 [78.23, 82.81] | 79.91 [77.44, 82.29] | +0.66 [-1.23, +2.52] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | Sensitivity | 311 | 52.09 [45.98, 58.18] | 62.70 [56.75, 68.57] | -10.61 [-15.31, -6.31] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | Specificity | 749 | 92.39 [90.45, 94.18] | 87.05 [84.66, 89.34] | +5.34 [+3.69, +7.11] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Precision | 1126 | 80.11 [77.74, 82.33] | 80.55 [78.22, 82.79] | -0.44 [-1.43, +0.54] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Sensitivity | 333 | 50.45 [44.44, 56.50] | 49.25 [43.48, 55.10] | +1.20 [-1.83, +4.29] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Specificity | 793 | 92.56 [90.65, 94.29] | 93.69 [92.03, 95.24] | -1.13 [-2.04, -0.26] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | Precision | 1063 | 79.30 [76.88, 81.68] | 78.74 [76.13, 81.26] | +0.56 [-1.34, +2.41] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | Sensitivity | 338 | 51.18 [45.23, 57.23] | 61.24 [55.59, 66.77] | -10.06 [-14.37, -5.87] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | Specificity | 725 | 92.41 [90.43, 94.27] | 86.90 [84.41, 89.27] | +5.52 [+3.67, +7.47] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Precision | 1068 | 80.24 [77.80, 82.58] | 80.90 [78.50, 83.18] | -0.66 [-1.60, +0.28] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Sensitivity | 317 | 50.47 [44.44, 56.66] | 50.47 [44.48, 56.58] | +0.00 [-2.54, +2.62] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Specificity | 751 | 92.81 [90.86, 94.62] | 93.74 [92.01, 95.33] | -0.93 [-1.83, -0.13] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-v2-direct-045-s2027 | Eligible | 69/395 | 17.47 [13.92, 21.01] | 17.47 [13.92, 21.01] | 1.77 [0.51, 3.29] | 87.09 [83.80, 90.13] |
| Qwen CausalDDx-v2-direct-045-s2027 | Initially correct | 31/292 | 10.62 [7.19, 14.38] | 10.62 [7.19, 14.38] | 1.03 [0.00, 2.40] | 93.15 [90.75, 95.21] |
| Qwen CausalDDx-v2-direct-030-s2027 | Eligible | 64/395 | 16.20 [12.66, 20.00] | 16.20 [12.66, 20.00] | 1.52 [0.51, 2.78] | 87.85 [84.81, 90.89] |
| Qwen CausalDDx-v2-direct-030-s2027 | Initially correct | 33/298 | 11.07 [7.72, 14.77] | 11.07 [7.72, 14.77] | 1.34 [0.34, 2.68] | 93.29 [90.94, 95.30] |
| Qwen Outcome-GRPO | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome-GRPO | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| Qwen CausalDDx-GRPO-only (ontology) | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen CausalDDx-GRPO-only (ontology) | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |
| MedGemma CausalDDx-v2-obs-045-s2027 | Eligible | 75/395 | 18.99 [15.44, 22.78] | 19.04 [15.48, 22.78] | 0.00 [0.00, 0.00] | 14.18 [11.39, 17.22] |
| MedGemma CausalDDx-v2-obs-045-s2027 | Initially correct | 30/259 | 11.58 [7.72, 15.44] | 11.58 [7.72, 15.44] | 0.00 [0.00, 0.00] | 10.42 [9.65, 11.58] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | Eligible | 1/395 | 0.25 [0.00, 0.76] | 0.25 [0.00, 0.76] | 0.00 [0.00, 0.00] | 13.67 [10.89, 16.71] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | Initially correct | 1/267 | 0.37 [0.00, 1.12] | 0.37 [0.00, 1.12] | 0.00 [0.00, 0.00] | 9.74 [9.36, 10.49] |
| MedGemma Outcome-GRPO | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome-GRPO | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |
| MedGemma CausalDDx-GRPO-only (ontology) | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma CausalDDx-GRPO-only (ontology) | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | 395 | -28.61 [-34.94, -21.77] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | 395 | -16.71 [-23.04, -10.38] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | 395 | -47.34 [-52.15, -42.78] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | 395 | -35.44 [-40.00, -30.89] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | 395 | -0.51 [-4.56, +3.54] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | 395 | -32.41 [-37.97, -26.58] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | 395 | -1.77 [-5.57, +2.03] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | 395 | -33.67 [-39.24, -28.10] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 237 | +2.83 [+0.31, +5.33] | +2.13 [+0.10, +4.14] | +0.70 [-1.58, +3.01] | -5.49 [-9.50, -1.47] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 237 | +2.53 [-1.69, +6.75] | +5.06 [+1.90, +8.23] | -2.53 [-5.91, +0.63] | -13.50 [-19.83, -7.17] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +1.67 [-0.39, +3.73] | +0.69 [-0.72, +2.07] | +0.98 [-0.76, +2.75] | -2.37 [-5.19, +0.46] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +0.76 [-2.53, +4.05] | +3.67 [+1.52, +5.82] | -2.91 [-5.57, -0.25] | -8.35 [-12.66, -4.05] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | concordant | drop | 130 | +4.93 [+1.70, +8.31] | +2.89 [-0.07, +6.00] | +2.04 [-0.85, +4.99] | -5.77 [-12.01, +0.14] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | concordant | flip | 130 | +3.85 [-1.54, +9.23] | +6.54 [+2.31, +10.77] | -2.69 [-7.31, +1.92] | -13.08 [-21.54, -4.62] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 239 | +0.18 [-3.29, +3.59] | -0.35 [-1.43, +0.69] | +0.53 [-2.69, +3.76] | +0.43 [-1.71, +2.58] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 239 | -15.48 [-20.92, -10.04] | +0.42 [-1.26, +2.09] | -15.90 [-21.13, -10.88] | -2.51 [-5.86, +0.42] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +1.45 [-1.14, +4.01] | -0.43 [-1.21, +0.29] | +1.88 [-0.51, +4.30] | +0.71 [-0.77, +2.26] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | -11.90 [-15.70, -7.85] | +0.51 [-0.76, +1.77] | -12.41 [-16.08, -8.73] | -2.53 [-5.06, -0.25] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 168 | +0.55 [-3.99, +4.99] | -0.23 [-1.53, +1.00] | +0.78 [-3.31, +4.86] | +0.46 [-2.01, +3.05] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 168 | -16.67 [-23.81, -9.52] | +0.60 [-1.19, +2.38] | -17.26 [-23.82, -10.71] | -1.19 [-4.76, +2.38] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 250 | +3.30 [+1.07, +5.63] | +2.39 [+0.52, +4.31] | +0.91 [-1.08, +2.95] | -4.78 [-8.63, -1.05] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 250 | +3.20 [-0.40, +6.80] | +5.00 [+2.00, +8.00] | -1.80 [-4.60, +1.00] | -10.00 [-16.00, -4.00] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +2.14 [+0.19, +4.11] | +1.00 [-0.39, +2.34] | +1.14 [-0.60, +2.89] | -2.00 [-4.68, +0.77] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +0.76 [-2.28, +3.80] | +3.42 [+1.27, +5.57] | -2.66 [-5.19, -0.13] | -6.84 [-11.14, -2.53] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | concordant | drop | 127 | +5.25 [+2.10, +8.53] | +3.13 [-0.03, +6.30] | +2.12 [-0.71, +5.10] | -6.25 [-12.59, +0.07] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | concordant | flip | 127 | +3.15 [-1.57, +8.66] | +5.51 [+0.79, +10.24] | -2.36 [-7.09, +2.36] | -11.02 [-20.47, -1.57] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 255 | +0.64 [-2.58, +3.86] | +0.25 [-0.47, +1.01] | +0.39 [-2.75, +3.46] | -0.50 [-2.01, +0.94] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 255 | -14.12 [-19.22, -9.40] | +0.39 [-0.59, +1.57] | -14.51 [-19.41, -9.80] | -0.78 [-3.14, +1.18] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +1.91 [-0.57, +4.38] | +0.06 [-0.59, +0.69] | +1.85 [-0.53, +4.26] | -0.12 [-1.37, +1.18] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | -11.90 [-15.70, -8.10] | +0.63 [-0.25, +1.65] | -12.53 [-16.20, -8.99] | -1.27 [-3.29, +0.51] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 173 | +0.75 [-3.61, +5.10] | +0.32 [-0.62, +1.36] | +0.43 [-3.75, +4.55] | -0.65 [-2.71, +1.25] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 173 | -16.76 [-23.70, -9.83] | +0.00 [-1.16, +1.16] | -16.76 [-23.41, -10.40] | +0.00 [-2.31, +2.31] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | common_correct | drop | 283 | +4.21 [+1.57, +6.81] | +0.66 [-1.46, +2.74] | +3.55 [+1.27, +5.88] | +5.68 [+2.78, +8.63] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | common_correct | flip | 283 | +5.65 [+1.06, +10.25] | +1.41 [-1.24, +3.89] | +4.24 [-0.18, +8.66] | +3.53 [-0.71, +7.77] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | +3.48 [+1.15, +5.78] | +0.69 [-1.06, +2.42] | +2.79 [+0.74, +4.75] | +3.11 [+0.66, +5.67] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +7.59 [+2.78, +12.41] | +1.39 [-0.89, +3.67] | +6.20 [+1.65, +10.63] | +3.29 [-0.51, +7.34] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | concordant | drop | 141 | +3.93 [+1.25, +6.56] | -0.14 [-3.02, +2.59] | +4.07 [+1.34, +6.85] | +1.31 [-2.99, +5.65] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | concordant | flip | 141 | +2.84 [-2.13, +7.80] | -0.35 [-3.55, +2.48] | +3.19 [-1.77, +8.16] | +0.71 [-4.96, +6.38] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 280 | +7.58 [+4.89, +10.30] | -0.79 [-2.34, +0.79] | +8.37 [+6.05, +10.70] | -0.93 [-3.12, +1.40] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 280 | +7.14 [+2.50, +12.14] | -0.18 [-1.96, +1.79] | +7.32 [+2.86, +11.79] | +0.36 [-3.57, +4.29] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +4.96 [+2.51, +7.37] | -0.54 [-1.73, +0.67] | +5.49 [+3.30, +7.63] | -1.23 [-2.94, +0.56] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +8.35 [+3.80, +12.91] | +0.25 [-1.39, +1.90] | +8.10 [+3.80, +12.41] | +1.01 [-2.28, +4.56] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 155 | +6.28 [+3.31, +9.22] | -1.54 [-3.33, +0.05] | +7.82 [+5.34, +10.43] | -1.42 [-3.78, +0.99] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 155 | +4.52 [-0.65, +10.32] | -0.32 [-2.58, +1.94] | +4.84 [-0.32, +10.00] | -1.94 [-5.81, +1.94] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | common_correct | drop | 288 | +0.44 [-2.65, +3.51] | -0.98 [-3.17, +1.12] | +1.42 [-1.19, +3.96] | +3.05 [+0.14, +6.01] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | common_correct | flip | 288 | +0.35 [-4.86, +5.56] | -0.52 [-3.12, +1.91] | +0.87 [-3.82, +5.56] | +0.35 [-3.47, +4.17] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | +0.46 [-2.13, +3.02] | -0.74 [-2.50, +1.01] | +1.19 [-0.96, +3.25] | +1.47 [-0.92, +3.86] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +2.28 [-2.78, +7.34] | +0.76 [-1.65, +3.04] | +1.52 [-3.16, +6.08] | +0.00 [-3.80, +3.80] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | concordant | drop | 142 | -0.48 [-4.38, +3.11] | -3.03 [-6.05, -0.12] | +2.54 [-0.76, +5.56] | -2.36 [-6.36, +1.64] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | concordant | flip | 142 | -7.04 [-12.68, -1.41] | -3.87 [-7.04, -0.70] | -3.17 [-8.10, +1.76] | -3.52 [-7.75, +0.70] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 287 | +3.62 [+0.68, +6.56] | -2.84 [-4.64, -1.08] | +6.45 [+4.11, +8.74] | -3.08 [-5.43, -0.76] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 287 | +0.35 [-4.88, +5.92] | -2.96 [-5.05, -0.87] | +3.31 [-1.74, +8.19] | -1.74 [-4.88, +1.05] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +1.94 [-0.56, +4.42] | -2.28 [-3.65, -0.94] | +4.22 [+2.11, +6.28] | -2.80 [-4.66, -1.00] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +3.04 [-1.77, +7.85] | -2.03 [-4.05, +0.00] | +5.06 [+0.63, +9.49] | -1.52 [-4.56, +1.52] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 164 | +3.69 [+0.20, +6.90] | -3.08 [-5.33, -1.18] | +6.76 [+4.19, +9.21] | -2.88 [-4.96, -1.15] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 164 | -1.22 [-7.32, +5.49] | -3.05 [-5.79, -0.61] | +1.83 [-3.66, +7.62] | -2.44 [-4.88, -0.61] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 237 | -0.63 [-1.40, +0.08] | +1.41 [-2.05, +4.72] | -0.02 [-0.89, +0.93] | -3.46 [-5.94, -1.05] | -2.04 [-5.45, +1.53] | +3.45 [+0.87, +6.04] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 237 | -0.84 [-2.53, +0.84] | +8.44 [+3.80, +13.08] | +0.84 [-0.84, +2.53] | -3.38 [-7.17, +0.42] | -9.28 [-14.35, -4.64] | +4.22 [+0.00, +8.44] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | -0.46 [-1.14, +0.15] | -0.26 [-2.66, +2.09] | +0.03 [-0.49, +0.61] | -2.14 [-4.11, -0.19] | -0.21 [-2.62, +2.30] | +2.17 [+0.18, +4.20] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +0.00 [-1.27, +1.27] | +7.09 [+3.80, +10.38] | +0.51 [-0.51, +1.52] | -0.76 [-3.80, +2.28] | -7.09 [-10.63, -3.54] | +1.27 [-2.03, +4.56] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | concordant | drop | 130 | +0.00 [-0.00, +0.00] | +0.84 [-4.06, +5.86] | +0.00 [-0.00, +0.00] | -4.93 [-8.31, -1.70] | -0.84 [-5.86, +4.06] | +4.93 [+1.70, +8.31] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | concordant | flip | 130 | +0.00 [+0.00, +0.00] | +9.23 [+2.31, +16.15] | +0.00 [+0.00, +0.00] | -3.85 [-9.23, +1.54] | -9.23 [-16.15, -2.31] | +3.85 [-1.54, +9.23] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 239 | -0.62 [-1.39, +0.08] | -1.37 [-4.57, +1.85] | -0.49 [-1.23, +0.21] | -0.80 [-4.17, +2.58] | +0.74 [-2.57, +4.04] | +0.31 [-3.19, +3.76] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 239 | -0.42 [-2.09, +0.84] | +16.74 [+11.72, +21.76] | +0.42 [-0.84, +2.09] | +15.06 [+10.04, +20.50] | -17.15 [-22.59, -12.13] | -14.64 [-20.08, -9.21] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | -0.46 [-1.14, +0.15] | -2.70 [-5.11, -0.38] | -0.38 [-1.06, +0.23] | -1.91 [-4.38, +0.57] | +2.24 [-0.20, +4.70] | +1.53 [-1.08, +4.07] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +0.00 [-1.27, +1.27] | +13.67 [+10.13, +17.47] | +0.76 [-0.25, +2.03] | +11.90 [+8.10, +15.70] | -13.67 [-17.47, -9.87] | -11.14 [-14.94, -7.34] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 168 | -0.41 [-0.84, -0.00] | -1.42 [-5.57, +2.64] | -0.41 [-0.84, -0.00] | -0.96 [-5.39, +3.58] | +1.01 [-3.07, +5.17] | +0.55 [-3.99, +4.99] |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 168 | +0.60 [+0.00, +1.79] | +18.45 [+11.90, +25.00] | +0.60 [+0.00, +1.79] | +17.26 [+10.12, +24.40] | -17.86 [-24.40, -11.31] | -16.67 [-23.81, -9.52] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 250 | +0.00 [-0.00, +0.00] | +1.48 [-1.68, +4.66] | +0.00 [+0.00, +0.01] | -3.30 [-5.63, -1.07] | -1.48 [-4.66, +1.68] | +3.30 [+1.08, +5.63] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 250 | +0.00 [+0.00, +0.00] | +6.80 [+2.40, +11.20] | +0.00 [+0.00, +0.00] | -3.20 [-6.80, +0.40] | -6.80 [-11.20, -2.40] | +3.20 [-0.40, +6.80] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +0.00 [-0.00, +0.00] | -0.14 [-2.57, +2.26] | +0.00 [+0.00, +0.01] | -2.14 [-4.11, -0.19] | +0.14 [-2.26, +2.57] | +2.14 [+0.20, +4.12] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +6.08 [+2.53, +9.62] | +0.00 [+0.00, +0.00] | -0.76 [-3.80, +2.28] | -6.08 [-9.62, -2.53] | +0.76 [-2.28, +3.80] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | concordant | drop | 127 | +0.00 [+0.00, +0.00] | +1.00 [-4.20, +6.05] | +0.00 [-0.00, +0.00] | -5.25 [-8.53, -2.10] | -1.00 [-6.05, +4.20] | +5.25 [+2.10, +8.53] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | concordant | flip | 127 | +0.00 [+0.00, +0.00] | +7.87 [+0.00, +15.75] | +0.00 [+0.00, +0.00] | -3.15 [-8.66, +1.57] | -7.87 [-15.75, +0.00] | +3.15 [-1.57, +8.66] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 255 | +0.00 [-0.00, +0.00] | -0.13 [-3.29, +3.10] | +0.00 [+0.00, +0.00] | -0.64 [-3.86, +2.58] | +0.14 [-3.10, +3.29] | +0.64 [-2.58, +3.86] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 255 | +0.00 [+0.00, +0.00] | +14.90 [+10.20, +19.61] | +0.00 [+0.00, +0.00] | +14.12 [+9.40, +19.22] | -14.90 [-19.61, -10.20] | -14.12 [-19.22, -9.40] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +0.00 [-0.00, +0.00] | -1.79 [-4.32, +0.69] | +0.00 [+0.00, +0.00] | -1.91 [-4.38, +0.57] | +1.79 [-0.68, +4.32] | +1.91 [-0.57, +4.38] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +0.00 [+0.00, +0.00] | +13.16 [+9.37, +16.96] | +0.00 [+0.00, +0.00] | +11.90 [+8.10, +15.70] | -13.16 [-16.96, -9.37] | -11.90 [-15.70, -8.10] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 173 | -0.00 [-0.00, -0.00] | -0.11 [-4.30, +4.08] | -0.00 [-0.00, -0.00] | -0.75 [-5.10, +3.61] | +0.11 [-4.08, +4.30] | +0.75 [-3.61, +5.10] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 173 | +0.00 [+0.00, +0.00] | +16.76 [+10.40, +23.12] | +0.00 [+0.00, +0.00] | +16.76 [+9.83, +23.70] | -16.76 [-23.12, -10.40] | -16.76 [-23.70, -9.83] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | common_correct | drop | 283 | +3.78 [+1.61, +5.92] | -2.61 [-4.54, -0.69] | +0.29 [-3.07, +3.60] | -0.42 [-2.58, +1.75] | +6.39 [+3.99, +8.73] | +0.71 [-2.36, +3.79] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | common_correct | flip | 283 | +4.59 [+1.41, +7.77] | -1.41 [-4.59, +1.77] | +1.41 [-2.83, +5.65] | -1.06 [-4.59, +2.47] | +6.01 [+1.41, +10.95] | +2.47 [-2.83, +7.77] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | +3.27 [+1.21, +5.27] | -1.07 [-2.89, +0.76] | +1.02 [-1.76, +3.77] | -0.21 [-2.20, +1.80] | +4.34 [+2.18, +6.46] | +1.23 [-1.39, +3.80] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +6.84 [+3.54, +10.13] | -1.01 [-4.56, +2.53] | +3.80 [-0.25, +7.85] | -0.76 [-4.31, +2.78] | +7.85 [+3.04, +12.41] | +4.56 [-0.76, +9.62] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | concordant | drop | 141 | +3.92 [+1.63, +6.57] | -0.81 [-2.51, +1.17] | +3.41 [-1.55, +8.61] | -0.01 [-2.19, +2.52] | +4.73 [+2.64, +7.02] | +3.42 [-1.00, +7.86] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | concordant | flip | 141 | +4.96 [+1.42, +9.22] | +1.42 [-2.13, +4.96] | +4.96 [-1.42, +11.35] | +2.13 [-1.42, +5.67] | +3.55 [-0.71, +8.51] | +2.84 [-3.55, +9.22] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 280 | +4.56 [+2.29, +6.82] | -3.34 [-5.38, -1.34] | +5.82 [+3.12, +8.36] | -3.02 [-5.16, -0.95] | +7.90 [+5.47, +10.42] | +8.83 [+6.15, +11.50] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 280 | +6.07 [+2.86, +9.64] | -1.43 [-5.00, +2.14] | +6.07 [+2.50, +9.64] | -1.07 [-4.29, +2.14] | +7.50 [+2.86, +12.50] | +7.14 [+2.14, +11.79] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +3.27 [+1.21, +5.27] | -1.61 [-3.36, +0.19] | +4.42 [+2.07, +6.65] | -1.69 [-3.54, +0.15] | +4.88 [+2.61, +7.14] | +6.11 [+3.63, +8.47] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +6.84 [+3.54, +10.13] | -1.77 [-5.06, +1.52] | +6.08 [+2.53, +9.62] | -1.52 [-4.56, +1.52] | +8.61 [+4.05, +13.16] | +7.59 [+3.04, +12.15] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 155 | +3.96 [+1.28, +6.78] | -3.15 [-5.61, -0.82] | +6.21 [+3.20, +9.21] | -2.32 [-4.69, +0.09] | +7.11 [+4.49, +9.88] | +8.53 [+5.57, +11.42] |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 155 | +3.23 [-0.65, +7.10] | -0.65 [-5.16, +3.23] | +4.52 [+0.65, +9.03] | -1.29 [-5.16, +2.58] | +3.87 [-1.29, +9.68] | +5.81 [+0.00, +11.61] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | common_correct | drop | 288 | +0.11 [-2.77, +2.87] | -2.83 [-4.92, -0.83] | -0.43 [-3.84, +3.05] | -0.32 [-2.62, +1.98] | +2.95 [+0.19, +5.65] | -0.11 [-3.32, +3.08] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | common_correct | flip | 288 | +0.00 [-4.17, +4.17] | -1.04 [-4.51, +2.43] | +0.35 [-3.82, +4.51] | -0.35 [-3.82, +3.12] | +1.04 [-3.82, +5.90] | +0.69 [-4.51, +5.90] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | +0.25 [-2.11, +2.47] | -1.68 [-3.55, +0.20] | +0.25 [-2.49, +2.90] | -0.21 [-2.20, +1.80] | +1.93 [-0.33, +4.10] | +0.46 [-2.21, +3.06] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +1.52 [-2.28, +5.06] | +0.00 [-3.54, +3.80] | +0.76 [-3.04, +4.30] | -0.76 [-4.31, +2.78] | +1.52 [-3.29, +6.33] | +1.52 [-3.54, +6.58] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | concordant | drop | 142 | -0.04 [-3.91, +3.46] | -1.40 [-3.43, +0.76] | +4.16 [-1.00, +9.21] | +0.44 [-1.90, +3.09] | +1.36 [-1.90, +4.30] | +3.72 [-0.75, +7.87] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | concordant | flip | 142 | -3.52 [-7.75, +0.70] | +1.41 [-2.11, +4.93] | +2.11 [-2.82, +7.75] | +3.52 [+0.00, +7.75] | -4.93 [-9.86, +0.00] | -1.41 [-7.04, +4.23] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 287 | +0.63 [-2.20, +3.38] | -4.29 [-6.45, -2.13] | +5.00 [+2.32, +7.59] | -2.99 [-5.10, -0.85] | +4.92 [+2.38, +7.41] | +7.99 [+5.34, +10.58] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 287 | -0.70 [-4.53, +3.14] | -3.14 [-6.97, +0.70] | +3.14 [-0.35, +6.62] | -1.05 [-4.53, +2.44] | +2.44 [-2.79, +7.67] | +4.18 [-1.05, +9.41] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +0.25 [-2.11, +2.47] | -2.57 [-4.44, -0.72] | +3.93 [+1.74, +6.04] | -1.69 [-3.54, +0.15] | +2.82 [+0.59, +5.02] | +5.62 [+3.30, +7.86] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +1.52 [-2.28, +5.06] | -2.78 [-6.08, +0.51] | +4.30 [+1.01, +7.59] | -1.52 [-4.56, +1.52] | +4.30 [-0.25, +9.11] | +5.82 [+1.01, +10.63] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 164 | +0.71 [-2.95, +4.16] | -4.62 [-7.29, -2.11] | +5.22 [+2.31, +8.11] | -2.98 [-5.36, -0.67] | +5.33 [+2.55, +7.97] | +8.20 [+5.48, +10.83] |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 164 | -1.83 [-6.11, +2.44] | -2.44 [-6.71, +1.83] | +2.44 [-1.22, +6.10] | -0.61 [-4.27, +3.05] | +0.61 [-4.88, +6.71] | +3.05 [-2.44, +9.15] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | drop | 237 | +2.83 [+0.31, +5.33] | +2.83 [+0.31, +5.33] | +0.00 | includes zero |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma Outcome-GRPO | flip | 237 | +2.53 [-1.69, +6.75] | +2.53 [-1.69, +6.75] | +0.00 | includes zero |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | drop | 239 | +0.18 [-3.29, +3.59] | +0.18 [-3.29, +3.59] | +0.00 | includes zero |
| MedGemma CausalDDx-v2-obs-045-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | flip | 239 | -15.48 [-20.92, -10.04] | -15.48 [-20.92, -10.04] | +0.00 | below zero |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | drop | 250 | +3.30 [+1.07, +5.63] | +3.30 [+1.07, +5.63] | +0.00 | includes zero |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma Outcome-GRPO | flip | 250 | +3.20 [-0.40, +6.80] | +3.20 [-0.40, +6.80] | +0.00 | includes zero |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | drop | 255 | +0.64 [-2.58, +3.86] | +0.64 [-2.58, +3.86] | +0.00 | includes zero |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | flip | 255 | -14.12 [-19.22, -9.40] | -14.12 [-19.22, -9.40] | +0.00 | below zero |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | drop | 283 | +4.14 [+1.50, +6.74] | +4.21 [+1.57, +6.81] | +0.07 | above zero |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen Outcome-GRPO | flip | 283 | +5.30 [+0.71, +9.89] | +5.65 [+1.06, +10.25] | +0.35 | includes zero |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | drop | 280 | +7.64 [+4.98, +10.37] | +7.58 [+4.89, +10.30] | -0.07 | above zero |
| Qwen CausalDDx-v2-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | flip | 280 | +7.14 [+2.50, +12.14] | +7.14 [+2.50, +12.14] | +0.00 | above zero |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | drop | 288 | +0.36 [-2.75, +3.42] | +0.44 [-2.65, +3.51] | +0.07 | includes zero |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen Outcome-GRPO | flip | 288 | +0.00 [-5.21, +5.21] | +0.35 [-4.86, +5.56] | +0.35 | includes zero |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | drop | 287 | +3.67 [+0.77, +6.60] | +3.62 [+0.68, +6.56] | -0.05 | above zero |
| Qwen CausalDDx-v2-direct-030-s2027 | Qwen CausalDDx-GRPO-only (ontology) | flip | 287 | +0.35 [-4.88, +5.57] | +0.35 [-4.88, +5.92] | +0.00 | includes zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-v2-direct-045-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen CausalDDx-v2-direct-030-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen Outcome-GRPO | 395 | 1185 | 9 | 8 | 0 | 0.6245403289794922 |
| Qwen CausalDDx-GRPO-only (ontology) | 395 | 1185 | 5 | 8 | 0 | 0.49996376037597656 |
| MedGemma CausalDDx-v2-obs-045-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome-GRPO | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen Direct 0.045 | 0.045 / 0.00 | 3 | 0 | 7 | 286 | 1.3355 | 258 | 927 | 0.6532 | 2.3468 |
| Qwen CausalDDx-v2-direct-045-s2027 | 0.045 / 0.00 | 3 | 0 | 11 | 303 | 1.3156 | 240 | 945 | 0.6076 | 2.3924 |
| Qwen CausalDDx-v2-direct-030-s2027 | 0.030 / 0.00 | 3 | 0 | 10 | 201 | 2.2530 | 252 | 933 | 0.6380 | 2.3620 |
| MedGemma CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 3 | 0 | 6 | 279 | 1.3577 | 188 | 997 | 0.4759 | 2.5241 |
| MedGemma CausalDDx-v2-obs-045-s2027 | 0.045 / 0.00 | 3 | 0 | 3 | 366 | 0.4371 | 107 | 1078 | 0.2709 | 2.7291 |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 0.025 / 0.00 | 3 | 0 | 6 | 249 | 1.6441 | 167 | 1018 | 0.4228 | 2.5772 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 190/664 (28.61%) | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen Direct 0.045 | 0.045 / 0.00 | 190/773 (24.58%) | 1185 | 80.00 [77.64, 82.19] | 70.93 [65.27, 76.28] | 82.52 [80.11, 84.97] | 35.95 [31.14, 40.51] |
| Qwen CausalDDx-v2-direct-045-s2027 | 0.045 / 0.00 | 190/839 (22.65%) | 1185 | 80.08 [77.81, 82.28] | 74.17 [68.75, 79.38] | 81.59 [79.11, 84.04] | 17.47 [13.92, 21.01] |
| Qwen CausalDDx-v2-direct-030-s2027 | 0.030 / 0.00 | 190/810 (23.46%) | 1185 | 79.07 [76.71, 81.35] | 76.19 [70.90, 81.25] | 79.85 [77.30, 82.42] | 16.20 [12.66, 20.00] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 271/958 (28.29%) | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 271/1052 (25.76%) | 1185 | 82.87 [80.68, 84.98] | 59.04 [52.17, 65.97] | 87.36 [85.21, 89.46] | 23.29 [19.24, 27.59] |
| MedGemma CausalDDx-v2-obs-045-s2027 | 0.045 / 0.00 | 265/1195 (22.18%) | 1185 | 84.89 [82.95, 86.75] | 62.62 [53.33, 71.58] | 87.11 [85.23, 88.98] | 18.99 [15.44, 22.78] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 0.025 / 0.00 | 262/1029 (25.46%) | 1185 | 85.57 [83.54, 87.51] | 67.07 [59.43, 74.39] | 88.61 [86.62, 90.54] | 0.25 [0.00, 0.76] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. The calibration recipe is frozen within each backbone.

### Decoder and source comparisons with both controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-v2-direct-045-s2027 | 0.045 / 0.00 | Qwen Outcome-GRPO | 283 | +3.55 [+1.27, +5.88] | +0.66 [-1.46, +2.74] | +4.24 [-0.18, +8.66] | +1.41 [-1.24, +3.89] |
| Qwen CausalDDx-v2-direct-045-s2027 | 0.045 / 0.00 | Qwen CausalDDx-GRPO-only (ontology) | 280 | +8.37 [+6.05, +10.70] | -0.79 [-2.34, +0.79] | +7.32 [+2.86, +11.79] | -0.18 [-1.96, +1.79] |
| Qwen CausalDDx-v2-direct-030-s2027 | 0.030 / 0.00 | Qwen Outcome-GRPO | 288 | +1.42 [-1.19, +3.96] | -0.98 [-3.17, +1.12] | +0.87 [-3.82, +5.56] | -0.52 [-3.12, +1.91] |
| Qwen CausalDDx-v2-direct-030-s2027 | 0.030 / 0.00 | Qwen CausalDDx-GRPO-only (ontology) | 287 | +6.45 [+4.11, +8.74] | -2.84 [-4.64, -1.08] | +3.31 [-1.74, +8.19] | -2.96 [-5.05, -0.87] |
| MedGemma CausalDDx-v2-obs-045-s2027 | 0.045 / 0.00 | MedGemma Outcome-GRPO | 237 | +0.70 [-1.58, +3.01] | +2.13 [+0.10, +4.14] | -2.53 [-5.91, +0.63] | +5.06 [+1.90, +8.23] |
| MedGemma CausalDDx-v2-obs-045-s2027 | 0.045 / 0.00 | MedGemma CausalDDx-GRPO-only (ontology) | 239 | +0.53 [-2.69, +3.76] | -0.35 [-1.43, +0.69] | -15.90 [-21.13, -10.88] | +0.42 [-1.26, +2.09] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 0.025 / 0.00 | MedGemma Outcome-GRPO | 250 | +0.91 [-1.08, +2.95] | +2.39 [+0.52, +4.31] | -1.80 [-4.60, +1.00] | +5.00 [+2.00, +8.00] |
| MedGemma CausalDDx-v2-hybrid-025-s2027 | 0.025 / 0.00 | MedGemma CausalDDx-GRPO-only (ontology) | 255 | +0.39 [-2.75, +3.46] | +0.25 [-0.47, +1.01] | -14.51 [-19.41, -9.80] | +0.39 [-0.59, +1.57] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The historical control source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 192 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 7.633e-17. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. Each of the four v2 policies uses the same seed, 2027. These intervals quantify case variability conditional on training.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence 48984b171d8ca0357f14951e1849ba82e4fd310dd2c07f0bd00b7bf74fed7c6a. Independent calculation 0ae4dfb6f41a4265a68d230c53ce57064ef25d0296ecdf3f5f42b19281682d1b. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | 98f11772af8a123b50781783efcacacdf37379527ab6d4475d1ed4a109388086 |
| assignments.json | 6c6cf778d7322682e01fea37416b8905a4cae8c388ff5608e4ab4d068e5ea584 |
| design.json | 8a90cff622a5f2f123a2773ab2be12517a76e3a6e9db400f9d15c0aaee644620 |
| text.json | 67e4d7e6eddd1d8ef1cdcdcb559d5fdb6a64b6e11ebffe4e7985496e0ae5baa1 |
| grid.json | ce2f71aad9b21dbb4c9c898e4f0e7da9684d1c40b8714c2f1c0c9a9e829052e0 |
| visual.json | ebddde980cd599e8e497acceffc9099a7616a5ae9ada783ecea5015d1d9e5da2 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_v2_hybrid_g025 | c671274b1682788512d9d16a21c4915ccb630d7b4df7c4e8a2a00a0156724c44 | d7548b5533a6ddf4cbc50cdf62af055bf78c31be21e840393d6bbfb243eb2ed6 |
| mg4_v2_obs_g045 | d8b19924e368dcc111c20defc792efed5fb3268d12c699d8cba6eec0773b76e7 | 4d2c05a181341c19c70c94f96627d3a5968c28d000e7d25b1883371db41fa818 |
| q9_v2_direct_g030 | f1f4e6fc5ede8439997018f5db433d241e2dfe4a40a4cf6b7eb1a747cf975c4a | 00cba7af79ae2d9d9f5913852b6d922326c7b7d5a7bc3c717c838156ba302cbb |
| q9_v2_direct_g045 | 2b4bdd863e59991e224999d512d9d026d6504e0ebee554a79f34a6bd4b443d9c | 7daebe82c8736d1cdee1c17916be0b646ae9eb3313706ba32948ef646ae853df |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_ont_v2 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_v2_hybrid_g025 | 29359ae8c0073130ba979432a885cb9f32daafe4e0ed0916ca102af55f6ed277 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_v2_obs_g045 | d96361b922c9f3cb2efbd170b131d36335714e74aeaa9a8b8a2f25320bde3882 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_ont_v2 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_v2_direct_g030 | 7c7a4c67fea079ba4dd77e3a8dbac6fdad9060e2e50ee8e7845799e7dc4721de | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_v2_direct_g045 | 23133767503695232c4176520f36f01c71128b80d62fb5745f557b308a29d75f | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | a2a2e48bd8185db4972bbae34244d553b172ff46919dab6d2c19e1b5640817a3 |
| replay_effects | 2975bfb59bcfcdf59138c19c2a9b628a3a6c9f2b10e7c65073b01cbe51cb4ec7 |
| signed_effects | 600f2173237b75dda2c81ba8fa00f614749b18e042d6a6f3e0141e1524c78f2f |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | common_correct | All | 237 | 0.70 [-1.58, 3.01] | 2.13 [0.10, 4.14] | 2.83 [0.31, 5.33] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | common_correct | Absent injection | 204 | 1.48 [-1.00, 3.98] | 3.08 [0.86, 5.33] | 4.56 [1.86, 7.28] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | common_correct | Present erasure | 2 | -36.42 [-45.74, -27.09] | 0.15 [-0.70, 1.01] | -36.26 [-46.45, -26.08] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | common_correct | Mixed | 31 | -2.04 [-5.23, 1.23] | -3.95 [-8.75, 0.29] | -5.99 [-11.09, -1.02] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.98 [-0.76, 2.75] | 0.69 [-0.72, 2.07] | 1.67 [-0.39, 3.73] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 328 | 1.72 [-0.25, 3.69] | 1.41 [-0.16, 3.00] | 3.13 [0.91, 5.36] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 2 | -36.42 [-45.74, -27.09] | 0.15 [-0.70, 1.01] | -36.26 [-46.45, -26.08] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | all_eligible | Mixed | 65 | -1.60 [-4.22, 0.91] | -2.89 [-5.88, -0.24] | -4.49 [-9.14, -0.27] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | concordant | All | 130 | 2.04 [-0.85, 4.99] | 2.89 [-0.07, 6.00] | 4.93 [1.70, 8.31] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | concordant | Absent injection | 130 | 2.04 [-0.85, 4.99] | 2.89 [-0.07, 6.00] | 4.93 [1.70, 8.31] |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_v2_obs_g045 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | common_correct | All | 239 | 0.53 [-2.69, 3.76] | -0.35 [-1.43, 0.69] | 0.18 [-3.29, 3.59] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | common_correct | Absent injection | 234 | 0.85 [-2.46, 4.20] | -0.36 [-1.45, 0.71] | 0.50 [-3.10, 4.07] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | common_correct | Present erasure | 2 | -36.31 [-46.45, -26.17] | 0.00 [0.00, 0.00] | -36.31 [-46.45, -26.17] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | common_correct | Mixed | 3 | -0.30 [-0.59, -0.01] | 0.07 [-0.01, 0.16] | -0.23 [-0.43, -0.02] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 1.88 [-0.51, 4.30] | -0.43 [-1.21, 0.29] | 1.45 [-1.14, 4.01] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 388 | 2.11 [-0.28, 4.55] | -0.44 [-1.24, 0.32] | 1.66 [-0.90, 4.34] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 2 | -36.31 [-46.45, -26.17] | 0.00 [0.00, 0.00] | -36.31 [-46.45, -26.17] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | all_eligible | Mixed | 5 | -0.18 [-0.54, -0.00] | 0.05 [-0.01, 0.14] | -0.14 [-0.39, -0.00] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | concordant | All | 168 | 0.78 [-3.31, 4.86] | -0.23 [-1.53, 1.00] | 0.55 [-3.99, 4.99] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | concordant | Absent injection | 167 | 0.94 [-3.11, 5.10] | -0.23 [-1.54, 1.03] | 0.71 [-3.82, 5.23] |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -26.17 | 0.00 | -26.17 |
| mg4_v2_obs_g045 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | common_correct | All | 250 | 0.91 [-1.08, 2.95] | 2.39 [0.52, 4.31] | 3.30 [1.07, 5.63] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | common_correct | Absent injection | 204 | 1.36 [-1.11, 3.74] | 3.19 [0.93, 5.47] | 4.56 [1.83, 7.35] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | common_correct | Present erasure | 7 | -0.47 [-0.81, -0.26] | -0.14 [-0.35, 0.20] | -0.61 [-0.68, -0.55] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | -1.21 [-3.46, 0.81] | -1.36 [-3.88, 0.98] | -2.58 [-5.78, 0.75] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 1.14 [-0.60, 2.89] | 1.00 [-0.39, 2.34] | 2.14 [0.19, 4.11] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 323 | 1.70 [-0.37, 3.74] | 1.52 [-0.06, 3.11] | 3.23 [0.99, 5.47] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 7 | -0.47 [-0.81, -0.26] | -0.14 [-0.35, 0.20] | -0.61 [-0.68, -0.55] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | all_eligible | Mixed | 65 | -1.50 [-3.30, 0.09] | -1.49 [-3.58, 0.44] | -2.99 [-6.32, -0.00] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | concordant | All | 127 | 2.12 [-0.71, 5.10] | 3.13 [-0.03, 6.30] | 5.25 [2.10, 8.53] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | concordant | Absent injection | 127 | 2.12 [-0.71, 5.10] | 3.13 [-0.03, 6.30] | 5.25 [2.10, 8.53] |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_v2_hybrid_g025 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | common_correct | All | 255 | 0.39 [-2.75, 3.46] | 0.25 [-0.47, 1.01] | 0.64 [-2.58, 3.86] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | common_correct | Absent injection | 244 | 0.41 [-2.85, 3.66] | 0.27 [-0.49, 1.07] | 0.68 [-2.69, 4.04] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | 0.01 [-0.02, 0.06] | -0.00 [-0.00, -0.00] | 0.01 [-0.02, 0.06] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | common_correct | Mixed | 6 | -0.12 [-0.35, -0.00] | -0.13 [-0.35, -0.00] | -0.25 [-0.70, -0.01] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 1.85 [-0.53, 4.26] | 0.06 [-0.59, 0.69] | 1.91 [-0.57, 4.38] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 381 | 1.92 [-0.61, 4.40] | 0.07 [-0.60, 0.72] | 1.99 [-0.63, 4.59] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 5 | 0.01 [-0.02, 0.06] | -0.00 [-0.00, -0.00] | 0.01 [-0.02, 0.06] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | all_eligible | Mixed | 9 | -0.08 [-0.24, -0.00] | -0.08 [-0.23, 0.00] | -0.16 [-0.47, -0.00] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | concordant | All | 173 | 0.43 [-3.75, 4.55] | 0.32 [-0.62, 1.36] | 0.75 [-3.61, 5.10] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | concordant | Absent injection | 172 | 0.43 [-3.73, 4.58] | 0.33 [-0.65, 1.38] | 0.76 [-3.59, 5.11] |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| mg4_v2_hybrid_g025 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | common_correct | All | 283 | 3.55 [1.27, 5.88] | 0.66 [-1.46, 2.74] | 4.21 [1.57, 6.81] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | 4.88 [2.43, 7.42] | -2.05 [-4.85, 0.55] | 2.84 [0.21, 5.31] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | common_correct | Present erasure | 87 | 1.04 [-4.08, 6.13] | 7.20 [4.31, 10.35] | 8.23 [2.30, 14.03] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | common_correct | Mixed | 37 | 3.72 [-0.52, 8.19] | -3.11 [-11.20, 5.32] | 0.61 [-6.96, 9.10] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | all_eligible | All | 395 | 2.79 [0.74, 4.75] | 0.69 [-1.06, 2.42] | 3.48 [1.15, 5.78] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | all_eligible | Absent injection | 215 | 4.32 [1.90, 6.79] | -1.36 [-3.48, 0.63] | 2.96 [0.50, 5.49] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | all_eligible | Present erasure | 126 | 0.11 [-3.81, 4.11] | 4.45 [1.98, 7.05] | 4.56 [0.04, 9.20] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | all_eligible | Mixed | 54 | 2.95 [-0.48, 6.49] | 0.09 [-6.08, 6.51] | 3.04 [-2.96, 9.76] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | concordant | All | 141 | 4.07 [1.34, 6.85] | -0.14 [-3.02, 2.59] | 3.93 [1.25, 6.56] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | 3.36 [0.72, 6.06] | -1.46 [-4.87, 1.64] | 1.90 [-0.49, 4.01] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | concordant | Present erasure | 24 | 7.52 [0.87, 15.66] | 6.26 [1.18, 12.75] | 13.78 [4.32, 24.08] |
| q9_v2_direct_g045 | q9_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | common_correct | All | 280 | 8.37 [6.05, 10.70] | -0.79 [-2.34, 0.79] | 7.58 [4.89, 10.30] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | common_correct | Absent injection | 190 | 5.78 [3.48, 8.12] | -0.21 [-1.64, 1.16] | 5.57 [2.95, 8.14] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | common_correct | Present erasure | 66 | 15.86 [9.40, 22.28] | -1.56 [-5.40, 2.48] | 14.30 [6.89, 21.56] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | common_correct | Mixed | 24 | 8.26 [3.64, 13.07] | -3.29 [-11.51, 5.64] | 4.98 [-3.27, 13.58] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | all_eligible | All | 395 | 5.49 [3.30, 7.63] | -0.54 [-1.73, 0.67] | 4.96 [2.51, 7.37] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | all_eligible | Absent injection | 253 | 4.54 [2.23, 7.00] | -0.10 [-1.22, 1.01] | 4.44 [1.91, 7.04] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | all_eligible | Present erasure | 96 | 9.34 [4.10, 14.43] | -0.71 [-3.48, 2.20] | 8.63 [2.89, 14.45] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | all_eligible | Mixed | 46 | 2.73 [-0.76, 6.24] | -2.59 [-7.74, 2.93] | 0.14 [-5.94, 6.19] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | concordant | All | 155 | 7.82 [5.34, 10.43] | -1.54 [-3.33, 0.05] | 6.28 [3.31, 9.22] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | concordant | Absent injection | 132 | 4.23 [1.86, 6.75] | -0.44 [-2.37, 1.19] | 3.79 [0.87, 6.50] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | concordant | Present erasure | 23 | 28.43 [19.89, 37.35] | -7.84 [-13.26, -3.08] | 20.59 [10.94, 30.78] |
| q9_v2_direct_g045 | q9_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | common_correct | All | 288 | 1.42 [-1.19, 3.96] | -0.98 [-3.17, 1.12] | 0.44 [-2.65, 3.51] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | 3.81 [0.31, 7.18] | -3.65 [-6.52, -0.86] | 0.16 [-4.07, 4.05] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | common_correct | Present erasure | 81 | -3.21 [-7.71, 1.47] | 3.67 [1.54, 6.15] | 0.46 [-4.37, 5.42] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | common_correct | Mixed | 48 | 1.31 [-4.26, 6.67] | 0.01 [-7.85, 7.65] | 1.32 [-7.44, 9.47] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | all_eligible | All | 395 | 1.19 [-0.96, 3.25] | -0.74 [-2.50, 1.01] | 0.46 [-2.13, 3.02] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | all_eligible | Absent injection | 216 | 3.08 [0.18, 5.84] | -2.66 [-4.87, -0.60] | 0.42 [-2.92, 3.73] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | all_eligible | Present erasure | 115 | -2.97 [-6.55, 0.57] | 1.32 [-0.99, 3.58] | -1.65 [-5.61, 2.21] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | all_eligible | Mixed | 64 | 2.31 [-2.56, 6.97] | 2.07 [-4.24, 8.45] | 4.38 [-3.06, 11.65] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | concordant | All | 142 | 2.54 [-0.76, 5.56] | -3.03 [-6.05, -0.12] | -0.48 [-4.38, 3.11] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | 2.58 [-1.16, 6.04] | -4.41 [-8.17, -0.99] | -1.83 [-6.48, 2.29] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | concordant | Present erasure | 24 | 2.58 [-2.96, 8.89] | 3.09 [0.70, 6.72] | 5.68 [0.11, 11.75] |
| q9_v2_direct_g030 | q9_outcome_acl_v2 | concordant | Mixed | 1 | -2.77 | 11.49 | 8.72 |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | common_correct | All | 287 | 6.45 [4.11, 8.74] | -2.84 [-4.64, -1.08] | 3.62 [0.68, 6.56] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | common_correct | Absent injection | 200 | 6.74 [4.03, 9.41] | -3.03 [-5.15, -1.21] | 3.72 [0.06, 7.11] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | common_correct | Present erasure | 74 | 5.31 [0.84, 9.79] | -1.63 [-4.51, 1.62] | 3.68 [-1.58, 9.06] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | common_correct | Mixed | 13 | 8.56 [1.22, 16.69] | -6.85 [-21.27, 7.96] | 1.72 [-14.26, 18.48] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | all_eligible | All | 395 | 4.22 [2.11, 6.28] | -2.28 [-3.65, -0.94] | 1.94 [-0.56, 4.42] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | all_eligible | Absent injection | 268 | 5.09 [2.57, 7.47] | -2.26 [-3.88, -0.82] | 2.82 [-0.25, 5.66] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | all_eligible | Present erasure | 99 | 2.83 [-1.07, 6.69] | -1.22 [-3.52, 1.36] | 1.61 [-2.83, 6.14] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | all_eligible | Mixed | 28 | 0.84 [-4.34, 6.35] | -6.24 [-14.21, 2.20] | -5.40 [-15.15, 5.47] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | concordant | All | 164 | 6.76 [4.19, 9.21] | -3.08 [-5.33, -1.18] | 3.69 [0.20, 6.90] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | concordant | Absent injection | 139 | 5.64 [2.68, 8.41] | -3.19 [-5.86, -1.00] | 2.44 [-1.58, 6.15] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | concordant | Present erasure | 24 | 13.52 [9.18, 18.97] | -2.44 [-4.75, -0.52] | 11.09 [6.67, 16.77] |
| q9_v2_direct_g030 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 1.06 | -2.24 | -1.18 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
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
| mg4_v2_hybrid_g025 | all_text | All | 395 | 0.25 [0.00, 0.76] |
| mg4_v2_hybrid_g025 | all_text | Absent | 383 | 0.00 [0.00, 0.00] |
| mg4_v2_hybrid_g025 | all_text | Present | 12 | 8.33 [0.00, 25.00] |
| mg4_v2_hybrid_g025 | all_text | Unassigned | 0 | — |
| mg4_v2_hybrid_g025 | correct_text | All | 267 | 0.37 [0.00, 1.12] |
| mg4_v2_hybrid_g025 | correct_text | Absent | 255 | 0.00 [0.00, 0.00] |
| mg4_v2_hybrid_g025 | correct_text | Present | 12 | 8.33 [0.00, 25.00] |
| mg4_v2_hybrid_g025 | correct_text | Unassigned | 0 | — |
| mg4_v2_obs_g045 | all_text | All | 395 | 18.99 [15.44, 22.78] |
| mg4_v2_obs_g045 | all_text | Absent | 393 | 18.58 [15.01, 22.14] |
| mg4_v2_obs_g045 | all_text | Present | 2 | 100.00 [100.00, 100.00] |
| mg4_v2_obs_g045 | all_text | Unassigned | 0 | — |
| mg4_v2_obs_g045 | correct_text | All | 259 | 11.58 [7.72, 15.44] |
| mg4_v2_obs_g045 | correct_text | Absent | 257 | 10.89 [7.39, 14.79] |
| mg4_v2_obs_g045 | correct_text | Present | 2 | 100.00 [100.00, 100.00] |
| mg4_v2_obs_g045 | correct_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | all_text | All | 395 | 17.97 [14.43, 21.77] |
| q9_outcome_acl_v2 | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| q9_outcome_acl_v2 | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| q9_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| q9_outcome_acl_v2 | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| q9_outcome_acl_v2 | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| q9_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | all_text | All | 395 | 49.87 [45.32, 54.68] |
| q9_sonly_ont_v2 | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| q9_sonly_ont_v2 | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| q9_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| q9_sonly_ont_v2 | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| q9_sonly_ont_v2 | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| q9_sonly_ont_v2 | correct_text | Unassigned | 0 | — |
| q9_v2_direct_g030 | all_text | All | 395 | 16.20 [12.66, 20.00] |
| q9_v2_direct_g030 | all_text | Absent | 278 | 17.27 [12.95, 21.58] |
| q9_v2_direct_g030 | all_text | Present | 117 | 13.68 [7.69, 19.68] |
| q9_v2_direct_g030 | all_text | Unassigned | 0 | — |
| q9_v2_direct_g030 | correct_text | All | 298 | 11.07 [7.72, 14.77] |
| q9_v2_direct_g030 | correct_text | Absent | 211 | 9.95 [6.16, 14.22] |
| q9_v2_direct_g030 | correct_text | Present | 87 | 13.79 [6.90, 21.84] |
| q9_v2_direct_g030 | correct_text | Unassigned | 0 | — |
| q9_v2_direct_g045 | all_text | All | 395 | 17.47 [13.92, 21.01] |
| q9_v2_direct_g045 | all_text | Absent | 266 | 18.05 [13.91, 22.56] |
| q9_v2_direct_g045 | all_text | Present | 129 | 16.28 [10.08, 22.48] |
| q9_v2_direct_g045 | all_text | Unassigned | 0 | — |
| q9_v2_direct_g045 | correct_text | All | 292 | 10.62 [7.19, 14.38] |
| q9_v2_direct_g045 | correct_text | Absent | 202 | 9.90 [5.94, 14.36] |
| q9_v2_direct_g045 | correct_text | Present | 90 | 12.22 [5.56, 18.89] |
| q9_v2_direct_g045 | correct_text | Unassigned | 0 | — |

## Audit seven GPU timelines through clinical inference · 2026-12-24T06:40:40Z

Across seven GPUs from 2026-12-23T09:39:51.000Z through the end of clinical inference at 2026-12-24T06:03:36.122Z, the wall-time weighted utilization was 66.76%. The four completed training windows averaged 68.99%. The stopped arm, keepalive periods and time outside the identified jobs are separate. The overall figure includes all of them.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 16.0337 | 68.986 | 100.000 | 24.760 | 77.4272 |
| Clinical | 1.7232 | 53.194 | 100.000 | 37.879 | 6.4164 |
| Stopped | 2.3575 | 64.983 | 100.000 | 26.829 | 10.7240 |
| Keepalive | 0.1725 | 60.950 | 100.000 | 6.204 | 0.7361 |
| Other | 0.1090 | 0.706 | 100.000 | 98.835 | 0.0054 |
| All | 20.3959 | 66.757 | 100.000 | 26.347 | 95.3091 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 2 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 20c7f54dcbcccd76b4a582f8b7d09206a4cfefe30806007961000479ccca3f7c. Raw one-second input 507eb8e11ee4397ee4a65efa83b0b5e8b1950dd41b009563ea8bbec831da3d03. Raw ten-second input d50d3c101527149479bbf26fc6783f0cd4a988f3c078c390b1158a44c2bb147e. Keepalive log 007c92f3298c4547c3a53c45c5f32bf623d895461f3137f075495c6c4a765fe2.

## Lock the 16 signature policies and 96 historical panel sources · 2026-12-24T06:40:58Z

Design c443d5c1269edb4eda148af1cdc3e914398d60426a71cff67969b111d36b4d3f fixes all 16 policies, both signature suites and eight logical shards per source. The worker pool is bounded by the seven visible devices. Follow-up releases added the training coverage and probability audits, an isolated development comparison and their tests. All registered signature workers, scoring programs, analysis programs and sampling code retain their original hashes.

Revision 6aa8f7b adds only the train-only matched prefix control, its worker, statistics and tests. The registered signature code is unchanged.

Revision 52b89c3 adds a separate MedGemma arithmetic replay, its paired analysis, independent verifier and tests. The replay requires the primary C1 and C2 seal. It preserves the locked primary calculations.

Revision 8f54c73 adds a training-only stability audit and its tests following a sampled KL spike. It reads the saved responses and step receipts with the original parsing and scoring code. It has no role in sampling or evaluating the clinical suites.

Revision 84e6f89 adds an independent check of training gradient clipping against all four AdamW partitions and tests. It leaves the original signed code unchanged.

FEEDBACK/031 replaced the interrupted MedGemma 0.075 policy with the hybrid 0.025 arm and changed the three remaining training recipes. Revision cebc560 implements those policies. Revision dc6a7ac verifies their provenance and binds the two training designs to their respective checkpoints. The sampling frame, evaluation prompts, outcome reconstruction, bootstrap, independent analysis, and FP32 replay logic retain their original hashes. The roster and training validation code changed. All revised measurements use the replacement arm. The released code is dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. The input commitment for SkinCon was reproduced from the sampling frame and matched byte for byte.

A training-only preflight compared standalone zero-shot decoding with an engine that supports adapters, switched between frozen language adapters, and repeated SFT. The independent teacher-forced pass used the same complete answer paths as the cached decoder. Gaps record BF16 numerical differences before any normalization of the log scores and absolute differences after finite-option normalization.

| Backbone | Zero answers matching standalone | SFT repeats | Probability requests | Edited pairs | Max absolute logp gap | Max probability gap | Repeated score blocks |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma | 18/24 | 24/24 | 64 | 24 | 1.20488 | 0.0718278 | 2/2 |
| Qwen | 16/24 | 24/24 | 48 | 16 | 0.0981051 | 0.0240441 | 2/2 |

Training preflight SHA-256 cfdae253fb1a43e9485fdc634ba8dc00c7e5b620a70b861e6b2d38c08d5367ae. The quantities above are implementation checks. The signature evaluation will retain 85,952 leading first answers and 64,816 diagnostic rows including cases without observations. The DDI V–VI panel shares the DDI forward pass. No case is selected using a model score.

| Policy | Checkpoint step | Adapter SHA-256 or base revision | Digest of all six archived prediction receipts |
| --- | ---: | ---: | ---: |
| MedGemma Zero-shot | 0 | 290cda5eeccbee130f987c4ad74a59ae6f196408 | 551cb699c6561051224bd2c362d666c27b264a7700a1f65bc29ae2c5966a48db |
| MedGemma SFT | 2643 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 7404bb5785f8b4ce913b04e8d10660448f1169998030c304288977bc4972f5cd |
| MedGemma Outcome-GRPO | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 6fc338dcd96d75409140dd8b3bba5655ff23b2557c24c7e373aecb3f4027b25a |
| MedGemma Occlusion | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 864226b20ce3d64dbc87c593f9c8abdef474aa3dd3af210d3703b4d6eb96b2c0 |
| MedGemma CausalDDx-GRPO-only | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | c851f8ba45402c44342383dc2e1e28b0ccbe864a8be58272ac610bfa8729b083 |
| MedGemma CausalDDx v1 | 600 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | c99bdf3a43b06108327cc94854ddfd32aaed7f2614e6cf57f2fd4a9afdc724ad |
| MedGemma CausalDDx v2 0.045 | 600 | 7672890c684aa1663277e6b29f55ef15651073ed7b3c664b339fb15cc4ffb24d | c2a9c4ccdc5709013c28cb7de8753a6ed3ab825b95c64e626a05371857321ae1 |
| MedGemma CausalDDx v2 0.025 | 600 | 07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c | 61ec8226764f88300266f3fa2cd1485be8c255a2755c444aea4893b3e60590ee |
| Qwen Zero-shot | 0 | c202236235762e1c871ad0ccb60c8ee5ba337b9a | f5ece9fb3e03078944f999a5175a6818186d9886328225903785ff9a98aa1f46 |
| Qwen SFT | 2643 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 1a40ef1d9fe5715ca3fd74b25acd6662c016cd26f1f66447122af2c10a9aa7a9 |
| Qwen Outcome-GRPO | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 136d1a8f87e6fe28e707ebbde5e6d8144181031fff7c4978d7a71418d92ba3fc |
| Qwen Occlusion | 600 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 085c0b304f3c69c82d52c986c7a011a0b6527d51472c99e1711b206f1aa03fca |
| Qwen CausalDDx-GRPO-only | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 6102b5905459904ea46edc40611d2d37d4a7b21c39c4109aa8c10317a544bdd0 |
| Qwen CausalDDx v1 | 600 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 9abe58fcf3bad5730674271ef9baceb0c38567b377e5d44a282c20207101578b |
| Qwen CausalDDx v2 0.045 | 600 | aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23 | 8ae4d66dc355e777214438f5c9f97304cefbae9b3f78c9a2383623cedc95abfe |
| Qwen CausalDDx v2 0.030 | 600 | 5ff2746b9b550569364ecf5fc155f03366034e7b88378e0878a5d68d7a58f3a7 | f81d1e876a1878afadfb4eab251f8a593b90a6f23c902c96e034d8225bf4d541 |

## Finish the CPU rehearsal for the pending intact anchor · 2026-12-24T07:03:04Z

The seven GPU workers continue their TASK-025 signature suites. The CPU rehearsal of the pending TASK-026 queue finished in an isolated worktree. All 2,113 ACL tests passed. Each additional cohort passed 2,112 with one expected skip. No previously tracked test changed. The four policies remain unstarted. Main still points to the signed TASK-025 release. The candidate revision 545497f5538790083c0a3280de158fe88d44b2bb is local until TASK-025 closes.

Three passes on the 56,351 training rows produced identical receipts. The objective and all three scalar log-probability derivatives agreed with automatic differentiation on 4,106 probes, including cap boundaries. These results validate implementation only. They do not determine the gradient through actual model parameters or the benefit of a clinical policy.

In a separate four-rank CPU replay, saved training queues supplied 4,096 response occurrences. The same step-200 queue was exercised at simulated updates 250 and 251. This preserved the actual frozen reader outputs, tokenization and answer assignment. A scalar model and fixed visual features checked derivative scaling, variable rank loads, padding and passage through the independent receipt verifier. Derm1M had zero eligible pairs throughout. These counts come from historical training prompts and do not predict future eligibility.

| Pending policy | At 4 | At 250 | At 251 | At 401 | Obs | Direct | Padding passes | Maximum derivative error |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 0 | 0 | 103 | 109 | 45 | 167 | 17 | 6.39e-10 |
| mg4_anchor_hybrid_g040 | 0 | 0 | 103 | 109 | 45 | 167 | 17 | 1.28e-09 |
| q9_anchor_direct_g045 | 0 | 0 | 118 | 113 | 0 | 231 | 14 | 1.46e-09 |
| q9_anchor_hybrid_g045 | 0 | 0 | 118 | 113 | 56 | 175 | 15 | 1.46e-09 |

The integration proof reproduced byte for byte. The registration rehearsal verified 14 clinical contrasts including the original MedGemma CausalDDx-GRPO-only variant, separate from the ontology variant. The fixed archive supports 13 prior policies. No new clinical metrics were published. CPU digest 50f1c32856c449285c79f049631204487f27558ce44a1b8b205c602d1118d87e. Distributed probe digest 479d1877c43c10c9149461b28273db0e6ce74ba083a7484e4009549652a2172f.

## Resume C1 after validating the vLLM adapter registry · 2026-12-24T07:13:51Z

C1 resumed with the original adapter identity check and the same signed code. The first attempt failed at that check on all 16 logical workers before any C1 answer was committed. C2 had already completed all 64,816 measurements. Its 384 answer files and 384 headers matched the hashes saved before restart. The guarded pool checks them again and skips completed batches. No reference labels were joined.

vLLM 0.17.1 serializes its adapter ID set as a list across the utility channel. Two CPU replays with the installed encoder and decoder reproduced the same type change for all five inventories, including the empty inventory. Set membership was unchanged. Direct equality with a set failed in all five cases. The in-process path returned the native set. The restart sets VLLM_ENABLE_V1_MULTIPROCESSING=0 only for the signature pool. Each shard still owns one GPU. The prompt, decoding, seed, precision, batch size, adapter identity and expected registry remain fixed. No answer was selected among multiple attempts. The first guarded attempt and its elapsed time remain in the audit.

The retry has persisted new C1 batches through the original identity check. Final counts and endpoint estimates await joint sealing and independent verification. Worker revision dc6a7ac27ee94560ceebb93e9e1fdfe31fa687ad. Failed guard SHA-256 5141502d18b6e86407157c7543f253914fc896253546c945973d722a648faa7c. Transport replay SHA-256 b8089bacf4f61786c8578354b067f89b9d96bcf47d40113a18d3aafb1959b283. C2 content manifest SHA-256 19e496539770bce1b4fb4086763d28d43017e8f2527d273c1f7ba64b1e12a6cb.

The pending TASK-026 candidate now validates one exact collection of unique positive adapter IDs across local sets and serialized lists. Empty inventories, unexpected IDs, malformed types and duplicates are covered by 26 additional tests. Only the new study uses this branch. The prior study and all training programs are unchanged. All 2,139 tests passed on the ACL cohort. Each other cohort passed 2,138 with the expected skip. CPU registration and all four launch commands were checked again. Candidate 65ed4c6b59e598ae800835539afefd6c4b13d430 remains local until TASK-025 closes.

If four GPUs are released during the last C1 shards, repeat the original training-only decoding preflight using the in-process setting. Compare exact full-response digests with the preflight conducted before inference. There are 24 training prompts per backbone and five passes per prompt, consisting of standalone, adapter-enabled base, supervised, outcome and repeated supervised decoding. Report all 240 comparisons regardless of agreement. This check cannot select a policy, replace an answer, or alter generation settings. Original fixture SHA-256 7267689484fc4faf4df29bf0f95bf8a1a90b6c80e44ca9793c5f13994e565da6. Launch script SHA-256 2ea92aab82618ac272d6f868bc3b5902c9128de827b08f37ba7ffc1fbb7745e7.

## Audit seven GPU timelines through the first signature pass · 2026-12-24T07:14:16Z

Across seven GPUs from 2026-12-23T09:39:51.000Z through the end of the first signature pass at 2026-12-24T07:09:33.445Z, the wall-time weighted utilization was 66.01%. The four completed training windows averaged 68.99%. The stopped arm, keepalive periods and time outside the identified jobs are separate. The overall figure includes all of them.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 16.0337 | 68.986 | 100.000 | 24.760 | 77.4272 |
| Clinical | 1.7232 | 53.194 | 100.000 | 37.879 | 6.4164 |
| Stopped | 2.3575 | 64.983 | 100.000 | 26.829 | 10.7240 |
| Interventions | 0.4559 | 43.673 | 100.000 | 43.394 | 1.3938 |
| First signature pass | 0.4703 | 62.700 | 100.000 | 20.295 | 2.0642 |
| Keepalive | 0.3008 | 61.650 | 100.000 | 5.592 | 1.2981 |
| Other | 0.1537 | 0.555 | 100.000 | 99.089 | 0.0060 |
| All | 21.4951 | 66.015 | 100.000 | 26.600 | 99.3297 |

The first signature pass covers C2 completion and the 16 C1 registration failures. The restart window, when listed, includes C2 validation and resumed C1 decoding. Both the failed work and any gap between attempts remain in the total. Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 2 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 d1235bbaa0587aadb2c203c4b5f8a213e5bed24f3da976f3c9277ae83caf0000. Raw one-second input f3cd083541df292ab85b48114d23af18611f1e6ce6c019d00d7d081e1cb1e832. Raw ten-second input 819f99753eb6b30343f10513433b7146c16cbc6686dbc06d345d56cef035db63. Keepalive log e36b7c5fa887b01a0b460262a4e2d7b1c0ece8cb282b489406e70c0551110704.

## Verify the first seven Qwen C1 workers and the pending warmup audit · 2026-12-24T07:26:25Z

The first seven Qwen workers finished all eight C1 policies and exited successfully. The 168 completed files contain 37,696 first answers. Each file agrees with its worker digest and line count. The eighth logical Qwen shard and MedGemma share the remaining pool. All 384 C2 data files and headers still agree with the first attempt. Reference joins remain closed until the joint seal.

The pending TASK-026 branch passed 2,150 tests for the ACL cohort and 2,149 for each additional cohort, with the expected single skip outside the ACL cohort. Only a training diagnostic and its tests changed since the registration check. The four launch commands were verified again. All four policies remain unstarted.

To check the common warmup, we will compare the two policies within each family at steps 3, 200, 250, 251, 400 and 600. The comparison uses effective LoRA weight matrices relative to their common supervised initialization. It also counts identical pending training samples by draw position and truncation flag at the five intermediate snapshots. Queues saved at steps 250 and 251 come from steps 249 and 250. Neither can reflect an update with binding enabled. This audit cannot change the preset schedule or choose a model.

Two rehearsals using archived training snapshots agreed across 238 MedGemma and 128 Qwen projections. Separate synthetic tests verified 24 snapshots, including refusal of an altered snapshot, and 20 pending queues. The candidate revision 459f3393571630aebbd07b0e886caa04105ada86 remains local. Training rehearsal SHA-256 99112cf4edb2dc8a6bd2ab0da3b6413b1c047b9a4dfa718f3c3fe28100851a0c. First seven Qwen workers' manifest SHA-256 c644d1d2589e41a844e9b97891fd3f6f6af3e9f34325bd0e67bd9129a14f7bb6.

## Compare training responses across the two vLLM execution modes · 2026-12-24T07:44:50Z

In the planned training-only replay, 199 of 240 full-response SHA-256 comparisons agreed between the original vLLM process configuration and the in-process configuration. Four released GPUs ran the same preflight source on the same training images as before. The comparison includes every prompt, including repeated supervised decoding, without pooling decisions across prompts.

| Backbone | Standalone /24 | Adapter-enabled base /24 | SFT /24 | Outcome-GRPO /24 | SFT repeat /24 | Matched /120 | SFT repeat within original /24 | SFT repeat within restart /24 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | 13 | 11 | 24 | 24 | 24 | 96 | 24 | 24 |
| Qwen3.5-9B | 17 | 14 | 24 | 24 | 24 | 103 | 24 | 24 |

The last two columns compare supervised decoding before and after swapping to the outcome adapter within one execution mode. The other columns compare the two modes with the same adapter state. The 24 prompts are eight from each training source, Derm7pt, IU-Xray and SkinCon. The five passes share prompts. This is a limited implementation check. The test suite uses different batches and prompts, so the comparison cannot certify identical outputs on held-out cases. No endpoint, weight, or recorded first answer changed. Source fixture SHA-256 7267689484fc4faf4df29bf0f95bf8a1a90b6c80e44ca9793c5f13994e565da6. Combined file manifest SHA-256 29ee70edc519630e40fa2bd7a35973b958a9b12df72da290de39505900e72b23.

The differences in the small replay occurred only without an active adapter. The four zero-shot blocks matched in 55 of 96 positions. With an active adapter 144 of 144 responses matched. Whole-response comparisons cannot establish whether the final labels changed. Different execution times and hardware assignments may also contribute.

We register a supplementary training-only diagnostic before the larger replay. Use the first distinct image tuples from Derm7pt training records in file order, cycling three prespecified finding prompts. Use the deployed C1 batch sizes of 128 for MedGemma and 192 for Qwen. Run both vLLM modes with adapter support through base, SFT, Outcome-GRPO and repeated SFT. Also run the in-process standalone base. Compare complete response digests, parsed labels including invalid outcomes, invalid counts and changes between two valid labels. Check repeated SFT within each mode and the two base configurations within the in-process setting. All outputs remain separate from the clinical analysis. This check is descriptive, has no reference join, and cannot replace answers or revise any endpoint. Plan SHA-256 493e484386d9fb48e8ea9fa38df15428e39a8578a508691c581a7df69c3623c2.

## Check full responses and parsed labels at both C1 batch sizes · 2026-12-24T07:50:47Z

With an active adapter at the C1 batch sizes, 954/960 complete responses and 954/960 parsed labels agreed. There were 6 switches between two valid labels. Without an active adapter in an adapter-enabled engine, 188/320 complete responses and 316/320 parsed labels agreed. There were 4 switches between two valid labels. The diagnostic used training images only. No clinical reference, accuracy estimate or policy selection entered this check.

| Model | Comparison | N | Exact text | Same label | Valid switches | Invalid left | Invalid right | Both invalid |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Base, IPC vs local | 128 | 43 | 127 | 1 | 0 | 0 | 0 |
| MedGemma-4B | SFT, IPC vs local | 128 | 128 | 128 | 0 | 0 | 0 | 0 |
| MedGemma-4B | Outcome-GRPO, IPC vs local | 128 | 128 | 128 | 0 | 0 | 0 | 0 |
| MedGemma-4B | SFT repeat, IPC vs local | 128 | 127 | 127 | 1 | 0 | 0 | 0 |
| MedGemma-4B | IPC, SFT vs repeated SFT | 128 | 127 | 127 | 1 | 0 | 0 | 0 |
| MedGemma-4B | Local, SFT vs repeated SFT | 128 | 128 | 128 | 0 | 0 | 0 | 0 |
| MedGemma-4B | Local, standalone vs adapter-enabled base | 128 | 128 | 128 | 0 | 0 | 0 | 0 |
| Qwen3.5-9B | Base, IPC vs local | 192 | 145 | 189 | 3 | 0 | 0 | 0 |
| Qwen3.5-9B | SFT, IPC vs local | 192 | 191 | 191 | 1 | 0 | 0 | 0 |
| Qwen3.5-9B | Outcome-GRPO, IPC vs local | 192 | 190 | 190 | 2 | 0 | 0 | 0 |
| Qwen3.5-9B | SFT repeat, IPC vs local | 192 | 190 | 190 | 2 | 0 | 0 | 0 |
| Qwen3.5-9B | IPC, SFT vs repeated SFT | 192 | 191 | 191 | 1 | 0 | 0 | 0 |
| Qwen3.5-9B | Local, SFT vs repeated SFT | 192 | 190 | 190 | 2 | 0 | 0 | 0 |
| Qwen3.5-9B | Local, standalone vs adapter-enabled base | 192 | 131 | 190 | 2 | 0 | 0 | 0 |

IPC denotes vLLM's utility channel across processes. Local denotes its in-process client. Equal labels include shared invalid outputs. Valid switches count present to absent and absent to present. Each row uses the same ordered images and prompts within a backbone. Repeated SFT follows a swap to Outcome-GRPO and back. Standalone refers to the same unadapted model with adapter support disabled. Only the first four rows per model enter the cross-mode totals.

The training sample uses the first 128 MedGemma and 192 Qwen distinct Derm7pt image tuples in training file order. The three finding questions rotate by position and are independent of the labels. Batches and passes share images, so these comparisons are dependent. Engine configuration, hardware assignments and execution schedules can all contribute to differences. This check cannot attribute a disagreement uniquely to transport or estimate its impact on clinical accuracy. Every sealed-suite first response is retained with the registered decoder. Counter totals and separate vectorized counts agreed on both passes.

Plan SHA-256 493e484386d9fb48e8ea9fa38df15428e39a8578a508691c581a7df69c3623c2. Measurement manifest SHA-256 bd00d85cb8d7b41e410cd828c18a64027f316894bef7d77dbaf27be51b4521d3. Report SHA-256 d73bd1bb6c3c9e5fb383109f2617a668b1d301f7333ca1364d6e70b2e5bd9fce.

## Register a training replay with exchanged worker assignments · 2026-12-24T07:51:13Z

Before the next training-only check we fix one further replay on the same image tuples and the same five devices. Exchange the IPC and local devices within each model family. Keep the standalone comparison on the same device. Compare text and parsed labels between the two runs within each mode and compare the modes on the same physical device. Report the overlap of positions with differing labels across the two mode comparisons.

The repeated prompts do not provide independent evidence or a new evaluation population. This diagnostic does not alter the original study or its evaluation. Replay launcher SHA-256 74155303f617792bf438eed023a0f1c5941ba48999e9a2799bc93dbf16f98dea.

## Recheck training labels after exchanging execution devices · 2026-12-24T07:56:39Z

After swapping the GPUs used by the two vLLM modes, parsed labels disagreed in 8 of 1,280 training positions, compared with 10 in the original assignment. Among 14 positions with a difference in either replay, 4 showed a difference in both. Switching devices within the same mode yielded 5 disagreements for IPC and 5 for local execution.

| Training comparison | N | Exact responses | Same labels | Valid switches | Invalid left | Invalid right | Both invalid |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| IPC vs local, initial assignment | 1280 | 1142 | 1270 | 10 | 0 | 0 | 0 |
| IPC vs local, exchanged assignment | 1280 | 1142 | 1272 | 8 | 0 | 0 | 0 |
| IPC on the two devices | 1280 | 1145 | 1275 | 5 | 0 | 0 | 0 |
| Local on the two devices | 1280 | 1275 | 1275 | 5 | 0 | 0 | 0 |
| Same GPU, IPC then local | 1280 | 1141 | 1269 | 11 | 0 | 0 | 0 |
| Same GPU, local then IPC | 1280 | 1143 | 1273 | 7 | 0 | 0 | 0 |
| Standalone on the same GPU | 320 | 320 | 320 | 0 | 0 | 0 | 0 |
| Second IPC, SFT vs repeated SFT | 320 | 320 | 320 | 0 | 0 | 0 | 0 |
| Second local, SFT vs repeated SFT | 320 | 317 | 317 | 3 | 0 | 0 | 0 |

The next table counts differing parsed labels. Columns for the same GPU compare modes in opposite orders on the two devices. The same-mode columns compare different physical devices.

| Family | Stage | N | First | Exchanged | Both | Either | IPC repeat | Local repeat | Same GPU, IPC first | Same GPU, local first |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Base | 128 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| MedGemma-4B | SFT | 128 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 |
| MedGemma-4B | Outcome-GRPO | 128 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma-4B | SFT repeat | 128 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| Qwen3.5-9B | Base | 192 | 3 | 2 | 1 | 4 | 3 | 0 | 3 | 2 |
| Qwen3.5-9B | SFT | 192 | 1 | 1 | 0 | 2 | 0 | 2 | 1 | 1 |
| Qwen3.5-9B | Outcome-GRPO | 192 | 2 | 2 | 2 | 2 | 0 | 0 | 2 | 2 |
| Qwen3.5-9B | SFT repeat | 192 | 2 | 1 | 0 | 3 | 1 | 2 | 2 | 1 |

Every comparison preserves draw position and pass number. Shared invalid answers count as equal labels. A valid switch requires two distinct valid labels. This is one device exchange, with repeated inputs and time confounded with assignment. The diagnostic measures observed reproducibility on training prompts. It cannot establish a transport effect on accuracy. The study retains every original first answer and the original endpoint definitions. The second analysis pass matched the complete result. SHA-256 e658a434216f5e16305c65de086fd69e625d971cff35662f1a4b72f0127c5566.

## Audit seven GPU timelines through signature inference · 2026-12-24T07:58:17Z

Across seven GPUs from 2026-12-23T09:39:51.000Z through the end of signature inference at 2026-12-24T07:56:54.016Z, the wall-time weighted utilization was 65.72%. The four completed training windows averaged 68.99%. The stopped arm, keepalive periods and time outside the identified jobs are separate. The overall figure includes all of them.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 16.0337 | 68.986 | 100.000 | 24.760 | 77.4272 |
| Clinical | 1.7232 | 53.194 | 100.000 | 37.879 | 6.4164 |
| Stopped | 2.3575 | 64.983 | 100.000 | 26.829 | 10.7240 |
| Interventions | 0.4559 | 43.673 | 100.000 | 43.394 | 1.3938 |
| First signature pass | 0.4703 | 62.700 | 100.000 | 20.295 | 2.0642 |
| Signature restart | 0.7861 | 58.025 | 100.000 | 36.207 | 3.1929 |
| Keepalive | 0.3008 | 61.650 | 100.000 | 5.592 | 1.2981 |
| Other | 0.1567 | 0.545 | 100.000 | 99.106 | 0.0060 |
| All | 22.2842 | 65.724 | 100.000 | 26.948 | 102.5226 |

The first signature pass covers C2 completion and the 16 C1 registration failures. The restart window, when listed, includes C2 validation and resumed C1 decoding. Both the failed work and any gap between attempts remain in the total. Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 2 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 6f075b91d0e3659db47f1a60710737029080a772510e578f9ad4fb86c137c055. Raw one-second input 13db966adfc5b19f363a085aca4772f0fe5b0347a56c3ff6f744e3c0a89c9521. Raw ten-second input ea42e6160fa3fc7224ea09e5cf2cede3f90bebb1df991e4b750961cce0b56d4e. Keepalive log aa60fdd0edf55a63c1c1ae7fb5948c4424ff90e6aeed27196a6f456ebd5ff076.

## Seal both signature suites before reference joins · 2026-12-24T08:00:39Z

All 768 logical files and their metadata passed independent source and prompt reconstruction. Sealed 85,952 first responses and 64,816 risk records. The worker measured 3,595 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller.

The 384 C2 data files and 384 headers in the joint seal match the first attempt byte for byte. All 64,816 risk records predate the restart. The first attempt committed zero C1 responses. C2 content manifest SHA-256 19e496539770bce1b4fb4086763d28d43017e8f2527d273c1f7ba64b1e12a6cb. C2 header manifest SHA-256 176f87335b83ca568c59a16e75909aa340447ff853c2fd53fc3a409bb106fe99.

The 48 additional single-case no-cache teacher-forced checks have maximum absolute log probability discrepancy 3 and maximum option probability discrepancy 0.0305027. Both paths evaluate the same strings. Differences are retained as numerical diagnostics. No response or score was replaced. The joint seal is 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. Only now may the statistical program read references.

## Bind the numerical comparison to the sealed C2 requests · 2026-12-24T08:01:11Z

The signed C2 seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6 fixes the original contexts and intervention tensors. The secondary design binds all eight MedGemma policies, three source datasets and eight logical shards to independent BF16 and FP32 replay. The two precision modes must agree on 4,051 projected image digests, with 32,408 intact scores in each mode.

Plan SHA-256 5f7bd3d446cafea2c5fd30307bf5051a3953a242eb88f70c586499a5b60ef91d. Replay and verification receipts follow.

| Guard | SHA-256 |
| --- | --- |
| design | 59ee638353e44747a3fcf4014f33ce2bf0db616b3d48ee1e24b02614a80ccb37 |
| design_verify | e91c641785ebace016c6825bb0b4f8d53310dbcb1aa70a9e71559bbc1dafb1bc |

## Verify the leading-suggestion and retrospective risk estimates · 2026-12-24T08:02:43Z

The deterministic replay matched the statistical file byte for byte. A separate calculation checked 5,163 point estimates with 5,163 available intervals. Maximum absolute difference was 7.216e-15. The 241 lesions without major criteria comprise 182 named benign, 25 named malignant and 34 other diagnoses. See the signature tables at the top of the report.

Both numerical programs read the same sealed observations, eligibility contract and reference join. One uses frequency counts and weighted score groups. The second reconstructs draw weights, integrates the empirical ROC and sums precision-weighted recall increments. We checked original-sample ranking metrics against scikit-learn. This verifies arithmetic conditional on the recorded model outputs.

Signature results digest 9ccb59cc19547eeafcc163e355244cb72f72f4f35a258e52f0a25b0d9d29b219. Independent verification digest 99c243e3f5511e8985d2d57c45d7fe99da95115e953e933c29784911cc31bd33. Reference file digests follow.

| Reference | SHA-256 |
| --- | --- |
| DDI | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Derm7pt | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| Fitzpatrick17k | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |
| IU-Xray | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| SkinCon | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| SkinCon_groups | f3f14ccd8bcb79b91323ebf93c06fcd798e678e86ae4a8d3de97b215027c857e |

| Guard | SHA-256 |
| --- | --- |
| sign_design | 253257ccd6813b9512e5e947fa05dd834c54d8242ce1d24d5bc7c081dcbdc8cf |
| sign_design_verify | 65f7fb593546283f0b25fc27fc5c6caf7fff0edf03f4f000d0d9c3a5c2401a90 |
| sign_estimates | f4bb11033cf30791a60c1b2632075a542ab29918d20f3c5c4bbae70e893c169e |
| sign_independent | 209333f644761fb3906fc2b3c847da42ec424e560cb696a4f281a44bed100d94 |
| sign_inference | 08037294cffa07394a7160d9df1d322090a83a9fe0f451da5ab8e79b1d68be79 |
| sign_replay | 15a0328a9e03899efb5619b8364c85990f3ac1efa06a52ec30db56ceda2c51a0 |
| sign_sample | a9175127f8ec026ffb865f4c174517a3e7b6962b21bffa9d7825c580a6903212 |
| sign_sample_verify | af89226f1cb17b5d92ca248c11199ad3949f92ef7b1d127d482f8cf67b18a818 |
| sign_seal | 7ecb37fdb87ece405b114d989f2f21812e6bc83d1d22b29e384b3b76c3318f88 |
| sign_seal_verify | 5e4d90b05a0760b374aa7bb79fe0c5c97f29527a39fa03c8cde61b57d1238816 |

### C1 · Subgroups and parsing diagnostics

#### SkinCon seen · 1,632 observations in 603 clusters

The panel contains 1,175 absent and 457 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 59.23 [56.15, 62.27] | 54.04 [50.90, 57.22] | 45.96 [42.78, 49.10] | 50.08 [46.93, 53.21] | 72.87 [68.80, 76.91] | +5.19 [+2.29, +8.05] |
| MedGemma SFT | 91.83 [90.34, 93.25] | 92.51 [91.04, 93.93] | 7.49 [6.07, 8.96] | 84.04 [81.47, 86.49] | 86.43 [83.11, 89.60] | -0.68 [-1.70, +0.33] |
| MedGemma Outcome-GRPO | 92.85 [91.36, 94.28] | 93.11 [91.67, 94.47] | 6.89 [5.53, 8.33] | 85.17 [82.58, 87.61] | 87.31 [84.06, 90.34] | -0.26 [-1.27, +0.70] |
| MedGemma Occlusion | 92.43 [90.92, 93.89] | 92.34 [90.83, 93.81] | 7.66 [6.19, 9.17] | 80.57 [77.64, 83.33] | 80.74 [76.92, 84.41] | +0.09 [-1.15, +1.24] |
| MedGemma CausalDDx-GRPO-only | 93.28 [91.85, 94.64] | 91.83 [90.29, 93.33] | 8.17 [6.67, 9.71] | 82.22 [79.48, 84.86] | 84.46 [81.09, 87.79] | +1.45 [+0.26, +2.66] |
| MedGemma CausalDDx v1 | 92.77 [91.34, 94.13] | 92.09 [90.58, 93.53] | 7.91 [6.47, 9.42] | 84.21 [81.65, 86.65] | 87.53 [84.36, 90.58] | +0.68 [-0.26, +1.60] |
| MedGemma CausalDDx v2 0.045 | 92.51 [91.02, 93.89] | 92.09 [90.60, 93.53] | 7.91 [6.47, 9.40] | 84.58 [82.05, 86.97] | 88.18 [85.08, 91.12] | +0.43 [-0.60, +1.43] |
| MedGemma CausalDDx v2 0.025 | 92.68 [91.24, 94.09] | 93.02 [91.58, 94.42] | 6.98 [5.58, 8.42] | 84.33 [81.70, 86.78] | 86.00 [82.60, 89.24] | -0.34 [-1.33, +0.64] |
| Qwen Zero-shot | 56.00 [53.02, 59.01] | 76.94 [74.50, 79.46] | 23.06 [20.54, 25.50] | 64.94 [61.69, 68.15] | 76.59 [72.67, 80.48] | -20.94 [-23.61, -18.39] |
| Qwen SFT | 93.53 [92.15, 94.87] | 92.85 [91.34, 94.30] | 7.15 [5.70, 8.66] | 83.03 [80.40, 85.62] | 84.03 [80.64, 87.33] | +0.68 [-0.09, +1.48] |
| Qwen Outcome-GRPO | 93.36 [91.93, 94.75] | 93.45 [91.98, 94.82] | 6.55 [5.18, 8.02] | 84.67 [82.13, 87.12] | 85.78 [82.51, 89.01] | -0.09 [-0.85, +0.68] |
| Qwen Occlusion | 91.23 [89.65, 92.82] | 90.47 [88.83, 92.11] | 9.53 [7.89, 11.17] | 83.04 [80.50, 85.53] | 88.40 [85.40, 91.40] | +0.77 [-0.17, +1.72] |
| Qwen CausalDDx-GRPO-only | 94.30 [93.00, 95.55] | 94.21 [92.83, 95.53] | 5.79 [4.47, 7.17] | 84.11 [81.54, 86.60] | 83.37 [79.91, 86.80] | +0.09 [-0.69, +0.85] |
| Qwen CausalDDx v1 | 93.11 [91.69, 94.50] | 93.28 [91.81, 94.67] | 6.72 [5.33, 8.19] | 83.48 [80.95, 85.98] | 84.03 [80.60, 87.39] | -0.17 [-1.02, +0.67] |
| Qwen CausalDDx v2 0.045 | 93.02 [91.60, 94.43] | 92.85 [91.35, 94.30] | 7.15 [5.70, 8.65] | 84.15 [81.69, 86.59] | 86.00 [82.73, 89.16] | +0.17 [-0.69, +1.04] |
| Qwen CausalDDx v2 0.030 | 93.45 [92.05, 94.81] | 93.19 [91.71, 94.59] | 6.81 [5.41, 8.29] | 84.39 [81.88, 86.84] | 85.78 [82.48, 89.04] | +0.26 [-0.53, +1.06] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -1.02 [-1.71, -0.41] | +1.02 [+0.41, +1.71] | -0.95 [-1.95, +0.05] | +0.94 [+0.17, +1.70] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -0.26 [-1.22, +0.69] | +0.26 [-0.69, +1.22] | +3.64 [+2.00, +5.40] | +0.60 [-0.52, +1.76] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +0.26 [-0.82, +1.37] | -0.26 [-1.37, +0.82] | +2.00 [+0.60, +3.50] | -0.77 [-2.01, +0.41] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -1.02 [-1.81, -0.26] | +1.02 [+0.26, +1.81] | -0.59 [-1.70, +0.51] | +0.68 [-0.25, +1.62] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -0.26 [-1.27, +0.76] | +0.26 [-0.76, +1.27] | +4.01 [+2.28, +5.82] | +0.34 [-0.86, +1.56] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | +0.26 [-0.83, +1.38] | -0.26 [-1.38, +0.83] | +2.36 [+0.88, +3.95] | -1.02 [-2.28, +0.17] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -0.09 [-0.68, +0.51] | +0.09 [-0.51, +0.68] | -0.83 [-1.96, +0.24] | -0.09 [-0.87, +0.69] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | +0.68 [-0.25, +1.58] | -0.68 [-1.58, +0.25] | +3.77 [+2.14, +5.48] | -0.43 [-1.51, +0.68] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | +1.19 [+0.26, +2.19] | -1.19 [-2.19, -0.26] | +2.12 [+0.82, +3.50] | -1.79 [-2.99, -0.67] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.17 [-0.76, +0.42] | +0.17 [-0.42, +0.76] | -1.19 [-2.37, -0.05] | -0.09 [-0.82, +0.66] |
| Qwen CausalDDx v1 | Qwen Occlusion | +2.81 [+1.91, +3.76] | -2.81 [-3.76, -1.91] | +0.44 [-1.06, +1.91] | -0.94 [-1.96, +0.08] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -0.94 [-1.57, -0.35] | +0.94 [+0.35, +1.57] | -0.63 [-1.83, +0.52] | -0.26 [-1.05, +0.58] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -0.60 [-1.15, -0.08] | +0.60 [+0.08, +1.15] | -0.51 [-1.53, +0.51] | +0.26 [-0.50, +1.04] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +2.38 [+1.57, +3.27] | -2.38 [-3.27, -1.57] | +1.11 [-0.13, +2.33] | -0.60 [-1.63, +0.44] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -1.36 [-2.09, -0.69] | +1.36 [+0.69, +2.09] | +0.05 [-1.17, +1.26] | +0.09 [-0.78, +0.96] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | -0.26 [-0.82, +0.27] | +0.26 [-0.27, +0.82] | -0.27 [-1.12, +0.58] | +0.34 [-0.35, +1.06] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +2.72 [+1.86, +3.68] | -2.72 [-3.68, -1.86] | +1.35 [+0.04, +2.64] | -0.51 [-1.54, +0.49] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -1.02 [-1.66, -0.43] | +1.02 [+0.43, +1.66] | +0.29 [-0.84, +1.45] | +0.17 [-0.59, +0.93] |

#### SkinCon unseen · 368 observations in 281 clusters

The panel contains 325 absent and 43 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 50.46 [44.97, 56.06] | 42.77 [37.24, 48.45] | 57.23 [51.55, 62.76] | 27.17 [20.00, 34.03] | 83.72 [71.74, 94.00] | +7.69 [+2.93, +12.61] |
| MedGemma SFT | 96.00 [93.60, 98.11] | 79.08 [74.40, 83.49] | 20.92 [16.51, 25.60] | 29.23 [18.02, 40.00] | 44.19 [27.91, 60.00] | +16.92 [+12.73, +21.33] |
| MedGemma Outcome-GRPO | 96.92 [94.96, 98.71] | 90.77 [87.34, 93.92] | 9.23 [6.08, 12.66] | 39.56 [25.00, 52.17] | 41.86 [25.58, 58.06] | +6.15 [+3.57, +9.00] |
| MedGemma Occlusion | 97.54 [95.68, 99.07] | 93.85 [91.11, 96.27] | 6.15 [3.73, 8.89] | 32.00 [17.14, 45.00] | 27.91 [14.00, 42.50] | +3.69 [+1.50, +6.14] |
| MedGemma CausalDDx-GRPO-only | 80.00 [75.39, 84.35] | 70.77 [65.45, 75.83] | 29.23 [24.17, 34.55] | 35.71 [25.81, 44.74] | 69.77 [54.05, 84.31] | +9.23 [+4.94, +13.58] |
| MedGemma CausalDDx v1 | 94.15 [91.38, 96.64] | 88.62 [85.14, 91.89] | 11.38 [8.11, 14.86] | 36.73 [22.78, 49.02] | 41.86 [25.58, 57.78] | +5.54 [+2.67, +8.52] |
| MedGemma CausalDDx v2 0.045 | 97.54 [95.67, 99.07] | 91.38 [88.18, 94.25] | 8.62 [5.75, 11.82] | 34.88 [19.78, 48.15] | 34.88 [19.29, 51.06] | +6.15 [+3.65, +8.95] |
| MedGemma CausalDDx v2 0.025 | 95.08 [92.55, 97.37] | 90.15 [86.83, 93.23] | 9.85 [6.77, 13.17] | 38.71 [24.32, 51.22] | 41.86 [25.64, 57.78] | +4.92 [+2.24, +7.72] |
| Qwen Zero-shot | 62.15 [56.51, 67.59] | 86.46 [82.57, 90.03] | 13.54 [9.97, 17.43] | 48.70 [36.17, 59.81] | 65.12 [48.89, 80.39] | -24.31 [-29.09, -19.68] |
| Qwen SFT | 98.77 [97.48, 99.70] | 98.46 [96.95, 99.69] | 1.54 [0.31, 3.05] | 28.57 [12.77, 43.48] | 18.60 [7.69, 30.95] | +0.31 [-0.95, +1.61] |
| Qwen Outcome-GRPO | 97.54 [95.71, 99.08] | 98.15 [96.54, 99.40] | 1.85 [0.60, 3.46] | 28.07 [12.24, 43.08] | 18.60 [7.50, 31.25] | -0.62 [-1.88, +0.60] |
| Qwen Occlusion | 96.62 [94.55, 98.44] | 96.00 [93.71, 97.94] | 4.00 [2.06, 6.29] | 42.25 [27.12, 55.82] | 34.88 [20.93, 50.00] | +0.62 [-0.96, +2.41] |
| Qwen CausalDDx-GRPO-only | 99.08 [97.86, 100.00] | 98.77 [97.43, 99.70] | 1.23 [0.30, 2.57] | 25.93 [10.00, 41.38] | 16.28 [5.88, 28.57] | +0.31 [+0.00, +0.95] |
| Qwen CausalDDx v1 | 97.54 [95.71, 99.08] | 97.85 [96.11, 99.36] | 2.15 [0.64, 3.89] | 33.33 [17.39, 47.76] | 23.26 [11.32, 36.36] | -0.31 [-1.49, +0.63] |
| Qwen CausalDDx v2 0.045 | 97.54 [95.71, 99.08] | 98.15 [96.52, 99.40] | 1.85 [0.60, 3.48] | 36.67 [20.34, 51.17] | 25.58 [13.16, 39.02] | -0.62 [-1.88, +0.61] |
| Qwen CausalDDx v2 0.030 | 97.54 [95.71, 99.08] | 98.15 [96.52, 99.40] | 1.85 [0.60, 3.48] | 31.03 [14.81, 46.15] | 20.93 [9.30, 34.15] | -0.62 [-1.88, +0.61] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -2.15 [-4.70, +0.30] | +2.15 [-0.30, +4.70] | -2.83 [-8.61, +2.97] | -0.62 [-3.44, +2.13] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -5.23 [-8.31, -2.19] | +5.23 [+2.19, +8.31] | +4.73 [-7.90, +17.38] | +1.85 [-1.22, +4.92] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +17.85 [+13.12, +22.81] | -17.85 [-22.81, -13.12] | +1.02 [-9.74, +10.61] | -3.69 [-8.36, +0.92] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | +0.62 [-1.52, +2.70] | -0.62 [-2.70, +1.52] | -4.68 [-12.01, +1.46] | +0.00 [-2.23, +2.22] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -2.46 [-5.20, +0.00] | +2.46 [+0.00, +5.20] | +2.88 [-8.33, +14.14] | +2.46 [-0.60, +5.39] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | +20.62 [+15.87, +25.54] | -20.62 [-25.54, -15.87] | -0.83 [-13.21, +10.38] | -3.08 [-7.74, +1.56] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -0.62 [-2.88, +1.56] | +0.62 [-1.56, +2.88] | -0.85 [-8.13, +6.30] | -1.23 [-3.80, +1.23] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -3.69 [-6.48, -0.93] | +3.69 [+0.93, +6.48] | +6.71 [-4.15, +18.12] | +1.23 [-1.59, +4.04] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | +19.38 [+14.67, +24.39] | -19.38 [-24.39, -14.67] | +3.00 [-7.96, +13.13] | -4.31 [-8.79, +0.30] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +5.26 [-1.00, +13.74] | +0.31 [+0.00, +0.96] |
| Qwen CausalDDx v1 | Qwen Occlusion | +1.85 [+0.60, +3.45] | -1.85 [-3.45, -0.60] | -8.92 [-20.64, +0.99] | -0.92 [-2.80, +0.90] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +7.41 [-1.50, +17.65] | -0.62 [-1.88, +0.60] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | +0.00 [-0.91, +0.92] | +0.00 [-0.92, +0.91] | +8.60 [+0.00, +18.50] | +0.00 [-0.92, +0.91] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +2.15 [+0.63, +3.92] | -2.15 [-3.92, -0.63] | -5.59 [-16.47, +3.54] | -1.23 [-3.27, +0.62] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -0.62 [-1.89, +0.61] | +0.62 [-0.61, +1.89] | +10.74 [+0.42, +22.36] | -0.92 [-2.42, +0.31] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.00 [-0.91, +0.92] | +0.00 [-0.92, +0.91] | +2.96 [-1.10, +9.93] | +0.00 [-0.92, +0.91] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +2.15 [+0.63, +3.92] | -2.15 [-3.92, -0.63] | -11.22 [-23.52, +0.00] | -1.23 [-3.27, +0.62] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -0.62 [-1.89, +0.61] | +0.62 [-0.61, +1.89] | +5.11 [-1.97, +14.73] | -0.92 [-2.42, +0.31] |

#### Derm7pt checklist · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 7 | 3 | 3 | 0 | 39.97 [36.95, 43.00] | 77.97 [74.89, 80.97] | 75.02 [73.12, 76.89] | 8.42 [7.29, 9.60] | -7.44 [-10.32, -4.63] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 48.59 [43.18, 53.60] | 38.20 [32.63, 43.81] | 6.44 [4.88, 8.14] | 0.73 [0.35, 1.17] | +1.14 [-0.69, +3.06] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 54.26 [49.73, 58.49] | 46.92 [41.93, 51.89] | 10.50 [8.75, 12.43] | 2.13 [1.51, 2.81] | -4.58 [-6.51, -2.74] |
| MedGemma Occlusion | 69 | 73 | 48 | 25 | 47.98 [42.96, 52.67] | 39.91 [34.72, 45.08] | 8.86 [7.09, 10.78] | 3.00 [2.21, 3.88] | -2.00 [-4.37, +0.28] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 53.53 [48.93, 57.83] | 44.49 [39.55, 49.37] | 10.70 [8.87, 12.65] | 3.63 [2.76, 4.57] | -5.87 [-7.91, -3.93] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 52.25 [47.44, 56.78] | 44.78 [39.29, 50.20] | 12.63 [10.43, 15.01] | 3.92 [2.99, 4.93] | -5.72 [-7.89, -3.68] |
| MedGemma CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 52.09 [47.16, 56.63] | 44.49 [39.01, 49.93] | 10.89 [8.84, 13.10] | 2.47 [1.76, 3.26] | -2.58 [-4.33, -0.98] |
| MedGemma CausalDDx v2 0.025 | 0 | 0 | 0 | 0 | 51.74 [46.92, 56.24] | 43.49 [38.12, 48.86] | 10.02 [8.14, 12.09] | 2.23 [1.57, 2.98] | -2.58 [-4.41, -0.75] |
| Qwen Zero-shot | 0 | 0 | 0 | 0 | 52.71 [49.60, 55.76] | 91.70 [89.38, 93.83] | 15.68 [14.18, 17.19] | 0.00 [0.00, 0.00] | +48.50 [+44.60, +52.43] |
| Qwen SFT | 0 | 0 | 0 | 0 | 47.87 [42.19, 53.09] | 33.76 [28.73, 38.78] | 4.31 [3.32, 5.37] | 1.89 [1.28, 2.57] | -3.15 [-5.14, -1.30] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 61.98 [58.28, 65.48] | 59.23 [54.76, 63.66] | 13.12 [11.47, 14.85] | 3.19 [2.46, 4.00] | -2.58 [-4.46, -0.79] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 64.94 [61.77, 67.98] | 73.53 [69.47, 77.32] | 21.20 [18.86, 23.64] | 4.31 [3.47, 5.20] | -2.00 [-3.82, -0.27] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 58.00 [53.43, 62.17] | 48.21 [43.07, 53.17] | 8.66 [7.20, 10.19] | 2.81 [2.07, 3.61] | -4.72 [-6.64, -2.88] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 59.85 [55.64, 63.67] | 52.36 [47.41, 57.18] | 9.92 [8.40, 11.56] | 2.76 [2.07, 3.51] | -3.29 [-5.34, -1.33] |
| Qwen CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 57.24 [52.71, 61.43] | 48.35 [43.13, 53.43] | 8.62 [7.16, 10.15] | 2.18 [1.56, 2.86] | -3.00 [-4.68, -1.42] |
| Qwen CausalDDx v2 0.030 | 0 | 0 | 0 | 0 | 59.02 [54.67, 63.03] | 50.79 [45.71, 55.67] | 9.20 [7.71, 10.77] | 2.47 [1.83, 3.19] | -4.43 [-6.43, -2.53] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -0.19 [-1.20, +0.77] | -2.01 [-4.13, +0.10] | -1.00 [-3.74, +1.66] | +2.13 [+0.95, +3.34] | +1.79 [+0.82, +2.82] | -1.14 [-3.44, +1.11] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -0.05 [-1.16, +1.07] | +4.27 [+2.15, +6.40] | +8.58 [+5.97, +11.24] | +3.78 [+2.65, +4.99] | +0.92 [-0.09, +1.94] | -3.72 [-6.37, -1.09] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -1.65 [-2.60, -0.75] | -1.27 [-3.46, +0.92] | +0.14 [-2.26, +2.53] | +1.94 [+0.94, +2.98] | +0.29 [-0.69, +1.29] | +0.14 [-2.40, +2.70] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -0.10 [-1.07, +0.87] | -2.17 [-4.43, +0.01] | -4.43 [-7.41, -1.56] | +0.39 [-0.73, +1.48] | +0.34 [-0.45, +1.14] | +2.00 [-0.41, +4.37] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | +0.05 [-1.01, +1.14] | +4.11 [+1.96, +6.27] | +5.15 [+2.56, +7.79] | +2.03 [+0.92, +3.20] | -0.53 [-1.33, +0.24] | -0.57 [-3.16, +1.96] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -1.55 [-2.53, -0.59] | -1.43 [-3.70, +0.80] | -3.29 [-6.08, -0.66] | +0.19 [-0.91, +1.30] | -1.16 [-2.08, -0.24] | +3.29 [+0.88, +5.71] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | +0.48 [-0.43, +1.41] | -2.52 [-4.60, -0.56] | -5.44 [-8.00, -3.01] | -0.48 [-1.38, +0.39] | +0.10 [-0.59, +0.82] | +2.00 [+0.13, +4.04] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | +0.63 [-0.37, +1.68] | +3.77 [+1.82, +5.71] | +4.15 [+1.56, +6.88] | +1.16 [+0.10, +2.26] | -0.77 [-1.61, +0.09] | -0.57 [-3.13, +2.00] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -0.97 [-1.81, -0.14] | -1.78 [-3.90, +0.33] | -4.29 [-7.07, -1.64] | -0.68 [-1.58, +0.20] | -1.40 [-2.22, -0.59] | +3.29 [+0.95, +5.77] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +3.15 [+2.14, +4.19] | -2.12 [-4.43, +0.04] | -6.15 [-8.87, -3.58] | -3.19 [-4.19, -2.22] | -0.44 [-1.21, +0.35] | -0.72 [-2.95, +1.53] |
| Qwen CausalDDx v1 | Qwen Occlusion | +10.26 [+8.69, +11.85] | -5.09 [-8.10, -2.28] | -19.89 [-23.45, -16.45] | -11.28 [-12.94, -9.62] | -1.55 [-2.57, -0.53] | -1.29 [-3.88, +1.28] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.55 [-2.34, -0.80] | +1.85 [-0.12, +3.91] | +2.72 [+0.45, +5.01] | +1.26 [+0.54, +1.99] | -0.05 [-0.78, +0.69] | +1.43 [-0.73, +3.61] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | +3.82 [+2.80, +4.88] | -4.74 [-7.20, -2.49] | -10.44 [-13.44, -7.56] | -4.50 [-5.64, -3.40] | -1.02 [-1.85, -0.19] | -0.43 [-2.46, +1.62] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +10.94 [+9.36, +12.55] | -7.70 [-11.12, -4.48] | -24.18 [-28.03, -20.50] | -12.58 [-14.38, -10.82] | -2.13 [-3.14, -1.12] | -1.00 [-3.35, +1.31] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -0.87 [-1.63, -0.15] | -0.76 [-2.74, +1.14] | -1.57 [-3.77, +0.46] | -0.05 [-0.77, +0.64] | -0.63 [-1.32, +0.05] | +1.72 [-0.16, +3.70] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +3.58 [+2.57, +4.62] | -2.96 [-5.30, -0.85] | -6.58 [-9.32, -4.01] | -3.92 [-5.00, -2.89] | -0.73 [-1.59, +0.14] | -1.86 [-3.82, +0.00] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +10.70 [+9.13, +12.28] | -5.92 [-9.12, -2.91] | -20.31 [-23.87, -16.89] | -12.00 [-13.72, -10.34] | -1.84 [-2.86, -0.83] | -2.43 [-4.92, +0.00] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -1.11 [-1.80, -0.48] | +1.02 [-0.68, +2.74] | +2.29 [+0.28, +4.28] | +0.53 [-0.10, +1.16] | -0.34 [-1.03, +0.34] | +0.29 [-1.62, +2.23] |

#### IU-Xray · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | 2 | 2 | 0 | 80.85 [70.89, 89.05] | 74.51 [62.00, 86.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +19.61 [+9.26, +31.11] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 85.11 [76.06, 92.44] | 78.43 [65.91, 89.74] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +9.80 [+2.17, +18.87] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 83.33 [73.56, 90.91] | 78.43 [65.45, 90.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +1.96 [+0.00, +6.67] |
| MedGemma Occlusion | 0 | 2 | 2 | 0 | 82.61 [72.41, 90.67] | 74.51 [60.78, 86.54] | 0.90 [0.18, 1.77] | 0.36 [0.00, 0.92] | +3.92 [-7.14, +15.09] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 83.87 [74.07, 91.67] | 76.47 [63.26, 88.24] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +3.92 [-3.45, +11.76] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 85.42 [76.40, 92.63] | 80.39 [67.86, 91.49] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +5.88 [+0.00, +13.33] |
| MedGemma CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 85.42 [76.40, 92.63] | 80.39 [67.86, 91.49] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +5.88 [+0.00, +13.33] |
| MedGemma CausalDDx v2 0.025 | 0 | 0 | 0 | 0 | 85.42 [76.40, 92.63] | 80.39 [67.86, 91.49] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +9.80 [+2.27, +18.37] |
| Qwen Zero-shot | 0 | 0 | 0 | 0 | 72.92 [61.18, 82.35] | 68.63 [54.84, 81.25] | 0.54 [0.00, 1.25] | 0.00 [0.00, 0.00] | +25.49 [+13.95, +38.89] |
| Qwen SFT | 0 | 0 | 0 | 0 | 86.67 [77.78, 93.67] | 76.47 [63.64, 88.10] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | -1.96 [-6.45, +0.00] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 87.23 [78.57, 94.12] | 80.39 [67.57, 91.67] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | -3.92 [-10.00, +0.00] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 87.50 [78.85, 94.25] | 82.35 [70.00, 93.02] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx v2 0.030 | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | +0.00 [-5.45, +5.66] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | +2.08 [+0.00, +5.61] | -1.96 [-6.67, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.17] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -0.18 [-0.55, +0.00] | +2.81 [-1.21, +7.98] | +3.92 [-6.67, +15.22] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +1.96 [-9.52, +13.80] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | +1.55 [-1.97, +5.87] | +1.96 [+0.00, +6.45] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [-4.44, +9.26] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | +2.08 [+0.00, +5.61] | -1.96 [-6.67, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.17] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -0.18 [-0.55, +0.00] | +2.81 [-1.21, +7.98] | +3.92 [-6.67, +15.22] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +1.96 [-9.52, +13.80] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | +1.55 [-1.97, +5.87] | +1.96 [+0.00, +6.45] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [-4.44, +9.26] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | +2.08 [+0.00, +5.61] | -5.88 [-12.77, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +7.84 [+1.82, +15.52] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -0.18 [-0.55, +0.00] | +2.81 [-1.21, +7.98] | +0.00 [-11.86, +12.50] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +5.88 [-6.82, +18.60] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | +1.55 [-1.97, +5.87] | -1.96 [-6.35, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +5.88 [+0.00, +13.04] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -0.18 [-0.56, +0.00] | +1.48 [-1.99, +5.84] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | -0.18 [-0.56, +0.00] | +0.27 [-2.50, +3.60] | -1.96 [-6.52, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -0.18 [-0.56, +0.00] | +1.48 [-1.99, +5.84] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |

#### SkinCon · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 37 | 10 | 8 | 2 | 48.71 [45.66, 51.69] | 73.40 [69.59, 77.23] | 47.87 [44.89, 50.82] | 14.40 [12.56, 16.29] | -0.40 [-3.98, +3.29] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 80.82 [78.16, 83.33] | 82.60 [79.24, 86.00] | 10.40 [8.84, 11.98] | 4.67 [3.58, 5.84] | -0.20 [-1.80, +1.39] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 81.56 [78.82, 84.08] | 81.80 [78.40, 85.17] | 7.40 [6.09, 8.72] | 2.33 [1.57, 3.15] | -1.60 [-3.45, +0.21] |
| MedGemma Occlusion | 13 | 15 | 11 | 4 | 80.12 [77.28, 82.85] | 79.80 [76.28, 83.30] | 6.60 [5.41, 7.84] | 1.87 [1.21, 2.60] | +3.60 [+1.02, +6.15] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 77.45 [74.64, 80.19] | 81.40 [77.89, 84.87] | 12.73 [11.01, 14.53] | 4.93 [3.78, 6.16] | -1.80 [-4.02, +0.41] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 80.87 [78.10, 83.43] | 82.00 [78.54, 85.38] | 8.67 [7.28, 10.09] | 2.73 [1.91, 3.60] | -1.60 [-3.27, +0.00] |
| MedGemma CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 81.16 [78.43, 83.75] | 81.40 [77.85, 84.88] | 8.07 [6.74, 9.44] | 2.67 [1.84, 3.58] | -2.20 [-3.91, -0.57] |
| MedGemma CausalDDx v2 0.025 | 0 | 0 | 0 | 0 | 80.20 [77.43, 82.92] | 80.60 [77.04, 84.14] | 7.60 [6.28, 8.97] | 2.20 [1.45, 3.02] | -1.60 [-3.71, +0.58] |
| Qwen Zero-shot | 131 | 6 | 6 | 0 | 56.06 [53.06, 58.99] | 88.80 [85.98, 91.43] | 20.60 [18.42, 22.76] | 1.33 [0.79, 1.94] | +13.20 [+9.52, +16.92] |
| Qwen SFT | 0 | 0 | 0 | 0 | 81.51 [78.91, 84.04] | 79.80 [76.34, 83.33] | 5.93 [4.78, 7.15] | 1.20 [0.69, 1.78] | +1.40 [-0.20, +3.15] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 81.38 [78.80, 83.93] | 80.40 [76.92, 83.88] | 5.53 [4.42, 6.72] | 0.73 [0.33, 1.19] | +0.40 [-1.34, +2.16] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 82.60 [80.16, 84.93] | 86.40 [83.44, 89.33] | 8.33 [7.00, 9.71] | 1.73 [1.11, 2.43] | +2.60 [+0.76, +4.59] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 81.25 [78.64, 83.86] | 78.00 [74.44, 81.61] | 4.80 [3.75, 5.87] | 0.80 [0.39, 1.28] | +0.40 [-1.59, +2.47] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 81.25 [78.67, 83.74] | 80.60 [77.10, 84.08] | 5.73 [4.61, 6.91] | 0.87 [0.42, 1.36] | +1.80 [+0.00, +3.59] |
| Qwen CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 81.88 [79.36, 84.31] | 81.80 [78.44, 85.10] | 6.00 [4.85, 7.19] | 1.07 [0.59, 1.60] | +1.00 [-0.41, +2.54] |
| Qwen CausalDDx v2 0.030 | 0 | 0 | 0 | 0 | 81.10 [78.57, 83.57] | 79.80 [76.32, 83.26] | 5.73 [4.62, 6.91] | 0.93 [0.47, 1.44] | -0.40 [-2.05, +1.25] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -0.67 [-1.32, -0.07] | -0.69 [-1.73, +0.37] | +0.20 [-1.06, +1.57] | +1.27 [+0.52, +2.06] | +0.40 [-0.27, +1.08] | +0.00 [-1.78, +1.69] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -0.47 [-1.28, +0.34] | +0.75 [-0.63, +2.22] | +7.40 [+4.94, +9.98] | +2.07 [+1.13, +3.01] | +0.87 [+0.07, +1.67] | -5.20 [-7.90, -2.61] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +2.67 [+1.66, +3.71] | +3.42 [+1.96, +4.95] | +0.40 [-1.58, +2.42] | -4.07 [-5.56, -2.65] | -2.20 [-3.48, -0.99] | +0.20 [-2.02, +2.41] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -0.13 [-0.78, +0.52] | -0.40 [-1.59, +0.75] | +0.20 [-1.18, +1.67] | +0.67 [-0.07, +1.44] | +0.33 [-0.40, +1.07] | -0.60 [-2.40, +1.16] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | +0.07 [-0.66, +0.79] | +1.04 [-0.33, +2.51] | +7.40 [+4.94, +9.98] | +1.47 [+0.55, +2.39] | +0.80 [+0.00, +1.63] | -5.80 [-8.49, -3.09] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | +3.20 [+2.05, +4.39] | +3.71 [+2.07, +5.40] | +0.40 [-1.89, +2.70] | -4.67 [-6.19, -3.23] | -2.27 [-3.56, -1.01] | -0.40 [-2.65, +1.88] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -0.53 [-1.14, +0.07] | -1.36 [-2.53, -0.23] | -1.20 [-2.89, +0.41] | +0.20 [-0.48, +0.87] | -0.13 [-0.75, +0.47] | +0.00 [-1.91, +1.91] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -0.33 [-1.08, +0.39] | +0.08 [-1.21, +1.39] | +6.00 [+3.68, +8.41] | +1.00 [+0.14, +1.85] | +0.33 [-0.40, +1.06] | -5.20 [-7.99, -2.45] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | +2.80 [+1.70, +3.91] | +2.75 [+1.19, +4.34] | -1.00 [-2.97, +0.98] | -5.13 [-6.60, -3.75] | -2.73 [-3.98, -1.53] | +0.20 [-2.06, +2.46] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.20 [-0.77, +0.35] | -0.13 [-1.35, +1.09] | -1.20 [-2.90, +0.42] | +0.20 [-0.27, +0.68] | +0.13 [-0.13, +0.40] | +1.40 [-0.56, +3.31] |
| Qwen CausalDDx v1 | Qwen Occlusion | +1.67 [+1.04, +2.34] | -1.35 [-2.75, +0.06] | -5.00 [-6.94, -3.16] | -2.60 [-3.42, -1.84] | -0.87 [-1.57, -0.20] | -0.80 [-3.15, +1.56] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.27 [-1.93, -0.64] | +0.00 [-1.45, +1.43] | +1.20 [-0.41, +2.90] | +0.93 [+0.46, +1.48] | +0.07 [-0.33, +0.47] | +1.40 [-0.59, +3.33] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -0.27 [-0.85, +0.33] | +0.51 [-0.76, +1.77] | +0.80 [-0.79, +2.38] | +0.47 [+0.00, +0.95] | +0.33 [+0.07, +0.66] | +0.60 [-1.19, +2.40] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +1.60 [+0.99, +2.27] | -0.72 [-2.06, +0.58] | -3.00 [-4.57, -1.62] | -2.33 [-3.12, -1.61] | -0.67 [-1.38, +0.00] | -1.60 [-3.64, +0.41] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -1.33 [-2.01, -0.70] | +0.63 [-0.83, +2.06] | +3.20 [+1.56, +4.95] | +1.20 [+0.62, +1.81] | +0.27 [-0.19, +0.73] | +0.60 [-1.41, +2.53] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.07 [-0.45, +0.58] | -0.28 [-1.45, +0.85] | +0.20 [-1.00, +1.40] | +0.20 [-0.27, +0.67] | +0.20 [-0.07, +0.52] | -0.80 [-2.36, +0.76] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +1.93 [+1.29, +2.64] | -1.50 [-3.03, -0.02] | -3.60 [-5.30, -2.08] | -2.60 [-3.42, -1.83] | -0.80 [-1.50, -0.13] | -3.00 [-5.32, -0.77] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -1.00 [-1.62, -0.41] | -0.15 [-1.50, +1.20] | +2.60 [+1.04, +4.25] | +0.93 [+0.41, +1.50] | +0.13 [-0.27, +0.55] | -0.80 [-2.76, +1.04] |

#### SkinCon seen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 32 | 9 | 7 | 2 | 52.48 [49.28, 55.74] | 72.87 [68.79, 76.81] | 45.36 [42.21, 48.50] | 14.47 [12.48, 16.50] | +0.00 [-3.73, +3.60] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 83.70 [81.19, 86.11] | 87.09 [83.92, 90.16] | 7.49 [6.07, 8.96] | 1.19 [0.60, 1.84] | +0.66 [-0.69, +2.11] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 84.77 [82.20, 87.21] | 87.09 [83.91, 90.12] | 6.89 [5.53, 8.33] | 1.19 [0.59, 1.88] | -0.22 [-1.90, +1.51] |
| MedGemma Occlusion | 12 | 12 | 8 | 4 | 82.96 [80.25, 85.56] | 84.68 [81.41, 87.97] | 6.98 [5.56, 8.45] | 1.45 [0.77, 2.20] | +3.94 [+1.40, +6.62] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 84.23 [81.60, 86.74] | 85.34 [81.91, 88.69] | 8.17 [6.67, 9.71] | 2.72 [1.76, 3.77] | +0.88 [-0.88, +2.75] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 84.31 [81.74, 86.78] | 86.43 [83.30, 89.57] | 7.91 [6.47, 9.42] | 1.53 [0.84, 2.30] | -1.09 [-2.53, +0.23] |
| MedGemma CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 83.80 [81.15, 86.33] | 86.00 [82.61, 89.28] | 7.91 [6.47, 9.40] | 1.62 [0.89, 2.40] | -2.19 [-3.90, -0.63] |
| MedGemma CausalDDx v2 0.025 | 0 | 0 | 0 | 0 | 83.60 [80.94, 86.13] | 85.34 [82.01, 88.62] | 6.98 [5.58, 8.42] | 1.11 [0.51, 1.79] | -0.66 [-2.66, +1.47] |
| Qwen Zero-shot | 103 | 5 | 5 | 0 | 59.04 [55.98, 62.02] | 89.28 [86.38, 91.98] | 22.64 [20.12, 25.08] | 1.70 [1.01, 2.47] | +12.69 [+8.91, +16.60] |
| Qwen SFT | 0 | 0 | 0 | 0 | 84.76 [82.30, 87.17] | 85.78 [82.47, 89.01] | 7.15 [5.70, 8.66] | 1.28 [0.68, 1.95] | +1.75 [+0.00, +3.63] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 84.95 [82.51, 87.36] | 86.43 [83.20, 89.56] | 6.55 [5.18, 8.02] | 0.85 [0.36, 1.42] | +0.66 [-1.16, +2.52] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 85.13 [82.79, 87.43] | 90.81 [88.20, 93.36] | 9.53 [7.89, 11.17] | 1.79 [1.08, 2.57] | +2.41 [+0.67, +4.22] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 84.71 [82.20, 87.18] | 84.25 [80.86, 87.56] | 5.79 [4.47, 7.17] | 0.94 [0.43, 1.52] | +0.88 [-1.21, +3.03] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 84.43 [81.95, 86.82] | 86.00 [82.70, 89.23] | 6.72 [5.33, 8.19] | 1.02 [0.51, 1.62] | +1.97 [+0.21, +3.89] |
| Qwen CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 85.07 [82.74, 87.39] | 87.31 [84.32, 90.29] | 7.15 [5.70, 8.65] | 1.28 [0.69, 1.95] | +1.31 [-0.22, +3.01] |
| Qwen CausalDDx v2 0.030 | 0 | 0 | 0 | 0 | 84.42 [81.93, 86.85] | 85.34 [82.02, 88.64] | 6.81 [5.41, 8.29] | 1.11 [0.57, 1.73] | -0.44 [-2.16, +1.29] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -0.09 [-0.65, +0.44] | -0.46 [-1.30, +0.36] | +0.22 [-1.07, +1.56] | +1.02 [+0.41, +1.71] | +0.34 [-0.25, +0.93] | -0.88 [-2.50, +0.69] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +0.34 [-0.50, +1.15] | +1.35 [+0.06, +2.71] | +6.78 [+4.43, +9.37] | +0.94 [+0.09, +1.82] | +0.09 [-0.67, +0.84] | -5.03 [-7.64, -2.59] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -0.51 [-1.11, +0.00] | +0.08 [-0.82, +1.00] | +3.06 [+1.57, +4.77] | -0.26 [-1.37, +0.82] | -1.19 [-2.31, -0.17] | -1.97 [-3.78, -0.22] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -0.34 [-1.10, +0.41] | -0.98 [-2.07, +0.03] | +0.88 [-0.43, +2.30] | +1.02 [+0.26, +1.81] | +0.43 [-0.26, +1.11] | -1.97 [-3.72, -0.43] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | +0.09 [-0.78, +0.93] | +0.84 [-0.62, +2.30] | +7.44 [+4.99, +10.11] | +0.94 [+0.08, +1.86] | +0.17 [-0.60, +0.95] | -6.13 [-8.91, -3.49] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -0.77 [-1.52, -0.08] | -0.44 [-1.52, +0.61] | +3.72 [+1.97, +5.66] | -0.26 [-1.38, +0.83] | -1.11 [-2.23, -0.08] | -3.06 [-5.06, -1.25] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -0.17 [-0.79, +0.43] | -1.17 [-2.30, -0.12] | -1.31 [-3.00, +0.22] | +0.09 [-0.51, +0.68] | -0.09 [-0.58, +0.41] | -0.44 [-2.27, +1.38] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | +0.26 [-0.54, +1.05] | +0.64 [-0.62, +1.92] | +5.25 [+2.99, +7.73] | +0.00 [-0.77, +0.77] | -0.34 [-1.02, +0.33] | -4.60 [-7.42, -1.91] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -0.60 [-1.30, +0.08] | -0.63 [-1.69, +0.44] | +1.53 [+0.00, +3.14] | -1.19 [-2.19, -0.26] | -1.62 [-2.64, -0.68] | -1.53 [-3.44, +0.24] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.26 [-0.97, +0.49] | -0.52 [-1.79, +0.71] | -1.75 [-3.51, +0.00] | +0.17 [-0.42, +0.76] | +0.17 [-0.17, +0.52] | +1.31 [-0.67, +3.33] |
| Qwen CausalDDx v1 | Qwen Occlusion | +1.87 [+1.11, +2.70] | -0.70 [-2.06, +0.61] | -4.38 [-6.32, -2.64] | -2.81 [-3.76, -1.91] | -0.77 [-1.57, +0.00] | -0.44 [-2.67, +1.80] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.19 [-1.95, -0.50] | -0.28 [-1.67, +1.09] | +0.66 [-1.01, +2.32] | +0.94 [+0.35, +1.57] | +0.09 [-0.35, +0.52] | +1.09 [-0.92, +3.15] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -0.34 [-1.09, +0.42] | +0.13 [-1.20, +1.47] | +0.22 [-1.33, +1.77] | +0.60 [+0.08, +1.15] | +0.43 [+0.09, +0.85] | +0.66 [-1.32, +2.61] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +1.79 [+1.03, +2.60] | -0.05 [-1.30, +1.15] | -2.41 [-3.95, -1.10] | -2.38 [-3.27, -1.57] | -0.51 [-1.33, +0.33] | -1.09 [-3.00, +0.83] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -1.28 [-2.04, -0.52] | +0.37 [-1.07, +1.78] | +2.63 [+0.94, +4.37] | +1.36 [+0.69, +2.09] | +0.34 [-0.17, +0.88] | +0.44 [-1.73, +2.55] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.09 [-0.53, +0.75] | -0.53 [-1.71, +0.61] | +0.00 [-1.21, +1.23] | +0.26 [-0.27, +0.82] | +0.26 [-0.09, +0.67] | -1.09 [-2.75, +0.47] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +2.21 [+1.43, +3.06] | -0.71 [-2.15, +0.68] | -2.63 [-4.25, -1.28] | -2.72 [-3.68, -1.86] | -0.68 [-1.48, +0.09] | -2.84 [-4.98, -0.69] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -0.85 [-1.53, -0.18] | -0.29 [-1.54, +1.00] | +2.41 [+0.87, +4.13] | +1.02 [+0.43, +1.66] | +0.17 [-0.27, +0.67] | -1.31 [-3.35, +0.66] |

#### SkinCon unseen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 5 | 1 | 1 | 0 | 28.57 [20.85, 36.00] | 79.07 [65.91, 90.70] | 56.92 [51.24, 62.46] | 14.15 [10.51, 18.07] | -4.65 [-14.71, +4.08] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 42.25 [25.00, 57.14] | 34.88 [19.05, 51.02] | 20.92 [16.51, 25.60] | 17.23 [13.12, 21.58] | -9.30 [-21.05, +0.00] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 34.38 [19.05, 48.15] | 25.58 [13.21, 38.46] | 9.23 [6.08, 12.66] | 6.46 [3.99, 9.18] | -16.28 [-28.95, -3.92] |
| MedGemma Occlusion | 1 | 3 | 3 | 0 | 38.10 [19.61, 54.29] | 27.91 [13.16, 43.40] | 5.23 [2.96, 7.76] | 3.38 [1.57, 5.49] | +0.00 [-9.44, +9.30] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 27.20 [16.22, 37.24] | 39.53 [24.32, 54.90] | 29.23 [24.17, 34.55] | 12.92 [9.29, 16.72] | -30.23 [-44.74, -17.07] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 38.96 [22.22, 53.33] | 34.88 [19.05, 51.02] | 11.38 [8.11, 14.86] | 7.08 [4.49, 9.85] | -6.98 [-19.44, +5.13] |
| MedGemma CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 43.08 [24.56, 58.34] | 32.56 [17.14, 48.65] | 8.62 [5.75, 11.82] | 6.46 [4.01, 9.18] | -2.33 [-10.81, +5.56] |
| MedGemma CausalDDx v2 0.025 | 0 | 0 | 0 | 0 | 36.11 [20.00, 50.63] | 30.23 [16.13, 45.16] | 9.85 [6.77, 13.17] | 6.15 [3.74, 8.74] | -11.63 [-23.26, +0.00] |
| Qwen Zero-shot | 28 | 1 | 1 | 0 | 35.64 [26.74, 43.86] | 83.72 [72.09, 94.29] | 13.23 [9.67, 17.08] | 0.00 [0.00, 0.00] | +18.60 [+2.50, +35.29] |
| Qwen SFT | 0 | 0 | 0 | 0 | 25.93 [10.00, 40.91] | 16.28 [5.88, 28.21] | 1.54 [0.31, 3.05] | 0.92 [0.00, 2.13] | -2.33 [-7.89, +0.00] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 24.14 [9.09, 38.89] | 16.28 [5.71, 28.57] | 1.85 [0.60, 3.46] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 47.89 [32.73, 60.98] | 39.53 [25.00, 54.05] | 4.00 [2.06, 6.29] | 1.54 [0.31, 3.02] | +4.65 [-8.33, +17.78] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 19.61 [4.76, 34.48] | 11.63 [2.63, 22.22] | 1.23 [0.30, 2.57] | 0.31 [0.00, 0.95] | -4.65 [-11.90, +0.00] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 32.79 [16.67, 47.62] | 23.26 [11.11, 36.36] | 2.15 [0.64, 3.89] | 0.31 [0.00, 0.96] | +0.00 [-6.82, +6.82] |
| Qwen CausalDDx v2 0.045 | 0 | 0 | 0 | 0 | 32.79 [16.67, 47.62] | 23.26 [11.11, 36.36] | 1.85 [0.60, 3.48] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |
| Qwen CausalDDx v2 0.030 | 0 | 0 | 0 | 0 | 30.00 [14.54, 44.78] | 20.93 [9.38, 33.33] | 1.85 [0.60, 3.48] | 0.31 [0.00, 0.96] | +0.00 [-6.82, +6.25] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -2.77 [-5.04, -0.63] | +4.59 [-3.81, +13.59] | +0.00 [-6.82, +6.67] | +2.15 [-0.30, +4.70] | +0.62 [-1.57, +2.88] | +9.30 [+0.00, +20.00] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -3.38 [-5.61, -1.27] | +0.87 [-7.17, +10.86] | +13.95 [+0.00, +28.26] | +6.15 [+3.35, +9.06] | +3.69 [+1.24, +6.25] | -6.98 [-20.93, +6.90] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +14.15 [+10.12, +18.27] | +11.76 [-0.61, +23.12] | -27.91 [-42.59, -14.71] | -17.85 [-22.81, -13.12] | -5.85 [-9.97, -1.86] | +23.26 [+6.38, +40.48] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | +0.62 [-0.59, +1.86] | +8.70 [-2.21, +18.75] | -6.98 [-15.79, +0.00] | -0.62 [-2.70, +1.52] | +0.00 [-2.09, +2.13] | +13.95 [+4.65, +24.44] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | +0.00 [-0.91, +0.92] | +4.98 [-0.70, +13.07] | +6.98 [-5.00, +19.15] | +3.38 [+0.96, +5.88] | +3.08 [+0.88, +5.47] | -2.33 [-12.90, +8.33] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | +17.54 [+13.29, +21.98] | +15.88 [+1.21, +29.10] | -34.88 [-51.11, -20.51] | -20.62 [-25.54, -15.87] | -6.46 [-10.48, -2.48] | +27.91 [+13.33, +43.59] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -1.85 [-3.65, -0.30] | +1.74 [-4.43, +9.10] | +0.00 [-9.52, +9.30] | +0.62 [-1.56, +2.88] | -0.31 [-2.27, +1.59] | +4.65 [-6.52, +16.22] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -2.46 [-4.24, -0.92] | -1.98 [-10.39, +7.81] | +13.95 [+2.22, +26.83] | +4.62 [+2.14, +7.21] | +2.77 [+0.60, +5.10] | -11.63 [-25.00, +2.13] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | +15.08 [+10.93, +19.40] | +8.91 [-2.50, +19.27] | -27.91 [-42.86, -14.75] | -19.38 [-24.39, -14.67] | -6.77 [-10.81, -2.81] | +18.60 [+2.44, +35.56] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +8.65 [+0.00, +18.42] | +4.65 [+0.00, +11.43] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +2.33 [+0.00, +8.07] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.92 [+0.00, +2.10] | -15.10 [-27.77, -4.29] | -11.63 [-22.50, -2.63] | -1.85 [-3.45, -0.60] | -1.23 [-2.55, -0.30] | -4.65 [-19.05, +10.00] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.54 [-3.03, -0.31] | +13.18 [+1.27, +25.91] | +6.98 [+0.00, +15.00] | +0.92 [+0.00, +2.13] | +0.00 [-0.91, +0.92] | +4.65 [+0.00, +12.07] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +8.65 [+0.00, +18.42] | +6.98 [+0.00, +15.00] | +0.00 [-0.92, +0.91] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +0.92 [+0.00, +2.10] | -15.10 [-27.77, -4.29] | -9.30 [-19.30, -2.08] | -2.15 [-3.92, -0.63] | -1.23 [-2.55, -0.30] | -6.98 [-20.51, +6.67] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -1.54 [-3.03, -0.31] | +13.18 [+1.27, +25.91] | +9.30 [+2.04, +18.75] | +0.62 [-0.61, +1.89] | +0.00 [-0.91, +0.92] | +2.33 [+0.00, +8.11] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +5.86 [+0.00, +14.42] | +2.33 [+0.00, +7.89] | +0.00 [-0.92, +0.91] | +0.00 [+0.00, +0.00] | +2.33 [+0.00, +7.32] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +0.92 [+0.00, +2.10] | -17.89 [-31.48, -6.02] | -13.95 [-25.00, -4.55] | -2.15 [-3.92, -0.63] | -1.23 [-2.55, -0.30] | -4.65 [-19.23, +9.80] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -1.54 [-3.03, -0.31] | +10.39 [-0.49, +22.46] | +4.65 [+0.00, +11.90] | +0.62 [-0.61, +1.89] | +0.00 [-0.91, +0.92] | +4.65 [+0.00, +11.76] |

### C2a · Operating points and paired estimates

#### Derm7pt · 395 observations in 395 clusters

The panel contains 117 positive and 278 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 33 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.16 [81.94, 88.33] | 29.62 [25.32, 34.18] | 0.5898 [0.5424, 0.6359] |
| MedGemma SFT | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 10.51 [8.02, 13.17] | 29.62 [25.32, 34.18] | 0.2121 [0.1742, 0.2510] |
| MedGemma Outcome-GRPO | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.27 [26.85, 35.79] | 29.62 [25.32, 34.18] | 0.2100 [0.1718, 0.2486] |
| MedGemma Occlusion | 6 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 33.37 [29.21, 37.49] | 29.62 [25.32, 34.18] | 0.1922 [0.1593, 0.2271] |
| MedGemma CausalDDx-GRPO-only | 0 | 394 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.13 [26.74, 35.64] | 29.62 [25.32, 34.18] | 0.2124 [0.1741, 0.2514] |
| MedGemma CausalDDx v1 | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.52 [0.51, 2.78] | 29.62 [25.32, 34.18] | 0.2810 [0.2380, 0.3266] |
| MedGemma CausalDDx v2 0.045 | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.52] | 0.51 [0.00, 1.27] | 29.62 [25.32, 34.18] | 0.2911 [0.2481, 0.3367] |
| MedGemma CausalDDx v2 0.025 | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 0.23 [0.00, 0.68] | 29.62 [25.32, 34.18] | 0.2936 [0.2505, 0.3392] |
| Qwen Zero-shot | 33 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.46] | 51.74 [47.14, 56.40] | 29.62 [25.32, 34.18] | 0.2810 [0.2400, 0.3232] |
| Qwen SFT | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.52] | 35.74 [32.52, 38.96] | 29.62 [25.32, 34.18] | 0.1372 [0.1150, 0.1605] |
| Qwen Outcome-GRPO | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 29.54 [25.49, 33.66] | 29.62 [25.32, 34.18] | 0.1465 [0.1160, 0.1786] |
| Qwen Occlusion | 7 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 30.32 [26.17, 34.44] | 29.62 [25.32, 34.18] | 0.1443 [0.1135, 0.1763] |
| Qwen CausalDDx-GRPO-only | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 32.86 [28.60, 37.09] | 29.62 [25.32, 34.18] | 0.1564 [0.1249, 0.1891] |
| Qwen CausalDDx v1 | 0 | 395 | 90.60 [90.00, 92.55] | 95.73 [95.00, 97.52] | 22.20 [18.79, 25.81] | 29.62 [25.32, 34.18] | 0.1580 [0.1261, 0.1906] |
| Qwen CausalDDx v2 0.045 | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 22.22 [18.65, 25.92] | 29.62 [25.32, 34.18] | 0.1539 [0.1220, 0.1869] |
| Qwen CausalDDx v2 0.030 | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 24.33 [20.58, 28.22] | 29.62 [25.32, 34.18] | 0.1481 [0.1163, 0.1813] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -17.73 [-23.93, -11.60] | -20.97 [-29.93, -12.07] | -34.89 [-50.70, -9.38] | -27.34 [-45.07, -10.41] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -18.37 [-23.96, -12.67] | -21.32 [-29.59, -13.10] | -36.33 [-50.36, -20.21] | -38.13 [-50.18, -18.58] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -17.99 [-23.89, -12.14] | -20.72 [-29.32, -12.10] | -37.41 [-53.13, -19.64] | -37.41 [-51.39, -7.55] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -25.66 [-33.25, -17.94] | -26.69 [-35.55, -17.38] | -47.12 [-60.43, -21.18] | -30.58 [-51.10, -14.54] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -26.30 [-33.50, -19.06] | -27.04 [-35.37, -18.26] | -48.56 [-59.77, -29.63] | -41.37 [-55.12, -25.26] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -25.92 [-33.70, -17.91] | -26.43 [-35.45, -16.82] | -49.64 [-62.55, -28.46] | -40.65 [-57.04, -9.49] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -51.55 [-59.52, -43.40] | -45.27 [-53.55, -36.89] | -52.52 [-66.42, -31.54] | -31.65 [-54.42, -17.75] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -52.19 [-60.24, -43.75] | -45.61 [-53.67, -37.26] | -53.96 [-65.44, -41.11] | -42.45 [-56.25, -29.43] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -51.82 [-59.78, -43.61] | -45.01 [-53.07, -36.72] | -55.04 [-68.05, -39.41] | -41.73 [-58.24, -12.00] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -3.50 [-5.65, -1.46] | -3.36 [-6.09, -0.65] | -6.12 [-22.91, +2.45] | -11.87 [-30.63, +2.15] |
| Qwen CausalDDx v1 | Qwen Occlusion | -4.91 [-7.41, -2.63] | -4.98 [-8.20, -1.91] | -19.06 [-32.01, -2.32] | -16.19 [-36.40, +2.11] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -3.14 [-5.15, -1.17] | -3.31 [-6.16, -0.51] | -7.55 [-21.38, +5.78] | -9.71 [-27.14, +6.27] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -4.22 [-6.41, -2.10] | -3.16 [-5.66, -0.76] | -10.43 [-25.17, -5.34] | -10.43 [-26.74, -1.09] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | -5.63 [-7.95, -3.39] | -4.78 [-7.62, -2.17] | -23.38 [-32.17, -10.75] | -14.75 [-28.48, -6.23] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -3.86 [-6.12, -1.64] | -3.11 [-5.79, -0.58] | -11.87 [-24.74, -1.02] | -8.27 [-23.47, +2.16] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | -2.50 [-4.35, -0.76] | -1.42 [-3.39, +0.45] | -11.87 [-26.17, +0.36] | -9.35 [-21.28, +0.34] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | -3.91 [-5.88, -2.10] | -3.04 [-5.14, -1.05] | -24.82 [-33.57, -6.18] | -13.67 [-29.03, -4.80] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -2.14 [-3.92, -0.46] | -1.37 [-3.29, +0.52] | -13.31 [-23.96, +4.14] | -7.19 [-20.71, +2.89] |

#### DDI · 656 observations in 656 clusters

The panel contains 171 positive and 485 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 36 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.82] | 28.90 [25.69, 32.23] | 26.07 [22.71, 29.42] | 0.2807 [0.2478, 0.3133] |
| MedGemma SFT | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.77] | 35.31 [32.59, 37.92] | 26.07 [22.71, 29.42] | 0.2898 [0.2633, 0.3166] |
| MedGemma Outcome-GRPO | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.74] | 25.68 [22.55, 28.78] | 26.07 [22.71, 29.42] | 0.2946 [0.2611, 0.3274] |
| MedGemma Occlusion | 26 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.75] | 28.65 [26.05, 31.35] | 26.07 [22.71, 29.42] | 0.2462 [0.2199, 0.2733] |
| MedGemma CausalDDx-GRPO-only | 0 | 643 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 11.39 [9.18, 13.64] | 26.07 [22.71, 29.42] | 0.2243 [0.1937, 0.2550] |
| MedGemma CausalDDx v1 | 0 | 411 | 90.06 [90.00, 92.18] | 95.32 [95.00, 97.33] | 22.39 [19.39, 25.49] | 26.07 [22.71, 29.42] | 0.2444 [0.2131, 0.2770] |
| MedGemma CausalDDx v2 0.045 | 0 | 112 | 92.40 [90.06, 94.08] | 95.91 [95.03, 97.66] | 0.00 [0.00, 0.00] | 26.07 [22.71, 29.42] | 0.2607 [0.2271, 0.2942] |
| MedGemma CausalDDx v2 0.025 | 0 | 135 | 90.64 [90.00, 93.45] | 95.32 [95.03, 97.58] | 0.00 [0.00, 0.00] | 26.07 [22.71, 29.42] | 0.2607 [0.2271, 0.2942] |
| Qwen Zero-shot | 86 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 35.28 [32.21, 38.48] | 26.07 [22.71, 29.42] | 0.2878 [0.2588, 0.3177] |
| Qwen SFT | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.83] | 40.32 [37.38, 43.26] | 26.07 [22.71, 29.42] | 0.2691 [0.2423, 0.2966] |
| Qwen Outcome-GRPO | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.77] | 38.88 [35.45, 42.29] | 26.07 [22.71, 29.42] | 0.3067 [0.2755, 0.3388] |
| Qwen Occlusion | 5 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 34.89 [31.57, 38.23] | 26.07 [22.71, 29.42] | 0.2985 [0.2666, 0.3312] |
| Qwen CausalDDx-GRPO-only | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.81] | 42.12 [38.72, 45.54] | 26.07 [22.71, 29.42] | 0.3256 [0.2936, 0.3585] |
| Qwen CausalDDx v1 | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.79] | 34.37 [31.19, 37.55] | 26.07 [22.71, 29.42] | 0.2730 [0.2437, 0.3033] |
| Qwen CausalDDx v2 0.045 | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.83] | 30.04 [27.03, 33.17] | 26.07 [22.71, 29.42] | 0.2591 [0.2296, 0.2884] |
| Qwen CausalDDx v2 0.030 | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.82] | 24.74 [21.96, 27.64] | 26.07 [22.71, 29.42] | 0.2381 [0.2096, 0.2667] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | +5.50 [+1.51, +9.46] | +12.34 [+6.74, +17.49] | +3.51 [-7.19, +10.42] | +0.82 [-6.99, +9.89] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +4.91 [+0.43, +9.43] | +8.37 [+2.41, +14.13] | +6.60 [-11.82, +14.68] | +4.74 [-3.94, +12.83] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +1.45 [-1.15, +4.12] | +2.72 [-1.22, +6.53] | +2.89 [-6.73, +8.45] | -2.68 [-8.15, +5.60] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -17.75 [-24.91, -10.41] | -14.73 [-21.33, -8.42] | -14.02 [-23.85, -5.67] | -10.31 [-17.58, -1.47] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -18.34 [-25.84, -10.71] | -18.70 [-25.80, -11.47] | -10.93 [-27.23, -2.31] | -6.39 [-14.20, +0.42] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -21.80 [-29.04, -14.30] | -24.35 [-31.06, -17.11] | -14.64 [-24.12, -7.17] | -13.81 [-18.63, -5.32] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -0.47 [-6.05, +5.17] | +2.86 [-4.31, +10.20] | -6.80 [-15.92, +5.59] | -4.95 [-13.14, +3.92] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -1.06 [-6.80, +4.67] | -1.11 [-8.17, +6.52] | -3.71 [-20.56, +9.43] | -1.03 [-10.15, +6.45] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -4.52 [-9.30, +0.19] | -6.76 [-13.44, +0.52] | -7.42 [-16.33, +4.37] | -8.45 [-14.43, +0.20] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.43 [-1.61, +0.72] | +0.69 [-1.85, +3.49] | -2.47 [-9.00, +3.86] | -3.30 [-11.16, +3.07] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.91 [-0.72, +2.63] | +0.43 [-3.12, +3.63] | +1.44 [-6.46, +8.47] | -5.77 [-11.67, +4.30] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.70 [-0.04, +1.44] | +1.42 [-0.56, +2.97] | -1.86 [-6.61, +3.87] | -0.62 [-3.68, +4.29] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -2.42 [-4.05, -0.82] | -0.46 [-3.18, +2.36] | -7.22 [-15.27, +0.59] | -10.31 [-15.01, +0.43] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | -1.08 [-3.23, +1.05] | -0.72 [-4.50, +2.42] | -3.30 [-12.03, +4.01] | -12.78 [-16.99, +0.63] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -1.30 [-2.70, +0.05] | +0.28 [-2.23, +2.37] | -6.60 [-14.92, +2.46] | -7.63 [-11.60, +5.53] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | -3.67 [-5.59, -1.82] | +0.08 [-2.87, +3.03] | -10.93 [-20.97, -2.71] | -10.10 [-19.09, -3.70] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | -2.33 [-4.66, +0.00] | -0.18 [-3.86, +2.89] | -7.01 [-16.77, +1.02] | -12.58 [-18.02, -1.71] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -2.55 [-4.20, -0.96] | +0.81 [-2.00, +3.17] | -10.31 [-20.12, -1.62] | -7.42 [-16.36, +0.21] |

#### DDI V–VI · 207 observations in 207 clusters

The panel contains 48 positive and 159 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 8 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.00, 100.00] | 28.56 [22.85, 34.53] | 23.19 [17.39, 28.99] | 0.3177 [0.2562, 0.3791] |
| MedGemma SFT | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.00, 100.00] | 36.90 [32.21, 41.66] | 23.19 [17.39, 28.99] | 0.2964 [0.2489, 0.3454] |
| MedGemma Outcome-GRPO | 0 | 207 | 91.67 [90.00, 96.30] | 95.83 [95.00, 100.00] | 27.70 [22.19, 33.42] | 23.19 [17.39, 28.99] | 0.3000 [0.2422, 0.3598] |
| MedGemma Occlusion | 8 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 29.62 [24.81, 34.58] | 23.19 [17.39, 28.99] | 0.2726 [0.2238, 0.3239] |
| MedGemma CausalDDx-GRPO-only | 0 | 205 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 9.59 [6.05, 13.42] | 23.19 [17.39, 28.99] | 0.2176 [0.1647, 0.2724] |
| MedGemma CausalDDx v1 | 0 | 173 | 91.67 [90.00, 95.92] | 95.83 [95.00, 100.00] | 18.66 [13.63, 23.98] | 23.19 [17.39, 28.99] | 0.2250 [0.1700, 0.2823] |
| MedGemma CausalDDx v2 0.045 | 0 | 67 | 91.67 [90.00, 96.43] | 95.83 [95.08, 100.00] | 0.00 [0.00, 0.00] | 23.19 [17.39, 28.99] | 0.2319 [0.1739, 0.2899] |
| MedGemma CausalDDx v2 0.025 | 0 | 104 | 91.67 [90.00, 96.55] | 95.83 [95.08, 100.00] | 0.00 [0.00, 0.00] | 23.19 [17.39, 28.99] | 0.2319 [0.1739, 0.2899] |
| Qwen Zero-shot | 32 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 31.13 [25.74, 36.57] | 23.19 [17.39, 28.99] | 0.2903 [0.2376, 0.3445] |
| Qwen SFT | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 34.76 [29.95, 39.68] | 23.19 [17.39, 28.99] | 0.2811 [0.2323, 0.3310] |
| Qwen Outcome-GRPO | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 31.95 [26.39, 37.57] | 23.19 [17.39, 28.99] | 0.3189 [0.2618, 0.3770] |
| Qwen Occlusion | 2 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 27.98 [22.65, 33.50] | 23.19 [17.39, 28.99] | 0.3142 [0.2565, 0.3737] |
| Qwen CausalDDx-GRPO-only | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 37.08 [31.22, 43.11] | 23.19 [17.39, 28.99] | 0.3562 [0.2980, 0.4161] |
| Qwen CausalDDx v1 | 0 | 207 | 91.67 [90.00, 96.23] | 95.83 [95.08, 100.00] | 29.53 [24.23, 35.03] | 23.19 [17.39, 28.99] | 0.2999 [0.2445, 0.3559] |
| Qwen CausalDDx v2 0.045 | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 24.16 [19.18, 29.24] | 23.19 [17.39, 28.99] | 0.2893 [0.2331, 0.3456] |
| Qwen CausalDDx v2 0.030 | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 19.24 [14.80, 23.88] | 23.19 [17.39, 28.99] | 0.2657 [0.2116, 0.3201] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | +7.91 [+0.84, +14.80] | +16.66 [+5.84, +26.60] | -1.26 [-16.67, +25.31] | +7.55 [-13.04, +18.01] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +11.56 [+3.53, +19.67] | +14.27 [+2.93, +24.72] | -3.14 [-17.54, +28.22] | +2.52 [-15.89, +16.88] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +2.98 [-2.02, +8.50] | +3.58 [-3.20, +11.48] | +5.03 [-12.99, +30.62] | +5.03 [-11.81, +16.07] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -7.43 [-20.23, +5.49] | -6.76 [-18.80, +5.19] | -9.43 [-33.54, +11.52] | -4.40 [-26.90, +12.66] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -3.77 [-17.73, +10.16] | -9.15 [-23.47, +5.28] | -11.32 [-31.58, +8.81] | -9.43 [-29.22, +10.35] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -12.36 [-26.13, +1.91] | -19.84 [-32.34, -4.54] | -3.14 [-30.32, +9.88] | -6.92 [-23.95, +11.49] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -8.62 [-19.92, +2.50] | -3.61 [-14.21, +7.97] | -15.09 [-34.13, +4.97] | -1.26 [-25.48, +7.74] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -4.96 [-16.89, +6.77] | -6.00 [-17.78, +6.41] | -16.98 [-31.90, +1.89] | -6.29 [-29.09, +6.00] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -13.54 [-23.49, -3.63] | -16.69 [-26.77, -3.68] | -8.81 [-31.21, +3.92] | -3.77 [-25.30, +7.05] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -1.15 [-4.31, +1.89] | +4.25 [-0.57, +9.86] | -7.55 [-21.19, +7.50] | -5.66 [-15.17, +2.52] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.60 [-2.82, +3.95] | +2.68 [-2.75, +9.34] | -10.69 [-20.26, +5.88] | -1.26 [-17.50, +7.59] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.26 [-1.36, +1.78] | +3.20 [+0.38, +6.89] | +0.00 [-10.37, +6.83] | -1.26 [-4.49, +4.00] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -6.08 [-10.06, -2.34] | +0.18 [-4.38, +5.60] | -9.43 [-20.51, +0.00] | -6.92 [-14.55, -1.18] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | -4.32 [-8.64, -0.12] | -1.39 [-6.62, +5.01] | -12.58 [-22.64, +1.94] | -2.52 [-18.94, +6.79] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -4.66 [-7.69, -1.91] | -0.87 [-2.92, +1.56] | -1.89 [-20.47, +7.36] | -2.52 [-9.04, +5.59] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | -8.84 [-13.52, -4.63] | -0.84 [-5.94, +5.28] | -11.32 [-29.45, -4.37] | -8.18 [-20.96, -3.18] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | -7.09 [-12.11, -2.34] | -2.41 [-8.11, +4.48] | -14.47 [-27.44, +0.00] | -3.77 [-22.42, +4.97] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -7.43 [-11.17, -4.17] | -1.88 [-4.64, +1.22] | -3.77 [-29.68, +0.00] | -3.77 [-12.03, -0.63] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

The panel contains 1,500 positive and 1,500 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 43 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 48.77 [46.99, 50.53] | 50.00 [48.23, 51.80] | 0.2698 [0.2548, 0.2854] |
| MedGemma SFT | 0 | 2999 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 32.74 [31.49, 33.99] | 50.00 [48.23, 51.80] | 0.2675 [0.2551, 0.2805] |
| MedGemma Outcome-GRPO | 0 | 2950 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 29.73 [28.19, 31.26] | 50.00 [48.23, 51.80] | 0.3003 [0.2848, 0.3162] |
| MedGemma Occlusion | 107 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 30.35 [28.95, 31.76] | 50.00 [48.23, 51.80] | 0.2733 [0.2597, 0.2874] |
| MedGemma CausalDDx-GRPO-only | 0 | 2757 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.21] | 20.53 [19.21, 21.89] | 50.00 [48.23, 51.80] | 0.3409 [0.3247, 0.3574] |
| MedGemma CausalDDx v1 | 0 | 1612 | 90.13 [90.01, 90.75] | 95.00 [95.01, 95.62] | 33.81 [32.17, 35.42] | 50.00 [48.23, 51.80] | 0.3318 [0.3155, 0.3483] |
| MedGemma CausalDDx v2 0.045 | 0 | 225 | 90.67 [90.03, 91.51] | 95.47 [95.03, 96.18] | 0.00 [0.00, 0.00] | 50.00 [48.23, 51.80] | 0.5000 [0.4823, 0.5180] |
| MedGemma CausalDDx v2 0.025 | 0 | 154 | 90.47 [90.03, 91.66] | 95.47 [95.02, 96.15] | 0.00 [0.00, 0.00] | 50.00 [48.23, 51.80] | 0.5000 [0.4823, 0.5180] |
| Qwen Zero-shot | 206 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 35.88 [34.31, 37.42] | 50.00 [48.23, 51.80] | 0.2365 [0.2224, 0.2502] |
| Qwen SFT | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.67 [37.20, 40.16] | 50.00 [48.23, 51.80] | 0.2166 [0.2043, 0.2289] |
| Qwen Outcome-GRPO | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.36 [36.69, 40.02] | 50.00 [48.23, 51.80] | 0.2366 [0.2222, 0.2510] |
| Qwen Occlusion | 58 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.55 [34.91, 38.19] | 50.00 [48.23, 51.80] | 0.2441 [0.2295, 0.2587] |
| Qwen CausalDDx-GRPO-only | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 42.43 [40.76, 44.11] | 50.00 [48.23, 51.80] | 0.2243 [0.2105, 0.2378] |
| Qwen CausalDDx v1 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.54 [34.96, 38.15] | 50.00 [48.23, 51.80] | 0.2341 [0.2203, 0.2480] |
| Qwen CausalDDx v2 0.045 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 33.34 [31.78, 34.91] | 50.00 [48.23, 51.80] | 0.2359 [0.2217, 0.2500] |
| Qwen CausalDDx v2 0.030 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 30.96 [29.43, 32.48] | 50.00 [48.23, 51.80] | 0.2430 [0.2287, 0.2572] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -4.75 [-6.23, -3.21] | -3.94 [-5.77, -2.06] | -7.40 [-10.91, -2.90] | -1.47 [-5.28, +2.29] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -5.57 [-7.23, -3.90] | -4.55 [-6.41, -2.70] | -8.87 [-12.97, -4.11] | -2.07 [-7.61, +0.91] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -5.84 [-6.75, -4.96] | -4.98 [-5.99, -3.98] | -9.80 [-13.38, -6.26] | -7.27 [-10.56, -4.38] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -39.20 [-41.83, -36.51] | -35.22 [-37.41, -32.89] | -32.33 [-36.20, -27.75] | -21.47 [-25.17, -17.19] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -40.03 [-42.68, -37.27] | -35.84 [-38.04, -33.49] | -33.80 [-37.98, -29.19] | -22.07 [-27.32, -18.95] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -40.30 [-42.91, -37.63] | -36.26 [-38.35, -34.00] | -34.73 [-39.54, -30.22] | -27.27 [-30.96, -23.37] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -25.60 [-28.16, -23.04] | -23.19 [-25.73, -20.45] | -31.33 [-35.48, -26.54] | -21.73 [-25.52, -17.44] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -26.43 [-29.02, -23.84] | -23.81 [-26.32, -21.13] | -32.80 [-37.38, -27.98] | -22.33 [-27.66, -19.12] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -26.70 [-29.01, -24.45] | -24.23 [-26.47, -21.77] | -33.73 [-38.76, -29.12] | -27.53 [-31.23, -23.65] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.12 [-0.57, +0.30] | -0.67 [-1.25, -0.10] | +1.47 [-1.68, +4.74] | +2.60 [-0.67, +7.00] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.66 [+0.11, +1.19] | +0.32 [-0.38, +1.03] | +2.73 [-0.69, +6.19] | +3.13 [-2.39, +8.32] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -0.34 [-0.60, -0.08] | -0.59 [-0.98, -0.20] | -0.67 [-2.86, +2.16] | -0.33 [-1.95, +3.87] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | +1.26 [+0.68, +1.84] | +0.69 [+0.06, +1.33] | +6.47 [+2.35, +10.04] | +6.13 [+2.16, +10.40] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +2.04 [+1.37, +2.72] | +1.69 [+0.89, +2.49] | +7.73 [+3.74, +10.26] | +6.67 [+0.33, +11.62] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | +1.04 [+0.56, +1.54] | +0.78 [+0.29, +1.29] | +4.33 [+1.06, +7.35] | +3.20 [+0.20, +8.06] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +1.29 [+0.69, +1.89] | +0.90 [+0.24, +1.57] | +5.53 [+1.00, +9.20] | +4.47 [+0.55, +9.08] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +2.07 [+1.37, +2.78] | +1.89 [+1.09, +2.73] | +6.80 [+2.40, +9.88] | +5.00 [-1.35, +10.44] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | +1.08 [+0.56, +1.59] | +0.99 [+0.44, +1.55] | +3.40 [-0.33, +6.81] | +1.53 [-1.44, +6.48] |

#### Derm7pt with a mapped reference · 355 observations in 355 clusters

The panel contains 117 positive and 238 other references.

The mapped analysis retains the original five-option probability denominator.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 62.03 [55.60, 68.29] | 51.65 [42.80, 60.39] | 18.91 [11.02, 26.10] | 12.61 [6.32, 20.41] |
| MedGemma SFT | 85.67 [81.50, 89.52] | 74.42 [65.88, 81.87] | 61.34 [52.23, 70.33] | 51.68 [29.76, 63.86] |
| MedGemma Outcome-GRPO | 82.28 [77.41, 86.65] | 70.98 [62.37, 78.80] | 53.36 [31.67, 68.65] | 30.67 [17.62, 55.41] |
| MedGemma Occlusion | 83.66 [79.16, 87.61] | 72.23 [63.80, 79.71] | 56.72 [44.49, 68.72] | 44.96 [32.46, 59.02] |
| MedGemma CausalDDx-GRPO-only | 82.46 [77.72, 86.73] | 70.54 [61.99, 78.35] | 57.14 [40.95, 70.09] | 42.44 [12.08, 59.66] |
| MedGemma CausalDDx v1 | 65.65 [59.54, 71.68] | 52.07 [43.55, 61.02] | 20.59 [9.76, 35.25] | 7.14 [0.42, 21.90] |
| MedGemma CausalDDx v2 0.045 | 56.87 [49.89, 63.55] | 45.92 [37.31, 54.93] | 9.24 [4.78, 19.91] | 4.20 [0.00, 11.52] |
| MedGemma CausalDDx v2 0.025 | 31.89 [26.11, 37.81] | 27.16 [22.08, 33.21] | 2.52 [0.83, 5.65] | 2.52 [0.44, 4.53] |
| Qwen Zero-shot | 79.12 [73.96, 83.91] | 64.49 [55.49, 73.39] | 56.30 [33.33, 67.22] | 10.92 [4.56, 57.83] |
| Qwen SFT | 85.32 [80.70, 89.52] | 79.05 [71.92, 85.15] | 52.10 [37.55, 69.41] | 38.24 [13.93, 52.75] |
| Qwen Outcome-GRPO | 86.69 [82.42, 90.59] | 79.52 [72.36, 85.69] | 52.52 [43.44, 73.90] | 42.86 [31.00, 58.62] |
| Qwen Occlusion | 88.18 [84.12, 91.79] | 81.12 [74.12, 87.12] | 66.39 [46.61, 79.15] | 46.64 [34.94, 67.80] |
| Qwen CausalDDx-GRPO-only | 86.04 [81.55, 90.15] | 79.08 [71.84, 85.32] | 54.20 [37.96, 71.15] | 39.50 [27.39, 57.14] |
| Qwen CausalDDx v1 | 82.82 [77.87, 87.33] | 76.01 [68.58, 82.42] | 46.64 [30.52, 67.80] | 28.99 [8.90, 47.88] |
| Qwen CausalDDx v2 0.045 | 82.94 [78.05, 87.47] | 76.55 [69.24, 82.85] | 45.38 [32.88, 56.73] | 35.71 [20.08, 48.07] |
| Qwen CausalDDx v2 0.030 | 84.46 [79.80, 88.76] | 78.19 [70.98, 84.38] | 43.70 [33.03, 68.03] | 35.29 [25.96, 45.85] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 30 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.50 [82.14, 88.75] | 32.96 [28.17, 38.03] | 0.5650 [0.5168, 0.6141] |
| MedGemma SFT | 0 | 355 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 11.47 [8.70, 14.42] | 32.96 [28.17, 38.03] | 0.2343 [0.1935, 0.2774] |
| MedGemma Outcome-GRPO | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 33.77 [29.08, 38.63] | 32.96 [28.17, 38.03] | 0.2252 [0.1846, 0.2687] |
| MedGemma Occlusion | 6 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.21 [30.85, 39.77] | 32.96 [28.17, 38.03] | 0.1998 [0.1643, 0.2371] |
| MedGemma CausalDDx-GRPO-only | 0 | 354 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 34.00 [29.30, 38.93] | 32.96 [28.17, 38.03] | 0.2306 [0.1892, 0.2741] |
| MedGemma CausalDDx v1 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.69 [0.56, 3.10] | 32.96 [28.17, 38.03] | 0.3127 [0.2648, 0.3606] |
| MedGemma CausalDDx v2 0.045 | 0 | 355 | 90.60 [90.00, 92.45] | 95.73 [95.00, 97.48] | 0.56 [0.00, 1.41] | 32.96 [28.17, 38.03] | 0.3239 [0.2761, 0.3746] |
| MedGemma CausalDDx v2 0.025 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 0.25 [0.00, 0.75] | 32.96 [28.17, 38.03] | 0.3267 [0.2789, 0.3774] |
| Qwen Zero-shot | 27 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 53.76 [48.78, 58.71] | 32.96 [28.17, 38.03] | 0.2805 [0.2370, 0.3268] |
| Qwen SFT | 0 | 355 | 90.60 [90.00, 92.66] | 95.73 [95.00, 97.48] | 37.60 [34.07, 41.14] | 32.96 [28.17, 38.03] | 0.1439 [0.1196, 0.1700] |
| Qwen Outcome-GRPO | 0 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.53 [27.24, 35.99] | 32.96 [28.17, 38.03] | 0.1522 [0.1193, 0.1873] |
| Qwen Occlusion | 7 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 32.32 [27.93, 36.80] | 32.96 [28.17, 38.03] | 0.1493 [0.1166, 0.1843] |
| Qwen CausalDDx-GRPO-only | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.35 [30.90, 39.92] | 32.96 [28.17, 38.03] | 0.1648 [0.1307, 0.2009] |
| Qwen CausalDDx v1 | 0 | 355 | 90.60 [90.00, 92.47] | 95.73 [95.00, 97.48] | 24.22 [20.44, 28.12] | 32.96 [28.17, 38.03] | 0.1737 [0.1396, 0.2107] |
| Qwen CausalDDx v2 0.045 | 0 | 355 | 90.60 [90.00, 92.54] | 95.73 [95.00, 97.48] | 24.26 [20.31, 28.33] | 32.96 [28.17, 38.03] | 0.1691 [0.1345, 0.2071] |
| Qwen CausalDDx v2 0.030 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 26.36 [22.25, 30.63] | 32.96 [28.17, 38.03] | 0.1604 [0.1258, 0.1976] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -16.63 [-22.85, -10.25] | -18.91 [-27.39, -10.17] | -32.77 [-49.38, -5.51] | -23.53 [-42.92, -6.87] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -18.02 [-23.77, -12.13] | -20.16 [-27.98, -12.08] | -36.13 [-50.85, -20.00] | -37.82 [-50.60, -18.03] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -16.82 [-22.69, -10.78] | -18.47 [-26.86, -9.98] | -36.55 [-52.42, -17.65] | -35.29 [-49.79, -4.70] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -25.40 [-33.43, -17.59] | -25.07 [-33.95, -15.79] | -44.12 [-59.35, -18.29] | -26.47 [-49.14, -10.88] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -26.79 [-34.40, -19.37] | -26.31 [-34.78, -17.68] | -47.48 [-59.92, -30.35] | -40.76 [-55.06, -24.90] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -25.59 [-33.80, -17.39] | -24.63 [-33.75, -15.25] | -47.90 [-61.67, -27.46] | -38.24 [-55.51, -5.71] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -50.38 [-58.79, -41.74] | -43.82 [-51.86, -35.29] | -50.84 [-66.37, -28.51] | -28.15 [-53.22, -15.10] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -51.77 [-60.09, -42.94] | -45.06 [-52.74, -36.65] | -54.20 [-66.26, -41.18] | -42.44 [-56.91, -29.67] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -50.57 [-58.92, -41.98] | -43.38 [-51.30, -34.92] | -54.62 [-67.90, -37.78] | -39.92 [-57.48, -9.64] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -3.87 [-6.16, -1.73] | -3.51 [-6.36, -0.76] | -5.88 [-24.10, +2.58] | -13.87 [-34.09, +1.25] |
| Qwen CausalDDx v1 | Qwen Occlusion | -5.36 [-8.10, -2.95] | -5.11 [-8.38, -1.99] | -19.75 [-33.90, -2.53] | -17.65 [-38.96, +1.79] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -3.22 [-5.45, -1.16] | -3.07 [-5.86, -0.29] | -7.56 [-22.13, +7.11] | -10.50 [-28.92, +6.36] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -3.75 [-5.94, -1.69] | -2.98 [-5.39, -0.73] | -7.14 [-23.62, -1.68] | -7.14 [-22.82, +2.51] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | -5.24 [-7.61, -3.10] | -4.57 [-7.31, -2.09] | -21.01 [-31.14, -7.14] | -10.92 [-25.11, -2.10] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -3.10 [-5.35, -0.96] | -2.53 [-5.08, -0.10] | -8.82 [-21.93, +3.42] | -3.78 [-20.00, +6.81] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | -2.23 [-4.11, -0.47] | -1.33 [-3.25, +0.44] | -8.82 [-25.21, +1.28] | -7.56 [-18.72, +2.87] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | -3.72 [-5.73, -1.95] | -2.93 [-5.02, -1.05] | -22.69 [-32.66, -5.36] | -11.34 [-26.41, -2.11] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -1.57 [-3.35, +0.10] | -0.89 [-2.68, +0.93] | -10.50 [-21.98, +5.81] | -4.20 [-18.50, +6.25] |

#### Derm7pt melanoma alone versus all other options · 395 observations in 395 clusters

The panel contains 101 positive and 294 other references.

Melanoma alone is the positive class in this sensitivity analysis.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 53.06 [46.04, 60.00] | 34.49 [26.69, 43.74] | 4.08 [1.02, 13.20] | 1.70 [0.34, 5.21] |
| MedGemma SFT | 84.56 [80.13, 88.65] | 67.10 [57.90, 76.07] | 57.14 [36.30, 73.38] | 36.73 [29.73, 58.33] |
| MedGemma Outcome-GRPO | 83.28 [78.68, 87.68] | 65.34 [56.01, 74.57] | 61.56 [41.66, 69.47] | 41.84 [7.02, 63.12] |
| MedGemma Occlusion | 82.40 [77.86, 86.74] | 65.04 [55.96, 73.87] | 56.12 [38.36, 66.00] | 38.78 [28.47, 55.78] |
| MedGemma CausalDDx-GRPO-only | 84.07 [79.73, 88.20] | 66.02 [56.83, 74.92] | 62.24 [51.75, 71.13] | 55.10 [14.43, 64.01] |
| MedGemma CausalDDx v1 | 63.69 [57.21, 70.05] | 42.32 [33.82, 51.71] | 15.65 [6.56, 31.14] | 6.80 [0.00, 18.00] |
| MedGemma CausalDDx v2 0.045 | 55.38 [48.34, 62.24] | 36.85 [28.82, 46.09] | 8.50 [4.40, 22.19] | 6.12 [0.68, 11.54] |
| MedGemma CausalDDx v2 0.025 | 38.57 [32.40, 44.76] | 23.73 [18.50, 29.96] | 6.46 [2.85, 14.09] | 4.08 [1.35, 7.83] |
| Qwen Zero-shot | 77.30 [71.38, 82.89] | 58.52 [48.69, 68.89] | 35.37 [10.92, 51.39] | 11.90 [6.93, 37.33] |
| Qwen SFT | 85.18 [80.54, 89.50] | 74.50 [66.67, 81.69] | 53.06 [36.96, 68.60] | 40.82 [13.67, 54.97] |
| Qwen Outcome-GRPO | 85.94 [81.37, 90.13] | 74.07 [65.78, 81.58] | 54.42 [41.44, 71.62] | 43.54 [8.42, 58.94] |
| Qwen Occlusion | 87.77 [83.58, 91.59] | 76.02 [68.09, 83.28] | 71.43 [44.63, 78.47] | 46.60 [14.48, 71.58] |
| Qwen CausalDDx-GRPO-only | 86.12 [81.49, 90.33] | 74.31 [65.96, 82.02] | 58.84 [35.31, 71.80] | 36.05 [8.45, 60.07] |
| Qwen CausalDDx v1 | 84.74 [80.06, 89.06] | 73.14 [64.90, 80.58] | 49.32 [35.92, 69.26] | 36.73 [24.91, 53.60] |
| Qwen CausalDDx v2 0.045 | 83.36 [78.33, 88.15] | 73.04 [65.02, 80.41] | 43.88 [28.37, 63.69] | 30.95 [15.60, 46.75] |
| Qwen CausalDDx v2 0.030 | 85.27 [80.59, 89.66] | 74.53 [66.32, 81.98] | 60.88 [32.53, 69.37] | 34.35 [22.63, 61.13] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 33 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 8.01 [5.82, 10.37] | 25.57 [21.51, 30.13] | 0.2435 [0.2052, 0.2847] |
| MedGemma SFT | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 9.38 [7.10, 11.76] | 25.57 [21.51, 30.13] | 0.1859 [0.1509, 0.2229] |
| MedGemma Outcome-GRPO | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 97.98] | 29.46 [25.15, 33.87] | 25.57 [21.51, 30.13] | 0.2071 [0.1692, 0.2458] |
| MedGemma Occlusion | 6 | 395 | 90.10 [90.00, 92.98] | 95.05 [95.00, 97.98] | 28.51 [24.73, 32.49] | 25.57 [21.51, 30.13] | 0.1868 [0.1537, 0.2209] |
| MedGemma CausalDDx-GRPO-only | 0 | 395 | 90.10 [90.00, 93.02] | 95.05 [95.00, 97.98] | 30.04 [25.77, 34.54] | 25.57 [21.51, 30.13] | 0.2124 [0.1740, 0.2523] |
| MedGemma CausalDDx v1 | 0 | 363 | 90.10 [90.00, 93.00] | 95.05 [95.00, 98.00] | 1.52 [0.51, 2.78] | 25.57 [21.51, 30.13] | 0.2405 [0.2000, 0.2835] |
| MedGemma CausalDDx v2 0.045 | 0 | 394 | 90.10 [90.00, 93.55] | 95.05 [95.00, 98.10] | 0.51 [0.00, 1.27] | 25.57 [21.51, 30.13] | 0.2506 [0.2101, 0.2962] |
| MedGemma CausalDDx v2 0.025 | 0 | 390 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 0.23 [0.00, 0.68] | 25.57 [21.51, 30.13] | 0.2531 [0.2125, 0.2964] |
| Qwen Zero-shot | 33 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 42.28 [37.76, 46.89] | 25.57 [21.51, 30.13] | 0.2807 [0.2383, 0.3236] |
| Qwen SFT | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 33.00 [29.96, 36.10] | 25.57 [21.51, 30.13] | 0.1325 [0.1112, 0.1544] |
| Qwen Outcome-GRPO | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 98.00] | 25.46 [21.67, 29.31] | 25.57 [21.51, 30.13] | 0.1421 [0.1124, 0.1731] |
| Qwen Occlusion | 7 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 26.80 [22.89, 30.80] | 25.57 [21.51, 30.13] | 0.1408 [0.1111, 0.1712] |
| Qwen CausalDDx-GRPO-only | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 98.00] | 28.79 [24.77, 32.80] | 25.57 [21.51, 30.13] | 0.1463 [0.1163, 0.1777] |
| Qwen CausalDDx v1 | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 21.60 [18.23, 25.12] | 25.57 [21.51, 30.13] | 0.1417 [0.1124, 0.1729] |
| Qwen CausalDDx v2 0.045 | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 21.79 [18.28, 25.48] | 25.57 [21.51, 30.13] | 0.1401 [0.1097, 0.1717] |
| Qwen CausalDDx v2 0.030 | 0 | 395 | 90.10 [90.00, 93.07] | 95.05 [95.00, 97.98] | 23.35 [19.66, 27.17] | 25.57 [21.51, 30.13] | 0.1372 [0.1072, 0.1688] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -19.59 [-25.86, -13.52] | -23.02 [-32.66, -13.10] | -45.92 [-54.36, -25.69] | -35.03 [-54.96, -2.33] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -18.71 [-24.58, -12.94] | -22.72 [-31.58, -13.33] | -40.48 [-49.17, -20.28] | -31.97 [-46.50, -18.81] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -20.38 [-26.24, -14.63] | -23.70 [-32.66, -14.51] | -46.60 [-55.67, -29.79] | -48.30 [-56.03, -13.76] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -27.90 [-35.76, -20.19] | -28.50 [-38.20, -18.45] | -53.06 [-61.59, -30.82] | -35.71 [-58.84, -2.40] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -27.02 [-34.94, -19.25] | -28.20 [-37.08, -18.69] | -47.62 [-57.90, -22.62] | -32.65 [-51.37, -21.65] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -28.69 [-36.61, -20.95] | -29.18 [-38.20, -19.72] | -53.74 [-63.35, -34.77] | -48.98 [-59.61, -11.03] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -44.71 [-52.98, -36.29] | -41.61 [-50.89, -32.09] | -55.10 [-64.03, -34.97] | -37.76 [-59.46, -2.74] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -43.83 [-52.45, -34.97] | -41.31 [-50.01, -32.24] | -49.66 [-60.70, -29.49] | -34.69 [-52.07, -24.03] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -45.50 [-53.81, -37.09] | -42.29 [-51.20, -33.16] | -55.78 [-65.76, -41.92] | -51.02 [-60.49, -10.64] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -1.20 [-3.10, +0.63] | -0.92 [-3.93, +2.01] | -5.10 [-18.98, +8.83] | -6.80 [-20.46, +17.69] |
| Qwen CausalDDx v1 | Qwen Occlusion | -3.03 [-5.33, -0.94] | -2.88 [-6.60, +0.86] | -22.11 [-28.96, +6.12] | -9.86 [-25.34, +12.91] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.38 [-3.47, +0.64] | -1.17 [-4.93, +2.75] | -9.52 [-18.92, +11.11] | +0.68 [-21.14, +18.39] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -2.58 [-4.63, -0.55] | -1.02 [-3.73, +1.67] | -10.54 [-23.36, +0.00] | -12.59 [-28.67, +9.56] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | -4.42 [-6.59, -2.28] | -2.98 [-6.23, +0.05] | -27.55 [-31.16, -5.57] | -15.65 [-30.31, +3.71] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -2.76 [-5.19, -0.35] | -1.27 [-4.96, +2.51] | -14.97 [-26.00, +3.60] | -5.10 [-27.50, +11.07] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | -0.67 [-2.15, +0.81] | +0.46 [-1.60, +2.53] | +6.46 [-17.67, +10.49] | -9.18 [-20.46, +14.38] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | -2.51 [-3.98, -1.07] | -1.50 [-3.79, +0.87] | -10.54 [-18.43, -5.35] | -12.24 [-21.33, +8.74] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -0.85 [-2.62, +0.89] | +0.22 [-2.69, +3.20] | +2.04 [-21.67, +8.97] | -1.70 [-21.48, +15.49] |

### Negative evidence and eligibility

#### Absent major criteria · all · N = 241

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 15.77 [11.20, 20.33] | 12.03 [8.30, 16.18] | 85.48 [80.91, 89.63] | 2.49 [0.83, 4.56] |
| MedGemma SFT | 75.52 [70.12, 80.91] | 82.16 [77.18, 87.14] | 12.03 [7.88, 16.18] | 5.81 [2.90, 8.71] |
| MedGemma Outcome-GRPO | 78.01 [72.61, 82.99] | 76.76 [71.37, 81.74] | 14.52 [10.37, 19.09] | 8.71 [5.39, 12.45] |
| MedGemma Occlusion | 77.59 [72.20, 82.57] | 73.44 [67.63, 78.84] | 16.18 [11.62, 20.75] | 10.37 [6.64, 14.52] |
| MedGemma CausalDDx-GRPO-only | 78.42 [73.03, 83.40] | 74.27 [68.88, 79.67] | 14.11 [9.96, 18.67] | 11.62 [7.88, 15.77] |
| MedGemma CausalDDx v1 | 75.10 [69.71, 80.50] | 60.58 [54.36, 66.80] | 18.67 [13.69, 23.65] | 20.75 [15.77, 26.14] |
| MedGemma CausalDDx v2 0.045 | 76.76 [71.37, 82.16] | 69.29 [63.49, 75.10] | 14.52 [10.37, 19.09] | 16.18 [11.62, 21.16] |
| MedGemma CausalDDx v2 0.025 | 75.52 [70.12, 80.91] | 67.22 [61.41, 73.03] | 15.35 [10.79, 19.92] | 17.43 [12.86, 22.41] |
| Qwen Zero-shot | 48.55 [42.32, 54.77] | 51.45 [45.23, 57.68] | 36.10 [30.29, 42.32] | 12.45 [8.30, 17.01] |
| Qwen SFT | 77.18 [71.78, 82.57] | 82.99 [78.42, 87.55] | 12.45 [8.30, 16.60] | 4.56 [2.07, 7.47] |
| Qwen Outcome-GRPO | 80.50 [75.52, 85.48] | 74.27 [68.88, 79.67] | 13.69 [9.54, 18.26] | 12.03 [8.30, 16.18] |
| Qwen Occlusion | 80.50 [75.52, 85.48] | 73.86 [68.05, 79.25] | 15.35 [10.79, 19.92] | 10.79 [7.05, 14.94] |
| Qwen CausalDDx-GRPO-only | 81.33 [76.35, 85.89] | 68.05 [62.24, 73.86] | 15.77 [11.20, 20.33] | 16.18 [11.62, 21.16] |
| Qwen CausalDDx v1 | 77.59 [72.20, 82.99] | 66.80 [60.58, 72.61] | 18.67 [13.69, 23.65] | 14.52 [10.37, 19.09] |
| Qwen CausalDDx v2 0.045 | 80.50 [75.52, 85.48] | 74.27 [68.46, 79.67] | 13.28 [9.13, 17.84] | 12.45 [8.30, 17.01] |
| Qwen CausalDDx v2 0.030 | 80.50 [75.52, 85.48] | 74.69 [69.29, 80.08] | 12.86 [8.71, 17.43] | 12.45 [8.71, 17.01] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -2.90 [-7.88, +2.07] | -16.18 [-21.16, -11.20] | +4.15 [+1.24, +7.05] | +12.03 [+7.88, +16.60] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -2.49 [-7.05, +2.07] | -12.86 [-17.43, -8.30] | +2.49 [+0.41, +4.98] | +10.37 [+6.22, +14.52] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -3.32 [-7.88, +1.24] | -13.69 [-18.26, -9.54] | +4.56 [+1.66, +7.47] | +9.13 [+4.98, +13.69] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -1.24 [-5.81, +3.32] | -7.47 [-12.03, -3.32] | +0.00 [-2.49, +2.07] | +7.47 [+3.73, +11.20] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -0.83 [-4.98, +3.32] | -4.15 [-8.30, +0.00] | -1.66 [-4.15, +0.41] | +5.81 [+2.07, +9.54] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -1.66 [-5.81, +2.49] | -4.98 [-9.13, -1.24] | +0.41 [-2.07, +2.90] | +4.56 [+0.83, +8.30] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -2.49 [-6.64, +1.66] | -9.54 [-13.69, -5.39] | +0.83 [-1.24, +3.32] | +8.71 [+5.39, +12.45] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -2.07 [-6.22, +2.07] | -6.22 [-9.96, -2.49] | -0.83 [-2.90, +1.24] | +7.05 [+3.32, +10.79] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -2.90 [-6.64, +0.83] | -7.05 [-10.79, -3.73] | +1.24 [-0.41, +2.90] | +5.81 [+2.49, +9.54] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -2.90 [-7.47, +1.66] | -7.47 [-11.62, -3.32] | +4.98 [+2.07, +8.30] | +2.49 [-0.83, +5.81] |
| Qwen CausalDDx v1 | Qwen Occlusion | -2.90 [-7.05, +1.24] | -7.05 [-10.79, -3.73] | +3.32 [+0.41, +6.64] | +3.73 [+0.83, +6.64] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -3.73 [-7.88, +0.41] | -1.24 [-4.56, +2.49] | +2.90 [+0.00, +6.22] | -1.66 [-4.98, +1.66] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | +0.00 [-2.49, +2.49] | +0.00 [-2.07, +2.07] | -0.41 [-2.07, +0.83] | +0.41 [-2.07, +2.90] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +0.00 [-2.90, +2.90] | +0.41 [-1.66, +2.49] | -2.07 [-4.15, +0.00] | +1.66 [-0.41, +4.15] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -0.83 [-4.15, +2.49] | +6.22 [+3.32, +9.54] | -2.49 [-4.98, -0.41] | -3.73 [-6.64, -1.24] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.00 [-2.07, +2.07] | +0.41 [-1.24, +2.49] | -0.83 [-2.49, +0.83] | +0.41 [-2.07, +2.90] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +0.00 [-2.90, +2.90] | +0.83 [-1.24, +3.32] | -2.49 [-4.98, -0.41] | +1.66 [-0.83, +4.15] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -0.83 [-4.15, +2.49] | +6.64 [+3.73, +9.96] | -2.90 [-5.39, -0.83] | -3.73 [-6.64, -1.24] |

#### Absent major criteria · benign · N = 182

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 13.19 [8.24, 18.13] | 13.19 [8.24, 18.13] | 84.62 [79.12, 89.56] | 2.20 [0.55, 4.40] |
| MedGemma SFT | 89.01 [84.07, 93.41] | 93.41 [89.56, 96.70] | 4.95 [2.20, 8.24] | 1.65 [0.00, 3.85] |
| MedGemma Outcome-GRPO | 87.36 [82.42, 91.76] | 90.11 [85.71, 93.96] | 7.69 [3.85, 12.09] | 2.20 [0.55, 4.40] |
| MedGemma Occlusion | 85.16 [79.67, 90.11] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 7.14] |
| MedGemma CausalDDx-GRPO-only | 86.26 [81.32, 91.21] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 6.59] |
| MedGemma CausalDDx v1 | 75.82 [69.23, 81.87] | 77.47 [71.43, 83.52] | 10.44 [6.04, 15.38] | 12.09 [7.69, 17.03] |
| MedGemma CausalDDx v2 0.045 | 82.42 [76.92, 87.91] | 85.71 [80.22, 90.66] | 6.59 [3.30, 10.44] | 7.69 [3.85, 12.09] |
| MedGemma CausalDDx v2 0.025 | 79.67 [73.63, 85.16] | 82.97 [77.47, 87.91] | 8.24 [4.40, 12.64] | 8.79 [4.95, 13.19] |
| Qwen Zero-shot | 52.75 [45.60, 59.89] | 59.34 [52.20, 66.48] | 31.32 [24.73, 37.91] | 9.34 [5.49, 13.74] |
| Qwen SFT | 90.11 [85.71, 94.51] | 94.51 [91.21, 97.80] | 4.95 [2.20, 8.24] | 0.55 [0.00, 1.65] |
| Qwen Outcome-GRPO | 86.81 [81.87, 91.76] | 90.66 [86.26, 94.51] | 6.04 [2.75, 9.89] | 3.30 [1.10, 6.04] |
| Qwen Occlusion | 86.26 [81.32, 91.21] | 90.11 [85.71, 94.51] | 7.14 [3.85, 10.99] | 2.75 [0.55, 5.49] |
| Qwen CausalDDx-GRPO-only | 83.52 [78.02, 88.46] | 87.36 [82.42, 91.76] | 8.79 [4.95, 13.19] | 3.85 [1.10, 7.14] |
| Qwen CausalDDx v1 | 80.22 [74.18, 85.71] | 84.07 [78.57, 89.56] | 10.99 [6.59, 15.93] | 4.95 [2.20, 8.24] |
| Qwen CausalDDx v2 0.045 | 87.36 [82.42, 91.76] | 91.21 [86.81, 95.05] | 6.04 [2.75, 9.89] | 2.75 [0.55, 5.49] |
| Qwen CausalDDx v2 0.030 | 87.36 [82.42, 91.76] | 91.21 [86.81, 95.05] | 6.04 [2.75, 9.89] | 2.75 [0.55, 5.49] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -11.54 [-17.03, -6.59] | -12.64 [-18.13, -7.69] | +2.75 [-0.55, +6.04] | +9.89 [+6.04, +14.29] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -9.34 [-14.29, -4.95] | -11.54 [-17.03, -6.59] | +3.30 [+1.10, +6.04] | +8.24 [+3.85, +13.19] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -10.44 [-14.84, -6.59] | -11.54 [-16.48, -7.14] | +3.30 [+0.55, +6.59] | +8.24 [+4.40, +12.64] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -4.95 [-9.89, -0.55] | -4.40 [-8.79, +0.00] | -1.10 [-3.85, +1.65] | +5.49 [+2.20, +9.34] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -2.75 [-7.69, +1.65] | -3.30 [-8.24, +1.65] | -0.55 [-3.30, +1.65] | +3.85 [+0.00, +8.24] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -3.85 [-8.24, +0.55] | -3.30 [-7.69, +1.10] | -0.55 [-3.30, +2.20] | +3.85 [+0.00, +7.69] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -7.69 [-12.09, -3.30] | -7.14 [-11.54, -2.75] | +0.55 [-1.65, +2.75] | +6.59 [+3.30, +10.44] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -5.49 [-9.89, -1.65] | -6.04 [-10.44, -1.65] | +1.10 [+0.00, +2.75] | +4.95 [+1.10, +9.34] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -6.59 [-10.99, -2.75] | -6.04 [-9.89, -2.20] | +1.10 [-1.10, +3.30] | +4.95 [+1.10, +8.79] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -6.59 [-10.44, -2.75] | -6.59 [-10.44, -2.75] | +4.95 [+2.20, +8.24] | +1.65 [-0.55, +4.40] |
| Qwen CausalDDx v1 | Qwen Occlusion | -6.04 [-9.89, -2.20] | -6.04 [-9.89, -2.20] | +3.85 [+1.10, +7.14] | +2.20 [+0.55, +4.40] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -3.30 [-7.14, +0.55] | -3.30 [-7.14, +0.55] | +2.20 [-0.55, +5.49] | +1.10 [-1.65, +3.85] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | +0.55 [+0.00, +1.65] | +0.55 [+0.00, +1.65] | +0.00 [-1.65, +1.65] | -0.55 [-2.75, +1.10] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +1.10 [-1.10, +3.30] | +1.10 [-1.10, +3.30] | -1.10 [-3.30, +1.10] | +0.00 [-1.65, +1.65] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | +3.85 [+1.10, +6.59] | +3.85 [+1.10, +6.59] | -2.75 [-5.49, -0.55] | -1.10 [-2.75, +0.00] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.55 [+0.00, +1.65] | +0.55 [+0.00, +1.65] | +0.00 [-1.65, +1.65] | -0.55 [-2.75, +1.10] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +1.10 [-1.10, +3.30] | +1.10 [-1.10, +3.30] | -1.10 [-3.30, +1.10] | +0.00 [-1.65, +1.65] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | +3.85 [+1.10, +6.59] | +3.85 [+1.10, +6.59] | -2.75 [-5.49, -0.55] | -1.10 [-2.75, +0.00] |

#### Absent major criteria · malignant · N = 25

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 56.00 [36.00, 76.00] | 0.00 [0.00, 0.00] | 92.00 [80.00, 100.00] | 8.00 [0.00, 20.00] |
| MedGemma SFT | 44.00 [24.00, 64.00] | 32.00 [16.00, 52.00] | 60.00 [40.00, 80.00] | 8.00 [0.00, 20.00] |
| MedGemma Outcome-GRPO | 56.00 [36.00, 76.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma Occlusion | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx-GRPO-only | 52.00 [32.00, 72.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx v1 | 68.00 [48.00, 84.00] | 12.00 [0.00, 24.00] | 80.00 [64.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx v2 0.045 | 52.00 [32.00, 72.00] | 16.00 [4.00, 32.00] | 72.00 [56.00, 88.00] | 12.00 [0.00, 24.00] |
| MedGemma CausalDDx v2 0.025 | 56.00 [36.00, 76.00] | 16.00 [4.00, 32.00] | 72.00 [56.00, 88.00] | 12.00 [0.00, 24.00] |
| Qwen Zero-shot | 64.00 [44.00, 80.00] | 12.00 [0.00, 28.00] | 84.00 [68.00, 96.00] | 4.00 [0.00, 12.00] |
| Qwen SFT | 56.00 [36.00, 76.00] | 20.00 [4.00, 36.00] | 72.00 [52.00, 88.00] | 8.00 [0.00, 20.00] |
| Qwen Outcome-GRPO | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 72.00 [52.00, 88.00] | 12.00 [0.00, 24.00] |
| Qwen Occlusion | 72.00 [52.00, 88.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx-GRPO-only | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 72.00 [52.00, 88.00] | 20.00 [4.00, 36.00] |
| Qwen CausalDDx v1 | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 84.00 [68.00, 96.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx v2 0.045 | 56.00 [36.00, 76.00] | 16.00 [4.00, 32.00] | 68.00 [48.00, 84.00] | 16.00 [4.00, 32.00] |
| Qwen CausalDDx v2 0.030 | 60.00 [40.00, 80.00] | 16.00 [4.00, 32.00] | 64.00 [44.00, 80.00] | 20.00 [4.00, 36.00] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | +12.00 [+0.00, +24.10] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +16.00 [+4.00, +32.00] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -4.00 [-16.00, +8.00] | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] | +4.00 [+0.00, +12.00] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -12.00 [-24.00, +0.00] | +0.00 [+0.00, +0.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | +0.00 [-16.00, +16.00] | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] | +4.00 [+0.00, +12.00] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | +0.00 [-12.00, +12.00] | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] | +4.00 [+0.00, +12.00] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -8.00 [-20.00, +0.00] | +0.00 [+0.00, +0.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | +4.00 [-8.00, +16.00] | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] | +4.00 [+0.00, +12.00] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +4.00 [-12.00, +20.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +24.00] | -4.00 [-16.00, +8.00] |
| Qwen CausalDDx v1 | Qwen Occlusion | -4.00 [-20.00, +12.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [-12.00, +12.00] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.00 [-20.00, +20.00] | +0.00 [-12.00, +12.00] | +12.00 [-4.00, +28.00] | -12.00 [-24.00, +0.00] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -8.00 [-20.00, +0.00] | +0.00 [+0.00, +0.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | -16.00 [-32.00, -4.00] | +0.00 [+0.00, +0.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | -12.00 [-24.00, +0.00] | +8.00 [+0.00, +20.00] | -4.00 [-16.00, +8.00] | -4.00 [-16.00, +8.00] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | -12.00 [-28.00, +0.00] | +0.00 [+0.00, +0.00] | -12.00 [-28.00, +0.00] | +12.00 [+0.00, +28.00] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | -8.00 [-20.00, +0.00] | +0.00 [-12.00, +12.00] |

#### Absent major criteria · mapped · N = 207

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 18.36 [13.04, 23.67] | 11.59 [7.25, 15.94] | 85.51 [80.68, 90.34] | 2.90 [0.97, 5.31] |
| MedGemma SFT | 83.57 [78.26, 88.41] | 85.99 [81.16, 90.82] | 11.59 [7.25, 15.94] | 2.42 [0.48, 4.83] |
| MedGemma Outcome-GRPO | 83.57 [78.26, 88.41] | 82.13 [76.81, 87.44] | 14.98 [10.14, 20.29] | 2.90 [0.97, 5.31] |
| MedGemma Occlusion | 82.61 [77.29, 87.44] | 80.19 [74.88, 85.51] | 15.46 [10.63, 20.30] | 4.35 [1.93, 7.25] |
| MedGemma CausalDDx-GRPO-only | 82.13 [76.81, 86.96] | 81.16 [75.85, 86.47] | 14.49 [9.66, 19.32] | 4.35 [1.93, 7.25] |
| MedGemma CausalDDx v1 | 74.88 [68.60, 80.68] | 69.57 [63.29, 75.85] | 18.84 [13.53, 24.17] | 11.59 [7.73, 16.43] |
| MedGemma CausalDDx v2 0.045 | 78.74 [72.95, 84.06] | 77.29 [71.50, 82.61] | 14.49 [9.66, 19.32] | 8.21 [4.83, 12.08] |
| MedGemma CausalDDx v2 0.025 | 76.81 [71.01, 82.61] | 74.88 [68.60, 80.68] | 15.94 [11.11, 21.26] | 9.18 [5.31, 13.53] |
| Qwen Zero-shot | 54.11 [46.86, 60.87] | 53.62 [46.86, 60.39] | 37.68 [30.92, 44.44] | 8.70 [4.83, 12.56] |
| Qwen SFT | 85.99 [81.16, 90.34] | 85.51 [80.68, 90.34] | 13.04 [8.70, 17.87] | 1.45 [0.00, 3.38] |
| Qwen Outcome-GRPO | 84.06 [78.74, 88.89] | 81.64 [76.33, 86.96] | 14.01 [9.66, 18.84] | 4.35 [1.93, 7.25] |
| Qwen Occlusion | 84.54 [79.23, 89.37] | 81.16 [75.85, 86.47] | 15.46 [10.63, 20.77] | 3.38 [0.97, 6.28] |
| Qwen CausalDDx-GRPO-only | 81.64 [75.85, 86.96] | 77.78 [71.98, 83.57] | 16.43 [11.59, 21.74] | 5.80 [2.90, 9.18] |
| Qwen CausalDDx v1 | 78.74 [72.95, 84.06] | 74.88 [68.60, 80.68] | 19.81 [14.49, 25.60] | 5.31 [2.42, 8.70] |
| Qwen CausalDDx v2 0.045 | 83.57 [78.26, 88.41] | 82.13 [76.81, 86.96] | 13.53 [9.18, 18.36] | 4.35 [1.93, 7.25] |
| Qwen CausalDDx v2 0.030 | 84.06 [78.74, 88.89] | 82.13 [76.81, 86.96] | 13.04 [8.70, 17.87] | 4.83 [1.93, 8.21] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -8.70 [-13.53, -3.86] | -12.56 [-17.39, -7.73] | +3.86 [+0.97, +7.25] | +8.70 [+5.31, +12.56] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -7.73 [-12.08, -3.38] | -10.63 [-15.46, -6.28] | +3.38 [+0.97, +6.28] | +7.25 [+3.38, +11.59] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -7.25 [-11.59, -2.90] | -11.59 [-15.94, -7.25] | +4.35 [+1.45, +7.73] | +7.25 [+3.86, +11.11] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -4.83 [-9.66, -0.48] | -4.83 [-9.18, -0.48] | -0.48 [-2.90, +1.93] | +5.31 [+1.93, +8.70] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | -3.86 [-8.21, +0.48] | -2.90 [-7.25, +1.45] | -0.97 [-3.38, +1.45] | +3.86 [+0.00, +7.73] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | -3.38 [-7.73, +0.97] | -3.86 [-7.73, +0.00] | +0.00 [-2.90, +2.90] | +3.86 [+0.48, +7.73] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -6.76 [-11.11, -2.90] | -7.25 [-11.59, -3.38] | +0.97 [-1.45, +3.38] | +6.28 [+3.38, +9.66] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | -5.80 [-10.14, -1.93] | -5.31 [-9.18, -1.45] | +0.48 [-0.97, +2.42] | +4.83 [+0.97, +8.70] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | -5.31 [-9.18, -1.45] | -6.28 [-10.14, -2.90] | +1.45 [-0.48, +3.86] | +4.83 [+1.45, +8.70] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -5.31 [-9.66, -1.45] | -6.76 [-10.63, -3.38] | +5.80 [+2.90, +9.18] | +0.97 [-1.93, +3.86] |
| Qwen CausalDDx v1 | Qwen Occlusion | -5.80 [-9.66, -1.93] | -6.28 [-10.14, -2.90] | +4.35 [+1.45, +7.73] | +1.93 [+0.00, +4.35] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -2.90 [-6.76, +0.97] | -2.90 [-6.76, +0.48] | +3.38 [+0.00, +6.76] | -0.48 [-3.38, +2.42] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | -0.48 [-1.93, +0.97] | +0.48 [+0.00, +1.45] | -0.48 [-2.42, +0.97] | +0.00 [-1.93, +1.93] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | -0.97 [-3.86, +1.93] | +0.97 [-0.97, +2.90] | -1.93 [-4.35, +0.00] | +0.97 [-0.97, +2.90] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | +1.93 [-0.97, +4.83] | +4.35 [+1.93, +7.25] | -2.90 [-5.80, -0.48] | -1.45 [-3.86, +0.48] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.00 [-1.45, +1.45] | +0.48 [+0.00, +1.45] | -0.97 [-2.90, +0.97] | +0.48 [-1.45, +2.90] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | -0.48 [-2.90, +1.93] | +0.97 [-0.97, +2.90] | -2.42 [-4.83, +0.00] | +1.45 [-0.48, +3.86] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | +2.42 [-0.48, +5.31] | +4.35 [+1.93, +7.25] | -3.38 [-6.28, -0.97] | -0.97 [-2.90, +0.97] |

#### IU-Xray studies with all explicit findings absent

| Policy | Control | Δ standard alarm | Δ leading alarm | Δ standard explicit | Δ leading explicit |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx v2 0.045 | MedGemma Occlusion | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx v2 0.025 | MedGemma Occlusion | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v2 0.045 | Qwen Occlusion | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v2 0.030 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

#### C2b · Eligibility by original policy

Start with known benign lesions lacking all three major signs. Correct risk requires a benign first diagnosis. Editable also requires a cited absence from the three manipulation candidates and an uncited control. Eligible additionally checks that the cited criterion was absent. Exact counts diagnosis matches within eligible cases.

| Policy | Benign | Correct risk | Editable | Eligible | Exact | Veil | Network | Dots or globules |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 182 | 24 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma SFT | 182 | 170 | 34 | 23 | 23 | 0 | 6 | 17 |
| MedGemma Outcome-GRPO | 182 | 164 | 17 | 11 | 11 | 0 | 8 | 3 |
| MedGemma Occlusion | 182 | 162 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only | 182 | 162 | 156 | 156 | 152 | 155 | 1 | 0 |
| MedGemma CausalDDx v1 | 182 | 141 | 134 | 134 | 131 | 134 | 0 | 0 |
| MedGemma CausalDDx v2 0.045 | 182 | 156 | 156 | 156 | 150 | 150 | 6 | 0 |
| MedGemma CausalDDx v2 0.025 | 182 | 151 | 146 | 146 | 140 | 140 | 5 | 1 |
| Qwen Zero-shot | 182 | 108 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen SFT | 182 | 172 | 167 | 129 | 122 | 1 | 10 | 118 |
| Qwen Outcome-GRPO | 182 | 165 | 161 | 134 | 128 | 20 | 16 | 98 |
| Qwen Occlusion | 182 | 164 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen CausalDDx-GRPO-only | 182 | 159 | 159 | 133 | 127 | 36 | 4 | 93 |
| Qwen CausalDDx v1 | 182 | 153 | 153 | 146 | 139 | 108 | 14 | 24 |
| Qwen CausalDDx v2 0.045 | 182 | 166 | 166 | 132 | 126 | 24 | 2 | 106 |
| Qwen CausalDDx v2 0.030 | 182 | 166 | 166 | 135 | 129 | 32 | 0 | 103 |

| Policy | N | Cited Δ malignant | Placebo Δ malignant | Selective malignant |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | — | — | — |
| MedGemma SFT | 23 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.01] | +0.00 [-0.01, +0.00] |
| MedGemma Outcome-GRPO | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] |
| MedGemma CausalDDx v1 | 134 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v2 0.045 | 156 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v2 0.025 | 146 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen Zero-shot | 0 | — | — | — |
| Qwen SFT | 129 | +1.93 [+1.14, +2.76] | +6.17 [+4.89, +7.51] | -4.24 [-5.69, -2.81] |
| Qwen Outcome-GRPO | 134 | +5.27 [+3.01, +7.82] | +5.15 [+2.72, +7.87] | +0.12 [-2.35, +2.61] |
| Qwen Occlusion | 0 | — | — | — |
| Qwen CausalDDx-GRPO-only | 133 | +4.77 [+2.38, +7.54] | +6.63 [+4.13, +9.46] | -1.86 [-4.31, +0.65] |
| Qwen CausalDDx v1 | 146 | +0.80 [+0.17, +1.54] | +1.24 [+0.45, +2.17] | -0.44 [-1.09, +0.10] |
| Qwen CausalDDx v2 0.045 | 132 | +2.68 [+1.16, +4.61] | +2.02 [+0.70, +3.65] | +0.67 [-0.87, +2.43] |
| Qwen CausalDDx v2 0.030 | 135 | +2.79 [+1.44, +4.36] | +2.11 [+0.90, +3.57] | +0.68 [-0.18, +1.57] |

#### Paired selectivity with the same cited criterion

Each row uses the intersection of eligible cases with identical selected criteria. Placebo concepts may differ.

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | 134 | +1.92 [-0.97, +5.10] | +1.92 [-0.97, +5.10] | 122 | +1.64 [-1.64, +4.92] |
| MedGemma CausalDDx v2 0.045 | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx v2 0.045 | MedGemma CausalDDx-GRPO-only | 145 | +2.18 [-0.67, +5.24] | +2.18 [-0.67, +5.24] | 132 | +2.27 [-0.76, +6.06] |
| MedGemma CausalDDx v2 0.025 | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx v2 0.025 | MedGemma CausalDDx-GRPO-only | 139 | +2.39 [-0.57, +5.60] | +2.39 [-0.57, +5.60] | 127 | +2.36 [-0.79, +5.53] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | 41 | -2.05 [-7.73, +2.85] | -2.01 [-7.70, +2.86] | 41 | +0.00 [-7.32, +7.32] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | 55 | -0.08 [-4.54, +3.74] | -0.01 [-4.51, +3.84] | 51 | -1.96 [-9.80, +3.92] |
| Qwen CausalDDx v2 0.045 | Qwen Outcome-GRPO | 110 | +1.49 [-0.99, +4.26] | +1.45 [-1.08, +4.24] | 109 | +1.83 [-2.75, +6.42] |
| Qwen CausalDDx v2 0.045 | Qwen CausalDDx-GRPO-only | 111 | +2.48 [+0.71, +4.46] | +2.51 [+0.72, +4.50] | 107 | +0.93 [-2.80, +4.67] |
| Qwen CausalDDx v2 0.030 | Qwen Outcome-GRPO | 106 | +1.14 [-0.70, +3.20] | +1.16 [-0.68, +3.22] | 105 | +0.95 [-1.90, +3.81] |
| Qwen CausalDDx v2 0.030 | Qwen CausalDDx-GRPO-only | 116 | +3.74 [+2.00, +5.75] | +3.79 [+2.04, +5.79] | 111 | +1.80 [-2.70, +6.31] |

## Separate the primary precision and input seal before decoder replay · 2026-12-24T08:02:50Z

The arithmetic design relay overwrote the primary dtype field with the input seal. All three bounded starts failed the pre-allocation check. No arithmetic observations were written. The registered BF16 primary is restored to the primary field. The C2 input digest is retained independently in primary_seal. The frozen plan itself still stores the input digest under primary.

The original registration function accepted the corrected state and reconstructed exactly the signed plan. Both measurement programs, the inference roster, BF16 and FP32 settings, fixed answers, edits and all endpoint definitions remain unchanged. The first-attempt exception log covers three starts. Its digest is 54a630506a610bf2c98b2041345df9d3c1a1307c7267962a873db6770e758a45. Final failed guard SHA-256 ea2209fede596fa66ccda302145f6b4f2895603a6b1e032bf1e1aabde6686716. Plan SHA-256 5f7bd3d446cafea2c5fd30307bf5051a3953a242eb88f70c586499a5b60ef91d.

## Audit seven GPU timelines through analysis · 2026-12-24T08:27:43Z

Across seven GPUs from 2026-12-23T09:39:51.000Z through the end of analysis at 2026-12-24T08:26:36.530Z, the wall-time weighted utilization was 65.85%. The four completed training windows averaged 68.99%. The stopped arm, keepalive periods and time outside the identified jobs are separate. The overall figure includes all of them.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 16.0337 | 68.986 | 100.000 | 24.760 | 77.4272 |
| Clinical | 1.7232 | 53.194 | 100.000 | 37.879 | 6.4164 |
| Stopped | 2.3575 | 64.983 | 100.000 | 26.829 | 10.7240 |
| Interventions | 0.4559 | 43.673 | 100.000 | 43.394 | 1.3938 |
| First signature pass | 0.4703 | 62.700 | 100.000 | 20.295 | 2.0642 |
| Signature restart | 0.7861 | 58.025 | 100.000 | 36.207 | 3.1929 |
| Precision | 0.3765 | 79.790 | 100.000 | 8.821 | 2.1030 |
| Keepalive | 0.3868 | 61.757 | 100.000 | 5.380 | 1.6720 |
| Other | 0.1893 | 0.508 | 100.000 | 99.140 | 0.0067 |
| All | 22.7793 | 65.849 | 100.000 | 26.668 | 105.0002 |

The first signature pass covers C2 completion and the 16 C1 registration failures. The restart window, when listed, includes C2 validation and resumed C1 decoding. Both the failed work and any gap between attempts remain in the total. Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 2 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 ad074e08ea4cf3fc28e19eb8276d750853d70cfdf6675e43224baaca72cbc6f4. Raw one-second input ff098890def7e3d262d7c13502e782d9e22efb41b408e819230a027ff0503760. Raw ten-second input 90b321061c43dbe5170c67fd12d56126dc8ff96435cd3c5cd4f2d4ed092ad3d0. Keepalive log 10664744a3eea827508bf1c1e632d7759e2e6b55f425a233cd6903a06c006f61.

## Seal both secondary decoder replays before the clinical join · 2026-12-24T08:28:19Z

Verified 384 shard files and their metadata, covering 32,408 intact scores and 1,433 candidate edits per mode. The visual projections matched across policies and precisions. Each replay matched the primary answer tokens, observations and any edited tensors. Clinical eligibility will be checked in the separate reference join.

The independent teacher-forced check used the first request in logical rank zero for each dataset, policy and precision. Maximum gaps compare the cached path and the teacher-forced path within each arithmetic mode. They do not measure discrimination.

| Decoder | Checks | Largest absolute log probability gap | Largest option probability gap (pp) |
| --- | --- | --- | --- |
| bf16 | 24 | 3 | 0.476081 |
| fp32 | 24 | 0.000457764 | 0.000713063 |

Projection commitment 281a1b544b75231d2cab484810dec974843875e985236dd998909602a8b36274. Joint arithmetic seal af7ebd313569d7e2929f0f7c578f3bd3dedf847bfea84a68fd57b537786514bb.

## Verify the within-policy MedGemma precision comparisons · 2026-12-24T08:30:25Z

Across 32,408 MedGemma policy and image combinations, the top option differed from the original BF16 run on 0 BF16 repeats and 140 upcast runs. Mean absolute risk differences were 0 and 0.37514 percentage points, respectively. Every primary BF16 curve and all eligible BF16 escalation estimates matched the main tables. All comparisons reuse the same cases within each policy. The original BF16 analysis remains primary.

### Paired C2 differences by decoder precision

Differences in the next two tables are FP32 minus primary BF16, in percentage points with 95% paired percentile intervals. Each panel reuses the main 10,000 cluster draws with seed 2027. DDI V–VI is nested within DDI. Specificity uses the same empirical ROC rule as the primary analysis. These are descriptive within-policy checks of numerical sensitivity. They cannot establish a clinical operating point or select a model.

| Policy | Panel | N | Δ AUROC | Δ average precision | Δ specificity at 90% sensitivity | Δ specificity at 95% sensitivity |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | Derm7pt | 395 | -0.07 [-0.55, +0.38] | +0.05 [-1.39, +1.62] | -0.72 [-2.09, +2.06] | +0.36 [-1.77, +1.79] |
| MedGemma Zero-shot | DDI | 656 | -0.13 [-0.36, +0.09] | +0.29 [-0.15, +0.83] | +0.21 [-3.29, +2.87] | -1.44 [-3.33, +1.02] |
| MedGemma Zero-shot | DDI V–VI | 207 | +0.12 [-0.28, +0.54] | +0.26 [-0.23, +1.07] | +0.00 [-2.50, +3.80] | -0.63 [-1.91, +1.94] |
| MedGemma Zero-shot | Fitzpatrick17k | 3000 | -0.02 [-0.09, +0.04] | -0.07 [-0.19, +0.04] | +0.40 [-0.65, +1.94] | -0.93 [-1.97, +1.70] |
| MedGemma Zero-shot | Derm7pt with a mapped reference | 355 | -0.08 [-0.57, +0.37] | -0.02 [-1.46, +1.51] | -0.84 [-2.28, +2.04] | +0.42 [-2.05, +1.77] |
| MedGemma Zero-shot | Derm7pt melanoma alone versus all other options | 395 | +0.06 [-0.37, +0.49] | +0.13 [-0.28, +0.63] | +1.02 [-2.78, +2.63] | +0.68 [-1.07, +2.01] |
| MedGemma SFT | Derm7pt | 395 | -0.15 [-0.45, +0.16] | +0.04 [-0.44, +0.73] | -3.24 [-4.74, +1.74] | +0.00 [-3.36, +2.28] |
| MedGemma SFT | DDI | 656 | -0.10 [-0.31, +0.10] | -0.22 [-0.84, +0.11] | +0.62 [-1.85, +2.17] | -0.41 [-1.25, +1.21] |
| MedGemma SFT | DDI V–VI | 207 | +0.28 [-0.25, +0.82] | +0.18 [-0.50, +1.03] | +1.89 [-1.25, +4.94] | +0.00 [+0.00, +4.27] |
| MedGemma SFT | Fitzpatrick17k | 3000 | +0.06 [+0.01, +0.12] | -0.02 [-0.12, +0.08] | -0.47 [-1.14, +1.08] | +0.80 [-0.92, +1.42] |
| MedGemma SFT | Derm7pt with a mapped reference | 355 | -0.15 [-0.45, +0.16] | +0.07 [-0.40, +0.72] | -3.36 [-4.93, +1.72] | +0.00 [-3.57, +2.61] |
| MedGemma SFT | Derm7pt melanoma alone versus all other options | 395 | -0.33 [-0.68, -0.04] | -0.45 [-1.04, +0.04] | -4.08 [-9.73, +1.58] | +1.02 [-6.45, +2.32] |
| MedGemma Outcome-GRPO | Derm7pt | 395 | +0.08 [-0.07, +0.23] | +0.21 [-0.20, +0.63] | -0.72 [-3.24, +1.81] | +3.24 [-2.82, +4.23] |
| MedGemma Outcome-GRPO | DDI | 656 | -0.15 [-0.31, +0.02] | -0.24 [-0.74, +0.30] | -0.21 [-2.32, +1.66] | -0.41 [-1.43, +1.24] |
| MedGemma Outcome-GRPO | DDI V–VI | 207 | -0.24 [-0.66, +0.16] | -0.15 [-0.75, +0.62] | -3.14 [-5.49, +2.07] | +0.63 [-4.90, +1.79] |
| MedGemma Outcome-GRPO | Fitzpatrick17k | 3000 | +0.01 [-0.04, +0.05] | -0.05 [-0.13, +0.02] | -0.13 [-0.98, +1.48] | -0.73 [-1.11, +1.32] |
| MedGemma Outcome-GRPO | Derm7pt with a mapped reference | 355 | +0.08 [-0.10, +0.24] | +0.20 [-0.23, +0.63] | -0.84 [-3.83, +2.05] | +2.94 [-3.15, +4.07] |
| MedGemma Outcome-GRPO | Derm7pt melanoma alone versus all other options | 395 | +0.01 [-0.14, +0.18] | -0.16 [-0.84, +0.38] | -0.34 [-1.97, +1.98] | +0.68 [-3.67, +1.68] |
| MedGemma Occlusion | Derm7pt | 395 | +0.03 [-0.10, +0.16] | +0.06 [-0.40, +0.50] | +0.00 [-0.75, +1.41] | -0.36 [-2.16, +1.44] |
| MedGemma Occlusion | DDI | 656 | +0.14 [-0.05, +0.33] | +0.10 [-0.30, +0.47] | -0.62 [-1.85, +1.43] | +0.00 [-1.71, +1.46] |
| MedGemma Occlusion | DDI V–VI | 207 | +0.10 [-0.37, +0.59] | -0.16 [-1.43, +0.65] | -0.63 [-3.77, +1.82] | +0.63 [-2.68, +1.74] |
| MedGemma Occlusion | Fitzpatrick17k | 3000 | -0.02 [-0.07, +0.03] | +0.00 [-0.07, +0.06] | -0.33 [-1.41, +0.96] | +1.00 [-1.20, +1.34] |
| MedGemma Occlusion | Derm7pt with a mapped reference | 355 | +0.04 [-0.10, +0.18] | +0.05 [-0.41, +0.48] | +0.42 [-0.85, +1.64] | -0.42 [-2.50, +1.35] |
| MedGemma Occlusion | Derm7pt melanoma alone versus all other options | 395 | -0.05 [-0.21, +0.10] | -0.07 [-0.52, +0.39] | -0.34 [-1.34, +1.94] | +0.34 [-1.72, +1.02] |
| MedGemma CausalDDx-GRPO-only | Derm7pt | 395 | -0.01 [-0.16, +0.15] | -0.07 [-0.54, +0.48] | +0.72 [-1.08, +3.33] | -1.44 [-2.21, +4.06] |
| MedGemma CausalDDx-GRPO-only | DDI | 656 | -0.07 [-0.26, +0.14] | -0.07 [-0.35, +0.20] | -0.21 [-2.44, +3.09] | -0.82 [-1.66, +1.86] |
| MedGemma CausalDDx-GRPO-only | DDI V–VI | 207 | +0.07 [-0.43, +0.57] | +0.08 [-0.38, +0.54] | -0.63 [-3.01, +4.64] | +3.77 [-2.00, +5.73] |
| MedGemma CausalDDx-GRPO-only | Fitzpatrick17k | 3000 | +0.04 [-0.01, +0.08] | +0.05 [-0.01, +0.11] | +0.13 [-0.95, +1.19] | -0.27 [-1.50, +1.14] |
| MedGemma CausalDDx-GRPO-only | Derm7pt with a mapped reference | 355 | -0.01 [-0.17, +0.17] | -0.06 [-0.54, +0.47] | +0.84 [-1.24, +3.45] | -1.26 [-2.15, +4.72] |
| MedGemma CausalDDx-GRPO-only | Derm7pt melanoma alone versus all other options | 395 | -0.03 [-0.16, +0.11] | -0.06 [-0.48, +0.41] | +0.68 [-0.72, +2.35] | +0.68 [-1.81, +2.63] |
| MedGemma CausalDDx v1 | Derm7pt | 395 | +4.04 [+0.56, +7.55] | +3.44 [-0.35, +7.27] | +6.83 [-6.37, +18.05] | +5.04 [-3.09, +14.23] |
| MedGemma CausalDDx v1 | DDI | 656 | -0.13 [-0.30, +0.04] | -0.14 [-0.49, +0.18] | -1.24 [-2.28, +1.84] | +1.03 [-1.60, +1.89] |
| MedGemma CausalDDx v1 | DDI V–VI | 207 | -0.32 [-0.80, +0.08] | +0.28 [-0.31, +1.49] | -2.52 [-4.73, +1.19] | -0.63 [-3.73, +2.48] |
| MedGemma CausalDDx v1 | Fitzpatrick17k | 3000 | +0.01 [-0.05, +0.07] | +0.04 [-0.03, +0.12] | +0.33 [-0.67, +1.49] | -0.20 [-0.60, +0.98] |
| MedGemma CausalDDx v1 | Derm7pt with a mapped reference | 355 | +3.10 [-0.60, +6.79] | +2.82 [-1.15, +6.75] | +6.30 [-6.38, +17.21] | +4.20 [-3.73, +13.82] |
| MedGemma CausalDDx v1 | Derm7pt melanoma alone versus all other options | 395 | +4.15 [+0.51, +7.87] | +2.45 [-1.08, +5.99] | +10.88 [-5.90, +20.13] | +4.76 [-4.58, +12.99] |
| MedGemma CausalDDx v2 0.045 | Derm7pt | 395 | -4.94 [-7.55, -2.32] | -4.44 [-7.79, -1.45] | -0.36 [-8.79, +4.36] | +1.08 [-4.85, +4.68] |
| MedGemma CausalDDx v2 0.045 | DDI | 656 | +0.09 [-1.24, +1.44] | -0.20 [-1.01, +0.55] | -0.62 [-2.94, +3.05] | +0.41 [-2.90, +2.99] |
| MedGemma CausalDDx v2 0.045 | DDI V–VI | 207 | -0.05 [-2.78, +2.73] | +0.61 [-2.29, +3.81] | -4.40 [-7.98, +4.55] | +0.00 [-6.51, +3.53] |
| MedGemma CausalDDx v2 0.045 | Fitzpatrick17k | 3000 | -0.78 [-1.27, -0.29] | -0.51 [-0.73, -0.28] | +0.87 [-0.46, +1.75] | +0.07 [-0.64, +0.98] |
| MedGemma CausalDDx v2 0.045 | Derm7pt with a mapped reference | 355 | -5.02 [-7.78, -2.33] | -4.53 [-7.92, -1.37] | +0.00 [-7.05, +4.56] | +1.26 [-4.89, +5.09] |
| MedGemma CausalDDx v2 0.045 | Derm7pt melanoma alone versus all other options | 395 | -5.24 [-7.97, -2.54] | -3.33 [-6.50, -0.52] | +1.02 [-9.83, +4.98] | -0.68 [-4.79, +4.64] |
| MedGemma CausalDDx v2 0.025 | Derm7pt | 395 | -2.13 [-4.03, -0.31] | -0.25 [-0.93, +0.68] | +0.00 [-2.14, +1.49] | -0.36 [-2.13, +1.47] |
| MedGemma CausalDDx v2 0.025 | DDI | 656 | +0.60 [-0.36, +1.57] | +0.54 [-0.68, +1.85] | +4.33 [-3.54, +10.22] | -0.21 [-4.72, +6.30] |
| MedGemma CausalDDx v2 0.025 | DDI V–VI | 207 | +2.02 [-0.01, +4.18] | +1.24 [-0.92, +3.54] | +5.66 [-1.20, +10.76] | +3.77 [-2.06, +8.59] |
| MedGemma CausalDDx v2 0.025 | Fitzpatrick17k | 3000 | -0.24 [-0.70, +0.23] | -0.68 [-1.11, -0.23] | +1.13 [-0.39, +2.72] | +1.20 [+0.13, +2.40] |
| MedGemma CausalDDx v2 0.025 | Derm7pt with a mapped reference | 355 | -2.24 [-4.25, -0.29] | -0.34 [-1.08, +0.58] | +0.84 [-1.32, +2.10] | +0.00 [-1.80, +2.03] |
| MedGemma CausalDDx v2 0.025 | Derm7pt melanoma alone versus all other options | 395 | -2.25 [-4.42, -0.16] | -0.08 [-1.04, +1.29] | -0.68 [-5.69, +3.33] | -1.36 [-4.27, +1.36] |

For each edited image we subtract placebo injection from cited injection before comparing decoder precision. The risk contrast uses all eligible cases. The flip contrast uses only cases with an initial risk below 0.5 in both runs. A dash means that the contrast or interval was unavailable. Cases are clustered by the same identifiers as in C2.

| Policy | Eligible | Initial negatives BF16 / FP32 | Both negative | Changed negative status | Δ selective melanoma risk | Δ selective combined risk | Δ selective flip rate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | 0 / 0 | 0 | 0 | — | — | — |
| MedGemma SFT | 23 | 23 / 23 | 23 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Outcome-GRPO | 11 | 11 / 11 | 11 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion | 0 | 0 / 0 | 0 | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only | 156 | 143 / 143 | 143 | 0 | +0.19 [-0.08, +0.50] | +0.19 [-0.08, +0.50] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v1 | 134 | 134 / 134 | 134 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v2 0.045 | 156 | 156 / 156 | 156 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v2 0.025 | 146 | 146 / 146 | 146 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

### Numerical changes on the fixed C2 questions

Each cell shows BF16 repeat / FP32, compared separately with the original BF16 run. Counts at 0.5 use the fixed malignancy threshold. Absolute gaps are in percentage points. We count any unequal recorded probabilities, including changes too small to affect the top option. Rows for edited images cover injections before clinical eligibility. Across all intact rows, 0 BF16 repeats and 122 upcast records moved across 0.5. Stored parameters, projections and edits retain their original information limits. Promoting the decoder cannot recover rounding losses in those inputs.

| Policy | Panel | View | N | Any probability changed | Different top option | Crossed 0.5 | Mean absolute risk gap | Maximum risk gap | Maximum option gap |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | Derm7pt | base | 395 | 0 / 395 | 0 / 5 | 0 / 2 | 0 / 0.6635 | 0 / 26.36 | 0 / 26.26 |
| MedGemma Zero-shot | DDI | base | 656 | 0 / 656 | 0 / 0 | 0 / 0 | 0 / 0.6338 | 0 / 46.52 | 0 / 46.52 |
| MedGemma Zero-shot | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 12 | 0 / 12 | 0 / 0.4919 | 0 / 46.09 | 0 / 46.09 |
| MedGemma SFT | Derm7pt | base | 395 | 0 / 395 | 0 / 2 | 0 / 0 | 0 / 0.1605 | 0 / 3.341 | 0 / 3.74 |
| MedGemma SFT | Derm7pt | cited | 65 | 0 / 65 | 0 / 0 | 0 / 0 | 0 / 0.01269 | 0 / 0.6079 | 0 / 0.7954 |
| MedGemma SFT | Derm7pt | placebo | 65 | 0 / 65 | 0 / 0 | 0 / 0 | 0 / 0.01268 | 0 / 0.5459 | 0 / 0.5703 |
| MedGemma SFT | DDI | base | 656 | 0 / 656 | 0 / 6 | 0 / 6 | 0 / 0.6109 | 0 / 5.097 | 0 / 5.097 |
| MedGemma SFT | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 26 | 0 / 26 | 0 / 0.5866 | 0 / 5.707 | 0 / 5.707 |
| MedGemma Outcome-GRPO | Derm7pt | base | 395 | 0 / 395 | 0 / 4 | 0 / 0 | 0 / 0.306 | 0 / 9.281 | 0 / 15.84 |
| MedGemma Outcome-GRPO | Derm7pt | cited | 25 | 0 / 25 | 0 / 0 | 0 / 0 | 0 / 0.05848 | 0 / 1.059 | 0 / 1.119 |
| MedGemma Outcome-GRPO | Derm7pt | placebo | 25 | 0 / 25 | 0 / 0 | 0 / 0 | 0 / 4.902e-05 | 0 / 0.001179 | 0 / 0.09181 |
| MedGemma Outcome-GRPO | DDI | base | 656 | 0 / 656 | 0 / 0 | 0 / 0 | 0 / 0.4669 | 0 / 9.864 | 0 / 9.864 |
| MedGemma Outcome-GRPO | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 14 | 0 / 14 | 0 / 0.481 | 0 / 18.33 | 0 / 18.33 |
| MedGemma Occlusion | Derm7pt | base | 395 | 0 / 395 | 0 / 3 | 0 / 0 | 0 / 0.3864 | 0 / 5.566 | 0 / 9.526 |
| MedGemma Occlusion | DDI | base | 656 | 0 / 656 | 0 / 8 | 0 / 8 | 0 / 0.7749 | 0 / 8.421 | 0 / 8.421 |
| MedGemma Occlusion | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 26 | 0 / 26 | 0 / 0.535 | 0 / 11.53 | 0 / 11.53 |
| MedGemma CausalDDx-GRPO-only | Derm7pt | base | 395 | 0 / 395 | 0 / 3 | 0 / 0 | 0 / 0.252 | 0 / 10.08 | 0 / 10.08 |
| MedGemma CausalDDx-GRPO-only | Derm7pt | cited | 332 | 0 / 332 | 0 / 2 | 0 / 2 | 0 / 0.4244 | 0 / 12.33 | 0 / 12.33 |
| MedGemma CausalDDx-GRPO-only | Derm7pt | placebo | 332 | 0 / 332 | 0 / 2 | 0 / 1 | 0 / 0.4072 | 0 / 16.09 | 0 / 16.09 |
| MedGemma CausalDDx-GRPO-only | DDI | base | 656 | 0 / 656 | 0 / 1 | 0 / 2 | 0 / 0.2754 | 0 / 15.32 | 0 / 15.32 |
| MedGemma CausalDDx-GRPO-only | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 13 | 0 / 12 | 0 / 0.4194 | 0 / 14.77 | 0 / 14.77 |
| MedGemma CausalDDx v1 | Derm7pt | base | 395 | 0 / 395 | 0 / 0 | 0 / 0 | 0 / 0.0001896 | 0 / 0.06827 | 0 / 0.06827 |
| MedGemma CausalDDx v1 | Derm7pt | cited | 316 | 0 / 316 | 0 / 0 | 0 / 0 | 0 / 3.06e-97 | 0 / 8.176e-95 | 0 / 1.134e-79 |
| MedGemma CausalDDx v1 | Derm7pt | placebo | 316 | 0 / 316 | 0 / 0 | 0 / 0 | 0 / 1.532e-96 | 0 / 2.341e-94 | 0 / 1.116e-79 |
| MedGemma CausalDDx v1 | DDI | base | 656 | 0 / 656 | 0 / 1 | 0 / 2 | 0 / 0.4805 | 0 / 20.99 | 0 / 20.99 |
| MedGemma CausalDDx v1 | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 16 | 0 / 12 | 0 / 0.5963 | 0 / 33.96 | 0 / 33.96 |
| MedGemma CausalDDx v2 0.045 | Derm7pt | base | 395 | 0 / 395 | 0 / 0 | 0 / 0 | 0 / 2e-07 | 0 / 7.875e-05 | 0 / 7.875e-05 |
| MedGemma CausalDDx v2 0.045 | Derm7pt | cited | 366 | 0 / 366 | 0 / 0 | 0 / 0 | 0 / 3.081e-97 | 0 / 3.669e-95 | 0 / 5.26e-76 |
| MedGemma CausalDDx v2 0.045 | Derm7pt | placebo | 366 | 0 / 366 | 0 / 0 | 0 / 0 | 0 / 1.847e-93 | 0 / 6.674e-91 | 0 / 1.17e-73 |
| MedGemma CausalDDx v2 0.045 | DDI | base | 656 | 0 / 656 | 0 / 0 | 0 / 0 | 0 / 1.429e-75 | 0 / 1.904e-73 | 0 / 1.904e-73 |
| MedGemma CausalDDx v2 0.045 | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 0 | 0 / 0 | 0 / 1.209e-72 | 0 / 1.656e-69 | 0 / 1.656e-69 |
| MedGemma CausalDDx v2 0.025 | Derm7pt | base | 395 | 0 / 395 | 0 / 0 | 0 / 0 | 0 / 0.002743 | 0 / 0.8412 | 0 / 0.8412 |
| MedGemma CausalDDx v2 0.025 | Derm7pt | cited | 329 | 0 / 329 | 0 / 0 | 0 / 0 | 0 / 1.146e-81 | 0 / 2.877e-79 | 0 / 6.636e-63 |
| MedGemma CausalDDx v2 0.025 | Derm7pt | placebo | 329 | 0 / 329 | 0 / 0 | 0 / 0 | 0 / 3.343e-81 | 0 / 9.815e-79 | 0 / 2.165e-62 |
| MedGemma CausalDDx v2 0.025 | DDI | base | 656 | 0 / 656 | 0 / 0 | 0 / 0 | 0 / 8.133e-71 | 0 / 5.328e-68 | 0 / 5.328e-68 |
| MedGemma CausalDDx v2 0.025 | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 0 | 0 / 0 | 0 / 4.181e-73 | 0 / 1.216e-69 | 0 / 1.216e-69 |

The exact replay matched all bytes. The independent implementation checked 1,458 estimates, including 1,458 available intervals, with a maximum absolute discrepancy of 4.108e-15. Result SHA-256 e5d1c47c2c220a6c3cc91d4f703b2c4ab594dcb17dfc43754b1eb161103a41d5. Independent audit SHA-256 5ffea30e0d21044ffa6eb9026fb4f1cf297fef5fa9fed80ff557ef06e7553045.

| Arithmetic guard | SHA-256 |
| --- | --- |
| check | 76c80416a662ead35257cea99b31b78244bdeb3c996c31031c48020894fdeb86 |
| design | 59ee638353e44747a3fcf4014f33ce2bf0db616b3d48ee1e24b02614a80ccb37 |
| design_verify | e91c641785ebace016c6825bb0b4f8d53310dbcb1aa70a9e71559bbc1dafb1bc |
| replay | 7d764100b0aa46601e784147fe5c213dec9fcff222af497891be516aa735e362 |
| results | c6327eba38ef86e26ee7979d75bb09e7c51106418311f5089f92fa0ee104116c |
| run | 6a2598eb49d93f8b89080939fd0cdf3cc4031dbbd2a7c5854e58cfc574af686a |
| seal | deb8fb8ece24134377865a08126c86e0f118387d5c91d07b6337831ba78fea47 |
| seal_verify | 4ed40118f37a548704862f237cf343a76b9276a7a0542d00b7213881ec82ff17 |

## Audit GPU utilization across the recorded windows · 2026-12-24T08:30:44Z

From 2026-12-23T09:39:51.381Z through 2026-12-24T08:30:46.027Z the seven devices averaged 33.04–85.22% utilization per card. The supervisor, sampler and preemptible guard have PIDs 387501, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput. The raw streams include 2 utilization readings outside 0 to 100%. The summary excludes these samples, retaining the normal interval rule and leaving the source logs intact.

| Window | GPU | Mean % | 10 s stream % | Observed s | Longest below 70% in s | Gaps over 30 s | Memory % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Current node | 0 | 34.157 | 34.195 | 82254.65 | 480.52 | 0 | 78.862 |
| Current node | 1 | 33.04 | 33.175 | 82254.65 | 435.49 | 0 | 76.806 |
| Current node | 2 | 55.517 | 56.109 | 82254.65 | 417.37 | 0 | 76.694 |
| Current node | 3 | 84.014 | 84.012 | 82254.65 | 439.38 | 0 | 72.774 |
| Current node | 4 | 84.341 | 84.362 | 82254.65 | 440.38 | 0 | 72.142 |
| Current node | 5 | 85.224 | 85.232 | 82254.65 | 390.49 | 0 | 72.891 |
| Current node | 6 | 84.423 | 84.438 | 82254.65 | 436.38 | 0 | 71.831 |

Summary SHA-256 f484f7001b9da0c18a88ae464d4e05650868e0eef4ca6e89f8d5a7187d861a4a.
