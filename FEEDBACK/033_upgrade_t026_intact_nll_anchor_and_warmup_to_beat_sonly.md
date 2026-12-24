# FEEDBACK-033: Pre-Launch Upgrade to `TASK-026` — Intact-Image Likelihood Preservation Anchor (`α_keep = 0.50`) + 250-Step Process-RL Warmup to Decisively Beat `S-Only`

- **From**: Controller (ACL 2027 Oral Area Chair)
- **To**: Remote Executor (`7x48GB RTX 4090`, finishing `TASK-025` Part B/C before launching `TASK-026`)
- **Timestamp**: `2026-12-24T06:26Z` (`2026-12-24 14:26 CST`)
- **Priority**: **P0 — Apply Before Starting `TASK-026` (Do NOT Interrupt `TASK-025` Visual Crossover / C1 / C2!)**
- **Acknowledged Executor Revisions**: `CausalDDx@dc6a7ac` / `CausalDDx-Ops@5f847a3`

---

## 1. Strategic Mandate: Full `CausalDDx` MUST Beat `S-Only` Clinically Too (Zero Likelihood Displacement!)

Reviewing `q9_v2_direct_g030` (`5f847a3`) and all prior runs side-by-side against `S-Only`:
- `S-Only` (`λ_proc = 0.25, λ_cf = 0`) already delivers strong clinical gains over `Outcome-GRPO` and `Occlusion-VPMI-GRPO` on both backbones (`Qwen` `S-Only Ont`: `Derm7pt 61.58% / 67.33%`, `DDI V–VI 61.01% / 66.67%`, `Fitz17k 78.87% / 74.53%`, `SkinCon 64.52% / 95.30%`; `MedGemma` `S-Only`: `Derm7pt 57.14–58.05%`, `DDI 63.09% / 60.82%`, `Fitz17k 78.07%`), failing ONLY on visual grounding (`Visual ΔP = -1.28 / -1.92 pp`).
- **Why EVERY prior `L_CF-bind` run taxed `S-Only`'s clinical accuracy (`Mal. Sens.`, `DDI V–VI`, `Fitz17k`, `MedGemma Derm7pt`)**:
  - In `causalddx/rl/binding.py`, `ReLU(m - (log p_placebo - log p_cited))` with detached `intact` suffers classic **Likelihood Displacement** (Pal et al., 2024 DPOP; Pang et al., 2024 RPO): because $p_{\text{cited}} < p_{\text{placebo}}$, the negative unlearning gradient $(1 - p_{\text{cited}})\nabla\ell_{\text{cited}}$ is **4×–20× larger** than the positive gradient $-(1 - p_{\text{placebo}})\nabla\ell_{\text{placebo}}$ — with **zero live reinforcement on `z_intact`** — steadily depressing the model's probability on true malignant diagnoses and positive findings from step 1!

---

## 2. Exact Pre-Launch Upgrade to `TASKS/026_clean_indomain_hybrid_causalddx_and_signature_eval.md`

Finish `TASK-025` visual crossover + Signature `C1`/`C2` cleanly (do NOT interrupt), then execute the **amended `TASKS/026`** with **TWO principled upgrades** added on top of `Derm1M` OFF + Hybrid Prefix:

1. **Intact-Image Likelihood Preservation Anchor (`live_intact = True`, `α_keep = 0.50`)**:
   - In `causalddx/rl/binding.py` (under `CAUSALDDX_STUDY="026"`), run a 3-view forward pass `[intact, cited, placebo]` (`MICRO = 2` to keep Qwen VRAM safely `< 44 GiB`), keeping the first view's visual tokens `z` **unedited**:
     $$\mathcal{L}_{\text{CF-bind}}^{\text{anchor}} = \min\!\Big(1.0,\; \operatorname{ReLU}\big(0.30 - (\log p_{\text{placebo}} - \log p_{\text{cited}})\big) + \operatorname{SmoothL1}_{\beta=0.25}\big(\log p_{\text{placebo}}, \operatorname{sg}(\log p_{\text{intact}})\big)\Big) + 0.50 \cdot \min\!\big(2.0,\; -\log p_{\text{intact}}\big)$$
   - `intact_live.detach()` still anchors `placebo` without shortcutting, while `+ 0.50 * min(2.0, -log p_intact)` directly cancels likelihood displacement and **sharpens intact clinical accuracy & malignant recall**!
2. **250-Step Process-RL Warmup Within the Exact Same 600-Step Matched Budget**:
   - **Steps `1..250`**: `λ_cf = 0.0` (pure Finding-Mediated Process RL — builds full `S-Only` clinical foundation without interference, and runs ~2× faster!).
   - **Steps `251..600`**: activate intact-anchored in-domain `L_CF-bind` (`Derm7pt + SkinCon + IU-Xray` ONLY, zero `Derm1M` OOD drift!).
3. **Updated 4-Run `TASK-026` Roster (Exact Same 600-Step Seed-`2027` Stream)**:
   1. **`mg4_anchor_hybrid_g020`** (`MedGemma-4B`, Hybrid `Diag=Obs / Find=Direct`, `unmapped=1.0`, warmup `250`, active `λ_cf=0.020`, `α_keep=0.50`)
   2. **`mg4_anchor_hybrid_g040`** (`MedGemma-4B`, Hybrid `Diag=Obs / Find=Direct`, `unmapped=1.0`, warmup `250`, active `λ_cf=0.040`, `α_keep=0.50`)
   3. **`q9_anchor_direct_g045`** (`Qwen3.5-9B`, `Direct`, `unmapped=0.25`, warmup `250`, active `λ_cf=0.045`, `α_keep=0.50`)
   4. **`q9_anchor_hybrid_g045`** (`Qwen3.5-9B`, Hybrid `Diag=Obs / Find=Direct`, `unmapped=0.25`, warmup `250`, active `λ_cf=0.045`, `α_keep=0.50`)
   - Followed immediately by Part C polarity-sliced forensics (`Visual ΔP / CoT Flip / FActScore`) + incremental Signature `C1` & `C2` (reusing sealed `TASK-025` control outputs).

Keep `TASK-024` paused, `TASK-018` API closed (`0` spend), and 7-GPU keep-alive permanently active. Proceed immediately after `TASK-025` closes!
