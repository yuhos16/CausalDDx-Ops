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

## Freeze the training-only reader selection and both calibration rules · 2026-12-19T23:08:43Z

Both families completed 78,012 training questions each. The two fresh intact SFT binary reads matched exactly on every query. The archived values from prior processes can differ as detailed below. Each decision used the unrounded arithmetic mean of present and absent AUC on Derm7pt and SkinCon. The gain compares the higher of the two additive candidates to support alone. The last column gives the deployed weight in the enhanced policy. The matched control always uses zero. Both calibration artifacts and warm-start recipes are fixed.

| Family | Support | γ 0.25 | γ 0.50 | Candidate gain | Candidate γ | Deployed γ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen | 0.958775 | 0.955592 | 0.948812 | -0.003183 | 0.250000 | 0.000000 |
| MedGemma | 0.916430 | 0.915143 | 0.912586 | -0.001287 | 0.250000 | 0.000000 |

### Training results

AUC uses half credit for ties. The pooled column includes both assertions for each question. A constant preference for absence attains q without reading the image. The last column counts concepts with both reference classes, which determines eligibility for present and absent macro AUC. Every represented concept contributes to the pooled macro average.

| Panel | Margin | Queries | q | Present AUC | Absent AUC | Pooled AUC | Macro present | Macro absent | Macro pooled | Both classes |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen · Derm7pt | S | 2387 | 0.757855 | 0.943479 | 0.938754 | 0.959642 | 0.942087 | 0.939656 | 0.953082 | 7/7 |
| Qwen · Derm7pt | Base edit | 2387 | 0.757855 | 0.750098 | 0.706163 | 0.641526 | 0.763525 | 0.687707 | 0.654793 | 7/7 |
| Qwen · Derm7pt | SFT edit | 2387 | 0.757855 | 0.690858 | 0.889710 | 0.825549 | 0.719983 | 0.909429 | 0.826526 | 7/7 |
| Qwen · Derm7pt | min(S, base edit) | 2387 | 0.757855 | 0.943479 | 0.938728 | 0.959637 | 0.942087 | 0.939613 | 0.953071 | 7/7 |
| Qwen · Derm7pt | S + 0.25 SFT edit | 2387 | 0.757855 | 0.938851 | 0.938613 | 0.957847 | 0.939046 | 0.940578 | 0.950952 | 7/7 |
| Qwen · Derm7pt | S + 0.50 SFT edit | 2387 | 0.757855 | 0.929613 | 0.937119 | 0.953698 | 0.932783 | 0.940442 | 0.946414 | 7/7 |
| Qwen · Derm7pt | Polarity only | 2387 | 0.757855 | 0.500000 | 0.500000 | 0.757855 | 0.500000 | 0.500000 | 0.757855 | 7/7 |
| Qwen · IU-Xray | S | 841 | 0.851367 | 0.999419 | 0.999425 | 0.999622 | 0.999899 | 0.997050 | 0.997920 | 9/13 |
| Qwen · IU-Xray | Base edit | 841 | 0.851367 | 0.486050 | 0.972654 | 0.912233 | 0.997021 | 0.952483 | 0.708507 | 9/13 |
| Qwen · IU-Xray | SFT edit | 841 | 0.851367 | 0.568497 | 0.986156 | 0.928806 | 0.858332 | 0.994226 | 0.932720 | 9/13 |
| Qwen · IU-Xray | min(S, base edit) | 841 | 0.851367 | 0.998140 | 0.999212 | 0.998927 | 0.999899 | 0.996789 | 0.999413 | 9/13 |
| Qwen · IU-Xray | S + 0.25 SFT edit | 841 | 0.851367 | 0.999547 | 0.999341 | 0.999497 | 0.999899 | 0.998416 | 0.998475 | 9/13 |
| Qwen · IU-Xray | S + 0.50 SFT edit | 841 | 0.851367 | 0.999397 | 0.999117 | 0.999243 | 0.999862 | 0.999508 | 0.998992 | 9/13 |
| Qwen · IU-Xray | Polarity only | 841 | 0.851367 | 0.500000 | 0.500000 | 0.851367 | 0.500000 | 0.500000 | 0.504541 | 9/13 |
| Qwen · SkinCon | S | 74784 | 0.925880 | 0.976821 | 0.976046 | 0.980740 | 0.920909 | 0.925189 | 0.956551 | 38/38 |
| Qwen · SkinCon | Base edit | 74784 | 0.925880 | 0.882564 | 0.675285 | 0.745829 | 0.875439 | 0.747381 | 0.799762 | 38/38 |
| Qwen · SkinCon | SFT edit | 74784 | 0.925880 | 0.798219 | 0.797082 | 0.813238 | 0.789529 | 0.873774 | 0.824073 | 38/38 |
| Qwen · SkinCon | min(S, base edit) | 74784 | 0.925880 | 0.976697 | 0.974659 | 0.979892 | 0.920717 | 0.907204 | 0.956485 | 38/38 |
| Qwen · SkinCon | S + 0.25 SFT edit | 74784 | 0.925880 | 0.972002 | 0.972903 | 0.976491 | 0.918442 | 0.926225 | 0.951767 | 38/38 |
| Qwen · SkinCon | S + 0.50 SFT edit | 74784 | 0.925880 | 0.961618 | 0.966897 | 0.970592 | 0.909294 | 0.924413 | 0.946099 | 38/38 |
| Qwen · SkinCon | Polarity only | 74784 | 0.925880 | 0.500000 | 0.500000 | 0.925880 | 0.500000 | 0.500000 | 0.925880 | 38/38 |
| MedGemma · Derm7pt | S | 2387 | 0.757855 | 0.865135 | 0.864489 | 0.911019 | 0.853916 | 0.852978 | 0.904938 | 7/7 |
| MedGemma · Derm7pt | Base edit | 2387 | 0.757855 | 0.552087 | 0.524423 | 0.353799 | 0.617200 | 0.548845 | 0.385390 | 7/7 |
| MedGemma · Derm7pt | SFT edit | 2387 | 0.757855 | 0.521315 | 0.711792 | 0.639091 | 0.625380 | 0.725912 | 0.698313 | 7/7 |
| MedGemma · Derm7pt | min(S, base edit) | 2387 | 0.757855 | 0.865114 | 0.812910 | 0.894510 | 0.853866 | 0.800230 | 0.886137 | 7/7 |
| MedGemma · Derm7pt | S + 0.25 SFT edit | 2387 | 0.757855 | 0.863363 | 0.862784 | 0.909902 | 0.853458 | 0.854004 | 0.904523 | 7/7 |
| MedGemma · Derm7pt | S + 0.50 SFT edit | 2387 | 0.757855 | 0.859988 | 0.860611 | 0.907635 | 0.851710 | 0.853693 | 0.903481 | 7/7 |
| MedGemma · Derm7pt | Polarity only | 2387 | 0.757855 | 0.500000 | 0.500000 | 0.757855 | 0.500000 | 0.500000 | 0.757855 | 7/7 |
| MedGemma · IU-Xray | S | 841 | 0.851367 | 0.995676 | 0.995291 | 0.997884 | 0.965099 | 0.947008 | 0.975543 | 9/13 |
| MedGemma · IU-Xray | Base edit | 841 | 0.851367 | 0.829788 | 0.963274 | 0.964013 | 0.914191 | 0.783570 | 0.801904 | 9/13 |
| MedGemma · IU-Xray | SFT edit | 841 | 0.851367 | 0.509430 | 0.993397 | 0.927611 | 0.882675 | 0.930799 | 0.811545 | 9/13 |
| MedGemma · IU-Xray | min(S, base edit) | 841 | 0.851367 | 0.995704 | 0.995117 | 0.997473 | 0.983617 | 0.946125 | 0.971463 | 9/13 |
| MedGemma · IU-Xray | S + 0.25 SFT edit | 841 | 0.851367 | 0.996156 | 0.995413 | 0.997886 | 0.951659 | 0.946435 | 0.974377 | 9/13 |
| MedGemma · IU-Xray | S + 0.50 SFT edit | 841 | 0.851367 | 0.996363 | 0.995302 | 0.997818 | 0.953343 | 0.945283 | 0.981246 | 9/13 |
| MedGemma · IU-Xray | Polarity only | 841 | 0.851367 | 0.500000 | 0.500000 | 0.851367 | 0.500000 | 0.500000 | 0.504541 | 9/13 |
| MedGemma · SkinCon | S | 74784 | 0.925880 | 0.968891 | 0.967204 | 0.968131 | 0.871820 | 0.876579 | 0.940757 | 38/38 |
| MedGemma · SkinCon | Base edit | 74784 | 0.925880 | 0.765351 | 0.672400 | 0.734103 | 0.811804 | 0.757182 | 0.725003 | 38/38 |
| MedGemma · SkinCon | SFT edit | 74784 | 0.925880 | 0.716552 | 0.644205 | 0.711134 | 0.717330 | 0.713885 | 0.749388 | 38/38 |
| MedGemma · SkinCon | min(S, base edit) | 74784 | 0.925880 | 0.963133 | 0.962081 | 0.959845 | 0.868937 | 0.887443 | 0.937886 | 38/38 |
| MedGemma · SkinCon | S + 0.25 SFT edit | 74784 | 0.925880 | 0.967869 | 0.966553 | 0.969278 | 0.872849 | 0.880282 | 0.944668 | 38/38 |
| MedGemma · SkinCon | S + 0.50 SFT edit | 74784 | 0.925880 | 0.965466 | 0.964277 | 0.968813 | 0.871287 | 0.879656 | 0.947310 | 38/38 |
| MedGemma · SkinCon | Polarity only | 74784 | 0.925880 | 0.500000 | 0.500000 | 0.925880 | 0.500000 | 0.500000 | 0.925880 | 38/38 |

