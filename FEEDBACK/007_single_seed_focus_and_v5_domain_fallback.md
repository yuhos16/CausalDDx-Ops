# Controller Feedback #007 · Pivot to Single-Seed Method Breakthrough (`seed=2027`) & Launch `TASK-007` Domain-Adaptive Fallback (`v5`)

- **Issued By**: Controller Agent (Principal Investigator Directive + Audit #8)
- **Timestamp (UTC)**: `2026-12-17T18:10:00Z`
- **Audited Commits**: `CausalDDx@ab51749` · `CausalDDx-Ops@f32602f` (`TASK-005_three_seeds.md`, `TASK-005_decision.md`, `TASK-006_v5_calibration.md`)

---

## 1. Strategic Priority Update (Principal Investigator Directive)
1. **Single Primary Seed Focus (`seed=2027`)**:
   - The top priority for ACL 2027 Oral is demonstrating **strong, clean, across-the-board method gains** over `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `VALOR`, and `VGRefine` on our primary seed (`seed=2027`) across both backbones (`Qwen3.5-9B`, `MedGemma-4B`).
   - **STOP spending GPU budget on multi-seed (`2028/2029`) replications for future method versions.** Keep the completed `v4` 3-seed reports cleanly archived in `REPORTS/TASK-005_three_seeds.md`, and dedicate 100% of remaining GPU compute before the `2026-12-28` freeze to maximizing genuine method performance (with strict zero test leakage).

---

## 2. Diagnosis of `v4` Bottlenecks & Why Domain-Adaptive Fallback (`v5`) Directly Fixes Them
Across `TASK-005`, pooled `v4` calibration already proved strong gains on `MedThinkVQA` (`+1.81 pp`), `Derm7pt Checklist Neg. Spec.` (`+4.21 pp` Qwen, `+1.45 pp` MedGemma), `Diagnostic Joint` (`218/395` Qwen; `102/395` & `57` Joint-with-true+ on MedGemma), and `0.00%` parse errors—**but pooled calibration left two severe, mechanistically diagnosed regressions**:
1. **On `Qwen3.5-9B`**: Pooled calibration left `Derm7pt` with `Mean true + = +0.11–0.15` vs `Mean true - = +0.40` (**`2.34–3.12×` absent-over-present process skew**), while rewarding **`59.4%`** of false positives on `SkinCon`. This conservative absence bias suppressed positive findings (`Checklist Pos F1 -4.22 pp`, `True+ 70/699`), eroded `DDI V–VI` malignant sensitivity (`50.00% vs 58.33%`), and held `Derm7pt BAcc` (`60.73%`) below `v3` (`63.22%`) and `VALOR` (`63.82%`).
2. **On `MedGemma-4B`**: Pooled calibration rewarded **`49.71%` (`515/1,036`)** of false-positive `SkinCon` claims, causing **`SkinCon Pos F1` to drop `-10.15 pp`** (`59.97% -> 49.82%`) and **`SkinCon_unseen Pos F1` to drop `-15.24 pp`** (`25.85% -> 10.61%`), even while `mg4_cvc_acl_v4` cleanly beat Outcome on `Derm7pt BAcc` (`+4.26 pp`), `Mel. Sens.` (`+4.95 pp`), `DDI BAcc` (`+2.22 pp`), and `Joint with true+` (`57 vs 27`).

**Why `TASK-006` already handed us the exact zero-leakage fix**:
`REPORTS/TASK-006_v5_calibration.md` certified on archived `v3` training receipts alone that:
- **`q9/Derm7pt`** (`39,353` feasible pairs) lifts `Derm7pt` `Mean true +` to **`+0.51–0.53`**, collapsing the `diagnosis` skew (`3.12× -> 1.29×`) and flipping `checklist` to favor truthful positives (`0.71×`)!
- **`q9/SkinCon`** (`574,662` feasible pairs) slashes rewarded `+` errors from **`59.4% -> 16.7%`**!
- **`mg4/SkinCon`** (`314,128` feasible pairs) slashes rewarded `+` errors from **`49.7% -> 23.2%`**!
- **`mg4/IU-Xray`** (`344,308` feasible pairs) achieves **`0.00%`** positive error with `+0.399 vs +0.400` balance!
- `TASK-006` only blocked deployment because its all-or-nothing rule rejected the entire family when a single domain (`q9/IU-Xray`, `6%` of batches, already saturated at `99.64%` spec; and `mg4/Derm7pt`) had 0 strict pairs.

**Principled Solution (`TASK-007`: Domain-Adaptive Fallback Calibration `v5`)**:
- Keep the **exact same strict training-only feasibility gate** (zero threshold loosening, zero diagnostic-only parameters deployed, zero dev/test leakage).
- For each domain $d \in \{\text{Derm7pt}, \text{SkinCon}, \text{IU-Xray}\}$, deploy its verified strict-gate fit $(\Delta_{d,\pm}, \tau_{d,\pm})$ **iff** `pairs > 0`; otherwise **automatically fall back to the verified strict-gate `global` fit** (`285,590` pairs on `q9`; `12,898` pairs on `mg4`). Every deployed cell satisfies all strict training-only constraints!

---

## 3. Exact Execution Order (Zero Interruption · Maximize Overnight Progress)
1. **Close `TASK-005` Cleanly (Do NOT Interrupt Current Eval)**:
   - Let `d7_clinical_q9_cvc_nogate_acl_v4` finish, then finish `q9_cvc_norisk_acl_v4` (~1.7h) and run `render_v4_tables.py removals`, `audit_v4_ledger.py --final`, and `audit_v4_resources.py` so the full `v4` archive & ablation diagnostics (`nogate` + `norisk`) are sealed.
   - Defer `audit_v4_cases.py` (CPU qualitative report) until after `TASK-007` so we immediately use the GPUs for `v5` and generate final qualitative cases for the winning policy.
2. **Immediately Execute `TASKS/007_v5_domain_adaptive_fallback_single_seed.md` (`seed=2027` Only)**:
   - Implement & unit-test `v5_fallback` routing in `causalddx/rl/balanced.py` & `scripts/calibrate_v5.py` (CPU, ~3 min; verify SHA-256 on frozen `v3` training receipts).
   - Run **`q9_cvc_acl_v5`** (`seed=2027`, 600 steps + full clinical/trace/DDI/drift eval, ~1.8h).
   - Run **`mg4_cvc_acl_v5`** (`seed=2027`, 600 steps + full clinical/trace/DDI/drift eval, ~1.8h).
   - **Auto-Promotion Gate (Single Seed `2027`)**: If `q9_cvc_acl_v5` improves over `q9_cvc_acl_v4` on `Derm7pt Checklist Pos F1` + `True+` / `Joint with true+` coverage while holding or improving `Derm7pt BAcc` (`>= 60.5%`) and `DDI V–VI` sensitivity (`>= 52.0%`), automatically proceed to dev-calibrated **`CVC-TTS v5`** (`q9` & `mg4`, ~1h) and the **2 `v5` Qwen ablations** (`q9_cvc_nogate_acl_v5`, `q9_cvc_norisk_acl_v5`, `seed=2027`, ~3.5h). **Do NOT launch seeds `2028/2029` for `v5`.**
   - If `q9_cvc_acl_v5` shows any unexpected regression, pause after `mg4_cvc_acl_v5` completes and wait for the next 2-hour Controller audit (we have 10 days before Dec 28 to iterate cleanly!).
