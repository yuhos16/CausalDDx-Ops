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

## Reconcile clipping thresholds and finite optimizer states across all seven controls · 2026-12-19T22:14:32Z

The complete check includes all 4,200 updates in training order. All seven policies saw the same prompt group at step 208. Each run retained its own sampled responses. We rechecked 84 ZeRO-2 shards at steps 200, 400 and 600. Every shard recorded a global clipping threshold of 1.0 and a matching optimizer step. The step 200 receipt for the MedGemma ablation without flip reward matched the earlier check.

The log records the global norm before clipping. We verified finite master weights and finite first and second AdamW moments, nonnegative second moments and no reported overflow at every listed checkpoint. The logged loss, sampled KL estimate, global norm, token clip fraction and mean absolute log probability gap were finite at every checked update. The token clip fraction reflects the PPO ratio. It does not count optimizer gradient clipping. A finite norm and a stable next update cannot establish that an excursion had no effect.

| Run | Steps | Norm median | Norm p99 | Max norm | Norm above one | KL median | KL p99 | Max KL | Invalid answers | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_noflip_acl_v4 | 600 | 0.07034672 | 0.2331597 | 25.0796 | 1 | 0.02333568 | 0.05492329 | 0.1173548 | 18 | 0 |
| mg4_cvc_nogate_acl_v4 | 600 | 0.08499467 | 0.2657998 | 0.7272705 | 0 | 0.02054229 | 0.05335547 | 0.2427976 | 17 | 1 |
| mg4_cvc_norisk_acl_v4 | 600 | 0.07664182 | 0.2817277 | 3.463408 | 2 | 0.02829273 | 0.06478113 | 0.1534809 | 7 | 3 |
| mg4_steplabel_acl_v4 | 600 | 0.08145748 | 0.2818441 | 0.8164754 | 0 | 0.005359649 | 0.01533407 | 0.03584755 | 8 | 0 |
| q9_cvc_beta050_acl_v4 | 600 | 0.08607402 | 0.1953763 | 0.5477613 | 0 | 0.02976041 | 0.07355456 | 0.141451 | 7 | 0 |
| q9_cvc_flip050_acl_v4 | 600 | 0.07764507 | 0.2073032 | 0.5691351 | 0 | 0.02353439 | 0.05951845 | 0.1383991 | 8 | 0 |
| q9_steplabel_acl_v4 | 600 | 0.07947125 | 0.2657088 | 0.5826041 | 0 | 0.004424418 | 0.01361628 | 0.05231461 | 5 | 0 |

Peak by global norm, alongside the location of the largest KL term.

| Run | Step | Norm | KL | Token clip fraction | Mean absolute gap | Next norm | KL peak step |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_noflip_acl_v4 | 208 | 25.0796 | 0.1173548 | 0.008182361 | 0.007312828 | 0.0655999 | 208 |
| mg4_cvc_nogate_acl_v4 | 194 | 0.7272705 | 0.2427976 | 0.0003016405 | 0.001876938 | 0.07400367 | 194 |
| mg4_cvc_norisk_acl_v4 | 160 | 3.463408 | 0.1534809 | 0.0003638148 | 0.001216748 | 0.08610965 | 160 |
| mg4_steplabel_acl_v4 | 206 | 0.8164754 | 0.006324884 | 0.0006679366 | 0.001651867 | 0.09323574 | 510 |
| q9_cvc_beta050_acl_v4 | 414 | 0.5477613 | 0.141451 | 9.46287e-05 | 0.0006465732 | 0.07353178 | 414 |
| q9_cvc_flip050_acl_v4 | 414 | 0.5691351 | 0.1383991 | 8.981072e-05 | 0.0006426995 | 0.06254967 | 414 |
| q9_steplabel_acl_v4 | 577 | 0.5826041 | 0.005089508 | 0.0001797463 | 0.0009414101 | 0.1159565 | 303 |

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
| summary | 09ead616b0e63089149481de1df10f0a23fb732aa43fa81c1152c3ec9b776092 |
| program | 0295c079ccd73cc99b1f526d39062049a102ba0a43630b808b07c0fe19882c9e |
| guard | 33672ae57c896f3b38bf0219bfa2bba21a5857efb17ad31995677b015a4f39a3 |
| mg4_cvc_noflip_acl_v4 | 289e8fd9906cee09c73c07743160ba0529389b0797b6bfb3922b74969bf7fa03 |
| mg4_cvc_nogate_acl_v4 | 8b37f599cac39febed365e22b664405d8a3d7cde0c79ab9f61c80a174b0c6e10 |
| mg4_cvc_norisk_acl_v4 | 1dae499144bbca51d53b8f750ad29cffadaea120474c4788c1cd6b818dd8f74d |
| mg4_steplabel_acl_v4 | b5aaab27dd19eb5509608e48651b14025d00398a66d04a97f2b900c4ffe1ff42 |
| q9_cvc_beta050_acl_v4 | 2ec302221aae687765c7da31e684f69e9ff51109903db57c0ebd64eb2e4abdbe |
| q9_cvc_flip050_acl_v4 | 99a0b0f2b62470b0ffb14a561b5af41c6a4f79e4b96b5a5aabe34ea91e2a53e8 |
| q9_steplabel_acl_v4 | db03dee5ba04fc4ea0af9ac0ea8d61dba7e3985134f7453bb63b8921f6f61bf8 |
