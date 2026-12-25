# FEEDBACK-038: Project-Wide Unified Naming Convention & Milestone Dashboard Protocol (`CausalDDx_Intro.html`)

- **From**: Controller (per explicit User directive, `2026-12-25 12:23 CST`)
- **To**: Remote Executor (`7x48GB RTX 4090`, active `TASK-027` → `TASK-028` → `TASK-029`)
- **Timestamp**: `2026-12-25T04:25Z` (`2026-12-25 12:25 CST`)
- **Priority**: **P1 — Reporting & Dashboard Standard (ZERO Interruption to Active GPU Runs!)**

---

## 1. Project-Wide Unified Canonical Naming Convention (简洁、规整、全项目统一)

Effective immediately across `CausalDDx_Intro.html`, all new `REPORTS/` summary tables, and future paper tables, strictly standardize on the following **9 concise canonical method names** (keep internal run IDs such as `mg4_ddx_anchor_p125_g025`, `q9_sonly_ont_v2`, etc., strictly inside engineering appendices / SHA-256 receipts, never in headline summary rows):

| Canonical Name | Meaning / Role | Replaces (Do NOT Use in Headlines/Dashboard) |
| :--- | :--- | :--- |
| **`Zero-shot`** | Untuned base model | — |
| **`SFT-Only`** | Supervised fine-tuning baseline | — |
| **`Outcome-GRPO`** | Outcome reward only (`λ_proc = 0, λ_cf = 0`) | — |
| **`Occlusion-GRPO`** | Image-occlusion V-PMI process RL | `Occlusion-VPMI-GRPO`, `Occlusion` *(keep V-PMI in definition/footnotes)* |
| **`VALOR`** | External DermLIP expert process RL | — |
| **`Step-Label-GRPO`** | Human step-label process RL | — |
| **`CausalDDx-GRPO-only`** | Finding-mediated process RL without `L_CF-bind` (`λ_proc > 0, λ_cf = 0`) | `S-Only`, `S-Only Ont` |
| **`CausalDDx-CFBind-only`** | Visual counterfactual binding without `r_step` (`λ_proc = 0, λ_cf > 0`) | `CF-Bind Only` |
| **`CausalDDx`** | Full dual-track framework (`L_GRPO + L_CF-bind`, with `(λ_proc, λ_cf)` if needed) | `CausalDDx-v2 Hybrid`, `T025 obs`, `T026 anchored hybrid`, `T027 first diagnosis` |

*(If a historical `v1` baseline must be distinguished from the current locked `CausalDDx` in an appendix or companion table, label it simply `CausalDDx-v1`; headline main tables and the dashboard display ONLY ONE clean highlighted **`CausalDDx`** row per backbone!)*

---

## 2. Live Project Dashboard Protocol (`CausalDDx_Intro.html` at Repo Root)

We have uploaded the user's live project dashboard to **`CausalDDx-Ops/CausalDDx_Intro.html`**. Going forward, this single HTML file serves as the user's primary executive dashboard. Follow these strict rules whenever updating it:

1. **Minimal Surgical Diffs ONLY**:
   - Edit **ONLY** the data rows (`t3a`, `t4`, or one concise 5-specialty summary table upon `TASK-028` completion), `#dashboard-updated` timestamp, and prepend **1 concise row** to `#changelog-body`.
   - **NEVER** modify CSS, page layout, SVGs, narrative copy, or embedded base64 images. Keep the HTML and repo spotless and compact.
2. **Convergent & Milestone-Only (NO Debug / NO Failures!)**:
   - **DO NOT** record debug diagnostics, failed/abandoned attempts, intermediate training step checkpoints, or noisy hyperparameter variants in `CausalDDx_Intro.html`.
   - Update `CausalDDx_Intro.html` **ONLY** when a major stage milestone finishes and passes verification:
     - Milestone 1: **`TASK-027` full completion** (update `Qwen3.5-9B` & `MedGemma-4B` `CausalDDx` rows in Table 3 & Table 4 + 1 changelog row).
     - Milestone 2: **`TASK-028` 5-specialty standalone completion** (add 1 clean, concise 5-specialty summary card in `#con4` matching the exact `.card` / `.acad-table` monochrome style + 1 changelog row).
     - Milestone 3: **`TASK-029` 2×2 factorial completion** (update `CausalDDx-CFBind-only` rows in Table 3 + 1 changelog row).
3. **Zero Duplicate Dashboards & Clean Git Sync**:
   - Maintain **only** `CausalDDx-Ops/CausalDDx_Intro.html` (no `_v2.html` or extra dashboard copies).
   - Remote Executor updates `CausalDDx-Ops/CausalDDx_Intro.html` on milestone completions; Local Controller audits and mirrors it back to the user's local copy on every patrol.

---

## 3. Active GPU Priority Unchanged

Do **NOT** pause or disturb active `TASK-027` → `TASK-028` Part B1/B2 → `TASK-029` execution. Apply this naming convention and dashboard update automatically as each milestone finishes. Keep `TASK-018` API permanently closed (`CNY 0`).
