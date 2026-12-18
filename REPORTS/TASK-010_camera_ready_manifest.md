# TASK-010 · Verify the initial publication export and reproduce every file

## Verify the initial publication export and reproduce every file · 2026-12-18T12:19:06Z

The initial release contains 23 local files. It verifies 1,155 printed results, 731 unrounded clinical rates and 56 polarity AUC points. There were zero forbidden label matches. Full offline regeneration and the read-only replay produced byte-identical results. Publication receipt SHA-256 f3b156585dfbb7e612f30f72cabd314d4063c2f2285c976eab3ade7535f25519.

The executor reopened 899,146 question records across 23 model, method and seed combinations. Each comparison was reconciled to its prediction digest. There are 259 distinct leaderboard references. Other values use the source-verified aggregate records, including 137,520 directed assertions and 10,000 paired resamples per comparison. The append-only 968-row ledger SHA-256 is 7e32c63a1b3150c7a423df18780c452f01020d2bc0dfd4b862dc2a9d5093c990. The exact 943-row prefix is 04565fb04813f59b927fb5133a7c79daaeffb1a9bb2adf8c93277ac4c46ed501. No manuscript artifacts, raw predictions, images or weights are in Git.

The release root on the server is outputs/paper. The tables use unconstrained first answers and explicitly flag each unparsed rate at or above one percent. Failed parses remain failures. Constrained retries are never substituted. The native PDF review includes seven pages with embedded fonts. All numeric result fields are recovered from their respective PDF pages after the per-cell check of exact source paths and decimal rounding. The standalone preview loads booktabs and uses double-column floats. The compiler reported 2 offline font-map warnings. All used fonts were independently verified as embedded. There were no overfull boxes, missing glyphs or unresolved references.

### Primary estimates and component controls

All rates are percentages. Missing measurements are shown as dashes. DDI tone V–VI has 48 malignant cases. The literal trace composite is reserved for the internal audit.

