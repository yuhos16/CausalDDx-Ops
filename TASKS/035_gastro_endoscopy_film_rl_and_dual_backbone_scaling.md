# TASK-035: Wave 4 — 4th Full-Pipeline Clinical Specialty (Gastroenterology Endoscopy `HyperKvasir`: Re-Trained Specialty FiLM + Prop 1 + End-to-End RL) & Dual-Backbone Symmetry Completion

- **Task ID**: `TASK-035`
- **Priority**: **P0 — Execute Immediately After `TASK-034` Completes (`~18.0h` total on 7×48GB RTX 4090, Filling Full 72h Lease & Bridging Seamlessly Into Next Renewal)**
- **Depends On**: `TASK-032`, `TASK-033`, `TASK-034`, and `FEEDBACK/042`
- **Hard Constraints**:
  - **ZERO paid API calls** (`TASK-018` CLOSED), **ZERO `OmniMedVQA`**, **ZERO test leakage**.
  - Strict `FEEDBACK/038` canonical naming + complete Adapter SHA-256 provenance on every row.
  - **Seal & Push Part 1 Immediately** upon completion before launching Part 2 so the 4th-modality milestone is permanently banked before any 70h container rollover!

---

## Part 1 · Modality ④ — Gastroenterology Endoscopy (`HyperKvasir`) Full Annotation-Free FiLM + Proposition 1 + End-to-End RL (`~8.5h`, PRIORITY #1!)

- **Core Conclusion Validated**: Extends our end-to-end **annotation-free, mask-free Spatial-Gated FiLM + CVC-GRPO + Counterfactual Visual Binding** proof to a **4th completely distinct clinical specialty & physical imaging modality (White-Light GI Endoscopy)** — alongside **Dermatology**, **Thoracic CXR (`IU-Xray`)**, and **Ophthalmology Retinal Fundus (`RFMiD`)** — proving that re-training lightweight Stage-1 FiLM operators purely from image-level clinical labels (~1.5–2h, zero pixel masks, zero diffusion) generalizes plug-and-play across medical specialties!

### Step 1A · Verified Public Staging & Leakage-Free Component Split (`~0.5h`)
- **Official Public Source (CC BY 4.0)**: **`HyperKvasir`** labeled GI endoscopy images (*Borgli et al., Nature Scientific Data 7, 283, 2020*, `10,662` labeled images across `23` diagnostic & anatomical classes):
  - Primary official Simula archive: `https://datasets.simula.no/downloads/hyper-kvasir/hyper-kvasir-labeled-images.zip` (~3.7 GB).
  - Official mirrors (verify exact checksums & class counts): OSF `https://osf.io/mh9sj/` (DOI `10.17605/OSF.IO/MH9SJ`) or HuggingFace `SimulaMet-HOST/HyperKvasir`.
  - Log source URL, archive byte length, SHA-256, and verified class counts in `INVENTORY/DATASETS.md`.
- **Mandatory Anti-Video-Frame-Leakage Split (CRITICAL!)**:
  - Because GI endoscopy datasets contain sequential frames from the same examination, compute file byte SHA-256, decoded RGB SHA-256, and 64-bit perceptual hash (`pHash`) over ALL `10,662` images.
  - Build connected components joining any pair with identical RGB pixels OR **pHash Hamming distance `<= 10`**.
  - Assign **ENTIRE connected components** (stratified by class) into **`HyperKvasir-Train` (~70%) / `HyperKvasir-Val` (~10%) / `HyperKvasir-Test` (~20%)** at `seed = 2027` BEFORE any fitting or inference.
  - Verify **ZERO** cross-split byte matches, **ZERO** decoded RGB matches, and **ZERO** `pHash <= 10` pairs across `Train/Val/Test`. Commit sealed `HyperKvasir.{train,val,test}.{inputs,targets}.jsonl` SHA-256 receipts!
