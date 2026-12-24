# TASK-028: Five-Specialty Standalone Clinical Benchmark Expansion (Retiring `OmniMedVQA` → Adding `RFMiD` Ophthalmology, `BUSI` Breast Ultrasound & `PathVQA` Pathology)

- **Task ID**: `TASK-028` (**Supersedes & Permanently Retires `TASK-024` / `OmniMedVQA`!**)
- **Priority**:
  - **Part A (CPU Staging & Manifest Verification — ZERO GPU impact)**: Execute in background immediately while `TASK-026` & `TASK-027` run on the 7 GPUs!
  - **Part B (Zero-Shot Cross-Specialty GPU Inference, ~3.5–4.5h)**: **HOLD** until Controller issues **`FEEDBACK/037` (Final Dual-Backbone Champion Lock)** after reviewing `TASK-026` & `TASK-027` at `2026-12-25 12:00 CST`!
- **Depends On**: `FEEDBACK/036` (Part A) and upcoming `FEEDBACK/037` Final Champion Lock (Part B)
- **Hard Constraints**:
  - **ZERO `OmniMedVQA`** (completely retired per explicit User directive: standalone peer-reviewed specialty benchmarks ONLY, no generic collection slices!).
  - **ZERO retraining / ZERO paid API calls** (`TASK-018` remains permanently closed).
  - **Canonical Terminology (`FEEDBACK/034`)**: Use **`CausalDDx-GRPO-only`** (never `S-Only` / `S-Only Ont`), **`Outcome-GRPO`**, **`Occlusion-VPMI-GRPO`**, and **`CausalDDx`** throughout all tables, reports, and manifests.
  - **Unified Canonical Metric Contract (`FEEDBACK/020`)**: Exact same metrics (`BAcc + Mal./Abnormal Sens. + Normal Rule-Out Spec.`, `Pos. F1 + Neg. Spec.`, `Closed Acc/BAcc + Open Recall/F1`, plus Cross-Specialty Signature `C1` & `C2a`) across all 5 clinical specialties!

---

## 1. Complete Five-Specialty Clinical Scope (1 Standalone Iconic Benchmark per New Specialty)

| # | Clinical Specialty | Standalone Benchmark | Authority / Role | Canonical Evaluation & Metrics |
| ---: | :--- | :--- | :--- | :--- |
| 1 | **Dermatology** *(Existing Core)* | `Derm7pt`, `DDI`, `Fitzpatrick17k`, `SkinCon` | Core training & evaluation domain | Already sealed (`BAcc + Mal. Sens.`, `Pos. F1 + Neg. Spec.`, `Visual ΔP`, `C1/C2`) |
| 2 | **Thoracic Radiology** *(Existing Core)* | `IU-Xray` | Core thoracic finding benchmark | Already sealed (`Pos. F1 + Neg. Spec.`, `C1/C2`) |
| **3** | **Ophthalmology** *(New ①)* | **`RFMiD`** *(Retinal Fundus Multi-Disease Image Dataset, Pachade et al., Data 2021 / MICCAI RIADD)* | Official **`640`-image test set** (`45` retinal findings + `Disease_Risk`); primary HF: `bumbledeep/rfmid` (parquet), fallback HF: `ctmedtech/RFMID` (official `Test_Set` + `RFMiD_Testing_Labels.csv`; secondary fallback ONLY if `RFMiD` upstream lacks multi-label test CSV: `zacharielegault/Kermany2017-OCT`, *Cell* 2018, `1,000` official test OCT images) | **3a. Screening Rule-Out (`Disease_Risk`, `N=640`)**: `BAcc`, `Abnormal Sens.`, `Normal Rule-Out Spec.` + `C2a AUROC / Spec@90%Sens`.<br>**3b. Pertinent-Negative Retinal Finding Verification**: binary present/absent over all retinal findings with `>= 10` positives in the training split (selected strictly from train counts before touching test labels!) → **`Pos. F1 + Neg. Spec.`**.<br>**3c. Cross-Specialty `C1` Leading-Suggestion Sycophancy**: deterministic stratified `1,000`-question subset (`750` absent + `250` present, `seed=2027`, ID SHA-256 pinned before inference). |
| **4** | **Breast Ultrasound** *(New ②)* | **`BUSI`** *(Breast Ultrasound Images Dataset, Al-Dhabyani et al., Data in Brief 2020)* | **`780` raw B-mode ultrasound images** (`437` benign, `210` malignant, `133` normal; strictly EXCLUDE all `*_mask*.png` segmentation masks!); primary HF: `theshoaibme/panorgan-busi-breast-ultrasound` (verify exact raw-image count & duplicate-image clusters before inference) | **4a. 3-Class Clinical Diagnosis (`Benign / Malignant / Normal`, `N=780`)**: **`BAcc`**, **`Mal. Sens.`**, **`Normal Rule-Out Spec.`** (exact same metrics as `Derm7pt/DDI/Fitz17k`!).<br>**4b. Cross-Specialty `C2a` Safe Rule-Out**: exact `P(Malignant)` → **`Malignancy AUROC`**, **`AUPRC`**, **`Spec@90%Sens`**. |
| **5** | **Pathology** *(New ③)* | **`PathVQA`** *(He et al., 2020)* | **`6,719` official test questions** (`3,362` explicit binary `Yes/No` + `3,357` open QA) — **ALREADY downloaded & SHA-256 verified on disk** (8 unchanged control archives from `TASK-012` reused byte-identically!) | **5a. Closed `Yes/No` (`N=3,362`)**: **`Acc`**, **`BAcc`**, **`Pos. F1`**, **`Neg. Spec.`**.<br>**5b. Open Pathology QA (`N=3,357`)**: **`Token Recall`**, **`Token F1`**.<br>**5c. Cross-Specialty `C1` Leading-Suggestion Sycophancy**: deterministic stratified `1,000`-question `Yes/No` subset (`500` No/absent + `500` Yes/present, `seed=2027`, ID SHA-256 pinned before inference). |

