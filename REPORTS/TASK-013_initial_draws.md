# TASK-013 · Distinguish matching prompts from matching sampled responses

## Distinguish matching prompts from matching sampled responses · 2026-12-19T10:10:10Z

The starting adapters, prompt slots and group seed schedule agree. Realized draws can differ before any learned policy change. This is a retrospective implementation check prompted by the first Qwen training logs. The first supervised and original Qwen streams were already visible. We will also apply it to all seven arms irrespective of their final results. No development or test answers enter this replay.

Updates 1 and 2 use draws from snapshot 0 in this pipeline. The first learned snapshot supplies the draws for update 3. The two batches are different sets of prompts. We aligned each with its counterparts by step, rank, prompt position, hashed training ID and response position. The source comparison checks the syntax trees of seven functions for seed generation, rollout configuration, request construction, prompt indices, prompt assembly, response encoding and answer scoring. The historical source is 0736686db8295aa77724d509764fd0b249dda82b. The registered training source is 26820b43d36cb2bce69da0aedadb86e124ba86f2. The schedules are reconstructed from the source. The receipt does not store individual sampler RNG traces.

Correct counts refer to the training target. Lost and gained compare each control with the full training stream before reward updates can affect its sampled targets. Changed groups count prompts containing at least one correctness disagreement. Count and sequence changes refer to the number and ordered hash-polarity pairs of aligned observations. Supervised keys also normalize Unicode compatibility and whitespace, so a key difference alone cannot establish distinct claims.

| Run | Full correct | Control correct | Lost | Gained | Changed groups | Changed count | Changed sequence |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | 437 | 435 | 4 | 2 | 5 | 7 | 12 |

| Run | Full output tokens | Control output tokens | Control step 3 audit SHA-256 |
| --- | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | 30314 | 30323 | b8ebb0520aa7fb6dcc0de54fee9eff3cbf6d38a69ded3e746401d2f804cc656d |

We cannot infer equality of generated text from equality of these records. The data do not identify the numerical or scheduling source of differences. These starting differences cannot be ascribed to the reward studied here. Case bootstrap intervals condition on the realized policies and exclude run-to-run sampling variability. Audit 6984a50c81aa41f65bfcec34cb843332060d1db7658804cfa21454a7c7bd7fcd. Program 2aaba0d6c3c9f85c68987709e37fd0eebf184b5b67095e7eab5c48d4e1796ecd. Guard ea700f654d575157c43241a046e2a44467a98d887f8d62e72b631498557ca804.

## Reconcile initial draws for all seven controls · 2026-12-19T22:12:50Z

All seven comparisons used their registered SFT snapshot in both initial batches. We verified 64 ordered training prompts and 512 response slots for each comparison. The same full-policy stream is reused within each backbone.

Updates 1 and 2 use draws from snapshot 0 in this pipeline. The first learned snapshot supplies the draws for update 3. The two batches are different sets of prompts. We aligned each with its counterparts by step, rank, prompt position, hashed training ID and response position. The source comparison checks the syntax trees of seven functions for seed generation, rollout configuration, request construction, prompt indices, prompt assembly, response encoding and answer scoring. The historical source is 0736686db8295aa77724d509764fd0b249dda82b. The registered training source is 26820b43d36cb2bce69da0aedadb86e124ba86f2. The schedules are reconstructed from the source. The receipt does not store individual sampler RNG traces.

Correct counts refer to the training target. Lost and gained compare each control with the full training stream before reward updates can affect its sampled targets. Changed groups count prompts containing at least one correctness disagreement. Count and sequence changes refer to the number and ordered hash-polarity pairs of aligned observations. Supervised keys also normalize Unicode compatibility and whitespace, so a key difference alone cannot establish distinct claims.

| Run | Full correct | Control correct | Lost | Gained | Changed groups | Changed count | Changed sequence |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | 437 | 435 | 4 | 2 | 5 | 7 | 12 |
| mg4_steplabel_acl_v4 | 413 | 415 | 0 | 2 | 2 | 3 | 11 |
| mg4_cvc_noflip_acl_v4 | 413 | 413 | 1 | 1 | 2 | 6 | 10 |
| mg4_cvc_nogate_acl_v4 | 413 | 413 | 1 | 1 | 2 | 0 | 8 |
| mg4_cvc_norisk_acl_v4 | 413 | 415 | 1 | 3 | 4 | 2 | 15 |
| q9_cvc_beta050_acl_v4 | 437 | 431 | 6 | 0 | 5 | 8 | 14 |
| q9_cvc_flip050_acl_v4 | 437 | 436 | 2 | 1 | 3 | 3 | 9 |

| Run | Full output tokens | Control output tokens | Control step 3 audit SHA-256 |
| --- | ---: | ---: | ---: |
| q9_steplabel_acl_v4 | 30314 | 30323 | b8ebb0520aa7fb6dcc0de54fee9eff3cbf6d38a69ded3e746401d2f804cc656d |
| mg4_steplabel_acl_v4 | 30886 | 30914 | 45706394df574f28ad44248a682b6e7568e1dfe10ce5aa4314717e293e703a7f |
| mg4_cvc_noflip_acl_v4 | 30886 | 30924 | f6f615ce0b5bb796091f4e0fb841b7a5611c77030ebc80511a3435cbdb24b08c |
| mg4_cvc_nogate_acl_v4 | 30886 | 30891 | 18ca090811a1344d540defb8a9d7292d635c7e3910123cf8aed4c2cccd15e115 |
| mg4_cvc_norisk_acl_v4 | 30886 | 30879 | dd29b9a2c48f1b5dbe97a13caa9c70b416a24f09dd00e9fc87b3ccfc3e1134a7 |
| q9_cvc_beta050_acl_v4 | 30314 | 30398 | a55d4f9fca8a90adf1275d52acfb9f90f690898a6db36f1730f94e964fcd332d |
| q9_cvc_flip050_acl_v4 | 30314 | 30293 | b747f396add9ea3a0c465d032331c4958de290c2d902e83cc0f943de94764028 |

We cannot infer equality of generated text from equality of these records. The data do not identify the numerical or scheduling source of differences. These starting differences cannot be ascribed to the reward studied here. Case bootstrap intervals condition on the realized policies and exclude run-to-run sampling variability. Audit 2629b1187ee6f9f9c3793e43c113a753ffe674c02888bef14899c5c3fc2f558e. Program 2aaba0d6c3c9f85c68987709e37fd0eebf184b5b67095e7eab5c48d4e1796ecd. Guard acdca623c0b2256fb08ab9d748c95b3d3c411af3a878bbf8334f86580a0b433d.
