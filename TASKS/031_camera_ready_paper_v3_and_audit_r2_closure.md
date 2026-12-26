# TASK-031: Immutable Camera-Ready `outputs/paper_v3/` Freeze, External Audit Round-2 Closure, & `PAPER_WRITING_GUIDELINES_V3.md`

- **Task ID**: `TASK-031`
- **Priority**: **P0 — Execute Immediately After `TASK-030` Parts C & D Complete (CPU-Only, `~30–45 min`, ZERO GPU Training, Must Push to `origin/main` BEFORE `2026-12-26 16:15 CST` / `08:15 UTC` — 30 min Before 72h Container Hard Expiry!)**
- **Depends On**: `TASK-027`, `TASK-028`, `TASK-029`, `TASK-030` (`COMPLETED`), and `FEEDBACK/040`
- **Hard Constraints**:
  - **ZERO new training, ZERO paid API calls (`TASK-018` CLOSED), ZERO `OmniMedVQA`**.
  - **Immutability**: Preserve `outputs/paper/` (v2) completely untouched! Write all new camera-ready tables, figures, manifests, and receipts into **`outputs/paper_v3/`** inside the `CausalDDx` repo (and mirror compact paper tables + closure docs into `CausalDDx-Ops/REPORTS/` & `CausalDDx-Ops/`).
  - **Strict Audit #2 Compliance**: Every single row in every CSV/LaTeX table MUST carry an exact, deterministic pointer to its complete **Adapter SHA-256** and `(λ_proc, λ_cf, u)` configuration inside `ADAPTER_MANIFEST_SHA256.json`. NEVER merge distinct adapters under an undifferentiated label.
  - **Strict `FEEDBACK/038` Naming**: Use the 9 concise canonical names in paper tables and dashboard (`Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-GRPO`, `VALOR`, `Step-Label-GRPO`, `CausalDDx-GRPO-only`, `CausalDDx-CFBind-only`, `CausalDDx`), with version tags (`matched (0.125, u=1.0)` vs `ontology v2 (0.25, u=0.25)` vs `v1`) explicitly annotated in captions/appendix tables.

---

## Deliverable 1 · Immutable Camera-Ready Data & LaTeX Pack (`CausalDDx/outputs/paper_v3/`)

Generate programmatically from verified, sealed `TASK-013`–`TASK-030` JSON/CSV receipts (with deterministic replay verification & `manifest_sha256.json`):

1. **`ADAPTER_MANIFEST_SHA256.json` & `ADAPTER_MANIFEST_SHA256.md`**:
   - Complete provenance table of all headline, ablation, historical (`v1` / `ont_v2`), and external policies (`HuatuoGPT-Vision-7B`, `Lingshu-7B`, `deepseek-flash`), pinning exact checkpoint/adapter SHA-256, `(λ_proc, λ_cf, u)`, seed (`2027`), step (`600`), and source report.
2. **`TABLE_1_main_clinical_7bench.{csv,tex}`** (Main Clinical & Cross-Modality Table):
   - Both backbones (`Qwen3.5-9B`, `MedGemma-4B`): `Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-GRPO`, `VALOR`, `Step-Label-GRPO`, `CausalDDx-GRPO-only` (explicitly using matched `(0.125, 0, u=1.0)` for MedGemma and `(0.250, 0, u=0.25)` for Qwen, with historical `ont_v2` / `v1` in appendix!), and **`CausalDDx` at the unified cross-backbone binding weight `λ_cf = 0.025`** (`MedGemma (0.125, 0.025)` & `Qwen (0.250, 0.025)` — flagging explicitly if Part D reveals any anomaly on Qwen `0.025`), plus external baselines (`HuatuoGPT-Vision-7B`, `Lingshu-7B`, `deepseek-flash`).
   - Unified metrics (`FEEDBACK/020`): `Derm7pt BAcc / Melanoma Recall`, `DDI BAcc / Mal. Sens.`, `DDI V–VI BAcc / Mal. Sens.`, `Fitzpatrick17k BAcc / Mal. Sens.`, `Checklist Pos. F1 / Neg. Spec.`, `SkinCon All & Unseen Pos. F1 / Neg. Spec.`, `IU-Xray Pos. F1 / Neg. Spec.`, `MedThinkVQA Acc` (structured first answer primary, invalid counted as errors).
