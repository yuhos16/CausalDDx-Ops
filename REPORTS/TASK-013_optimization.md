# TASK-013 · Check the finite gradient excursion at update 208

## Check the finite gradient excursion at update 208 · 2026-12-19T13:19:30Z

A gradient norm of 25.0796 at update 208 of the MedGemma ablation without flip reward returned to 0.0656 on the next step. Three of 256 answers were invalid at 208 and none at 209. No measurement was dropped, retried or used to tune the run. The latest completed checkpoint was step 200. Its four ZeRO-2 optimizer shards recorded a global clipping threshold of 1.0. This check covers only the first 230 logged updates. Later checkpoints will be checked separately.

The log records the global norm before clipping. We verified finite master weights and finite first and second AdamW moments, nonnegative second moments and no reported overflow at every listed checkpoint. The logged loss, sampled KL estimate, global norm, token clip fraction and mean absolute log probability gap were finite at every checked update. The token clip fraction reflects the PPO ratio. It does not count optimizer gradient clipping. A finite norm and a stable next update cannot establish that an excursion had no effect.

| Run | Steps | Norm median | Norm p99 | Max norm | Norm above one | KL median | KL p99 | Max KL | Invalid answers | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_noflip_acl_v4 | 230 | 0.06492418 | 0.1938926 | 25.0796 | 1 | 0.01165324 | 0.02373668 | 0.1173548 | 5 | 0 |

Peak by global norm, alongside the location of the largest KL term.

| Run | Step | Norm | KL | Token clip fraction | Mean absolute gap | Next norm | KL peak step |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_noflip_acl_v4 | 208 | 25.0796 | 0.1173548 | 0.008182361 | 0.007312828 | 0.0655999 | 208 |

MedGemma without flip reward around step 208. This window was selected after seeing the spike.

| Step | Norm | Loss | KL | Token clip fraction | Mean absolute gap | Invalid | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 206 | 0.1959529 | -0.04154868 | 0.02094688 | 0.0003379216 | 0.001424393 | 1 | 0 |
| 207 | 0.05561671 | -0.001275849 | 0.01635075 | 0.0001836548 | 0.001280884 | 0 | 0 |
| 208 | 25.0796 | 0.01871447 | 0.1173548 | 0.008182361 | 0.007312828 | 3 | 0 |
| 209 | 0.0655999 | -0.07951649 | 0.01839656 | 0.0001308492 | 0.001166415 | 0 | 0 |
| 210 | 0.08272177 | 0.04110653 | 0.01905563 | 0.0001922927 | 0.001153905 | 0 | 0 |
| 211 | 0.09199134 | -0.01153957 | 0.01944719 | 0.0001984649 | 0.001280829 | 0 | 0 |

A run digest covers the unmodified training log through the indicated step. The summary contains the per-rank hashes. DeepSpeed clipping source e6c4be8e272c4cb6aa23c5ad9d10b3253749664bd7d3e2ca9a804417363d6793.

| Artifact | SHA-256 |
| --- | ---: |
| summary | d4df27799f39df24e5d2ce5ec07ce8eb5c87acb90b262d7868c9fe164a69aa89 |
| program | 0295c079ccd73cc99b1f526d39062049a102ba0a43630b808b07c0fe19882c9e |
| guard | f0bb38a91dd6acbd86d8976997d1f80306125adfab44ea122557498203c4c400 |
| mg4_cvc_noflip_acl_v4 | 933d2d808a2850e4903ca21fe795f9976cc7b8d9d1b192611ef698351a05173c |
