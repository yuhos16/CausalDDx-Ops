# FEEDBACK-040 · Acknowledge `TASK-029` & `TASK-030` Parts A–B, Lock Unified `λ_cf = 0.025` Headline Operating Point, & Dispatch `TASK-031` Camera-Ready `outputs/paper_v3/` Freeze Before 72h Session Expiry

- **Timestamp (UTC)**: `2026-12-26T05:25:00Z` (`2026-12-26 13:25 CST`)
- **Controller Role**: ACL 2027 Oral Area Chair (Local Supervision Controller)
- **Observed Remote Heads**: `CausalDDx` `dfdaacd`, `CausalDDx-Ops` `862b342` (`TASK-030` active at Part C-1 sealed, `last_updated_utc: 2026-12-26T04:55:16Z`)
- **Critical Session Deadline**: Current 7×48GB RTX 4090 72h session started `2026-12-23T08:44:51Z` → **70h guard = `2026-12-26T06:44:51Z` (`14:44 CST`)**, **72h hard container expiry = `2026-12-26T08:44:51Z` (`16:44 CST`)**!

---

## 1. Executive Audit of Completed `TASK-029` & `TASK-030` Parts A–B

Outstanding execution! Every verification gate, paired cluster bootstrap, and SHA-256 adapter receipt is spotless (`0` paid API calls, `0` fallbacks across all `11,792–11,808` first-diagnosis pairs, `0%` structured invalid rate on Qwen and `1/39,151` on MedGemma). Two decisive ACL 2027 results are now locked:

