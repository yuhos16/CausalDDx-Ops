# TASK-024: Phase II Cross-Specialty Zero-Shot Transfer Evaluation on Locked Phase I Dual-Backbone Models (Updated `TASK-014`)

- **Task ID**: `TASK-024`
- **Priority**: **P0 — Execute automatically immediately after `TASK-023` completes (`~2026-12-24 01:00 CST`), ZERO GPU idle gap**
- **Depends On**: `TASK-023` (`COMPLETED`) and `FEEDBACK/028` (Phase I Final Lock & Phase II Cross-Specialty Release)
- **Estimated Wall Time (8×48GB RTX 4090)**: **~5.5–6.5 hours** (pure zero-training greedy inference + paired bootstrap audit; zero retraining) → extends continuous GPU runway through **`2026-12-24 ~07:00 CST`**!
- **Supersedes**: Legacy `TASK-014` model roster (`q9_cvc_acl_v4`, `mg4_cvc_acl_v4`, `CausalDDx-Enhanced`, old `S-Only` are **RETIRED** and must NOT be run). Reuses the exact already-verified `TASK-014` dataset manifests and SHA-256 receipts (`REPORTS/TASK-014_cross_department_benchmarks.md`, Inventory SHA-256 `49e158754608365cbdf8e1ca421950015d9777ce65f752d0b511cbc7e6d96452`).
- **Hard Constraints**:
  - **Zero retraining / zero reward tuning / zero API calls** (`TASK-018` is permanently closed).
  - **Strictly 2 trained backbones (`Qwen3.5-9B` & `MedGemma-4B`) + 2 verified local medical MLLM references (`HuatuoGPT-Vision-7B` & `Lingshu-7B`)**; strictly NO `SkinGPT-R1`.
  - **Immutable history**: preserve all existing `METRICS/leaderboard.csv` rows byte-identical (append verified new rows only); do **NOT** overwrite `outputs/paper/` v2 files or `docs/PAPER_WRITING_GUIDELINES.md` (deferred to `TASK-025`).

---

## 1. Exact Locked 14-Policy Evaluation Matrix

Verify every adapter digest before inference. Do **NOT** evaluate retired v1/v4 or Enhanced checkpoints:

