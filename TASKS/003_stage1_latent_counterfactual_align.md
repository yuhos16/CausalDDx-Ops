# TASK-003: Stage 1 Latent Counterfactual Alignment (I_phi) & Faithfulness Probe Audit

- **Task ID**: `TASK-003`
- **Depends On**: `TASK-002`
- **Estimated Wall Time**: 12–18 hours on 8×48GB RTX 4090 (across all 3 backbones)

## Objectives
Train and audit **Stage 1 (`LatentCounterfactualOperator`)** attached after the vision projector on `Qwen3.5-9B`, `Qwen3.5-4B`, and `MedGemma-4B`:

1. **Hook Verification (Smoke Test First)**:
   - Verify exact hook point for projected visual tokens `Z in R^{B x N x D}` prior to `masked_scatter` into LLM `inputs_embeds` on all 3 backbones (`Qwen3.5-9B`, `Qwen3.5-4B`, `MedGemma-4B`).
   - Run 50-step smoke test verifying finite gradients and zero shape mismatch with Qwen3.5's hybrid Gated DeltaNet layers.
2. **Stage 1 Joint Training (8-GPU DeepSpeed ZeRO-2)**:
   - Train `LatentCounterfactualOperator` + LoRA (`r=32, alpha=64`) with `L_SFT + 0.5*L_PAM + 0.5*L_cf + 0.2*(L_sparse + L_inv + L_cyc)` for 3 epochs (`margin_gamma=0.3`).
   - Save frozen Stage 1 checkpoint + `I_phi` weights as the Stage 2 **Causal Reference Verifier (`pi_ref`)**.
3. **Mandatory Gate — Latent Faithfulness Probe Audit (For Fig. 3)**:
   - Train/apply a frozen linear probe on projected visual tokens `Z` for all `Derm7pt` & `SkinCon` concepts (including the **10 held-out unseen `SkinCon` concepts**).
   - Measure:
     - **Target Finding Flip Rate** (goal: `>80%` seen, strong transfer on unseen concepts)
     - **Co-occurring Non-Target Preservation Rate** (goal: `>92%`)
   - Also compute `VGMED` zero-shot **Pointing Game / IoU** from `I_phi`'s attention map (`attn_map`) for both positive presence and negative exclusion maps.

## Deliverables to Push to `CausalDDx-Ops`
1. `REPORTS/TASK-003_report.md` with Stage 1 loss breakdown, Target Flip Rate vs. Non-Target Preservation Rate table (seen & 10 unseen concepts), and `VGMED` Pointing Game results.
2. Updated `METRICS/leaderboard.csv` with Stage 1 rows for `Qwen3.5-9B`, `Qwen3.5-4B`, and `MedGemma-4B`.
3. Update `STATE.json` (`TASK-003: COMPLETED`) — Controller will inspect probe results and dispatch `TASK-004` (`CVC-GRPO` + `CVC-TTS` full run).
