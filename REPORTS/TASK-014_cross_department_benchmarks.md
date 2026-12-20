# TASK-014 · Transfer across medical specialties

## Locked scope · 2026-12-20T06:46:23Z

All reinforcement learning policies stay fixed at 600 updates. We will compare Qwen3.5-9B and MedGemma-4B at their original weights, supervised initialization, Outcome-GRPO, occlusion-based process control, CausalDDx, S-Only-GRPO and CausalDDx-Enhanced. The two external medical references are HuatuoGPT-Vision-7B and Lingshu-7B. There is no training, model selection, reward adjustment or inference-time voting.

The [prompt specification](../FEEDBACK/015_audit_t012_t013a_and_t014_prompt_prespec.md) was registered on 2026-12-19T13:59:42Z, before any model responses on the five new benchmarks. SHA-256 72839e211c27aec15d70254af460a6521049ff34c876519540943ed118a0c56a. The primary endpoint uses the first greedy answer to the standard raw prompt for every benchmark and model. The separate review table and new ledger rows use this condition. Only VQA-RAD receives a second, structured diagnostic condition for each of the sixteen models. This is a separate first response with a fixed template. No result determines which prompt to use.

The earlier SLAKE and PathVQA results informed the prompt choice. Their ten original policies are available for replay. We will validate the complete two-prompt archives and reuse only their raw generations. We will obtain raw answers for the two external references and all four newly trained policies.

The [matrix expansion](../FEEDBACK/016_address_external_audit_dispatch_task015_before_task014.md) was recorded at 2026-12-19T16:01:31Z before training the four added policies. Its SHA-256 is 14838cbc050ea1cb5d528ce8e3ec156fd22c5111ca61cb974229d6a822b88495. The matched training release is 8b3142861665d06d778649736813587f06d44540de13860c95fcada6dd753ab5. No evaluation score from the five new panels contributed to training or recipe selection. Public documentation, release inventories, schemas and aggregate fields from a local OmniMedVQA source had been examined before this training, including modality and option counts. We claim a prospective comparison of fixed policies only. We cannot claim that all source data were unseen or that pretraining excluded these examples.

For SLAKE and PathVQA, we will verify earlier exact matches and receipts before computing the open-token analyses. The replayed observations come from the earlier study.

### Release inventory