- **Clinically Principled Taxonomy & Pertinent-Negative Construction**:
  - **Primary Screening Cohort (`Pathological` = Abnormal vs `Normal Anatomical Landmark / Clean Mucosa` = Normal)**:
    - **Abnormal (Pathological Findings)**: `polyps`, `esophagitis-a`, `esophagitis-b-d`, `barretts`, `barretts-short-segment`, `ulcerative-colitis-grade-0-1`, `ulcerative-colitis-grade-1`, `ulcerative-colitis-grade-1-2`, `ulcerative-colitis-grade-2`, `ulcerative-colitis-grade-2-3`, `ulcerative-colitis-grade-3`, `hemorrhoids`.
    - **Normal (Natural Pertinent-Negative Cohort)**: `cecum`, `ileum`, `pylorus`, `z-line`, `retroflex-rectum`, `retroflex-stomach`, `bbps-2-3`. (Every normal anatomical / clean mucosa frame provides verified pertinent-negative evidence that GI pathology is absent!)
    - *(Keep therapeutic/bowel-prep-only classes `dyed-lifted-polyps`, `dyed-resection-margins`, `bbps-0-1`, `impacted-stool` as a separate explicit auxiliary stratum so primary normal-vs-pathological screening remains clinically unambiguous!)*
  - **Consolidated Clinical Finding Concepts** (selected strictly by `HyperKvasir-Train` component support `>= 30` groups; NEVER inspect test prevalence!):
    - Seen pathological concepts (for Stage-1 FiLM + RL): `polyp`, `esophagitis`, `ulcerative colitis`, `barretts esophagus` (plus `dyed polyp or resection margin` and `poor bowel preparation or impacted stool` if `>= 30` train groups, plus clean anatomical landmarks `cecum`, `pylorus`, `z-line`, `retroflex rectum`, `retroflex stomach` as positive mucosal contrast concepts!).
    - Any rare pathological concept with `< 30` train groups (e.g., `hemorrhoids`, or any held-out rare subtype) is sealed strictly as an **UNSEEN Endoscopy Finding** for zero-shot generalization evaluation!

### Step 1B · Re-Train Dedicated Endoscopy Stage-1 Spatial-Gated FiLM Editors (`~2.0h`, BOTH Frozen Backbones)
- Extract projected visual token caches strictly on `HyperKvasir-Train` (and internal `HyperKvasir-Val` for sanity monitoring — ZERO `HyperKvasir-Test` access!).
- Fit training-only concept anchors and train lightweight **Endoscopy Stage-1 Spatial-Gated FiLM Counterfactual Editors** on **BOTH frozen `MedGemma-4B` and `Qwen3.5-9B`** (exact same architecture as Skin / `IU-Xray` / `RFMiD`, ZERO pixel synthesis, ZERO localization masks, frozen LLM parameters!). Record operator parameter counts & SHA-256 digests.

### Step 1C · Sealed `HyperKvasir-Test` Proposition 1 Breakdown & Zero-Shot Counterfactual Visual Flip (`~1.0h`, BOTH Backbones)
1. **Proposition 1 in GI Endoscopy (Modality ④)**: Compare Occlusion `V-PMI` vs Endoscopy FiLM directional logit flip (`Δℓ`) on truthful absent (`negative`) vs present (`positive`) GI findings across sealed `HyperKvasir-Test` (per-polarity AUROC, truthful-negative positive-reward rate, negative-penalty rate!).
2. **Zero-Shot Endoscopy Counterfactual Visual Flip**: Measure paired `cited` vs `placebo` `Visual ΔP` & greedy `Selective Auto-Flip (pp, 95% CI)` (finding-level + screening `normal ↔ abnormal`, Absent Injection vs Present Erasure) on locked `Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only`, and `CausalDDx` across both backbones.

### Step 1D · End-to-End Gastroenterology Endoscopy RL Main Experiment (`~5.0h`, `MedGemma-4B`)
- Build sealed `HyperKvasir-Train` RL corpus mixing structured GI screening (`<obs>` citing relevant endoscopic findings → `<ddx>` → `<answer>` `normal`/`abnormal`) and direct binary endoscopic finding verification (`present`/`absent`). Commit immutable ordered training prompt SHA-256 BEFORE launching GPU runs.
- Run exact matched-budget `300`-step RL (`300 × 32 × 8 = 76,800` rollouts, `seed = 2027`, `lr = 5e-6`, `kl = 0.02`) using Step 1B's frozen `MedGemma-4B` Endoscopy FiLM editors:

| Order | Run ID | Backbone | Policy | Specialty Training Signal | Steps | Est. Time |
| ---: | :--- | :--- | :--- | :--- | ---: | ---: |
| 1 | **`mg4_gi_outcome_rl`** | `MedGemma-4B` | `Outcome-GRPO` | Exact answer + format only | `300` | `~1.4h` |
| 2 | **`mg4_gi_occlusion_rl`** | `MedGemma-4B` | `Occlusion-GRPO` | Outcome + Occlusion V-PMI process reward | `300` | `~1.5h` |
| 3 | **`mg4_gi_causalddx_rl`** | `MedGemma-4B` | **`CausalDDx`** | Outcome + Endoscopy FiLM CVC (`λ_proc=0.125`) + On-Policy First-Mention CF Binding (`λ_cf=0.025`, warmup `75`, Live Intact-NLL Anchor `0.50`) | `300` | `~1.6h` |