| Backbone | Method | Acc | BAcc | Mel. sens. | Checklist F1+ | Checklist spec. | SkinCon F1+ | Unseen F1+ | DDI BAcc | V–VI sens. | Fitz BAcc | MedThink acc. | IU F1+ |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-4B | Zero-shot | 50.63 | 53.95 | 55.45 | 48.54 | 33.40 | 21.36 | 11.80 | 57.70 | 62.50 | 71.47 | 24.86 | 66.67 |
| HuatuoGPT-Vision-7B | Zero-shot | 24.56 | 25.52 | 90.10 | 43.96 | 16.31 | 14.99 | 6.80 | 54.33 | 89.58 | 65.17 | 35.28 | 15.93 |
| DermLIP | Cosine | 73.42 | 62.65 | 56.44 | 48.12 | 53.63 | 14.99 | 7.76 | 55.46 | 93.75 | 69.40 | – | – |
| Qwen3.5-9B | Zero-shot | 50.13 | 52.00 | 72.28 | 52.71 | 47.14 | 23.19 | 11.98 | 53.76 | 41.67 | 68.30 | 37.36 | 72.92 |
| Qwen3.5-9B | SFT-Only | 70.89 | 44.28 | 53.47 | 47.87 | 97.53 | 62.30 | 30.95 | 59.23 | 70.83 | 74.77 | 42.64 | 86.67 |
| Qwen3.5-9B | Outcome-GRPO | 74.94 | 57.20 | 60.40 | 61.98 | 89.21 | 62.85 | 28.28 | 64.85 | 58.33 | 77.67 | 43.33 | 86.02 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 74.43 | 58.30 | 63.37 | 64.94 | 82.09 | 57.85 | 28.37 | 63.26 | 47.92 | 76.70 | 44.03 | 87.23 |
| Qwen3.5-9B | VALOR | 74.43 | 63.82 | 63.37 | 62.81 | 90.80 | 62.89 | 29.92 | 64.40 | 43.75 | 76.13 | 44.31 | 86.02 |
| Qwen3.5-9B | VGRefine | 71.39 | 45.62 | 53.47 | 48.08 | 97.43 | 62.21 | 31.52 | 60.14 | 70.83 | 75.60 | 42.92 | 86.67 |
| Qwen3.5-9B | CausalDDx | 76.20 | 60.73 | 62.38 | 57.75 | 93.42 | 62.85 | 29.01 | 64.95 | 50.00 | 78.27 | 45.14 | 86.02 |
| MedGemma-4B | Zero-shot | 13.92 | 25.06 | 13.86 | 39.97 | 28.22 | 18.95 | 9.00 | 63.19 | 39.58 | 71.37 | 31.39 | 80.85 |
| MedGemma-4B | SFT-Only | 64.05 | 43.96 | 22.77 | 48.59 | 93.56 | 56.60 | 21.50 | 59.24 | 54.17 | 72.37 | 44.17 | 85.11 |
| MedGemma-4B | Outcome-GRPO | 69.62 | 55.62 | 52.48 | 54.26 | 91.19 | 59.97 | 25.85 | 61.97 | 37.50 | 76.77 | 44.31 | 83.33 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 69.11 | 54.32 | 50.50 | 47.98 | 91.05 | 57.12 | 23.14 | 61.83 | 33.33 | 72.87 | 43.89 | 82.61 |
| MedGemma-4B | VALOR | 69.62 | 58.73 | 61.39 | 50.54 | 93.76 | 59.68 | 27.00 | 66.40 | 39.58 | 74.73 | 44.03 | 85.42 |
| MedGemma-4B | CausalDDx | 70.13 | 59.88 | 57.43 | 52.39 | 92.64 | 49.82 | 10.61 | 64.19 | 33.33 | 76.53 | 44.44 | 83.33 |
| Qwen3.5-9B | w/o Causal Flip | 75.19 | 58.32 | 62.38 | 56.88 | 93.03 | 62.22 | 29.83 | 65.09 | 54.17 | 78.13 | 44.03 | 86.02 |
| Qwen3.5-9B | w/o Faithfulness Gating and Causal Flip | 73.92 | 56.76 | 58.42 | 56.21 | 93.22 | 63.79 | 28.49 | 64.16 | 54.17 | 78.13 | 44.17 | 86.02 |
| Qwen3.5-9B | w/o Clinical Risk Penalty | 74.94 | 61.77 | 60.40 | 56.51 | 94.63 | 62.24 | 30.62 | 63.25 | 52.08 | 78.70 | 45.00 | 86.02 |

### Conditional contribution of each component

All effects are differences in percentage points with 95% paired intervals. Restoring the flip holds the gate active. Restoring the gate holds the flip off. There is no estimate of an interaction.

| Endpoint | Restore flip | Restore gating |
| --- | ---: | ---: |
| Accuracy | +1.01 [-0.76, +2.78] | +1.27 [-0.25, +2.78] |
| Balanced accuracy | +2.41 [-0.00, +5.00] | +1.56 [-1.39, +4.29] |
| Checklist positive F1 | +0.88 [-0.34, +2.09] | +0.66 [-1.18, +2.51] |
| Checklist specificity | +0.39 [-0.05, +0.84] | -0.19 [-0.87, +0.48] |
| DDI balanced accuracy | -0.14 [-1.90, +1.53] | +0.93 [-1.29, +3.13] |
| Fitz17k balanced accuracy | +0.13 [-0.59, +0.84] | +0.00 [-0.73, +0.73] |
| IU-Xray positive F1 | -0.00 [-0.00, -0.00] | +0.00 [+0.00, +0.00] |
| Macro F1 | +1.58 [-0.56, +3.89] | +0.94 [-2.98, +4.16] |
| MedThinkVQA accuracy | +1.11 [-0.14, +2.50] | -0.14 [-0.69, +0.28] |
| Melanoma sensitivity | -0.00 [-0.00, -0.00] | +3.96 [+0.99, +7.92] |
| SkinCon positive F1 | +0.63 [+0.24, +1.02] | -1.57 [-2.07, -1.08] |
| Unseen positive F1 | -0.82 [-2.74, +0.77] | +1.34 [-1.23, +4.24] |
| V-VI balanced accuracy | -0.83 [-4.50, +2.23] | +1.26 [-3.10, +5.61] |
| V-VI sensitivity | -4.17 [-10.64, -0.00] | +0.00 [-8.16, +8.16] |

