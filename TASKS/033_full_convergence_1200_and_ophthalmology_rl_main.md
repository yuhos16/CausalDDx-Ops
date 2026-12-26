# TASK-033: Wave 2 — Matched 1,200-Step Full-Convergence Main Comparison (`2×` Budget) & End-to-End Ophthalmology (`RFMiD`) Multi-Specialty RL Proof

- **Task ID**: `TASK-033`
- **Priority**: **P0 — Pure MAIN EXPERIMENTS (`~16.0h` total on 7×48GB RTX 4090, Queued Immediately After `TASK-032`)**
- **Depends On**: `TASK-032` (`COMPLETED`) and `FEEDBACK/041`
- **Hard Constraints**:
  - **ZERO paid API calls** (`TASK-018` CLOSED), **ZERO `OmniMedVQA`**, **ZERO test leakage**.
  - Strict `FEEDBACK/038` canonical naming + complete Adapter SHA-256 provenance on every row.

---

## Part 1 · Matched 1,200-Step Full-Convergence Main Comparison (`2×` RL Budget Covering `~68%` of 56K Corpus!, `~9.5h`)

- **Core Conclusion Validated**: Current `600`-step runs see only `19,200 / 56,351` prompts (`34.1%` of 1 epoch!), with development performance still rising monotonically at step 600. Extending our **Core Main Models** cleanly from `600 → 1,200` updates (`38,400` ordered prompts = **`68.1%` of the corpus**, `307,200` rollouts!) tests whether full convergence pushes **`CausalDDx`** to a decisively stronger clinical + faithfulness ceiling over matched-budget `Outcome-GRPO` and `CausalDDx-GRPO-only`!
- **Pre-Registered Frozen Continuation Prompt Order (`Steps 601–1,200`)**:
  - Extend the frozen stratified seed-`2027` training schedule cleanly from update `601` through `1,200` (prioritizing the remaining `37,151` UNSEEN prompts from `eaae2a15...`), commit the immutable 1,200-step prompt order SHA-256 BEFORE launching any GPU run, and guarantee ALL 3 matched 1,200-step runs see identical prompt batches in identical order!
- **Exact Matched 1,200-Step Main Runs on `Qwen3.5-9B`** (resume cleanly from verified `step_0000600` ZeRO-2 master/optimizer/RNG checkpoints if present on disk — `~2.9h` per run! — or train cleanly `1–1,200` if any prior shard was pruned):

| Order | Run ID | Backbone | Policy | Recipe | Steps | Est. Time |
| ---: | :--- | :--- | :--- | :--- | :--- | ---: |
| 1 | **`q9_outcome_s1200`** | `Qwen3.5-9B` | `Outcome-GRPO` | `(0.000, 0.000)` | `600 → 1,200` | `~2.9h` |
| 2 | **`q9_grpo_only_s1200`** | `Qwen3.5-9B` | `CausalDDx-GRPO-only` | Exact unified `(0.125, 0.000, u=1.0)` (matched to `TASK-032` Part 4!) | `600 → 1,200` | `~3.0h` |
| 3 | **`q9_causalddx_s1200`** | `Qwen3.5-9B` | **`CausalDDx`** | Exact unified `(0.125, 0.025, u=1.0, warmup=150)` (`On-Policy First-DDx-Span + Live Intact-NLL Anchor`) | `600 → 1,200` | `~3.2h` |

  *(Keep `lr = 5e-6`, `kl = 0.02`, save `step 900` & `step 1,200` checkpoints so we also capture the `0 → 600 → 1,200` RL scaling curve!)*
- **Complete Evaluation**: Full 7-panel clinical benchmarks + Held-Out `N=395` `C-1` Position Sensitivity & `C-2` Autonomous Visual Flip + Reciprocal `Visual ΔP` + `CoT Flip` + `FActScore` + `C1/C2` + `IU-Xray` Flip + ALL Cross-Specialty panels (`RFMiD`, `BUSI`, `PathVQA`, `VQA-RAD`, `SLAKE`, `MedXpertQA-MM`), with paired 10,000-draw cluster-bootstrap 95% CIs (`seed = 2027`).

