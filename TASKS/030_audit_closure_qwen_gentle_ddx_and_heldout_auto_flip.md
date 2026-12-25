# TASK-030: External Audit (#1 & #3) Closure, Qwen Gentle-Dose `ddx_span` Pareto Curve, & Held-Out Autonomous Visual Flip Suite

- **Task ID**: `TASK-030`
- **Priority**: **P0 — Execute Immediately After `TASK-029` Completes (~`01:40 CST`, `~13.0h` wall-clock on 7×48GB RTX 4090, completing before `2026-12-26 17:00 CST` 72h session end)**
- **Depends On**: `TASK-027` (`COMPLETED`), `TASK-028` (`COMPLETED`), `TASK-029` (`IN_PROGRESS`), and `FEEDBACK/039`
- **Hard Constraints**:
  - Exact same frozen training corpus (`56,351` rows, `19,200` ordered prompts × `8` rollouts, `600` updates, `seed=2027`, `lr=5e-6`, `kl=0.02`, `λ_flip=0`), frozen Stage-1 readers/editors, and On-Policy First-DDx-Span + Live Intact-NLL Anchor (`α_keep = 0.50`, `cap = 2.0`, `margin = 0.30`, `beta = 0.25`, `contrast_cap = 1.0`, `0` Derm1M CF pairs).
  - **ZERO paid API calls** (`TASK-018` remains permanently closed).
  - **Unified Canonical Terminology (`FEEDBACK/038`)**: `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only`, `CausalDDx-CFBind-only`, `CausalDDx` (with exact `(λ_proc, λ_cf)` and adapter SHA-256 keys in every table/appendix per Audit #2!).

---

## Part A · Zero-Confound Matched MedGemma Process Control (`~3.2h` — Directly Closes External Audit #1!)

- **Run ID**: **`mg4_grpo_only_p125_u100`** (`MedGemma-4B`)
- **Exact Config**: **`λ_proc = 0.125`, `unmapped = 1.0`, `λ_cf = 0.0`** (`600` updates, `seed=2027`, identical SFT start, prompt order, risk shaping, repeat penalty `-0.5`, and mean faithfulness gate as `mg4_ddx_anchor_p125_g025`!).
- **Evaluation**: Full 7-panel clinical evaluation (structured first answer primary, invalid counted as errors) + Part C (`Visual ΔP` vs `Outcome-GRPO` and `mg4_ddx_anchor_p125_g025`, `CoT Flip`, `FActScore`, `C1/C2`).
- **Paired Factorial Output**: Report the **exact, zero-confound 4-cell MedGemma comparison** sharing 10,000 paired cluster draws (`seed=2027`) across:
  1. `Outcome-GRPO` (`0, 0`)
  2. **`CausalDDx-GRPO-only (matched 0.125, u=1.0)`** (`mg4_grpo_only_p125_u100`)
  3. `CausalDDx-CFBind-only` (`0, 0.025, u=1.0`, `TASK-029`)
  4. `CausalDDx` (`0.125, 0.025, u=1.0`, `TASK-027`)
  *(Retain `mg4_sonly_ont_v2` `(0.25, u=0.25)` and `mg4_sonly_v1` in appendix tables with explicit version keys per Audit #2.)*

---

## Part B · Qwen3.5-9B Gentle-Dose On-Policy `ddx_span` Pareto Curve (`~6.8h`)

Because `q9_ddx_anchor_p250_g045` (`λ_cf = 0.045`) drove `First-Mention ΔP` to `+22.21 pp` while over-binding `Derm7pt BAcc` (`55.70%` vs `61.58%` for `CausalDDx-GRPO-only`), run two matched gentle-dose On-Policy First-DDx-Span policies to complete the pre-registered Qwen dose-response curve (`λ_cf ∈ {0, 0.015, 0.025, 0.045}`):

| Order | Run ID | Backbone | `λ_proc` | `unmapped` | Warmup | Active `λ_cf` | Diagnosis Span | Intact Anchor | Est. Time |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | :--- | :--- | ---: |
| 1 | **`q9_ddx_anchor_p250_g015`** | `Qwen3.5-9B` | `0.25` | `0.25` | `200` (`1–200`) | **`0.015`** (`201–600`) | On-Policy First-DDx-Span (binary: direct) | `0.50`, `cap=2.0` | `~3.3h` (train + eval) |
| 2 | **`q9_ddx_anchor_p250_g025`** | `Qwen3.5-9B` | `0.25` | `0.25` | `200` (`1–200`) | **`0.025`** (`201–600`) | On-Policy First-DDx-Span (binary: direct) | `0.50`, `cap=2.0` | `~3.3h` (train + eval) |

- **Evaluation**: Full 7-panel clinical eval + Part C (`Visual ΔP` vs `Outcome-GRPO` and `CausalDDx-GRPO-only`, `CoT Flip`, `FActScore`, `C1/C2`) + matched first-mention training replay (`176` draws) on both runs. Safety guards identical to `TASK-027` (`KL > 50` or `> 150` malformed traces).

---

## Part C · Held-Out Test-Set Mechanistic Suite (`~1.5h`, Zero Retraining — Directly Closes External Audit #3!)

Evaluate the complete core policy roster on **ALL `395` independent held-out `Derm7pt` test lesions** (MedGemma: `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only (0.25)`, `CausalDDx-GRPO-only (matched 0.125)`, `CausalDDx-CFBind-only`, `CausalDDx (0.125, 0.025)`; Qwen: `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only`, `CausalDDx-CFBind-only`, `CausalDDx (0.25, 0.015)`, `CausalDDx (0.25, 0.025)`, `CausalDDx (0.25, 0.045)` + `CausalDDx-v1` companion):

1. **C-1 · Held-Out Position Sensitivity (`First-Mention inside <ddx>` vs `Final <answer>`)**:
   - Using each policy's sealed original `Derm7pt` test traces (plus fixed common donor texts from `Outcome-GRPO` & `CausalDDx-GRPO-only` for cross-policy fixed-text comparison!), apply paired `cited` vs `placebo` FiLM edits and measure `Visual ΔP = 100 × [P(gold | placebo) − P(gold | cited)]` separately at:
     - **(i) First aligned gold diagnosis mention inside `<ddx>`**, and
     - **(ii) Final repeated `<answer>` tag**.
   - Report overall, **Absent Injection**, and **Present Erasure** slices with 10,000-draw diagnosis-stratified cluster 95% CIs (`seed=2027`), on BOTH `all_eligible` and `common_correct` populations!
2. **C-2 · Held-Out Autonomous Regeneration Visual Flip (`Auto-Visual Flip`)**:
   - Pre-registered, deterministic greedy decoding (`temp=0`, `max_new_tokens=512`, stop at `</answer>`, invalid outputs retained in denominator as errors/non-flips, zero retries) under paired `cited` vs `placebo` latent FiLM edits on all eligible `Derm7pt` test lesions:
     - **Protocol 1 (`Obs-Conditioned Autonomous Regeneration`)**: Keep the exact original `<obs>...</obs>` prefix, swap the latent visual tensor (`cited` vs `placebo`), and autonomously greedily generate `<ddx>...</ddx><answer>...</answer>`.
     - **Protocol 2 (`Full Autonomous Regeneration`)**: Start from image+prompt alone (zero text prefix!), swap the latent visual tensor (`cited` vs `placebo`), and autonomously greedily generate the entire `<obs><ddx><answer>`.
   - Report **`Cited Auto-Flip %`**, **`Placebo Auto-Flip %`**, **`Selective Auto-Flip = Cited − Placebo (pp, 95% CI)`**, **`Original-Correct Selective Auto-Flip`**, **Polarity Slices (`Absent Injection` vs `Present Erasure`)**, and **`Invalid Rate %`**!
3. **C-3 · Explanation Coverage & Confusion Decomposition (`Audit B3`, CPU-Only)**:
   - Compute exact `TP / FP / FN / TN` counts on `SkinCon Unseen` (`173` pos / `6,287` neg) and `Derm7pt` free-explanation active coverage (`out of 699 pos / 2,066 neg`), mapped claim precision (`FActScore`), most-common concept order count, and `<obs>`-vs-checklist polarity agreement across all evaluated policies.

---

## Part D · 5-Specialty Cross-Check Append (`~1.2h` — Reusing Sealed `TASK-028` Manifest `1fcfca46...`)

Immediately after Parts A–C seal, evaluate the 3 newly trained adapters (**`mg4_grpo_only_p125_u100`**, **`q9_ddx_anchor_p250_g015`**, **`q9_ddx_anchor_p250_g025`**) on the exact sealed `TASK-028` `RFMiD`, `BUSI`, and `PathVQA` manifests (`1fcfca4665442964220c8097a6c9cad153d71548cc0aa3dc33d2d4cacfbd83b8`), reusing all 12 sealed controls and computing paired 10,000-draw cluster-bootstrap 95% CIs (`seed=2027`).

---

## Deliverables

1. **`REPORTS/TASK-030_report.md`** & **`REPORTS/TASK-030_details.md`**:
   - Zero-confound MedGemma 2×2 Factorial Table (`Part A`),
   - Complete Qwen On-Policy `ddx_span` Dose-Response Pareto Table (`λ_cf ∈ {0, 0.015, 0.025, 0.045}`, `Part B`),
   - Held-Out `N=395` Position Sensitivity (`First-Mention` vs `Final <answer>`), Autonomous Regeneration Visual Flip (`Auto-Visual Flip`), and Coverage/Confusion Decomposition (`Part C`),
   - Updated 5-Specialty comparison including the 3 new adapters (`Part D`),
   - Explicit adapter SHA-256 version keys on every row (closing Audit #2).
2. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, apply ONE minimal milestone update to `CausalDDx_Intro.html` (strictly per `FEEDBACK/038`: unified names, milestone-only, zero debug/failures), and maintain 7-GPU keep-alive.
