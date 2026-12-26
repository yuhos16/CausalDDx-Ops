# TASK-032: Wave 1 — 3-Modality Counterfactual Proof (`IU-Xray` CXR + `RFMiD` Ophthalmology), Expanded Multi-Specialty Evaluation (`VQA-RAD`, `SLAKE`, `MedXpertQA-MM`), & Cross-Backbone Unified Qwen 2×2 Factorial

- **Task ID**: `TASK-032`
- **Priority**: **P0 — Execute Immediately After `TASK-031` Safety Freeze (`~18.0h` total on 7×48GB RTX 4090 in fresh 72h session)**
- **Depends On**: `TASK-030` (`COMPLETED`), `TASK-031` (`COMPLETED`), and `FEEDBACK/041`
- **Hard Constraints**:
  - **ZERO paid API calls** (`TASK-018` CLOSED), **ZERO `OmniMedVQA`**, **ZERO test leakage**.
  - Exact same frozen `56,351`-row RL corpus, `19,200` ordered prompts (`610727f0...`), `600` updates, `seed = 2027`, `lr = 5e-6`, `kl = 0.02`, `λ_flip = 0`, On-Policy First-DDx-Span + Live Intact-NLL Anchor (`α_keep = 0.50`, `cap = 2.0`, `margin = 0.30`, `beta = 0.25`, `contrast_cap = 1.0`, `0` Derm1M CF pairs).
  - Strict `FEEDBACK/038` canonical naming + complete Adapter SHA-256 provenance on every row.

---

## Part 1 · Modality ② — Thoracic Radiology (`IU-Xray` CXR) Main Counterfactual Visual Flip (`~1.2h`, Zero Training!)

- **Core Conclusion Validated**: Proves our mask-free spatial-gated FiLM counterfactual operator & causal binding induce genuine visual counterfactual flipping on **Chest X-Rays**, NOT just dermatology!
- **Cohort**: All sealed `IU-Xray` held-out test studies (`N = 338` studies, `607` explicitly labeled findings: `51` present, `556` absent), using ALREADY-FROZEN Stage-1 `IU-Xray` FiLM counterfactual editors.
- **Policy Roster** (both `MedGemma-4B` & `Qwen3.5-9B`): `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only` (matched `0.125` on MedGemma + `ont_v2` `0.250` on both), `CausalDDx-CFBind-only`, `CausalDDx` (`0.125, 0.025` on MedGemma; `0.250, 0.025` on Qwen; plus Part 4 new Qwen cells appended automatically).
- **Measurements** (paired `cited` vs `placebo` latent FiLM edit on same study, 10,000 study-clustered paired bootstrap draws at `seed = 2027`):
  1. **`IU-Xray Visual ΔP` (pp)**: `100 × [P(gold_answer | placebo) − P(gold_answer | cited)]` on direct binary clinical finding queries (`cardiomegaly`, `pleural effusion`, `opacity`, `atelectasis`, `pneumothorax`, `edema`, `consolidation`, etc.), stratified by **Overall**, **Absent Injection**, and **Present Erasure**.
  2. **`IU-Xray Autonomous Visual Flip` (greedy `temp=0`, `0` retries, invalid retained in denominator)**: `Cited Flip %`, `Placebo Flip %`, and **`Selective Auto-Flip = Cited − Placebo (pp, 95% CI)`** on both `all_eligible` and `original_correct`, stratified by **Absent Injection** vs **Present Erasure**.

---

## Part 2 · Expanded Multi-Specialty & CT/MRI Main Evaluation (`VQA-RAD`, `SLAKE`, `MedXpertQA-MM`, `~2.5h` — Zero Training, Zero `OmniMedVQA`!)

- **Core Conclusion Validated**: Extends our main cross-specialty clinical evaluation from 5 specialties to **CT/MRI Cross-Organ Radiology (`VQA-RAD`, `SLAKE`)** and **17-Specialty Multimodal Medical Board Reasoning (`MedXpertQA-MM`)**, using the ALREADY-DOWNLOADED, SHA-256-verified datasets in `data/medical_vqa/` (`INVENTORY/DATASETS.md`)!
- **Cohorts (Evaluation-Only, Zero Fitting)**:
  1. **`VQA-RAD`** (`451` held-out CT/MRI/X-ray QA on `203` images: Closed Yes/No `Acc`, `BAcc`, `Pos. F1`, **`Neg. Spec.`**, plus **`C1` Adversarial Leading Negative Specificity** on all closed No/absent queries!).
  2. **`SLAKE` (English)** (`1,061` held-out CT/MRI/X-ray QA on `96` images: Closed Yes/No `Acc`, `BAcc`, `Pos. F1`, **`Neg. Spec.`**, Open Token F1, plus **`C1` Adversarial Leading Negative Specificity** on closed No/absent queries!).
  3. **`MedXpertQA-MM`** (`2,000` held-out multi-specialty multimodal medical board-exam MCQs across `2,812` images: Overall `Acc` & `BAcc` + Reasoning vs Understanding split!).
- **Policy Roster** (both `MedGemma-4B` & `Qwen3.5-9B`): `Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only`, `CausalDDx` (unified `λ_cf = 0.025`; plus Part 4 Qwen unified model appended), plus external medical MLLMs (`HuatuoGPT-Vision-7B`, `Lingshu-7B`). Paired 10,000 image-clustered bootstrap 95% CIs (`seed = 2027`), invalid first answers counted as errors.

---

