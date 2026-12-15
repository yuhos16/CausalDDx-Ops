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
