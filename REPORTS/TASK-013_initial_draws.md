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
