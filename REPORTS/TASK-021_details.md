# TASK-021 · Audit details

## Registered observation experiment · 2026-12-22T09:36:32Z

Training first measures MedGemma at 0.015. Run 2 uses 0.045 only if the signed step-600 history has at most 20 invalid traces, the correct count is within 3,840 of the ontology-floor control or higher, and mean squared drift is at most 0.50. Otherwise it uses 0.005. The choice is sealed before clinical evaluation. Qwen 0.045 runs last. No other dose or seed is authorized.

The hypothesis is that training without observations can weaken a policy's sensitivity to observation edits. A direct comparison tests the change at equal binding weight. All other training settings, including frozen FiLM, remain fixed. The new training run starts from the same SFT policy. Revision ce13840b9536e687193fd34367405a42f9535389. Training stream 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

| Frozen comparator | Training history | Step 600 audit |
| --- | ---: | ---: |
| mg4_cfbind_g015_v2 | e5f33a08ae343e0885e6654ba254cf04e0fadbf176a67c20a1f00b6e4143226e | de586e1760e54836788497e66ad80baf5a1bfdabd2009a8ebe63dd38d814f6b2 |
| mg4_sonly_ont_v2 | d670a90e6d2cbfd1168fec64f3d8c5d56e7b67540e43a88a9d350a651a756c1d | 2efc7ed2692923e57e04949b8cd665aa50d71b1636896f6f67892eec03925315 |
| q9_cfbind_g045_v2 | b968009dfe83f09b0d5cc12006b182ccdc188c187f28897557a168fa8a29a0fa | f5bbb1073fa87703aea324632225512e355a72c924ddfb53ad53749dc1199f89 |
| q9_sonly_ont_v2 | d49184976103004ff376b11f7c9bb8cbca4578a29cde3fed30d20ae219c93d73 | 51d028dfa3011ed3f4d072d59ed149704f7e89e8c81391233789d8d356a24760 |
