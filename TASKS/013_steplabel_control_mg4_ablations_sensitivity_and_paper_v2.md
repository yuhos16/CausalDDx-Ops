# TASK-013 · Supervised Step-Label Control, Symmetric `MedGemma-4B` Ablations, Hyperparameter Robustness & Consolidated Camera-Ready Paper Export (v2)

- **Status**: `PENDING` (launch **immediately** after `TASK-012` Part C completes and is pushed; zero GPU idle gap)
- **Priority**: `P0` (Final high-ROI ACL 2027 Oral closure batch before `2026-12-28` Hard Experiment Freeze)
- **Estimated Wall Time**: `~12.4 hours` on 8× RTX 4090 (`3.2h + 5.0h + 3.7h + 0.5h`)
- **Related Feedback**: `FEEDBACK/013_lock_600step_audit_t011_t012_and_dispatch_t013.md`
- **Strict Non-Negotiable Constraints**:
  - **2 RL backbones ONLY** (`Qwen3.5-9B` & `MedGemma-4B`); **NO 3rd backbone**; **NO `SkinGPT-R1`**.
  - **Single primary training seed (`seed=2027`)** and **locked `600`-step budget** (`V4_ORDER` prompt sequence `610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5`, `plan_sha256=4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be`) across all new RL controls/ablations.
  - **Immutable history**: preserve all existing `METRICS/leaderboard.csv` rows byte-identical (append new verified rows only). Never commit weights, checkpoints, raw images, or rendered PDFs/PNGs.
  - **Metric Charter**: strictly obey `CausalDDx/docs/PAPER_WRITING_GUIDELINES.md` Core Principles 1, 2, and 3 (converged canonical literature-backed metrics ONLY; ZERO custom `Joint` and ZERO heuristic luminance-proxy metrics in main paper tables).

---

## Part A · Supervised Step-Label PRM Control (`Step-Label-GRPO`) on Both Backbones (~3.2h)

### Scientific Purpose
Directly answer the #1 ACL Area Chair / Reviewer question:
> *"Since Derm7pt/SkinCon/IU-Xray training splits already provide ground-truth concept annotations (used to train Stage 1 FiLM), why learn a latent counterfactual visual-causal operator (`CVC-PRM` + `r_flip`) instead of simply supervising each `<obs>` step directly with training-split ground-truth finding labels during GRPO?"*

### Exact Protocol (100% Fair, Zero Leakage)
1. Implement a clean, unit-tested `--mode step_label` in `CausalDDx` (no Stage 1 FiLM operator loaded; zero dev/test access):
   - Build a **strictly training-split-only** lookup table of ground-truth binary finding annotations for the exact same training fold used by Stage 1 (`Derm7pt` 341 train images × 7 concepts, `SkinCon` 1,968 train images × 38 seen concepts, `IU-Xray` 841 explicit training finding annotations — verify exact SHA-256 against the locked training split before launch!).
   - For each parsed `<obs concept="c" status="s">` in a training rollout on training image $x$:
     - Normalize `c` with `canonical(c)` and apply the exact same intra-trace duplicate suppression (`duplicate_penalty = -0.5` on repeated mentions of the same concept).
     - If `(dataset, image_id, canonical(c))` exists in the training-split finding ground-truth table with label $y^* \in \{+1, -1\}$: assign step score $+1.0$ if $\text{sign}(s) = y^*$, else $-1.0$ (matching the exact $[-1, +1]$ range of `tanh`-bounded `CVC-PRM`).
     - If the concept is unlabeled on that training image (e.g., Derm1M / unannotated diagnosis prompts / free concepts outside the training annotation table): assign step score $0.0$ (neutral — explicitly illustrating where label-lookup PRMs go blind without a learned visual counterfactual verifier!).
   - Keep **every other RL hyperparameter and component byte-identical to locked 600-step `CausalDDx`**:
     - Same locked SFT initializations (`q9_sft_acl_v1/step_0002643`, `mg4_sft_acl_v2/step_0002643`),
     - Same `seed=2027`, `steps=600`, `V4_ORDER` prompt sequence, `global_prompt_batch=32`, `group=8`, `lr=5e-6`, `kl_beta=0.02`,
     - Same `step_beta=0.25`, `process_damping=0.25`, `center_steps=False`, `fn_cost=0.5`, `clinical_risk=True`,
     - Same `faithfulness_gate=True` (attenuating outcome advantage when any annotated claim in the trace is contradicted: step score $< 0$),
     - `flip_reward=False` (`r_flip = 0`, because a static label table cannot perform counterfactual visual edits).