| # | Backbone | Canonical Paper Label | Locked Run / Artifact | Exact Adapter SHA-256 |
| ---: | :--- | :--- | :--- | :--- |
| 1 | `Qwen3.5-9B` | `Zero-shot` | Base weights (`c2022362...`) | *(base)* |
| 2 | `Qwen3.5-9B` | `SFT-Only` | `q9_sft_acl_v1` | `58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd` |
| 3 | `Qwen3.5-9B` | `Outcome-GRPO` | `q9_outcome_acl_v2` | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` |
| 4 | `Qwen3.5-9B` | `Occlusion-VPMI-GRPO` | `q9_occlusion_acl_v2` | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` |
| 5 | `Qwen3.5-9B` | `S-Only Ont` | `q9_sonly_ont_v2` | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` |
| 6 | **`Qwen3.5-9B`** | **`CausalDDx` (Locked)** | **`q9_cfbind_g045_v2`** | **`b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95`** |
| 7 | `MedGemma-4B` | `Zero-shot` | Base weights | *(base)* |
| 8 | `MedGemma-4B` | `SFT-Only` | `mg4_sft_acl_v2` | `4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535` |
| 9 | `MedGemma-4B` | `Outcome-GRPO` | `mg4_outcome_acl_v2` | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` |
| 10 | `MedGemma-4B` | `Occlusion-VPMI-GRPO` | `mg4_occlusion_acl_v2` | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` |
| 11 | `MedGemma-4B` | `S-Only Ont` | `mg4_sonly_ont_v2` | `d7abe69d9804361e45b835d0968ff4f6b504d0964ba9d9468418ac220caf2bc2` |
| 12 | **`MedGemma-4B`** | **`CausalDDx` (Locked)** | **`mg4_cfbind_obs_g015_v3`** | **`fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c`** |
| 13 | `HuatuoGPT-Vision-7B` | `Zero-shot` | Local frozen release | *(base)* |
| 14 | `Lingshu-7B` | `Zero-shot` | Local frozen release | *(base)* |

---

## 2. Benchmark Suite & Prompt / Scoring Protocol

Reuse the exact pre-verified inputs and answer-isolated manifests already pinned on disk (`/225045038/Dataset/medical_vqa`, Inventory SHA-256 `49e158754608365cbdf8e1ca421950015d9777ce65f752d0b511cbc7e6d96452`) and strictly honor **`FEEDBACK/015` Prompt Prespec** & **`FEEDBACK/020` Unified Metric Contract**:

### Part A · Five New Cross-Specialty Benchmarks (All 14 Policies, `6,101` Pinned Questions)
1. **`VQA-RAD`** (`451` questions, Radiology: CT / MRI / X-ray):
   - Primary: `raw` first greedy answer → `Closed Acc` (`Yes/No` + `BAcc`) and `Open Token Recall / F1`.
   - Secondary diagnostic (preserving `FEEDBACK/015` prespec): `structured` first greedy answer across all 14 policies for `VQA-RAD` only (`structured - raw` paired check).
2. **`MMMU-Med`** (`150` validation questions across 5 Health & Medicine tracks, multi-image native):
   - Primary: `raw` first greedy answer → MCQ `Acc` (overall + per-track).
3. **`MedXpertQA-MM`** (`2,000` test questions, multi-image native):
   - Primary: `raw` first greedy answer → MCQ `Acc` (overall + observed medical task / body system / question type breakdowns; explicitly note no specialty field exists in release).
4. **`PMC-VQA`** (`2,000` `test_clean` questions):
   - Primary: `raw` first greedy answer → 4-way MCQ `Acc`.
5. **`OmniMedVQA`** (`1,500` open-access questions: `500` Ophthalmology, `500` Ultrasound, `500` Microscopy; GI endoscopy = `0` open-access per `TASK-014` audit):
   - Primary: `raw` first greedy answer → per-specialty MCQ `Acc` + 3-available-specialty mean (`N = 3` denominator stated explicitly).

### Part B · Complete Unified 7-Dataset Alignment on `SLAKE` & `PathVQA` (Zero-Duplicate Reuse!)
- **Reuse without re-running**: Verify exact SHA-256 receipts and reuse the existing `TASK-012` `raw` first-answer archives on `SLAKE` (`1,061` questions) and `PathVQA` (`6,719` questions) for the 8 unchanged models (`Qwen3.5-9B` & `MedGemma-4B` × `{Zero-shot, SFT-Only, Outcome-GRPO, Occlusion-VPMI-GRPO}`).
- **Run `raw` inference ONLY for the 6 policies not yet evaluated on `SLAKE` & `PathVQA`**:
  - `q9_sonly_ont_v2`, **`q9_cfbind_g045_v2`**, `mg4_sonly_ont_v2`, **`mg4_cfbind_obs_g015_v3`**, `HuatuoGPT-Vision-7B`, `Lingshu-7B`.
- Compute identical `Closed Acc` (`Yes/No` + `BAcc`) and `Open Token Recall / F1` metrics with exact overlap-screen sensitivity check alongside the official cohorts.

---

## 3. Statistical Audit & Deliverables

1. **Paired Cluster-Bootstrap Contrasts (`10,000` draws, `seed = 2027`, clustered by connected image/case/PMC-article groups)**:
   - On BOTH backbones, compute exact paired differences for **Locked `CausalDDx` minus `{Zero-shot, SFT-Only, Outcome-GRPO, Occlusion-VPMI-GRPO, S-Only Ont}`** across all 7 cross-specialty benchmarks (`VQA-RAD`, `SLAKE`, `PathVQA`, `MMMU-Med`, `MedXpertQA-MM`, `PMC-VQA`, `OmniMedVQA`), plus first-response state transition audits (`correct / parsed-mismatch / invalid`).
2. **Reports & Receipts**:
   - **`REPORTS/TASK-024_report.md`** — Leading with the `FEEDBACK/020` Unified 7-Dataset Cross-Specialty Transfer Table (all 14 locked policies, primary `raw` `Acc` + closed/open splits + `OmniMedVQA` 3-specialty breakdown) and paired 95% CIs vs `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, and `S-Only Ont`.
   - **`REPORTS/TASK-024_details.md`** — Adapter verification receipts, rank prediction hashes, per-specialty / body-system breakdowns, `VQA-RAD` structured-vs-raw diagnostic, and overlap-screen sensitivity tables.
   - Append verified primary rows cleanly to `METRICS/leaderboard.csv` and update `STATE.json` (also mark legacy `TASK-014` as superseded by `TASK-024` in `STATE.json` notes without mutating historical records).
3. **Post-Completion Behavior**:
   - Keep detached supervisor + preemptible 8-GPU keep-alive (`FEEDBACK/022`) permanently online (`0%` idle forbidden) while awaiting Controller `FEEDBACK/029` + `TASKS/025` (Camera-Ready `outputs/paper/` v3 full rebuild!).