3. **`TABLE_2_five_specialty_standalone.{csv,tex}`** (5-Specialty Generalization Table):
   - Complete standalone peer-reviewed 5-specialty table (`Derm` + `IU-Xray` + `RFMiD` Ophthalmology + `BUSI` Breast Ultrasound + `PathVQA` Pathology — ZERO `OmniMedVQA`), integrating `TASK-028` and `TASK-030` Part D (`mg4_grpo_only_p125_u100`, `q9_ddx_anchor_p250_g015`, `q9_ddx_anchor_p250_g025`) with paired 95% CIs!
4. **`TABLE_3_factorial_and_dose_pareto.{csv,tex}`** (Zero-Confound 2×2 Factorial & Qwen 4-Dose Pareto Curve):
   - **Panel A (MedGemma Zero-Confound 2×2 Factorial, `λ_proc = 0.125, u = 1.0, λ_cf = 0.025`)**: `Outcome-GRPO`, `CausalDDx-GRPO-only (matched)`, `CausalDDx-CFBind-only`, `CausalDDx`, plus paired `Full − Process`, `Full − Binding`, and **Difference-of-Differences (DiD) Synergy** 95% CIs across clinical + `FActScore` + `CoT Flip` + `Visual ΔP`!
   - **Panel B (Qwen 4-Dose On-Policy `ddx_span` Pareto Curve + CFBind-only)**: ALL FOUR pre-registered doses `λ_cf ∈ {0.000, 0.015, 0.025, 0.045}` + `Outcome-GRPO` + `CausalDDx-CFBind-only`, showing `Derm7pt BAcc`, `Melanoma Recall`, `DDI BAcc`, `Checklist Neg. Spec.`, `C2a Derm7pt AUROC / Spec@90%`, `FActScore`, `CoT Flip`, `Visual ΔP` (vs Outcome & vs GRPO-only, Overall / Absent Injection / Present Erasure), and `First-Mention ΔP`!
