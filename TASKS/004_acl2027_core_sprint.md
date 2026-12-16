# TASK-004: ACL 2027 Oral Core Sprint (4 High-ROI Experiments · Freeze by 2026-12-28)

- **Task ID**: `TASK-004`
- **Target**: **ACL 2027 Oral** (ARR deadline `2027-01-04 AoE`; hard experiment freeze `2026-12-28`)
- **Supersedes**: Redundant filtered/sensitivity reruns from `TASK-002` and `VGMED` coordinate-tuning subtasks.
- **Feedback Reference**: Read `FEEDBACK/001_acl2027_pivot_and_stage1_fix.md` first.

## Core Experiment 1 (12.16–12.18): Fix Stage 1 `LatentCounterfactualOperator` + `Derm7pt` Zero-Shot
1. Run zero-shot evaluation of all 5 local models on the newly unlocked **`Derm7pt` official 395 test cases** (`BAcc`, `Mal. Sens.`, `Neg. Spec.`, `Pos F1`) and append to `METRICS/leaderboard.csv`.
2. Implement the Stage 1 fixes specified in `FEEDBACK/001_acl2027_pivot_and_stage1_fix.md` (lightweight FiLM operator, detached BCE/Softplus, non-zero init + delayed light sparsity, frozen-LLM log-odds flip + batch opposite-polarity prototype pull).
3. Train on `corpus_derm7pt_v1` for `Qwen3.5-9B` and pass the independent frozen linear probe gate on `SkinCon` (38 seen + 10 unseen) and `Derm7pt` (7 criteria):
   - **Seen Target Flip > 80%**
   - **Co-occurring Preservation > 92%**
   - Positive unseen-concept flip transfer & clear margin over same-direction random-concept control.
4. Push `REPORTS/TASK-004_exp1_stage1_fix.md` immediately upon passing (or if blocked after 2 iterations, push diagnostics for fast Controller feedback).

## Core Experiment 2 (12.19–12.23): Format-Fixed Unified Corpus + `Qwen3.5-9B` 4-Arm Control & `CVC-GRPO`
1. Upgrade `corpus_derm7pt_v1` with diverse `<answer>` formats (disease name, `benign/malignant`, `A–E` MCQ, `present/absent`) while preserving strict zero leakage (`unparsed < 1%` on all structured benchmarks).
2. Train & evaluate matched arms on `Qwen3.5-9B` across **5 core benchmarks** (`Derm7pt 395`, `SkinCon 646`, `DDI 656 + V-VI`, `Fitzpatrick17k 3K`, `MedThinkVQA 720`, `IU-Xray 607`):
   - `SFT-Only`
   - `Outcome-GRPO`
   - `Occlusion-VPMI-GRPO`
   - **`CausalDDx (CVC-GRPO)`** (using verified Stage 1 frozen `pi_ref + I_phi`, decoupled step credit, Faithfulness Gating, causal flip `r_flip`, clinical malignant FN penalty + ontology reward) — tune `beta`, `tau_T`, `lambda_flip`, `kappa` to maximize standard metrics!
3. Add 2 external 2026 baselines (`VGRefine` training-free + `VALOR`-style frozen `DermLIP` reward GRPO) and 2 surgical ablations (`w/o Faithfulness Gating & r_flip`, `w/o Clinical Risk Penalty`).

## Core Experiment 3 (12.24–12.26): `CVC-TTS` Scaling Curve (Fig. 2) + `MedGemma-4B` Cross-Backbone (Table 2)
1. Run `N ∈ {1, 2, 4, 8, 16}` Test-Time Scaling on `MedThinkVQA` and `Derm7pt` comparing `Outcome-GRPO + Maj@N` vs. `CausalDDx + CVC-TTS@N`.
2. Repeat `Stage 1 (Fixed) -> SFT-Only / Outcome-GRPO / CausalDDx (CVC-GRPO + CVC-TTS)` on **`MedGemma-4B`** to prove cross-family generality.

## Core Experiment 4 (12.27–12.28): Qualitative Counterfactual Flip Cases (Fig. 4) & Hard Freeze
1. Export publication-ready qualitative cases (1 `Derm7pt` melanoma vs. nevus + 1 `MedThinkVQA`/`IU-Xray`) showing Presence/Absence grounding maps and counterfactual diagnosis flips.
2. Freeze final tables & plots in `REPORTS/TASK-004_final_tables.md` and `METRICS/leaderboard.csv`.
