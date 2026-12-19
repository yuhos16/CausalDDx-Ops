# TASK-015 · Register exact within-execution binary replay before scoring

## Register exact within-execution binary replay before scoring · 2026-12-19T22:29:04Z

The first Qwen training replay stopped before it wrote any score file. Earlier binary log odds from a different process were not always equal to the live values. A guarded training-only check found the differences below on the same 2,387 training questions, with the same rank assignment, frozen adapter, feature records, binary prompts, batch budget and weights. Positive changes count changes in the predicate log odds > 0, including exact zeros. This diagnosis does not identify a specific kernel as the cause.

| Comparison | Queries | Unequal | Mean absolute | Maximum absolute | Positive decision changed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Repeated SFT read within process | 2387 | 0 | 0.00000000 | 0.0 | 0 |
| Current versus archival SFT read | 2387 | 197 | 0.01063050 | 0.25 | 3 |
| Current versus archival base read | 2387 | 227 | 0.01267281 | 0.375 | 7 |

Before any training gate or held-out replay, replace the historical bitwise-equality prerequisite with a second independent intact call in the same execution. In each unchanged batch use the intact input, the two directions of the edit, then the intact input again. Require exact equality of the two intact binary logits without any tolerance. Reject malformed, incomplete or nonfinite results. Record the difference from the archival binary value in every shard. Use the live intact binary value for both the unedited support and the signed paired shift. Preserve the frozen native-prompt log odds and the three archived base-model measurements, which were acquired together. Use the same protocol for both backbones and both folds. The archive remains immutable. The gate rule, endpoints, available weights, calibration grid and training plan are unchanged. The two scores used for support can still reflect differences between executions.

The previous collector 3bc651941c0e2eee572b3fbb872874507f34dc67df3bfa42b6d1c474263229fb at 7a38e863d1d829a92ffc9ef4a766766ffa904464 is preserved in Git. The amended collector is fdecfe55f3f168f384b1d93c2cc3e6fd676a23e448d80a9a5ded860d8c5dbf40 at 87e6cfbf00bab2f2e92bb1bf64c6a8ab46a5c6e4. The training-only diagnostic was a5f261dc4b0421c57b2d3be2291ba014a05a7f735cb90d9472c00b0b8d2d8599, log 3c7f0e66fc1db1f82bee8293311dbc268e52f5e7cae29a0ff86fc76d2d7beb66. The incomplete reader guard was 7e0bb366c9702f9c517fc6b5df985d47f22d8c9381bfea26f9c58f5ce6407974. Its output was never used. The paired collector passed 114 targeted checks.
