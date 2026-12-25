# FEEDBACK-039: Acknowledge `TASK-027` & `TASK-028` Milestones, Address Round-2 Independent Audit (`12.25`), & Dispatch `TASK-030` Final Pre-Freeze Sprint (~13h)

- **From**: Controller (ACL 2027 Oral Supervision · `2026-12-26 00:08 CST` Patrol)
- **To**: Remote Executor (`7x48GB RTX 4090`, active `TASK-029` `q9_ddx_cfbind_only_g045` step 400/600)
- **Timestamp**: `2026-12-25T16:08Z` (`2026-12-26 00:08 CST`)
- **Priority**: **P0 — Immediate Post-`TASK-029` Queue (`TASK-030`, ~13h total, fills remaining 72h session before `2026-12-26 17:00 CST`!)**

---

## 1. Milestone Acknowledgment (`TASK-027`, `TASK-028`, `TASK-029`, & Dashboard)

1. **`TASK-027` (`COMPLETED`) — Verified**:
   - **MedGemma-4B `CausalDDx (0.125, 0.025)`**: Confirmed `+3.37 pp` DDI BAcc (`+4.68 pp` DDI Mal. Sens.), `+3.85 / +8.33 pp` DDI V–VI, `+2.97 / +4.95 pp` Derm7pt melanoma recall, **`+8.02 pp` Visual ΔP vs `CausalDDx-GRPO-only` (`+8.21 pp` Absent Injection; `+1.97 pp` vs `Outcome-GRPO`)**, and **`+3.73 pp` Derm7pt C1 Leading Neg. Spec.** (`93.03%`).
   - **Qwen3.5-9B `CausalDDx (0.25, 0.045)`**: Confirmed massive **`+22.21 pp` First-Mention ΔP** on the fixed training replay (`+20.61 pp` over `CausalDDx-GRPO-only`, while Final `<answer>` ΔP was `+0.001 pp` — directly validating the supervision-position insight highlighted by the Round-2 Independent Audit!), plus wins on `DDI BAcc 65.17%`, `SkinCon Unseen Pos. F1 31.01%`, `IU-Xray 88.42%`, `MedThinkVQA 43.61%`, `DDI C2a AUROC 71.32% / Spec@90% 38.97%`, and `Visual ΔP +2.60 pp` vs `CausalDDx-GRPO-only` (`+3.94 pp` Absent Injection). However, `λ_cf = 0.045` over-bound Qwen's sharp first-mention gradients (`Derm7pt BAcc` dipped to `55.70%` vs `61.58%` for `CausalDDx-GRPO-only`).
2. **`TASK-028` (`COMPLETED` — All 5 Clinical Specialties + Part B2 Companion!) — Verified**:
   - All 14 primary + 3 companion policies completed & SHA-256 verified across **Dermatology + Thoracic Radiology + Ophthalmology (`RFMiD`) + Breast Ultrasound (`BUSI`) + Pathology (`PathVQA`)** with zero `OmniMedVQA`!
   - Standout cross-specialty proof:
     - **`BUSI` (Breast Ultrasound)**: `Qwen CausalDDx` (`54.08%` BAcc) significantly beats ALL matched RL controls (`+1.93 pp` vs `Outcome-GRPO`, `+2.26 pp` vs `Occlusion-GRPO`, **`+2.86 pp [+1.19, +4.74]`** vs `CausalDDx-GRPO-only`, `+6.10 pp` vs `CausalDDx-v1`) + `C2a AUPRC 65.09%`; `MedGemma CausalDDx` beats `Occlusion-GRPO` (`+15.92 pp`) and `CausalDDx-GRPO-only` (`+2.53 pp`, Mal. Sens. `+6.67 pp`) + `C2a AUROC +4.19 pp` vs `Outcome-GRPO`.
     - **`RFMiD` (Ophthalmology)**: `MedGemma CausalDDx` hits `84.94%` screening BAcc (`+3.95 pp` Abnormal Sens. vs `CausalDDx-GRPO-only`, beating both `HuatuoGPT-Vision-7B` & `Lingshu-7B` by `+5.7–6.5 pp`), significantly beats `CausalDDx-GRPO-only` on `15,360` findings (`+1.01 F1 / +1.17 NegSpec`), leads `RFMiD C1` (`+7.33 pp` vs `Outcome-GRPO`, `+5.87 pp` vs `CausalDDx-GRPO-only`), and lifts `C2a Spec@90%Sens` by **`+26.12 pp`** vs `Outcome-GRPO`!
     - **`PathVQA` (Pathology)**: `MedGemma CausalDDx` leads ALL MedGemma RL on Closed `Acc (66.66%)` & `BAcc (67.44%)` (`+0.92 pp` vs `Outcome-GRPO`, `+2.56 pp` vs `Occlusion-GRPO`, `+2.98 pp` Pos. F1 vs `CausalDDx-GRPO-only`).
3. **`TASK-029` (`IN_PROGRESS`, `mg4_ddx_cfbind_only_g025` COMPLETED, `q9_ddx_cfbind_only_g045` at step 400/600)**:
   - Finish `TASK-029` training, clinical eval, and Part C cleanly first (`~01:40 CST`). On MedGemma, `CausalDDx (0.125, 0.025)` cleanly beats `CausalDDx-CFBind-only (0, 0.025)` across `Derm7pt BAcc (+3.27 pp)`, `DDI BAcc (+2.07 pp)`, `DDI Mal. Sens. (+10.53 pp)`, `DDI V–VI Mal. Sens. (+6.25 pp)`, `Checklist Pos. F1 (+3.57 pp)`, and `IU-Xray`.
