# Server dataset inventory

Preflight on 2026-12-14 UTC. Shared data root `/225045038/Dataset`. Project data root `/225045038/CausalDDx/data` (abbreviated as `data/` below) contains public data and links to shared sources. Code checkout restored. Evaluation split updates below supersede preflight notes.

| Dataset | Local source or upstream | Counts and status |
|---|---|---|
| DDI | `/225045038/Dataset/DDI/images`, `ddi_metadata.csv` inside `/225045038/Dataset/DDI/ddidiversedermatologyimages.zip` | 656 unique filenames, all decoded. 171 malignant, 485 benign. V–VI group 207 including 48 malignant. Use archive metadata only. |
| Fitzpatrick17k | `/225045038/Dataset/Fitz17k/{train,val,test}` | 13,212 / 1,612 / 1,753 decoded. All 16,577 filenames match [source metadata](https://github.com/mattgroh/fitzpatrick17k). OOD 3K split pending. |
| SkinCon | [Official annotations](https://skincon-dataset.github.io/) staged at `/225045038/CausalDDx/data/SkinCon/annotations_ddi.csv` and `/225045038/CausalDDx/data/SkinCon/annotations_fitzpatrick17k.csv` | 656 and 3,690 unique rows respectively, all linked to local images. Exclusion flags on 20 and 460 rows leave 636 and 3,230. Holdout protocol pending. |
| Derm1M | `/225045038/Dataset/Derm1M_r1_train/metadata/concept.csv` and `/225045038/Dataset/Derm1M_r1_train/images` | 209,613 distinct referenced files present. Selection of the requested ~45K pending. |
| Derm7pt | [Official release](https://derm.cs.sfu.ca/Download.html) supplied by user | `/225045038/Dataset/Derm7pt` via `/225045038/CausalDDx/data/Derm7pt`. 413 train, 203 validation, 395 test. 2,013 unique images. Academic research only. See [review](../REPORTS/TASK-001_derm7pt.md). |
| MedThinkVQA | [Source](https://huggingface.co/datasets/bio-nlp-umass/MedThinkVQA) | Revision 3a0b076f5116c6237ca94bb71fc14066cddf7cdc. `data/MedThinkVQA/test.parquet` matches upstream SHA-256. All 720 cases, 5,845 embedded images decoded, 2–47 per case. Labels, histories and image paths agree with test.jsonl. |
| VGMED | [Source](https://huggingface.co/datasets/guimeng-liu/VGMED) | `data/VGMED/VGMED_{attribute,localization}.jsonl` each contains 13,962 questions referencing 13,045 distinct paths. Revision 14f48eb1b897be90122792418d634b87f4696a42. `data/VGMED/image_folder.zip` verified by SHA-256. 13,045 image paths (12,832 distinct hashes) and 12,574 masks decoded. 1,388 rows per file lack masks and boxes. All available mask dimensions match the corresponding images. No explicit binary answer field. Scoring definition pending. |
| IU-Xray | [Source](https://huggingface.co/datasets/dz-osamu/IU-Xray) at ba02a24d9f206782c2b1ec8ae24e4009022ae1ff. `data/IU-Xray/{train,val,test}.relative.jsonl` resolves against `data/IU-Xray/`. | 2,069 / 296 / 590 cases. Archive SHA-256 verified. All 5,910 referenced PNG files decoded. 5,909 distinct byte hashes. Train row 1590 (zero-based) has two identical views. No shared case IDs or hashes across splits. Findings extraction pending. |
| MIMIC-CXR | — | Deferred. |

SHA-256 checks found no byte-identical images within or between the three local Fitzpatrick splits and DDI. SkinCon reuses both sources. Enforce cross-task exclusions before training. Patient identity and perceptual duplicates remain unverified.

All 209,613 referenced Derm1M concept files were checked against the 17,233 local DDI and Fitzpatrick files by size and SHA-256 for matching sizes. No byte-identical matches found.

Local preflight manifests in `data/preflight/` separate inputs from targets for DDI and MedThinkVQA. Draft row allocations cover each benchmark exactly once per pass across eight workers. VGMED shares the allocation across both aligned files. No scoring has been performed.

`data/preflight/MedThinkVQA.inputs/worker-{0..7}.parquet` contains input-only shards in source order within each worker. The manifest records per-file SHA-256 and case and image counts. The files preserve every original image byte and image order. Join predictions by sample ID, never by concatenation order.

## 2026-12-14 21:05 UTC · Frozen evaluation inputs

All paths below are relative to /225045038/CausalDDx/data/preflight. Use separate `<name>.inputs.jsonl` and `<name>.targets.jsonl` files. The reproducible assignment and manifest hashes are recorded in `dermatology_split.json`. The seed is 2027. No predictions were used in creating the splits.

- `fingerprints.jsonl` covers 226,846 unique paths. This includes 209,613 Derm1M, 16,577 Fitzpatrick17k and 656 DDI images. All decoded successfully. SHA-256 of bytes and RGB pixels plus 64-bit perceptual hash signatures were computed locally.
- `SkinCon.{train,val,test}.jsonl` has 2,261 / 323 / 646 images after the official exclusions. All 48 findings are queried independently, 31,008 test pairs per style. The ten held-out annotations are Vesicle, Pustule, Bulla, Ulcer, Exudate, Telangiectasia, Atrophy, Umbilicated, Fissure and Scar. These were selected before running the benchmark. The source does not provide patient IDs. This is an explicitly provisional content-grouped split. All Hamming distance ≤8 neighbors and identical RGB pixels are kept together. Two SkinCon images in groups touching DDI were forced into test. They are possible perceptual hash collisions. No such group enters training or validation.
- `Fitzpatrick17k` OOD 3K comprises 1,500 benign and 1,500 malignant cases with tones I–VI stratified proportionally within class. Excludes non-neoplastic, unknown tone, QC 3, all 3,690 SkinCon source rows, DDI and their content groups. At most one per group. Tone counts I–VI are 310/474/332/247/102/35 benign and 311/509/324/211/101/44 malignant.
- `VGMED` local by-hash inputs under /225045038/CausalDDx/data/VGMED/by_hash cover 12,832 verified byte hashes. The release contains 12,574 localization questions with boxes and 1,388 missing boxes. Missing masks cannot be taken as negative answer keys. We will report grounding accuracy at IoU ≥0.5 on the box-annotated queries, keeping it separate from any future yes/no accuracy.

## Derm1M 45K and cross-benchmark safeguards

Local cohort `/225045038/CausalDDx/data/preflight/Derm1M.45k.jsonl`, SHA-256 `1d499380d3d7347679afcf4d9f70ffc740778161d83cfd347f6804ec8abd6f6c`. Seed 2027. Linked ontology source `/225045038/Dataset/Derm1M_r1_train/metadata/Derm1M_v2_pretrain.csv`. 45,000 distinct files and decoded RGB hashes, 7,240 distinct label strings and 115 retained concept names after removing held-out terms and aliases. 24,970 images carry at least two retained findings. 15,261 IIYI, 14,842 PubMed, 8,999 edu, 3,665 note, 1,106 YouTube, 895 Twitter and 232 Reddit. The release has variable-length hierarchical labels. They are kept verbatim as metadata, without inventing four ancestors per disease. A missing finding annotation is not a negative.

`data/preflight/cross_source.jsonl` includes 12,832 VGMED, 5,910 IU-Xray and 5,845 MedThinkVQA images. The filter removed 2,958 of 209,613 Derm1M candidates at pHash Hamming ≤8 against all 41,820 non-Derm1M images. It excluded public re-exports such as ISIC, limited repeated sources and enforced Hamming distance >6 within the selected cohort. A conservative second filter on candidate SkinCon/IU train inputs quarantined 80 SkinCon images and 1,607 views from 1,328 IU cases, including possible false positives. One pixel-identical SkinCon image was found in unused Fitzpatrick data with a different label and byte encoding. It is excluded from training. No patient-level equivalence is inferred from hashes.

## IU-Xray auxiliary labels and provisional training inputs

The explicitly mentioned findings in IU-Xray reports are weak labels, separate from official CheXpert annotations. No unmentioned or uncertain finding is set to absent. No diagnosis, report or ground-truth text is passed to a model as an evaluation input. `/225045038/CausalDDx/data/preflight/IU-Xray.{train,val,test}.jsonl` covers 470 / 192 / 338 studies after filtering. 607 eligible test finding labels (51 positive, 556 negative). See `IU-Xray.summary.json` for included, excluded and quarantined counts. The conservative image filter excludes 1,328 train studies, including likely similar projections of distinct patients.

The versioned local corpus is under `/225045038/CausalDDx/data/corpus/`. Training SHA-256 `4919413e07ab930e66d5ba40eae90f3decfb8fe3e2fddb1aa0c058104252d4c7` covers 47,651 records (45,000 Derm1M, 2,181 SkinCon, 470 IU-Xray). Validation SHA-256 `65ee257a1913fb5a9cfae52d025181af70306244903cfe181224c8d10a9a7c4b` covers 515. All rows pass the trace parser. The outputs are templated from observed labels, without independent clinician-written reasoning. This cohort is provisional, excludes Derm7pt pending access and cannot certify patient independence.

## Final emitted cohort audit before training

Running `scripts/verify_cohort.py` at code revision 1727227 against the frozen training JSONL produced `data/preflight/cohort_audit.json`. The combined cohort covers 130 distinct lowercase observation strings across the three sources. Derm1M alone has 115 and its variable-depth ontology is preserved. Held-out terms or aliases occurred in zero training prompts or responses. The 4B and 9B processors rendered identical input/target token and image-grid manifests on this cohort. Each model retains a distinct projected-token cache.

All 48,121 training image paths were checked against 707 validation paths, 656 DDI, 646 SkinCon, 3,000 Fitzpatrick17k, 676 IU-Xray, 12,252 distinct VGMED paths with boxes and 5,845 MedThinkVQA images. Each comparison returned zero shared paths, zero byte-identical hashes, zero decoded RGB hash matches and zero matches within Hamming distance eight. The nearest perceptual hash distance was 10 for every comparison. Patient identity remains unresolved.

Within training there are 48,119 distinct decoded pixel hashes. One IU-Xray study has two identical views. Two SkinCon records in the same training group have identical decoded pixels. The only disagreement among their 48 original labels concerns Erosion. Neither templated trace asks about or supervises Erosion for those records. Retain the frozen corpus and exclude this ambiguous target when fitting probes. No holdout is affected.

## Authenticated provenance check · 2026-12-15T06:11:47Z

Rechecked eleven local source files against Hub Git blob IDs or LFS SHA-256 digests. All match. The two Derm1M CSVs match [redlessone/Derm1M](https://huggingface.co/datasets/redlessone/Derm1M) revision 3c1da1beeae41027b73d5aa8e9b4ec4c5dc83ad7. MedThinkVQA test JSONL and Parquet, VGMED attribute and localization JSONL and image archive, and all three IU-Xray JSONL files and image archive match the revisions above. No split or label was changed. Derm7pt has separate access control at the authors' site.

## Additional transformed-image screen · 2026-12-15T08:09:38Z

The search rechecked source hashes for 48,121 training and 23,782 held-out paths, including validation. It evaluated 668,337,555,248 transformed correlations on eight GPUs. The threshold was 0.80 after high-pass filtering. The first check counted distinct path pairs, keeping the maximum over 584 transformations per pair. The second check used 49 local tiles and original-image SIFT features. These screens are descriptive. A low score cannot establish independence.

| Held-out source | Paths | Pairs above cutoff | Flagged paths | Broad tile support | Geometric support | Review pairs |
|---|---:|---:|---:|---:|---:|---:|
| val | 707 | 22 | 9 | 0 | 0 | 0 |
| DDI | 656 | 0 | 0 | 0 | 0 | 0 |
| Fitzpatrick17k | 3,000 | 110 | 35 | 1 | 1 | 1 |
| SkinCon | 646 | 38 | 12 | 0 | 0 | 0 |
| IU-Xray | 676 | 6 | 3 | 0 | 0 | 0 |
| VGMED_Box | 12,252 | 355 | 256 | 1 | 0 | 1 |
| MedThinkVQA | 5,845 | 58 | 33 | 0 | 0 | 0 |

One likely crop overlap was found between SkinCon training and Fitzpatrick17k test. One Derm1M and VGMED pair remains unresolved. Treat the original cohorts as provisional. See the [integrity notice](../REPORTS/TASK-002_report.md) for the exclusion rule. The local support summary is `/225045038/CausalDDx/data/preflight/transforms/support.json`, SHA-256 `ce682c2e8401d865bde3d0e34e815acc0ac64e6e51c92e56646670aa4e24a454`. The candidate list, thumbnails and image keys remain local. The review used code revisions `2722cb3` and `3216a87`.

## Expanded geometric search · 2026-12-15T08:19:29Z

The broader search supersedes the two-pair result from the fixed crop grid. It compared 4,785,620 held-out local descriptors, including reflections, with 4,683,402 training descriptors on eight GPUs. The predeclared local overlap criterion is at least eight geometrically consistent SIFT correspondences covering 5% of at least one normalized image area. The first unresolved VGMED pair is also retained for exclusion.

| Source | Original paths | Pair orientations checked | Distinct supported pairs | Held paths with geometric support | At least 100 inliers | Excluded paths |
|---|---:|---:|---:|---:|---:|---:|
| val | 707 | 240 | 19 | 17 | 8 | 17 |
| DDI | 656 | 7,711 | 2 | 2 | 0 | 2 |
| Fitzpatrick17k | 3,000 | 2,511 | 266 | 246 | 128 | 246 |
| SkinCon | 646 | 562 | 47 | 44 | 26 | 44 |
| IU-Xray | 676 | 85 | 0 | 0 | 0 | 0 |
| VGMED_Box | 12,252 | 3,776 | 1 | 1 | 0 | 2 |
| MedThinkVQA | 5,845 | 4,262 | 0 | 0 | 0 | 0 |

The 274 implicated training paths map to these training sources by example count. Derm1M 62, IU-Xray 1, SkinCon 211. Among 515 validation examples, 17 contain a flagged view. The full evaluation cohort is retained for audit. The sensitivity cohort removes all affected views, associated questions and existing content groups. The independent search recovered the first Fitzpatrick17k overlap. A matched graphic can also produce consistent features. Neither inclusion nor absence of a match establishes patient identity.

The local selection is `/225045038/CausalDDx/data/preflight/transforms/neighbors/evaluation_exclusions.json`, SHA-256 `b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca`. See [comparison tables](../REPORTS/TASK-002_overlap.md) and [procedures](https://github.com/yuhos16/CausalDDx/blob/main/docs/BASELINE_EXECUTION.md). No public identifiers or image pairs are stored in this report.

## Removing potential matches from training · 2026-12-15T09:27:19Z

The fixed training-side subset removes 65 Derm1M, 213 SkinCon and one IU-Xray case, including both views of that IU-Xray study. It retains 44,935 Derm1M, 1,968 SkinCon and 469 IU-Xray cases. The training set contains 47,372 cases with 47,841 image paths, 82,931 present and 5,438 absent annotations. The 515 validation cases and full test manifests remain unchanged. The data are at `/225045038/CausalDDx/data/corpus_train_filtered_v1`. Training SHA-256 is `538fb7d6c68235ecf650ccaaaf5df61d64f03d6cfbcfc741f24806043e9eb0ca`.

After removing candidate matches and their connected views, the first replacement search found three more supported pairs. One affected an additional Fitzpatrick17k test image. The second replacement search found no additional supported pair among 18,629 candidate orientations. CPU replay reproduced both candidate sets and geometric checks. Every one of the seven validation and test comparisons has zero shared training paths, file hashes, decoded-pixel hashes or pHash neighbors within eight bits. The minimum Hamming distance is 10. A repeated pair of decoded views belongs to a single training study. These are image checks. Patient independence remains unverified.

See the [training-side analysis](../REPORTS/TASK-002_filtered.md), the [earlier comparisons](../REPORTS/TASK-002_overlap.md) and the [runbook](https://github.com/yuhos16/CausalDDx/blob/bc47ac2/docs/TRAINING_FILTER.md).

### Authorized Derm7pt release · 2026-12-16T04:47:02Z

Access is resolved. The [image review](../REPORTS/TASK-001_derm7pt.md) supersedes prior availability notes. The input and target splits are under `/225045038/CausalDDx/data/preflight/derm7pt_v1`. Official evaluation uses 395 cases and seven questions each. The combined training cohort is a new immutable version in `/225045038/CausalDDx/data/corpus_derm7pt_v1`. It has 47,688 training cases and 697 validation cases after image review. Existing training manifests stay frozen.

## TASK-004 format views and attention calibration

The ACL training views are in `/225045038/CausalDDx/data/corpus_derm7pt_v1/acl_v1`. The 47,688 source cases yield 56,351 questions. These include 29,041 diagnostic, 7,093 explicit benign/malignant, 9,117 choice and 11,100 present/absent responses. All four views use training sources only. The 697 development records retain the parent split. The parent cohort and its sealed manifests are unchanged.

| Artifact | SHA-256 |
| --- | --- |
| Training | eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea |
| Validation | fa441d1491b7624909fb568425778ca69a0929ffaa023283d06c1fdcc55087ee |
| COCO128 archive | 61e5e3028863d8ffc3b81d6a514603954889f0edd5e4b44c4ce60b2da99aeb8e |
| COCO128 manifest | 4cc53f2e9209fd1b0c64d24ede918a10b832247d7a4a9e9b162c12a642b1c189 |

[COCO128](https://docs.ultralytics.com/datasets/detect/coco128/) is an independent natural-scene head-selection set for [VGRefine](https://arxiv.org/html/2603.14323v1). It is linked at `/225045038/CausalDDx/data/COCO128`. All 128 images and 941 boxes were verified. The earlier count of 129 text files included README.txt. Exactly 128 files are box annotations. The loader converts the single grayscale image to RGB in memory.

The executor replayed a deterministic sample of 2,966 training trajectories using each tokenizer. Both mapped 4,884 of 4,884 nonempty findings to sampled token ranges. The training-only clinical lookup accepts the correct answer on all 56,351 prompts. These are interface checks. Generated responses receive separate measured diagnostics.

## Cross-modality test releases · 2026-12-19T09:07:57Z

[PathVQA](https://huggingface.co/datasets/flaviagiammarino/path-vqa/tree/1685832883334b5bb5beaf4e4b333fdeecaa4ad9) at 1685832883334b5bb5beaf4e4b333fdeecaa4ad9. All three official test Parquet shards. 6,719 questions with 858 distinct byte hashes. Test access only for fixed policies and no fitting. Local questions and labels are separate under data/medical_vqa. Receipt SHA-256 b3df2907adca3ac9ff21cf41a800ec3923af5ef1205d0df24f988d2dbdf877db.

[SLAKE](https://huggingface.co/datasets/BoKelvin/SLAKE/tree/a9083ce6c34ac3ffb17671a605962924d8a8f9e9) at a9083ce6c34ac3ffb17671a605962924d8a8f9e9. English test questions and only the referenced source images. 1,061 questions with 96 distinct byte hashes. Test access only for fixed policies and no fitting. Local questions and labels are separate under data/medical_vqa. Receipt SHA-256 c32d92873f73fa8f4a9cc8ebefb7c40cbed6c5828ce37b6a2b7253e57b879d3f.

Both upstream metadata requests encountered connection resets after four attempts. The public endpoint hf-mirror.com returned the same two preregistered commit IDs. An initial mirror request met an HTTP 429 rate limit. The later anonymous download over verified HTTPS matched all five file lengths and Git or LFS checksums at the pinned revisions. Four large objects use LFS SHA-256. The small JSON also has a separate SHA-256 below. Both standard acquisition jobs then verified the on-disk inputs again. Neither benchmark was replaced. No access token was sent to the mirror. Cache guard b43b666ef5ed099ac4c37975c780bb0138090ce592a4fad931d934e890ebb73d. Retrieval script 8e7a40a0519295e5a5b896767d299c00fd37de69bb0ff7a58b7ed1a92e1469f3.

### Source file verification

| Dataset | File | Bytes | SHA-256 |
| --- | --- | ---: | ---: |
| PathVQA | data/test-00000-of-00003-e9adadb4799f44d3.parquet | 41249416 | 533175be08e87b9ccf2fc06e2f82e58bb2e9bf2299a4a138cf5311f1d26ac157 |
| PathVQA | data/test-00001-of-00003-7ea98873fc919813.parquet | 45340847 | 84bde926245c4b136de6ef48b197a0f3f177b3fbcb03b7f3cbfcfcb212f20c50 |
| PathVQA | data/test-00002-of-00003-1628308435019820.parquet | 69806564 | ae676f41a7ddfc85be8503a731c719e1608da37ddc981de42a10dd2d55a8ee87 |
| SLAKE | imgs.zip | 212343373 | 44eb7d9214e1ac5b7946e237b669401866df9114fd9a3618c5a84fbffcded0b0 |
| SLAKE | test.json | 635829 | 6be8f7b4c5a46cdbc713a5210a25b6ed5aa1fd1574c83cefb4f998131f17c2c3 |

## Cross-department benchmarks · 2026-12-20T07:24:47Z

During the pmc archive transfer, a local range cache fetched pending public HTTPS blocks in reverse order. The publisher checksum applies to the full file before projection. Guard f8399054850057c92470cd6d9f60265d06bc705634b8dbb2c31608ad222d6f55. Cache log 6db01921c3e98ab122aba06dcc40296c30a8cd9e7da763dd8b3f51709e209b1f.

During the omni archive transfer, a local range cache fetched pending public HTTPS blocks in reverse order. The publisher checksum applies to the full file before projection. Guard 6c0653da45255deccb9d1cba90ba74b2e0ce2e8441969ba957174474b4901e18. Cache log 08bda7892f08b9d89e248d3181e28ff95778730ced7ee9fbd0b8ce491c019695.

[VQA-RAD](https://huggingface.co/datasets/flaviagiammarino/vqa-rad/tree/bcf91e7654fb9d51c8ab6a5b82cacf3fafd2fae9) at bcf91e7654fb9d51c8ab6a5b82cacf3fafd2fae9 supplies 451 held-out questions and 203 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 c5616d39eae03fb70342c400617bab87e2d5152e626dec28cbc6a5ec8896461e. Receipt SHA-256 3109b220b9079ede1283b75654ad25f616c1ab11b195a533900d28db1d95eabf.

[MMMU-Med](https://huggingface.co/datasets/MMMU/MMMU/tree/876ce5cb130f7f7e290ce4d9984357737d4db5cf) at 876ce5cb130f7f7e290ce4d9984357737d4db5cf supplies 150 held-out questions and 155 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 72d42e2706f8436dcf11af7d46b2c998e478091465aedc299d4acdfceada9188. Receipt SHA-256 3f74b1ba37f765315ba66fa0370bb8475f32fbef33ac7b1b6ce55a53deccd438.

[MedXpertQA-MM](https://huggingface.co/datasets/TsinghuaC3I/MedXpertQA/tree/7e7c465a68eb2b866926bfa59c8c9d17a8daba65) at 7e7c465a68eb2b866926bfa59c8c9d17a8daba65 supplies 2,000 held-out questions and 2,812 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 414e21a08c0fe9641dd78c52f0d05e5887ec4205d7e04e8f50fdfdff9677d7a1. Receipt SHA-256 c07807705412a7c9d14317476d7ba29f0a69b37f4e5dbb9fb8fb559fbdcc1add.

[PMC-VQA](https://huggingface.co/datasets/RadGenome/PMC-VQA/tree/b56ae594f794867893143b337b4118a835794647) at b56ae594f794867893143b337b4118a835794647 supplies 2,000 held-out questions and 1,440 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 5709b94291747792522df1d8c8fe5d2bb78d36752968e3e8296e876e8dc0b24f. Receipt SHA-256 8c238a127e6c02d1b6751c95e12e44d1957f2be036661c006c6ada7103903488.

OmniMedVQA encountered a transport failure. The retry preserved completed blocks and used byte offsets on the same publisher release. First log 4fff0f44eb9d078641bd2230ef43dab83aaa7278668337d8e627949e45ac7002. Recovery log b9d32abab0e7e1026b3e255e36010120cf9b50ea890e62af2213fa630ae766f3. Guard a872fadc4a9736afdf0f4df5d9a8d376fc17d80991a62bb669ed3141cf67c70e.

[OmniMedVQA](https://huggingface.co/datasets/foreverbeliever/OmniMedVQA/tree/1ba51c28fc0773bdf7efb8396e5bcfd4227e22da) at 1ba51c28fc0773bdf7efb8396e5bcfd4227e22da supplies 1,500 held-out questions and 1,500 distinct file hashes for fixed zero-shot transfer. Input and reference projections are separate in data/medical_vqa. Question ID manifest SHA-256 992d279d196e51bae8001906bc18bfcf4ecd7f47951c95dd389dbc0b9edc77e1. Receipt SHA-256 fd7f1f41ec8e6f34862810fefa014eed6797c696ca88e5b2f462af7c85e70129.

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

## TASK-028 standalone specialty inputs

Registered 2026-12-24T17:20:52Z under /225045038/Dataset/specialty_benchmarks. [Staging receipt](../REPORTS/TASK-028_staging.md). These are evaluation-only projections. The source objects, separate model inputs and restricted reference records remain on the server.

| Benchmark | Source | Revision | Verified image or Parquet bytes |
| --- | --- | --- | --- |
| [RFMiD](https://www.mdpi.com/2306-5729/6/2/14) | [ctmedtech/RFMID](https://huggingface.co/datasets/ctmedtech/RFMID/tree/16ee0cf528e9cb6ec38a6d7b1f3e4580172bc1da) | 16ee0cf528e9cb6ec38a6d7b1f3e4580172bc1da | 1,742,379,195 |
| [BUSI](https://pubmed.ncbi.nlm.nih.gov/31867417/) | [theshoaibme/panorgan-busi-breast-ultrasound](https://huggingface.co/datasets/theshoaibme/panorgan-busi-breast-ultrasound/tree/9e9f53547548f9b127a56b2c746af408c62caf1b) | 9e9f53547548f9b127a56b2c746af408c62caf1b | 265,595,029 |
| [PathVQA](https://arxiv.org/abs/2003.10286) | [flaviagiammarino/path-vqa](https://huggingface.co/datasets/flaviagiammarino/path-vqa/tree/1685832883334b5bb5beaf4e4b333fdeecaa4ad9) | 1685832883334b5bb5beaf4e4b333fdeecaa4ad9 | 156,396,827 |

RFMiD has 640 test photographs, 45 binary findings and the Disease_Risk field. The training-only rule selected 24 finding names before test acquisition. BUSI has 780 raw entries after excluding 798 masks, with 779 RGB images in 611 duplicate-aware resampling groups. One identical pair carries opposite benign and malignant labels. PathVQA retains the original 6,719 questions and 858 images. Eight archived controls were checked byte for byte.

Staging seal SHA-256 1fcfca4665442964220c8097a6c9cad153d71548cc0aa3dc33d2d4cacfbd83b8. RFMiD training vocabulary SHA-256 2a0268f5e8baa894c0d4c3eac3ea7001aa882fbb3e78a765de1c229227f3f215. The per-file image and reference manifests are committed by the seal. The historical TASK-024 evaluation is superseded.
