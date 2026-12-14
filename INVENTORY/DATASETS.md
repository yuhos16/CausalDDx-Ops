# Server dataset inventory

Preflight on 2026-12-14 UTC. Shared data root `/225045038/Dataset`. Project data root `/225045038/CausalDDx/data` (abbreviated as `data/` below) contains public data and links to shared sources. Code checkout restored. Evaluation split updates below supersede preflight notes.

| Dataset | Local source or upstream | Counts and status |
|---|---|---|
| DDI | `/225045038/Dataset/DDI/images`, `ddi_metadata.csv` inside `/225045038/Dataset/DDI/ddidiversedermatologyimages.zip` | 656 unique filenames, all decoded. 171 malignant, 485 benign. V–VI group 207 including 48 malignant. Use archive metadata only. |
| Fitzpatrick17k | `/225045038/Dataset/Fitz17k/{train,val,test}` | 13,212 / 1,612 / 1,753 decoded. All 16,577 filenames match [source metadata](https://github.com/mattgroh/fitzpatrick17k). OOD 3K split pending. |
| SkinCon | [Official annotations](https://skincon-dataset.github.io/) staged at `/225045038/CausalDDx/data/SkinCon/annotations_ddi.csv` and `/225045038/CausalDDx/data/SkinCon/annotations_fitzpatrick17k.csv` | 656 and 3,690 unique rows respectively, all linked to local images. Exclusion flags on 20 and 460 rows leave 636 and 3,230. Holdout protocol pending. |
| Derm1M | `/225045038/Dataset/Derm1M_r1_train/metadata/concept.csv` and `/225045038/Dataset/Derm1M_r1_train/images` | 209,613 distinct referenced files present. Selection of the requested ~45K pending. |
| Derm7pt | [Official download](https://derm.cs.sfu.ca/Download.html) | Access request required. No local copy found. |
| MedThinkVQA | [Source](https://huggingface.co/datasets/bio-nlp-umass/MedThinkVQA) | Revision 3a0b076f5116c6237ca94bb71fc14066cddf7cdc. `data/MedThinkVQA/test.parquet` matches upstream SHA-256. All 720 cases, 5,845 embedded images decoded, 2–47 per case. Labels, histories and image paths agree with test.jsonl. |
| VGMED | [Source](https://huggingface.co/datasets/guimeng-liu/VGMED) | `data/VGMED/VGMED_{attribute,localization}.jsonl` each contains 13,962 questions referencing 13,045 distinct paths. Revision 14f48eb1b897be90122792418d634b87f4696a42. `data/VGMED/image_folder.zip` verified by SHA-256. 13,045 image paths (12,832 distinct hashes) and 12,574 masks decoded. 1,388 rows per file lack masks and boxes. All available mask dimensions match the corresponding images. No explicit binary answer field. Scoring definition pending. |
| IU-Xray | [Source](https://huggingface.co/datasets/dz-osamu/IU-Xray) at ba02a24d9f206782c2b1ec8ae24e4009022ae1ff. `data/IU-Xray/{train,val,test}.relative.jsonl` resolves against `data/IU-Xray/`. | 2,069 / 296 / 590 cases. Archive SHA-256 verified. All 5,910 referenced PNG files decoded. 5,909 distinct byte hashes. Train row 1590 (zero-based) has two identical views. No shared case IDs or hashes across splits. Findings extraction pending. |
| MIMIC-CXR | — | Deferred. |

SHA-256 checks found no byte-identical images within or between the three local Fitzpatrick splits and DDI. SkinCon reuses both sources. Enforce cross-task exclusions before training. Patient identity and perceptual duplicates remain unverified.

All 209,613 referenced Derm1M concept files were checked against the 17,233 local DDI and Fitzpatrick files by size and SHA-256 for matching sizes. No byte-identical matches found.

Local preflight manifests in `data/preflight/` separate inputs from targets for DDI and MedThinkVQA. Draft row allocations cover each benchmark exactly once per pass across eight workers. VGMED shares the allocation across both aligned files. No scoring has been performed.

`data/preflight/MedThinkVQA.inputs/worker-{0..7}.parquet` contains input-only shards in source order within each worker. The manifest records per-file SHA-256 and case and image counts. The files preserve every original image byte and image order. Join predictions by sample ID, never by concatenation order.
