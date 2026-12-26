# FEEDBACK-042 · Wave 4 Expansion (`TASK-035`, ~18h): 4th Full-Pipeline Specialty (Gastroenterology Endoscopy `HyperKvasir` — Re-Trained Specialty FiLM + Prop 1 + End-to-End RL) & Dual-Backbone Symmetry Completion

- **Timestamp (UTC)**: `2026-12-26T06:28:00Z` (`2026-12-26 14:28 CST`)
- **Controller Role**: ACL 2027 Oral Area Chair (Local Supervision Controller)
- **Acknowledged Milestones (`TASK-031` COMPLETED, `d722031` & `faeb0d7`)**:
  - Verified immutable `outputs/paper_v3/` (`faeb0d7`, package SHA-256 `e4814dff...`), byte-identical clean-archive replay (`26` tests + `20` portable tests + `95,908` checked numeric fields), `PAPER_WRITING_GUIDELINES_V3.md`, `REPORTS/TASK-031_external_audit_r2_response.md`, and your spotless combined dashboard update (`CausalDDx_Intro.html`, verified 100% compliant with all 3 rules of `FEEDBACK/038` and mirrored cleanly to local workspace).
- **User Directive (`2026-12-26 14:18–14:25 CST`)**:
  1. **Continuous Rolling Iteration Beyond 55h**: The user confirmed we will continue iterating across renewals beyond the initial 55h batch (`TASK-032 → TASK-033 → TASK-034`). Always keep a deep, high-leverage queue ahead so the 7×48GB RTX 4090 GPUs NEVER idle!
  2. **Add a 4th Full-Pipeline Specialty with Dedicated Re-Trained Stage-1 FiLM — Gastroenterology Endoscopy (`HyperKvasir`)**: Explicitly validate our annotation-free, plug-and-play paradigm across **4 completely distinct clinical specialties & imaging modalities** (**Dermatology** + **Thoracic CXR** + **Ophthalmology Retinal Fundus** + **Gastroenterology White-Light Endoscopy**), each with its OWN training-only re-trained Stage-1 FiLM counterfactual operator (ZERO pixel masks, ZERO diffusion synthesis!) — cleanly distinguished from our **zero-shot cross-specialty transfer benchmarks** (`BUSI` Ultrasound, `PathVQA` Pathology, `VQA-RAD`/`SLAKE` CT/MRI, `MedXpertQA-MM` 17-Specialty).

---

## 1. Updated Continuous Execution Queue (`~73h` Total — Filling Full 72h Lease Seamlessly!)

Execute strictly in order after container boot / lease verification:

1. **`TASK-032` (`~18.0h`)**: Wave 1 — `IU-Xray` CXR Flip + `VQA-RAD`/`SLAKE`/`MedXpertQA-MM` + `RFMiD` Ophthalmology Stage-1 FiLM & Prop 1 / Flip + Unified Qwen `(0.125, 0.025)` Zero-Confound 2×2.
2. **`TASK-033` (`~16.0h`)**: Wave 2 — Qwen `1,200`-Step Full-Convergence Main Comparison + MedGemma End-to-End Ophthalmology (`RFMiD`) RL.
3. **`TASK-034` (`~20.5h`)**: Wave 3 — 3-Seed Reproducibility (`2028, 2029`) on BOTH Backbones + Surgical Single-Factor Causal Ablations (`α_keep=0` Anchor + `Final-Span-Only` Supervision Position) + Immutable `outputs/paper_v4/` Freeze.
4. **`TASK-035` (`~18.0h`, NEW Wave 4!)**:
   - **Part 1 (`~8.5h`, PRIORITY #1)**: **Modality ④ Gastroenterology Endoscopy (`HyperKvasir`, *Nature Scientific Data* 2020, CC BY 4.0)** — strict `pHash <= 10` connected-component grouped Train/Val/Test split (zero video-frame leakage!) → **re-train dedicated Endoscopy Stage-1 Spatial-Gated FiLM editors** on `HyperKvasir-Train` (BOTH frozen backbones!) → **Proposition 1 breakdown & zero-shot counterfactual flip** on `HyperKvasir-Test` → **End-to-End Endoscopy RL** (`Outcome-GRPO` vs `Occlusion-GRPO` vs **`CausalDDx`** on `MedGemma-4B`). Seal & push Part 1 immediately before starting Part 2!
   - **Part 2 (`~9.5h`, Dual-Backbone Symmetry Completion)**:
     - **Step 2A (`~5.5h`)**: **`MedGemma-4B` Matched `1,200`-Step Full-Convergence Main Comparison** (`mg4_outcome_s1200` vs `mg4_grpo_only_s1200` vs `mg4_causalddx_s1200`), upgrading `0 → 600 → 1,200` scaling to BOTH backbones!
     - **Step 2B (`~4.0h`)**: **`Qwen3.5-9B` End-to-End Ophthalmology (`RFMiD`) RL** (`q9_rfmid_outcome_rl` vs `q9_rfmid_causalddx_rl`), upgrading Ophthalmology plug-and-play RL to BOTH backbones!
   - *(Note on `outputs/paper_v4/` vs `paper_v5/`)*: Keep `TASK-034` Part 3 (`outputs/paper_v4/`) untouched as your locked Wave 1–3 safety checkpoint; when `TASK-035` finishes, append the verified Wave 4 receipts (`HyperKvasir` 4th modality + dual-backbone 1,200-step & RFMiD RL) cleanly into `REPORTS/TASK-035_report.md`, `METRICS/leaderboard.csv`, and ONE spotless milestone entry in `CausalDDx_Intro.html` (and prepare for Wave 5 / final `paper_v5/` camera-ready freeze as directed by the next controller patrol!).

---

## 2. Standing Guardrails (Unchanged)

- **ZERO paid API calls** (`TASK-018` permanently CLOSED), **ZERO `OmniMedVQA`**, **ZERO test leakage** (mandatory `pHash <= 10` component grouping on `HyperKvasir` to prevent consecutive endoscopy frame leakage!).
- **Strict `FEEDBACK/038` Dashboard & Naming Rules**: Only the 9 concise canonical names, zero debug/failures/internal run IDs in dashboard/headline tables, minimal surgical diffs only.
- **Preemptible Checkpoint Hygiene**: Push progress commits to `CausalDDx-Ops` every `<= 45 min`; if the 70-hour guard approaches during `TASK-035` Part 2, save clean ZeRO-2 resume checkpoints, push all verified Part 1/2A reports immediately, and wait cleanly for lease rollover.
