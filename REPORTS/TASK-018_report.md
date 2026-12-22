# TASK-018 · External reference and reader controls

## Unified Canonical Scorecard

### A1 · Training controls on common answered findings

All values are percentages on explicit training annotations with answers from all three readers. The external reader had lower Pos. F1 and Neg. Spec. on each of the three domains. The two local SFT models were trained on these sources. Selective coverage and training exposure preclude conclusions about generalization.

| Training reader | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon Pos. F1 | SkinCon Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | 77.37 | 95.01 | 74.45 | 83.10 | 97.67 | 99.85 |
| MedGemma-4B | 63.10 | 92.44 | 71.92 | 81.15 | 95.35 | 99.55 |
| deepseek-flash | 54.97 | 60.32 | 61.00 | 67.63 | 69.23 | 97.75 |

### A4 · External clinical reference

First answers in percent. Checklist and SkinCon use packed questions. The other panels use raw prompts. Invalid responses count as errors. No endpoint informed training or selection.

| Model | Policy | Derm7pt BAcc | Derm7pt Mal. Sens. | DDI BAcc | DDI Mal. Sens. | DDI V–VI BAcc | DDI V–VI Mal. Sens. | Fitzpatrick17k BAcc | Fitzpatrick17k Mal. Sens. | MedThinkVQA Acc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| deepseek-flash | Zero-shot | 37.17 | 58.42 | 57.37 | 59.06 | 48.53 | 35.42 | 76.57 | 73.27 | 53.33 |

| Model | Policy | Checklist Pos. F1 | Checklist Neg. Spec. | SkinCon all Pos. F1 | SkinCon all Neg. Spec. | SkinCon seen Pos. F1 | SkinCon seen Neg. Spec. | SkinCon unseen Pos. F1 | SkinCon unseen Neg. Spec. | IU-Xray Pos. F1 | IU-Xray Neg. Spec. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| deepseek-flash | Zero-shot | 49.92 | 68.05 | 25.28 | 76.46 | 27.61 | 75.19 | 11.34 | 81.06 | 48.78 | 92.45 |

### A2 · Blind audit

| Backbone | Control | Paired cases | Blind Win Rate (%) | Clinical Score (1–5) | Control score (1–5) |
| --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B | Outcome | 1,939/1,989 | 25.37 [23.52, 27.28] | 3.23 [3.20, 3.25] | 3.13 [3.10, 3.15] |
| Qwen3.5-9B | Occlusion | 1,920/1,989 | 42.14 [40.21, 44.11] | 3.29 [3.27, 3.31] | 3.02 [2.99, 3.05] |
| Qwen3.5-9B | S-Only Ont | 1,922/1,989 | 13.79 [12.28, 15.35] | 3.17 [3.14, 3.19] | 3.15 [3.13, 3.18] |
| MedGemma-4B | Outcome | 1,914/1,989 | 26.18 [24.35, 28.06] | 3.14 [3.11, 3.17] | 3.11 [3.08, 3.13] |
| MedGemma-4B | Occlusion | 1,850/1,989 | 70.16 [68.27, 72.05] | 3.29 [3.26, 3.31] | 2.26 [2.23, 2.29] |

The blinded reader is deepseek-flash. Percentages include ties in the denominator. The four rubric dimensions and both positions receive equal weight within a case. Brackets give 95% case bootstrap intervals. A dash denotes unavailable data. [Paired review, subgroup estimates and coverage](TASK-018_a2_blind_judge.md).

## Engineering log and audit appendix

## Local inventory · 2026-12-20T07:36:26Z

[Feedback 019](../FEEDBACK/019_dispatch_task018_offpeak_deepseek_flash_api.md) requests a separate CPU track under a CNY 280 limit. No clinical image has been transmitted and no paid request has been made. The external processing and billing scope is awaiting direct confirmation in the active session. The local binding study continues independently. A2 also requires a separate final-adapter decision.

The frozen order contains 19,200 prompt groups. Of these, 9,600 are Derm1M prompts with 9,600 distinct training images. The 2,778 explicitly annotated examples are cases. Derm7pt has 341 cases with two views and 680 distinct image paths. SkinCon has 1,968 cases with one image each. IU-Xray has 469 cases with two views and 938 image paths. The selected union contains 13,186 distinct image paths. Preserve jointly labelled views as a single case. The locked clinical SkinCon panel has 646 images and 31,008 questions.