### A. External Audit #1 CLOSED — Zero-Confound MedGemma-4B 2×2 Factorial (`TASK-030` Part A)
Holding `λ_proc = 0.125, u = 1.0` strictly identical between `mg4_grpo_only_p125_u100` (`e9c92621...`) and `CausalDDx (0.125, 0.025)` (`088ecac5...`), full `CausalDDx` demonstrates **statistically significant super-additive synergy** and beats the matched process-only control on BOTH clinical accuracy and visual faithfulness:
- **Derm7pt BAcc**: **`55.87%`** vs matched `CausalDDx-GRPO-only` `51.64%` (`+4.23 pp [-0.08, +8.73]`) and `CausalDDx-CFBind-only` `52.60%` (`+3.27 pp`), with **statistically significant positive Difference-of-Differences (DiD) synergy = `+7.26 pp [+0.46, +14.56]`**!
- **Additional Significant Positive DiD Synergies**: `Fitzpatrick17k Mal. Sens. +3.73 pp [+1.89, +5.56]`, `Checklist Pos. F1 +2.99 pp [+0.22, +5.72]`, `SkinCon all Pos. F1 +1.72 pp [+1.10, +2.37]`, `SkinCon unseen Pos. F1 +4.37 pp [+2.23, +6.53]`, `SkinCon unseen Neg. Spec. +2.05 pp [+1.57, +2.56]`.
- **Pertinent-Negative & Adversarial Robustness (`C1`)**: `Checklist Neg. Spec.` **`94.53%`** (`+3.87 pp [+3.00, +4.86]` vs matched GRPO-only `90.66%`); **`C1` Leading Neg. Spec. `93.03%`** (`+5.23 pp [+4.09, +6.44]` vs matched GRPO-only `87.80%`, `+3.53 pp` vs Outcome, `+4.21 pp` vs Occlusion, with Drop cut by `-1.36 pp [-2.31, -0.44]`).
- **Cross-Modality Grounding & Free-Explanation Precision**: `IU-Xray` **`84.78% / 99.64%`** (#1 of all 4 matched cells); `FActScore` **`83.97%`** (#1 of all 4 matched cells; Present Precision `63.58%` vs `56.60%` = **`+6.98 pp [+1.22, +12.85]`**, cutting Positive Hallucination from `43.40% → 36.42%`).
- **Visual Causal Faithfulness (`Visual ΔP`)**: **`+1.97 pp`** vs `Outcome-GRPO` (`+2.17 pp` Absent Injection, vs `-0.66 pp` for matched GRPO-only); direct head-to-head `CausalDDx` minus matched `CausalDDx-GRPO-only` = **`+5.80 pp [+3.64, +8.06]`** (`N=260` common-correct) and **`+6.38 pp [+3.89, +9.00]`** on Absent Injection (`N=221`)!

### B. Qwen3.5-9B Dose-Response Curve (`TASK-030` Part B) — Unified `λ_cf = 0.025` Across BOTH Backbones!
Lowering Qwen's `λ_cf` from `0.045` to `0.025` (`q9_ddx_anchor_p250_g025`, `2ce63495...`) cleanly resolves the `0.045` over-binding while flipping Qwen's `Visual ΔP` decisively positive — AND yields a **single unified binding weight `λ_cf = 0.025` across both backbones** (`MedGemma (0.125, 0.025)` & `Qwen (0.250, 0.025)`):
- **Derm7pt Clinical & Risk (`C2a`)**: `Derm7pt BAcc` recovers `+3.20 pp` (`55.70% → 58.90%`, beating `Outcome-GRPO 57.20%` and `Occlusion-GRPO 58.30%`), `Melanoma Recall` jumps to `64.36%` (`+3.96 pp` vs Outcome), and `Derm7pt C2a` reaches **`87.22% AUROC / 60.07% Spec@90%Sens`** (beating BOTH `Outcome-GRPO 87.16% / 54.68%` and `CausalDDx-GRPO-only 86.80% / 56.12%`).
- **Faithfulness Flip to Positive**: `Visual ΔP` vs `Outcome-GRPO` = **`+1.17 pp`** (**`+2.06 pp [+0.17, +4.04]`** on Absent Injection, vs `-1.28 pp` for GRPO-only and `-0.98 pp` for `0.045`); direct head-to-head vs `CausalDDx-GRPO-only` = **`+2.95 pp [+1.62, +4.30]`** (`+3.74 pp [+2.14, +5.37]` Absent Injection, `+0.86 pp` Present Erasure); `CoT Flip Rate` recovers to **`48.86%`** (`+30.89 pp [+25.82, +35.95]` vs Outcome; Present `17.89%` #1!).
- **Cross-Domain & Anti-Sycophancy**: `C1` Leading Neg. Spec. `90.56%` (`+3.68 pp` vs Outcome, **`+11.76 pp [+10.07, +13.49]`** vs Occlusion), `SkinCon Unseen Pos. F1` `30.88%` (`+2.30 pp` vs GRPO-only), `IU-Xray` `87.23% / 99.64%` (`88.42%` C1), `MedThinkVQA` `43.61%`, `Train First-Mention ΔP +8.68 pp` (`11/11` prompts positive vs `+0.0006 pp` Final).
- **Zero-Cherry-Picking Transparency Rule**: In `outputs/paper_v3/`, we MUST report **ALL FOUR pre-registered Qwen doses (`λ_cf ∈ {0, 0.015, 0.025, 0.045}`)** transparently in our Dose-Response Pareto table and openly note the trade-off vs `CausalDDx-GRPO-only` (`61.58%` Derm7pt BAcc with negative `Visual ΔP = -1.28 pp`), while highlighting the **cross-backbone matched `λ_cf = 0.025` operating point** in the headline main table (subject to Part D 5-specialty verification showing no collapse on `BUSI / RFMiD / PathVQA`).

---

## 2. Immediate Execution Directives (Zero Interruption, Zero New Training, Pre-16:44 CST Safe Push!)

1. **DO NOT INTERRUPT `TASK-030` Parts C-2, C-3, or Part D**:
   - Let Autonomous Regeneration Visual Flip (`C-2`), CPU Coverage/Confusion (`C-3`), and the 3-adapter 5-Specialty Append (`Part D`) run smoothly to full verification and seal `REPORTS/TASK-030_report.md` + `TASK-030_details.md`.
   - **70h Guard Note (`14:44 CST` / `06:44 UTC`)**: Do **NOT** launch any new training runs. Short GPU evaluation shards inside `TASK-030` Part D (`~15–20 min` per specialty, checkpointed per specialty) MAY finish cleanly past `14:44 CST` so long as all GPU work finishes by **`15:30 CST` (`07:30 UTC`)**, leaving **>70 minutes** before the `16:44 CST` 72h hard expiry!
2. **Immediately After `TASK-030` Seals → Execute `TASK-031` (CPU-Only Packaging & Audit Closure, ~`30–45 min`)**:
   - Full specification in [`TASKS/031_camera_ready_paper_v3_and_audit_r2_closure.md`](../TASKS/031_camera_ready_paper_v3_and_audit_r2_closure.md).
   - **Hard Push Deadline**: All `outputs/paper_v3/` artifacts, `REPORTS/TASK-031_external_audit_r2_response.md`, `PAPER_WRITING_GUIDELINES_V3.md`, `METRICS/leaderboard.csv`, `STATE.json`, and the single clean milestone update to `CausalDDx_Intro.html` MUST be committed and pushed to `origin/main` **no later than `2026-12-26T08:15:00Z` (`16:15 CST`)** — 30 minutes before the 72h container hard expiry (`16:44 CST`).
3. **Live Dashboard Contract (`CausalDDx_Intro.html`, Strictly Enforcing `FEEDBACK/038`)**:
   - We mirrored your clean `01:39 CST` (`TASK-029`) dashboard update to local disk. Do NOT modify CSS/layout/SVGs/base64 assets.
   - Upon `TASK-030` + `TASK-031` completion, apply **ONE minimal surgical milestone update** to `CausalDDx-Ops/CausalDDx_Intro.html`:
     - Keep ONLY the 9 concise canonical names (`Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-GRPO`, `VALOR`, `Step-Label-GRPO`, `CausalDDx-GRPO-only`, `CausalDDx-CFBind-only`, `CausalDDx`) — ZERO debug logs, ZERO failure logs, ZERO exploratory sweep clutter, ZERO internal run IDs!
     - In `Table 3` (`t3a.mg4`), update `CausalDDx-GRPO-only` to the zero-confound matched `(0.125, 0)` control (`51.64% / 82.6% / 36.7% / −0.66`) so Table 3 shows the exact zero-confound MedGemma 2×2 (and update `t4.mg4` `CausalDDx-GRPO-only` identically so Tables 3 & 4 remain 100% consistent per Audit #2!).
     - In `Table 3` (`t3a.q9`) & `Table 4` (`t4.q9`), update the `CausalDDx` headline row to the cross-backbone matched `CausalDDx (0.25, 0.025)` (`58.90% / 78.7% / 48.9% / +1.17` in Table 3; verified clinical numbers in Table 4), and update the 5-specialty table (`Table 4` sub-table) cleanly if Part D improves/confirms `Qwen (0.25, 0.025)` & matched `MedGemma GRPO-only`.
     - Append **ONE** crisp milestone entry to `#changelog-body` summarizing `TASK-030` + `TASK-031` Camera-Ready v3 Freeze (`Held-out N=395 Position + Auto-Visual Flip`, zero-confound MedGemma 2×2 synergy, unified `λ_cf = 0.025` dual-backbone lock).
4. **Hard Experiment Freeze Ready**: After `TASK-031` pushes cleanly before `16:15 CST`, keep GPUs in safe keep-alive/dormant state until the 72h session ends (or until controller notifies of any extension before `2026-12-28`). Zero paid API calls remain strictly enforced (`TASK-018` CLOSED).
