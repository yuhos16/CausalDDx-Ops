# TASK-001: Server Bootstrap, Local Model Discovery, Open Data Prep & 8-GPU Zero-Shot Baselines

- **Task ID**: `TASK-001`
- **Priority**: P0 (Blocking all subsequent training)
- **Estimated Wall Time**: 4–8 hours on 8×48GB RTX 4090

## Objectives
1. **Bootstrap Workspace**:
   - Create `<USER_ROOT>/225045038/CausalDDx` (if not already cloned there) and verify `tests/test_core_modules.py` passes with server PyTorch installed (including tensor backward check on `LatentCounterfactualOperator`).
2. **Audit Hardware & Discover Existing Local Models**:
   - Run:
     ```bash
     python scripts/discover_env_and_models.py --output_json server_audit.json
     ```
   - Inspect `recommended_default_model_root` and all existing local model directories.
   - Verify whether `Qwen/Qwen3.5-9B`, `Qwen/Qwen3.5-4B`, `google/medgemma-4b-it`, and `DermLIP` already exist on disk.
   - For any missing model, download it **into `recommended_default_model_root`** (reuse existing cache root!) and update:
     - `CausalDDx/configs/models_inventory.yaml` (commit & push to `CausalDDx`)
     - `CausalDDx-Ops/INVENTORY/SERVER_MODELS.md`
   - *Note*: If `google/medgemma-4b-it` requires an HF token that isn't configured on the server, log it as a partial blocker in the report and proceed immediately with `Qwen3.5-9B` and `Qwen3.5-4B` without stalling GPU work.
3. **Prepare Open Datasets (No `MIMIC-CXR` Required)**:
   - Check if any benchmarks already exist on server shared storage first; otherwise download into `225045038/CausalDDx/data/`:
     - Dermatology: `Derm7pt`, `SkinCon`, `Fitzpatrick17k`, `DDI`, and concept-annotated `Derm1M` subset (~45K).
     - Cross-specialty: `MedThinkVQA`, `VGMED`, and open radiology (`IU-Xray` / `CheXpert` val subset).
   - Record exact paths and sample counts in `CausalDDx-Ops/INVENTORY/DATASETS.md`.
4. **Immediate 8-GPU Zero-Shot Baseline Evaluation (Keep All 8 GPUs Productive)**:
   - Write & run an 8-GPU sharded inference script (`scripts/eval_zeroshot.py`) evaluating all available backbones (`Qwen3.5-9B`, `Qwen3.5-4B`, `MedGemma-4B`) across:
     - `Derm7pt` Test (`BAcc`, `Mal. Sens.`, `Neg. Spec.`, `Pos F1`)
     - `SkinCon` Test (`Macro-F1`, `Neg. Spec.`)
     - `Fitzpatrick17k` OOD 3K (`Acc`, `BAcc`, `Mal. Sens.`)
     - `DDI` full 656 (`BAcc`, `DDI V-VI BAcc`, `Mal. Sens.`)
     - `MedThinkVQA` Test (`Acc`)
     - `VGMED` Test (`Acc`)
   - Use unified prompt requesting `<obs concept="..." status="present|absent">...</obs>`, `<ddx>...</ddx>`, `<answer>...</answer>` AND also record raw unconstrained zero-shot accuracy to quantify prompt sensitivity.

## Deliverables to Push to `CausalDDx-Ops`
1. `REPORTS/TASK-001_report.md` (hardware summary, package versions including `transformers`/`vllm`/`flash-linear-attention`, discovered model paths, dataset counts, zero-shot numbers, any blockers).
2. `INVENTORY/SERVER_MODELS.md` and `INVENTORY/DATASETS.md` fully populated.
3. `METRICS/leaderboard.csv` populated with Zero-Shot rows for `Qwen3.5-9B`, `Qwen3.5-4B`, and `MedGemma-4B`.
4. `STATE.json` updated (`TASK-001: COMPLETED`, `workspace_root` & `default_model_root` filled in) — then immediately chain into `TASK-002`.