### First-answer exceptions

Previously reported reference models can exceed the parsing threshold. These cells remain visible and flagged in the tables. The appendix reports every denominator. A subset is not an independent panel.

| Backbone | Method | Seed | Panel | Unparsed | N | Percent |
| --- | --- | --- | --- | ---: | ---: | ---: |
| Qwen3.5-4B | Zero-shot | 2027 | MedThinkVQA | 273 | 720 | 37.92 |
| HuatuoGPT-Vision-7B | Zero-shot | 2027 | MedThinkVQA | 35 | 720 | 4.86 |
| Qwen3.5-9B | Zero-shot | 2027 | DDI | 106 | 656 | 16.16 |
| Qwen3.5-9B | Zero-shot | 2027 | DDI V-VI | 40 | 207 | 19.32 |
| Qwen3.5-9B | Zero-shot | 2027 | Derm7pt | 35 | 395 | 8.86 |
| Qwen3.5-9B | Zero-shot | 2027 | Fitz17k | 233 | 3000 | 7.77 |
| Qwen3.5-9B | Zero-shot | 2027 | MedThinkVQA | 66 | 720 | 9.17 |
| Qwen3.5-9B | Zero-shot | 2027 | SkinCon | 2302 | 31008 | 7.42 |
| Qwen3.5-9B | Zero-shot | 2027 | SkinCon unseen | 455 | 6460 | 7.04 |
| MedGemma-4B | Zero-shot | 2027 | DDI | 11 | 656 | 1.68 |
| MedGemma-4B | Zero-shot | 2027 | DDI V-VI | 3 | 207 | 1.45 |
| MedGemma-4B | Zero-shot | 2027 | Fitz17k | 33 | 3000 | 1.10 |
| MedGemma-4B | Zero-shot | 2027 | MedThinkVQA | 52 | 720 | 7.22 |
| MedGemma-4B | Zero-shot | 2027 | SkinCon | 641 | 31008 | 2.07 |
| MedGemma-4B | Zero-shot | 2027 | SkinCon unseen | 108 | 6460 | 1.67 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 2027 | Checklist | 69 | 2765 | 2.50 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 2027 | DDI | 13 | 656 | 1.98 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 2027 | Derm7pt | 4 | 395 | 1.01 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 2027 | Fitz17k | 55 | 3000 | 1.83 |

### Verifier evidence

AUC in percent. Truthful absence means use the native units shown. Pooled rankings and polarity-specific rankings answer different questions.

