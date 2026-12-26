# TASK-034: Wave 3 — ACL Oral Soundness 5/5 (3-Seed Reproducibility, Surgical Causal Ablations on Anchor & Supervision Position, & Final Immutable `outputs/paper_v4/` Camera-Ready Freeze)

- **Task ID**: `TASK-034`
- **Priority**: **P0 — Execute Immediately After `TASK-033` Completes (`~20.5h` total on 7×48GB RTX 4090, Completing Well Before the 70h Guard & `2026-12-28` Hard Freeze!)**
- **Depends On**: `TASK-032` (`COMPLETED`), `TASK-033` (`COMPLETED`), and `FEEDBACK/041`
- **Hard Constraints**:
  - **ZERO paid API calls** (`TASK-018` CLOSED), **ZERO `OmniMedVQA`**, **ZERO test leakage**.
  - Preserve `outputs/paper/` (v2) and `outputs/paper_v3/` completely untouched! Freeze final camera-ready pack in **`outputs/paper_v4/`**.
  - Strict `FEEDBACK/038` canonical naming + complete Adapter SHA-256 provenance on every row.

---

## Part 1 · True 3-Seed Reproducibility Suite (`seeds 2028, 2029`) Across BOTH Backbones (`~13.5h` — Closes External Audit `A3`, `B1`, `B4`!)

- **Scientific Objective**: Directly closes the single largest remaining soundness limitation in `EXTERNAL_AUDIT_REPORT_1225.md` (`Soundness 3/5 → 5/5`) by proving that our unified cross-backbone **`CausalDDx (λ_proc = 0.125, u = 1.0, warmup = 150, λ_cf = 0.025)`** with On-Policy First-DDx-Span + Live Intact-NLL Anchor reproduces cleanly across **3 independent RL seeds (`2027, 2028, 2029`)** on **BOTH `MedGemma-4B` and `Qwen3.5-9B`** — completely eliminating the cross-seed collapse seen on deprecated `CausalDDx-v1`!
- **Runs (`4` runs × `3.1h` + `1.1h` unified evaluation)**:
  1. **`mg4_ddx_anchor_p125_g025_s2028`** (`MedGemma-4B`, `seed = 2028`, `600` steps)
  2. **`mg4_ddx_anchor_p125_g025_s2029`** (`MedGemma-4B`, `seed = 2029`, `600` steps)
  3. **`q9_ddx_anchor_p125_g025_s2028`** (`Qwen3.5-9B`, `seed = 2028`, `600` steps) *(fallback to `p250_g025` ONLY if `TASK-032` Part 4 logged hard divergence `KL > 50` or invalid `> 5%`)*
  4. **`q9_ddx_anchor_p125_g025_s2029`** (`Qwen3.5-9B`, `seed = 2029`, `600` steps)
- **Evaluations on All 4 New Seeds (Joined with Sealed `seed = 2027`)**:
  - Full 7-panel clinical benchmarks + Held-Out `N=395` `C-1` Position Sensitivity (`First-Mention` vs `Final`) & `C-2` Autonomous Visual Flip (`Obs-Prefix` & `Full Image-Only`) + Reciprocal `Visual ΔP`, `CoT Flip`, `FActScore`, `C1/C2`, `IU-Xray` Flip, and `TASK-028` 5-Specialty (`RFMiD`, `BUSI`, `PathVQA`).
  - Report complete **3-Seed Table (`2027 / 2028 / 2029`, `Mean ± SD`, `Min–Max`)** directly contrasted with deprecated `CausalDDx-v1` (`Audit A3`).

---

## Part 2 · Surgical Single-Factor Causal Ablations on Our Two Core Methodological Innovations (`MedGemma-4B`, `~6.2h`!)

Holding **EVERY OTHER SETTING 100% IDENTICAL** to locked `MedGemma CausalDDx (0.125, 0.025, u=1.0, warmup=150, seed=2027, 600 steps)`, change **EXACTLY ONE FACTOR** per run:

| Order | Run ID | Single Factor Changed | Causal Hypothesis Tested | Est. Time |
| ---: | :--- | :--- | :--- | ---: |
| 1 | **`mg4_ddx_no_intact_anchor`** | **`α_keep = 0.0`** (removes Live Intact-NLL Anchor; keeps First-DDx-Span identical!) | Isolates the exact causal effect of the **Live Intact-NLL Anchor** on preventing calibration / `C2a` AUROC collapse (like `v1`'s `65.6%`) while preserving clinical accuracy and visual flip! | `~3.1h` |
| 2 | **`mg4_ddx_final_span_only`** | **Supervision Position = Repeated Final `<answer>` tag** instead of First-Mention inside `<ddx>` (keeps `α_keep = 0.50` & all rewards identical!) | **Directly proves CAUSALLY (not just observationally!)** that binding at the **First-Mention inside `<ddx>`** — rather than the text-saturated repeated Final `<answer>` — is what unlocks `+19.70 pp` First-Mention ΔP, `+15.44 pp` Autonomous Visual Flip, and clinical synergy! | `~3.1h` |

- **Evaluations**: Full 7-panel clinical + Held-Out `N=395` `C-1` Position Sensitivity & `C-2` Autonomous Visual Flip + Reciprocal `Visual ΔP` + `CoT Flip` + `FActScore` + `C1/C2a` + `IU-Xray` Flip + paired 10,000-draw contrasts vs locked `MedGemma CausalDDx (0.125, 0.025)` (`088ecac5...`)!

---

## Part 3 · Final Immutable Camera-Ready Pack (`CausalDDx/outputs/paper_v4/`, CPU-Only, `~0.8h`)

Generate programmatically with deterministic replay verification (`scripts/verify_paper_v4.py`, `<= 1e-6` match against every sealed JSON receipt):
1. **`ADAPTER_MANIFEST_SHA256.json` & `.md`**: Complete immutable SHA-256 provenance registry across ALL experiments (`TASK-005` through `TASK-034`).
2. **Final Camera-Ready LaTeX & CSV Tables (`outputs/paper_v4/tables/`)**:
   - `TABLE_1_main_clinical_and_external.{csv,tex}` (Both backbones, unified `λ_cf = 0.025`, all baselines including `VALOR`, `Step-Label-GRPO`, `HuatuoGPT-Vision-7B`, `Lingshu-7B`, `deepseek-flash`),
   - `TABLE_2_multi_specialty_clinical.{csv,tex}` (**6+ Specialties / Modalities**: Derm + CXR + Ophthalmology `RFMiD` + Breast Ultrasound `BUSI` + Pathology `PathVQA` + CT/MRI `VQA-RAD` & `SLAKE` + 17-Specialty `MedXpertQA-MM`, ZERO `OmniMedVQA`),
   - `TABLE_3_three_modality_counterfactual_and_autoflip.{csv,tex}` (**3-Modality Counterfactual Proof**: Dermoscopy `Derm7pt` + Chest X-Ray `IU-Xray` + Ophthalmology `RFMiD` — Proposition 1, First-Mention vs Final, Autonomous Visual Flip),
   - `TABLE_4_zero_confound_2x2_and_surgical_ablations.{csv,tex}` (Identical `(0.125, 0.025)` Zero-Confound 2×2 on BOTH backbones + Qwen 4-dose Pareto + `α_keep=0` Anchor Ablation + `Final-Span-Only` Supervision-Position Causal Ablation!),
   - `TABLE_5_scaling_1200_and_ophthalmology_rl.{csv,tex}` (`0 → 600 → 1,200` Full-Convergence Scaling + End-to-End Ophthalmology `RFMiD` Multi-Specialty RL!),
   - `TABLE_6_three_seed_and_c1_c2_safety.{csv,tex}` (3-Seed `Mean ± SD` on BOTH backbones + `C1` Adversarial Leading + `C2a/C2b` Safety Suite!).
3. **Publication-Ready Vector Figures (`outputs/paper_v4/figures/*.{pdf,png}`)**: Clean ACL monochrome/high-contrast vector PDFs covering Proposition 1 across 3 modalities, First-Mention vs Final & Auto-Visual Flip (including causal `Final-Span-Only` ablation!), Dual-Backbone 2×2 DiD Synergy + 1,200-Step Scaling, and 3-Seed Stability vs `v1`.
4. **Final Manuscript Blueprint & Audit Closure**:
   - `CausalDDx-Ops/PAPER_WRITING_GUIDELINES_V4.md` (1-to-1 claim-to-SHA-256 ledger),
   - `CausalDDx-Ops/REPORTS/TASK-034_report.md` & `TASK-034_details.md`,
   - ONE final spotless milestone update to `CausalDDx-Ops/CausalDDx_Intro.html` (strictly per `FEEDBACK/038`: unified 9 concise names, zero debug/failures/internal IDs).
5. Push ALL commits in both `CausalDDx` and `CausalDDx-Ops` to `origin/main` BEFORE the 70-hour guard of the fresh 72h session!