| Benchmark | Publisher | Revision | Files | Bytes |
| --- | --- | ---: | ---: | ---: |
| VQA-RAD | [flaviagiammarino/vqa-rad](https://huggingface.co/datasets/flaviagiammarino/vqa-rad/tree/bcf91e7654fb9d51c8ab6a5b82cacf3fafd2fae9) | bcf91e7654fb9d51c8ab6a5b82cacf3fafd2fae9 | 1 | 10312735 |
| MMMU-Med | [MMMU/MMMU](https://huggingface.co/datasets/MMMU/MMMU/tree/876ce5cb130f7f7e290ce4d9984357737d4db5cf) | 876ce5cb130f7f7e290ce4d9984357737d4db5cf | 5 | 55170814 |
| MedXpertQA-MM | [TsinghuaC3I/MedXpertQA](https://huggingface.co/datasets/TsinghuaC3I/MedXpertQA/tree/7e7c465a68eb2b866926bfa59c8c9d17a8daba65) | 7e7c465a68eb2b866926bfa59c8c9d17a8daba65 | 2 | 519147516 |
| PMC-VQA | [RadGenome/PMC-VQA](https://huggingface.co/datasets/RadGenome/PMC-VQA/tree/b56ae594f794867893143b337b4118a835794647) | b56ae594f794867893143b337b4118a835794647 | 2 | 18945520961 |
| OmniMedVQA | [foreverbeliever/OmniMedVQA](https://huggingface.co/datasets/foreverbeliever/OmniMedVQA/tree/1ba51c28fc0773bdf7efb8396e5bcfd4227e22da) | 1ba51c28fc0773bdf7efb8396e5bcfd4227e22da | 1 | 10698178715 |

The five publisher indices were captured directly from the public Hugging Face API. Every transfer requires the exact registered revision, byte count and Git or LFS identity. If a public connection fails before any response, the job may retrieve those same fixed bytes through hf-mirror.com over verified HTTPS. No credentials are sent and a denial or failed TLS verification does not trigger that route.

The original PMC-VQA URL now redirects to RadGenome. The requested clean split belongs to the first image archive. The MMMU evaluation is limited to the validation split in the five named medical subjects. We exclude development items. MedXpertQA uses only the multimodal test split. Every projected input has a generated ID, question, all choices in source order if applicable, and the ordered image hashes. Labels, anatomical categories, specialties, explanations, difficulty and source identifiers remain outside that projection. The reference join follows sealing of every participating rank.

If the clean PMC split exceeds 2,000 valid questions, we will apportion 2,000 slots proportionally to question form by largest remainder and rank source identifiers with the fixed seed within each group. The OmniMedVQA sample takes at most 500 unique decoded images per requested specialty in seed-based order. The [authors' release table](https://openaccess.thecvf.com/content/CVPR2024/supplemental/Hu_OmniMedVQA_A_New_CVPR_2024_supplemental.pdf) lists Kvasir as restricted. We use only open-access image-question records. We will report zero counts explicitly. A mean over fewer observed specialties will identify its denominator. The [MedXpertQA schema](https://huggingface.co/datasets/TsinghuaC3I/MedXpertQA/blob/main/README.md) distinguishes medical task, question type and body system. The [benchmark description](https://arxiv.org/pdf/2501.18362#page=4) distinguishes specialty board exam sources from separate annotations of task and body system. A specialty breakdown requires explicit specialty labels.

For VQA-RAD the [publisher](https://huggingface.co/datasets/flaviagiammarino/vqa-rad/blob/main/scripts/processing.py) retained the images, questions and answers and copied the JPEGs. We will match them against the inventory of the [original data](https://osf.io/89kps/) after sealing. [Lau et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC6244189/) report chest radiographs, abdominal CT and head CT or MRI. Head scans require an explicit, consistent modality record. Unresolved strata stay in the full denominator.

A CPU rehearsal evaluated all four native processors on placeholder arrays at 1, 2, 7, 16, 39 and 47 views per prompt. All 48 template and processor combinations preserved the expected 896 views across 134,964 visual tokens. The longest fixture used 12,316 prompt tokens. This checks local formatting and visual spans. Real inference must still verify every input and its expanded positions. Rehearsal SHA-256 f9daf5720fd3c4c09514d7c1f8b203484a0be9673eba7e3c94dfc3c94612c568.

### Measurements and uncertainty

Closed short answers use yes/no accuracy and balanced accuracy. Open answers use question-average token recall, as in [Li et al.](https://arxiv.org/pdf/2306.00890), and token F1 in the spirit of [Rajpurkar et al.](https://aclanthology.org/D16-1264/). We use the locked short-answer normalization, whitespace token counts and multiset overlap, retaining negations, numbers and articles. Every supplied choice remains available. The parser accepts a single valid letter, optionally with its matching choice, or a unique exact option. No fallback guesses or answer retries. Unparsed first answers count as errors. A missing reference is recorded separately.

We will report paired CausalDDx differences against each of its four within-family controls. We also register six secondary differences per backbone, comparing CausalDDx-Enhanced with each of those four controls, CausalDDx and S-Only-GRPO. Each estimand receives 10,000 seed-2027 draws of whole image or case clusters. Items sharing any decoded image or an explicit case key form connected groups. A PMC article identifier also joins figures from the same article. We retain the official cohort and a sensitivity analysis excluding all groups connected to a flagged training or development view. We make no claim of patient-level independence. All intervals are pointwise at fixed models and test composition.

A secondary audit will compare the three first-response states of correct, parsed but mismatched, and invalid. For each benchmark and its overlap screen, we will count transitions for the twenty raw within-family comparisons. Only for VQA-RAD, we will also count the twenty structured comparisons and pair structured minus raw exact accuracy for each of the sixteen policies using 10,000 whole-cluster draws. We will show the aggregate, closed and open or multiple-choice subsets when applicable, and the selected OmniMedVQA specialties. We will subtract the destination invalid count from any net shortfall of correct answers and report the positive remainder in questions. This arithmetic describes how much of the observed gap cannot disappear by changing invalid responses alone. Invalid calls remain errors in every estimate. Previous short-answer results were already known. The five additional benchmarks had no generated responses when this analysis was specified.

All 1,933 existing ledger rows remain byte-identical. Prior ledger SHA-256 d8a45a948939a4fc8d88b8ea056502c30d55bb062b2d83713b7daa7a35fb1b34. The 65 existing publication files matched the prior receipt 344dc0aa94dc6421ceffcfc2cb5b70f64fd0ace73dce491e9b69d6421a9357ba. The transfer table receives a separate file. The source validation revision is 98cb2719eaa3cfc1f066228fe3994ce037222eee. Preparation included isolated synthetic cases to exercise missing modalities and unparseable answers. None of their inputs or results can enter the measured cohorts.

## Validate complete MedXpertQA option blocks before inference · 2026-12-20T06:59:15Z

The MedXpertQA-MM test archive passed the publisher integrity checks. The first projection stopped on the choice format before any generation. The old reader interpreted a parenthesized E inside the text of an option as a new choice marker. This affected one of 2,000 questions. The new validation reconstructs the entire ordered options block directly from the five independent option fields and requires exact equality after trimming outer whitespace. All 2,000 blocks matched. There is no answer-based filtering, change to prompt rendering, adapter selection or new sampling rule.

The isolated check included 2,852 views over 2,000 test questions, including 419 multi-image items and up to six views in one question. The release has medical task, body system and question type, with no specialty field. We will report those observed categories. Macro-specialty accuracy is unavailable. The same check reproduced the existing inputs, labels and ID manifests for VQA-RAD and MMMU-Med byte for byte. Preserve both earlier receipts and reissue them with the current reader hash before generation. The first unsuccessful guard and diagnostic remain in the record.

The change passed 37 focused tests, 1,682 tests in the ACL cohort and 1,681 tests plus one expected skip in each other configuration. Initial reader SHA-256 1d4e20fe5ee954cfc0f664da8afd0bbdbb5f2bc08ad1df12fbfd369e5251e88c. Revised reader SHA-256 6d1cfed6b881cbfef9b8355747db8e9ab7af79f2b4c4028abdb0d67c69d4d9c0. Original diagnostic SHA-256 961c1ce5b21231eb595abd0e9b056a05175236b940acd54d2cb75d123a28d34f. Replay log SHA-256 2d032efc6a75cc19818622ae044c8d3af4d9145e6fd367f6d7ccd7a8c9b374b0. Revision ab13f60547e349f41ec2b6281ab2b426af808ab5.

## Defer transfer inference and queue six binding comparisons · 2026-12-20T07:12:53Z

[Feedback 018](../FEEDBACK/018_phase1_core_priority_pause_t014_dispatch_t017.md) changes the scope before generation. Finish the five source checks and retain their manifests for Phase II. The 16-model inference, scoring and draft are on hold pending controller review. There are no new benchmark predictions or scores. The earlier registration remains in the record.

[TASK-017](../TASKS/017_phase1_cfbind_core_method_lock.md) takes priority immediately after the source checks. All six runs use the registered order and seed 2027. Its two scalar controls supersede the corresponding runs in TASK-016 with different ontology and calibration settings. The latter task is deferred, including all replication streams. This directive authorizes no external API use. The 65 earlier manuscript files remain locked.

## Bind the PMC-VQA table and archive by file type · 2026-12-20T07:23:11Z

The PMC-VQA archive and question file both match the publisher hashes. The initial read and an isolated reproduction passed the CSV to the ZIP reader because the release index lists the archive first. The corrected reader requires exactly one CSV and one ZIP and handles either order. Revision 75bf4a4f0b376492825e98041ab85eefd3fd88dd passed both orders and 1,683 tests on the ACL configuration, with 1,682 tests and one expected skip on each other configuration. The diagnostic is 413d6da0b96003c3ee68020f9c07957e8a1c51dc6bc0a71ea524fca53fef8cc0. Four other question projections remain locked. Reissue their receipts under the corrected reader only after checking the identity of every other field. No generation has occurred.

## Verify input and source manifests · 2026-12-20T07:24:47Z

Verified 5 of the five new releases before generation. The source checks retained 6,101 questions. All four base-model layouts matched the frozen local revisions. Implementation 75bf4a4f0b376492825e98041ab85eefd3fd88dd. Model receipt SHA-256 1c34daa06b583fd8739b8749cf2a171e9805603978126448999186c5e2b1eac0.

During the pmc archive transfer, a local range cache fetched pending public HTTPS blocks in reverse order. The publisher checksum applies to the full file before projection. Guard f8399054850057c92470cd6d9f60265d06bc705634b8dbb2c31608ad222d6f55. Cache log 6db01921c3e98ab122aba06dcc40296c30a8cd9e7da763dd8b3f51709e209b1f.

During the omni archive transfer, a local range cache fetched pending public HTTPS blocks in reverse order. The publisher checksum applies to the full file before projection. Guard 6c0653da45255deccb9d1cba90ba74b2e0ce2e8441969ba957174474b4901e18. Cache log 08bda7892f08b9d89e248d3181e28ff95778730ced7ee9fbd0b8ce491c019695.

[VQA-RAD](https://huggingface.co/datasets/flaviagiammarino/vqa-rad/tree/bcf91e7654fb9d51c8ab6a5b82cacf3fafd2fae9) at bcf91e7654fb9d51c8ab6a5b82cacf3fafd2fae9 supplies 451 held-out questions and 203 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 c5616d39eae03fb70342c400617bab87e2d5152e626dec28cbc6a5ec8896461e. Receipt SHA-256 3109b220b9079ede1283b75654ad25f616c1ab11b195a533900d28db1d95eabf.

[MMMU-Med](https://huggingface.co/datasets/MMMU/MMMU/tree/876ce5cb130f7f7e290ce4d9984357737d4db5cf) at 876ce5cb130f7f7e290ce4d9984357737d4db5cf supplies 150 held-out questions and 155 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 72d42e2706f8436dcf11af7d46b2c998e478091465aedc299d4acdfceada9188. Receipt SHA-256 3f74b1ba37f765315ba66fa0370bb8475f32fbef33ac7b1b6ce55a53deccd438.

[MedXpertQA-MM](https://huggingface.co/datasets/TsinghuaC3I/MedXpertQA/tree/7e7c465a68eb2b866926bfa59c8c9d17a8daba65) at 7e7c465a68eb2b866926bfa59c8c9d17a8daba65 supplies 2,000 held-out questions and 2,812 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 414e21a08c0fe9641dd78c52f0d05e5887ec4205d7e04e8f50fdfdff9677d7a1. Receipt SHA-256 c07807705412a7c9d14317476d7ba29f0a69b37f4e5dbb9fb8fb559fbdcc1add.

[PMC-VQA](https://huggingface.co/datasets/RadGenome/PMC-VQA/tree/b56ae594f794867893143b337b4118a835794647) at b56ae594f794867893143b337b4118a835794647 supplies 2,000 held-out questions and 1,440 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 5709b94291747792522df1d8c8fe5d2bb78d36752968e3e8296e876e8dc0b24f. Receipt SHA-256 8c238a127e6c02d1b6751c95e12e44d1957f2be036661c006c6ada7103903488.

OmniMedVQA encountered a transport failure. The retry preserved completed blocks and used byte offsets on the same publisher release. First log 4fff0f44eb9d078641bd2230ef43dab83aaa7278668337d8e627949e45ac7002. Recovery log b9d32abab0e7e1026b3e255e36010120cf9b50ea890e62af2213fa630ae766f3. Guard a872fadc4a9736afdf0f4df5d9a8d376fc17d80991a62bb669ed3141cf67c70e.

[OmniMedVQA](https://huggingface.co/datasets/foreverbeliever/OmniMedVQA/tree/1ba51c28fc0773bdf7efb8396e5bcfd4227e22da) at 1ba51c28fc0773bdf7efb8396e5bcfd4227e22da supplies 1,500 held-out questions and 1,500 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 992d279d196e51bae8001906bc18bfcf4ecd7f47951c95dd389dbc0b9edc77e1. Receipt SHA-256 fd7f1f41ec8e6f34862810fefa014eed6797c696ca88e5b2f462af7c85e70129.

The public archives stay under /225045038/Dataset/medical_vqa. An input identity covers the exact sequence of question IDs and the hash of the projected prompts, choices and views. A byte-hash match checks the encoded image. Each RGB identity represents the orientation-corrected pixel array. The reference hashes commit to the scoring data before predictions, without adding them to model inputs. The counts describe the released subsample and all source filters applied during projection.

### Release totals

| Panel | Questions | Byte hashes | RGB hashes | Views | Multi-image questions | Max views | With choices |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| VQA-RAD | 451 | 203 | 203 | 451 | 0 | 1 | 0 |
| MMMU-Med | 150 | 155 | 155 | 158 | 5 | 3 | 145 |
| MedXpertQA-MM | 2000 | 2812 | 2811 | 2852 | 419 | 6 | 2000 |
| PMC-VQA | 2000 | 1440 | 1440 | 2000 | 0 | 1 | 2000 |
| OmniMedVQA | 1500 | 1500 | 1500 | 1500 | 0 | 1 | 1500 |

### Publisher and acquisition receipts

| Panel | Published file index SHA-256 | Verified release SHA-256 | Projection receipt SHA-256 |
| --- | ---: | ---: | ---: |
| [VQA-RAD](https://huggingface.co/datasets/flaviagiammarino/vqa-rad/tree/bcf91e7654fb9d51c8ab6a5b82cacf3fafd2fae9) | 4fec012d8859243f0e22a5d1485f8cc54986d9def8d371235a3db77d3a910975 | fdca6fbdd74054d5c145e3ec645910c4724cbfed7eff7fcabbd1d4b7461b31be | 3109b220b9079ede1283b75654ad25f616c1ab11b195a533900d28db1d95eabf |
| [MMMU-Med](https://huggingface.co/datasets/MMMU/MMMU/tree/876ce5cb130f7f7e290ce4d9984357737d4db5cf) | e01dc0d8e73cae5db05b88ccbc96b651232786af10656e72e5c7ea13e9bab324 | 8760d6838ffc87cba70e6b37955cf666566ef4cb4bac5f94bec77d880a47c0a8 | 3f74b1ba37f765315ba66fa0370bb8475f32fbef33ac7b1b6ce55a53deccd438 |
| [MedXpertQA-MM](https://huggingface.co/datasets/TsinghuaC3I/MedXpertQA/tree/7e7c465a68eb2b866926bfa59c8c9d17a8daba65) | 1cb59b4f68be811699e250f3e91177014c7abbf26dec9ede866a341f6ed6a082 | cc68645977dd056ec0b27b9e2c6d2c3b6dbc86107e9cb9242b0ebe5b409e8d8b | c07807705412a7c9d14317476d7ba29f0a69b37f4e5dbb9fb8fb559fbdcc1add |
| [PMC-VQA](https://huggingface.co/datasets/RadGenome/PMC-VQA/tree/b56ae594f794867893143b337b4118a835794647) | 769d337e6ddebc757bbae38142769da6ee35ce93181b770ba2854b174e91411e | a59c4d2364a4d76195ce836dc241146268906ed55bd28ff6d3e253ef1a8c191a | 8c238a127e6c02d1b6751c95e12e44d1957f2be036661c006c6ada7103903488 |
| [OmniMedVQA](https://huggingface.co/datasets/foreverbeliever/OmniMedVQA/tree/1ba51c28fc0773bdf7efb8396e5bcfd4227e22da) | 694974e8a407f4f3db58d267d60310d13c1c859fac42edc79af9cd6dbd012258 | f2cb245a82a321bd7e8bf82836c0805ba258387a075bbfa63ec92330c2ecb24e | fd7f1f41ec8e6f34862810fefa014eed6797c696ca88e5b2f462af7c85e70129 |

### Checksums for source files

| Benchmark | Source file | Bytes | Verified SHA-256 or expected upstream object ID |
| --- | --- | ---: | ---: |
| VQA-RAD | data/test-00000-of-00001-e5bc3d208bb4deeb.parquet | 10312735 | eb520bdab1116dd4f420120da19049d2315389fa126d031f65ec42e153264ea7 |
| MMMU-Med | Basic_Medical_Science/validation-00000-of-00001.parquet | 4131430 | 577102f6f742471a947a82579df0ffa8b7bfd1b10dc2eadbf90f9ea5ff0cddd4 |
| MMMU-Med | Clinical_Medicine/validation-00000-of-00001.parquet | 10888251 | 2c3d29a6c838e279974731ea92fa459e15107f9213970a9a4f9312c1f102bd58 |
| MMMU-Med | Diagnostics_and_Laboratory_Medicine/validation-00000-of-00001.parquet | 37089865 | cefb7363510a05284dd8a0b12cb7cc7f20843c65d6b7101eefe3929d4061a592 |
| MMMU-Med | Pharmacy/validation-00000-of-00001.parquet | 1551086 | 93bc3de041d8f69b9e7cd29886ad68f26ac5b11bdf221cabb5f84b8b8d8ca6a9 |
| MMMU-Med | Public_Health/validation-00000-of-00001.parquet | 1510182 | c8525f7af4a47ffd3c2959816147911203782c8e1116267f4e6e54026ef0f923 |
| MedXpertQA-MM | MM/test.jsonl | 2017059 | 7cd16dcec75b07e8c68b3356057a1aa2ed538956df7b98e12e989c53d716030a |
| MedXpertQA-MM | images.zip | 517130457 | ca5d539b9ee18861cc73cf1dc249916e3989de6810130ed68975b43809e25500 |
| PMC-VQA | images.zip | 18945102275 | cc9f909d6804d0b58111ec8aa7c7b564eece237f24fdcb701916c47beec8285e |
| PMC-VQA | test_clean.csv | 418686 | 8523073108666b8f5231c3d40004a7b74a57381ea54ec9a3019edf1b33eab8f7 |
| OmniMedVQA | OmniMedVQA.zip | 10698178715 | 12245e0f99afbc7d6f70e4ca3c2e5a7979a01816cd8159ae34539f4aa76adee0 |

### Separate input and answer stores

| Panel | Question manifest SHA-256 | Inputs SHA-256 | Labels SHA-256 | RGB map SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| VQA-RAD | c5616d39eae03fb70342c400617bab87e2d5152e626dec28cbc6a5ec8896461e | 993808443f6f4718b1dd16da145c0c4349b553931bce7979d6da919b8145724b | 5b3b1f0eebca5d1f0293c68c3aefba5bce3e60e2841d5a73a0c7d5e8cc0449fb | 4d97920ee86064660d9698ff23c433d09470ec1d0ecee0b97d5029aff41f0a71 |
| MMMU-Med | 72d42e2706f8436dcf11af7d46b2c998e478091465aedc299d4acdfceada9188 | 5e4f110d125ae11370297183676b92170abdf3670b7254a2e2091061d9aef2f1 | d8c0e3b5d03d3239a25a0a52af4a154ff22d1339748acffc890a8b9e4948d476 | c090f24aed6fd8b04bc23b4d75dd2e3334904251dd01e00d0df373129ed7ae9b |
| MedXpertQA-MM | 414e21a08c0fe9641dd78c52f0d05e5887ec4205d7e04e8f50fdfdff9677d7a1 | a171ef5d280ec02d39369258fb50a0c6ec8292cfc8d267e4e76eb31de2016039 | a8e4a1d4661b543fa9e8fbee075efb535612868009917fc0d4574e0c3db09ea7 | 9d76f91004471ce9812afff252862f97d17a8f431b691b7e84dc05b701fa8697 |
| PMC-VQA | 5709b94291747792522df1d8c8fe5d2bb78d36752968e3e8296e876e8dc0b24f | e9a8b064e5b47bfe5849cabfdf17bc7d7b3f6760b3ab0a0d35c6b86ce535c8b3 | 516d43e60881f1c0544288c781e7714b15fccf9221286515bd6da4c8c08c718d | 829b0cbabee39366a488a1f04cdcb59eb636810ee85ae00a5381d01daa5dffc1 |
| OmniMedVQA | 992d279d196e51bae8001906bc18bfcf4ecd7f47951c95dd389dbc0b9edc77e1 | 1946d67ab8cbe29e5d8dcedc38626a9726f4e7b5da4244a95c5eb1fea6917093 | fb56be3df9ac800db03f922f79a19db8338726e96144aa5ce64aa1849ce7235a | c6f8fa8709c0cd3aedf885bbff2c34393bbf8c834d508f2c0152c9c0c7c4cfdc |

### Projection and selection checks

| Panel | Field | N |
| --- | --- | ---: |
| VQA-RAD | choices | 0 |
| VQA-RAD | max_views | 1 |
| VQA-RAD | multi_image | 0 |
| VQA-RAD | nonstrings | 0 |
| VQA-RAD | selected | 451 |
| VQA-RAD | upstream | 451 |
| VQA-RAD | views | 451 |
| MMMU-Med | choices | 145 |
| MMMU-Med | dev | 0 |
| MMMU-Med | max_views | 3 |
| MMMU-Med | multi_image | 5 |
| MMMU-Med | nonstrings | 0 |
| MMMU-Med | selected | 150 |
| MMMU-Med | upstream | 150 |
| MMMU-Med | views | 158 |
| MedXpertQA-MM | choices | 2000 |
| MedXpertQA-MM | dev | 0 |
| MedXpertQA-MM | max_views | 6 |
| MedXpertQA-MM | multi_image | 419 |
| MedXpertQA-MM | nonstrings | 0 |
| MedXpertQA-MM | selected | 2000 |
| MedXpertQA-MM | upstream | 2000 |
| MedXpertQA-MM | views | 2852 |
| MedXpertQA-MM | with_specialty | 0 |
| PMC-VQA | choices | 2000 |
| PMC-VQA | max_views | 1 |
| PMC-VQA | multi_image | 0 |
| PMC-VQA | nonstrings | 0 |
| PMC-VQA | selected | 2000 |
| PMC-VQA | upstream | 2000 |
| PMC-VQA | valid | 2000 |
| PMC-VQA | views | 2000 |
| OmniMedVQA | candidate-Microscopy | 2963 |
| OmniMedVQA | candidate-Ophthalmology | 10044 |
| OmniMedVQA | candidate-Ultrasound | 10991 |
| OmniMedVQA | choices | 1500 |
| OmniMedVQA | duplicate-Microscopy | 21 |
| OmniMedVQA | duplicate-Ophthalmology | 5 |
| OmniMedVQA | duplicate-Ultrasound | 1 |
| OmniMedVQA | manifests | 42 |
| OmniMedVQA | max_views | 1 |
| OmniMedVQA | multi_image | 0 |
| OmniMedVQA | nonstrings | 0 |
| OmniMedVQA | selected | 1500 |
| OmniMedVQA | selected-GI endoscopy | 0 |
| OmniMedVQA | selected-Microscopy | 500 |
| OmniMedVQA | selected-Ophthalmology | 500 |
| OmniMedVQA | selected-Ultrasound | 500 |
| OmniMedVQA | upstream | 88996 |
| OmniMedVQA | views | 1500 |

### Acquisition history

| Panel | Stage | Diagnostic or local fragment | SHA-256 |
| --- | --- | --- | ---: |
| MedXpertQA-MM | project | exam-format | 961c1ce5b21231eb595abd0e9b056a05175236b940acd54d2cb75d123a28d34f |
| MedXpertQA-MM | local bytes | MM/test.jsonl (2017059) | 7cd16dcec75b07e8c68b3356057a1aa2ed538956df7b98e12e989c53d716030a |
| MedXpertQA-MM | local bytes | images.zip (517130457) | ca5d539b9ee18861cc73cf1dc249916e3989de6810130ed68975b43809e25500 |
| PMC-VQA | project | BadZipFile | 413d6da0b96003c3ee68020f9c07957e8a1c51dc6bc0a71ea524fca53fef8cc0 |
| PMC-VQA | local bytes | images.zip (18945102275) | cc9f909d6804d0b58111ec8aa7c7b564eece237f24fdcb701916c47beec8285e |
| PMC-VQA | local bytes | test_clean.csv (418686) | 8523073108666b8f5231c3d40004a7b74a57381ea54ec9a3019edf1b33eab8f7 |
| OmniMedVQA | mirror | ConnectionError | a5e9b92860b7515a185e7f8781a1c66930cb1db54143f1c6035ca50f8552cc34 |
| OmniMedVQA | local bytes | OmniMedVQA.zip/0 (67108864) | 546d9a4284df02661163bb5e1c829d26c51541d8dc2211fb1a326870c84cf246 |

The initial MedXpertQA-MM format diagnostic predates the complete option-block check. Its corrected projection matched the independent manifest and input hashes for all 2,000 items. For the two previously projected releases the full records reproduced with the new reader hash as the only difference. All three prior guards remain registered. The file-order repair for PMC-VQA passed the same input, manifest and reference checks for all four existing panels. Their previous receipts remain archived by hash. Both unsuccessful PMC-VQA checks remain recorded.

The available release yielded no eligible unique images for GI endoscopy. We will show an available-specialty mean and leave the requested four-specialty mean undefined.

The MedXpertQA release lacks complete specialty labels. It cannot support a specialty macro average. The observed body-system, medical-task and question-type categories are separate breakdowns.

## Pause transfer after verifying all five releases · 2026-12-20T07:25:06Z

All five source and question manifests passed the checks for 6,101 questions. Inventory SHA-256 49e158754608365cbdf8e1ca421950015d9777ce65f752d0b511cbc7e6d96452. No inference plan, predictions, metrics or manuscript changes were produced. The original 65 published files remain intact.

Feedback 018 places transfer on hold for explicit controller review after 23 December at 16:00 China time. TASK-016 remains deferred. TASK-017 is next, starting with the frozen training calibration receipts.
