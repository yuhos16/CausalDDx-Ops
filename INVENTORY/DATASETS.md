# Server dataset inventory

Preflight on 2026-12-14 UTC. Shared data root `/225045038/Dataset`. Temporary metadata staging under `/225045038/.causalddx-local` awaits the code checkout. No evaluation split was inferred.

| Dataset | Local source or upstream | Counts and status |
|---|---|---|
| DDI | `/225045038/Dataset/DDI/images`, `ddi_metadata.csv` inside `/225045038/Dataset/DDI/ddidiversedermatologyimages.zip` | 656 unique filenames, all decoded. 171 malignant, 485 benign. V–VI group 207 including 48 malignant. Use archive metadata only. |
| Fitzpatrick17k | `/225045038/Dataset/Fitz17k/{train,val,test}` | 13,212 / 1,612 / 1,753 decoded. All 16,577 filenames match [source metadata](https://github.com/mattgroh/fitzpatrick17k). OOD 3K split pending. |
| SkinCon | [Official annotations](https://skincon-dataset.github.io/) staged at `/225045038/.causalddx-local/annotations_ddi.csv` and `/225045038/.causalddx-local/annotations_fitzpatrick17k.csv` | 656 and 3,690 unique rows respectively, all linked to local images. Exclusion flags on 20 and 460 rows leave 636 and 3,230. Holdout protocol pending. |
| Derm1M | `/225045038/Dataset/Derm1M_r1_train/metadata/concept.csv` and `/225045038/Dataset/Derm1M_r1_train/images` | 209,613 distinct referenced files present. Selection of the requested ~45K pending. |
| Derm7pt | [Official download](https://derm.cs.sfu.ca/Download.html) | Access request required. No local copy found. |
| MedThinkVQA | [Source](https://huggingface.co/datasets/bio-nlp-umass/MedThinkVQA) | Source card lists 7,347 train and 720 test cases. Local copy pending. |
| VGMED | [Source](https://huggingface.co/datasets/guimeng-liu/VGMED) | Source manifest lists attribute and localization JSONL. Split definition and local copy pending. |
| IU-Xray / CheXpert | — | No local copy found. Need a training-eligible source with explicit findings. |
| MIMIC-CXR | — | Deferred. |

SHA-256 checks found no byte-identical images within or between the three local Fitzpatrick splits and DDI. SkinCon reuses both sources. Enforce cross-task exclusions before training. Patient identity and perceptual duplicates remain unverified.
