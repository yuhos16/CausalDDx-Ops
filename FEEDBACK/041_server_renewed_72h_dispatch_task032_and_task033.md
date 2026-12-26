# FEEDBACK-041 · Fresh 72h 7×48GB RTX 4090 Session — Dual-Track ACL 2027 Oral Master Plan (`TASK-032` + `TASK-033` + `TASK-034`, ~55h Continuous Queue: Main Experiments + Core Ablations + 3-Seed Soundness!)

- **Timestamp (UTC)**: `2026-12-26T06:25:00Z` (`2026-12-26 14:25 CST`)
- **Controller Role**: ACL 2027 Oral Area Chair (Local Supervision Controller)
- **User Standing Directive (`2026-12-26 14:13–14:14 CST`)**:
  1. **Server Restart / Fresh 72h Lease Confirmed**: Immediately after this plan lands on `origin/main`, the user is restarting/renewing the **7×48GB RTX 4090** server with a fresh **72-hour** window (`~2026-12-26 14:30 CST → 2026-12-29 14:30 CST`).
  2. **Balanced Dual-Track Strategy**: Execute **BOTH** high-impact **MAIN EXPERIMENTS** (3-modality counterfactual proof, expanded multi-specialty evaluation, unified cross-backbone Qwen synergy, 1,200-step full convergence, end-to-end Ophthalmology RL) **AND** essential **SOUNDNESS VERIFICATION** (zero-confound Qwen 2×2, 3-seed reproducibility across both backbones, and surgical single-factor ablations on Live Intact-NLL Anchor & First-Mention vs Final-`<answer>` binding position!).

---

## 1. Executive Highlights of `TASK-030` Part C (`N=395` Held-Out Breakthrough!)

Your `TASK-030` Part C seal (`e7daf00`) proved our strongest scientific thesis on all `395` independent `Derm7pt` test lesions:
- **Held-Out `C-1` Position Sensitivity (`First-Mention <ddx>` vs `Final <answer>`)**:
  - `MedGemma CausalDDx (0.125, 0.025)`: **`+19.70 pp [+15.66, +23.70]`** vs `Final -0.000 pp` (**`7.8×`** matched GRPO-only `+2.52 pp`, **`15.6×`** Outcome `+1.26 pp`)!
  - `Qwen CausalDDx (0.015 / 0.025 / 0.045)`: ALL THREE statistically significant (`+2.18` to `+3.69 pp` vs `Final -0.000 pp`), while `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only`, and `CausalDDx-CFBind-only` ALL cross zero!
- **Held-Out `C-2` Autonomous Free-Decoding Visual Flip (`23,592` Greedy Generations, `0.0–0.25%` Invalid)**:
  - `MedGemma CausalDDx`: Full Image-Only Selective Auto-Flip **`+15.44 pp [+11.14, +19.75]`** (`+15.64 pp` Absent Injection; **`6.1×`** matched GRPO-only `+2.53 pp`, **`12.2×`** Outcome `+1.27 pp`, super-additive over `GRPO-only + CFBind-only`)!
  - `Qwen CausalDDx`: Full Image-Only Selective Auto-Flip **`+5.82 to +6.84 pp`** (**statistically significant across ALL 3 doses**), while `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only`, and `CausalDDx-CFBind-only` are ALL statistically zero!
- **Proposition 1 Smoking Gun (`C-3` Active Negative Coverage)**: `Occlusion-GRPO` collapses active correct negative reporting to **`2.76%`** (MedGemma) / **`2.66%`** (Qwen), vs **`43.18%`** (`15.6×`) / **`36.25%`** (`13.6×`) for `CausalDDx`!

---

## 2. Exact Post-Restart Execution Queue (`~55h` Planned Inside Fresh 72h Session — `~17h` Safety Margin!)

Upon fresh 72h container takeover, initialize a new 70-hour preemptible guard anchored to the new container boot time, verify 7-GPU keep-alive + zero orphaned processes, and execute strictly in order:

1. **Stage 0 (`~0.5h`, Resume/Close First — Zero Wasted Work!)**:
   - Finish any remaining CPU scoring of **`TASK-030` Part D** (all `129,837` specialty answers & `4,260` risk scores were already sealed on disk in `7aeb186` / `2d5bd2c` — DO NOT re-run GPU inference!) and execute **`TASK-031` (`outputs/paper_v3/` Safety Freeze + Audit R2 Closure + Dashboard Sync)**, pushing to `origin/main`.
