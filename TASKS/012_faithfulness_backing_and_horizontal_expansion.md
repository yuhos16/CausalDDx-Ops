# TASK-012 · Mechanistic Faithfulness Backing & Focused Horizontal Expansion

- **Status**: `PENDING` (launch **immediately** after `TASK-011` completes; do **NOT** run before `TASK-011`)
- **Priority**: `P1` (Outward backing & horizontal strengthening AFTER core `TASK-011` capability lift)
- **Target Venue**: **ACL 2027 Oral** (Hard Experiment Freeze: `2026-12-28`; ARR Deadline: `2027-01-04 AoE`)
- **Strict User Constraints (NON-NEGOTIABLE)**:
  - **DO NOT evaluate or touch `SkinGPT-R1`** (explicitly excluded by user).
  - **DO NOT add a 3rd RL backbone** — keep strictly the 2 trained backbones (`Qwen3.5-9B` & `MedGemma-4B`).
  - **Immutable history**: preserve all existing `METRICS/leaderboard.csv` rows byte-identical (append new verified rows only). Never commit model weights, raw images, or rendered PDFs/PNGs.
- **Related Feedback**: `FEEDBACK/011_ack_prop1_and_dispatch_scaling_expansion.md`

---

## Part A · Dual-Path End-to-End Causal Faithfulness Test (Zero Training, ~1.0h)
Directly prove that `CausalDDx` actually relies on the visual clinical findings it cites (rather than post-hoc rationalization), using **two independent intervention tests** on `Derm7pt` official test (`395` cases) across `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, and `CausalDDx` (both `Qwen3.5-9B` and `MedGemma-4B`; include the `1800`-step `Outcome` & `CausalDDx` checkpoints from `TASK-011` as well):

1. **Test 1 — Pure-Text CoT Counterfactual Faithfulness (Lanham et al., 2023 — ZERO Stage 1 dependency!)**:
   - Take each model's own generated `<obs>` reasoning prefix on `Derm7pt`, programmatically invert the polarity of its cited finding assertion(s) (`status="present" <-> status="absent"` and matching phrasing) while keeping the image and prompt identical, then force-continue `<diagnosis>` (and measure both greedy diagnosis flip rate and mean log-prob drop $\Delta \log P_\theta(a^*)$).
   - Because this test **never touches the Stage 1 operator**, it provides an airtight, zero-circularity proof of CoT faithfulness!
2. **Test 2 — Visual Counterfactual Necessity vs. Placebo Control**:
   - For each model's correctly diagnosed `Derm7pt` cases, apply locked Stage 1 intervention on:
     - **(a) Cited Key Finding** (erase a cited `present` finding or inject a cited `absent` finding), vs.
     - **(b) Placebo Uncited Finding** (randomly sampled finding not cited by the model on the same image, deterministic `seed=2027`).
   - Measure diagnosis flip rate, mean probability drop $\Delta P_{\text{cited}}(a^*)$, placebo drop $\Delta P_{\text{placebo}}(a^*)$, and **Causal Necessity Gap** $\Delta_{\text{gap}} = \Delta P_{\text{cited}} - \Delta P_{\text{placebo}}$ with 10,000-draw paired CIs.
3. Log full tables, paired CIs, and SHA-256 receipts in `REPORTS/TASK-012_faithfulness_audit.md`.

---

## Part B · Stage 1 Operator Mechanism Control: `Spatial-Gated FiLM` vs. `Global Linear Steering (ActAdd/RepE)` (~1.5h)
Answer the key mechanistic question: *"Why learn a spatially gated FiLM counterfactual operator instead of applying a simple global concept mean-difference steering vector (ActAdd/RepE)?"*
1. On the exact frozen `Qwen3.5-9B` and `MedGemma-4B` projected visual token representations (`corpus_derm7pt_v1/acl_v1` training split ONLY), construct a matched **Global Linear Steering** baseline for each concept $c$:
   $$\tilde{Z}_{c,\text{dir}}^{\text{lin}} = Z + \text{dir} \cdot \alpha_c \cdot \mathbf{1}\otimes \hat{v}_c$$
   where $\hat{v}_c$ is the unit-normalized mean-difference vector between positive and negative training images for concept $c$, and $\alpha_c$ is calibrated strictly on training/val to match the perturbation norm or probe-flip operating point of `Spatial-Gated FiLM`.
2. Evaluate BOTH `Global Linear Steering` and locked `Spatial-Gated FiLM` (`q9_film_acl_v2`, `mg4_film_acl_v2`) under the **exact same independent audit**:
   - `Seen Probe Flip %`,
   - **`Co-occurring Peer Preservation %`** (key differentiator — global steering leaks into co-occurring concepts!),
   - `Unseen SkinCon Transfer Flip %`,
   - `Frozen-Decoder Log-Odds Flip % vs. Cyclic Wrong-Concept Control %`,
   - `VGMED Spatial Localization` (uniform baseline vs. FiLM gate mass concentration).
3. Log full comparison table in `REPORTS/TASK-012_stage1_vs_linear_steering.md`.

---

## Part C · Focused Horizontal Comparisons (No `SkinGPT-R1`, No 3rd Backbone, ~5.0h)

### C1. Generalist Multimodal Medical VLM Zero-Shot References (~2.5h)
Validate and evaluate the remaining **generalist multimodal medical VLMs** already present under `/225045038/models` (aligned with contemporary clinical MLLM benchmarks such as MedGuideX's generalist medical baselines; **strictly excluding `SkinGPT-R1`**):
- **`Lingshu-7B`** (validate safetensors/config; run unified 7-benchmark eval `raw` + `structured` prompts),
- **`Hulu-Med-7B`** (validate safetensors/config; run unified 7-benchmark eval `raw` + `structured` prompts),
- **`LLaVA-Med-v1.5-Mistral-7B`** (validate safetensors/config; run unified 7-benchmark eval `raw` + `structured` prompts).
- *(If any local directory is incomplete/corrupt or incompatible with the installed `transformers`/`vllm` stack, log exact diagnostic and skip cleanly without blocking the rest of `TASK-012`.)*

### C2. Inference-Time `VCD` Baseline + Symmetric `MedGemma-4B VGRefine` (~1.5h)
1. **Zero-Training `VCD` (Visual Contrastive Decoding, Leng et al., CVPR 2024)**:
   - Implement clean blank-image logit-contrastive decoding ($\text{logit}_{\text{VCD}} = (1+\alpha)\text{logit}(Z) - \alpha\,\text{logit}(Z_{\text{blank}})$ with standard adaptive plausibility cutoff, dev-selected $\alpha \in \{0.5, 1.0\}$ strictly on screened dev set) on locked `q9_sft_acl_v1` and `q9_outcome_acl_v2` (and `mg4_sft_acl_v1` / `mg4_outcome_acl_v2`) across `Derm7pt`, `SkinCon`, `DDI`, and `MedThinkVQA`.
   - Directly demonstrates how Proposition 1's pertinent-negative failure also impacts inference-time blank-image VCD!
2. **Symmetric `MedGemma-4B VGRefine` (`mg4_vgrefine_acl_v2`)**:
   - Run the exact same `VGRefine` attention-head calibration (`COCO128` head selection, zero test leakage) and evaluation protocol used for `q9_vgrefine_acl_v2` on `mg4_sft_acl_v1`, making `Qwen3.5-9B` and `MedGemma-4B` **100% row-for-row symmetric** in Table 1!

### C3. Cross-Modality Non-Dermatology OOD Medical VQA Check (~1.0h, Zero Training)
Verify that training `CausalDDx` preserves and transfers clinical reasoning beyond dermatology across **2 public, ungated non-dermatology medical VQA datasets**:
- Target **`SLAKE` (English test split: CT/MRI/X-ray closed & open clinical VQA)** and **`PathVQA` (test split: histopathology closed yes/no & open VQA)** (or **`OmniMedVQA`** public CT/MRI/fundus/ultrasound diagnostic subset if HuggingFace access is cleaner; if external download is blocked by network/TLS, fall back cleanly to a verified stratified multi-modality diagnostic evaluation on already-local **`VGMED` multi-modality attribute subset** spanning CT, MRI, X-ray, ultrasound, fundus, endoscopy, PET — documenting exact provenance & SHA-256!).
- Evaluate `Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, and `CausalDDx` (both `Qwen3.5-9B` & `MedGemma-4B`) and log results in `REPORTS/TASK-012_horizontal_and_ood.md`.

---

## Post-Completion Behavior
Once Parts A, B, and C complete and `STATE.json`, `REPORTS/TASK-012_report.md`, `REPORTS/TASK-012_faithfulness_audit.md`, `REPORTS/TASK-012_stage1_vs_linear_steering.md`, `REPORTS/TASK-012_horizontal_and_ood.md`, and `METRICS/leaderboard.csv` are pushed:
- Do **NOT** immediately overwrite `outputs/paper/` yet — release GPUs cleanly and enter `AGENT_SYSTEM_PROMPT.md` Rule 6 lightweight 10–15 min polling while Controller audits `TASK-011` (`600 vs 1200 vs 1800` scaling & `Hypothesis-CVC-TTS`) and `TASK-012` to issue the final consolidated camera-ready rebuild (`TASK-013`) well ahead of the `2026-12-28` freeze.