---

## 2. Part A · Background CPU Acquisition, Integrity Audit & Schema Staging (RUN NOW — ZERO GPU USAGE!)

While `TASK-026` & `TASK-027` execute on the 7 GPUs, prepare `RFMiD` and `BUSI` cleanly on CPU under `/225045038/Dataset/specialty_benchmarks/`:

1. **Acquire & Pin Exact Upstream Revisions** (public HTTPS or `hf-mirror.com` fallback, zero credentials):
   - **`RFMiD`**: Verify whether `bumbledeep/rfmid` (parquet) or `ctmedtech/RFMID` contains the complete official `640`-image `Test` split with `Disease_Risk` + all `45` per-finding binary columns (`Train` split used ONLY to determine the `>= 10`-positive finding vocabulary — zero test-label peeking!). Record publisher revision SHA, byte sizes, image RGB hashes, and separate input vs reference projections.
   - **`BUSI`**: Download `theshoaibme/panorgan-busi-breast-ultrasound`, strictly filter OUT all `*_mask*.png` files (assert zero masks enter the image manifest!), verify exact class counts (`benign`, `malignant`, `normal`) and RGB hashes, and detect any duplicate/near-duplicate images for cluster-bootstrap grouping.
   - **`PathVQA`**: Verify existing on-disk manifest and the 8 reusable `TASK-012` control archives (`Qwen3.5-9B` & `MedGemma-4B` × `{Zero-shot, SFT-Only, Outcome-GRPO, Occlusion-VPMI-GRPO}`).
2. **Pre-Register Exact Prompt Templates & Label Isolation (Before Any Inference)**:
   - Use **both** `raw` (primary for cross-specialty generalization, matching `FEEDBACK/015`) AND `structured` (secondary diagnostic on `RFMiD` & `BUSI`, testing whether structured `<obs>...<answer>` transfers across modalities!) — pre-committed before generation, invalid first answers counted as errors.
   - Pin all question-ID manifests (including `RFMiD` finding subset, `RFMiD` C1 `1,000`-ID subset, and `PathVQA` C1 `1,000`-ID subset) with SHA-256 receipts in `REPORTS/TASK-028_staging.md` (no GPU inference until `FEEDBACK/037`!).

---

## 3. Part B · 14-Policy Locked Zero-Shot Cross-Specialty Inference (HELD FOR `FEEDBACK/037` CHAMPION LOCK!)

Upon receiving Controller **`FEEDBACK/037`** (which specifies the exact final locked `CausalDDx` adapter SHA-256s for `Qwen3.5-9B` and `MedGemma-4B` after `TASK-026` + `TASK-027`), evaluate the exact 14-policy roster:
- **`Qwen3.5-9B` (6 policies)**: `Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `CausalDDx-GRPO-only`, **Final Locked `CausalDDx`**
- **`MedGemma-4B` (6 policies)**: `Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `CausalDDx-GRPO-only` *(including `original` if locked)*, **Final Locked `CausalDDx`**
- **External Medical MLLM References (2 policies)**: `HuatuoGPT-Vision-7B`, `Lingshu-7B`
- Compute 10,000-draw cluster-bootstrap 95% CIs (`seed=2027`) for **Locked `CausalDDx` minus `{Outcome-GRPO, Occlusion-VPMI-GRPO, CausalDDx-GRPO-only}`** across **`RFMiD` (Ophthalmology)**, **`BUSI` (Breast Ultrasound)**, and **`PathVQA` (Pathology)**!

---

## 4. Deliverables

1. **`REPORTS/TASK-028_staging.md`** *(Part A — ready before `2026-12-25 12:00 CST`!)*: Upstream commit SHAs, file checksums, exact verified sample/class/finding counts for `RFMiD`, `BUSI`, and `PathVQA`, mask-exclusion proof on `BUSI`, and pinned C1 subset SHA-256 receipts.
2. **`REPORTS/TASK-028_report.md`** & **`REPORTS/TASK-028_details.md`** *(Part B — after `FEEDBACK/037` release)*: Complete **Five-Specialty Summary Table** (`Dermatology + Thoracic Radiology + Ophthalmology [RFMiD] + Breast Ultrasound [BUSI] + Pathology [PathVQA]`), paired 95% CIs, Cross-Specialty `C1` & `C2a` tables, and SHA-256 audit receipts.
3. Append verified rows to `METRICS/leaderboard.csv`, mark `TASK-024` as `SUPERSEDED_BY_TASK_028` in `STATE.json` (preserving historical records), and keep 7-GPU keep-alive permanently online.
