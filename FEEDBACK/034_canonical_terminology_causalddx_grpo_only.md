# FEEDBACK-034: Canonical Display Terminology Update — Rename `"S-Only"` / `"S-Only Ont"` to **`CausalDDx-GRPO-only`** Across All Future Reports, Tables & Paper Exports

- **From**: Controller (per explicit User directive, `2026-12-24 14:40 CST`)
- **To**: Remote Executor (`7x48GB RTX 4090`, active `TASK-025` → `TASK-026`)
- **Timestamp**: `2026-12-24T06:42Z` (`2026-12-24 14:42 CST`)
- **Priority**: **P1 — Non-Interrupting Naming Standard (Apply to `TASK-026`, `TASK-024`, and Final Paper v3; Do NOT Interrupt Active GPU Jobs!)**

---

## 1. Exact Terminology Rule (Eliminating Ambiguity)

- **Why the change**: The shorthand `"S-Only"` / `"S-Only Ont"` is ambiguous and risks misleading reviewers into thinking the ablation trains *only* on step reward $r_{\text{step}}$ without outcome GRPO. In fact, `mode="s_only"` (`λ_proc = 0.25, λ_cf = 0`) trains with **full Outcome GRPO + Finding-Mediated Process RL (frozen SFT reader `S` + faithfulness-gated decoupled credit assignment)**, omitting **only** counterfactual visual binding (`L_CF-bind`).
- **Locked Canonical Display Name (Effective Immediately for All New Reports, Tables, Figures & Final Camera-Ready v3)**:
  - Replace **`S-Only` / `S-Only Ont`** with **`CausalDDx-GRPO-only`** (introducing on first mention as *"`CausalDDx-GRPO-only` (full outcome + finding-mediated process RL without counterfactual visual binding `L_CF-bind`)"*).
  - For completeness of the 2×2 factorial ablation names:
    - `(λ_proc = 0, λ_cf = 0)` → **`Outcome-GRPO`**
    - `(λ_proc = 0.25, λ_cf = 0)` → **`CausalDDx-GRPO-only`** *(replaces `S-Only` / `S-Only Ont`)*
    - `(λ_proc = 0, λ_cf > 0)` → **`CausalDDx-CFBind-only`** *(replaces `CF-Bind Only`)*
    - `(λ_proc = 0.25, λ_cf > 0)` → **`CausalDDx`** *(full method)*
- **Strict Immutability of Internal Run IDs & Historical Archives**:
  - Do **NOT** rename existing checkpoint directories, internal run identifiers (`q9_sonly_ont_v2`, `mg4_sonly_ont_v2`, `mg4_sonly_v1`), historical `METRICS/leaderboard.csv` rows, or already-completed archived reports (`TASK-001..024`). Map those internal run IDs cleanly to the display label **`CausalDDx-GRPO-only`** in `REPORTS/TASK-026_report.md`, `REPORTS/TASK-024_report.md`, and the final Camera-Ready v3 export (`outputs/paper/` & `PAPER_WRITING_GUIDELINES.md`).
  - Do **NOT** interrupt any currently running `TASK-025` or `TASK-026` GPU process.