## Part 3 · Modality ③ — Ophthalmology (`RFMiD` Retinal Fundus) Stage-1 Mask-Free FiLM Operator, Proposition 1 Breakdown, & Zero-Shot Counterfactual Visual Flip (`~4.0h`!)

- **Core Conclusion Validated**: Proves that **Proposition 1 (Occlusion V-PMI collapse on pertinent negatives)** and our **annotation-free, mask-free Spatial-Gated FiLM Counterfactual Operator** generalize cleanly to a **3rd completely distinct medical imaging modality (Retinal Fundus Photography)**!
- **Strict Leakage-Free Staging (`RFMiD-Train` ONLY)**:
  - Download official `1,920` `RFMiD` training fundus PNGs from pinned public `ctmedtech/RFMID` revision `16ee0cf528e9cb6ec38a6d7b1f3e4580172bc1da` (matching `RFMiD_Training_Labels.csv` SHA-256 `03f3d0af...`).
  - Run mandatory **Train-vs-Test Leakage Guard** against sealed `640` `RFMiD-Test` images (file byte SHA-256, decoded RGB SHA-256, and pHash Hamming `<= 8` screen; quarantine any near-duplicate from training BEFORE any fitting!).
  - Select strictly by training prevalence (`>= 30` positives in `RFMiD-Train`): the **14 major clinical retinal findings** (`DR`, `MH`, `ODC`, `TSLN`, `DN`, `MYA`, `ARMD`, `BRVO`, `ODP`, `ODE`, `LS`, `RS`, `CSR`, `CRS`). Zero test labels touched!
- **Stage-1 FiLM Editor Fitting (`~2.0h` across BOTH frozen backbones `MedGemma-4B` & `Qwen3.5-9B`)**:
  - Extract projected visual token caches on `RFMiD-Train` (internal 85/15 train/dev split) and fit lightweight frozen **Spatial-Gated FiLM Counterfactual Editors** (identical Stage-1 architecture — ZERO pixel diffusion, ZERO localization masks!).
- **Sealed `RFMiD-Test` (`640` fundus images) Verification (`~1.5h`)**:
  1. **Proposition 1 in Ophthalmology**: Occlusion `V-PMI` vs FiLM directional logit flip (`Δℓ`) on truthful absent (`negative`) vs present (`positive`) retinal findings across all `640 × 14 = 8,960` test queries (per-polarity AUROC, truthful-negative positive-reward rate, negative-penalty rate!).
  2. **Zero-Shot Ophthalmology Counterfactual Visual Flip**: Finding-level (`14` retinal findings) AND Screening-level (`Disease_Risk`: Normal ↔ Abnormal) paired `cited` vs `placebo` `Visual ΔP` & greedy `Selective Auto-Flip (pp, 95% CI)` across `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only`, and `CausalDDx` on BOTH backbones!

---

## Part 4 · Cross-Backbone Unified Recipe on `Qwen3.5-9B` — Zero-Confound 2×2 Factorial Matching `MedGemma-4B` (`~10.3h`)

- **Core Conclusion Validated**: On `MedGemma-4B`, the exact recipe **`(λ_proc = 0.125, unmapped = 1.0, warmup = 150, λ_cf = 0.025)`** unlocked statistically significant **positive 2×2 DiD clinical synergy (`+7.26 pp [+0.46, +14.56]` Derm7pt BAcc)**, **`+19.70 pp` Held-Out First-Mention ΔP**, and **`+15.44 pp` Full Autonomous Visual Flip**. Running the 3 missing Qwen cells completes an **exact, zero-confound 2×2 factorial with 100% IDENTICAL HYPERPARAMETERS ACROSS BOTH BACKBONES** (`Outcome-GRPO`, `CausalDDx-GRPO-only`, `CausalDDx-CFBind-only`, `CausalDDx`)!

| Order | Run ID | Backbone | `λ_proc` | `unmapped` | Warmup | Active `λ_cf` | Diagnosis Span | Est. Time |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | :--- | ---: |
| 1 | **`q9_grpo_only_p125_u100`** | `Qwen3.5-9B` | **`0.125`** | **`1.0`** | `150` | **`0.000`** | None | `~3.2h` |
| 2 | **`q9_ddx_cfbind_only_g025`** | `Qwen3.5-9B` | **`0.000`** | **`1.0`** | `150` (`1–150`) | **`0.025`** (`151–600`) | On-Policy First-DDx-Span | `~3.2h` |
| 3 | **`q9_ddx_anchor_p125_g025`** | `Qwen3.5-9B` | **`0.125`** | **`1.0`** | `150` (`1–150`) | **`0.025`** (`151–600`) | On-Policy First-DDx-Span | `~3.3h` |

- **Complete Evaluation**: Full 7-panel clinical + exact 4-cell zero-confound Qwen 2×2 paired **DiD Synergy** (`10,000` shared draws) + Held-Out `N=395` `C-1` Position Sensitivity & `C-2` Auto-Visual Flip + Reciprocal `Visual ΔP` + `CoT Flip` + `FActScore` + `C1/C2` + `IU-Xray` Flip (Part 1) + `RFMiD` Flip (Part 3) + ALL Cross-Specialty panels (`RFMiD`, `BUSI`, `PathVQA`, `VQA-RAD`, `SLAKE`, `MedXpertQA-MM`).

---

## Deliverables

1. **`REPORTS/TASK-032_report.md`** & **`REPORTS/TASK-032_details.md`** covering all 4 parts with complete Adapter SHA-256 provenance.
2. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, apply ONE clean milestone update to `CausalDDx_Intro.html` (strictly per `FEEDBACK/038`), and immediately proceed to `TASK-033`.