### Domain calibration

Each ratio counts strictly positive rewards among contradicted training claims. Uniform gives each explicitly labelled position unit weight. All and First use frequencies of historical training claims with and without later mentions. Paid uses the all-mention denominator and applies duplicate penalties. True means are measured before information weighting. Full precision coefficients remain in the signed recipes. These in-sample results cannot guarantee an on-policy error rate.

| Family | γ | Domain | Claim | δ | τ | Uniform | All | First | Paid | True mean uniform | True mean first |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen | 0.000000 | Derm7pt | present | 0.000000 | 0.125000 | 17/1809 | 451/1891 | 451/1891 | 451/1891 | 0.018039 | 0.474798 |
| Qwen | 0.000000 | Derm7pt | absent | 0.375000 | 6.000000 | 50/578 | 1224/5085 | 1224/5085 | 1224/5085 | 0.311778 | 0.367646 |
| Qwen | 0.000000 | SkinCon | present | 1.000000 | 1.500000 | 1601/69241 | 190/807 | 190/807 | 190/807 | 0.415821 | 0.553703 |
| Qwen | 0.000000 | SkinCon | absent | 0.000000 | 6.000000 | 246/5543 | 57/249 | 57/249 | 57/249 | 0.552822 | 0.616255 |
| Qwen | 0.000000 | IU-Xray | present | 1.250000 | 3.125000 | 0/716 | 0/39 | 0/39 | 0/39 | 0.391551 | 0.417329 |
| Qwen | 0.000000 | IU-Xray | absent | 2.750000 | 6.000000 | 0/125 | 0/41 | 0/41 | 0/41 | 0.405568 | 0.410160 |
| Qwen | 0.000000 | global | present | 0.250000 | 2.125000 | 3397/71766 | 679/2737 | 679/2737 | 679/2737 | 0.492912 | 0.378883 |
| Qwen | 0.000000 | global | absent | 0.375000 | 6.000000 | 234/6246 | 1288/5375 | 1288/5375 | 1288/5375 | 0.512414 | 0.442729 |
| MedGemma | 0.000000 | Derm7pt | present | 0.625000 | 6.000000 | 22/1809 | 612/3390 | 612/3367 | 612/3390 | -0.127426 | 0.013937 |
| MedGemma | 0.000000 | Derm7pt | absent | 1.625000 | 4.250000 | 33/578 | 1151/6684 | 999/6155 | 999/6684 | 0.050022 | 0.223977 |
| MedGemma | 0.000000 | SkinCon | present | 1.625000 | 2.625000 | 1790/69241 | 272/1101 | 272/1101 | 272/1101 | 0.318750 | 0.454685 |
| MedGemma | 0.000000 | SkinCon | absent | 1.375000 | 6.000000 | 178/5543 | 80/378 | 80/378 | 80/378 | 0.348308 | 0.441662 |
| MedGemma | 0.000000 | IU-Xray | present | 2.250000 | 0.375000 | 0/716 | 0/56 | 0/56 | 0/56 | 0.320083 | 0.437788 |
| MedGemma | 0.000000 | IU-Xray | absent | 3.250000 | 4.750000 | 2/125 | 24/113 | 24/113 | 24/113 | 0.388920 | 0.396902 |
| MedGemma | 0.000000 | global | present | 0.875000 | 2.375000 | 3089/71766 | 857/4547 | 857/4524 | 857/4547 | 0.424576 | 0.373447 |
| MedGemma | 0.000000 | global | absent | 1.625000 | 3.750000 | 196/6246 | 1287/7175 | 1135/6646 | 1135/7175 | 0.424079 | 0.372368 |