---

## Part 2 · End-to-End Multi-Specialty RL Generalization Main Experiment — Ophthalmology (`RFMiD-Train` → Sealed `RFMiD-Test`, `~6.5h`!)

- **Core Conclusion Validated**: Proves that `CausalDDx` is a **domain-agnostic medical reasoning framework**, NOT dermatology-specific! Plugging a **completely new clinical specialty & imaging modality (`Ophthalmology Retinal Fundus`, `RFMiD-Train`)** directly into our exact same **annotation-free, mask-free Stage-1 FiLM + CVC-GRPO + Counterfactual Visual Binding** pipeline beats matched-budget `Outcome-GRPO` and `Occlusion-GRPO` end-to-end!
- **Training Corpus (Strictly `RFMiD-Train` ONLY — ZERO `RFMiD-Test` Leakage!)**:
  - Build a clean, sealed `RFMiD-Train` RL prompt corpus strictly from leakage-screened `RFMiD-Train` images (`TASK-032` Part 3, verified disjoint from `RFMiD-Test` by byte/RGB/pHash `<= 8`), mixing structured retinal screening prompts (`<obs>` citing relevant retinal findings from the 14-concept vocabulary → `<ddx>` → `<answer>` `normal`/`abnormal`) and direct binary retinal finding verification prompts (`present`/`absent`).
  - Reuse the exact frozen Stage-1 `RFMiD-Train` Spatial-Gated FiLM Editors trained in `TASK-032` Part 3 (ZERO pixel synthesis, ZERO localization masks!).
- **Exact Matched-Budget Ophthalmology RL Comparison on `MedGemma-4B`** (`300` updates × `32` prompts × `8` rollouts = `76,800` rollouts per run, identical `seed = 2027`, `lr = 5e-6`, `kl = 0.02`):

| Order | Run ID | Backbone | Policy | Specialty Training Signal | Steps | Est. Time |
| ---: | :--- | :--- | :--- | :--- | :--- | ---: |
| 1 | **`mg4_rfmid_outcome_rl`** | `MedGemma-4B` | `Outcome-GRPO` | Exact answer + format only | `300` | `~1.7h` |
| 2 | **`mg4_rfmid_occlusion_rl`** | `MedGemma-4B` | `Occlusion-GRPO` | Outcome + Occlusion V-PMI process reward | `300` | `~1.8h` |
| 3 | **`mg4_rfmid_causalddx_rl`** | `MedGemma-4B` | **`CausalDDx`** | Outcome + `RFMiD` FiLM CVC process (`λ_proc=0.125`) + On-Policy First-Mention CF Binding (`λ_cf=0.025`, warmup `75`, Live Intact-NLL Anchor `0.50`) | `300` | `~2.0h` |

- **Complete Sealed `RFMiD-Test` (`640` Fundus Images) Evaluation (`~1.0h`)**:
  - **Screening (`640` fundus photos)**: `BAcc`, `Abnormal Sens.`, `Normal Spec.`, `C2a` Abnormality `AUROC`, `AUPRC`, `Spec@90%Sens`.
  - **24-Finding Grounding (`15,360` queries: `14` seen + `10` UNSEEN retinal findings!)**: `All`, `Seen`, and **`Unseen Retinal Findings Pos. F1 / Neg. Spec.`**.
  - **`C1` Adversarial Leading Suggestions on `RFMiD-Test` (`1,000` queries)**: `Leading Neg. Spec.` & `Drop (pp)`.
  - **Ophthalmology Faithfulness**: `RFMiD` `Visual ΔP`, **`RFMiD` Autonomous Counterfactual Visual Flip** (findings & `Disease_Risk` screening, Absent Injection vs Present Erasure), and `FActScore` / Active Negative Coverage!

---

## Deliverables

1. **`REPORTS/TASK-033_report.md`** & **`REPORTS/TASK-033_details.md`** with complete Adapter SHA-256 provenance.
2. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, apply ONE clean milestone update to `CausalDDx_Intro.html` (strictly per `FEEDBACK/038`), and immediately proceed to `TASK-034`.
