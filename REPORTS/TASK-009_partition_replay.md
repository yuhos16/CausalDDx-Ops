# TASK-009 · Match the saved adapters to the underlying optimizer partitions

## Match the saved adapters to the underlying optimizer partitions · 2026-12-18T09:17:19Z

We reconstructed 354,811,904 FP32 master values across 2,416 LoRA factors from 24 ZeRO-2 partitions. All rounded BF16 bits matched the six exported adapters. All 24 AdamW states reloaded on CPU at their stored steps. We read only completed snapshots, including step 200 from the active control, and left training unchanged.

The comparison uses each shard's ordered parameter-to-fragment map. Gaps, overlaps, extra keys, missing factors, out-of-order fragments and precision changes fail the comparison. Two MedGemma factors straddle rank boundaries in every tested snapshot. We joined them in rank order before checking the result, including signed zero. The historical policies are included as a read-only continuity check ahead of the queued scaling study. This is an integrity result. It makes no claim about clinical effectiveness or exact replay of an uninterrupted sample stream.

| Run | Step | Factors | Split factors | Parameters | Optimizer partitions |
| --- | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 600 | 256 | 0 | 58,195,968 | 4 |
| q9_cvc_acl_v4 | 600 | 256 | 0 | 58,195,968 | 4 |
| mg4_outcome_acl_v2 | 600 | 476 | 2 | 59,604,992 | 4 |
| mg4_cvc_acl_v4 | 600 | 476 | 2 | 59,604,992 | 4 |
| mg4_occlusion_acl_v2 | 600 | 476 | 2 | 59,604,992 | 4 |
| mg4_valor_acl_v2 | 200 | 476 | 2 | 59,604,992 | 4 |

### Digests

The final column hashes the four lowercase optimizer file SHA-256 strings concatenated in rank order. Individual file digests are stored locally.

| Run | Step | Adapter SHA-256 | Partition digest |
| --- | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | f16c813d9de7d54bb5b5b364e19cd83945985da13ed55e145b1e1d0387a39dc1 |
| q9_cvc_acl_v4 | 600 | e290149202bef876ae3f750a2c97426c5431fcf111f178c4c5dd7b0a098d7f77 | 37d20c52408092a6330d880c5bed47638d9941c83129d3fd4578d6a85da2820f |
| mg4_outcome_acl_v2 | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 5a811a07a031552bbc8cb4243e465089cf38b1f34108967553489dd4d592df49 |
| mg4_cvc_acl_v4 | 600 | 25b624cc2f29b9fc57da8cdf0e6150b2f877fa4164d4f28bebd520c319be43ad | 9b6193a51f8da2fc209fc117a1f5739ba3a39f968d2d6b3230d43053a20055a3 |
| mg4_occlusion_acl_v2 | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 7f74af48cb8a260ecc0476f417de9035aabe7fdbdee4075b4d2b7e24214f6770 |
| mg4_valor_acl_v2 | 200 | 79cd869f072c5b1140967b4ece13de9e1afc73fb5956f27a0839b4277757046e | 39d94bea3b792bb5bd3f6dabef14a47939e87288565659deb8c8f8a57f74b0a5 |

Source commit 4744e8f. Program SHA-256 f523becd132240880372fb32b26881faa663eaaaea43594cd75e563d92637605. Record outputs/story/master_replay.json SHA-256 947f3946e5c8f078675297e51be869d5418173cf2fc168b9f6b1c5f272ec5697. All four data configurations passed 664 tests, including ten new checks for the rank mapping and CPU optimizer reload. The training engine will independently compare the live optimizer and RNG states on all four ranks at continuation.