2. Train and verify both matched 600-step controls:
   - **`q9_steplabel_acl_v4`** (`Qwen3.5-9B`, ~1.35h train + ~0.20h eval)
   - **`mg4_steplabel_acl_v4`** (`MedGemma-4B`, ~1.25h train + ~0.20h eval)
3. Evaluate both on:
   - Full 7-benchmark clinical evaluation suite (`raw` + `structured` + `structured-closed-retry`, 39,151 questions / 78,302 responses per backbone, append verified rows to `METRICS/leaderboard.csv`),
   - **Full `TASK-012` Part A Mechanistic Faithfulness & Factuality Suite** (~0.20h):
     - Pure-text `Lanham` CoT Polarity-Inversion Flip Rate (all 395 `Derm7pt` cases),
     - Visual `ERASER` Comprehensiveness (`ΔP_cited − ΔP_placebo`, using locked Stage 1 FiLM as external post-hoc auditor),
     - Fair phrasing-tolerant `FActScore` Atomic Claim Precision (`All / Present / Absent / Pos. Hallucination Rate`).
4. Write paired comparison tables (with 10,000-draw 95% CIs vs. locked `CausalDDx` and `Outcome-GRPO`) and SHA-256 receipts to `REPORTS/TASK-013_steplabel_control.md`.

---

## Part B · Complete Cross-Architecture Symmetric `MedGemma-4B` Ablations (~5.0h)

### Scientific Purpose
Table 3 currently reports isolated component ablations (`w/o Causal Flip`, `w/o Faithfulness Gating & Flip`, `w/o Clinical Risk Penalty`) only on `Qwen3.5-9B`. Running the exact 3 matched ablations on `MedGemma-4B` makes **Table 3 100% row-for-row symmetric across both model families**, proving every component of `CausalDDx` generalizes across architectures.

### Exact Runs (Locked 600-Step `mg4_cvc_acl_v4` Protocol, `seed=2027`)
Hold `mg4_sft_acl_v2/step_0002643`, `mg4_film_acl_v2`, `outputs/v4/calibration/mg4.json`, `V4_ORDER`, `step_beta=0.25`, `lambda_flip=0.25`, `fn_cost=0.5`, `steps=600`, `seed=2027` byte-identical to `mg4_cvc_acl_v4`, ablating one switch at a time:
1. **`mg4_cvc_noflip_acl_v4`** (`--mode cvc_no_flip`: disable `r_flip`, keep Faithfulness Gating + Clinical Risk + CVC-PRM; ~1.65h train+eval)
2. **`mg4_cvc_nogate_acl_v4`** (`--mode cvc_no_gate_flip`: disable Faithfulness Gating & `r_flip`, keep Clinical Risk + CVC-PRM; ~1.65h train+eval)
3. **`mg4_cvc_norisk_acl_v4`** (`--mode cvc_no_risk`: disable Clinical Risk malignant FN penalty, keep Faithfulness Gating + `r_flip` + CVC-PRM; ~1.65h train+eval)

### Evaluation & Reporting
- Run the full 7-benchmark clinical evaluation suite + CPU fair phrasing-tolerant `FActScore` Atomic Claim Precision replay on all 3 runs.
- Append verified clinical rows to `METRICS/leaderboard.csv`.
- Report full paired 10,000-draw CIs (`mg4_cvc_acl_v4` vs each ablation, plus `mg4_cvc_noflip_acl_v4` minus `mg4_cvc_nogate_acl_v4` to isolate Faithfulness Gating) in `REPORTS/TASK-013_mg4_ablations.md`.

---

## Part C · Hyperparameter Robustness Sweep on `Qwen3.5-9B` (~3.7h)

