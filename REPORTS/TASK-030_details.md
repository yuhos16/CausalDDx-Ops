# TASK-030 · Verification and detailed evidence

## Registration

The three fixed training endpoints follow TASK-029. The first is the matched MedGemma process control (0.125, 0, unmapped floor 1). Qwen runs (0.25, 0.015) followed by (0.25, 0.025), both at floor 0.25. Each preserves the corresponding TASK-027 settings except the run name and binding coefficient. Training uses 19,200 prompts in their registered order with eight rollouts per prompt. No Derm1M training pair is eligible. Zero dose suppresses all pair assignment on MedGemma. Both Qwen policies use a 200-update warmup. No performance signal changes the order, endpoint or dose.

The four MedGemma policies share paired draws. The process factor includes the mean faithfulness gate, clinical shaping and duplicate handling. The Qwen analysis includes all six pairwise contrasts among four fixed binding doses. Historical MedGemma process variants are shown separately. The fixed-text and autonomous regeneration endpoints are distinct from the standard reciprocal test, leading questions and risk analysis. Specialty evaluation reuses the sealed TASK-028 inputs. No external API or test-based choice is authorized.
