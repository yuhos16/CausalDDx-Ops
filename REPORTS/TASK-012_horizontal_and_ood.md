# TASK-012 · Validate three local medical references

## Validate three local medical references · 2026-12-19T06:04:49Z

The compatibility audit checked the three specified local model paths. 1 of three passed structural and native input checks. Each eligible reference must also render all views and generate successfully before any result is admitted. A failed or partial run cannot stand in for a clinical score. No reference received an adapter or a clinical calibration pass.

The seven tasks use the same 39,151 clinical questions in each prompt style. Analyze raw and structured answers independently with the first-generation parser. Count every unparsed decision as wrong. Keep the nested DDI skin-tone subgroup separate. No constrained retries or replacements are allowed. The complete eight-rank prediction receipt precedes the label join for each model.

| Key | Display name | Path | Architecture | Local weights | Manifest SHA-256 | Status |
| --- | --- | --- | --- | --- | ---: | ---: |
| lingshu_7b | Lingshu-7B | /225045038/models/Lingshu-7B | Qwen2_5_VLForConditionalGeneration | 4 shards, 729 tensors, 16,584,333,312 weight bytes | e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56 | READY |
| hulu_med_7b | Hulu-Med-7B | /225045038/models/Hulu-Med-7B | HulumedQwen2ForCausalLM | 4 shards, 779 tensors, 16,089,489,888 weight bytes | d26b54f79c796d6667a0378aa511d0c39f4739d45d5e6280b5eb5cbb155fe0b4 | UNAVAILABLE |
| llava_med_mistral_7b | LLaVA-Med-v1.5-Mistral-7B | /225045038/models/llava-med-v1.5-mistral-7b | LlavaMistralForCausalLM | 4 shards, 686 tensors, 15,132,438,528 weight bytes | 9a66825819cd641e765f75c4838182ddc717f69054514361ecf727a8e807631d | UNAVAILABLE |

| Key | Stage | Diagnostic | Receipt SHA-256 |
| --- | --- | --- | ---: |
| lingshu_7b | native input checks | Eligible for the common single and dual image generation check. | 746580c262a4b7427b6936aba219ecdef92771c66ea66b7556187a35cf299b7f |
| hulu_med_7b | native configuration | ValueError The repository /225045038/models/Hulu-Med-7B contains custom code which must be executed to correctly load the model. You can inspect the repository content at /225045038/models/Hulu-Med-7B . You can inspect the repository content at [URL] Please pass the argument 'trust_remote_code=True' to allow custom code to be run. | fa8f9659c71deb60ed65fa5ed8c0789c7cbc68fe007fb4b4cc6e7de527b16a53 |
| llava_med_mistral_7b | native configuration | ValueError The checkpoint you are trying to load has model type 'llava_mistral' but Transformers does not recognize this architecture. This could be because of an issue with the checkpoint, or because your version of Transformers is out of date. You can update Transformers with the command 'pip install --upgrade transformers'. If this does not work, and the checkpoint is very new, then there may not be a release version that supports this model yet. In this case, you can get the most up-to-date code by installing Transformers from source with the command 'pip install git+[URL] | 7c322bf9c658873b444035314943dff7f2317dba5d7fe7e413e719fb53f3fd8b |

We separately checked the installed vLLM registry. Qwen2_5_VLForConditionalGeneration was registered. HulumedQwen2ForCausalLM and LlavaMistralForCausalLM were both absent. To distinguish a disabled custom loader from an unusable model, we also ran the local Transformers loading paths offline, including the provided Hulu-Med code, without reading any clinical images or joining labels.

Hulu-Med configuration and model construction on the meta device succeeded. In the base environment processor import failed with ImportError libGL.so.1: cannot open shared object file: No such file or directory. Restoring the existing project headless OpenCV dependency allowed processor construction. Passing in-memory image objects failed with TypeError Object of type Image is not JSON serializable. We then used actual local file paths as in the provided image example. Both one and two synthetic 224 by 224 inputs failed with KeyError 'common_kwargs' in processing_hulumed.py, _merge_kwargs, line 829, while indexing the modality annotations on this Transformers build. LLaVA-Med configuration still failed with the llava_mistral ValueError recorded above. Its AutoProcessor path returned a text-only LlamaTokenizer. Neither architecture was substituted or patched, and neither has a score.

| Local launch check | Result SHA-256 | Check SHA-256 | Guard SHA-256 |
| --- | ---: | ---: | ---: |
| compat | 09f5d5ca101b92118bdd3cd424c3fec9822ac77127689e38355841694c752ab1 | ca4ad756d80277d950ca295d090b40dba97c84952086602f81b0a3c5dd015839 | ed33ce988905c7378e39338e008f7c1e479390f0b21deaedfd075fd1b64955ed |
| dependencies | eca68cb3153ca71239c9060bfa2e7c598b3c58e7129d92fb8ae3052e33a1d5b0 | 528a1761161924502c8aa83eb8458059ea7cc725293438ffddd7c86ac3b3cff7 | 52c7492be87e4be5c286226310f5da9dd4d2c8778e8a910fa9b432099d49b763 |
| templates | 127b650056d1df089b52fcfdd63bb4054f7ef976f266e4720e6380bc37959b92 | 8f2c0d36c804ec97114789b14053db7645fb3fcaebd21afe315dc5e5f4c12c5b | 8f8638d81198c847307333e088ce100e987810c08839cf8edc1fd0253f8db245 |

Local manifest digests cover verified weight, tokenizer and configuration file bytes. They do not identify an upstream Hub revision. Package versions are {'safetensors': '0.7.0', 'torch': '2.10.0', 'transformers': '5.5.0.dev0', 'vllm': '0.17.1'}. Code revision a039f0184e0110618d3d179cf41a716662f3990e. Inspection SHA-256 7f346b49c43ba74ca20e853cc9c56ab797526a798cff1dfec6328e5c921a39f1. Model inventory SHA-256 e1e13b203c2cd58d45c7166cf9e61669605c76c8894002557ab28c71fa88087e.

## Start Lingshu-7B zero-shot evaluation · 2026-12-19T06:05:03Z

Eight workers use the original clinical questions and both fixed prompt styles. No labels enter the inference process. Each worker runs synthetic one-view and two-view checks before opening the evaluation input manifests. Model manifest digest e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56.

## Score Lingshu-7B on the seven fixed clinical tasks · 2026-12-19T06:23:30Z

The 56 output shards contain 78,302 first responses. Unparsed totals are 966 of 39,151 structured answers and 12 of 39,151 raw answers. The 207 dark skin tone DDI cases overlap the overall DDI sample. The subset is excluded from these totals. Unparsed responses count as errors. We report all fixed endpoints, including any above the format review threshold.

Clinical scores are percentages. Malignant sensitivity is melanoma recall for Derm7pt. Macro F1 on the three finding panels is the average finding-level positive F1. A dash marks inapplicable endpoints.

| Panel | Split | Style | n | Acc | BAcc | Macro F1 | Malignant sensitivity | Negative specificity | Positive F1 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DDI | full_ood_656 | raw | 656 | 73.48 | 61.24 | 62.05 | 35.67 | — | — |
| DDI | V-VI | raw | 207 | 68.12 | 57.43 | 57.07 | 37.50 | — | — |
| DDI | full_ood_656 | structured | 656 | 71.95 | 63.24 | 63.51 | 45.03 | — | — |
| DDI | V-VI | structured | 207 | 67.15 | 63.35 | 60.49 | 56.25 | — | — |
| Derm7pt | official_test_diagnosis | raw | 395 | 47.09 | 41.19 | 35.07 | 59.41 | — | — |
| Derm7pt | official_test_diagnosis | structured | 395 | 55.44 | 43.77 | 36.39 | 32.67 | — | — |
| Derm7pt_findings | official_test_checklist | raw | 2765 | 71.68 | — | 33.26 | — | 82.43 | 41.61 |
| Derm7pt_findings | official_test_checklist | structured | 2765 | 66.69 | — | 44.52 | — | 67.13 | 49.81 |
| Fitzpatrick17k | ood_3k | raw | 3000 | 77.00 | 77.00 | 76.90 | 70.27 | — | — |
| Fitzpatrick17k | ood_3k | structured | 3000 | 74.10 | 74.10 | 74.31 | 69.27 | — | — |
| IU-Xray | test_explicit | raw | 607 | 93.74 | — | 42.47 | — | 97.12 | 60.42 |
| IU-Xray | test_explicit | structured | 607 | 76.77 | — | 26.42 | — | 80.76 | 19.43 |
| MedThinkVQA | test | raw | 720 | 41.25 | — | — | — | — | — |
| MedThinkVQA | test | structured | 720 | 37.22 | — | — | — | — | — |
| SkinCon | test_content_grouped | raw | 31008 | 76.10 | — | 17.67 | — | 76.38 | 28.04 |
| SkinCon | test_content_grouped | structured | 31008 | 69.50 | — | 15.74 | — | 69.12 | 24.12 |

| Panel | Split | Style | n | Invalid | Capped | Both | Invalid % | 1% review |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DDI | full_ood_656 | raw | 656 | 0 | 0 | 0 | 0.000 | below |
| DDI | V-VI | raw | 207 | 0 | 0 | 0 | 0.000 | below |
| DDI | full_ood_656 | structured | 656 | 3 | 0 | 0 | 0.457 | below |
| DDI | V-VI | structured | 207 | 0 | 0 | 0 | 0.000 | below |
| Derm7pt | official_test_diagnosis | raw | 395 | 12 | 0 | 0 | 3.038 | review |
| Derm7pt | official_test_diagnosis | structured | 395 | 8 | 0 | 0 | 2.025 | review |
| Derm7pt_findings | official_test_checklist | raw | 2765 | 0 | 0 | 0 | 0.000 | below |
| Derm7pt_findings | official_test_checklist | structured | 2765 | 20 | 1 | 1 | 0.723 | below |
| Fitzpatrick17k | ood_3k | raw | 3000 | 0 | 0 | 0 | 0.000 | below |
| Fitzpatrick17k | ood_3k | structured | 3000 | 22 | 17 | 17 | 0.733 | below |
| IU-Xray | test_explicit | raw | 607 | 0 | 0 | 0 | 0.000 | below |
| IU-Xray | test_explicit | structured | 607 | 124 | 91 | 91 | 20.428 | review |
| MedThinkVQA | test | raw | 720 | 0 | 0 | 0 | 0.000 | below |
| MedThinkVQA | test | structured | 720 | 63 | 42 | 42 | 8.750 | review |
| SkinCon | test_content_grouped | raw | 31008 | 0 | 0 | 0 | 0.000 | below |
| SkinCon | test_content_grouped | structured | 31008 | 726 | 602 | 602 | 2.341 | review |

| Panel | Inputs SHA-256 | Predictions SHA-256 | Targets SHA-256 |
| --- | ---: | ---: | ---: |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 496258ff47b9c7ee56437189bdc345799b43d7f478f30806cd2629156e2d30c7 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 2bf4641387c988bbd6a7eb65f78cf332cec24d562e500221e2dfefc32affd631 | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 20b76e11e43ab3fa480072e29423dc637f4a12fa6fc5706731fd8e90dd8cb1cd | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 024987efd5fef7f0aafcd7568e3732d496c3cddea2933569e015c490dccf851a | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | ce78f7d1260cb3f8ead2dc9130fdfb4420beac9dd2a4b9b2985940e78a934aa8 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | d64f241b8d5993aa870bdf6a0d935daf55c73520cbce9d49a2a619a3cf4d3e4e | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | bbdb3e56a0b8af2a2637bac13a4a88196e5e9fcc42442fff8b95f0aac3f4fa14 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |

The input-only seal has SHA-256 ff25945eba2eb2dea37c3a6ca84e4ed32459cc49d8c55783b28adb564338fbd9. The complete outcome record is fb081440da6879f3826afd587176a148c2ee01137cfc442cee372a7883da4768. The staged code inventory pins the model by its local file digest.

## Freeze blank-view contrasts and the matched MedGemma head protocol · 2026-12-19T06:23:55Z

Four frozen SFT or Outcome adapters will each use one strength from 0.5 and 1.0. The selection criterion is mean domain accuracy on the 573 screened development items with ties favoring 0.5. Count all unparsed decisions as errors. Clinical test answers and sample scores play no role. Both initial policies use step 2,643. Both Outcome policies use step 600. The seven-panel MedGemma attention baseline uses only the SFT weights.