### Scientific Purpose
Prove that locked `CausalDDx` (`β = 0.25, λ_flip = 0.25`) sits in a smooth, robust operating basin rather than a brittle hyper-tuned spike. Combined with existing locked runs (`Outcome-GRPO` at `β = 0`, `q9_cvc_noflip_acl_v4` at `λ_flip = 0`, and locked `q9_cvc_acl_v4` at `β = 0.25, λ_flip = 0.25`), adding just **2 runs** completes full 3-point sensitivity curves for **both** core RL weighting hyperparameters (`β ∈ {0, 0.25, 0.50}` and `λ_flip ∈ {0, 0.25, 0.50}`)!

### Exact Runs (Locked 600-Step `q9_cvc_acl_v4` Protocol, `seed=2027`)
Hold everything byte-identical to `q9_cvc_acl_v4` except one scalar weight per run:
1. **`q9_cvc_beta050_acl_v4`**: `--mode cvc --step-beta 0.50 --lambda-flip 0.25` (~1.85h train+eval)
2. **`q9_cvc_flip050_acl_v4`**: `--mode cvc --step-beta 0.25 --lambda-flip 0.50` (~1.85h train+eval)

### Evaluation & Reporting
- Run full 7-benchmark clinical evaluation + CPU fair `FActScore` Atomic Claim Precision + Pure-text `Lanham` CoT Flip Rate (~5 min) on both runs.
- Append verified clinical rows to `METRICS/leaderboard.csv`.
- Report the complete 3-point sensitivity tables (`β ∈ {0, 0.25, 0.50}` and `λ_flip ∈ {0, 0.25, 0.50}`) with paired 95% CIs vs locked `q9_cvc_acl_v4` in `REPORTS/TASK-013_hyperparam_sensitivity.md`.
- **Policy Lock**: Do **NOT** switch the locked main method based on test scores of sensitivity points; `β = 0.25, λ_flip = 0.25` remains locked from training/dev selection, and Part C is strictly reported as a robustness analysis (Appendix Table A2).

---

## Part D · Final Consolidated Camera-Ready Paper Package (`outputs/paper/` v2, ~0.5h)

Once Parts A, B, and C (plus all of `TASK-012`) are verified, rebuild the **complete local camera-ready publication bundle** under `/225045038/CausalDDx/outputs/paper/` (and write a verified manifest + leak-audit receipt to `REPORTS/TASK-013_camera_ready_v2_manifest.md`), strictly enforcing **`CausalDDx/docs/PAPER_WRITING_GUIDELINES.md` (Core Principles 1, 2, and 3)**:

### Mandatory Main Paper Tables (`.tex` + `.json` source bundles, Converged Canonical Metrics ONLY)
1. **Table 1 — Main Clinical Benchmark Comparison (Both Backbones, 100% Symmetric)**:
   - Generalist External Medical VLM Reference Block: `DermLIP`, `HuatuoGPT-Vision-7B`, `Lingshu-7B`, `Hulu-Med-7B`, `LLaVA-Med-v1.5-Mistral-7B` (whichever verified in `TASK-012` C1).
   - `Qwen3.5-9B` & `MedGemma-4B` symmetric blocks: `Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `VALOR`, `VGRefine`, `VCD`, `Step-Label-GRPO`, **`CausalDDx` (locked 600 steps)**, **`CausalDDx + CVC-TTS`**.
   - **Columns (strictly converged)**: `Derm7pt (BAcc / Mel. Sens.)`, `Checklist (Pos F1 / Spec.)`, `SkinCon (Pos F1 / Unseen F1 / Spec.)`, `DDI (BAcc / V–VI Sens.)`, `Fitz17k (BAcc)`, `MedThinkVQA (Acc)`, `IU-Xray (Pos F1 / Spec.)`. **NO custom `Joint` column!**
2. **Table 2 — Mechanistic Verification & End-to-End Faithfulness (3 Clean Sub-Panels)**:
   - **2a (Prop. 1 Step Verifier)**: `ROC-AUC` (`Present / Absent / Signed`) across `Derm7pt`, `SkinCon All`, `SkinCon Unseen`, `IU-Xray` (`CVC-PRM` vs `Occlusion V-PMI` vs `DermLIP`).
   - **2b (Stage 1 Operator Audit)**: `Spatial-Gated FiLM` vs matched-norm `Global Linear Steering (ActAdd/RepE)` (`Efficacy / Probe Flip`, `Locality / Peer Preservation`, `Selective Flip`, `Decoder Specificity Margin`, `VGMED Gate Mass`).
   - **2c (End-to-End Faithfulness & Factuality)**: `FActScore Atomic Claim Precision (All / Present / Pos. Hallucination)`, `Lanham Counterfactual CoT Flip Rate`, and `ERASER Visual Comprehensiveness ΔP` across `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `VALOR` (FActScore), `Step-Label-GRPO`, and **`CausalDDx`** (both backbones).
