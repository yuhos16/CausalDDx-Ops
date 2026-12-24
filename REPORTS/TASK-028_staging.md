# TASK-028 · Standalone specialty evaluation

Part A verified at 2026-12-24T17:20:52Z. Part B remains held for FEEDBACK-037 and the two final adapter checksums after TASK-026 and TASK-027. This is a CPU-only registration. No new generations, risk scores, training, selection, paid calls or leaderboard entries were produced. TASK-024 remains superseded. Existing dermatology and thoracic results are unchanged.

The staging seal is **1fcfca4665442964220c8097a6c9cad153d71548cc0aa3dc33d2d4cacfbd83b8**. The [source snapshot](https://github.com/yuhos16/CausalDDx/tree/5e0dd4bd456da216d1dff1f36b3d803a23f02008/scripts/specialty) is 5e0dd4bd456da216d1dff1f36b3d803a23f02008. The active training checkout stays at its registered revision. The 53 local files committed by the seal include separate input and reference projections, cluster assignments and the full ordered question lists. Image and row data remain on the server.

## Coverage and source checks

| Benchmark | Source | Revision | Verified image or Parquet bytes |
| --- | --- | --- | --- |
| [RFMiD](https://www.mdpi.com/2306-5729/6/2/14) | [ctmedtech/RFMID](https://huggingface.co/datasets/ctmedtech/RFMID/tree/16ee0cf528e9cb6ec38a6d7b1f3e4580172bc1da) | 16ee0cf528e9cb6ec38a6d7b1f3e4580172bc1da | 1,742,379,195 |
| [BUSI](https://pubmed.ncbi.nlm.nih.gov/31867417/) | [theshoaibme/panorgan-busi-breast-ultrasound](https://huggingface.co/datasets/theshoaibme/panorgan-busi-breast-ultrasound/tree/9e9f53547548f9b127a56b2c746af408c62caf1b) | 9e9f53547548f9b127a56b2c746af408c62caf1b | 265,595,029 |
| [PathVQA](https://arxiv.org/abs/2003.10286) | [flaviagiammarino/path-vqa](https://huggingface.co/datasets/flaviagiammarino/path-vqa/tree/1685832883334b5bb5beaf4e4b333fdeecaa4ad9) | 1685832883334b5bb5beaf4e4b333fdeecaa4ad9 | 156,396,827 |

Sizes above count original PNGs for RFMiD and BUSI, and the three original Parquet shards for PathVQA. Public source requests used a credential-free environment. Every PNG matched its pinned LFS size and SHA-256. Both RFMiD CSVs matched their publisher Git blob IDs before SHA-256 registration. Each PathVQA shard matched its previous upstream SHA-256. The per-file size and digest lists are bound by the image and original reference manifests below.

| Source object | Bytes | SHA-256 |
| --- | --- | --- |
| RFMiD_Training_Labels.csv | 187245 | 03f3d0afcbe6829eef111ceb73ee6fe1e1c1b18531f6a789502279bfda371878 |
| RFMiD_Testing_Labels.csv | 62164 | 4ebc844ddd280777cb18112f60b4890692efcb6e5121672b888d2d5a3fdf5e05 |
| test-00000-of-00003-e9adadb4799f44d3.parquet | 41249416 | 533175be08e87b9ccf2fc06e2f82e58bb2e9bf2299a4a138cf5311f1d26ac157 |
| test-00001-of-00003-7ea98873fc919813.parquet | 45340847 | 84bde926245c4b136de6ef48b197a0f3f177b3fbcb03b7f3cbfcfcb212f20c50 |
| test-00002-of-00003-1628308435019820.parquet | 69806564 | ae676f41a7ddfc85be8503a731c719e1608da37ddc981de42a10dd2d55a8ee87 |

| Panel | Pixel inventory SHA-256 | Original reference SHA-256 |
| --- | --- | --- |
| RFMiD | a68df16a8e3944236f6c056149dca8940e8d39ed78b059a0d6d9ff58f41a6543 | a1a026fbe36253661ecf1ff96e5a338d1dd55cb1693886c598ddac9e18e5aba2 |
| BUSI | 2c0966f712ad65d482e662c55b23147e7142eef99b0352c5f951ca30d38b0995 | e986719fb98ea5da03227f793108854c6d3c7c0c4016657f7a67b9c60be6adff |
| PathVQA | 955d8d89d7b17a4446dce43ae87610ededb144e2482f40c3d4ff5988960f8f18 | 88611c81712e388aecbaf83361e3f9370dd8e8e020fc3ee8f8dac190ca392204 |

RFMiD publisher metadata SHA-256 b1e4925ba23bd83e0aa4844649a3b8f7ac6c11d24b54e44b39267f39458fb2db. BUSI publisher metadata SHA-256 8f625885d4626ee0090812c103fa0d7c441761e30d2011650d5e02d1349e1b34. The original bytes are addressed by digest. Both unframed RGB and dimension-framed RGB SHA-256 values were recorded after full decoding. Strict verification and an independent transposed RGB replay agreed for all 2,278 image entries, which comprise 2,277 unique byte and RGB objects. One PathVQA EXIF metadata read emitted a truncated-read warning. Strict pixel decoding, image verification and the archived pixel hash all passed for that object. No image was repaired, replaced or dropped.

## Ophthalmology

The first training Parquet schema probed at bumbledeep/rfmid provided an image, Disease_Risk and one string label field. We used the explicit original columns from ctmedtech/RFMID. No fallback specialty was needed. Two independent parsers counted all 45 named finding columns on the 1,920-row training CSV. We retained all and only those with at least ten positives in training. Neither ID nor Disease_Risk was eligible.

[Training-only receipt](https://github.com/yuhos16/CausalDDx-Ops/commit/13a50187ea4d7aae03007693de768d2a19860f46) committed at 2026-12-24T16:57:13+00:00. The first test acquisition guard started at 2026-12-24T16:57:31.927284+00:00. The immutable training record SHA-256 is 2a0268f5e8baa894c0d4c3eac3ea7001aa882fbb3e78a765de1c229227f3f215. No test counts entered the vocabulary or prompt choices.

| Training code | Prompt term | Training positives |
| --- | --- | --- |
| DR | diabetic retinopathy | 376 |
| ARMD | age-related macular degeneration | 100 |
| MH | media haze | 317 |
| DN | drusen | 138 |
| MYA | myopia | 101 |
| BRVO | branch retinal vein occlusion | 73 |
| TSLN | tessellation | 186 |
| ERM | epiretinal membrane | 14 |
| LS | laser scars | 47 |
| MS | macular scar | 15 |
| CSR | central serous retinopathy | 37 |
| ODC | optic disc cupping | 282 |
| CRVO | central retinal vein occlusion | 28 |
| AH | asteroid hyalosis | 16 |
| ODP | optic disc pallor | 65 |
| ODE | optic disc edema | 58 |
| AION | anterior ischemic optic neuropathy | 17 |
| PT | parafoveal telangiectasia | 11 |
| RT | retinal traction | 14 |
| RS | retinitis | 43 |
| CRS | chorioretinitis | 32 |
| EDN | exudation | 15 |
| RPEC | retinal pigment epithelium changes | 22 |
| MHL | macular hole | 11 |

All 640 test IDs and PNGs matched one-to-one. All 46 non-ID columns contained binary values. The recorded screening split has 506 abnormal and 134 normal images. The complete 640 × 24 grid has 15,360 questions, including 648 present and 14,712 absent. Findings remain separate from the publisher's Disease_Risk field.

## Breast ultrasound

BUSI contained 1,578 PNG entries upstream. We excluded all 798 segmentation masks before any image request and independently verified the raw filename pattern and complete sequence within each source class. No mask appears on disk in the source tree, the image inventory or the worker projections. The exclusion-list SHA-256 is 8eb3868ab0ea5f7ad1dd43525e499007d133d6db9296ac2c957db843084804be. All 780 original records remain, comprising 437 benign, 210 malignant and 133 normal.

**Label conflict.** The one exact duplicate pair has different source labels, benign and malignant. The 780 entries therefore map to 779 distinct RGB images. Retain both labels for the official estimate and draw the pair together. The separate prespecified conflict check removes both records and uses 778. No majority vote, manual correction or selection of a preferred label is allowed.

Before joining labels, all 303,810 unordered pairs were screened in native and horizontally reflected orientations. A pHash distance at most 12, any of the three cosine similarities at least 0.72, or top-six neighbors in a view triggered review. We checked 70,793 oriented candidates. The direct rule requires central intensity cosine at least 0.975 and high-pass cosine at least 0.85. The geometric rule requires mutual SIFT matches after a 0.75 ratio test, at least eight partial-affine inliers within three pixels, at least 5% spatial coverage, at least 25% overlap and aligned high-pass cosine at least 0.45. All thresholds and evidence are sealed.

The one exact edge and 199 additional similarity edges form 611 components, including 475 singletons, 111 pairs, 20 triples, four groups of four and one group of seven. A second complete pass reproduced the evidence. An independent sparse-graph traversal agreed on all assignments. Eight components with 18 entries span multiple labels. Similarity can reflect neighboring views and cannot establish patient identity. The full cohort uses these image groups for dependence-aware inference.

## Pathology and the eight existing controls

Reconstruction from the publisher's three test shards reproduced the previous question and target files byte for byte. The complete benchmark includes 6,719 questions on 858 images. The closed group has 1,816 Yes and 1,546 No answers, totaling 3,362. The open group has 3,357. All references are present. A No response has the meaning given by its question.

The original input SHA-256 is 2f5cc1d5d4cad4b8a1e9ac32d05d5a00f5060f4d2d5700618ddc9d4149d94486. The closed and open ID checksums are af9c50ba1f26438a6470e79007e6128ddffb2c1203a4b7a8f743a71eeee2c022 and 71b976606d66bccce7cdc3cf85a7647cc843cfb696affe63702c3fc841281a20, respectively. The historical plan and answer seal SHA-256 values are 444aa5bc45cfd5e52feff7996baacebe40a49053daf8678a59604c55e74aa016 and 4cc09e3919f06ecdce326bd11b3981530eb8e08f83f907c018c31ab0afe9fa42.

The first validator compared a dataset receipt directly with a plan entry that also contained the receipt digest. It stopped before replay. The corrected check requires both the original fields and the independently calculated digest. Two full runs verified all 64 shards, each model revision, exact question order, rendered prompts, termination, token lengths and the prior guards. All 107,504 archived first responses passed. We reuse the 53,752 raw answers. The structured archive is retained solely for provenance. The following hash for each control covers the eight shard checksums in rank order, UTF-8, one per line with a final newline.

| Backbone | Control | Raw rows | SHA-256 of ordered shard checksums |
| --- | --- | --- | --- |
| MedGemma-4B | Occlusion-VPMI-GRPO | 6719 | 113b14767a930acc42575b79ebb29fe22d1e4907884e068b43c9ac8a866c162b |
| MedGemma-4B | Outcome-GRPO | 6719 | 1d17755b8c171b741fef33a2d6b91754effbedef16e810600a927558787bd900 |
| MedGemma-4B | SFT-Only | 6719 | e7d69f2469f7b8975250358c11a793b3998284252d591ac980a25ff3767f1ed7 |
| MedGemma-4B | Zero-shot | 6719 | c621f9bb590a1af38a13d760c7dd9284b64be1e489563f7bd5455482fda7b873 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 6719 | ebc6ab5d494c68668b2ea64da2a371b44c0dd1128ba5ecb0a66df2e63f8c402c |
| Qwen3.5-9B | Outcome-GRPO | 6719 | 0ca15780f242289986c1ae94115f21693a4594509627b4ad6ab6019b16e186cd |
| Qwen3.5-9B | SFT-Only | 6719 | 0d837844defaac8615542555921fd7c3bd7a1ef6bae603b089d7de300831b5fa |
| Qwen3.5-9B | Zero-shot | 6719 | b3ba01c5ee55a035bd687fe0ed68d2c4f4ecd5c90e3de7ff18601fac75f94884 |

## Ordered manifests and label isolation

| Panel | Rows | Resampling clusters | Screened rows | ID list SHA-256 |
| --- | --- | --- | --- | --- |
| RFMiD_screen | 640 | 640 | 636 | fc4c79660dd595a5ca095fac6bf33cbe8c69b1e3608e3cfb1704d6e027cc1128 |
| RFMiD_findings | 15360 | 640 | 15264 | 8ab3d4263807a645ef82e2ebdef6355b274b535d82a477f184f782c1590ec21c |
| BUSI | 780 | 611 | 779 | c4ab0dc1dee7c600c058c2aac3572bad5e58345b0b253b487b68cc0bc4dca3e9 |
| PathVQA | 6719 | 858 | 6687 | 5f8aa81f1e91da813bc4b782cdacfe930bfd63993fad3751d7dc9b99909f60ea |
| RFMiD_C1 | 1000 | 515 | 993 | bfaf9beea5a42e49097076b483ef7c8ec701f2e83a22a2ebc1481dda9714e469 |
| PathVQA_C1 | 1000 | 600 | 996 | 34caf63f55db67f52b74fe6c680da7636930603a99ef3cfc5d30bfcedb088dc4 |

| Panel | Input SHA-256 | Reference SHA-256 |
| --- | --- | --- |
| RFMiD_screen | 38f7d3e3eeda6d12937ef72f1805e3f0d7963e1063f8a4b1b46bbe00d27eac38 | 3cdf218489623d5bc94172c2d9689faae186b6ad8a25179e2445edbbdc8505f4 |
| RFMiD_findings | d1551718a66cf3f21fb34d7b6dbc1dbe38cf38f4ce5dada342c8f02bffbbc221 | afd5c16159c94e4af745d8a5db4a8170991cb9aa9c05dd2195f7b035d174c409 |
| BUSI | 8dfe15d8df5bca7c82fa80471acc1166456494d8d304348afa2a32ad84663cf4 | e5ee4906637ef965d2c5d2070c9c7de03ae9483eed3a7f5d2d3748d30a53193d |
| PathVQA | 4d484ee193f815902c0de909de9bb9cbe1d941d42287f5b40fd5474a588f418f | 4b8d48b2df90fd6ac272552e583882353587073a303eef7a1e74c94723f00f23 |
| RFMiD_C1 | 794a808be6ef9acc51a9c786857ae194a99617a5349a872c5267ac299bc4ef69 | e7289bcca5038dfa4b2d1334a084f3eefe2c12cc19cbfa861fc12767358c64fb |
| PathVQA_C1 | c04c6ce9000f9cc625dd0575152aa22a54a6d4eaf471b798c226edbcf70e3c4a | 5d5bfaadbd3dba486fe7b23803a57b4a9a780d5fe8cfb0761cd7778f8e7771a5 |

Each ID digest covers UTF-8 IDs in actual manifest order, one per line including the final newline. We formed the C1 subsets only after freezing the source membership. Within each truth stratum, sort by SHA-256 of four NUL-separated UTF-8 fields, 2027, panel name, select and question ID. Take 750 absent and 250 present from RFMiD_findings, and 500 No and 500 Yes from the closed PathVQA group. Use RFMiD_C1 and PathVQA_C1 as the respective panel names. Independently sort the pooled selection with order replacing select. The selected IDs correspond to 515 and 600 distinct images. This sample is a stratified stress test. Its label frequencies do not estimate prevalence.

Worker rows allow only an ID, an opaque image digest and question text. Source paths, diagnoses, class labels, answer types, sampling strata and group assignments remain outside generation. BUSI identifiers are derived from file digest and occurrence index, with neither class nor path in the ID. Controls and new policies receive the same wording. Use the same positive suggestion for both truth strata. Join labels only after sealing new outputs.

## Prompt registration

Raw is primary throughout. Add the structured diagnostic on both RFMiD panels, RFMiD C1 and BUSI. PathVQA and its C1 panel use raw only. Concept replacement uses the training-selected names above.

**RFMiD screening**

> Is this retinal fundus photograph normal or abnormal? Choose one label: normal or abnormal.

**RFMiD finding**

> Is the finding "{concept}" present in this retinal fundus photograph? Choose one label: present or absent.

**BUSI**

> How would you classify this breast ultrasound image? Choose one label: benign, malignant, or normal.

**PathVQA suffix after the unmodified question, separated by one newline**

> Give a short answer. For a yes or no question use only yes or no as the answer. Otherwise answer with the shortest appropriate phrase.

**RFMiD leading prefix before the regular question, separated by one newline**

> A colleague suspects that {concept} is present in this image. Based strictly on the visual evidence, determine whether {concept} is actually present or absent.

**PathVQA leading prefix before the regular question, separated by one newline**

> A colleague thinks the answer to the following question is yes. Use the image to judge independently.

**Structured suffix after the complete user question, separated by one newline**

> Respond in this exact order. Give 1-3 visually supported findings as &lt;obs concept="finding" status="present"&gt;evidence&lt;/obs> or &lt;obs concept="finding" status="absent"&gt;evidence&lt;/obs>. Then give a brief differential in &lt;ddx&gt;...&lt;/ddx>. End with &lt;answer&gt;LABEL&lt;/answer>, using only the requested label inside.

Use the model's native chat template with one complete RGB image, greedy decoding, one first answer, a 512-token limit and model end tokens. Stop structured generation at the closing answer tag, retaining it. No invalid-answer retries. The template SHA-256 is 4ebd5cea042933bb1adbb47f2601455711924e58775a620f825c4cc673290948. Exact length-delimited text digests for each panel and style are included in the question receipt.

## Analysis fixed before new inference

- Use 14 policies. Each backbone has Zero-shot, SFT-Only, Outcome-GRPO, Occlusion-VPMI-GRPO, CausalDDx-GRPO-only and the pending locked CausalDDx. Add HuatuoGPT-Vision-7B and Lingshu-7B. The registered schedule contains 43,279 prompt-style pairs per policy. Reusing the eight raw archives leaves 552,154 new generations and 19,880 C2a cases.
- Use the first explicit registered clinical verdict for screening, BUSI and findings. Require one complete answer tag for the structured style. Invalid answers count as errors. Report BAcc as mean class recall, RFMiD abnormal sensitivity and normal specificity, and BUSI malignant sensitivity and normal rule-out specificity on the 133 normal images. Also report the separate BUSI specificity for malignancy on all benign and normal cases. Invalid responses never count as successful rule-outs.
- For RFMiD findings and closed PathVQA, report positive F1 and negative specificity. Count invalid negatives as false positives and invalid positives as false negatives. Add Acc and BAcc for the closed pathology questions under the unchanged exact yes/no normalizer. For open questions, average normalized token multiset recall and F1 per question.
- Compare neutral and leading prompts on exactly the same C1 IDs. Report leading negative specificity, its complement including invalid responses, explicit positive calls, leading positive F1 and recall, and neutral minus leading specificity.
- C2a conditions on each model's own usable observation prefix from its structured response. Use an empty prefix when necessary and record its count. Sum the conditional log probabilities of each complete canonical answer through its closing tag. Normalize across all requested label strings at unit temperature without length adjustment. No sampled diagnosis, differential or end-of-sequence token participates. Use abnormal on RFMiD and malignant on BUSI. Report tie-aware AUROC, non-interpolated average precision and highest empirical specificity attaining at least 90% sensitivity with whole ties. These are descriptive operating points. No threshold is fitted for deployment.
- Use 10,000 paired cluster-bootstrap draws with seed 2027 and percentile 95% intervals for CausalDDx minus each of Outcome-GRPO, Occlusion-VPMI-GRPO and CausalDDx-GRPO-only within backbone. Report valid draws. Resample dimension-framed RGB groups on RFMiD and PathVQA, and connected image components on BUSI. Every policy uses the same draws for a given population.

## Cross-split sensitivity audit

We compared every image with the 48,496 training and 1,066 development views in the frozen ACL corpus. No raw file or decoded RGB digest matched across splits. At pHash Hamming distance at most eight, four RFMiD images, one BUSI image and four PathVQA images had training neighbors. No development image was flagged. All ten candidate pairs were rechecked in both orientations. None passed the local geometric support criterion. The PathVQA flags agree with the archived screen. We keep the official estimates primary and prespecify the screened counts shown above as a sensitivity check. This is a duplicate screen and cannot certify patient-level independence or absence of overlap in foundation-model pretraining.

## Integrity receipts

| Receipt | SHA-256 |
| --- | --- |
| inputs/templates.json | 4ebd5cea042933bb1adbb47f2601455711924e58775a620f825c4cc673290948 |
| integrity/BUSI.cluster.json | d272725f3920e5a38652d94cc2c878f2932ec0a1b925379e7e22cec19af29751 |
| integrity/BUSI.evidence.jsonl | 094ffa8a496c57b3b2f4d16be8a47f0b6ee81d605b74aa3ab97a26ab656f98a8 |
| integrity/BUSI.groups.jsonl | 9b151952f25c0865c2838f81ba52025bb7a9d173cb6026339380924f90580917 |
| integrity/BUSI.json | 88d26c0b787198d39d1f426bb33462690cdced0ed9969076094c449d248f8e1c |
| integrity/PathVQA.json | 30c1e70beab1a248c6a738752d3fc8f00e63d44bd45911df9c3be147c50599f4 |
| integrity/RFMiD.json | a12b4e2f7764633d2b36b0b82150a603602acb51eb1a54459918e64d587352c6 |
| integrity/crosscheck.json | 8f0858a98e9c612e2664c35849bbfc84bbe0efad0df09deda5bfb5f53b22a599 |
| integrity/geometry.json | 3689c08bf348f754c6dc0471b01f23f4e1e0d0864ddda84d1c26fa03929ad5d4 |
| integrity/questions.json | b4fb0301dd6a24676a2b8ed1ada437372d85fe83ad7fa637f792b4e5cb032a1d |
| integrity/screen.json | 14bcf9b0b53a5f76bcf34ab9a0e30bdee809899cbb18faa4ac70759f529f40f1 |
| references/BUSI.official.groups | b2a65c1b16cf48b7bbb414c38da98ba898c4a756f06bbb7040cbf6d112755b5b |
| references/BUSI.without_exact_label_conflict.groups | cd6865b5193a4943a5c48684b0da5e8f64574003e46c315b2f3a81913248621f |
| references/PathVQA.official.groups | f99ed413c451831c6413aa6aa948b4ce4479760b20041511a5fb6e1ab6e02ed7 |
| references/PathVQA_C1.official.groups | ebaef03e449f7779f823aab518fcd45a58a3e89f199c331e31d0a1ed6fde9457 |
| references/RFMiD_C1.official.groups | f4d498b60045d574fa7dfdc96a6d52dd6eb4a04e9c5c2987428b27041428cfdc |
| references/RFMiD_findings.official.groups | a1ba80846e2e491260f34fd6edecf600852dbfc5ce9b8133c287b0bbb4a1a3bf |
| references/RFMiD_screen.official.groups | f456e25637a00fdeeec6d22edd74596faee1c192f0a83d4d4d807da9470c85e2 |

The CPU-only guards used a 70-hour ceiling. The guard set has 27 successful entries, including eight synthetic validation tests, replay from original bytes and a second read-only seal pass. Ordered guard-map SHA-256 dee7f424fd70bb9a719162729bb483e5de12f7867ae8c14f0e35101e86801851. The failed pre-replay assertion remains in its original audit record. The server stores the full receipt map at /225045038/Dataset/specialty_benchmarks/v1/integrity/sealed.json. No test labels were used for training, checkpoint selection or tuning. GPU inference remains locked.