The existing clinical input and validation fingerprints give zero matches to the selected training images by path, byte hash or decoded pixel hash. This check does not use clinical target values. Guard f82b1b9b57baf04d986a98111785241e93f6ff67515065eb3c950eacace55ebf. Local log be39085a2de776a0cd7384a88add6a865f1f76cb36a233654c2592acedf5ced9. No annotation or teacher performance is reported before a verified first response.

## Offline verification · 2026-12-20T07:49:15Z

A fresh read of the 13,186 selected training files agreed with their locked SHA-256 and orientation-corrected RGB fingerprints. Comparison against the validation images and all listed evaluation inputs found no shared path, byte hash or RGB hash. These are exact comparisons. They do not exclude near duplicates or establish permission to send data externally. The MedThinkVQA identifiers refer to views within Parquet, and both single-image and multi-view manifests contribute. Two early local readers stopped on those format differences. The corrected replay covered all sources. The image library issued TIFF and palette warnings on held-out data. Decoding completed without dropping any listed view.

| Source | Views checked | Path matches | File matches | Pixel matches |
| --- | ---: | ---: | ---: | ---: |
| Core files and validation | 19084 | 0 | 0 | 0 |
| MedThinkVQA | 5845 | 0 | 0 | 0 |
| PathVQA | 858 | 0 | 0 | 0 |
| SLAKE | 96 | 0 | 0 | 0 |
| MMMU-Med | 155 | 0 | 0 | 0 |
| MedXpertQA-MM | 2812 | 0 | 0 | 0 |
| OmniMedVQA | 1500 | 0 | 0 | 0 |
| PMC-VQA | 1440 | 0 | 0 | 0 |
| VQA-RAD | 203 | 0 | 0 | 0 |

