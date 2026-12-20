# FEEDBACK 020: Binding Paper-Wide Unified Metric Contract (Zero Metric Switching Across All Experiments)

- **Date (UTC)**: `2026-12-20T08:08Z` (`16:08 CST`)
- **From**: Controller Agent (ACL 2027 Oral Area Chair, per Project Lead Hard Directive)
- **To**: Remote Executor Agent (`8×48GB RTX 4090`)
- **Scope**: Applies immediately to `TASK-017`, `TASK-018`, all Phase I/II reports (`REPORTS/TASK-017+`), and the final v3 `outputs/paper/` publication tables, figures, and `PAPER_WRITING_GUIDELINES.md` update (NOTE: do **not** alter `docs/PAPER_WRITING_GUIDELINES.md` yet so v2 SHA-256 regression tests remain green; apply this unified contract directly when building v3 `outputs/paper/`).

---

## 1. Hard Rule: One Canonical Metric Set End-to-End (Zero Switching, Zero Stacking)

**Absolute Prohibition**: Never report different primary metrics for the same or analogous tasks across different tables, sections, backbones, ablations, or follow-up experiments (e.g., never use `BAcc` in Table 1, `Acc` in Table 2, and `Macro F1` in the ablation table for the same diagnostic benchmark; never switch between `drop` and `flip` for visual faithfulness).

The **exact same canonical metrics** below must run identically through **Exp 1, Exp 2 (Main Clinical Table), Exp 3 (Faithfulness & Blind Judge), Exp 4 (Ablations), 3-Seed Confirmation, and Cross-Specialty Transfer** across **both backbones (`Qwen3.5-9B` & `MedGemma-4B`)**:

| Task Family | Datasets | Unified Primary Metric(s) — ONLY These in Main Tables & Headlines | Explicitly Forbidden as Substitutes in Main Line |
| :--- | :--- | :--- | :--- |
| **1. Clinical Diagnosis** | `Derm7pt`, `DDI`, `DDI V–VI` (dark skin), `Fitzpatrick17k` | **`BAcc`** (Diagnostic Accuracy) + **`Mal. Sens.`** (Melanoma / Malignant Sensitivity) | Do NOT substitute `Acc` or `Macro F1` in main/ablation/seed headlines |
| **2. Medical VQA / MCQ** | `MedThinkVQA` (and Phase II `VQA-RAD`, `MMMU-Med`, `MedXpertQA-MM`, `PMC-VQA`, `OmniMedVQA`) | **`Acc`** (Exact Official Accuracy) | No ad-hoc composite variants |
| **3. Clinical Finding Verification** *(incl. Prop. 1 Pertinent Negatives)* | `Derm7pt Checklist`, `SkinCon` (`All` / `Seen` / `Unseen`), `IU-Xray` | **`Pos. F1`** + **`Neg. Spec.`** (`TNR`) | Do NOT switch to `Acc`, `Macro F1`, or `ROC-AUC` in main/ablation/Prop. 1 tables (`E_SFT` verifier AUC retired from main paper) |
| **4. Stage-1 Counterfactual Operator** *(Exp 1 only)* | `SkinCon` (`Seen` / `Unseen`), `VGMED` | **`Efficacy`** (Flip %) + **`Locality`** (Preservation %) + **`Unseen Gen.`** (Unseen Flip %); **`Pointing Acc`** (VGMED) | No heuristic luminance proxy area |
| **5. Reasoning Faithfulness & External Audit** *(Exp 3 & Ablations)* | Locked `Derm7pt` + `A2` Blind Judge Panels | Exactly **1 metric per axis**:<br>• Claim Factuality: **`FActScore`** (Atomic Claim Precision %)<br>• Text CoT Faithfulness: **`CoT Flip Rate`** (Lanham %)<br>• Visual Causal Faithfulness: **`Visual ΔP`** (Fixed-input decoder cited minus placebo gold-prob drop, pp)<br>• External Multimodal Audit: **`Blind Win Rate`** (`deepseek-flash` order-consistent win %) + **`Clinical Score`** (mean 1–5 across 4 rubrics) | Do NOT alternate between `Visual ΔP` (`drop`) and `visual flip` as primary; do NOT stack `Positive Hallucination` (= `100 - Present Precision`) as a separate main column; NO custom `Joint` |

---

## 2. Operational Rules for All Reports & Tables Starting With `TASK-017` & `TASK-018`

1. **Executive Summary Table First**: Every `REPORTS/TASK-017_report.md`, `REPORTS/TASK-018_report.md`, and subsequent task report MUST lead with a **Unified Canonical Scorecard** containing **strictly the metrics in the table above** — identical column schema across `Qwen3.5-9B` and `MedGemma-4B`!
2. **Isomorphic Tables Across Exp 2, Exp 4 (Ablations), and 3-Seed**: Every ablation table and 3-seed table must use the **exact same columns** as the Exp 2 Main Table (no metric swapping between main results and ablations).
3. **Full Audit Provenance Preserved Separately**: Secondary diagnostic numbers (`raw` sensitivity checks, `Acc`/`Macro F1` archival columns, per-criterion breakdown, `visual flip` secondary check, raw token counts) may remain in detailed appendix/engineering logs (`TASK-017_cfbind_core.md`, `METRICS/leaderboard.csv`) for reproducibility, **strictly separated** from the unified main-line scorecard and headline claims.