| Backbone | Dataset | Verifier | Units | Present | Absent | Signed | BAcc | True absent mean |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | Derm7pt | Occlusion V-PMI | nats | 85.00 | 84.71 | 69.43 | 65.59 | -0.0733 |
| Qwen3.5-9B | Derm7pt | DermLIP | cosine | 67.99 | 39.36 | 52.10 | 51.28 | +0.1899 |
| Qwen3.5-9B | Derm7pt | CVC-PRM | log odds | 85.18 | 84.70 | 89.73 | 79.37 | +2.3749 |
| MedGemma-4B | Derm7pt | Occlusion V-PMI | nats | 79.69 | 81.93 | 52.76 | 48.54 | -0.1545 |
| MedGemma-4B | Derm7pt | DermLIP | cosine | 67.99 | 39.36 | 52.10 | 51.28 | +0.1899 |
| MedGemma-4B | Derm7pt | CVC-PRM | log odds | 81.55 | 76.14 | 85.98 | 75.59 | +1.3086 |
| Qwen3.5-9B | SkinCon | Occlusion V-PMI | nats | 87.06 | 95.20 | 62.40 | 61.16 | -0.0446 |
| Qwen3.5-9B | SkinCon | DermLIP | cosine | 64.11 | 40.84 | 54.48 | 53.15 | -0.0179 |
| Qwen3.5-9B | SkinCon | CVC-PRM | log odds | 96.30 | 95.39 | 97.07 | 87.76 | +2.6255 |
| MedGemma-4B | SkinCon | Occlusion V-PMI | nats | 82.55 | 85.71 | 74.40 | 72.89 | -0.0612 |
| MedGemma-4B | SkinCon | DermLIP | cosine | 64.11 | 40.84 | 54.48 | 53.15 | -0.0179 |
| MedGemma-4B | SkinCon | CVC-PRM | log odds | 94.51 | 93.48 | 94.93 | 87.04 | +2.1788 |
| Qwen3.5-9B | SkinCon unseen | Occlusion V-PMI | nats | 87.03 | 83.45 | 49.45 | 47.39 | +0.0758 |
| Qwen3.5-9B | SkinCon unseen | DermLIP | cosine | 81.54 | 24.34 | 53.67 | 52.86 | -0.0164 |
| Qwen3.5-9B | SkinCon unseen | CVC-PRM | log odds | 89.03 | 77.25 | 97.13 | 76.33 | +0.1394 |
| MedGemma-4B | SkinCon unseen | Occlusion V-PMI | nats | 82.06 | 70.95 | 60.29 | 57.71 | -0.5362 |
| MedGemma-4B | SkinCon unseen | DermLIP | cosine | 81.54 | 24.34 | 53.67 | 52.86 | -0.0164 |
| MedGemma-4B | SkinCon unseen | CVC-PRM | log odds | 82.55 | 75.40 | 92.93 | 79.67 | +0.4319 |
| Qwen3.5-9B | IU-Xray | Occlusion V-PMI | nats | 95.33 | 90.35 | 96.08 | 95.72 | +0.0180 |
| Qwen3.5-9B | IU-Xray | CVC-PRM | log odds | 96.05 | 96.57 | 99.22 | 95.39 | +5.4276 |
| MedGemma-4B | IU-Xray | Occlusion V-PMI | nats | 94.44 | 90.82 | 96.55 | 96.21 | +0.0143 |
| MedGemma-4B | IU-Xray | CVC-PRM | log odds | 97.26 | 97.76 | 99.45 | 97.36 | +5.2871 |

### Voting compute

Generation is the same-policy majority cost. The weighted method reuses these exact samples. The last two columns count verification but exclude development. The full fitted weights use the historical development set of 697. A separate replay retains 573 after screening. We do not claim independent prospective blindness on these previously reviewed panels.

| Backbone | Generation GPU h | Verification GPU h | Development GPU h | Total GPU h | Ratio vs majority |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 1.44616 | 2.96139 | 0.71014 | 4.40755 | 3.04776 |
| MedGemma-4B | 1.20114 | 2.44379 | 0.72256 | 3.64493 | 3.03456 |

### Table verification

Both numeric source paths and a complete regenerated fragment must agree.

| Fragment | Values |
| --- | ---: |
| table1_main.tex | 238 |
| table2_prop1_and_stage1.tex | 96 |
| table3_ablations.tex | 92 |
| table4_tts_and_compute.tex | 104 |
| table_app_3seed.tex | 140 |
| table_app_intervals.tex | 152 |
| table_app_parsing.tex | 333 |

### Local SHA-256 manifest

The canonical paths below are relative to outputs/paper. Every text file, path, escaped JSON key and value, extracted PDF label, PDF metadata field and PNG text field passed the publication lint. Each PNG was compared pixel for pixel to its 360 dpi PDF rendering. All vector figures were checked for embedded text. Only the independent spatial reference permits a raster mask. No clinical photograph is included.

