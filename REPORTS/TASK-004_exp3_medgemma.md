# TASK-004 · Start mg4_sft_acl_v1

## Start mg4_sft_acl_v1 · 2026-12-16T21:41:47Z

Eight ZeRO-2 ranks started the three-epoch SFT comparison on medgemma_4b. Each rank uses 8 examples per microbatch and eight workers. The global batch is 64 and the initial learning rate is 2e-4. The development-selected adapter will seed every matched RL arm. Training uses 56,351 format-diverse questions over 47,688 source cases. The 697 held-out validation items are unchanged. The first diagnostic save is at step 3.

## Verify the three-panel editor figure for mg4_film_acl_v2 · 2026-12-16T21:41:57Z

The vector graphic for mg4_film_acl_v2 was rebuilt from the locked test audit. All 21 numeric labels match the source after one-decimal rounding. The figure and source data stay local. Reproduce with scripts/plot_acl_editor.py --family mg4 --out /225045038/CausalDDx/outputs/acl_paper/fig3_medgemma.

**Proposed caption.** Independent probes and decoder response to a single latent intervention. A shows target flip, retention of other probe predictions and preservation of co-occurring findings. B compares the frozen decoder on the target intervention and a same-direction intervention on the next concept in a fixed cycle. C reports paired probe flip differences against edits to other findings in the same direction. In the bottom row of C, controls are restricted to the other nine withheld names. Bars show 95% percentile intervals from 10,000 paired case or content-group resamples. Intervals smaller than the point symbol may be hidden. The probes and binary language queries measure different conditional effects. They do not establish a change in clinical diagnostic accuracy.

**Denominators.** Unrestricted erasure on held-out names succeeds on 66/85 initially correct positive predictions (77.65%). The restricted comparison includes 34 erasures with eligible alternatives, target 67.65% versus control 55.88%, difference +11.76 pp [+2.63, +23.08]. The corresponding **injection** contrast uses 6,151 decisions, difference +26.08 pp [+25.05, +27.14]. Positive and negative counts are markedly imbalanced.

The audit digest is a7047c97d985090bb8e21955a65e216e52eb90cb85a5e241d8bdfdce766b3657. The vector PDF digest is 23a9973062971d2465520c09f58c3548a4cad298e19d82af1297da6a021e1510.
