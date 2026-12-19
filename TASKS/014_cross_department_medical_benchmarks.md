# TASK-014 · Cross-Department Classic Medical MLLM Benchmark Suite (Zero-Shot OOD Transfer)

- **Status**: `PENDING` (launch **immediately** after `TASK-013` completes; zero GPU idle gap)
- **Priority**: `P1` (Cross-specialty breadth expansion before `2026-12-28` Hard Experiment Freeze)
- **Estimated Wall Time**: `~5.5–6.5 hours` on 8× RTX 4090 (pure zero-training evaluation; zero retraining)
- **Related Feedback**: `FEEDBACK/014_dispatch_task014_cross_department_benchmarks.md`
- **Strict Non-Negotiable Constraints**:
  - **Zero retraining / zero reward tuning**: evaluate ONLY already-locked 600-step checkpoints and verified zero-shot external medical MLLMs.
  - **Strictly NO `SkinGPT-R1`**; **strictly 2 trained backbones (`Qwen3.5-9B` & `MedGemma-4B`)**.
  - **Immutable history**: preserve all existing `METRICS/leaderboard.csv` rows byte-identical (append verified new rows only). Never commit weights, raw images, or rendered PDFs/PNGs.
  - **Graceful non-blocking acquisition**: if any individual upstream HuggingFace dataset is gated, unavailable, or fails checksum/schema validation, log exact diagnostic + SHA-256 and continue cleanly with the remaining datasets without halting `TASK-014`.

---

## 1. Benchmark Portfolio (5 Classic Cross-Department Datasets)

Reuse the exact leak-free acquisition, SHA-256 pinning, image hashing, and answer-isolation architecture established in `scripts/ood_acquisition.py` and `causalddx/data/medical_vqa.py` (reference answers NEVER enter model inputs; cache raw archives under `/225045038/Dataset/medical_vqa` outside git):

1. **`VQA-RAD`** (*Lau et al., Scientific Data 2018* — **Radiology: Head/Chest/Abdomen CT, MRI, X-ray**)
   - Source: `flaviagiammarino/vqa-rad` (HuggingFace public parquet), official **`test` split** (`451` questions).
   - Completes the canonical **"Big 3" Medical VQA triad** alongside `SLAKE` and `PathVQA` from `TASK-012`.
   - Official metrics: `Closed Acc` (`Yes/No` + `BAcc`) and `Open Token Recall / F1` (exact same scorer as `SLAKE`/`PathVQA` in `causalddx/eval/medical_vqa.py`), plus modality breakdown (`CT / MRI / X-ray`).