3. **Table 3 — 100% Cross-Architecture Symmetric Component Ablations (Both Backbones)**:
   - `CausalDDx` (Full) vs `w/o Causal Flip`, `w/o Faithfulness Gating & Flip`, `w/o Clinical Risk Penalty`, `w/o CVC-PRM (Outcome-GRPO)` on **both** `Qwen3.5-9B` and `MedGemma-4B` (canonical metrics + `FActScore` Claim Precision).

### Mandatory Appendix Tables & Publication Vector Figures (`.pdf` + `.png` locally in `outputs/paper/`, NEVER committed to git)
- **Table A1**: Cross-Modality Non-Dermatology OOD Medical VQA (`TASK-012` Part C3).
- **Table A2**: Hyperparameter Robustness (`β ∈ {0, 0.25, 0.50}`, `λ_flip ∈ {0, 0.25, 0.50}`, `TASK-013` Part C).
- **Table A3**: Shared-Opportunity Claim Precision & Paired Bootstrap 95% CIs (`TASK-012_shared_claims.md` + `TASK-005`/`TASK-010`/`TASK-013`).
- **Fig 1**: Real Clinical Case Study (`ASSETS/fig1_real_case/case_summary.json` + verified `FActScore`/Lanham/ERASER attribution).
- **Fig 2**: Proposition 1 Empirical Proof (`Occlusion V-PMI` pertinent-negative collapse vs `CVC-PRM` signed separation).
- **Fig 3**: `CVC-TTS` (`N=1..16`, `T=0.8`) Test-Time Verification Scaling vs `Outcome Maj@N` (do NOT plot failed CoT-free prior `Hypothesis-TTS` in main Fig 3).
- **Fig 4**: Qualitative Stage 1 Spatial-Gated FiLM Heatmaps on `VGMED` & `Derm7pt` (qualitative visual examples only; **NO heuristic luminance proxy numbers**).
- **Fig A1**: RL Training-Horizon & Over-Optimization Scaling (`600 → 1200 → 1800` steps: Clinical BAcc/Sens + CoT Flip Faithfulness decay!).

### Automated Zero-Leak & Charter Gate (MUST PASS 100%)
Run an automated grep/audit script over every `.tex`, `.json`, `.csv`, and figure metadata file inside `outputs/paper/` confirming:
- **0 matches** for forbidden internal labels (`v1`–`v6`, `acl_v`, `TASK-0`, `pilot_`, `stratified_v2`, `q9_cvc`, `mg4_cvc`, `SkinGPT`),
- **0 occurrences** of custom `Joint` or heuristic `luminance proxy` in main Tables 1–3,
- Every number in every `.tex` table matches its verified source SHA-256 receipt to 2 decimal places (`max abs diff = 0.00`).

---

## Post-Completion Behavior
Once Parts A, B, C, and D finish and `STATE.json`, `REPORTS/TASK-013_report.md`, `REPORTS/TASK-013_steplabel_control.md`, `REPORTS/TASK-013_mg4_ablations.md`, `REPORTS/TASK-013_hyperparam_sensitivity.md`, `REPORTS/TASK-013_camera_ready_v2_manifest.md`, and `METRICS/leaderboard.csv` are pushed:
- Release all 8 GPUs cleanly and enter `AGENT_SYSTEM_PROMPT.md` Rule 6 lightweight 10–15 min polling (zero idle GPU waste, ready for any final Controller polish before the `2026-12-28` freeze).
