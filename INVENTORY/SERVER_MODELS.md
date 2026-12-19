# Server model inventory

Official audit on 2026-12-14 UTC with --extra_roots including `/225045038/models`. Recommended shared directory `/225045038/models`. Sizes are decimal GB of safetensors only.

| Key | Model | Local path | Size (GB) | Evidence |
|---|---|---|---:|---|
| qwen3_5_9b | Qwen/Qwen3.5-9B | /225045038/models/Qwen3.5-9B | 19.306 | Downloaded and verified all four SHA-256 hashes and 775 indexed tensors at HF revision c202236235762e1c871ad0ccb60c8ee5ba337b9a. |
| qwen3_5_4b | Qwen/Qwen3.5-4B | /225045038/models/Qwen3.5-4B | 9.320 | 738 tensors. Both shard SHA-256 hashes matched HF revision 851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a. Local config and processor loaded. |
| medgemma_4b | google/medgemma-4b-it | /225045038/models/medgemma-4b-it | 8.600 | Verified all 15 files, two LFS SHA-256 digests and all 883 tensor-to-shard assignments at 290cda5eeccbee130f987c4ad74a59ae6f196408. Model and processor loaded locally. |
| dermlip | redlessone/DermLIP_PanDerm-base-w-PubMed-256 | /225045038/models/DermLIP_PanDerm-base-w-PubMed-256 | 0.784 | Verified 388 tensors and all 8 selected files at b455d4ca3b39a742ae9a8ea7d3246216c6d4bf4f. SHA-256 c01315cc8bda77decb7bfaaafaf4668979d065d0ded33c1cb42108cd8d56fedf. |
| huatuogpt_vision_2 | FreedomIntelligence/HuatuoGPT-Vision-7B-Qwen2.5VL | /225045038/models/HuatuoGPT-Vision-7B-Qwen2.5VL | 16.584 | 729 tensors. All four shard SHA-256 hashes matched HF revision 451ac32400e36cfd07b41b62cbe63e6894895b38. |

## Other local variants

- `/225045038/models/Qwen3.5-9B-Base` (19.306 GB, 775 tensors) and `/225045038/models/medgemma-1.5-4b-it` (8.600 GB, 883 tensors) passed shard header and index checks. Both are different from the requested revisions and excluded from the baseline.
- Other directories under the shared root include Lingshu-7B, Hulu-Med-7B and llava-med-v1.5-mistral-7b. These were not validated.

## Authenticated access check · 2026-12-15 06:00 UTC

Discovery selected the existing shared directory again. Hub authentication and both model metadata lookups succeeded. Config or weight downloads still require account authorization for [MedGemma](https://huggingface.co/google/medgemma-4b-it) and [DermLIP](https://huggingface.co/redlessone/DermLIP_PanDerm-base-w-PubMed-256). Complete denial messages are in the [Task 002 incident log](../REPORTS/TASK-002_report.md). The original 401 entries describe the earlier unauthenticated check.

## Access restored · 2026-12-15T06:11:47Z

Both repositories now permit retrieval using the local Hugging Face login. Download the original MedGemma release into the shared root. DermLIP resumed after a read timeout and passed the Hub SHA-256 check. Its safetensors contain both encoders. The BERT architecture config alone is at /225045038/models/pubmedbert-base-embeddings/config.json from NeuML/pubmedbert-base-embeddings revision b79526d6ef3645e0df4530322e266f24c829f5ef. SHA-256 d384b4ca85c7c1eb07767aa69479b722d255f8a40e4a484c6428982b8f18baca. No duplicate PyTorch pickle weights were requested.

## Original MedGemma verified · 2026-12-15T06:18:55Z

Download complete. The authenticated fetch of the first shard resumed from byte 1,593,835,520 using validated HTTP ranges. Both full files match the original manifest. The local loader had zero missing, extra or mismatched parameter keys. The earlier 1.5 release is excluded.

| Filename | SHA-256 |
|---|---|
| model-00001-of-00002.safetensors | acd1c5fbeda43edbd93f164edc23844da1cb6136d0af5120c7ece561be8fbd01 |
| model-00002-of-00002.safetensors | 1bed82e64597da81b1e663c59c4dae77df93edf8af95221054b541225d4f0313 |

## Shared root discovery recheck · 2026-12-15 06:41 UTC

The training environment sees 8 cards and the existing shared root `/225045038/models`. All five paths above matched the YAML inventory, including the OpenCLIP layout of DermLIP. Run `python scripts/discover_env_and_models.py --output_json server_audit.json` with the training dependencies on `PYTHONPATH`. The scan lists candidates. The tensor counts and content hashes above provide independent weight verification. The local snapshot has SHA-256 `24d4fa1589bc7ed41824656ba245dc74441bc479c231b9d99c706d0fea064c07`.

## Three local generalist references · 2026-12-19T06:04:49Z

The following local manifest check supersedes the earlier note that these paths had not been validated. The manifest SHA-256 covers locally present files. A successful native input check does not certify successful clinical generation. The [horizontal audit](../REPORTS/TASK-012_horizontal_and_ood.md) records each evaluation separately.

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

The separate local-code check also confirmed a KeyError for 'common_kwargs' at processing_hulumed.py line 829 for one and two file inputs on Hulu-Med. LLaVA-Med configuration was unrecognized and its processor resolved to a text tokenizer. Only Lingshu's architecture appeared in the native vLLM registry. Inspection SHA-256 127b650056d1df089b52fcfdd63bb4054f7ef976f266e4720e6380bc37959b92.

Inventory SHA-256 7f346b49c43ba74ca20e853cc9c56ab797526a798cff1dfec6328e5c921a39f1. No model was downloaded.
