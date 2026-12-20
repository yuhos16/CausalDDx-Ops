# TASK-018 · External reference and reader controls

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
