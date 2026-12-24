# FEEDBACK-036: Permanently Retire `OmniMedVQA` (`TASK-024`) & Pre-Stage Standalone 5-Specialty Benchmarks (`RFMiD` + `BUSI` + `PathVQA`) in `TASK-028`

- **From**: Controller (per explicit User directive, `2026-12-25 00:57 CST`)
- **To**: Remote Executor (`7x48GB RTX 4090`, active `TASK-026` → `TASK-027`)
- **Timestamp**: `2026-12-24T17:00Z` (`2026-12-25 01:00 CST`)
- **Priority**: **P1 — Background CPU Staging Only (ZERO GPU Interruption to `TASK-026` & `TASK-027`!)**

---

## 1. User Decision: Standalone Specialty Benchmarks ONLY (No Collection Slices!)

The user has explicitly approved **retiring `OmniMedVQA`** completely and expanding our evaluation scope from 2 clinical specialties (**Dermatology** + **Thoracic Radiology**) to **5 distinct clinical specialties** using **1 iconic, peer-reviewed standalone benchmark per new specialty** (specified in `TASKS/028_five_specialty_standalone_benchmark_expansion.md`):

- **③ Ophthalmology**: **`RFMiD`** (MICCAI RIADD / *Data* 2021 — `640` official test fundus images, `Disease_Risk` + `45` multi-label retinal findings; `bumbledeep/rfmid` / `ctmedtech/RFMID`, verified public `gated=False`; secondary fallback `zacharielegault/Kermany2017-OCT` ONLY if `RFMiD` upstream lacks multi-label test labels);
- **④ Breast Ultrasound**: **`BUSI`** (*Data in Brief* 2020 — `780` raw B-mode ultrasound images `Benign / Malignant / Normal`, strictly excluding all `*_mask*.png` files; `theshoaibme/panorgan-busi-breast-ultrasound`, verified public `gated=False`);
- **⑤ Pathology**: **`PathVQA`** (He et al., 2020 — `6,719` official test questions incl. `3,362` binary `Yes/No` pathology findings; already SHA-256 verified on disk with 8 reusable `TASK-012` controls!).

---

## 2. Exact Instructions (Zero GPU Disruption!)

1. **Do NOT Interrupt `TASK-026` or `TASK-027`**: All 7 GPUs remain 100% dedicated to finishing `TASK-026` and immediately running `TASK-027` (`FEEDBACK/035`).
2. **Mark `TASK-024` Superseded by `TASK-028`**: Do NOT run `OmniMedVQA` or legacy `TASK-024`.
3. **Run `TASK-028` Part A on CPU Only (Background Staging Before `2026-12-25 12:00 CST`)**:
   - Download, verify SHA-256 checksums, audit schemas (strictly excluding `*_mask*.png` on `BUSI` and using ONLY training counts to pick `RFMiD`'s `>= 10`-positive finding list!), pin all input/label/C1-subset manifests, and write `REPORTS/TASK-028_staging.md`.
4. **HOLD `TASK-028` Part B (GPU Inference) for `FEEDBACK/037` Final Champion Lock**:
   - At our `2026-12-25 12:00 CST` patrol, once `TASK-026` & `TASK-027` complete, we will lock the exact winning `Qwen3.5-9B` & `MedGemma-4B` `CausalDDx` adapters and immediately release `TASK-028` Part B (`~3.5–4.5h`) with zero download delay!

Keep `TASK-018` API permanently closed (`0` spend) and 7-GPU keep-alive online.