| Path | Bytes | SHA-256 |
| --- | ---: | ---: |
| README.md | 2928 | 044c12a07e85c63f811b98f5776fb3167913708e875f99c8f71d121bb87b3007 |
| data/clinical.csv | 46503 | f317c83ce6aeb78462e86e87e3456620f5f3bb2fce9e1cd2f461348cc50f4dda |
| data/estimates.json | 161832 | 9592794e25432c482920514025c4db1e266844926cc23df64e4a6c58c6b54ba6 |
| data/polarity.json | 11817 | 8045c9cef09c7f6121e55da5e046b0dd871707c53c8793b91f64bfe1268e4b46 |
| data/table_values.json | 279793 | 599ea29e95aa8a2fdb49a098ce219a0e70d6e3139671afae0e3230cdee6a23b4 |
| figures/fig2_tts_scaling.pdf | 51568 | 0013f87e4a0ed300647a7fdbde1923c554f8ac1f062c404717102899e0fb1457 |
| figures/fig2_tts_scaling.png | 231457 | ccf7ed815b9a223eabd9042b5b60a6e283cf03e476912a2135ad5a4af19716b8 |
| figures/fig3_prop1_verifier_auc.pdf | 92221 | 5c5b53bbcd175ffb17f6dcebcbab7c83bed7c573dfe3daca773aece3f1a58641 |
| figures/fig3_prop1_verifier_auc.png | 318017 | 8975928989aec65c1db0b5451f17da54b47e7c39a84517ce890f1600029cdff3 |
| figures/fig4_grounding_maps/fig4_checklist_atlas.pdf | 614791 | a978a3fa593799c4c9181611af2ee5e20828fd66afb56e088348c16b06a98f1f |
| figures/fig4_grounding_maps/fig4_direction_contrasts.pdf | 178294 | 5a7598c8781e2a29b7dbd3850d7c2482ef62b173fc7b2e3b0fdd9bde4581638f |
| figures/fig4_grounding_maps/fig4_grounding_maps.pdf | 170202 | 1b8cf22846846c214237193299380c08cf05aa880921b15cf674290a544e0e67 |
| figures/fig4_grounding_maps/fig4_vgmed_reference.pdf | 117845 | 536ac44e85c29c50e772168afddd4148d7e0ee006d26ec503b43446ae8f5b185 |
| figures/fig4_grounding_maps/manifest.json | 813 | acf6378fb3a539d9440221bff0a572c7fddc095ca69800d7a963750793e31337 |
| review.pdf | 75887 | 04cbeacab0aebcd328618a26f4447c6e870738de05b3b153e2fdb2242d2f61ef |
| review.tex | 696 | a97232d9e7c187237af6a190442f5d51282204db234537da08bc46e27943e05f |
| tables/table1_main.tex | 6894 | e4592fcb6ef4b958b383daa54d2cd0cd550921c7fcc025e1435d6211a7c1e67b |
| tables/table2_prop1_and_stage1.tex | 4699 | 43cb1771de530b5a72c6bba91b2c39d8f95a1bd7a3ab7ab855e63aab0c004d48 |
| tables/table3_ablations.tex | 3727 | f8c61f3f48d888d3507c587adef566e548af4528db2deb8ccac12a8a1f0b912e |
| tables/table4_tts_and_compute.tex | 4746 | b0c54d7a87efb89eb3cbb5798b0e77774eb4e7b0dbaf7cb0cad6fb05e09d7d67 |
| tables/table_app_3seed.tex | 4126 | e50803a7488bed4d2bb90335910c0c5ec5f75b31e26dbde199fc85b9e5460a26 |
| tables/table_app_intervals.tex | 4888 | 2b51d1ad7dd7a4f16d827bbe9a5eb1d4965c57ff3ce352caef45a511f1d25fcf |
| tables/table_app_parsing.tex | 6902 | c3a029792b850bb0329a4500a2653318945d535106749a60d983a795d7db33c0 |

