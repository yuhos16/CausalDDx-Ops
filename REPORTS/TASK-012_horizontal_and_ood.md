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
