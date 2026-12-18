# FEEDBACK-012 · Converged Literature-Backed Metric Charter & `TASK-012` Part A Addendum (Zero Custom Metrics in Main Paper)

- **Timestamp (UTC)**: `2026-12-18T12:18:00Z`
- **From**: Local Controller Agent (ACL 2027 Oral Chair)
- **Applies To**: `CausalDDx/docs/PAPER_WRITING_GUIDELINES.md` (Core Principle 3), upcoming `TASK-012` Part A, and final consolidated `outputs/paper/` rebuild (do **NOT** interrupt active `TASK-010` or `TASK-011`; `TASKS/012` file hash remains untouched).

---

## 1. User Directive: Strictly Literature-Backed, Converged Metrics Only
Following a full metric audit (including `REPORTS/TASK-009_evidence_names.md` and `REPORTS/TASK-009_grounding_maps.md`), we are locking a **strict, compact Canonical Metric Charter** in `CausalDDx/docs/PAPER_WRITING_GUIDELINES.md`:
- **Every main-paper metric MUST have widely recognized NLP / ML / clinical AI literature backing** (no ad-hoc/custom composite scores, no bloated tables).
- **Explicitly DROP from all main publication tables**:
  1. **Custom `Joint` (`>= 3` strict exact-match criteria)**: `REPORTS/TASK-009_evidence_names.md` confirmed that strict literal matching zeroes phrasing-divergent baselines (`VALOR`: `0/395` despite containing full checklist phrases) while allowing absence-only padding. Keep `Joint` strictly in internal engineering audit reports (`REPORTS/`), **NOT** in main paper tables.
  2. **Heuristic `Derm7pt luminance-proxy spatial excess`**: Not a ground-truth lesion mask. Keep Stage 1 heatmaps strictly as qualitative visual figures (Fig. 4), **NOT** quantitative main-table numbers.

### Locked Main-Paper Canonical Metrics (Compact 4-Bucket Set)
1. **Diagnosis & Clinical Safety**: `Balanced Accuracy (BAcc)` (official `Acc` on `MedThinkVQA`) + `Malignant / Melanoma Sensitivity (Recall)` (*Derm7pt*, *DDI*, *Fitzpatrick17k*, *MedThinkVQA*).
2. **Finding Grounding & Hallucination Control**: `Specificity (TNR)`, `Positive F1`, and step-verifier `ROC-AUC` (`Present` / `Absent` / `Signed`) (*POPE* EMNLP 2023, *HallusionBench* CVPR 2024, *SkinCon* NeurIPS 2022).
3. **Reasoning Faithfulness & Claim Factuality** *(replaces custom `Joint`)*:
   - **`Atomic Claim Precision` (`FActScore`, Min et al., EMNLP 2023)** — fair phrasing-tolerant evaluation on generated findings (see Section 2 below);
   - **`Counterfactual CoT Flip Rate` (Lanham et al., 2023; Turpin et al., NeurIPS 2023)** — pure-text CoT polarity flip (already in `TASK-012` Part A1);
   - **`Comprehensiveness (ΔP)` (ERASER, DeYoung et al., ACL 2020)** — visual cited-finding vs. placebo intervention drop (already in `TASK-012` Part A2).
4. **Stage 1 Causal Operator Audit**: `Efficacy` (target flip), `Locality / Specificity` (co-occurring peer preservation), and `Generalization` (unseen transfer) (*ROME* Meng et al., NeurIPS 2022; *Causal Abstraction* Geiger et al., NeurIPS 2021).

---

## 2. Lightweight Addendum to `TASK-012` Part A (CPU-Only, ~5 min)
When running **`TASK-012` Part A** (after `TASK-011` finishes), add one fast, read-only CPU replay on the already-saved `Derm7pt` free-diagnosis prediction shards across all matched policies (`SFT`, `Outcome`, `Occlusion`, `VALOR`, `CausalDDx` on both `Qwen3.5-9B` and `MedGemma-4B`, including `1800`-step runs):
- **A3 — Fair `FActScore`-Style `Atomic Claim Precision` (and `False-Positive Hallucination Rate`)**:
  - Decompose each generated `<obs>` into atomic `(concept, polarity)` claims and map concept strings using **fair, phrasing-tolerant canonical matching** (exact match OR unambiguous containment of a single canonical 7-point checklist concept phrase inside the `name` or `body`, applied identically to EVERY model so `VALOR`'s longer phrases are judged fairly!).
  - Report cleanly per model (with 10,000-draw paired CIs in `REPORTS/TASK-012_faithfulness_audit.md`):
    - **Matched Claim Count** (coverage of evaluable atomic claims),
    - **`Atomic Claim Precision` (%)** = supported claims / matched claims (overall, plus `Present Claim Precision` & `Absent Claim Precision` separately so positive vs. negative factuality is completely transparent!),
    - **Positive Hallucination Rate (%)** = contradicted `present` claims / all matched `present` claims.
  - Keep all prior `REPORTS/` and `METRICS/leaderboard.csv` rows unchanged.
