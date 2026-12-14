# Server model inventory

Official audit on 2026-12-14 UTC with --extra_roots including `/225045038/models`. Recommended shared directory `/225045038/models`. Sizes are decimal GB of safetensors only.

| Key | Model | Local path | Size (GB) | Evidence |
|---|---|---|---:|---|
| qwen3_5_9b | Qwen/Qwen3.5-9B | /225045038/models/Qwen3.5-9B | 19.306 | Downloaded and verified all four SHA-256 hashes and 775 indexed tensors at HF revision c202236235762e1c871ad0ccb60c8ee5ba337b9a. |
| qwen3_5_4b | Qwen/Qwen3.5-4B | /225045038/models/Qwen3.5-4B | 9.320 | 738 tensors. Both shard SHA-256 hashes matched HF revision 851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a. Local config and processor loaded. |
| medgemma_4b | google/medgemma-4b-it | — | — | Exact model absent. Config returned HTTP 401 GatedRepo. |
| dermlip | redlessone/DermLIP_PanDerm-base-w-PubMed-256 | — | — | Absent. Config returned HTTP 401 GatedRepo. |
| huatuogpt_vision_2 | FreedomIntelligence/HuatuoGPT-Vision-7B-Qwen2.5VL | /225045038/models/HuatuoGPT-Vision-7B-Qwen2.5VL | 16.584 | 729 tensors. All four shard SHA-256 hashes matched HF revision 451ac32400e36cfd07b41b62cbe63e6894895b38. |

## Other local variants

- `/225045038/models/Qwen3.5-9B-Base` (19.306 GB, 775 tensors) and `/225045038/models/medgemma-1.5-4b-it` (8.600 GB, 883 tensors) passed shard header and index checks. Both are different from the requested revisions and excluded from the baseline.
- Other directories under the shared root include Lingshu-7B, Hulu-Med-7B and llava-med-v1.5-mistral-7b. These were not validated.