2. **`MMMU (Health & Medicine)`** (*Yue et al., CVPR 2024* — **Multi-Specialty Clinical & Diagnostic Medicine**)
   - Source: `MMMU/MMMU` (HuggingFace public), official **`validation` split** (publicly labeled standard benchmark split) across all **5 Health & Medicine tracks**:
     - `Clinical_Medicine`, `Diagnostics_and_Laboratory_Medicine`, `Basic_Medical_Science`, `Pharmacy`, `Public_Health` (`150` labeled multimodal questions; also log if any public `dev` items are kept strictly separate—evaluate `validation` only!).
   - Official metric: Multiple-Choice `Accuracy (Acc)` overall and per subtrack (handling multi-image items natively via each model's multi-image template; unparsed first answers counted as errors).

3. **`MedXpertQA (Multimodal)`** (*Zuo et al., ICML 2025* — **17 Clinical Specialties / 11 Organ Systems Board-Style Reasoning**)
   - Source: `TsinghuaC3I/MedXpertQA` (HuggingFace public), official **`MM` `test` split** (`2,000` multimodal multiple-choice questions).
   - Official metrics: Overall Multiple-Choice `Accuracy (Acc)`, `Macro-Specialty Acc`, and breakdown by clinical specialty / medical task (`Diagnosis`, `Treatment`, `Basic Medicine`) and body system.

4. **`PMC-VQA` (`test_clean`)** (*Zhang et al., 2023* — **Multi-Specialty PubMed Clinical Figure VQA**)
   - Source: `xmcmic/PMC-VQA` (HuggingFace public), official **`test_clean` multiple-choice split**.
   - If `test_clean` contains `> 2,000` valid image-question rows, draw a deterministic stratified sample of exactly `2,000` questions (`seed=2027`, pinned question-ID manifest SHA-256 before inference); otherwise evaluate the full `test_clean` split.
   - Official metric: 4-way Multiple-Choice `Accuracy (Acc)`.

5. **`OmniMedVQA` Cross-Specialty Unseen-Modality Suite** (*Hu et al., CVPR 2024* — **4 New Unseen Clinical Specialties**)
   - Source: public HuggingFace open-access `OmniMedVQA` release (`foreverbeliever/OmniMedVQA` or verified official open-access mirror).
   - Specifically extract the **4 distinct clinical specialties NOT covered by Dermatology / Chest X-ray / Histopathology**:
     1. **Ophthalmology** (`Fundus Photography` + `OCT`),
     2. **Ultrasound**,
     3. **Endoscopy (GI)**,
     4. **Microscopy** (hematology / cellular microscopy).
   - Draw a deterministic balanced sample of `500` multiple-choice questions per specialty (`2,000` total, `seed=2027`, zero duplicate images within a specialty, pinned question-ID SHA-256 before inference; if a specialty has `< 500` open-access items, take all available and document exact `N`).
   - Official metrics: Per-specialty MCQ `Accuracy (Acc)` and 4-specialty `Macro-Acc`.

---

## 2. Evaluated Model Matrix (12 Models Total, Matched Protocol)

Evaluate every accessible benchmark above across the exact same **12 locked models** (first-generation greedy decoding; unparsed first answers stay in denominator as errors; record both `raw` standard benchmark prompt and `structured` `<obs>/<diagnosis>` prompt for trained policies where applicable — or follow the exact `STYLES` convention established in `scripts/ood_inference.py` for apples-to-apples consistency with `SLAKE` & `PathVQA`):

- **`Qwen3.5-9B` (5 policies)**:
  1. `Qwen3.5-9B Zero-shot`
  2. `Qwen3.5-9B SFT-Only` (`q9_sft_acl_v1`)
  3. `Qwen3.5-9B Outcome-GRPO (600)` (`q9_outcome_acl_v2`)
  4. `Qwen3.5-9B Occlusion-VPMI-GRPO (600)` (`q9_occlusion_acl_v2`)
  5. **`Qwen3.5-9B CausalDDx (600)`** (`q9_cvc_acl_v4`)
- **`MedGemma-4B` (5 policies)**:
  6. `MedGemma-4B Zero-shot`
  7. `MedGemma-4B SFT-Only` (`mg4_sft_acl_v2`)
  8. `MedGemma-4B Outcome-GRPO (600)` (`mg4_outcome_acl_v2`)
  9. `MedGemma-4B Occlusion-VPMI-GRPO (600)` (`mg4_occlusion_acl_v2`)
  10. **`MedGemma-4B CausalDDx (600)`** (`mg4_cvc_acl_v4`)
- **External Medical MLLM Zero-Shot References (2 verified local models)**:
  11. `HuatuoGPT-Vision-7B`
  12. `Lingshu-7B`

---

## 3. Statistical Audit & Deliverables

1. **Paired Bootstrap 95% CIs (`10,000` draws, `seed=2027`, clustered by image/case ID)**:
   - Compute exact paired deltas for **`CausalDDx` minus `Zero-shot`**, **`CausalDDx` minus `SFT-Only`**, **`CausalDDx` minus `Outcome-GRPO`**, and **`CausalDDx` minus `Occlusion-VPMI-GRPO`** on both backbones for every dataset and specialty slice.
2. **Reports & Receipts**:
   - Write comprehensive audit report, acquisition/manifest SHA-256 receipts, full per-dataset & per-specialty tables, and paired 95% CIs to **`REPORTS/TASK-014_cross_department_benchmarks.md`** and summary pointer in **`REPORTS/TASK-014_report.md`**.
   - Append verified primary rows cleanly to `METRICS/leaderboard.csv`.
3. **Separate Draft LaTeX Table (Non-Destructive)**:
   - Export a clean, zero-leakage consolidated cross-department LaTeX table combining `SLAKE` & `PathVQA` (`TASK-012`) with all verified `TASK-014` benchmarks to `/225045038/CausalDDx/outputs/paper/table_cross_department_draft.tex` (strictly adhering to `PAPER_WRITING_GUIDELINES.md`: converged official metrics only, zero internal version labels). Do **not** overwrite `TASK-013`'s main Tables 1–3 yet; Controller will review the full 7-dataset cross-department matrix to finalize Main vs. Appendix placement cleanly before the `2026-12-28` freeze.

---

## Post-Completion Behavior
Once `TASK-014` finishes and `STATE.json`, `REPORTS/TASK-014_report.md`, `REPORTS/TASK-014_cross_department_benchmarks.md`, and `METRICS/leaderboard.csv` are pushed:
- Release all 8 GPUs cleanly and enter `AGENT_SYSTEM_PROMPT.md` Rule 6 lightweight 10–15 min polling while awaiting Controller review.