### Numerical replay on the training fold

Each duplicate intact read agreed exactly within the current batch. This table compares the current intact read against the historical read, separately from the intervention contrast. Positive uses a strict threshold of zero. The last column counts changes in whether the readout was exactly zero.

| Panel | N | Different | Mean absolute | Max absolute | Positive changed | Zero changed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen · Derm7pt | 2387 | 197 | 0.01063050 | 0.25 | 3 | 4 |
| Qwen · IU-Xray | 841 | 39 | 0.00624257 | 0.25 | 1 | 1 |
| Qwen · SkinCon | 74784 | 5218 | 0.00875939 | 0.25 | 31 | 58 |
| MedGemma · Derm7pt | 2387 | 0 | 0.00000000 | 0.0 | 0 | 0 |
| MedGemma · IU-Xray | 841 | 0 | 0.00000000 | 0.0 | 0 | 0 |
| MedGemma · SkinCon | 74784 | 0 | 0.00000000 | 0.0 | 0 | 0 |

### Training receipts

| Family | Object | SHA-256 |
| --- | --- | ---: |
| Qwen | Training comparison | 631fcc9bfa77ce0dab91257f88b047c26014e69013303a80242db23f6d03c05d |
| Qwen | Training receipts | df744cc4abcd728fe433dfd4f88d86eaefdc6ba18f62d929b8ecc0a6a4c4ef91 |
| Qwen | cvc_enh training recipe | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |
| Qwen | cvc_enh cache | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f |
| Qwen | s_only training recipe | a2b43d6436d739628117046cc316dea12ab26a9a80acc3391fbba71c11fa316c |
| Qwen | s_only cache | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f |
| MedGemma | Training comparison | 64a7cfb0e7e520f24154318eec5d96e0c241a718c35692ede0f637dda6ca5ea0 |
| MedGemma | Training receipts | 905c39512f1898894d89453b7c0d067f5a3fd12e854a34b665876a0bdf4ff69c |
| MedGemma | cvc_enh training recipe | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d |
| MedGemma | cvc_enh cache | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 |
| MedGemma | s_only training recipe | f4b3761f7314a1a77ed6c720bd26c4c389b47552f113e3163adc0e87fa411747 |
| MedGemma | s_only cache | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 |

