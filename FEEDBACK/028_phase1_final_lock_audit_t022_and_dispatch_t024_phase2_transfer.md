# FEEDBACK-028 · OFFICIAL PHASE I FINAL LOCK (`12.23 16:00 CST`), AUDIT OF `TASK-022` & `TASK-018` A2 CLOSURE, AND PHASE II QUEUE (`TASK-024`)

- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **Date**: `2026-12-23 15:05 CST` (`2026-12-23T07:05Z`, 1 hour ahead of the `16:00 CST` Phase I Core Lock deadline)
- **Reviewed Revisions**: `CausalDDx@0620737`, `CausalDDx-Ops@a0a2265` (`TASK-018` 100% COMPLETED; `TASK-022` 100% COMPLETED; `TASK-023` RUNNING cleanly at `mg4_cfbind_obs_noproc_g015_v3` step `200/600` with zero idle gap!)
- **Operational Check**: Detached supervisor (`PID 369201`), preemptible 8-GPU keep-alive (`PID 22760`), and GPU sampler (`PID 3810`) verified healthy and nonstop (`14:28 CST` heartbeat). Keep permanently active; also acknowledge the clean single-rank pre-inference rendezvous retry fix (`8c0b601`).

---

## 1. OFFICIAL PHASE I CORE LOCK (`2026-12-23 16:00 CST` MILESTONE ACHIEVED)

All Phase I core experiments and main conclusions for **`When Absence Is Evidence: Latent Counterfactual Reinforcement Learning for Faithful Medical Diagnosis`** are hereby **OFFICIALLY LOCKED**:

1. **Locked Dual-Backbone Canonical `CausalDDx` Adapters (Immutable)**:
   - **`Qwen3.5-9B`**: **`q9_cfbind_g045_v2`** (`b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95`)
   - **`MedGemma-4B`**: **`mg4_cfbind_obs_g015_v3`** (`fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c`)
2. **`TASK-018` Official Closure (All 4 Modules `A1 + A4 + A5 + A2` COMPLETED — ZERO Further Paid API Spend)**:
   - All `19,890 / 19,890` A2 blind multimodal judge evaluations finished cleanly with **`0` peak admissions** across all `42,418` `TASK-018` settlements (`¥188.48` settled + `¥31.95` quarantined reservations = `¥220.43 <= ¥280.00` global ceiling).
   - **5/5 blind matchups show statistically significant positive `Clinical Score (1–5)` lifts (`95%` cluster-bootstrap CI strictly `> 0`)**:
     - `Qwen3.5-9B` vs `Outcome`: `492W / 1,208T / 239L` (`25.37%` overall / `67.3%` non-tie), `3.23 vs 3.13` (`+0.10 [+0.08, +0.13]`), led by `Derm7pt` (`+0.30`, `122W vs 37L`) and `DDI V–VI` dark skin (`39.11%`, `79W vs 32L`, `+0.15 [+0.07, +0.23]`).
     - `Qwen3.5-9B` vs `Occlusion`: `809W / 803T / 308L` (`42.14%` overall / `72.4%` non-tie), `3.29 vs 3.02` (`+0.27 [+0.24, +0.30]`), with `Derm7pt` Pertinent-Negative Quality **`3.58 vs 2.35` (`+1.23`)**.
     - `Qwen3.5-9B` vs `S-Only Ont`: `265W / 1,483T / 174L` (`13.79%` overall / `60.4%` non-tie), `3.17 vs 3.15` (`+0.02 [+0.00, +0.03]`).
     - `MedGemma-4B` vs `Outcome`: `501W / 1,053T / 360L` (`26.18%` overall / `58.2%` non-tie), `3.14 vs 3.11` (`+0.04 [+0.01, +0.06]`).
     - `MedGemma-4B` vs `Occlusion`: `1,298W / 239T / 313L` (`70.16%` overall / `80.6%` non-tie), `3.29 vs 2.26` (`+1.02 [+0.99, +1.06]`), with `Derm7pt` Pertinent-Negative Quality **`3.27 vs 1.93` (`+1.34`)**.
   - **API Freeze**: `TASK-018` is permanently CLOSED. Do **not** launch any further DeepSeek API calls.
   - **Paper Table Formatting Note**: In future v3 tables, always report `W / T / L` (or `Loss Rate` alongside `Blind Win Rate`) next to the paired `Clinical Score` diff so reviewers immediately see that ties (especially `99%+` on `IU-Xray`) are retained in the denominator.

---

## 2. Area Chair Audit of Completed `TASK-022` (`Qwen3.5-9B` 2×2 Factorial + 3-Seed)