[Leng et al.](https://arxiv.org/pdf/2311.16922) supply the clean-image plausibility cutoff. We use beta 0.1. We substitute a blank normalized image for the noisy contrast view and take the greedy maximum of clean logits plus alpha times clean minus blank. The two branches receive the same output tokens. This adaptation tests a particular contrast and decoding rule. It does not imply a direction of effect on specificity. Each arm includes clean Transformers generation on exactly the same inputs and batch ordering.

[VGRefine](https://openreview.net/pdf?id=yTHTv6djD4#page=57) supplies the attention comparison. Following the prior Qwen protocol, select the twenty full-context heads with lowest average KL on the identical 126 COCO128 image and label pairs. Use their mean attention to suppress the lower half of image values for question tokens at decoder layer sixteen. Retain native masks and the original cache. The two architectures have different attention stacks. Both use raw and structured prompts across all seven panels. The blank-view intervention uses the structured prompts on diagnosis, checklist, DDI, MedThinkVQA and SkinCon. All new clinical predictions are sealed before scoring.

Program revision a039f0184e0110618d3d179cf41a716662f3990e. Plan c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. Development screen 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be. COCO manifest 4cc53f2e9209fd1b0c64d24ede918a10b832247d7a4a9e9b162c12a642b1c189. Qwen selection 53bba835fc54037c96ba1a3ce8b17eb15778b0a19d2d7eb996a049492b22e824.

| Arm | Source policy | Model and adapter revision |
| --- | --- | ---: |
| mg4_outcome | mg4_outcome_acl_v2 | 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| mg4_sft | mg4_sft_acl_v2 | 290cda5eeccbee130f987c4ad74a59ae6f196408+4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 |
| q9_outcome | q9_outcome_acl_v2 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| q9_sft | q9_sft_acl_v1 | c202236235762e1c871ad0ccb60c8ee5ba337b9a+58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd |

## Collect dev decoding responses for q9_sft · 2026-12-19T06:24:10Z

Eight ranks started at 2026-12-19T06:24:08.725298+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process.

## Collect dev decoding responses for q9_outcome · 2026-12-19T06:25:48Z

Eight ranks started at 2026-12-19T06:25:46.567466+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process.

## Collect dev decoding responses for mg4_sft · 2026-12-19T06:27:11Z

Eight ranks started at 2026-12-19T06:27:09.595604+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process.

## Collect dev decoding responses for mg4_outcome · 2026-12-19T06:28:32Z

Eight ranks started at 2026-12-19T06:28:29.970369+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process.

## Lock four development strengths and the COCO head ranking · 2026-12-19T06:30:12Z

All 4,584 development responses were sealed before choosing the four strengths. The MedGemma attention reference used 126 COCO pairs. Its layer sixteen mask type is sliding attention. Head ranking used 40 full-context candidates. Selected layer and head pairs below use zero-based coordinates. The applied intervention layer number is one-based. Accuracy is in percent with the number of unparsed responses in parentheses.

| Arm | Alpha | Derm7pt / 181 | SkinCon / 301 | IU-Xray / 91 | Mean | Locked |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_outcome | 0.5 | 68.508 (1) | 88.040 (0) | 95.604 (0) | 84.0509 | yes |
| mg4_outcome | 1.0 | 66.298 (1) | 88.040 (0) | 95.604 (0) | 83.3142 |  |
| mg4_sft | 0.5 | 63.536 (0) | 89.037 (0) | 97.802 (0) | 83.4582 |  |
| mg4_sft | 1.0 | 65.746 (0) | 88.040 (0) | 96.703 (0) | 83.4963 | yes |
| q9_outcome | 0.5 | 69.613 (0) | 88.704 (0) | 97.802 (0) | 85.3733 |  |
| q9_outcome | 1.0 | 70.166 (1) | 88.704 (0) | 97.802 (0) | 85.5574 | yes |
| q9_sft | 0.5 | 66.851 (0) | 88.704 (0) | 98.901 (0) | 84.8187 |  |
| q9_sft | 1.0 | 68.508 (0) | 87.375 (0) | 98.901 (0) | 84.9283 | yes |

Selected heads [[23, 3], [17, 1], [5, 5], [23, 2], [5, 2], [17, 0], [23, 7], [5, 3], [17, 5], [29, 6], [5, 4], [17, 3], [29, 5], [29, 7], [17, 2], [23, 0], [23, 1], [23, 6], [29, 4], [11, 4]]. Development seal 5eefd1a4f74f4fea04b89de2f4a17c2f5968355e2b0f673f094d4d408bf828ad. Selection f6834d6dc6794e5ccb5e24de671e0c658e4f923774b629c228f23bfe050e0ad7. Calibration 63ec80b2a2832a4f821d7c0b2353c3488bffa2479c36857e61d86d7d0b30e1f4. Any later result uses these immutable records.

## Collect test decoding responses for q9_sft · 2026-12-19T06:30:26Z

Eight ranks started at 2026-12-19T06:30:25.132234+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process.

## Collect test decoding responses for q9_outcome · 2026-12-19T07:03:05Z

Eight ranks started at 2026-12-19T07:03:03.536833+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process.

## Collect test decoding responses for mg4_sft · 2026-12-19T07:34:54Z

Eight ranks started at 2026-12-19T07:34:52.824253+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process.

## Collect test decoding responses for mg4_outcome · 2026-12-19T08:34:20Z

Eight ranks started at 2026-12-19T08:34:18.233336+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process.

## Seal 405412 first answers before the label join · 2026-12-19T09:00:25Z

The four blank-view panels contain 142,176 structured responses in total. Each is paired with a clean greedy Transformers response. MedGemma SFT also supplies a structured and raw attention comparison on all 39,151 questions per style, with clean structured outputs reused where the panels overlap. The registered question identifiers, prompt hashes, token counts, grids and batch order matched across interventions. Test seal 1bf557165adc8cd28ec56cc14fb4fdef25dab06231c4001553aed658f23d4808. Selection 63ec80b2a2832a4f821d7c0b2353c3488bffa2479c36857e61d86d7d0b30e1f4.

## Pair clinical decoding conditions on q9_sft · 2026-12-19T09:01:44Z

The Qwen3.5-9B source q9_sft_acl_v1 used development-selected alpha 1.0 and the fixed plausibility threshold 0.1. A total of 12 verified clinical records enter the ledger. The paired comparison uses clean greedy decoding in the same Transformers implementation. Specificity changes include both explicit false positives and invalid answers. Their signs are empirical and cannot be deduced from the verifier bound. Score SHA-256 b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af.

### First answers

Rates are percentages. The flag indicates at least 1% unparsed. Invalid answers count as errors. Finding panels use positive F1 and negative specificity. The held-out names and skin tone subgroup are nested.

| Method | Panel | Style | N | Acc | BAcc | Macro F1 | Mal. sens. | Pos F1 | Neg. spec. | Invalid | Capped | Both | Flag |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean HF | DDI | structured | 656 | 51.22 | 59.44 | 50.59 | 76.61 | — | — | 0 | 0 | 0 |  |
| Clean HF | DDI V–VI | structured | 207 | 47.83 | 55.86 | 46.63 | 70.83 | — | — | 0 | 0 | 0 |  |
| Clean HF | Derm7pt | structured | 395 | 71.39 | 44.68 | 44.88 | 55.45 | — | — | 0 | 0 | 0 |  |
| Clean HF | Checklist | structured | 2765 | 81.16 | — | 39.67 | — | 46.89 | 97.48 | 0 | 0 | 0 |  |
| Clean HF | MedThinkVQA | structured | 720 | 43.33 | — | — | — | — | — | 0 | 0 | 0 |  |
| Clean HF | SkinCon | structured | 31008 | 93.61 | — | 33.56 | — | 62.45 | 94.41 | 0 | 0 | 0 |  |
| Clean HF | SkinCon unseen | structured | 6460 | 96.30 | — | — | — | 31.52 | 98.08 | 0 | — | — |  |
| Blank VCD | DDI | structured | 656 | 54.73 | 60.48 | 53.39 | 72.51 | — | — | 0 | 0 | 0 |  |
| Blank VCD | DDI V–VI | structured | 207 | 49.28 | 51.71 | 46.39 | 56.25 | — | — | 0 | 0 | 0 |  |
| Blank VCD | Derm7pt | structured | 395 | 72.15 | 47.32 | 46.63 | 67.33 | — | — | 0 | 0 | 0 |  |
| Blank VCD | Checklist | structured | 2765 | 77.03 | — | 58.73 | — | 61.58 | 78.46 | 0 | 0 | 0 |  |
| Blank VCD | MedThinkVQA | structured | 720 | 43.06 | — | — | — | — | — | 0 | 0 | 0 |  |
| Blank VCD | SkinCon | structured | 31008 | 83.60 | — | 22.04 | — | 42.67 | 82.86 | 0 | 0 | 0 |  |
| Blank VCD | SkinCon unseen | structured | 6460 | 81.04 | — | — | — | 17.62 | 81.18 | 0 | — | — |  |

### Effect relative to the matched clean control

Structured answers. Intervals are paired percentage point changes over 10,000 case, image or study resamples under the original endpoint definitions. Derm7pt diagnostic draws preserve class counts. These intervals describe case variation at fixed weights.

| Method | Panel | N | Units | Acc | BAcc | Mal. sens. | Pos F1 | Neg. spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Blank VCD | DDI | 656 | 656 | +3.51 [+0.46, +6.55] | +1.05 [-2.37, +4.43] | -4.09 [-10.00, +1.70] | — | — |
| Blank VCD | DDI V–VI | 207 | 207 | +1.45 [-3.86, +7.25] | -4.15 [-11.30, +3.03] | -14.58 [-27.50, -2.04] | — | — |
| Blank VCD | Derm7pt | 395 | 395 | +0.76 [-1.77, +3.29] | +2.65 [-2.55, +7.86] | +11.88 [+5.94, +18.81] | — | — |
| Blank VCD | Checklist | 2765 | 395 | — | — | — | +14.69 [+10.05, +19.54] | -19.02 [-21.57, -16.63] |
| Blank VCD | MedThinkVQA | 720 | 720 | -0.28 [-2.22, +1.67] | — | — | — | — |
| Blank VCD | SkinCon | 31008 | 644 | — | — | — | -19.78 [-20.96, -18.62] | -11.54 [-12.04, -11.05] |
| Blank VCD | SkinCon seen | 24548 | 644 | — | — | — | -16.92 [-17.97, -15.85] | -10.06 [-10.48, -9.64] |
| Blank VCD | SkinCon unseen | 6460 | 644 | — | — | — | -13.90 [-19.42, -8.34] | -16.89 [-18.08, -15.72] |

### Negative transitions

Gains and losses include parse changes. Explicit false positives and invalid calls are disjoint counts.

| Method | Panel | Negatives | Clean FP | New FP | Clean invalid | New invalid | Present to absent | Absent to present | Gains | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Blank VCD | Checklist | 2066 | 52 | 445 | 0 | 0 | 0 | 393 | 0 | 393 |
| Blank VCD | SkinCon | 29002 | 1622 | 4970 | 0 | 0 | 0 | 3348 | 0 | 3348 |
| Blank VCD | SkinCon seen | 22715 | 1501 | 3787 | 0 | 0 | 0 | 2286 | 0 | 2286 |
| Blank VCD | SkinCon unseen | 6287 | 121 | 1183 | 0 | 0 | 0 | 1062 | 0 | 1062 |

### Structured diagnostic traces

Joint uses exact checklist names. The numerator requires correct diagnosis and three supported observations. Direct refers to separate checklist questions. Repeat counts cases.

| Method | Correct / 395 | Valid / 395 | Joint / 395 | Joint with positive | True positive / 699 | False positive / 2066 | Direct TP / 699 | Repeat / 395 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean HF | 282 | 395 | 146 | 27 | 134 | 35 | 230 | 0 |
| Blank VCD | 285 | 395 | 134 | 61 | 283 | 190 | 509 | 1 |

### Paired trace changes

Entries are differences in percentage points against clean decoding with 95% paired intervals.

| Method | Joint | Joint with positive | True positive coverage | Direct sensitivity |
| --- | ---: | ---: | ---: | ---: |
| Blank VCD | -3.04 [-8.10, +2.03] | +8.61 [+4.81, +12.41] | +21.32 [+18.25, +24.38] | +39.91 [+35.50, +44.32] |

### Check of the inference backend

The previous vLLM results use the same input IDs and prompt hashes. Different backend numerics can change greedy tokens. Changed counts are based on extracted decisions.

| Panel | N | Changed | Previous Acc | Clean Acc | Previous invalid | Clean invalid |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DDI | 656 | 24 | 50.91 | 51.22 | 0 | 0 |
| Derm7pt | 395 | 3 | 70.89 | 71.39 | 0 | 0 |
| Checklist | 2765 | 19 | 81.41 | 81.16 | 0 | 0 |
| MedThinkVQA | 720 | 17 | 42.64 | 43.33 | 0 | 0 |
| SkinCon | 31008 | 91 | 93.60 | 93.61 | 0 | 0 |

### Local outputs

Each hash covers the concatenated eight rank files in rank order.

| Method | Panel | Output SHA-256 |
| --- | --- | ---: |
| Clean HF | DDI | 52acb440593ba49913d4e7eb7b2bf6aafc234ac3e6197f7abfe32e4d1806c85e |
| Clean HF | Derm7pt | 0ddb7467cc9f62dcab5b65a50f8d067764f582078db2a1862e80967501e285d6 |
| Clean HF | Checklist | 6236ceb1b44929a48eefd606dc7ff4bb60bcc77837cb178f6b5b8f372dd32da2 |
| Clean HF | MedThinkVQA | a6f66f31c91332e8ed91ddaa2183147004b75baef63042ebb9116d8e9f6279f9 |
| Clean HF | SkinCon | 160d8ed317c1a1f083b34abd65acb7ef89ebc7456c0028c17194ef45678e7789 |
| Blank VCD | DDI | 7de67b09afab0134a81de260cedd953527edc0505c82b225cb629abf7acef4de |
| Blank VCD | Derm7pt | 1b1919fe8ce62a37cf6865218ccc956d6f3a1b5476353f1a825edabf8617ca86 |
| Blank VCD | Checklist | be429b51341fc0d149c8a2cc446fad374fb807425f07d181b7384420c02b68b2 |
| Blank VCD | MedThinkVQA | 4832ecee7acafa48f6b43966172e7cc02e0f6190ab0844cec7cd0a4a7216101f |
| Blank VCD | SkinCon | e820b81aba363f25897f6e337b42c53448a5deaf1d50b37419c86d5f74a90080 |

## Pair clinical decoding conditions on q9_outcome · 2026-12-19T09:01:57Z

The Qwen3.5-9B source q9_outcome_acl_v2 used development-selected alpha 1.0 and the fixed plausibility threshold 0.1. A total of 12 verified clinical records enter the ledger. The paired comparison uses clean greedy decoding in the same Transformers implementation. Specificity changes include both explicit false positives and invalid answers. Their signs are empirical and cannot be deduced from the verifier bound. Score SHA-256 b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af.

### First answers

Rates are percentages. The flag indicates at least 1% unparsed. Invalid answers count as errors. Finding panels use positive F1 and negative specificity. The held-out names and skin tone subgroup are nested.

| Method | Panel | Style | N | Acc | BAcc | Macro F1 | Mal. sens. | Pos F1 | Neg. spec. | Invalid | Capped | Both | Flag |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean HF | DDI | structured | 656 | 61.59 | 64.56 | 59.09 | 70.76 | — | — | 0 | 0 | 0 |  |
| Clean HF | DDI V–VI | structured | 207 | 58.94 | 57.27 | 53.64 | 54.17 | — | — | 0 | 0 | 0 |  |
| Clean HF | Derm7pt | structured | 395 | 75.19 | 58.05 | 57.88 | 60.40 | — | — | 0 | 0 | 0 |  |
| Clean HF | Checklist | structured | 2765 | 81.59 | — | 54.08 | — | 61.99 | 89.11 | 0 | 0 | 0 |  |
| Clean HF | MedThinkVQA | structured | 720 | 43.47 | — | — | — | — | — | 0 | 0 | 0 |  |
| Clean HF | SkinCon | structured | 31008 | 93.66 | — | 34.28 | — | 62.88 | 94.40 | 0 | 0 | 0 |  |
| Clean HF | SkinCon unseen | structured | 6460 | 95.68 | — | — | — | 29.01 | 97.41 | 0 | — | — |  |
| Blank VCD | DDI | structured | 656 | 64.63 | 67.56 | 62.02 | 73.68 | — | — | 0 | 0 | 0 |  |
| Blank VCD | DDI V–VI | structured | 207 | 62.80 | 59.79 | 56.65 | 54.17 | — | — | 0 | 0 | 0 |  |
| Blank VCD | Derm7pt | structured | 395 | 73.92 | 55.97 | 54.89 | 64.36 | — | — | 2 | 0 | 0 |  |
| Blank VCD | Checklist | structured | 2765 | 80.69 | — | 62.16 | — | 65.86 | 83.06 | 0 | 0 | 0 |  |
| Blank VCD | MedThinkVQA | structured | 720 | 43.61 | — | — | — | — | — | 0 | 0 | 0 |  |
| Blank VCD | SkinCon | structured | 31008 | 92.28 | — | 31.17 | — | 59.30 | 92.66 | 0 | 0 | 0 |  |
| Blank VCD | SkinCon unseen | structured | 6460 | 94.30 | — | — | — | 28.68 | 95.72 | 0 | — | — |  |

### Effect relative to the matched clean control

Structured answers. Intervals are paired percentage point changes over 10,000 case, image or study resamples under the original endpoint definitions. Derm7pt diagnostic draws preserve class counts. These intervals describe case variation at fixed weights.

| Method | Panel | N | Units | Acc | BAcc | Mal. sens. | Pos F1 | Neg. spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Blank VCD | DDI | 656 | 656 | +3.05 [+0.46, +5.79] | +3.01 [+0.03, +6.03] | +2.92 [-2.30, +8.19] | — | — |
| Blank VCD | DDI V–VI | 207 | 207 | +3.86 [-0.98, +9.18] | +2.52 [-3.95, +9.13] | +0.00 [-11.76, +11.76] | — | — |
| Blank VCD | Derm7pt | 395 | 395 | -1.27 [-3.54, +1.01] | -2.09 [-8.30, +3.76] | +3.96 [+0.00, +8.91] | — | — |
| Blank VCD | Checklist | 2765 | 395 | — | — | — | +3.87 [+1.63, +6.27] | -6.05 [-7.26, -4.91] |
| Blank VCD | MedThinkVQA | 720 | 720 | +0.14 [-1.39, +1.67] | — | — | — | — |
| Blank VCD | SkinCon | 31008 | 644 | — | — | — | -3.58 [-4.27, -2.89] | -1.75 [-1.92, -1.58] |
| Blank VCD | SkinCon seen | 24548 | 644 | — | — | — | -3.35 [-4.02, -2.68] | -1.77 [-1.95, -1.59] |
| Blank VCD | SkinCon unseen | 6460 | 644 | — | — | — | -0.33 [-3.76, +3.27] | -1.69 [-2.05, -1.35] |

### Negative transitions

Gains and losses include parse changes. Explicit false positives and invalid calls are disjoint counts.

| Method | Panel | Negatives | Clean FP | New FP | Clean invalid | New invalid | Present to absent | Absent to present | Gains | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Blank VCD | Checklist | 2066 | 225 | 350 | 0 | 0 | 0 | 125 | 0 | 125 |
| Blank VCD | SkinCon | 29002 | 1623 | 2130 | 0 | 0 | 2 | 509 | 2 | 509 |
| Blank VCD | SkinCon seen | 22715 | 1460 | 1861 | 0 | 0 | 2 | 403 | 2 | 403 |
| Blank VCD | SkinCon unseen | 6287 | 163 | 269 | 0 | 0 | 0 | 106 | 0 | 106 |

### Structured diagnostic traces

Joint uses exact checklist names. The numerator requires correct diagnosis and three supported observations. Direct refers to separate checklist questions. Repeat counts cases.

| Method | Correct / 395 | Valid / 395 | Joint / 395 | Joint with positive | True positive / 699 | False positive / 2066 | Direct TP / 699 | Repeat / 395 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean HF | 297 | 395 | 163 | 55 | 223 | 97 | 415 | 0 |
| Blank VCD | 292 | 395 | 143 | 67 | 269 | 167 | 515 | 0 |

### Paired trace changes

Entries are differences in percentage points against clean decoding with 95% paired intervals.

| Method | Joint | Joint with positive | True positive coverage | Direct sensitivity |
| --- | ---: | ---: | ---: | ---: |
| Blank VCD | -5.06 [-9.37, -0.76] | +3.04 [+0.00, +6.08] | +6.58 [+3.91, +9.30] | +14.31 [+11.52, +17.22] |

### Check of the inference backend

The previous vLLM results use the same input IDs and prompt hashes. Different backend numerics can change greedy tokens. Changed counts are based on extracted decisions.

| Panel | N | Changed | Previous Acc | Clean Acc | Previous invalid | Clean invalid |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DDI | 656 | 21 | 61.74 | 61.59 | 0 | 0 |
| Derm7pt | 395 | 11 | 74.94 | 75.19 | 1 | 0 |
| Checklist | 2765 | 33 | 81.63 | 81.59 | 0 | 0 |
| MedThinkVQA | 720 | 7 | 43.33 | 43.47 | 0 | 0 |
| SkinCon | 31008 | 63 | 93.67 | 93.66 | 0 | 0 |

### Local outputs

Each hash covers the concatenated eight rank files in rank order.

| Method | Panel | Output SHA-256 |
| --- | --- | ---: |
| Clean HF | DDI | 6521424fcde8947f8c4f11ae5ef08d0c6cfa783ee9712e1daba1613c79c3e26c |
| Clean HF | Derm7pt | f4f0eda0154cf75b07c4ce173f32a46d04831cd365156765315bae7401a62c2e |
| Clean HF | Checklist | b35f5a8b2642f15469250a174b30655fcc0753829661072c391d025c0e5904f1 |
| Clean HF | MedThinkVQA | 46576a10adaa24e125bab6fa6bf244e940ff058f5ba2c335076b7bf939f5b011 |
| Clean HF | SkinCon | 3e22ea99b36ed3ed90fd2b8904b50ab2e4a3957ff9aa647c5d5528d2f54c98b2 |
| Blank VCD | DDI | 6b56f6470f173d7b8dbbc94292ff0088a51e7bda2a93b18f6739c046adc944fc |
| Blank VCD | Derm7pt | 9aa251bb4a5d2d663b1cd5c0a3b078e6b48bda8c32e82f4fd5154454167f7eeb |
| Blank VCD | Checklist | 6520136b4676492782d0a7d7db57939da804c49fe992b174b8f56155912eb112 |
| Blank VCD | MedThinkVQA | 377d9a53484676e0ff3a3254c5fd7ca2059df97bb7d9e05e69ecdf687f0b68b8 |
| Blank VCD | SkinCon | 921c34ee20da89bc9aafdf0c54ea014773b25e89d89d6b6bcaa01c96b33a64d0 |

## Pair clinical decoding conditions on mg4_sft · 2026-12-19T09:02:10Z

The MedGemma-4B source mg4_sft_acl_v2 used development-selected alpha 1.0 and the fixed plausibility threshold 0.1. A total of 38 verified clinical records enter the ledger. The paired comparison uses clean greedy decoding in the same Transformers implementation. Specificity changes include both explicit false positives and invalid answers. Their signs are empirical and cannot be deduced from the verifier bound. Score SHA-256 b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af.

### First answers

Rates are percentages. The flag indicates at least 1% unparsed. Invalid answers count as errors. Finding panels use positive F1 and negative specificity. The held-out names and skin tone subgroup are nested.

| Method | Panel | Style | N | Acc | BAcc | Macro F1 | Mal. sens. | Pos F1 | Neg. spec. | Invalid | Capped | Both | Flag |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean HF | DDI | raw | 656 | 50.61 | 37.26 | 44.65 | 9.36 | — | — | 250 | 18 | 18 | yes |
| Clean HF | DDI V–VI | raw | 207 | 40.10 | 29.74 | 40.25 | 10.42 | — | — | 109 | 10 | 10 | yes |
| Clean HF | DDI | structured | 656 | 61.59 | 59.44 | 56.91 | 54.97 | — | — | 0 | 0 | 0 |  |
| Clean HF | DDI V–VI | structured | 207 | 61.35 | 59.57 | 55.86 | 56.25 | — | — | 0 | 0 | 0 |  |
| Clean HF | Derm7pt | raw | 395 | 1.77 | 3.37 | 4.07 | 0.00 | — | — | 370 | 0 | 0 | yes |
| Clean HF | Derm7pt | structured | 395 | 63.80 | 43.76 | 37.83 | 21.78 | — | — | 0 | 0 | 0 |  |
| Clean HF | Checklist | raw | 2765 | 78.16 | — | 40.47 | — | 45.59 | 92.35 | 0 | 0 | 0 |  |
| Clean HF | Checklist | structured | 2765 | 79.53 | — | 40.76 | — | 48.45 | 93.56 | 0 | 0 | 0 |  |
| Clean HF | Fitzpatrick17k | raw | 3000 | 38.83 | 38.83 | 39.64 | 8.80 | — | — | 1085 | 335 | 328 | yes |
| Clean HF | Fitzpatrick17k | structured | 3000 | 71.93 | 71.93 | 71.89 | 68.20 | — | — | 0 | 0 | 0 |  |
| Clean HF | IU-Xray | raw | 607 | 97.53 | — | 54.95 | — | 84.21 | 99.28 | 0 | 0 | 0 |  |
| Clean HF | IU-Xray | structured | 607 | 97.69 | — | 55.51 | — | 85.11 | 99.46 | 0 | 0 | 0 |  |
| Clean HF | MedThinkVQA | raw | 720 | 28.89 | — | — | — | — | — | 279 | 0 | 0 | yes |
| Clean HF | MedThinkVQA | structured | 720 | 44.17 | — | — | — | — | — | 0 | 0 | 0 |  |
| Clean HF | SkinCon | raw | 31008 | 92.47 | — | 27.44 | — | 58.72 | 93.15 | 6 | 0 | 0 |  |
| Clean HF | SkinCon unseen | raw | 6460 | 95.57 | — | — | — | 28.50 | 97.30 | 3 | — | — |  |
| Clean HF | SkinCon | structured | 31008 | 91.74 | — | 24.60 | — | 56.54 | 92.35 | 0 | 0 | 0 |  |
| Clean HF | SkinCon unseen | structured | 6460 | 92.82 | — | — | — | 20.82 | 94.40 | 0 | — | — |  |
| Blank VCD | DDI | structured | 656 | 63.72 | 61.46 | 58.93 | 56.73 | — | — | 0 | 0 | 0 |  |
| Blank VCD | DDI V–VI | structured | 207 | 63.29 | 56.47 | 54.96 | 43.75 | — | — | 0 | 0 | 0 |  |
| Blank VCD | Derm7pt | structured | 395 | 66.84 | 50.36 | 42.81 | 40.59 | — | — | 0 | 0 | 0 |  |
| Blank VCD | Checklist | structured | 2765 | 73.27 | — | 54.78 | — | 58.97 | 72.36 | 0 | 0 | 0 |  |
| Blank VCD | MedThinkVQA | structured | 720 | 43.33 | — | — | — | — | — | 0 | 0 | 0 |  |
| Blank VCD | SkinCon | structured | 31008 | 86.35 | — | 22.79 | — | 45.04 | 86.34 | 0 | 0 | 0 |  |
| Blank VCD | SkinCon unseen | structured | 6460 | 79.92 | — | — | — | 12.66 | 80.63 | 0 | — | — |  |
| VGRefine | DDI | raw | 656 | 49.70 | 36.45 | 43.69 | 8.77 | — | — | 253 | 20 | 20 | yes |
| VGRefine | DDI V–VI | raw | 207 | 39.61 | 29.42 | 39.73 | 10.42 | — | — | 108 | 11 | 11 | yes |
| VGRefine | DDI | structured | 656 | 62.20 | 60.05 | 57.50 | 55.56 | — | — | 0 | 0 | 0 |  |
| VGRefine | DDI V–VI | structured | 207 | 60.87 | 59.98 | 55.82 | 58.33 | — | — | 0 | 0 | 0 |  |
| VGRefine | Derm7pt | raw | 395 | 2.03 | 4.62 | 5.17 | 0.00 | — | — | 369 | 0 | 0 | yes |
| VGRefine | Derm7pt | structured | 395 | 63.80 | 43.76 | 37.76 | 21.78 | — | — | 0 | 0 | 0 |  |
| VGRefine | Checklist | raw | 2765 | 78.16 | — | 41.00 | — | 46.07 | 92.11 | 0 | 0 | 0 |  |
| VGRefine | Checklist | structured | 2765 | 79.13 | — | 39.69 | — | 47.21 | 93.42 | 0 | 0 | 0 |  |
| VGRefine | Fitzpatrick17k | raw | 3000 | 38.33 | 38.33 | 39.04 | 8.20 | — | — | 1104 | 341 | 335 | yes |
| VGRefine | Fitzpatrick17k | structured | 3000 | 72.53 | 72.53 | 72.50 | 68.93 | — | — | 0 | 0 | 0 |  |
| VGRefine | IU-Xray | raw | 607 | 97.53 | — | 54.95 | — | 84.21 | 99.28 | 0 | 0 | 0 |  |
| VGRefine | IU-Xray | structured | 607 | 97.53 | — | 54.95 | — | 84.21 | 99.28 | 0 | 0 | 0 |  |
| VGRefine | MedThinkVQA | raw | 720 | 28.47 | — | — | — | — | — | 276 | 0 | 0 | yes |
| VGRefine | MedThinkVQA | structured | 720 | 44.17 | — | — | — | — | — | 0 | 0 | 0 |  |
| VGRefine | SkinCon | raw | 31008 | 92.44 | — | 27.12 | — | 58.62 | 93.10 | 7 | 0 | 0 |  |
| VGRefine | SkinCon unseen | raw | 6460 | 95.53 | — | — | — | 28.64 | 97.23 | 3 | — | — |  |
| VGRefine | SkinCon | structured | 31008 | 91.75 | — | 24.71 | — | 56.57 | 92.36 | 0 | 0 | 0 |  |
| VGRefine | SkinCon unseen | structured | 6460 | 92.93 | — | — | — | 21.34 | 94.50 | 0 | — | — |  |

### Effect relative to the matched clean control

Structured answers. Intervals are paired percentage point changes over 10,000 case, image or study resamples under the original endpoint definitions. Derm7pt diagnostic draws preserve class counts. These intervals describe case variation at fixed weights.

| Method | Panel | N | Units | Acc | BAcc | Mal. sens. | Pos F1 | Neg. spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Blank VCD | DDI | 656 | 656 | +2.13 [-1.68, +6.10] | +2.01 [-2.76, +6.74] | +1.75 [-6.78, +10.06] | — | — |
| Blank VCD | DDI V–VI | 207 | 207 | +1.93 [-5.31, +9.18] | -3.11 [-12.04, +5.79] | -12.50 [-28.85, +3.92] | — | — |
| Blank VCD | Derm7pt | 395 | 395 | +3.04 [+0.00, +6.08] | +6.60 [+1.96, +11.68] | +18.81 [+10.89, +26.73] | — | — |
| Blank VCD | Checklist | 2765 | 395 | — | — | — | +10.52 [+6.17, +15.18] | -21.20 [-23.88, -18.63] |
| Blank VCD | MedThinkVQA | 720 | 720 | -0.83 [-3.06, +1.39] | — | — | — | — |
| Blank VCD | SkinCon | 31008 | 644 | — | — | — | -11.49 [-12.40, -10.61] | -6.01 [-6.36, -5.66] |
| Blank VCD | SkinCon seen | 24548 | 644 | — | — | — | -7.71 [-8.60, -6.85] | -3.87 [-4.17, -3.57] |
| Blank VCD | SkinCon unseen | 6460 | 644 | — | — | — | -8.16 [-11.57, -4.68] | -13.77 [-14.80, -12.76] |
| VGRefine | DDI | 656 | 656 | +0.61 [-0.30, +1.52] | +0.60 [-0.50, +1.75] | +0.58 [-1.25, +2.58] | — | — |
| VGRefine | DDI V–VI | 207 | 207 | -0.48 [-2.42, +0.97] | +0.41 [-1.30, +3.04] | +2.08 [+0.00, +6.98] | — | — |
| VGRefine | Derm7pt | 395 | 395 | +0.00 [-0.76, +0.76] | +0.00 [-0.27, +0.27] | +0.00 [+0.00, +0.00] | — | — |
| VGRefine | Checklist | 2765 | 395 | — | — | — | -1.24 [-2.23, -0.34] | -0.15 [-0.34, +0.00] |
| VGRefine | Fitzpatrick17k | 3000 | 3000 | +0.60 [+0.23, +0.97] | +0.60 [+0.23, +0.98] | +0.73 [+0.20, +1.29] | — | — |
| VGRefine | IU-Xray | 607 | 338 | — | — | — | -0.90 [-3.20, +0.00] | -0.18 [-0.56, +0.00] |
| VGRefine | MedThinkVQA | 720 | 720 | +0.00 [-0.69, +0.69] | — | — | — | — |
| VGRefine | SkinCon | 31008 | 644 | — | — | — | +0.03 [-0.16, +0.21] | +0.01 [-0.05, +0.07] |
| VGRefine | SkinCon seen | 24548 | 644 | — | — | — | -0.06 [-0.24, +0.11] | -0.01 [-0.07, +0.04] |
| VGRefine | SkinCon unseen | 6460 | 644 | — | — | — | +0.52 [-0.07, +1.36] | +0.10 [-0.06, +0.27] |

### Negative transitions

Gains and losses include parse changes. Explicit false positives and invalid calls are disjoint counts.

| Method | Panel | Negatives | Clean FP | New FP | Clean invalid | New invalid | Present to absent | Absent to present | Gains | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Blank VCD | Checklist | 2066 | 133 | 571 | 0 | 0 | 0 | 438 | 0 | 438 |
| Blank VCD | SkinCon | 29002 | 2219 | 3963 | 0 | 0 | 242 | 1986 | 242 | 1986 |
| Blank VCD | SkinCon seen | 22715 | 1867 | 2745 | 0 | 0 | 204 | 1082 | 204 | 1082 |
| Blank VCD | SkinCon unseen | 6287 | 352 | 1218 | 0 | 0 | 38 | 904 | 38 | 904 |
| VGRefine | Checklist | 2066 | 133 | 136 | 0 | 0 | 0 | 3 | 0 | 3 |
| VGRefine | SkinCon | 29002 | 2219 | 2216 | 0 | 0 | 36 | 33 | 36 | 33 |
| VGRefine | SkinCon seen | 22715 | 1867 | 1870 | 0 | 0 | 20 | 23 | 20 | 23 |
| VGRefine | SkinCon unseen | 6287 | 352 | 346 | 0 | 0 | 16 | 10 | 16 | 10 |

### Structured diagnostic traces

Joint uses exact checklist names. The numerator requires correct diagnosis and three supported observations. Direct refers to separate checklist questions. Repeat counts cases.

| Method | Correct / 395 | Valid / 395 | Joint / 395 | Joint with positive | True positive / 699 | False positive / 2066 | Direct TP / 699 | Repeat / 395 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean HF | 252 | 395 | 143 | 13 | 99 | 42 | 266 | 0 |
| Blank VCD | 264 | 395 | 139 | 33 | 244 | 187 | 531 | 1 |
| VGRefine | 252 | 395 | 145 | 14 | 94 | 41 | 258 | 0 |

### Paired trace changes

Entries are differences in percentage points against clean decoding with 95% paired intervals.

| Method | Joint | Joint with positive | True positive coverage | Direct sensitivity |
| --- | ---: | ---: | ---: | ---: |
| Blank VCD | -1.01 [-5.06, +3.04] | +5.06 [+2.28, +8.10] | +20.74 [+17.53, +24.07] | +37.91 [+33.33, +42.65] |
| VGRefine | +0.51 [+0.00, +1.27] | +0.25 [+0.00, +0.76] | -0.72 [-1.63, +0.15] | -1.14 [-2.14, -0.28] |

### Check of the inference backend

The previous vLLM results use the same input IDs and prompt hashes. Different backend numerics can change greedy tokens. Changed counts are based on extracted decisions.

| Panel | N | Changed | Previous Acc | Clean Acc | Previous invalid | Clean invalid |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DDI | 656 | 14 | 61.28 | 61.59 | 0 | 0 |
| Derm7pt | 395 | 5 | 64.05 | 63.80 | 0 | 0 |
| Checklist | 2765 | 25 | 79.57 | 79.53 | 0 | 0 |
| Fitzpatrick17k | 3000 | 71 | 72.37 | 71.93 | 0 | 0 |
| IU-Xray | 607 | 0 | 97.69 | 97.69 | 0 | 0 |
| MedThinkVQA | 720 | 23 | 44.17 | 44.17 | 0 | 0 |
| SkinCon | 31008 | 90 | 91.75 | 91.74 | 0 | 0 |

### Local outputs

Each hash covers the concatenated eight rank files in rank order.

| Method | Panel | Output SHA-256 |
| --- | --- | ---: |
| Clean HF | DDI | 46cda69dc3d69015a25e714cb004636a8c7688005590495c70ab0f56e3e2f288 |
| Clean HF | Derm7pt | 120e29b8d68d902e14e5e22eebefb698a4e3b23c89c4ad63319b25b7f62ca6a7 |
| Clean HF | Checklist | fb0337455852c3974f71c1b6c0b050407fc9a895662044b860334741b99ceb08 |
| Clean HF | Fitzpatrick17k | a3c7730ab896ad53b740ce7a0d712627d3673515bebd5a6d1d0040365ac6d026 |
| Clean HF | IU-Xray | 97eb12adeb540af7d79c205172d8b97fd6bf3a8da005447563b07ed48f7f2576 |
| Clean HF | MedThinkVQA | 4049a9a4f497aec7a6724b28c2c7d89f4b5c6425b33e8f83e183da859d327724 |
| Clean HF | SkinCon | b5842bcfd79fdd9d365a374bfe8fc0697fad532316ed0df8079f5ff2116676b5 |
| Blank VCD | DDI | 73d2aafdf8489bfae15a88e47d1c980bc8a29bb8873c8c37dcd85f0a0c4e685f |
| Blank VCD | Derm7pt | b9a4a4184a73586492356f0b2a8357bce2c8a73bc0367765173e99be421af364 |
| Blank VCD | Checklist | db4884621a663657ef387c6b2a4ddae69102b5a42bac4b6b72eea1d739db7b9f |
| Blank VCD | MedThinkVQA | cedc65b5a2835f2fb3b608af6abf0965478aa3a1ed3d9aaa6c9c8f728c0b75ec |
| Blank VCD | SkinCon | 970173ae98cd670a848cd60ed56575b4395c08d6be24164b17f8d66123321e70 |
| VGRefine | DDI | 9c9ce154d806c6d09b4297b96934c4e61096f065aa55e1ddd922250bb2501bf7 |
| VGRefine | Derm7pt | 490c7fb5a9d93e2af9d8dd9d4bd733cd0dd7345cca9792db8830183330ef11d8 |
| VGRefine | Checklist | 14bff8c03323ab0d2bcbe54aecab5cd517d539420d6cd3cd6d7bd9c21c3cabd9 |
| VGRefine | Fitzpatrick17k | 66292a4f553a073fa9e1c74b18b5d069bcec03a6ac918f9091d5e7aa08424f84 |
| VGRefine | IU-Xray | 1882290e14ac0e031885753ab8f5fc8851202e6bccfa8c00df07816f8c7db666 |
| VGRefine | MedThinkVQA | 67a61bff3aaa301528f35703b617207adbd569ae1bcd59a982366274d7a41969 |
| VGRefine | SkinCon | 7cd6cf2f5bd1a77f5cb4ced363051254cd140428a994cb757ce28bb75076b7dd |

## Pair clinical decoding conditions on mg4_outcome · 2026-12-19T09:02:23Z

The MedGemma-4B source mg4_outcome_acl_v2 used development-selected alpha 0.5 and the fixed plausibility threshold 0.1. A total of 12 verified clinical records enter the ledger. The paired comparison uses clean greedy decoding in the same Transformers implementation. Specificity changes include both explicit false positives and invalid answers. Their signs are empirical and cannot be deduced from the verifier bound. Score SHA-256 b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af.

### First answers

Rates are percentages. The flag indicates at least 1% unparsed. Invalid answers count as errors. Finding panels use positive F1 and negative specificity. The held-out names and skin tone subgroup are nested.

| Method | Panel | Style | N | Acc | BAcc | Macro F1 | Mal. sens. | Pos F1 | Neg. spec. | Invalid | Capped | Both | Flag |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean HF | DDI | structured | 656 | 66.01 | 62.62 | 60.60 | 55.56 | — | — | 0 | 0 | 0 |  |
| Clean HF | DDI V–VI | structured | 207 | 63.77 | 55.33 | 54.36 | 39.58 | — | — | 0 | 0 | 0 |  |
| Clean HF | Derm7pt | structured | 395 | 70.13 | 55.91 | 54.80 | 53.47 | — | — | 0 | 0 | 0 |  |
| Clean HF | Checklist | structured | 2765 | 80.04 | — | 44.72 | — | 54.46 | 91.14 | 0 | 0 | 0 |  |
| Clean HF | MedThinkVQA | structured | 720 | 44.31 | — | — | — | — | — | 0 | 0 | 0 |  |
| Clean HF | SkinCon | structured | 31008 | 92.91 | — | 29.04 | — | 60.22 | 93.60 | 0 | 0 | 0 |  |
| Clean HF | SkinCon unseen | structured | 6460 | 95.00 | — | — | — | 26.09 | 96.71 | 0 | — | — |  |
| Blank VCD | DDI | structured | 656 | 66.62 | 64.36 | 61.80 | 59.65 | — | — | 0 | 0 | 0 |  |
| Blank VCD | DDI V–VI | structured | 207 | 64.73 | 56.68 | 55.57 | 41.67 | — | — | 0 | 0 | 0 |  |
| Blank VCD | Derm7pt | structured | 395 | 70.13 | 57.00 | 54.68 | 62.38 | — | — | 0 | 0 | 0 |  |
| Blank VCD | Checklist | structured | 2765 | 78.95 | — | 50.19 | — | 58.90 | 85.48 | 0 | 0 | 0 |  |
| Blank VCD | MedThinkVQA | structured | 720 | 44.72 | — | — | — | — | — | 0 | 0 | 0 |  |
| Blank VCD | SkinCon | structured | 31008 | 91.84 | — | 28.72 | — | 57.25 | 92.35 | 0 | 0 | 0 |  |
| Blank VCD | SkinCon unseen | structured | 6460 | 92.31 | — | — | — | 21.48 | 93.76 | 0 | — | — |  |

### Effect relative to the matched clean control

Structured answers. Intervals are paired percentage point changes over 10,000 case, image or study resamples under the original endpoint definitions. Derm7pt diagnostic draws preserve class counts. These intervals describe case variation at fixed weights.

| Method | Panel | N | Units | Acc | BAcc | Mal. sens. | Pos F1 | Neg. spec. |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Blank VCD | DDI | 656 | 656 | +0.61 [-2.29, +3.51] | +1.74 [-1.51, +4.98] | +4.09 [-1.34, +9.68] | — | — |
| Blank VCD | DDI V–VI | 207 | 207 | +0.97 [-3.86, +6.28] | +1.36 [-4.01, +7.03] | +2.08 [-7.27, +11.63] | — | — |
| Blank VCD | Derm7pt | 395 | 395 | +0.00 [-2.53, +2.53] | +1.09 [-4.20, +6.58] | +8.91 [+3.96, +14.85] | — | — |
| Blank VCD | Checklist | 2765 | 395 | — | — | — | +4.44 [+2.27, +6.76] | -5.66 [-6.82, -4.60] |
| Blank VCD | MedThinkVQA | 720 | 720 | +0.42 [-1.25, +2.08] | — | — | — | — |
| Blank VCD | SkinCon | 31008 | 644 | — | — | — | -2.98 [-3.60, -2.36] | -1.25 [-1.41, -1.08] |
| Blank VCD | SkinCon seen | 24548 | 644 | — | — | — | -1.62 [-2.19, -1.05] | -0.78 [-0.94, -0.62] |
| Blank VCD | SkinCon unseen | 6460 | 644 | — | — | — | -4.60 [-7.26, -1.86] | -2.94 [-3.43, -2.48] |

### Negative transitions

Gains and losses include parse changes. Explicit false positives and invalid calls are disjoint counts.

| Method | Panel | Negatives | Clean FP | New FP | Clean invalid | New invalid | Present to absent | Absent to present | Gains | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Blank VCD | Checklist | 2066 | 183 | 300 | 0 | 0 | 0 | 117 | 0 | 117 |
| Blank VCD | SkinCon | 29002 | 1856 | 2218 | 0 | 0 | 84 | 446 | 84 | 446 |
| Blank VCD | SkinCon seen | 22715 | 1649 | 1826 | 0 | 0 | 83 | 260 | 83 | 260 |
| Blank VCD | SkinCon unseen | 6287 | 207 | 392 | 0 | 0 | 1 | 186 | 1 | 186 |

### Structured diagnostic traces

Joint uses exact checklist names. The numerator requires correct diagnosis and three supported observations. Direct refers to separate checklist questions. Repeat counts cases.

| Method | Correct / 395 | Valid / 395 | Joint / 395 | Joint with positive | True positive / 699 | False positive / 2066 | Direct TP / 699 | Repeat / 395 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean HF | 277 | 395 | 148 | 28 | 128 | 98 | 330 | 0 |
| Blank VCD | 277 | 395 | 147 | 47 | 209 | 175 | 417 | 0 |

### Paired trace changes

Entries are differences in percentage points against clean decoding with 95% paired intervals.

| Method | Joint | Joint with positive | True positive coverage | Direct sensitivity |
| --- | ---: | ---: | ---: | ---: |
| Blank VCD | -0.25 [-4.56, +4.05] | +4.81 [+1.52, +8.10] | +11.59 [+9.47, +13.78] | +12.45 [+10.22, +14.80] |

### Check of the inference backend

The previous vLLM results use the same input IDs and prompt hashes. Different backend numerics can change greedy tokens. Changed counts are based on extracted decisions.

| Panel | N | Changed | Previous Acc | Clean Acc | Previous invalid | Clean invalid |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DDI | 656 | 15 | 66.16 | 66.01 | 0 | 0 |
| Derm7pt | 395 | 4 | 69.62 | 70.13 | 0 | 0 |
| Checklist | 2765 | 11 | 80.00 | 80.04 | 0 | 0 |
| MedThinkVQA | 720 | 18 | 44.31 | 44.31 | 0 | 0 |
| SkinCon | 31008 | 50 | 92.85 | 92.91 | 0 | 0 |

### Local outputs

Each hash covers the concatenated eight rank files in rank order.

| Method | Panel | Output SHA-256 |
| --- | --- | ---: |
| Clean HF | DDI | b009e4c6ae43b88432e818aceab883c5e4169ad58227aa053def51b0196ccf8a |
| Clean HF | Derm7pt | b38c751a52b7a9e40ff39ecd1d5e8bb8641a6b32d550d752f8338710d2692e23 |
| Clean HF | Checklist | 550300e1385a13f82a13e63ed65a38be20990cc199dca4bbd24b499f4ef36b19 |
| Clean HF | MedThinkVQA | e63c98e0d9bbd3c0cc9dec5105fc3c8f2ab686dcb4f567f18e6d4d48a5bfdda3 |
| Clean HF | SkinCon | 4697b6e13a410d69af529b878610c9bdb9600a0eead59b68d3b11f50c615a780 |
| Blank VCD | DDI | 2fadff5dc62b6999ef7c92106dee71b2a819a3c9149623d88c4f45bd6f0b3c3f |
| Blank VCD | Derm7pt | 41106c70920eb41c9bb13b76942ab17db413cb8e898ed23ca7325421086efb96 |
| Blank VCD | Checklist | 295fa00475acfcea34d9e95341e59f325612b06ef89deb9c665820a42eb370e5 |
| Blank VCD | MedThinkVQA | 15f4463a828298587bccdb3511e7b157689d5aef6ac3bd7378779eb7876aa82c |
| Blank VCD | SkinCon | 7fb0ea58afb962798ba1c826e4de48bd43cd58ca31df4e297f2489b475d660e7 |

## Freeze external VQA sources, image screening and all ten policies · 2026-12-19T09:07:57Z

Use the original model, SFT, Outcome, occlusion and CausalDDx policies for both model families. The three RL policies use the locked 600-update adapters, with no inference weight fitting or checkpoint selection. Test data supply questions and images only. We record responses under both the structured and the raw instructions. Generation is greedy, unconstrained, with a 512-token limit. All predictions must be sealed before opening the reference file for scoring. Design SHA-256 444aa5bc45cfd5e52feff7996baacebe40a49053daf8678a59604c55e74aa016. Code a039f0184e0110618d3d179cf41a716662f3990e.

Normalize strings by Unicode NFKC, case folding, collapsed whitespace and removal of a single terminal period. The structured answer must be uniquely tagged. The raw answer is the entire completion. No synonyms, fuzzy rescue, category hints or retries. Answer-type fields do not enter the prompt. A blank reference is excluded from scoring and counted. A malformed answer counts as wrong. Only explicit yes or no references define the binary subset. For SLAKE retain the released open and closed designation separately. PathVQA uses the yes or no convention for closed answers. These exact matches do not evaluate semantic equivalence.

Check every external image against the full train and development view banks separately. Flag pHash Hamming distance at most eight or at least eight matched inliers covering at least five percent under the fixed transform screen. Search both query orientations with five or more nearest-neighbor votes at similarity 0.85. Preserve both complete and screened results. Screening cannot verify patient independence or rule out foundation model pretraining exposure. Screen SHA-256 6615ddedd9cb8405a9613e3a1aa9ccb576324e075292b661d498e8175c76c32e. 0 external images had no local features.

Both upstream metadata requests encountered connection resets after four attempts. The public endpoint hf-mirror.com returned the same two preregistered commit IDs. An initial mirror request met an HTTP 429 rate limit. The later anonymous download over verified HTTPS matched all five file lengths and Git or LFS checksums at the pinned revisions. Four large objects use LFS SHA-256. The small JSON also has a separate SHA-256 below. Both standard acquisition jobs then verified the on-disk inputs again. Neither benchmark was replaced. No access token was sent to the mirror. Cache guard b43b666ef5ed099ac4c37975c780bb0138090ce592a4fad931d934e890ebb73d. Retrieval script 8e7a40a0519295e5a5b896767d299c00fd37de69bb0ff7a58b7ed1a92e1469f3.

### Initial acquisition failures retained

| Release | First guard SHA-256 | Diagnostic SHA-256 |
| --- | ---: | ---: |
| PathVQA | c4434915dfbde50a91994b5397bc084dab640d546ff9c06d2e5424673475caa0 | c24dae6f8b07f0c217a76c4253dd5d5c8c652fab347ceffcbcb80aebbab2e7e6 |
| SLAKE | d2a3fbd2d4cf554da43408968b123fed85b1d96b1695257521f4042e085c7d4c | 197c6f345505bf0c3977a072e518a7f0471030b98e4bb27fb8dce832ac98d5c4 |

### Source revisions

| Release | Revision | Receipt SHA-256 |
| --- | ---: | ---: |
| [PathVQA](https://huggingface.co/datasets/flaviagiammarino/path-vqa/tree/1685832883334b5bb5beaf4e4b333fdeecaa4ad9) | 1685832883334b5bb5beaf4e4b333fdeecaa4ad9 | b3df2907adca3ac9ff21cf41a800ec3923af5ef1205d0df24f988d2dbdf877db |
| [SLAKE](https://huggingface.co/datasets/BoKelvin/SLAKE/tree/a9083ce6c34ac3ffb17671a605962924d8a8f9e9) | a9083ce6c34ac3ffb17671a605962924d8a8f9e9 | c32d92873f73fa8f4a9cc8ebefb7c40cbed6c5828ce37b6a2b7253e57b879d3f |

### Local projections

| Panel | Questions | Byte hashes | RGB hashes | Screened questions | Screened hashes |
| --- | ---: | ---: | ---: | ---: | ---: |
| PathVQA | 6719 | 858 | 858 | 6687 | 854 |
| SLAKE | 1061 | 96 | 96 | 1039 | 94 |

### Separated test artifacts

| Release | Input SHA-256 | Reference SHA-256 |
| --- | ---: | ---: |
| PathVQA | 2f5cc1d5d4cad4b8a1e9ac32d05d5a00f5060f4d2d5700618ddc9d4149d94486 | 88611c81712e388aecbaf83361e3f9370dd8e8e020fc3ee8f8dac190ca392204 |
| SLAKE | 6c3389c75b523d917a5144d0b52f9449d89e15b2b33bb4e7845aa68042e040d4 | c57bc9084bf68d1f8f8c5cf42c69ea4b19cb16e9a2e3a4dd1cdf5f63d16a56ed |

### Screening before outcomes

| Bank | Images | Shared bytes | Shared RGB | pHash queries | Geometry queries | Excluded images | Feature comparisons | Without features |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| development | 1066 | 0 | 0 | 2 | 0 | 2 | 23842032180 | 1 |
| train | 48496 | 0 | 0 | 4 | 0 | 4 | 1125451534220 | 144 |

### Policy revisions

| Backbone | Method | Revision |
| --- | --- | ---: |
| Qwen3.5-9B | Zero-shot | c202236235762e1c871ad0ccb60c8ee5ba337b9a |
| Qwen3.5-9B | SFT-Only | c202236235762e1c871ad0ccb60c8ee5ba337b9a+58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd |
| Qwen3.5-9B | Outcome-GRPO | c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | c202236235762e1c871ad0ccb60c8ee5ba337b9a+37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 |
| Qwen3.5-9B | CausalDDx | c202236235762e1c871ad0ccb60c8ee5ba337b9a+e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 |
| MedGemma-4B | Zero-shot | 290cda5eeccbee130f987c4ad74a59ae6f196408 |
| MedGemma-4B | SFT-Only | 290cda5eeccbee130f987c4ad74a59ae6f196408+4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 |
| MedGemma-4B | Outcome-GRPO | 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 290cda5eeccbee130f987c4ad74a59ae6f196408+f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 |
| MedGemma-4B | CausalDDx | 290cda5eeccbee130f987c4ad74a59ae6f196408+25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad |

## Collect matched external VQA decisions for Qwen3.5-9B · 2026-12-19T09:08:14Z

Eight workers started with the same 7,780 input questions per policy. Each prompt has an identical image and instruction across every policy within its style. Guard d7_t012_ood_q9 began at 2026-12-19T09:08:12.571298+00:00.

## Recheck all 954 input images and 47,282,148 perceptual distances · 2026-12-19T09:09:59Z

One PathVQA JPEG associated with eight questions raised a truncated-read warning in the TIFF metadata reader. Both passes verified all upstream file hashes and strictly decoded all 954 JPEGs with truncated-image loading disabled. Every image had an end marker and the expected dimensions in two readers. The image that raised the warning had byte-identical RGB values in Pillow and OpenCV. No responses, labels or scores were needed for this audit.

Both libraries returned identical colors on 864 images. The remaining 90 PathVQA images were CMYK. The largest RGB channel difference after conversion was 2 on a 0–255 scale. Using the other conversion changed 11 of their 64-bit perceptual hashes. It added and removed zero flagged images under the original Hamming threshold. The registered Pillow conversion remains unchanged for every policy. This checks the hash filter, without asserting identical model outputs across decoders.

A separate integer XOR and bit-count implementation checked every external image against all 48,496 training views and 1,066 development views. It recovered exactly seven pairs involving six images. Six distances were eight and one was six. None had identical files, identical pixel arrays or verification by the registered geometric criteria. These are conservative flags. We keep the full panels and the fixed sensitivity analysis excluding four PathVQA images (32 questions) and two SLAKE images (22 questions). No patient-independence claim follows. Screen SHA-256 6615ddedd9cb8405a9613e3a1aa9ccb576324e075292b661d498e8175c76c32e. Distance list SHA-256 8691ad3171085d18708fc5be95be13f24e0fff6a822262e38f3f13a54e9fd5ed.

| Check | Program SHA-256 | Guard SHA-256 | Result SHA-256 |
| --- | ---: | ---: | ---: |
| public_pixels | 2e10f4175406ac92b96d2c8e9149521e19c087b2556eb972b42749bd659bc1b4 | e05966763614d9a5076b27161f927dd6674219ba9995eceb24f050631b7602db | ffaedd7782081efca5c499a12cebad45cdc13dbfa6460170cffbb25468274cc0 |
| public_rgb | 4a05634c396b1a86a8ae93dda38bd7589561c1f575f81eb0ded647055c9391cb | 293134010b3445efa3bdf402aded8d434193bdfae2d3fb44403eb3af40b8d22f | 349a9d2cce2b135a54c7a63a0d33cb12f92a2630aef3f4ee23bd3fd95b789087 |
| public_hamming | 3c11890d8f2ac4c345a357637d4995afd6994595c9db9af1dff2f016296b99b0 | 7930081a7be8edb759db3f542c57eb75646acb93b8d365044aa15e93f333a04a | 710be8cf5d9e19e175cf5993402b31700f7b2354dcf48e044d55df7439406a12 |

## Collect matched external VQA decisions for MedGemma-4B · 2026-12-19T09:24:21Z

Eight workers started with the same 7,780 input questions per policy. Each prompt has an identical image and instruction across every policy within its style. Guard d7_t012_ood_mg4 began at 2026-12-19T09:24:19.238797+00:00.

## Seal all external predictions before checking reference answers · 2026-12-19T09:39:31Z

Checked 155,600 predictions from 160 shards, including input IDs and order, recomputed prompt SHA-256, policy revisions, lengths, task membership and paired coverage. Seal SHA-256 4cc09e3919f06ecdce326bd11b3981530eb8e08f83f907c018c31ab0afe9fa42.

## Report PathVQA first answers for Qwen3.5-9B · 2026-12-19T09:40:24Z

The full input list contains 6,719 questions with 0 missing references. The complete scored set has 6,719 decisions on 858 distinct RGB images per method and style. Screening retains 6,687 decisions on 854 images. Nested subsets can overlap. Exact match rates and binary metrics are percentages. A flag means at least one percent of answers could not be parsed under the declared rules. No positive transfer or noninferiority is presumed. Open strings can be valid but wrong.

The paired differences are percentage points. We resampled RGB image clusters with replacement 10,000 times at seed 2027. All questions on the same image stay together and the estimand weights individual questions. Intervals describe sampling uncertainty at fixed weights without multiplicity correction. The complete numeric artifact also includes the raw prompt contrasts, modality strata and screened subgroups. Prediction digest b2c1ffe3b04a80df31f5fe703ca91512f305c569b950da4afe3e4a81edf981d7. Score SHA-256 ab8419902cb20c4c517b10da4f88a14da231d0c2f1c4f643961623844b82b386.

### First answers

| Style | Subset | Policy | N | Exact | Acc | BAcc | Macro F1 | Invalid | At cap | Both | Flag |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| structured | official | Zero-shot | 6719 | 2532 | 37.68 | — | — | 90 | 83 | 83 | yes |
| structured | official | SFT-Only | 6719 | 2087 | 31.06 | — | — | 19 | 1 | 1 | — |
| structured | official | Outcome-GRPO | 6719 | 2089 | 31.09 | — | — | 12 | 0 | 0 | — |
| structured | official | Occlusion-VPMI-GRPO | 6719 | 2066 | 30.75 | — | — | 31 | 0 | 0 | — |
| structured | official | CausalDDx | 6719 | 2060 | 30.66 | — | — | 9 | 0 | 0 | — |
| structured | closed | Zero-shot | 3362 | 2487 | 73.97 | 72.91 | 73.08 | 8 | 1 | 1 | — |
| structured | closed | SFT-Only | 3362 | 2080 | 61.87 | 60.27 | 59.55 | 19 | 1 | 1 | — |
| structured | closed | Outcome-GRPO | 3362 | 2079 | 61.84 | 60.56 | 60.22 | 12 | 0 | 0 | — |
| structured | closed | Occlusion-VPMI-GRPO | 3362 | 2053 | 61.06 | 59.75 | 59.52 | 31 | 0 | 0 | — |
| structured | closed | CausalDDx | 3362 | 2052 | 61.04 | 60.06 | 59.96 | 9 | 0 | 0 | — |
| structured | open | Zero-shot | 3357 | 45 | 1.34 | — | — | 82 | 82 | 82 | yes |
| structured | open | SFT-Only | 3357 | 7 | 0.21 | — | — | 0 | 0 | 0 | — |
| structured | open | Outcome-GRPO | 3357 | 10 | 0.30 | — | — | 0 | 0 | 0 | — |
| structured | open | Occlusion-VPMI-GRPO | 3357 | 13 | 0.39 | — | — | 0 | 0 | 0 | — |
| structured | open | CausalDDx | 3357 | 8 | 0.24 | — | — | 0 | 0 | 0 | — |
| structured | screened | Zero-shot | 6687 | 2517 | 37.64 | — | — | 90 | 83 | 83 | yes |
| structured | screened | SFT-Only | 6687 | 2077 | 31.06 | — | — | 19 | 1 | 1 | — |
| structured | screened | Outcome-GRPO | 6687 | 2078 | 31.08 | — | — | 12 | 0 | 0 | — |
| structured | screened | Occlusion-VPMI-GRPO | 6687 | 2055 | 30.73 | — | — | 31 | 0 | 0 | — |
| structured | screened | CausalDDx | 6687 | 2048 | 30.63 | — | — | 9 | 0 | 0 | — |
| raw | official | Zero-shot | 6719 | 2798 | 41.64 | — | — | 0 | 0 | 0 | — |
| raw | official | SFT-Only | 6719 | 2194 | 32.65 | — | — | 0 | 0 | 0 | — |
| raw | official | Outcome-GRPO | 6719 | 2196 | 32.68 | — | — | 0 | 0 | 0 | — |
| raw | official | Occlusion-VPMI-GRPO | 6719 | 2191 | 32.61 | — | — | 0 | 0 | 0 | — |
| raw | official | CausalDDx | 6719 | 2218 | 33.01 | — | — | 0 | 0 | 0 | — |
| raw | closed | Zero-shot | 3362 | 2583 | 76.83 | 75.75 | 75.91 | 0 | 0 | 0 | — |
| raw | closed | SFT-Only | 3362 | 2160 | 64.25 | 62.55 | 61.63 | 0 | 0 | 0 | — |
| raw | closed | Outcome-GRPO | 3362 | 2145 | 63.80 | 62.64 | 62.36 | 0 | 0 | 0 | — |
| raw | closed | Occlusion-VPMI-GRPO | 3362 | 2147 | 63.86 | 62.50 | 62.04 | 0 | 0 | 0 | — |
| raw | closed | CausalDDx | 3362 | 2180 | 64.84 | 64.00 | 63.97 | 0 | 0 | 0 | — |
| raw | open | Zero-shot | 3357 | 215 | 6.40 | — | — | 0 | 0 | 0 | — |
| raw | open | SFT-Only | 3357 | 34 | 1.01 | — | — | 0 | 0 | 0 | — |
| raw | open | Outcome-GRPO | 3357 | 51 | 1.52 | — | — | 0 | 0 | 0 | — |
| raw | open | Occlusion-VPMI-GRPO | 3357 | 44 | 1.31 | — | — | 0 | 0 | 0 | — |
| raw | open | CausalDDx | 3357 | 38 | 1.13 | — | — | 0 | 0 | 0 | — |
| raw | screened | Zero-shot | 6687 | 2782 | 41.60 | — | — | 0 | 0 | 0 | — |
| raw | screened | SFT-Only | 6687 | 2183 | 32.65 | — | — | 0 | 0 | 0 | — |
| raw | screened | Outcome-GRPO | 6687 | 2185 | 32.68 | — | — | 0 | 0 | 0 | — |
| raw | screened | Occlusion-VPMI-GRPO | 6687 | 2179 | 32.59 | — | — | 0 | 0 | 0 | — |
| raw | screened | CausalDDx | 6687 | 2206 | 32.99 | — | — | 0 | 0 | 0 | — |

### Paired differences

| Style | Subset | Policy | Reference | Images | N | Rescued | Harmed | Changed | Acc difference [95%] |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| structured | official | SFT-Only | Zero-shot | 858 | 6719 | 261 | 706 | 4082 | -6.62 [-7.51, -5.74] |
| structured | official | CausalDDx | Zero-shot | 858 | 6719 | 279 | 751 | 4153 | -7.02 [-7.90, -6.15] |
| structured | official | CausalDDx | SFT-Only | 858 | 6719 | 284 | 311 | 3166 | -0.40 [-1.09, +0.30] |
| structured | official | CausalDDx | Outcome-GRPO | 858 | 6719 | 219 | 248 | 2825 | -0.43 [-1.04, +0.19] |
| structured | official | CausalDDx | Occlusion-VPMI-GRPO | 858 | 6719 | 229 | 235 | 2935 | -0.09 [-0.68, +0.50] |
| structured | closed | SFT-Only | Zero-shot | 839 | 3362 | 258 | 665 | 938 | -12.11 [-13.73, -10.50] |
| structured | closed | CausalDDx | Zero-shot | 839 | 3362 | 275 | 710 | 994 | -12.94 [-14.64, -11.19] |
| structured | closed | CausalDDx | SFT-Only | 839 | 3362 | 280 | 308 | 595 | -0.83 [-2.19, +0.60] |
| structured | closed | CausalDDx | Outcome-GRPO | 839 | 3362 | 216 | 243 | 461 | -0.80 [-2.01, +0.43] |
| structured | closed | CausalDDx | Occlusion-VPMI-GRPO | 839 | 3362 | 228 | 229 | 469 | -0.03 [-1.17, +1.12] |
| structured | open | SFT-Only | Zero-shot | 849 | 3357 | 3 | 41 | 3144 | -1.13 [-1.54, -0.75] |
| structured | open | CausalDDx | Zero-shot | 849 | 3357 | 4 | 41 | 3159 | -1.10 [-1.53, -0.71] |
| structured | open | CausalDDx | SFT-Only | 849 | 3357 | 4 | 3 | 2571 | +0.03 [-0.17, +0.23] |
| structured | open | CausalDDx | Outcome-GRPO | 849 | 3357 | 3 | 5 | 2364 | -0.06 [-0.27, +0.15] |
| structured | open | CausalDDx | Occlusion-VPMI-GRPO | 849 | 3357 | 1 | 6 | 2466 | -0.15 [-0.34, +0.00] |
| structured | screened | SFT-Only | Zero-shot | 854 | 6687 | 260 | 700 | 4061 | -6.58 [-7.45, -5.71] |
| structured | screened | CausalDDx | Zero-shot | 854 | 6687 | 278 | 747 | 4134 | -7.01 [-7.88, -6.13] |
| structured | screened | CausalDDx | SFT-Only | 854 | 6687 | 281 | 310 | 3150 | -0.43 [-1.11, +0.27] |
| structured | screened | CausalDDx | Outcome-GRPO | 854 | 6687 | 217 | 247 | 2810 | -0.45 [-1.06, +0.17] |
| structured | screened | CausalDDx | Occlusion-VPMI-GRPO | 854 | 6687 | 227 | 234 | 2922 | -0.10 [-0.70, +0.49] |
| raw | official | SFT-Only | Zero-shot | 858 | 6719 | 179 | 783 | 3860 | -8.99 [-9.85, -8.13] |
| raw | official | CausalDDx | Zero-shot | 858 | 6719 | 207 | 787 | 3902 | -8.63 [-9.51, -7.76] |
| raw | official | CausalDDx | SFT-Only | 858 | 6719 | 195 | 171 | 2307 | +0.36 [-0.16, +0.87] |
| raw | official | CausalDDx | Outcome-GRPO | 858 | 6719 | 93 | 71 | 2056 | +0.33 [-0.04, +0.71] |
| raw | official | CausalDDx | Occlusion-VPMI-GRPO | 858 | 6719 | 137 | 110 | 2694 | +0.40 [-0.03, +0.84] |
| raw | screened | SFT-Only | Zero-shot | 854 | 6687 | 179 | 778 | 3842 | -8.96 [-9.82, -8.10] |
| raw | screened | CausalDDx | Zero-shot | 854 | 6687 | 207 | 783 | 3884 | -8.61 [-9.52, -7.72] |
| raw | screened | CausalDDx | SFT-Only | 854 | 6687 | 193 | 170 | 2294 | +0.34 [-0.18, +0.87] |
| raw | screened | CausalDDx | Outcome-GRPO | 854 | 6687 | 92 | 71 | 2044 | +0.31 [-0.06, +0.70] |
| raw | screened | CausalDDx | Occlusion-VPMI-GRPO | 854 | 6687 | 136 | 109 | 2678 | +0.40 [-0.05, +0.85] |

## Report PathVQA first answers for MedGemma-4B · 2026-12-19T09:40:38Z

The full input list contains 6,719 questions with 0 missing references. The complete scored set has 6,719 decisions on 858 distinct RGB images per method and style. Screening retains 6,687 decisions on 854 images. Nested subsets can overlap. Exact match rates and binary metrics are percentages. A flag means at least one percent of answers could not be parsed under the declared rules. No positive transfer or noninferiority is presumed. Open strings can be valid but wrong.

The paired differences are percentage points. We resampled RGB image clusters with replacement 10,000 times at seed 2027. All questions on the same image stay together and the estimand weights individual questions. Intervals describe sampling uncertainty at fixed weights without multiplicity correction. The complete numeric artifact also includes the raw prompt contrasts, modality strata and screened subgroups. Prediction digest 19d130ff68d34bc892df4289b5721086df2fa10f21c360a3817306b1819a87a7. Score SHA-256 ab8419902cb20c4c517b10da4f88a14da231d0c2f1c4f643961623844b82b386.

### First answers

| Style | Subset | Policy | N | Exact | Acc | BAcc | Macro F1 | Invalid | At cap | Both | Flag |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| structured | official | Zero-shot | 6719 | 2287 | 34.04 | — | — | 201 | 18 | 18 | yes |
| structured | official | SFT-Only | 6719 | 716 | 10.66 | — | — | 1880 | 0 | 0 | yes |
| structured | official | Outcome-GRPO | 6719 | 1202 | 17.89 | — | — | 1303 | 1 | 1 | yes |
| structured | official | Occlusion-VPMI-GRPO | 6719 | 1049 | 15.61 | — | — | 1761 | 249 | 249 | yes |
| structured | official | CausalDDx | 6719 | 921 | 13.71 | — | — | 1711 | 0 | 0 | yes |
| structured | closed | Zero-shot | 3362 | 2159 | 64.22 | 63.39 | 63.67 | 34 | 9 | 9 | yes |
| structured | closed | SFT-Only | 3362 | 714 | 21.24 | 20.00 | 24.40 | 1880 | 0 | 0 | yes |
| structured | closed | Outcome-GRPO | 3362 | 1199 | 35.66 | 34.49 | 41.44 | 1302 | 1 | 1 | yes |
| structured | closed | Occlusion-VPMI-GRPO | 3362 | 1046 | 31.11 | 30.67 | 40.68 | 1659 | 147 | 147 | yes |
| structured | closed | CausalDDx | 3362 | 920 | 27.36 | 26.63 | 35.07 | 1709 | 0 | 0 | yes |
| structured | open | Zero-shot | 3357 | 128 | 3.81 | — | — | 167 | 9 | 9 | yes |
| structured | open | SFT-Only | 3357 | 2 | 0.06 | — | — | 0 | 0 | 0 | — |
| structured | open | Outcome-GRPO | 3357 | 3 | 0.09 | — | — | 1 | 0 | 0 | — |
| structured | open | Occlusion-VPMI-GRPO | 3357 | 3 | 0.09 | — | — | 102 | 102 | 102 | yes |
| structured | open | CausalDDx | 3357 | 1 | 0.03 | — | — | 2 | 0 | 0 | — |
| structured | screened | Zero-shot | 6687 | 2274 | 34.01 | — | — | 199 | 18 | 18 | yes |
| structured | screened | SFT-Only | 6687 | 712 | 10.65 | — | — | 1872 | 0 | 0 | yes |
| structured | screened | Outcome-GRPO | 6687 | 1196 | 17.89 | — | — | 1298 | 1 | 1 | yes |
| structured | screened | Occlusion-VPMI-GRPO | 6687 | 1045 | 15.63 | — | — | 1750 | 249 | 249 | yes |
| structured | screened | CausalDDx | 6687 | 914 | 13.67 | — | — | 1706 | 0 | 0 | yes |
| raw | official | Zero-shot | 6719 | 2148 | 31.97 | — | — | 112 | 6 | 1 | yes |
| raw | official | SFT-Only | 6719 | 2256 | 33.58 | — | — | 18 | 53 | 0 | — |
| raw | official | Outcome-GRPO | 6719 | 2210 | 32.89 | — | — | 65 | 20 | 0 | — |
| raw | official | Occlusion-VPMI-GRPO | 6719 | 2155 | 32.07 | — | — | 149 | 84 | 0 | yes |
| raw | official | CausalDDx | 6719 | 2220 | 33.04 | — | — | 54 | 11 | 0 | — |
| raw | closed | Zero-shot | 3362 | 2146 | 63.83 | 62.88 | 63.82 | 112 | 1 | 1 | yes |
| raw | closed | SFT-Only | 3362 | 2253 | 67.01 | 67.02 | 67.10 | 18 | 0 | 0 | — |
| raw | closed | Outcome-GRPO | 3362 | 2210 | 65.73 | 66.52 | 66.30 | 65 | 0 | 0 | yes |
| raw | closed | Occlusion-VPMI-GRPO | 3362 | 2155 | 64.10 | 65.41 | 65.09 | 149 | 0 | 0 | yes |
| raw | closed | CausalDDx | 3362 | 2220 | 66.03 | 66.70 | 66.53 | 54 | 0 | 0 | yes |
| raw | open | Zero-shot | 3357 | 2 | 0.06 | — | — | 0 | 5 | 0 | — |
| raw | open | SFT-Only | 3357 | 3 | 0.09 | — | — | 0 | 53 | 0 | — |
| raw | open | Outcome-GRPO | 3357 | 0 | 0.00 | — | — | 0 | 20 | 0 | — |
| raw | open | Occlusion-VPMI-GRPO | 3357 | 0 | 0.00 | — | — | 0 | 84 | 0 | — |
| raw | open | CausalDDx | 3357 | 0 | 0.00 | — | — | 0 | 11 | 0 | — |
| raw | screened | Zero-shot | 6687 | 2136 | 31.94 | — | — | 111 | 6 | 1 | yes |
| raw | screened | SFT-Only | 6687 | 2242 | 33.53 | — | — | 18 | 53 | 0 | — |
| raw | screened | Outcome-GRPO | 6687 | 2197 | 32.85 | — | — | 65 | 20 | 0 | — |
| raw | screened | Occlusion-VPMI-GRPO | 6687 | 2141 | 32.02 | — | — | 148 | 84 | 0 | yes |
| raw | screened | CausalDDx | 6687 | 2207 | 33.00 | — | — | 54 | 11 | 0 | — |

### Paired differences

| Style | Subset | Policy | Reference | Images | N | Rescued | Harmed | Changed | Acc difference [95%] |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| structured | official | SFT-Only | Zero-shot | 858 | 6719 | 138 | 1709 | 5646 | -23.38 [-24.58, -22.20] |
| structured | official | CausalDDx | Zero-shot | 858 | 6719 | 184 | 1550 | 5475 | -20.33 [-21.49, -19.19] |
| structured | official | CausalDDx | SFT-Only | 858 | 6719 | 382 | 177 | 4066 | +3.05 [+2.40, +3.73] |
| structured | official | CausalDDx | Outcome-GRPO | 858 | 6719 | 129 | 410 | 3744 | -4.18 [-4.82, -3.54] |
| structured | official | CausalDDx | Occlusion-VPMI-GRPO | 858 | 6719 | 305 | 433 | 4721 | -1.91 [-2.67, -1.11] |
| structured | closed | SFT-Only | Zero-shot | 839 | 3362 | 137 | 1582 | 2376 | -42.98 [-44.98, -40.94] |
| structured | closed | CausalDDx | Zero-shot | 839 | 3362 | 184 | 1423 | 2176 | -36.85 [-38.83, -34.85] |
| structured | closed | CausalDDx | SFT-Only | 839 | 3362 | 382 | 176 | 1419 | +6.13 [+4.80, +7.45] |
| structured | closed | CausalDDx | Outcome-GRPO | 839 | 3362 | 129 | 408 | 1204 | -8.30 [-9.57, -7.04] |
| structured | closed | CausalDDx | Occlusion-VPMI-GRPO | 839 | 3362 | 305 | 431 | 1808 | -3.75 [-5.25, -2.18] |
| structured | open | SFT-Only | Zero-shot | 849 | 3357 | 1 | 127 | 3270 | -3.75 [-4.49, -3.06] |
| structured | open | CausalDDx | Zero-shot | 849 | 3357 | 0 | 127 | 3299 | -3.78 [-4.52, -3.08] |
| structured | open | CausalDDx | SFT-Only | 849 | 3357 | 0 | 1 | 2647 | -0.03 [-0.09, +0.00] |
| structured | open | CausalDDx | Outcome-GRPO | 849 | 3357 | 0 | 2 | 2540 | -0.06 [-0.15, +0.00] |
| structured | open | CausalDDx | Occlusion-VPMI-GRPO | 849 | 3357 | 0 | 2 | 2913 | -0.06 [-0.15, +0.00] |
| structured | screened | SFT-Only | Zero-shot | 854 | 6687 | 137 | 1699 | 5619 | -23.36 [-24.57, -22.20] |
| structured | screened | CausalDDx | Zero-shot | 854 | 6687 | 183 | 1543 | 5452 | -20.34 [-21.51, -19.20] |
| structured | screened | CausalDDx | SFT-Only | 854 | 6687 | 379 | 177 | 4048 | +3.02 [+2.35, +3.70] |
| structured | screened | CausalDDx | Outcome-GRPO | 854 | 6687 | 127 | 409 | 3729 | -4.22 [-4.86, -3.57] |
| structured | screened | CausalDDx | Occlusion-VPMI-GRPO | 854 | 6687 | 301 | 432 | 4697 | -1.96 [-2.73, -1.20] |
| raw | official | SFT-Only | Zero-shot | 858 | 6719 | 483 | 375 | 4241 | +1.61 [+0.80, +2.44] |
| raw | official | CausalDDx | Zero-shot | 858 | 6719 | 527 | 455 | 4378 | +1.07 [+0.22, +1.94] |
| raw | official | CausalDDx | SFT-Only | 858 | 6719 | 159 | 195 | 2757 | -0.54 [-1.07, -0.01] |
| raw | official | CausalDDx | Outcome-GRPO | 858 | 6719 | 71 | 61 | 2052 | +0.15 [-0.17, +0.47] |
| raw | official | CausalDDx | Occlusion-VPMI-GRPO | 858 | 6719 | 207 | 142 | 3041 | +0.97 [+0.45, +1.49] |
| raw | screened | SFT-Only | Zero-shot | 854 | 6687 | 480 | 374 | 4222 | +1.59 [+0.77, +2.41] |
| raw | screened | CausalDDx | Zero-shot | 854 | 6687 | 524 | 453 | 4359 | +1.06 [+0.19, +1.93] |
| raw | screened | CausalDDx | SFT-Only | 854 | 6687 | 158 | 193 | 2746 | -0.52 [-1.05, +0.00] |
| raw | screened | CausalDDx | Outcome-GRPO | 854 | 6687 | 71 | 61 | 2043 | +0.15 [-0.17, +0.48] |
| raw | screened | CausalDDx | Occlusion-VPMI-GRPO | 854 | 6687 | 207 | 141 | 3027 | +0.99 [+0.46, +1.51] |

## Report SLAKE first answers for Qwen3.5-9B · 2026-12-19T09:40:51Z

The full input list contains 1,061 questions with 0 missing references. The complete scored set has 1,061 decisions on 96 distinct RGB images per method and style. Screening retains 1,039 decisions on 94 images. Nested subsets can overlap. Exact match rates and binary metrics are percentages. A flag means at least one percent of answers could not be parsed under the declared rules. No positive transfer or noninferiority is presumed. Open strings can be valid but wrong.

The paired differences are percentage points. We resampled RGB image clusters with replacement 10,000 times at seed 2027. All questions on the same image stay together and the estimand weights individual questions. Intervals describe sampling uncertainty at fixed weights without multiplicity correction. The complete numeric artifact also includes the raw prompt contrasts, modality strata and screened subgroups. Prediction digest 256416a9d82ae4ad49be0765f04a3eacfebbcdedd06234f8a2ce597f75da0f41. Score SHA-256 ab8419902cb20c4c517b10da4f88a14da231d0c2f1c4f643961623844b82b386.

### First answers

| Style | Subset | Policy | N | Exact | Acc | BAcc | Macro F1 | Invalid | At cap | Both | Flag |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| structured | official | Zero-shot | 1061 | 526 | 49.58 | — | — | 20 | 20 | 20 | yes |
| structured | official | SFT-Only | 1061 | 446 | 42.04 | — | — | 0 | 0 | 0 | — |
| structured | official | Outcome-GRPO | 1061 | 484 | 45.62 | — | — | 0 | 0 | 0 | — |
| structured | official | Occlusion-VPMI-GRPO | 1061 | 475 | 44.77 | — | — | 1 | 1 | 1 | — |
| structured | official | CausalDDx | 1061 | 442 | 41.66 | — | — | 0 | 0 | 0 | — |
| structured | closed | Zero-shot | 416 | 344 | 82.69 | — | — | 2 | 2 | 2 | — |
| structured | closed | SFT-Only | 416 | 337 | 81.01 | — | — | 0 | 0 | 0 | — |
| structured | closed | Outcome-GRPO | 416 | 343 | 82.45 | — | — | 0 | 0 | 0 | — |
| structured | closed | Occlusion-VPMI-GRPO | 416 | 345 | 82.93 | — | — | 1 | 1 | 1 | — |
| structured | closed | CausalDDx | 416 | 336 | 80.77 | — | — | 0 | 0 | 0 | — |
| structured | CT | Zero-shot | 472 | 251 | 53.18 | — | — | 15 | 15 | 15 | yes |
| structured | CT | SFT-Only | 472 | 216 | 45.76 | — | — | 0 | 0 | 0 | — |
| structured | CT | Outcome-GRPO | 472 | 228 | 48.31 | — | — | 0 | 0 | 0 | — |
| structured | CT | Occlusion-VPMI-GRPO | 472 | 223 | 47.25 | — | — | 0 | 0 | 0 | — |
| structured | CT | CausalDDx | 472 | 211 | 44.70 | — | — | 0 | 0 | 0 | — |
| structured | MRI | Zero-shot | 228 | 107 | 46.93 | — | — | 2 | 2 | 2 | — |
| structured | MRI | SFT-Only | 228 | 92 | 40.35 | — | — | 0 | 0 | 0 | — |
| structured | MRI | Outcome-GRPO | 228 | 104 | 45.61 | — | — | 0 | 0 | 0 | — |
| structured | MRI | Occlusion-VPMI-GRPO | 228 | 102 | 44.74 | — | — | 0 | 0 | 0 | — |
| structured | MRI | CausalDDx | 228 | 96 | 42.11 | — | — | 0 | 0 | 0 | — |
| structured | X-ray | Zero-shot | 361 | 168 | 46.54 | — | — | 3 | 3 | 3 | — |
| structured | X-ray | SFT-Only | 361 | 138 | 38.23 | — | — | 0 | 0 | 0 | — |
| structured | X-ray | Outcome-GRPO | 361 | 152 | 42.11 | — | — | 0 | 0 | 0 | — |
| structured | X-ray | Occlusion-VPMI-GRPO | 361 | 150 | 41.55 | — | — | 1 | 1 | 1 | — |
| structured | X-ray | CausalDDx | 361 | 135 | 37.40 | — | — | 0 | 0 | 0 | — |
| structured | open | Zero-shot | 645 | 182 | 28.22 | — | — | 18 | 18 | 18 | yes |
| structured | open | SFT-Only | 645 | 109 | 16.90 | — | — | 0 | 0 | 0 | — |
| structured | open | Outcome-GRPO | 645 | 141 | 21.86 | — | — | 0 | 0 | 0 | — |
| structured | open | Occlusion-VPMI-GRPO | 645 | 130 | 20.16 | — | — | 0 | 0 | 0 | — |
| structured | open | CausalDDx | 645 | 106 | 16.43 | — | — | 0 | 0 | 0 | — |
| structured | yes no | Zero-shot | 355 | 299 | 84.23 | 84.34 | 84.37 | 2 | 2 | 2 | — |
| structured | yes no | SFT-Only | 355 | 289 | 81.41 | 81.44 | 81.40 | 0 | 0 | 0 | — |
| structured | yes no | Outcome-GRPO | 355 | 295 | 83.10 | 83.13 | 83.10 | 0 | 0 | 0 | — |
| structured | yes no | Occlusion-VPMI-GRPO | 355 | 300 | 84.51 | 84.56 | 84.61 | 1 | 1 | 1 | — |
| structured | yes no | CausalDDx | 355 | 289 | 81.41 | 81.41 | 81.41 | 0 | 0 | 0 | — |
| structured | screened | Zero-shot | 1039 | 510 | 49.09 | — | — | 20 | 20 | 20 | yes |
| structured | screened | SFT-Only | 1039 | 438 | 42.16 | — | — | 0 | 0 | 0 | — |
| structured | screened | Outcome-GRPO | 1039 | 474 | 45.62 | — | — | 0 | 0 | 0 | — |
| structured | screened | Occlusion-VPMI-GRPO | 1039 | 467 | 44.95 | — | — | 1 | 1 | 1 | — |
| structured | screened | CausalDDx | 1039 | 435 | 41.87 | — | — | 0 | 0 | 0 | — |
| raw | official | Zero-shot | 1061 | 655 | 61.73 | — | — | 0 | 3 | 0 | — |
| raw | official | SFT-Only | 1061 | 572 | 53.91 | — | — | 0 | 0 | 0 | — |
| raw | official | Outcome-GRPO | 1061 | 576 | 54.29 | — | — | 0 | 0 | 0 | — |
| raw | official | Occlusion-VPMI-GRPO | 1061 | 571 | 53.82 | — | — | 0 | 0 | 0 | — |
| raw | official | CausalDDx | 1061 | 579 | 54.57 | — | — | 0 | 0 | 0 | — |
| raw | closed | Zero-shot | 416 | 359 | 86.30 | — | — | 0 | 0 | 0 | — |
| raw | closed | SFT-Only | 416 | 352 | 84.62 | — | — | 0 | 0 | 0 | — |
| raw | closed | Outcome-GRPO | 416 | 355 | 85.34 | — | — | 0 | 0 | 0 | — |
| raw | closed | Occlusion-VPMI-GRPO | 416 | 356 | 85.58 | — | — | 0 | 0 | 0 | — |
| raw | closed | CausalDDx | 416 | 354 | 85.10 | — | — | 0 | 0 | 0 | — |
| raw | open | Zero-shot | 645 | 296 | 45.89 | — | — | 0 | 3 | 0 | — |
| raw | open | SFT-Only | 645 | 220 | 34.11 | — | — | 0 | 0 | 0 | — |
| raw | open | Outcome-GRPO | 645 | 221 | 34.26 | — | — | 0 | 0 | 0 | — |
| raw | open | Occlusion-VPMI-GRPO | 645 | 215 | 33.33 | — | — | 0 | 0 | 0 | — |
| raw | open | CausalDDx | 645 | 225 | 34.88 | — | — | 0 | 0 | 0 | — |
| raw | yes no | Zero-shot | 355 | 306 | 86.20 | 86.26 | 86.18 | 0 | 0 | 0 | — |
| raw | yes no | SFT-Only | 355 | 308 | 86.76 | 86.75 | 86.76 | 0 | 0 | 0 | — |
| raw | yes no | Outcome-GRPO | 355 | 307 | 86.48 | 86.47 | 86.47 | 0 | 0 | 0 | — |
| raw | yes no | Occlusion-VPMI-GRPO | 355 | 309 | 87.04 | 87.06 | 87.04 | 0 | 0 | 0 | — |
| raw | yes no | CausalDDx | 355 | 306 | 86.20 | 86.17 | 86.18 | 0 | 0 | 0 | — |
| raw | screened | Zero-shot | 1039 | 639 | 61.50 | — | — | 0 | 3 | 0 | — |
| raw | screened | SFT-Only | 1039 | 557 | 53.61 | — | — | 0 | 0 | 0 | — |
| raw | screened | Outcome-GRPO | 1039 | 561 | 53.99 | — | — | 0 | 0 | 0 | — |
| raw | screened | Occlusion-VPMI-GRPO | 1039 | 557 | 53.61 | — | — | 0 | 0 | 0 | — |
| raw | screened | CausalDDx | 1039 | 564 | 54.28 | — | — | 0 | 0 | 0 | — |

### Paired differences

| Style | Subset | Policy | Reference | Images | N | Rescued | Harmed | Changed | Acc difference [95%] |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| structured | official | SFT-Only | Zero-shot | 96 | 1061 | 72 | 152 | 601 | -7.54 [-10.28, -4.88] |
| structured | official | CausalDDx | Zero-shot | 96 | 1061 | 71 | 155 | 604 | -7.92 [-10.97, -4.91] |
| structured | official | CausalDDx | SFT-Only | 96 | 1061 | 55 | 59 | 439 | -0.38 [-2.38, +1.60] |
| structured | official | CausalDDx | Outcome-GRPO | 96 | 1061 | 35 | 77 | 403 | -3.96 [-6.06, -1.88] |
| structured | official | CausalDDx | Occlusion-VPMI-GRPO | 96 | 1061 | 47 | 80 | 448 | -3.11 [-5.21, -1.06] |
| structured | closed | SFT-Only | Zero-shot | 96 | 416 | 31 | 38 | 72 | -1.68 [-5.68, +2.37] |
| structured | closed | CausalDDx | Zero-shot | 96 | 416 | 31 | 39 | 73 | -1.92 [-6.08, +2.12] |
| structured | closed | CausalDDx | SFT-Only | 96 | 416 | 20 | 21 | 44 | -0.24 [-3.49, +2.91] |
| structured | closed | CausalDDx | Outcome-GRPO | 96 | 416 | 14 | 21 | 37 | -1.68 [-4.38, +0.97] |
| structured | closed | CausalDDx | Occlusion-VPMI-GRPO | 96 | 416 | 17 | 26 | 47 | -2.16 [-5.21, +0.72] |
| structured | open | SFT-Only | Zero-shot | 96 | 645 | 41 | 114 | 529 | -11.32 [-14.73, -7.91] |
| structured | open | CausalDDx | Zero-shot | 96 | 645 | 40 | 116 | 531 | -11.78 [-15.29, -8.27] |
| structured | open | CausalDDx | SFT-Only | 96 | 645 | 35 | 38 | 395 | -0.47 [-3.16, +2.15] |
| structured | open | CausalDDx | Outcome-GRPO | 96 | 645 | 21 | 56 | 366 | -5.43 [-8.27, -2.72] |
| structured | open | CausalDDx | Occlusion-VPMI-GRPO | 96 | 645 | 30 | 54 | 401 | -3.72 [-6.51, -0.94] |
| structured | yes no | SFT-Only | Zero-shot | 96 | 355 | 23 | 33 | 56 | -2.82 [-6.85, +1.36] |
| structured | yes no | CausalDDx | Zero-shot | 96 | 355 | 24 | 34 | 58 | -2.82 [-7.00, +1.38] |
| structured | yes no | CausalDDx | SFT-Only | 96 | 355 | 18 | 18 | 36 | +0.00 [-3.61, +3.53] |
| structured | yes no | CausalDDx | Outcome-GRPO | 96 | 355 | 11 | 17 | 28 | -1.69 [-4.84, +1.40] |
| structured | yes no | CausalDDx | Occlusion-VPMI-GRPO | 96 | 355 | 13 | 24 | 38 | -3.10 [-6.52, +0.27] |
| structured | screened | SFT-Only | Zero-shot | 94 | 1039 | 72 | 144 | 588 | -6.93 [-9.57, -4.35] |
| structured | screened | CausalDDx | Zero-shot | 94 | 1039 | 71 | 146 | 590 | -7.22 [-10.20, -4.39] |
| structured | screened | CausalDDx | SFT-Only | 94 | 1039 | 55 | 58 | 432 | -0.29 [-2.34, +1.75] |
| structured | screened | CausalDDx | Outcome-GRPO | 94 | 1039 | 35 | 74 | 394 | -3.75 [-5.91, -1.67] |
| structured | screened | CausalDDx | Occlusion-VPMI-GRPO | 94 | 1039 | 47 | 79 | 442 | -3.08 [-5.25, -1.03] |
| raw | official | SFT-Only | Zero-shot | 96 | 1061 | 37 | 120 | 394 | -7.82 [-9.84, -5.68] |
| raw | official | CausalDDx | Zero-shot | 96 | 1061 | 44 | 120 | 399 | -7.16 [-9.34, -5.01] |
| raw | official | CausalDDx | SFT-Only | 96 | 1061 | 29 | 22 | 160 | +0.66 [-0.58, +1.90] |
| raw | official | CausalDDx | Outcome-GRPO | 96 | 1061 | 15 | 12 | 116 | +0.28 [-0.66, +1.24] |
| raw | official | CausalDDx | Occlusion-VPMI-GRPO | 96 | 1061 | 30 | 22 | 175 | +0.75 [-0.59, +2.10] |
| raw | screened | SFT-Only | Zero-shot | 94 | 1039 | 37 | 119 | 388 | -7.89 [-9.97, -5.72] |
| raw | screened | CausalDDx | Zero-shot | 94 | 1039 | 44 | 119 | 393 | -7.22 [-9.46, -4.98] |
| raw | screened | CausalDDx | SFT-Only | 94 | 1039 | 29 | 22 | 158 | +0.67 [-0.58, +1.94] |
| raw | screened | CausalDDx | Outcome-GRPO | 94 | 1039 | 15 | 12 | 114 | +0.29 [-0.67, +1.27] |
| raw | screened | CausalDDx | Occlusion-VPMI-GRPO | 94 | 1039 | 29 | 22 | 170 | +0.67 [-0.68, +2.02] |

## Report SLAKE first answers for MedGemma-4B · 2026-12-19T09:41:05Z

The full input list contains 1,061 questions with 0 missing references. The complete scored set has 1,061 decisions on 96 distinct RGB images per method and style. Screening retains 1,039 decisions on 94 images. Nested subsets can overlap. Exact match rates and binary metrics are percentages. A flag means at least one percent of answers could not be parsed under the declared rules. No positive transfer or noninferiority is presumed. Open strings can be valid but wrong.

The paired differences are percentage points. We resampled RGB image clusters with replacement 10,000 times at seed 2027. All questions on the same image stay together and the estimand weights individual questions. Intervals describe sampling uncertainty at fixed weights without multiplicity correction. The complete numeric artifact also includes the raw prompt contrasts, modality strata and screened subgroups. Prediction digest 89265b0bc6ecaeb4196883ff4baee5a1b435c3d040975064b7c94a14043cda75. Score SHA-256 ab8419902cb20c4c517b10da4f88a14da231d0c2f1c4f643961623844b82b386.

### First answers

| Style | Subset | Policy | N | Exact | Acc | BAcc | Macro F1 | Invalid | At cap | Both | Flag |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| structured | official | Zero-shot | 1061 | 618 | 58.25 | — | — | 5 | 2 | 2 | — |
| structured | official | SFT-Only | 1061 | 237 | 22.34 | — | — | 134 | 1 | 1 | yes |
| structured | official | Outcome-GRPO | 1061 | 303 | 28.56 | — | — | 109 | 0 | 0 | yes |
| structured | official | Occlusion-VPMI-GRPO | 1061 | 255 | 24.03 | — | — | 102 | 9 | 9 | yes |
| structured | official | CausalDDx | 1061 | 261 | 24.60 | — | — | 115 | 0 | 0 | yes |
| structured | closed | Zero-shot | 416 | 344 | 82.69 | — | — | 2 | 2 | 2 | — |
| structured | closed | SFT-Only | 416 | 184 | 44.23 | — | — | 134 | 1 | 1 | yes |
| structured | closed | Outcome-GRPO | 416 | 216 | 51.92 | — | — | 109 | 0 | 0 | yes |
| structured | closed | Occlusion-VPMI-GRPO | 416 | 218 | 52.40 | — | — | 95 | 2 | 2 | yes |
| structured | closed | CausalDDx | 416 | 194 | 46.63 | — | — | 115 | 0 | 0 | yes |
| structured | CT | Zero-shot | 472 | 277 | 58.69 | — | — | 2 | 1 | 1 | — |
| structured | CT | SFT-Only | 472 | 120 | 25.42 | — | — | 62 | 1 | 1 | yes |
| structured | CT | Outcome-GRPO | 472 | 150 | 31.78 | — | — | 58 | 0 | 0 | yes |
| structured | CT | Occlusion-VPMI-GRPO | 472 | 136 | 28.81 | — | — | 42 | 7 | 7 | yes |
| structured | CT | CausalDDx | 472 | 136 | 28.81 | — | — | 47 | 0 | 0 | yes |
| structured | MRI | Zero-shot | 228 | 126 | 55.26 | — | — | 0 | 0 | 0 | — |
| structured | MRI | SFT-Only | 228 | 57 | 25.00 | — | — | 23 | 0 | 0 | yes |
| structured | MRI | Outcome-GRPO | 228 | 60 | 26.32 | — | — | 20 | 0 | 0 | yes |
| structured | MRI | Occlusion-VPMI-GRPO | 228 | 63 | 27.63 | — | — | 15 | 0 | 0 | yes |
| structured | MRI | CausalDDx | 228 | 63 | 27.63 | — | — | 25 | 0 | 0 | yes |
| structured | X-ray | Zero-shot | 361 | 215 | 59.56 | — | — | 3 | 1 | 1 | — |
| structured | X-ray | SFT-Only | 361 | 60 | 16.62 | — | — | 49 | 0 | 0 | yes |
| structured | X-ray | Outcome-GRPO | 361 | 93 | 25.76 | — | — | 31 | 0 | 0 | yes |
| structured | X-ray | Occlusion-VPMI-GRPO | 361 | 56 | 15.51 | — | — | 45 | 2 | 2 | yes |
| structured | X-ray | CausalDDx | 361 | 62 | 17.17 | — | — | 43 | 0 | 0 | yes |
| structured | open | Zero-shot | 645 | 274 | 42.48 | — | — | 3 | 0 | 0 | — |
| structured | open | SFT-Only | 645 | 53 | 8.22 | — | — | 0 | 0 | 0 | — |
| structured | open | Outcome-GRPO | 645 | 87 | 13.49 | — | — | 0 | 0 | 0 | — |
| structured | open | Occlusion-VPMI-GRPO | 645 | 37 | 5.74 | — | — | 7 | 7 | 7 | yes |
| structured | open | CausalDDx | 645 | 67 | 10.39 | — | — | 0 | 0 | 0 | — |
| structured | yes no | Zero-shot | 355 | 305 | 85.92 | 85.96 | 86.15 | 2 | 2 | 2 | — |
| structured | yes no | SFT-Only | 355 | 165 | 46.48 | 46.76 | 54.69 | 134 | 1 | 1 | yes |
| structured | yes no | Outcome-GRPO | 355 | 195 | 54.93 | 55.12 | 64.02 | 109 | 0 | 0 | yes |
| structured | yes no | Occlusion-VPMI-GRPO | 355 | 199 | 56.06 | 56.20 | 64.28 | 95 | 2 | 2 | yes |
| structured | yes no | CausalDDx | 355 | 184 | 51.83 | 52.07 | 60.27 | 115 | 0 | 0 | yes |
| structured | screened | Zero-shot | 1039 | 603 | 58.04 | — | — | 4 | 1 | 1 | — |
| structured | screened | SFT-Only | 1039 | 232 | 22.33 | — | — | 132 | 1 | 1 | yes |
| structured | screened | Outcome-GRPO | 1039 | 296 | 28.49 | — | — | 107 | 0 | 0 | yes |
| structured | screened | Occlusion-VPMI-GRPO | 1039 | 249 | 23.97 | — | — | 101 | 9 | 9 | yes |
| structured | screened | CausalDDx | 1039 | 254 | 24.45 | — | — | 114 | 0 | 0 | yes |
| raw | official | Zero-shot | 1061 | 331 | 31.20 | — | — | 11 | 0 | 0 | yes |
| raw | official | SFT-Only | 1061 | 365 | 34.40 | — | — | 1 | 0 | 0 | — |
| raw | official | Outcome-GRPO | 1061 | 338 | 31.86 | — | — | 1 | 0 | 0 | — |
| raw | official | Occlusion-VPMI-GRPO | 1061 | 337 | 31.76 | — | — | 12 | 3 | 0 | yes |
| raw | official | CausalDDx | 1061 | 345 | 32.52 | — | — | 2 | 0 | 0 | — |
| raw | closed | Zero-shot | 416 | 322 | 77.40 | — | — | 11 | 0 | 0 | yes |
| raw | closed | SFT-Only | 416 | 308 | 74.04 | — | — | 1 | 0 | 0 | — |
| raw | closed | Outcome-GRPO | 416 | 307 | 73.80 | — | — | 1 | 0 | 0 | — |
| raw | closed | Occlusion-VPMI-GRPO | 416 | 297 | 71.39 | — | — | 12 | 0 | 0 | yes |
| raw | closed | CausalDDx | 416 | 308 | 74.04 | — | — | 2 | 0 | 0 | — |
| raw | open | Zero-shot | 645 | 9 | 1.40 | — | — | 0 | 0 | 0 | — |
| raw | open | SFT-Only | 645 | 57 | 8.84 | — | — | 0 | 0 | 0 | — |
| raw | open | Outcome-GRPO | 645 | 31 | 4.81 | — | — | 0 | 0 | 0 | — |
| raw | open | Occlusion-VPMI-GRPO | 645 | 40 | 6.20 | — | — | 0 | 3 | 0 | — |
| raw | open | CausalDDx | 645 | 37 | 5.74 | — | — | 0 | 0 | 0 | — |
| raw | yes no | Zero-shot | 355 | 299 | 84.23 | 84.24 | 85.57 | 11 | 0 | 0 | yes |
| raw | yes no | SFT-Only | 355 | 293 | 82.54 | 82.48 | 82.61 | 1 | 0 | 0 | — |
| raw | yes no | Outcome-GRPO | 355 | 298 | 83.94 | 83.89 | 84.02 | 1 | 0 | 0 | — |
| raw | yes no | Occlusion-VPMI-GRPO | 355 | 285 | 80.28 | 80.17 | 81.45 | 12 | 0 | 0 | yes |
| raw | yes no | CausalDDx | 355 | 298 | 83.94 | 83.89 | 84.13 | 2 | 0 | 0 | — |
| raw | screened | Zero-shot | 1039 | 325 | 31.28 | — | — | 10 | 0 | 0 | — |
| raw | screened | SFT-Only | 1039 | 358 | 34.46 | — | — | 1 | 0 | 0 | — |
| raw | screened | Outcome-GRPO | 1039 | 331 | 31.86 | — | — | 1 | 0 | 0 | — |
| raw | screened | Occlusion-VPMI-GRPO | 1039 | 330 | 31.76 | — | — | 12 | 3 | 0 | yes |
| raw | screened | CausalDDx | 1039 | 338 | 32.53 | — | — | 2 | 0 | 0 | — |

### Paired differences

| Style | Subset | Policy | Reference | Images | N | Rescued | Harmed | Changed | Acc difference [95%] |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| structured | official | SFT-Only | Zero-shot | 96 | 1061 | 19 | 400 | 765 | -35.91 [-39.01, -32.73] |
| structured | official | CausalDDx | Zero-shot | 96 | 1061 | 17 | 374 | 731 | -33.65 [-36.86, -30.51] |
| structured | official | CausalDDx | SFT-Only | 96 | 1061 | 58 | 34 | 561 | +2.26 [+0.46, +4.11] |
| structured | official | CausalDDx | Outcome-GRPO | 96 | 1061 | 40 | 82 | 503 | -3.96 [-5.91, -1.98] |
| structured | official | CausalDDx | Occlusion-VPMI-GRPO | 96 | 1061 | 63 | 57 | 654 | +0.57 [-1.33, +2.50] |
| structured | closed | SFT-Only | Zero-shot | 96 | 416 | 14 | 174 | 217 | -38.46 [-43.90, -33.17] |
| structured | closed | CausalDDx | Zero-shot | 96 | 416 | 9 | 159 | 200 | -36.06 [-41.67, -30.69] |
| structured | closed | CausalDDx | SFT-Only | 96 | 416 | 30 | 20 | 133 | +2.40 [-1.25, +5.84] |
| structured | closed | CausalDDx | Outcome-GRPO | 96 | 416 | 20 | 42 | 126 | -5.29 [-9.16, -1.44] |
| structured | closed | CausalDDx | Occlusion-VPMI-GRPO | 96 | 416 | 23 | 47 | 158 | -5.77 [-10.17, -1.44] |
| structured | open | SFT-Only | Zero-shot | 96 | 645 | 5 | 226 | 548 | -34.26 [-38.17, -30.36] |
| structured | open | CausalDDx | Zero-shot | 96 | 645 | 8 | 215 | 531 | -32.09 [-35.65, -28.51] |
| structured | open | CausalDDx | SFT-Only | 96 | 645 | 28 | 14 | 428 | +2.17 [+0.15, +4.31] |
| structured | open | CausalDDx | Outcome-GRPO | 96 | 645 | 20 | 40 | 377 | -3.10 [-5.36, -0.70] |
| structured | open | CausalDDx | Occlusion-VPMI-GRPO | 96 | 645 | 40 | 10 | 496 | +4.65 [+2.64, +6.84] |
| structured | yes no | SFT-Only | Zero-shot | 96 | 355 | 10 | 150 | 176 | -39.44 [-45.16, -33.69] |
| structured | yes no | CausalDDx | Zero-shot | 96 | 355 | 7 | 128 | 151 | -34.08 [-39.88, -28.41] |
| structured | yes no | CausalDDx | SFT-Only | 96 | 355 | 28 | 9 | 102 | +5.35 [+1.69, +9.07] |
| structured | yes no | CausalDDx | Outcome-GRPO | 96 | 355 | 18 | 29 | 91 | -3.10 [-6.98, +0.82] |
| structured | yes no | CausalDDx | Occlusion-VPMI-GRPO | 96 | 355 | 19 | 34 | 119 | -4.23 [-8.97, +0.83] |
| structured | screened | SFT-Only | Zero-shot | 94 | 1039 | 18 | 389 | 747 | -35.71 [-38.84, -32.56] |
| structured | screened | CausalDDx | Zero-shot | 94 | 1039 | 16 | 365 | 715 | -33.59 [-36.79, -30.43] |
| structured | screened | CausalDDx | SFT-Only | 94 | 1039 | 56 | 34 | 545 | +2.12 [+0.28, +3.98] |
| structured | screened | CausalDDx | Outcome-GRPO | 94 | 1039 | 38 | 80 | 488 | -4.04 [-6.08, -2.08] |
| structured | screened | CausalDDx | Occlusion-VPMI-GRPO | 94 | 1039 | 62 | 57 | 638 | +0.48 [-1.48, +2.47] |
| raw | official | SFT-Only | Zero-shot | 96 | 1061 | 74 | 40 | 729 | +3.20 [+1.21, +5.25] |
| raw | official | CausalDDx | Zero-shot | 96 | 1061 | 57 | 43 | 740 | +1.32 [-0.46, +3.09] |
| raw | official | CausalDDx | SFT-Only | 96 | 1061 | 12 | 32 | 296 | -1.89 [-3.24, -0.54] |
| raw | official | CausalDDx | Outcome-GRPO | 96 | 1061 | 9 | 2 | 160 | +0.66 [+0.09, +1.31] |
| raw | official | CausalDDx | Occlusion-VPMI-GRPO | 96 | 1061 | 23 | 15 | 385 | +0.75 [-0.29, +1.85] |
| raw | screened | SFT-Only | Zero-shot | 94 | 1039 | 71 | 38 | 711 | +3.18 [+1.23, +5.25] |
| raw | screened | CausalDDx | Zero-shot | 94 | 1039 | 54 | 41 | 722 | +1.25 [-0.47, +2.96] |
| raw | screened | CausalDDx | SFT-Only | 94 | 1039 | 12 | 32 | 289 | -1.92 [-3.32, -0.57] |
| raw | screened | CausalDDx | Outcome-GRPO | 94 | 1039 | 9 | 2 | 156 | +0.67 [+0.09, +1.32] |
| raw | screened | CausalDDx | Occlusion-VPMI-GRPO | 94 | 1039 | 23 | 15 | 379 | +0.77 [-0.30, +1.89] |

## Separate invalid decisions and valid errors on all 155600 external first answers · 2026-12-19T09:42:39Z

Structured CausalDDx scored lower than zero-shot on both external datasets and both backbones. On MedGemma, 1,707 of the 1,711 invalid PathVQA responses and all 115 invalid SLAKE responses had a nonempty answer outside the required yes/no vocabulary. None of those invalid responses hit the length cap. Qwen had nine and zero invalid responses, respectively. There is no uniform evidence of preserved cross-modality performance.

This is a descriptive audit motivated by the observed discrepancy. All 155,600 first responses retained their published correctness and validity. No output was recoded, repaired or dropped. No prompt was selected based on these test results. The use of a clinical trace template in a new task can affect both format and content.

### Attribution of the errors

Wrong means a valid string that failed exact matching. Cap counts invalid responses that reached the generation limit. No tag, malformed delimiters, empty text and outside yes/no are mutually exclusive invalid outcomes. The last three columns partition outside yes/no into literal present or absent, a phrase starting with yes or no, and the remainder. The same rules cover all ten policies and both templates. Nonempty open responses are judged by strict string match.

| Dataset | Model | Policy | Prompt | N | Correct | Wrong | Invalid | Cap | No tag | Malformed | Empty | Outside yes/no | Present or absent | Long yes/no | Other |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| PathVQA | Qwen3.5-9B | Zero-shot | raw | 6719 | 2798 | 3921 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | Zero-shot | structured | 6719 | 2532 | 4097 | 90 | 83 | 83 | 0 | 0 | 7 | 0 | 0 | 7 |
| PathVQA | Qwen3.5-9B | SFT | raw | 6719 | 2194 | 4525 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | SFT | structured | 6719 | 2087 | 4613 | 19 | 1 | 16 | 0 | 0 | 3 | 0 | 0 | 3 |
| PathVQA | Qwen3.5-9B | Outcome | raw | 6719 | 2196 | 4523 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | Outcome | structured | 6719 | 2089 | 4618 | 12 | 0 | 8 | 0 | 0 | 4 | 0 | 0 | 4 |
| PathVQA | Qwen3.5-9B | Occlusion | raw | 6719 | 2191 | 4528 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | Occlusion | structured | 6719 | 2066 | 4622 | 31 | 0 | 27 | 0 | 0 | 4 | 0 | 0 | 4 |
| PathVQA | Qwen3.5-9B | CausalDDx | raw | 6719 | 2218 | 4501 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | CausalDDx | structured | 6719 | 2060 | 4650 | 9 | 0 | 7 | 0 | 0 | 2 | 0 | 0 | 2 |
| PathVQA | MedGemma-4B | Zero-shot | raw | 6719 | 2148 | 4459 | 112 | 1 | 0 | 0 | 0 | 112 | 0 | 14 | 98 |
| PathVQA | MedGemma-4B | Zero-shot | structured | 6719 | 2287 | 4231 | 201 | 18 | 20 | 176 | 0 | 5 | 0 | 0 | 5 |
| PathVQA | MedGemma-4B | SFT | raw | 6719 | 2256 | 4445 | 18 | 0 | 0 | 0 | 0 | 18 | 0 | 17 | 1 |
| PathVQA | MedGemma-4B | SFT | structured | 6719 | 716 | 4123 | 1880 | 0 | 0 | 0 | 0 | 1880 | 454 | 4 | 1422 |
| PathVQA | MedGemma-4B | Outcome | raw | 6719 | 2210 | 4444 | 65 | 0 | 0 | 0 | 0 | 65 | 0 | 64 | 1 |
| PathVQA | MedGemma-4B | Outcome | structured | 6719 | 1202 | 4214 | 1303 | 1 | 2 | 0 | 0 | 1301 | 288 | 5 | 1008 |
| PathVQA | MedGemma-4B | Occlusion | raw | 6719 | 2155 | 4415 | 149 | 0 | 0 | 0 | 0 | 149 | 0 | 148 | 1 |
| PathVQA | MedGemma-4B | Occlusion | structured | 6719 | 1049 | 3909 | 1761 | 249 | 249 | 0 | 0 | 1512 | 415 | 6 | 1091 |
| PathVQA | MedGemma-4B | CausalDDx | raw | 6719 | 2220 | 4445 | 54 | 0 | 0 | 0 | 0 | 54 | 0 | 51 | 3 |
| PathVQA | MedGemma-4B | CausalDDx | structured | 6719 | 921 | 4087 | 1711 | 0 | 1 | 3 | 0 | 1707 | 247 | 4 | 1456 |
| SLAKE | Qwen3.5-9B | Zero-shot | raw | 1061 | 655 | 406 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Zero-shot | structured | 1061 | 526 | 515 | 20 | 20 | 20 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | SFT | raw | 1061 | 572 | 489 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | SFT | structured | 1061 | 446 | 615 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Outcome | raw | 1061 | 576 | 485 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Outcome | structured | 1061 | 484 | 577 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Occlusion | raw | 1061 | 571 | 490 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Occlusion | structured | 1061 | 475 | 585 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | CausalDDx | raw | 1061 | 579 | 482 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | CausalDDx | structured | 1061 | 442 | 619 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | MedGemma-4B | Zero-shot | raw | 1061 | 331 | 719 | 11 | 0 | 0 | 0 | 0 | 11 | 0 | 8 | 3 |
| SLAKE | MedGemma-4B | Zero-shot | structured | 1061 | 618 | 438 | 5 | 2 | 3 | 2 | 0 | 0 | 0 | 0 | 0 |
| SLAKE | MedGemma-4B | SFT | raw | 1061 | 365 | 695 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| SLAKE | MedGemma-4B | SFT | structured | 1061 | 237 | 690 | 134 | 1 | 1 | 0 | 0 | 133 | 41 | 0 | 92 |
| SLAKE | MedGemma-4B | Outcome | raw | 1061 | 338 | 722 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| SLAKE | MedGemma-4B | Outcome | structured | 1061 | 303 | 649 | 109 | 0 | 0 | 0 | 0 | 109 | 57 | 0 | 52 |
| SLAKE | MedGemma-4B | Occlusion | raw | 1061 | 337 | 712 | 12 | 0 | 0 | 0 | 0 | 12 | 0 | 12 | 0 |
| SLAKE | MedGemma-4B | Occlusion | structured | 1061 | 255 | 704 | 102 | 9 | 9 | 0 | 0 | 93 | 19 | 0 | 74 |
| SLAKE | MedGemma-4B | CausalDDx | raw | 1061 | 345 | 714 | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 2 | 0 |
| SLAKE | MedGemma-4B | CausalDDx | structured | 1061 | 261 | 685 | 115 | 0 | 0 | 0 | 0 | 115 | 38 | 0 | 77 |

### Paired outcomes

Entries count questions. The first letter refers to the source and the second to the destination. C means correct, W valid but wrong and I invalid. CW plus CI recovers all lost matches. WC plus IC recovers all gains. The within-policy row changes only the prompt and the associated stopping rule. It is descriptive and does not measure clinical validity.

| Dataset | Model | Source | Destination | CC | CW | CI | WC | WW | WI | IC | IW | II |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| PathVQA | Qwen3.5-9B | CausalDDx raw | CausalDDx structured | 1868 | 344 | 6 | 192 | 4306 | 3 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | Zero-shot structured | CausalDDx structured | 1781 | 748 | 3 | 275 | 3817 | 5 | 4 | 85 | 1 |
| PathVQA | Qwen3.5-9B | Zero-shot raw | CausalDDx raw | 2011 | 787 | 0 | 207 | 3714 | 0 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | Outcome structured | CausalDDx structured | 1841 | 248 | 0 | 217 | 4401 | 0 | 2 | 1 | 9 |
| PathVQA | Qwen3.5-9B | Outcome raw | CausalDDx raw | 2125 | 71 | 0 | 93 | 4430 | 0 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | Occlusion structured | CausalDDx structured | 1831 | 235 | 0 | 218 | 4404 | 0 | 11 | 11 | 9 |
| PathVQA | Qwen3.5-9B | Occlusion raw | CausalDDx raw | 2081 | 110 | 0 | 137 | 4391 | 0 | 0 | 0 | 0 |
| PathVQA | Qwen3.5-9B | SFT structured | CausalDDx structured | 1776 | 311 | 0 | 280 | 4333 | 0 | 4 | 6 | 9 |
| PathVQA | Qwen3.5-9B | SFT raw | CausalDDx raw | 2023 | 171 | 0 | 195 | 4330 | 0 | 0 | 0 | 0 |
| PathVQA | MedGemma-4B | CausalDDx raw | CausalDDx structured | 651 | 433 | 1136 | 251 | 3643 | 551 | 19 | 11 | 24 |
| PathVQA | MedGemma-4B | Zero-shot structured | CausalDDx structured | 737 | 401 | 1149 | 173 | 3509 | 549 | 11 | 177 | 13 |
| PathVQA | MedGemma-4B | Zero-shot raw | CausalDDx raw | 1693 | 423 | 32 | 452 | 3989 | 18 | 75 | 33 | 4 |
| PathVQA | MedGemma-4B | Outcome structured | CausalDDx structured | 792 | 73 | 337 | 64 | 3933 | 217 | 65 | 81 | 1157 |
| PathVQA | MedGemma-4B | Outcome raw | CausalDDx raw | 2149 | 59 | 2 | 58 | 4381 | 5 | 13 | 5 | 47 |
| PathVQA | MedGemma-4B | Occlusion structured | CausalDDx structured | 616 | 121 | 312 | 86 | 3645 | 178 | 219 | 321 | 1221 |
| PathVQA | MedGemma-4B | Occlusion raw | CausalDDx raw | 2013 | 136 | 6 | 151 | 4262 | 2 | 56 | 47 | 46 |
| PathVQA | MedGemma-4B | SFT structured | CausalDDx structured | 539 | 53 | 124 | 134 | 3869 | 120 | 248 | 165 | 1467 |
| PathVQA | MedGemma-4B | SFT raw | CausalDDx raw | 2061 | 175 | 20 | 156 | 4269 | 20 | 3 | 1 | 14 |
| SLAKE | Qwen3.5-9B | CausalDDx raw | CausalDDx structured | 408 | 171 | 0 | 34 | 448 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Zero-shot structured | CausalDDx structured | 371 | 155 | 0 | 69 | 446 | 0 | 2 | 18 | 0 |
| SLAKE | Qwen3.5-9B | Zero-shot raw | CausalDDx raw | 535 | 120 | 0 | 44 | 362 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Outcome structured | CausalDDx structured | 407 | 77 | 0 | 35 | 542 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Outcome raw | CausalDDx raw | 564 | 12 | 0 | 15 | 470 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | Occlusion structured | CausalDDx structured | 395 | 80 | 0 | 47 | 538 | 0 | 0 | 1 | 0 |
| SLAKE | Qwen3.5-9B | Occlusion raw | CausalDDx raw | 549 | 22 | 0 | 30 | 460 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | SFT structured | CausalDDx structured | 387 | 59 | 0 | 55 | 560 | 0 | 0 | 0 | 0 |
| SLAKE | Qwen3.5-9B | SFT raw | CausalDDx raw | 550 | 22 | 0 | 29 | 460 | 0 | 0 | 0 | 0 |
| SLAKE | MedGemma-4B | CausalDDx raw | CausalDDx structured | 188 | 63 | 94 | 73 | 622 | 19 | 0 | 0 | 2 |
| SLAKE | MedGemma-4B | Zero-shot structured | CausalDDx structured | 244 | 275 | 99 | 14 | 408 | 16 | 3 | 2 | 0 |
| SLAKE | MedGemma-4B | Zero-shot raw | CausalDDx raw | 288 | 42 | 1 | 50 | 668 | 1 | 7 | 4 | 0 |
| SLAKE | MedGemma-4B | Outcome structured | CausalDDx structured | 221 | 60 | 22 | 26 | 616 | 7 | 14 | 9 | 86 |
| SLAKE | MedGemma-4B | Outcome raw | CausalDDx raw | 336 | 2 | 0 | 9 | 712 | 1 | 0 | 0 | 1 |
| SLAKE | MedGemma-4B | Occlusion structured | CausalDDx structured | 198 | 32 | 25 | 46 | 642 | 16 | 17 | 11 | 74 |
| SLAKE | MedGemma-4B | Occlusion raw | CausalDDx raw | 322 | 15 | 0 | 13 | 699 | 0 | 10 | 0 | 2 |
| SLAKE | MedGemma-4B | SFT structured | CausalDDx structured | 203 | 29 | 5 | 35 | 647 | 8 | 23 | 9 | 102 |
| SLAKE | MedGemma-4B | SFT raw | CausalDDx raw | 333 | 32 | 0 | 12 | 682 | 1 | 0 | 0 | 1 |

On PathVQA, 1,149 previously correct structured zero-shot MedGemma answers became invalid under structured CausalDDx and 401 became valid errors. On SLAKE the corresponding counts were 99 and 275. In the Qwen comparison only 3 of 751 lost PathVQA matches and none of 155 lost SLAKE matches became invalid. Thus the losses include both output-vocabulary failures and changes in valid predictions. We cannot infer that changing a parser would repair them.

| Check | Result SHA-256 | CPU program SHA-256 | Guard SHA-256 |
| --- | --- | --- | --- |
| answer_form | 2b3c7d51a5f1b11fae61c9d56b44447cbac3ccd73c09deedd7c9c729a072920f | 14ffb0d315b4771c22caad24e575ff6cb28f41c8f21283897a45b1c2e7ebec5a | a1dd97d9b5c8d69571aa38481b8a9b031bfc1903a938d0e02595823901fb2c01 |
| answer_split | b28e8b6cd106c4572cd88f7d5c6aa56b462281a9b97da4ef3abe9db2beba232a | 4b73a34192aa89b5e0f16879ae6b64760dadb218332ca0b71af7128f1b6b2719 | 53968e8054d3d0acc04246568ce9c8275b9d7bf7dd070709f393f37bd1203181 |

Input seal 4cc09e3919f06ecdce326bd11b3981530eb8e08f83f907c018c31ab0afe9fa42. Score audit ab8419902cb20c4c517b10da4f88a14da231d0c2f1c4f643961623844b82b386. The second parsing implementation 260e42e15dc7808dec0efd9b9e79aa5203289cb4a5fde1966da556370564e3df agreed on validity and exact matches for every item. Both guarded replays produced identical transition matrices.