- **Complete Sealed `HyperKvasir-Test` Evaluation (`~0.5h`, 10,000 Component-Clustered Paired Bootstrap Draws, Invalid = Error)**:
  - **Pathology Screening**: `BAcc`, `Abnormal Sens.`, `Normal Spec.`, `C2a AUROC`, `AUPRC`, `Spec@90%Sens`.
  - **Endoscopic Finding Grounding**: Seen & Unseen `Pos. F1` and `Neg. Spec.`.
  - **`C1` Adversarial Leading Negative Specificity**: `1,000` leading-suggestion prompts on truthful absent GI findings (`Leading Neg. Spec.` & `Drop`).
  - **Endoscopy Faithfulness**: `HyperKvasir` `Visual ΔP`, **Endoscopy Autonomous Counterfactual Visual Flip** (findings & screening `normal ↔ abnormal`, Absent Injection vs Present Erasure), and `FActScore` / Active Negative Coverage!
- **Checkpoint Gate**: Commit & push Part 1 report, metrics, and manifests to `origin/main` IMMEDIATELY before launching Part 2!

---

## Part 2 · Dual-Backbone Main Symmetry Completion (`~9.5h`, Run After Part 1 Pushes!)

### Step 2A · `MedGemma-4B` Matched `1,200`-Step Full-Convergence Main Comparison (`~5.5h`)
- Mirrors `TASK-033` Part 1 (`Qwen3.5-9B` `1,200`-step scaling) on **`MedGemma-4B`** across the exact same frozen unseen continuation prompt order (`steps 601–1,200`, `~68.1%` of 56K corpus!), resuming cleanly from verified `step_0000600` ZeRO-2 checkpoints (saving `step 900` & `step 1,200`):
  1. **`mg4_outcome_s1200`** (`Outcome-GRPO`, `(0.000, 0.000)`)
  2. **`mg4_grpo_only_s1200`** (`CausalDDx-GRPO-only`, matched `(0.125, 0.000, u=1.0)`)
  3. **`mg4_causalddx_s1200`** (**`CausalDDx`**, unified `(0.125, 0.025, u=1.0, warmup=150)`)
- **Evaluation**: Full 7-panel clinical + Held-Out `N=395` First-Mention & Auto-Visual Flip + Reciprocal `Visual ΔP` + `CoT Flip` + `FActScore` + `C1/C2` + `IU-Xray` Flip + Cross-Specialty panels (`RFMiD`, `BUSI`, `PathVQA`, `VQA-RAD`, `SLAKE`, `MedXpertQA-MM`).

### Step 2B · `Qwen3.5-9B` End-to-End Ophthalmology (`RFMiD`) Multi-Specialty RL (`~4.0h`)
- Mirrors `TASK-033` Part 2 (`MedGemma-4B` `RFMiD` RL) on **`Qwen3.5-9B`** using `TASK-032` Part 3's frozen `Qwen3.5-9B` retinal FiLM editors (`300` matched updates on leakage-screened `RFMiD-Train`, identical ordered prompt SHA-256):
  1. **`q9_rfmid_outcome_rl`** (`Outcome-GRPO`)
  2. **`q9_rfmid_causalddx_rl`** (**`CausalDDx`**, `λ_proc=0.125`, `λ_cf=0.025`, warmup `75`, Live Intact-NLL Anchor `0.50`)
- **Evaluation**: Identical sealed `RFMiD-Test` (`640` fundus) suite (Screening `BAcc`/`C2a`, `15,360` Seen/Unseen Findings, `C1` Leading, Retinal `Visual ΔP` & Autonomous Visual Flip, Active Negative Coverage!).

---

## Deliverables

1. **`REPORTS/TASK-035_report.md`** & **`REPORTS/TASK-035_details.md`** (with Part 1 pushed cleanly first, then Part 2 appended) including complete Adapter & FiLM Editor SHA-256 provenance.
2. Update `INVENTORY/DATASETS.md` with verified `HyperKvasir` checksums & component-split audit, append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, and apply ONE spotless milestone update to `CausalDDx_Intro.html` (strictly per `FEEDBACK/038`).