The [published pricing](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) and [usage schema](https://api-docs.deepseek.com/zh-cn/api/create-chat-completion/) inform the local limits. The tests cover the narrower study windows in Asia/Shanghai, the 280 CNY total, per-module reservations, exact hit and miss billing, response caching, unfinished records, ledger integrity and single-image verification before concurrency. A synthetic transport passed 25 tests. The four full regression runs are listed below. No API key was used in these tests, no live image was submitted and no usage has been billed by this study. External processing remains pending direct approval. A2 also remains separately held. No teacher annotations or external reference estimates are available.

| Cohort | Passed | Log SHA-256 |
| --- | ---: | ---: |
| derm7pt_acl_v1 | 1742 | b0ab9ff641ebfcaa20f94c302ef1a4aa274184d9c3a388d9f7974f00f70a43df |
| derm7pt_v1 | 1741 | fa9c428d51614d07ede9ec6703b14016322681564a4859561028aeffe34f3f30 |
| train_filtered_v1 | 1741 | ba2cf0575732d9fc2f816c79167fcb31bc6d0036188662a033ebedb937593230 |
| original | 1741 | edf9a0f83f0641d72fbd023f19fade924873b093ba7c8b1fad8bb089387d5bb3 |

Revision b049b5de92071e4c56c52f7d787d615d7674a612. Input check cbdd29b8d94a43bb72c6772702fe5f5c7b0477b2950d87eaf8f799d219de6f2b. Complete log 131b94c044b21ca036e84a9754c8ef6812bd4f94d1ae608f4fc7e5b8815f5171. Mock client guard 4ab32baf69712742313e0f979eb5919bdb2aa1e3216d9cf166f23a3d673051ff.

## Local controls · 2026-12-20T07:55:24Z

The [A1 training control table](TASK-018_a1_a4_report.md) covers both frozen readers on 78,012 labelled training findings. Of these, 77,539 had non-tied decisions from both readers. All 16 rows passed an independent check. This is a train-only diagnostic and adds no clinical leaderboard entries. No external requests or charges. Direct approval for external processing remains pending.


## Register the unified endpoint contract · 2026-12-20T08:04:37Z

[Feedback 020](../FEEDBACK/020_unified_metric_contract.md) fixes the primary columns across both backbones. The shared renderer reconstructs 19 endpoints from ten clinical slices and uses the fixed-input decoder effect on common-correct cases. Secondary metrics remain in the audit records. Training order, model selection rules and the frozen v2 manuscript are unchanged. The audit passed all 17 dedicated tests and 1777 ACL regression tests. Code 6ab3b2334fb21119a1326763589b620623273acd. Contract SHA-256 681529184a7e18b98b9c3289fd7c17d0c4f76e3a855d0e7fb0ee035c24479d44.

## External processing authorization · 2026-12-20T08:06:55Z

The project lead confirmed TASK-018 data transfer to DeepSeek and the CNY 280 cumulative ceiling in the active session. The amount includes the single-image verification. Only deepseek-flash is eligible. All workers use the restricted Asia/Shanghai windows and the shared reservation ledger. No image or service credential belongs in Git. A1 must begin with one training view before any parallel traffic. A4 follows A1. A5 depends on the candidate runs, and A2 still requires an explicit final adapter lock. Feedback 020 changed the metric contract only.

## Single-image verification · 2026-12-20T08:08:31Z

One metadata-stripped training JPEG reached deepseek-flash via HTTPS during the approved off-peak window. HTTP 200, JSON structure, the thinking signal and token counts passed. Reopening the signed ledger returned the cached response without a second transmission. Usage was 0 cached tokens, 287 cache misses and 40 generated tokens. The recorded cumulative cost is CNY 0.00044700, including this call. No request was issued at peak pricing. No annotation was inferred from the connectivity check.

The [official price schedule](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/) lists the off-peak rates. We used the [chat completion endpoint](https://api-docs.deepseek.com/zh-cn/api/create-chat-completion/) with image input, thinking enabled and a capped output. The worker uses no tools or provider redirects. Guard 91a1d4fbc31aaa48498b96f501f64f8fff4d21d9d3a27817e5ea5f7126625585. Signed ledger prefix ca82ed14f701dfccd36e6651b9e681bef7326077f75a649e3e40593f545b4b2d over 666 bytes. All images, keys and responses stay out of Git.

## Off-peak accounting through 2026-12-20T16:12:29.785649+08:00

The authenticated ledger contains 237 settled calls including the initial verification. The cumulative settled cost is CNY 1.48229340. At this snapshot 19 open reservations hold at most CNY 20.23424000. These reservations count toward admission limits and do not represent paid usage. Replaying the signed records found zero peak-window reservations. Cumulative settled and outstanding exposure remained within all caps at every ledger event.

| Module | Admitted | Rejected | Cache hit | Cache miss | Output | Settled CNY |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A1 | 256 | 0 | 88320 | 154659 | 331467 | 1.48229340 |

Ledger prefix 4ccc2d144b53348f767ba92c2d446b49e199f6a979c40e6b0d3c842f12e69f30 over 164,365 bytes. Verified at 2026-12-20T08:12:30Z.

The A1 pilot contained four training cases per source. Four of 16 responses reached the 1,536-token ceiling and failed parsing. These remain unscored and were not resubmitted. The batch checks all 16 request IDs against the authenticated cache before processing later cases. Only the completion ceiling changed to 4,096 for the remaining cases. All use low reasoning effort with thinking enabled. The instruction has a numbered list of 45 skin or 13 chest findings. Images are re-encoded to remove metadata, with the longer side capped at 896 pixels. Multiple views belonging to a common training case travel in one request. The prompt omits labels, file names and case identifiers.

## Off-peak accounting through 2026-12-20T16:19:23.218168+08:00

The authenticated ledger contains 1,052 settled calls including the initial verification. The cumulative settled cost is CNY 5.30622460. At this snapshot 17 open reservations hold at most CNY 18.10432000. These reservations count toward admission limits and do not represent paid usage. Replaying the signed records found zero peak-window reservations. Cumulative settled and outstanding exposure remained within all caps at every ledger event.

| Module | Admitted | Rejected | Cache hit | Cache miss | Output | Settled CNY |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A1 | 1069 | 0 | 401280 | 479367 | 1204708 | 5.30622460 |

Ledger prefix 968662eaed67453265c10ac66921936fe6e75a00c5d16eb2774cb38c7717c25a over 711,215 bytes. Verified at 2026-12-20T08:19:23Z.

The first batch stopped after 256 admissions including the smoke test. Of these, 255 had settled. One request lacked verified usage. The signed ledger retains its full CNY 1.06496 reservation, and the continuation never resends that request. The same rule applies to any additional ambiguous transport result. Open reservations include both quarantined calls and active workers. We cannot infer an exact billed amount for a request without usage.

The continuation verifies each deterministic ID against the same ledger. It reuses completed responses and leaves ambiguous or incomplete records missing. The training audit at ab99630820a3594d99256d04262816256c7cc66f reconstructs image payloads locally and checks each authenticated response. Independent of the network runner, its training-only scorer treats missing annotations as abstentions. The 32 dedicated checks and 1809 ACL-cohort regression checks passed. The cache and efficacy audit are pending completion of collection.

## Register the A4 first-answer protocol · 2026-12-20T08:27:57Z

No A4 prediction has been requested. The A1 control replay rebuilt all first 1,000 request IDs and matched the 16 pilot records. One ID in that prefix remains reserved without an authenticated response. The current signed cost snapshot covers 2,408 A1 settlements, including verification, totalling CNY 10.97729776. Open reservations number 17. No peak-window requests. Ledger prefix 4e36141ede1a754f35f961ded57f68041f448e5e0f4fd8b1fb3479a916ceb9d6 over 1,621,642 bytes.

A local construction check reproduced all 39,151 questions in 6,419 requests from frozen manifests. The first local check stopped because the checklist shares the Derm7pt image index. The corrected check verifies equality with that image set and an independent checklist prompt hash. The [official vision limits](https://api-docs.deepseek.com/zh-cn/guides/vision/) allow the observed maximum of 47 views per case and 1,939,753 bytes per request. No view was dropped. The 15 dedicated tests and 1824 ACL regressions passed. Code 85bf97fc35f466802b8989e6f84d470d715b262d.

A4 uses the original raw question after the case views on Derm7pt diagnosis, DDI, Fitzpatrick17k, IU-Xray and MedThinkVQA. It uses numbered original questions with an ordered JSON response list for 395 checklist cases with seven entries each and 646 SkinCon images with 48 entries each. We use the local pixel budget, strip metadata and re-encode JPEGs. Thinking is enabled at low effort with a 4,096-token completion limit. The registered first-answer extractor handles each answer. Invalid, unfinished and missing answers are errors. No corrective model call is allowed.

All ten historical controls are fixed before data collection. For each backbone they are Outcome, S-only, Contrast 0.50, legacy v4 and Step label. Paired estimates use the same cases, 10,000 resamples and seed 2027. The primary comparison uses each local structured first answer. The local raw prompt is an appendix check. The external and local response formats differ, so these are end-to-end comparisons. The external reference cannot be used for model selection.

## A1 · Teacher control audit · 2026-12-20T08:32:16Z

The [three-reader training comparison](TASK-018_a1_a4_report.md) includes all 2,778 labelled training cases. Only 21,093 of 78,012 findings had a signed decision from all three readers. The new table uses this common denominator. The previous two-reader results remain in the engineering appendix. The Derm1M training cache is still being collected.

Cumulative verified cost is CNY 13.98858872 across 3,096 settlements. There are 17 open reservations, including the earlier quarantined call. No peak-window reservations. Ledger prefix b98654841979b063ef56dc98de6bfec1bfc98dd3dda884f3e269b2c98b7c0b39 over 2,083,539 bytes.

## A1 restart reconciliation · 2026-12-20T08:53:02Z

Rechecked the prior signed prefix and all 5,384 cached responses, including the single-image verification. The ledger recorded 5,401 admissions, CNY 23.44340956 settled and CNY 18.10432000 reserved for 17 unresolved requests. Their final charges are unknown. All remain reserved and excluded from resubmission. No peak-window admissions occurred. Ledger SHA-256 6391646b593ffe18ee3812b319d7733c8bf7a7469f1509a58e4b516c848be1a9 over 3,619,605 bytes. A4 follows A1. A5 depends on TASK-017 and A2 awaits a final adapter lock.

## A1 continuation · 2026-12-20T09:00:57Z

The first 5,400 case identities reproduced the exact admitted set. The connectivity check is separate. After 140 additional settlements the first continuation exited at batch18.py line 96 with RuntimeError and guard exit 3. The stop coincided with a feedback digest refresh. The controller files matched on recheck. The new local sync helpers replace the digest list atomically so readers cannot see a partial list. The guarded continuation reused the same image preparation, request IDs, model and ledger. No new verification call was issued.

As of 2026-12-20T17:00:57.024581+08:00, there were 6,027 settled calls including verification, CNY 26.10151380 settled, 40 open reservations including active requests, and CNY 42.59840000 reserved. The 17 prior unresolved requests and 7 further calls without verified usage remain quarantined. No peak-window admissions occurred. Ledger prefix SHA-256 3a62f1f35c33a173bcebfcbe2cd7e9acbf74a31971b36ddc2f0fa2d3795c1353 over 4,057,271 bytes. A2 remains on hold.

## Parallel study audit · 2026-12-20T09:09:44Z

Through 2026-12-20T17:09:43.797796+08:00, A1 has 7,365 verified settlements including the initial connection check, CNY 31.63258164 settled and 40 open reservations including active requests. CNY 42.59840000 remains reserved. No peak-window admissions were found. Ledger prefix bcf4982c7833b337c7af5620b4e0202e87e2674e06d31a2ff8d5a3cad9c38854 over 4,955,565 bytes.

A4 collection is queued behind a complete signed A1 cache replay and reproduction of the training controls. The first-answer archive must pass verification before comparisons with the ten registered policies. External rows are counted independently from the 144 TASK-017 rows. No measured clinical rows are available yet for either new study. A2 remains on hold.

## A1 cache verification · 2026-12-20T10:47:39Z

All 12,378 training cases were accounted for. Of the 9,600 Derm1M cases, 9,108 had a valid response, 8,748 included a positive finding and 8,930 included an explicit negative. There were 38,980 positive and 67,688 negative claims. These counts describe coverage. Derm1M has no paired reference here. The three-reader comparison on 2,778 labelled controls reproduced every prior cell. Invalid responses and omissions supply no polarity. The TASK-017 policies use no external labels.

The authenticated A1 ledger includes 12,354 settlements including the connection check, CNY 52.20318516 settled, 25 unresolved requests and CNY 26.62400000 reserved. There were no peak-window admissions. No unresolved request was retried. Independent reconstruction matched every request and cached row. Cache SHA-256 f5d11e342cf8821841983ef28ea036a751fcff310ceda622a8ce8002d5a9e1f8. Ledger SHA-256 4f98345b22fae05ad9142556b46218536b8d3f6243ff0fccef41f99c522b61cb.

## A4 archive recovery · 2026-12-21T04:40:47Z

The previous job stopped at its format check. The transport attempted to decode ordinary short text as JSON before caching it. Among 111 settled A4 calls, 79 records lack the answer text and three more are incomplete. Missing first answers stay in all denominators as errors, including each constituent question of a packed call. These transport failures limit interpretation of the external reference. No request will be repeated to fill a missing response. No labels were accessed for the repair.

Revision a5d4f6a68685c523fed3c26e68405fb4b35fba4b restricts the JSON verification to the smoke test. All 44 offline gate and replay tests passed. The new 10% format check applies to post-repair traffic. The frozen request map, extraction, charging rules, off-peak lock, A2 hold and cumulative ceiling are unchanged. A4 previously settled CNY 0.56181700. In total CNY 52.76500216 settled and CNY 26.62400000 remained reserved for 25 A1 calls. No peak admissions.

## A4 format review · 2026-12-21T04:47:57Z

The local format alarm fired at 80 invalid first answers out of 750 after repair. All 765 post-repair receipts including the in-flight tail contain a response field and thinking metadata. Among them 34 were incomplete, the remainder completed. The review found unparseable model output as well as generation cutoffs. These are measurement failures. None is a reason to replace a first answer. All 876 paid request IDs remain locked. The cumulative A4 charge was CNY 4.60762840, with zero peak admissions.

Continue the complete frozen panel without modifying a prompt, extractor, generation cap, model or label. Keep reporting every 10% invalid-rate alert. Stop on missing transport metadata or a greater than 10% incomplete-response rate. This separates response transport from the clinical endpoint, which charges all invalid first answers. Record each alert and the original transport limitation in the final audit. A2 remains locked.

## A4 first answers · 2026-12-21T05:24:56Z

Replayed 6,419 requests and 39,151 questions against the authenticated archive. All ten comparisons agree on the same external point estimates. The external response format differs from the local structured first answers. The paired comparisons measure end-to-end performance. A5 requires the candidate runs and A2 remains on hold.

A4 settled CNY 26.25138828 with CNY 0.00000000 reserved. Total settled CNY 78.45457344, total reserved CNY 26.62400000, no peak admissions. Replay SHA-256 1f6295484978e9e99175e1391796b7e35ecd9d40441466a588e2f462cf073cc2. Ledger SHA-256 714c4437caee8d542dc04d1e9fc0c203507b2e49f0f679aa4c87b0ec5dff750f.

## A5 launch · 2026-12-21T12:58:34Z

The independent CPU process admitted 119 unique A5 requests through 2026-12-21T20:57:35.734886+08:00, including any in flight. No peak requests. The module and cumulative limits are CNY 25 and CNY 280 including reservations. A2 remains locked.

We use the four models from FEEDBACK/023, each with 395 Derm7pt, 207 DDI V–VI and 338 IU-Xray cases. All questions with the same IU study and views are grouped. The external reader sees the image views, question and first structured answer only. Audit inputs exclude identifiers, model names and targets. Outcomes are retrospective and do not enter training, branching or vote selection.

Of 12 initial requests, ten returned all five fields and two hit the 2,048-token limit. All 12 were settled once and replayed locally. The two truncated records stay missing. We now use 4,096 tokens after the same first 12 cases in each arm. A response lacking a reasoning trace is also counted as missing. No answer retries. The signed aggregate will include unresolved and incomplete cases separately. Independent replay must match the original input, receipt and signed settlement before a model is reported.

## A5 independent replay · 2026-12-21T13:17:54Z

Verified q9_cfbind_v1. Cumulative coverage is 1/4 arms and 940/3,760 requests. We obtained 898 complete five-field judgments. The 42 missing records include 5 unsettled requests. No peak admissions. A5 consumed CNY 4.75325880. All modules together have CNY 83.20783224 settled and CNY 31.94880000 reserved. See [A5 error analysis](TASK-018_a5_radar.md). No clinical leaderboard entries arise from reader opinions. A2 remains held.

## A5 format review · 2026-12-21T13:21:19Z

The second model's first 54 requests settled once. Five of the first 12 responses hit the shorter 2,048-token limit and two of the next 42 hit 4,096 tokens. The transport and task schema were intact. The operational truncation monitor now tracks the 4,096-token stratum separately starting at 100 receipts. We keep the fixed 12-case stratum and all other incomplete responses in the end-of-arm denominator. Each arm still needs at least 90% usable judgments for release. No change to prompts, outputs, model, budget or case order. No retransmission of settled or uncertain requests. All five unresolved first-arm receipts remain reserved.

## A5 independent replay · 2026-12-21T13:40:34Z

Verified q9_cvc_enh_f015_v1. Cumulative coverage is 2/4 arms and 1,880/3,760 requests. We obtained 1,807 complete five-field judgments. The 73 missing records include 5 unsettled requests. No peak admissions. A5 consumed CNY 9.39184506. All modules together have CNY 87.84641850 settled and CNY 31.94880000 reserved. See [A5 error analysis](TASK-018_a5_radar.md). No clinical leaderboard entries arise from reader opinions. A2 remains held.

## A5 independent replay · 2026-12-21T13:58:53Z

Verified q9_cfbind_g015_v2. Cumulative coverage is 3/4 arms and 2,820/3,760 requests. We obtained 2,724 complete five-field judgments. The 96 missing records include 5 unsettled requests. No peak admissions. A5 consumed CNY 13.80519484. All modules together have CNY 92.25976828 settled and CNY 31.94880000 reserved. See [A5 error analysis](TASK-018_a5_radar.md). No clinical leaderboard entries arise from reader opinions. A2 remains held.

## A5 independent replay · 2026-12-21T16:56:04Z

Verified mg4_cfbind_g015_v2. Cumulative coverage is 4/4 arms and 3,760/3,760 requests. We obtained 3,639 complete five-field judgments. The 121 missing records include 5 unsettled requests. No peak admissions. A5 consumed CNY 18.22272350. All modules together have CNY 96.67729694 settled and CNY 31.94880000 reserved. See [A5 error analysis](TASK-018_a5_radar.md). No clinical leaderboard entries arise from reader opinions. A2 remains held.

## A2 Part 1 · 2026-12-22T22:10:04Z

Authenticated 11,934 of 11,934 scheduled requests. All order pairs were reconciled with their offline commitments. Cumulative TASK-018 settlements total CNY 144.35281532 with CNY 31.94880000 reserved, including all unresolved transmissions. No peak admissions. [Review aggregate estimates and unassessable cases](TASK-018_a2_blind_judge.md).

## A2 Part 2 · 2026-12-22T23:16:29Z

Authenticated 7,956 of 7,956 scheduled requests. All order pairs were reconciled with their offline commitments. Cumulative TASK-018 settlements total CNY 188.48080260 with CNY 31.94880000 reserved, including all unresolved transmissions. No peak admissions. [Review aggregate estimates and unassessable cases](TASK-018_a2_blind_judge.md).