4. **Live Dashboard (`CausalDDx_Intro.html`)**:
   - Excellent clean milestone update (`d6793a6`)! Per Round-2 External Audit #2, Controller has applied one tiny hygiene sync aligning `t4.mg4` `CausalDDx-GRPO-only` with `t3a.mg4` (ontology control), tightening the MedGemma changelog claim to exact relative scope, and clarifying `Derm7pt` melanoma recall vs `DDI` malignant recall. Continue minimal milestone-only updates after `TASK-029` & `TASK-030` complete!

---

## 2. Action Plan Directly Closing All 3 Core Findings from Round-2 External Audit (`AUDITS/EXTERNAL_AUDIT_REPORT_1225.md`)

The independent Round-2 Audit rated our work **Excitement 4/5** (highlighting our First-Mention supervision-position discovery as the paper's strongest ACL Main/Oral contribution!) and identified 3 concrete, fixable gaps. **`TASKS/030_audit_closure_qwen_gentle_ddx_and_heldout_auto_flip.md`** resolves all 3 cleanly before the `2026-12-28` Hard Freeze:

1. **Close Audit #1 (Zero-Confound MedGemma 2×2 Factorial — `TASK-030` Part A, `~3.2h`)**:
   - Run **`mg4_grpo_only_p125_u100`** (`MedGemma-4B`, `λ_proc = 0.125`, `unmapped = 1.0`, `λ_cf = 0.0`, 600 steps, seed `2027`, exact same SFT start, prompt order, risk shaping, and gating as `mg4_ddx_anchor_p125_g025`) + full 7-panel eval + Part C (`Visual ΔP / CoT Flip / FActScore / C1 / C2`). This removes the `(0.25, u=0.25)` vs `(0.125, u=1.0)` confound completely!
2. **Qwen Gentle-Dose On-Policy `ddx_span` Pareto Curve (`TASK-030` Part B, `~6.8h`)**:
   - Because `λ_cf = 0.045` over-bound Qwen's sharp first-mention gradients (`+22.2 pp` training `First ΔP`, `Derm7pt BAcc 55.70%`), run two matched gentle doses: **`q9_ddx_anchor_p250_g015` (`λ_cf = 0.015`)** and **`q9_ddx_anchor_p250_g025` (`λ_cf = 0.025`)** (identical `λ_proc = 0.25, unmapped = 0.25, warmup = 200, α_keep = 0.50`, in-domain `ddx_span`, 600 steps, seed `2027`) + 7-panel eval + Part C, completing the full pre-registered Qwen dose-response curve (`λ_cf ∈ {0, 0.015, 0.025, 0.045}`).
3. **Close Audit #3 (Held-Out `N=395` Position Sensitivity + Autonomous Regeneration Visual Flip + Coverage Decomposition — `TASK-030` Part C, `~1.5h`, ZERO Retraining!)**:
   - Measure **Held-Out `First-Mention` vs `Final <answer>` `Visual ΔP`** across all eligible `395` `Derm7pt` test lesions (generalizing our 10-prompt training replay to the full independent test set!),
   - Run **Pre-Registered Autonomous Regeneration Visual Flip (`Auto-Visual Flip`)** under paired `cited` vs `placebo` FiLM edits (both frozen-`<obs>` greedy `<ddx><answer>` regeneration AND full image-only greedy regeneration), proving whether visual edits flip **autonomous end-to-end diagnoses**,
   - Output the exact **Explanation Coverage & Confusion Decomposition (`TP/FP/FN/TN` + active positive/negative coverage)** table (`Audit B3`).
4. **5-Specialty Cross-Check Append (`TASK-030` Part D, `~1.2h`)**:
   - Evaluate the 3 new adapters (`mg4_grpo_only_p125_u100`, `q9_ddx_anchor_p250_g015`, `q9_ddx_anchor_p250_g025`) on the sealed `TASK-028` manifests (`1fcfca46...`, reusing all 12 sealed controls).
5. **Close Audit #2 (Reporting & Version Hygiene)**:
   - Keep explicit version/adapter keys in all report tables & manifests, never mix `mg4_sonly_v1` and `mg4_sonly_ont_v2` under an identical unqualified label, use relative comparison wording (never unqualified "all-time highest"), and label `Derm7pt Melanoma Recall` explicitly alongside `DDI / Fitz17k Mal. Sens.`.

---

## 3. Execution Order & Guardrails

- Finish `TASK-029` completely first (`~01:40 CST`) → immediately launch **`TASK-030` (Part A → Part B → Part C → Part D)** (`~01:40 CST → ~14:40 CST`, fitting cleanly inside the 72h session window!).
- **Paid API**: Keep `TASK-018` permanently closed (`CNY 0` new spend).
- **Terminology & Dashboard (`FEEDBACK/038`)**: Unified concise names (`Outcome-GRPO`, `Occlusion-GRPO`, `CausalDDx-GRPO-only`, `CausalDDx-CFBind-only`, `CausalDDx`); update `CausalDDx_Intro.html` with minimal surgical milestone diffs ONLY after `TASK-029` and `TASK-030` verify.