### Source figures

The originals are archived under outputs/story/publication_sources with their exact prior bytes. The publication copies remove the plotting library version from the PDF generator metadata. All 11 source pages rendered identically and all original text, dimensions, object streams and offsets were preserved.

| Path | Bytes | SHA-256 |
| --- | ---: | ---: |
| fig3_prop1_verifier_auc.pdf | 92221 | cb464f64322eb2e301e45a83faa5a1abf5aed43045e8d2258d4fb8b7a6b1eeff |
| fig4_grounding_maps/fig4_checklist_atlas.pdf | 614791 | 4a270bd87821c689a8467ec335c084b4ac0ea845aa7c7d4c540e38522e184a2c |
| fig4_grounding_maps/fig4_direction_contrasts.pdf | 178294 | c88a3a855efe68baedb9e1fe8f07a91251db550cac5e7b5d4739e02e9672bdb4 |
| fig4_grounding_maps/fig4_grounding_maps.pdf | 170202 | dc8fa9a1df281c59f1548250bb704a95be6be97e5d281d76cdb1da4c784bc0a8 |
| fig4_grounding_maps/fig4_vgmed_reference.pdf | 117845 | 7b3e10087ceb1447bee9924d0cbd8bf46428f42a8568c60afc715afa95bc4a4e |
| fig4_grounding_maps/manifest.json | 813 | 018a8eea558b009e634a449f0d62bb05baf8cd5b5f391e96f14d104db6f89e25 |

### Reproduction inputs

The release source revision is e5ae2e6b42372bc0852080090377070f331be991. All four data configurations passed 809 tests each. Use scripts/export_acl2027_paper.py with the local Ops directory, plotting interpreter, offline Tectonic and bundle. Its check mode replays the full release without replacing files.

| Record | SHA-256 |
| --- | ---: |
| export_acl2027_paper.py | 61c013041abf59cf627689b3a5ffa5fe9e4c0a6807a13a97db3224709b01ff3d |
| paper_bundle.py | f493bf67daa0fa484e2af07936230c89bbae12703b077de4b0c69429bd145d31 |
| paper_evidence.py | ffe23f86ac508d2aabf7dfdfe411bfe06e90a91ad2ba54bacb96dad1b3f3c859 |
| paper_lint.py | 7c6f86ef1ba955a1c6d8fa09fc1a04c65d1aececcbcba943d45a10f80ad08ea7 |
| paper_records.py | 929900978eea5828cf1128491d2615b0135f7227acac9037c47f8f95b5bb1231 |
| paper_tables.py | 2aa8429b00a88a19aea3047562282abd68465852749bab48d4ae98bb0151b342 |
| plot_paper_scaling.py | 672ef7667c20cf5e025bc6d5f06c06faa9a35ba0802f00d31d31f79b0b09ba07 |
| plot_prop1.py | ce7a2a4affdd85b66ebfe0066ca15504d184fe54b297b3db80577aca7f502aa3 |
| plot_story_maps.py | 1e190a83dd659f7146772c84f0e270b1549991365a870b3fdd01643b522c5b31 |
| paper guard | 5bcdf5e1df2d10e10b30ab7edeb691ed66a6d1d6cb7db28719555849a8319827 |
| paper_check guard | 2d3c41b1e50c1ec550e1d40d2178f1f8e0b11c306581adfdc65c7531bc20e1ce |
| Training inventory | 3991b1dcb10156bfe1be2d491361aa4cea6660ef2b8fc93d648fe73a074fbc19 |
| Clinical and paired ledger | 1a2431d5de0620df5f0e6fbcaa371e4fc86b28dad7917e574cdc91ebb6ad19db |
| Publication receipt | f3b156585dfbb7e612f30f72cabd314d4063c2f2285c976eab3ade7535f25519 |
| Policy | 39eeb8cad7e1c6c72039ae71310f6231d33bdafe1cc07a7a5ec37a3ce0c554d7 |
