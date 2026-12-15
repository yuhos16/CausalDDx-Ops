# TASK-003 · Stage 1 alignment and independent probe audit

## Opening handoff · 2026-12-15T12:17:00Z

The completed [matched controls](TASK-002_report.md) use the same 47,651 training rows and 515 validation rows. Train the operator and language adapter jointly from the two Qwen3.5 backbones and the original MedGemma-4B on the frozen cohort. Run Qwen 9B first, then Qwen 4B and MedGemma. MedGemma authorization has been restored. Derm7pt remains unavailable. The [bootstrap report](TASK-001_report.md) contains the exact access errors. No MIMIC-CXR data is included.

All three runs use eight ZeRO-2 ranks with BF16, frozen vision, two cases per microbatch, four accumulation steps, global batch 64, eight CPU workers per rank, pinning and a prefetch factor of four. Rank-32 LoRA uses alpha 64 and learning rate 0.0002. The operator uses 0.0005. The objective is SFT + 0.5 PAM + 0.5 CF + 0.2 (sparsity + invariance + cycle) with margin 0.3. Each run checks the actual projected tokens and insertion point before 50 smoke steps, then saves and restores before continuing to 2,235 total updates. The final three-epoch snapshot is fixed before testing. The guard uses a 70-hour soft deadline.

### Image overlap and the second evaluation cohort

The [cross-split review](TASK-002_overlap.md) found geometric matches involving both the original validation and held-out images. The original denominator and gate are retained for audit. Each trained operator will also be measured on the same restricted 602-image SkinCon cohort with 600 content groups and 12,571 VGMED queries. The learned models and probes are identical across analyses. The original 515-case replay is a numerical export check. Of those cases, 498 have no flagged view. The reported models use the terminal training step. Patient independence remains unverified.

### Architecture and evaluation plan

Use the repository operator at native hidden width after the projector. Gemma uses 256 tokens per 896-pixel view, its native image attention mask and scaled input embeddings. The full dense projections yield about 218 million parameters on Qwen 9B and 85 million on each 4B model, exceeding the early 18 million estimate. Each edit cross-attention block has a single conditioning key. Its normalized weight is constant before dropout. Concept-to-image attention is a separate distribution over valid visual tokens. The same unedited features feed the SFT loss. Both losses train separate parameter groups.

A class-balanced logistic readout uses mean frozen projected tokens, training-only normalization, L2 coefficient 0.01 and a zero threshold. It may use all 48 SkinCon labels for diagnosis of edited representations. The ten withheld concepts remain excluded from joint training. Pool the single pair of identical decoded training images and mask its conflicting Erosion label. This yields 2,180 unique images and 104,639 labeled training positions. Freeze each readout before validation. Confirm the exported reference with a complete eight-rank validation forward replay.

The primary target flip rate conditions on an originally correct decision. Erase positives and inject negatives. Preservation counts unchanged decisions on other annotated positive findings. Report seen and withheld concepts, both directions and preservation restricted to successful edits. The two specified point-estimate criteria are seen flip above 80% and pooled co-occurring preservation above 92%. Results use 646 test images in 644 image-content groups. No patient identifier is available. The pooled gate can pass only if both criteria are met. Report held-out transfer separately.

As a secondary control, compare each target flip with flips of the same probe after editing a different finding on that image in the same direction. Average across same-direction alternatives within the target first. Require an initially correct target decision and at least one alternative. Provide paired intervals for both full and restricted analyses. A high flip rate can also arise from a response that depends on the direction of the edit alone. The control has no role in the threshold decision. See the [evaluation specification](https://github.com/yuhos16/CausalDDx/blob/965f2d3/docs/STAGE1_EXECUTION.md).

For VGMED, the highest-attention token center gives the pointing prediction. The box encloses all cells with at least half the maximum attention. Compare with image-center pointing and full-frame IoU. The mapped release supplies 12,574 positive localization queries without verified exclusion regions. Negative-region metrics remain unavailable. Bootstrap intervals use 10,000 paired content-group or image resamples with seed 2027. See the [execution guide](https://github.com/yuhos16/CausalDDx/blob/main/docs/STAGE1_EXECUTION.md).

## 2026-12-15 12:21 UTC · BLOCKED · AssertionError verifying ZeRO optimizer group shape

Local CPU inspection of the step 50 ZeRO optimizer partitions blocked publication. The eight-rank smoke test and restore succeeded and training is running. Checking partition lengths against explicit padding and Adam buffers.

```text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/sft_status.py", line 25, in <module>
    full=inspect_snapshot(folder,dest.name)
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/inspect_checkpoint.py", line 168, in inspect
    numel += check_optimizer(data, step, world, lrs)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/inspect_checkpoint.py", line 42, in check_optimizer
    assert tensor.numel() > 0 and tensor.shape == weights.shape
AssertionError
```

## 2026-12-15 12:22 UTC · IN_PROGRESS · validated all step 50 partitions with recorded padding

Step 50 verified on disk. DeepSpeed saves compact FP32 masters but keeps 15 tail elements in both Adam buffers of operator rank 7. The updated inspector requires exact group_paddings, equal partition widths, exact compact model sizes, finite moments and valid counters. All 8 partitions, 58,195,968 LoRA parameters and 218,182,657 operator parameters passed. Training continued after the successful restore without changing the model or optimizer.