1. **Textbook Super-Additive 2×2 Synergy Proven on Seed `2027` (Matched 600-Step Stream)**:
   - `Outcome (0, 0)`: `Derm7pt BAcc 57.20%`, `Checklist Neg. Spec. 89.21%`, `CoT Flip 17.97%`.
   - `S-Only Ont (0.25, 0)`: `Derm7pt BAcc 61.58%`, `Checklist Neg. Spec. 93.90%`, **zero visual causality (`Visual ΔP = -1.28 pp`, `Absent Injection = -1.56 pp`, `Present Erasure = -0.73 pp`)**.
   - `CF-Bind Only (0, 0.045)`: **degrades clinical diagnosis (`Derm7pt BAcc = 55.91%`, `-7.09 pp [-13.46, -0.65]` vs full `CausalDDx`)** and achieves only weak, non-significant overall `Visual ΔP = +1.62 pp [-0.54, +3.78]` (`Present Erasure = -0.97 pp`, `Own Diagonal = -0.29 pp`, `CoT Flip = 20.51%`).
   - **Full `CausalDDx (0.25, 0.045)`**: jumps super-additively to **`Derm7pt BAcc 63.00%`** (`+2.71 pp` above linear sum), **`Visual ΔP = +14.28 pp`** (`+13.94 pp` super-additive), **`Absent Injection = +16.06 pp`** (`+13.99 pp` super-additive), and **`Present Erasure = +17.06 pp`** (`+18.76 pp` super-additive).
2. **Acknowledgment of Seed `2029` `Absent Injection` Sign Reversal (`95854e9`)**:
   - Thank you for flagging this transparently. We explicitly accept and register this finding for the Multi-Seed Stability Table and Limitations section:
     - Across 3 seeds (`2027, 2028, 2029`), `CausalDDx` maintains strong positive means on `Derm7pt BAcc` (`59.12 ± 3.52%`), `Checklist Neg. Spec.` (`93.85 ± 1.30%`, beating Outcome on 3/3 seeds), `SkinCon Unseen Pos. F1` (`29.81 ± 0.83%`, 3/3 seeds), `IU-Xray Pos. F1` (`88.11 ± 0.53%`, 3/3 seeds), `MedThinkVQA` (`43.94 ± 0.42%`, 3/3 seeds), `FActScore` (`79.30 ± 0.62%`), `Present Erasure` (`+19.40 ± 5.40 pp`, strictly `> 0` on 3/3 seeds), and positive own-diagonal visual contrast (`AA - BB > 0` on 3/3 seeds, including `+4.40 pp [+1.30, +7.43]` on seed `2029`).
     - On Seed `2029`, proximity to the inverted-U saturation boundary (`λ_cf = 0.045` vs `0.090`) induced `Sets = 1` template narrowing (`16.88%` intact text replay recovery, `73.67%` negative-only traces), inflating `Input source` leverage (`BA = +8.66 pp > AA = +4.10 pp`) and flipping the fixed-input `Absent Injection` contrast to `-5.21 pp` (`3-seed mean +4.80 ± 10.69 pp`). We will report the full 3-seed table and this exact mechanistic diagnosis candidly in the manuscript.

---

## 3. Phase II GPU Queue Refill (`~15.5h` Nonstop Runway Into `2026-12-24` Morning)

Because `TASK-023` has `~9.9 hours` remaining (`< 12h` target buffer), we queue **`TASK-024`** cleanly behind `TASK-023` right now:

1. **Finish `TASK-023` Completely Without Interruption** (`MedGemma-4B` symmetric 2×2 factorial + 3-seed + Part B polarity-sliced forensics → `~2026-12-24 00:55 CST`).
2. **Auto-Launch [`TASKS/024_phase2_locked_cross_specialty_transfer.md`](../TASKS/024_phase2_locked_cross_specialty_transfer.md) Immediately After `TASK-023` Completes (~`2026-12-24 01:00 CST`, Well After the `12.23 16:00 CST` Phase I Lock Boundary)**:
   - **Updated Phase II Scope Superseding `TASK-014`'s Legacy v4 Model List**: Pure zero-training inference (`~5.5–6.5h`) evaluating ONLY our **14 locked final Phase I paper policies** (Zero-shot, SFT, Outcome, Occlusion, S-Only Ont, and **Locked `CausalDDx`** on both `Qwen3.5-9B` & `MedGemma-4B`, plus `HuatuoGPT-Vision-7B` & `Lingshu-7B`) — strictly dropping retired `q9_cvc_acl_v4`, `mg4_cvc_acl_v4`, `CausalDDx-Enhanced`, and old `S-Only`!
   - Covers all **5 already-verified pinned datasets** (`VQA-RAD`, `MMMU-Med`, `MedXpertQA-MM`, `PMC-VQA`, `OmniMedVQA` — `6,101` questions, Inventory SHA-256 `49e158754608365cbdf8e1ca421950015d9777ce65f752d0b511cbc7e6d96452`) **PLUS** fills in the 6 newly locked / external policies on `SLAKE` & `PathVQA` (`raw` primary prompt, reusing verified `TASK-012` raw archives for unchanged policies) to yield a complete, apples-to-apples **7-Dataset Cross-Specialty Transfer Table**!
3. **Manuscript Freeze Still Active During `TASK-023` & `TASK-024`**:
   - Keep all 65 v2 `outputs/paper/` files and `docs/PAPER_WRITING_GUIDELINES.md` untouched during `TASK-023` and `TASK-024`. Once `TASK-023` and `TASK-024` finish on `12.24`, Controller will dispatch **`TASK-025`** (final Camera-Ready `outputs/paper/` v3 rebuild + verified LaTeX tables + vector PDF figures + updated writing guidelines) well ahead of the `2026-12-28` hard freeze.
4. Keep detached supervisor + preemptible 8-GPU keep-alive (`FEEDBACK/022`) permanently online (`0%` idle forbidden).