5. **`TABLE_4_heldout_position_autoflip_coverage.{csv,tex}`** (Held-Out `N=395` Mechanistic Verification — Audit #3 Closure):
   - **Panel A**: Held-Out `N=395` `Derm7pt` Position Sensitivity (`First-Mention inside <ddx>` vs `Final <answer>`), both self-traces and fixed-donor controls, overall + Absent Injection + Present Erasure with 95% CIs.
   - **Panel B**: Held-Out `N=395` Autonomous Regeneration Visual Flip (`Auto-Visual Flip`) under Protocol 1 (Obs-Conditioned) and Protocol 2 (Full Image-Only), reporting `Cited Flip %`, `Placebo Flip %`, `Selective Auto-Flip (pp, 95% CI)`, polarity slices, and `Invalid Rate %`.
   - **Panel C**: Explanation Coverage & Confusion Decomposition (`Audit B3`: `SkinCon Unseen` exact `TP/FP/FN/TN` + `Derm7pt` active checklist coverage, precision, hallucination rate, and pattern counts).
6. **`TABLE_5_c1_c2_safety_suite.{csv,tex}`** (`C1` Adversarial Leading Suggestions + `C2a` Retrospective Risk Discrimination + `C2b` Selective Escalation).
7. **Publication-Ready Vector Figures (`outputs/paper_v3/figures/*.{pdf,png}`, clean ACL typography, high contrast)**:
   - `fig1_prop1_pertinent_negative_breakdown.{pdf,png}` (Proposition 1: Occlusion V-PMI negative penalty vs FiLM bidirectional flip + C1 Leading Neg. Spec. contrast).
   - `fig2_position_sensitivity_and_pareto.{pdf,png}` (Held-out `N=395` First-Mention vs Final `<answer>` collapse + Auto-Visual Flip + Qwen 4-dose Pareto frontier).
   - `fig3_medgemma_did_synergy_and_5specialty.{pdf,png}` (MedGemma zero-confound 2×2 DiD synergy + 5-specialty clinical & C1 gains across Dermatology, CXR, Ophthalmology, Ultrasound, Pathology).

---

## Deliverable 2 · Formal External Audit Round-2 Closure Report (`CausalDDx-Ops/REPORTS/TASK-031_external_audit_r2_response.md`)

Write a concise, evidence-linked point-by-point closure matrix addressing EVERY issue in `AUDITS/EXTERNAL_AUDIT_REPORT_1225.md`:
- **Major #1 (`MedGemma 2×2 Confound`)** → Closed by `TASK-030` Part A (`mg4_grpo_only_p125_u100`, exact DiD synergy receipts).
- **Major #2 (`Dashboard/Table Provenance & Overbroad Claims`)** → Closed by `b3c57a5` dashboard fix + `ADAPTER_MANIFEST_SHA256.json` + exact SHA-256 keys on every table row.
- **Major #3 (`First-Mention Held-Out Verification + Autonomous Regeneration Flip + B3 Coverage`)** → Closed by `TASK-030` Part C on all `N=395` independent `Derm7pt` test lesions.
- **Secondary Items (`B1` single-seed scope, `B2` Qwen dose-response & clinical-faithfulness trade-off, `B4` honest `C2b` / `SkinCon Unseen` / `MedGemma CoT Flip` reporting, `C1–C2` narrative tightening)** → Exact framing & disclosure rules locked for the manuscript.

---

## Deliverable 3 · Frozen Manuscript Blueprint (`CausalDDx-Ops/PAPER_WRITING_GUIDELINES_V3.md`)

A clean, LaTeX-ready blueprint for **`When Absence Is Evidence: Latent Counterfactual Reinforcement Learning for Faithful Medical Diagnosis`**:
- Exact section-by-section claim-to-artifact table (every quantitative claim in Abstract, Intro, Method, Main Results, Mechanistic Analysis, 5-Specialty, Limitations mapped 1-to-1 to exact `outputs/paper_v3/` file + SHA-256).
- Explicit "Do Not Overclaim" checklist (single-seed scope, honest Qwen clinical-vs-visual Pareto disclosure, honest `C2a/C2b` retrospective non-deployment disclaimers, zero `CVC-TTS` headline claim).

---

## Deliverable 4 · Final Pre-Freeze Live Dashboard Update (`CausalDDx-Ops/CausalDDx_Intro.html`)

Apply **ONE minimal surgical milestone update** strictly obeying all 3 rules of `FEEDBACK/038`:
1. Unified 9 concise canonical method names only (zero internal run IDs).
2. Spotless cleanliness (zero debug logs, zero failures, zero exploratory clutter, preserve all CSS/layout/SVGs/base64 assets).
3. Update `Table 3` & `Table 4` (+ 5-specialty sub-table if updated by Part D) to the locked `TASK-030`/`TASK-031` numbers (`MedGemma` matched `(0.125, 0)` control across BOTH Tables 3 & 4; `Qwen` unified `CausalDDx (0.25, 0.025)` headline), update `#dashboard-updated`, and append **ONE** concise milestone entry to `#changelog-body`.

---

## Completion Gate & Safety Push Deadline

1. Verify every generated CSV/LaTeX value reproduces its sealed source JSON/report to `<= 1e-6` via an automated verification script (`scripts/verify_paper_v3.py`, unit-tested!).
2. Commit and push `CausalDDx` (`outputs/paper_v3/` + verification script) AND `CausalDDx-Ops` (`REPORTS/TASK-031_report.md`, `REPORTS/TASK-031_external_audit_r2_response.md`, `PAPER_WRITING_GUIDELINES_V3.md`, `CausalDDx_Intro.html`, `STATE.json`, `METRICS/leaderboard.csv`) to `origin/main` **BEFORE `2026-12-26 16:15 CST` (`08:15 UTC`)**.