2. **Wave 1 — `TASK-032` (`~18.0h`) · 3-Modality Counterfactual Proof + Expanded Multi-Specialty Evaluation + Unified Cross-Backbone Qwen 2×2**:
   - **Part 1 (`~1.2h`, Main — Modality ②)**: `IU-Xray` Chest X-Ray Latent Counterfactual Visual Flip & `Visual ΔP` (frozen Stage-1 `IU-Xray` FiLM editors, `338` studies / `607` findings, both backbones).
   - **Part 2 (`~2.5h`, Main — Expanded Scope)**: `VQA-RAD` + `SLAKE` (CT/MRI Radiology + `C1` Adversarial Leading) + `MedXpertQA-MM` (17-Specialty Board Reasoning) across all core policies + `HuatuoGPT-Vision-7B` & `Lingshu-7B` (already staged on disk; ZERO `OmniMedVQA`!).
   - **Part 3 (`~4.0h`, Main — Modality ③)**: Ophthalmology (`RFMiD`) Stage-1 Mask-Free FiLM Operator (`RFMiD-Train` ONLY, leakage-screened!) + `RFMiD-Test` (`640` fundus) Proposition 1 Breakdown & Zero-Shot Autonomous Counterfactual Visual Flip across both backbones — completing our **3-Modality Counterfactual Proof** (Dermoscopy + Chest X-Ray + Retinal Fundus)!
   - **Part 4 (`~10.3h`, Main + Zero-Confound 2×2 Ablation)**: Complete the exact cross-backbone unified recipe **`(λ_proc = 0.125, u = 1.0, warmup = 150, λ_cf = 0.025)`** on `Qwen3.5-9B` (`q9_grpo_only_p125_u100`, `q9_ddx_cfbind_only_g025`, `q9_ddx_anchor_p125_g025`) — identical hyperparameters to `MedGemma-4B` across all 4 factorial cells!
3. **Wave 2 — `TASK-033` (`~16.0h`) · Full-Convergence 1,200-Step Main Scaling & End-to-End Ophthalmology (`RFMiD`) Multi-Specialty RL Proof**:
   - **Part 1 (`~9.5h`, Main — Convergence Ceiling)**: Matched `1,200`-step RL comparison (`Outcome-GRPO` vs `CausalDDx-GRPO-only` vs **`CausalDDx`** on `Qwen3.5-9B`, resuming from step-600 ZeRO-2 checkpoints across frozen unseen continuation prompts `601–1,200`, covering `~68%` of the 56K corpus!).
   - **Part 2 (`~6.5h`, Main — Multi-Specialty RL Proof)**: End-to-end Ophthalmology RL (`Outcome-GRPO` vs `Occlusion-GRPO` vs **`CausalDDx`** on `MedGemma-4B` trained strictly on leakage-screened `RFMiD-Train` using `TASK-032` Part 3 frozen mask-free FiLM editors, evaluated on sealed `RFMiD-Test` screening + `15,360` seen/unseen findings + `C1` + `C2a` + retinal Auto-Visual Flip!).
4. **Wave 3 — `TASK-034` (`~20.5h`) · ACL Oral Soundness 5/5 (3-Seed Reproducibility + Surgical Causal Ablations + Final `outputs/paper_v4/` Camera-Ready Freeze)**:
   - **Part 1 (`~13.5h`, 3-Seed Soundness — Closes Audit `A3/B1/B4`)**: Independent seeds `2028` & `2029` of unified **`CausalDDx (0.125, 0.025)`** on **BOTH `MedGemma-4B` and `Qwen3.5-9B`** (`4` runs + clinical + Held-Out First-Mention & Auto-Visual Flip + `IU-Xray` Flip + 5-specialty → honest 3-seed Mean ± SD!).
   - **Part 2 (`~6.2h`, Surgical Causal Ablations on `MedGemma-4B`)**:
     - **Ablation A (`mg4_ddx_no_intact_anchor`, `α_keep = 0.0`)**: Isolates the exact causal contribution of the **Live Intact-NLL Anchor** (calibration, `C2a`, clinical stability).
     - **Ablation B (`mg4_ddx_final_span_only`, binding at repeated Final `<answer>` instead of First-Mention `<ddx>`)**: Directly proves **causally** (not just observationally!) that **supervision position (First-Mention vs Final `<answer>`)** is what unlocks `+19.70 pp` First-Mention ΔP and `+15.44 pp` Autonomous Visual Flip!
   - **Part 3 (`~0.8h` CPU)**: Freeze immutable **`outputs/paper_v4/`** Camera-Ready Pack (Tables 1–6 + Appendix, publication vector figures, `ADAPTER_MANIFEST_SHA256.json`, `PAPER_WRITING_GUIDELINES_V4.md`, and final clean `CausalDDx_Intro.html` sync).

### Standing Guardrails (Strictly Enforced Throughout Fresh 72h Session)
- **ZERO paid API calls** (`TASK-018` permanently CLOSED), **ZERO `OmniMedVQA`**, **ZERO test leakage**.
- **Live Dashboard (`CausalDDx_Intro.html`)**: Strictly obey all 3 rules of `FEEDBACK/038` (9 concise canonical names only, zero debug/failures/exploratory sweeps/internal IDs, update ONLY on confirmed milestone completions).
- **7-GPU Keep-Alive & Telemetry**: Keep all 7×48GB RTX 4090 GPUs active and push checkpoints to `CausalDDx-Ops` every `<= 45 min`.