## Seal both families before held-out label joins · 2026-12-19T23:27:01Z

Reopened both directions and the intact readout at 34,380 held-out questions per family. All sixteen completion markers and their prediction shards agree with the locked training decisions. No answer join has been executed for this comparison.

Historical seal cbd4a9f1dd368c0875606aede59750011c300c2d9baf9d23928b2160fc981836. Training decisions 63206edef588bbf4c9abcd7f409739ed25c8e7c44c5409f4772710e07c1a1d09. New held-out seal 6e93c85fcb7c4d53cfe086c02d323198b7a751306d5b2de453d6c88369ae6964.

Each duplicate intact read agreed exactly within the current batch. This table compares the current intact read against the historical read, separately from the intervention contrast. Positive uses a strict threshold of zero. The last column counts changes in whether the readout was exactly zero.

| Panel | N | Different | Mean absolute | Max absolute | Positive changed | Zero changed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen · Derm7pt | 2765 | 0 | 0.00000000 | 0.0 | 0 | 0 |
| Qwen · SkinCon | 31008 | 0 | 0.00000000 | 0.0 | 0 | 0 |
| Qwen · IU-Xray | 607 | 0 | 0.00000000 | 0.0 | 0 | 0 |
| MedGemma · Derm7pt | 2765 | 0 | 0.00000000 | 0.0 | 0 | 0 |
| MedGemma · SkinCon | 31008 | 0 | 0.00000000 | 0.0 | 0 | 0 |
| MedGemma · IU-Xray | 607 | 0 | 0.00000000 | 0.0 | 0 | 0 |
