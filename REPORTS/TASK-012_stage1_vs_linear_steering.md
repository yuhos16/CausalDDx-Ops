# TASK-012 · Match the realized visual perturbation on training cases

## Match the realized visual perturbation on training cases · 2026-12-19T05:08:53Z

The global linear control adds the same vector to every projected visual token. Its direction is the unit vector from the average negative training representation to the average positive one. Each image contributes its mean token vector once. Check all 341 paired Derm7pt and 1,968 SkinCon training IDs against the locked training corpus. Seven checklist and 38 seen SkinCon findings use the full explicit annotations on those training IDs, matching the original editor.

For each of the ten held-out names, use the difference of two soft training prototypes. The weights come from the same frozen gallery scores and temperature as the spatial editor, without any held-out annotations. Only the locked spatial editor additionally projects away seen training scores. Any difference in transfer consequently includes the choice of direction as well as the spatial parameterization.

For each concept, measure the squared norm of the actual spatial edit per visual token, after both BF16 casts. Average tokens within each image first, then weight each training image and both directions equally. Set the linear amplitude to the square root of that estimate. Measure the remaining training mismatch after BF16 casting. No operating point uses a test decision or an independent probe coefficient. Both signs and the cyclic control are computed before selecting the sign opposite to each test annotation.

Training SHA-256 eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea. Source corpus SHA-256 0425d010d1a4873460a70d5ae218e28ec618e7d07bf934dfbb256e553233a70c. Design SHA-256 d1c6fc43761dae221e8e99a4e1a6545c9bed661f3e2f543bb2732dd7e2647ee3. Source revision 260d711bad46a20705230def7b30e4047079341b.

## Lock global amplitudes before the paired audit · 2026-12-19T05:10:33Z

All 110 concept amplitudes were set on training representations. The ratio is realized linear RMS divided by realized FiLM RMS on the same training examples. It can differ from one after rounding. Both models keep their exact gallery and frozen classifier identities. Calibration SHA-256 a5d657b498d4ec2ae7ab86b0d258081225ff996fd170bfaff2ea821a782283b1.

| Family | Domain | Training features SHA-256 | FiLM axes SHA-256 | Linear unit vectors SHA-256 | Held-out retrieval SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | db64fc396be09de1682844cfbcb92afe4729871359c463faa26833af49b606f2 | 974c9cae8fd67068d2c6bfec8a6e2d599b1a57afe2b6eeee9949040756ba15de | a418181702d5360aea9978edc3caa916d4d9c07c446ad30704d498fe5b9e5aa6 | — |
| q9 | SkinCon | af0f37b8219405b10a929b47fbf3fd1dc0868c46a7624832db669a6140392f0d | 2ac8c67c0a3e3efcb5656dd9f480842ecf55fd3eb9a6fdd670a30a9b3d85e338 | b425a0379331467a75c8f4a4f59130458d47a7b2777b34d8f35eafef65bc68e0 | 905b604d8c213347e44683aca3fa540ac6fcec6bdc742490f4a67329b25bac4b |
| mg4 | Derm7pt | 5701731564c2f68efb5f41fe00591014b88e308d6058249aab1fa5ef35fbf448 | 050d947b20abee74989580e0f0f85ca3b7bd211a596202cf8af12d70b13d8201 | 77336f5a92aed995fbbd097597676c41b4c29bad81ddba884612917ca372a44f | — |
| mg4 | SkinCon | e708e80f0cd332f6b4fefeb1aeafd3df1cd71bcf77eb5450aa73e9ed4632dfcf | 3a98881e72f74af36a2cf9e4bd3ed81793a19252a81fd10f0c74f413896aead9 | fc0698343d8ceef28b24f2937cd61be4c6f39d7a93977b29992682fd744d40c4 | 44a76b9b0a948c3d21d37cfebf7eec40f542d0a2f9e2dd12a5f36814d3460ea3 |

| Family | Domain | Finding | Train positives | Amplitude | RMS ratio |
| --- | --- | --- | ---: | ---: | ---: |
| q9 | Derm7pt | atypical pigment network | 72 | 1.820948 | 0.999762 |
| q9 | Derm7pt | blue-whitish veil | 68 | 3.438014 | 1.000032 |
| q9 | Derm7pt | dotted or linear irregular vessels | 21 | 2.371482 | 0.999802 |
| q9 | Derm7pt | irregular dots or globules | 154 | 1.829661 | 1.001007 |
| q9 | Derm7pt | irregular pigmentation | 100 | 4.355062 | 0.999865 |
| q9 | Derm7pt | irregular streaks | 79 | 2.045337 | 0.999790 |
| q9 | Derm7pt | regression structures | 84 | 2.537958 | 1.000252 |
| q9 | SkinCon | Abscess | 3 | 6.116714 | 0.999986 |
| q9 | SkinCon | Acuminate | 3 | 4.861187 | 0.999983 |
| q9 | SkinCon | Atrophy | held out | 3.423935 | 0.999992 |
| q9 | SkinCon | Black | 50 | 2.802909 | 0.999527 |
| q9 | SkinCon | Blue | 1 | 7.500268 | 1.000190 |
| q9 | SkinCon | Brown(Hyperpigmentation) | 455 | 2.406363 | 1.000065 |
| q9 | SkinCon | Bulla | held out | 3.394204 | 0.999789 |
| q9 | SkinCon | Burrow | 3 | 4.014395 | 0.999910 |
| q9 | SkinCon | Comedo | 16 | 3.525163 | 1.000750 |
| q9 | SkinCon | Crust | 286 | 3.152929 | 1.000431 |
| q9 | SkinCon | Cyst | 2 | 6.716576 | 1.000090 |
| q9 | SkinCon | Dome-shaped | 67 | 3.310132 | 0.999921 |
| q9 | SkinCon | Erosion | 114 | 2.484835 | 0.999688 |
| q9 | SkinCon | Erythema | 1314 | 3.243322 | 0.999947 |
| q9 | SkinCon | Excoriation | 27 | 2.553643 | 1.000087 |
| q9 | SkinCon | Exophytic/Fungating | 20 | 3.569162 | 0.999885 |
| q9 | SkinCon | Exudate | held out | 3.573823 | 1.000068 |
| q9 | SkinCon | Fissure | held out | 3.608909 | 0.999927 |
| q9 | SkinCon | Flat topped | 13 | 2.850573 | 0.999092 |
| q9 | SkinCon | Friable | 85 | 3.170823 | 1.000006 |
| q9 | SkinCon | Gray | 1 | 8.025784 | 0.999872 |
| q9 | SkinCon | Induration | 24 | 3.049679 | 1.000019 |
| q9 | SkinCon | Lichenification | 21 | 2.832244 | 1.000168 |
| q9 | SkinCon | Macule | 7 | 4.058324 | 1.000634 |
| q9 | SkinCon | Nodule | 100 | 3.130727 | 1.000034 |
| q9 | SkinCon | Papule | 712 | 3.263133 | 1.000035 |
| q9 | SkinCon | Patch | 91 | 2.690662 | 1.000233 |
| q9 | SkinCon | Pedunculated | 14 | 5.635180 | 0.999997 |
| q9 | SkinCon | Pigmented | 1 | 6.174414 | 1.000177 |
| q9 | SkinCon | Plaque | 1230 | 2.416400 | 1.000077 |
| q9 | SkinCon | Poikiloderma | 3 | 5.168809 | 0.999463 |
| q9 | SkinCon | Purple | 41 | 3.041201 | 1.001126 |
| q9 | SkinCon | Purpura/Petechiae | 6 | 4.888149 | 1.000016 |
| q9 | SkinCon | Pustule | held out | 4.249628 | 1.000028 |
| q9 | SkinCon | Salmon | 5 | 4.936365 | 0.999994 |
| q9 | SkinCon | Scale | 420 | 3.633251 | 1.000055 |
| q9 | SkinCon | Scar | held out | 3.331741 | 1.000044 |
| q9 | SkinCon | Sclerosis | 17 | 2.722762 | 0.999830 |
| q9 | SkinCon | Telangiectasia | held out | 3.533471 | 1.000131 |
| q9 | SkinCon | Translucent | 9 | 3.731964 | 0.999771 |
| q9 | SkinCon | Ulcer | held out | 3.494353 | 1.000149 |
| q9 | SkinCon | Umbilicated | held out | 3.577178 | 0.999969 |
| q9 | SkinCon | Vesicle | held out | 3.478201 | 0.999867 |
| q9 | SkinCon | Warty/Papillomatous | 25 | 4.009380 | 0.999981 |
| q9 | SkinCon | Wheal | 16 | 2.984559 | 1.000197 |
| q9 | SkinCon | White(Hypopigmentation) | 167 | 3.167471 | 1.000037 |
| q9 | SkinCon | Xerosis | 23 | 2.907014 | 0.999948 |
| q9 | SkinCon | Yellow | 151 | 2.709815 | 1.000136 |
| mg4 | Derm7pt | atypical pigment network | 72 | 6.856369 | 1.000035 |
| mg4 | Derm7pt | blue-whitish veil | 68 | 7.274864 | 0.999957 |
| mg4 | Derm7pt | dotted or linear irregular vessels | 21 | 9.144006 | 1.000119 |
| mg4 | Derm7pt | irregular dots or globules | 154 | 6.701846 | 0.999924 |
| mg4 | Derm7pt | irregular pigmentation | 100 | 7.342771 | 0.999952 |
| mg4 | Derm7pt | irregular streaks | 79 | 6.204427 | 0.999892 |
| mg4 | Derm7pt | regression structures | 84 | 6.585197 | 0.999989 |
| mg4 | SkinCon | Abscess | 3 | 10.369370 | 0.999984 |
| mg4 | SkinCon | Acuminate | 3 | 17.777544 | 0.999911 |
| mg4 | SkinCon | Atrophy | held out | 12.905535 | 0.999975 |
| mg4 | SkinCon | Black | 50 | 11.281017 | 0.999999 |
| mg4 | SkinCon | Blue | 1 | 25.345861 | 1.000012 |
| mg4 | SkinCon | Brown(Hyperpigmentation) | 455 | 6.647077 | 0.999966 |
| mg4 | SkinCon | Bulla | held out | 13.148315 | 1.000056 |
| mg4 | SkinCon | Burrow | 3 | 11.776431 | 1.000076 |
| mg4 | SkinCon | Comedo | 16 | 9.312617 | 1.000079 |
| mg4 | SkinCon | Crust | 286 | 6.710439 | 1.000089 |
| mg4 | SkinCon | Cyst | 2 | 25.251659 | 1.000079 |
| mg4 | SkinCon | Dome-shaped | 67 | 8.500995 | 0.999926 |
| mg4 | SkinCon | Erosion | 114 | 6.840635 | 0.999931 |
| mg4 | SkinCon | Erythema | 1314 | 10.254227 | 0.999942 |
| mg4 | SkinCon | Excoriation | 27 | 6.784506 | 0.999977 |
| mg4 | SkinCon | Exophytic/Fungating | 20 | 13.279113 | 0.999960 |
| mg4 | SkinCon | Exudate | held out | 13.296304 | 1.000033 |
| mg4 | SkinCon | Fissure | held out | 13.020633 | 1.000041 |
| mg4 | SkinCon | Flat topped | 13 | 10.080512 | 1.000018 |
| mg4 | SkinCon | Friable | 85 | 11.377378 | 0.999982 |
| mg4 | SkinCon | Gray | 1 | 18.401302 | 1.000039 |
| mg4 | SkinCon | Induration | 24 | 9.247931 | 1.000099 |
| mg4 | SkinCon | Lichenification | 21 | 12.250596 | 0.999835 |
| mg4 | SkinCon | Macule | 7 | 9.913590 | 0.999938 |
| mg4 | SkinCon | Nodule | 100 | 11.571069 | 1.000049 |
| mg4 | SkinCon | Papule | 712 | 9.889328 | 0.999993 |
| mg4 | SkinCon | Patch | 91 | 9.818053 | 1.000101 |
| mg4 | SkinCon | Pedunculated | 14 | 14.846976 | 1.000057 |
| mg4 | SkinCon | Pigmented | 1 | 17.978640 | 1.000030 |
| mg4 | SkinCon | Plaque | 1230 | 6.721321 | 0.999991 |
| mg4 | SkinCon | Poikiloderma | 3 | 12.567214 | 1.000103 |
| mg4 | SkinCon | Purple | 41 | 12.145075 | 0.999990 |
| mg4 | SkinCon | Purpura/Petechiae | 6 | 17.519199 | 0.999938 |
| mg4 | SkinCon | Pustule | held out | 17.579519 | 1.000064 |
| mg4 | SkinCon | Salmon | 5 | 12.599979 | 1.000099 |
| mg4 | SkinCon | Scale | 420 | 6.523321 | 1.000023 |
| mg4 | SkinCon | Scar | held out | 14.483278 | 1.000077 |
| mg4 | SkinCon | Sclerosis | 17 | 9.263753 | 0.999989 |
| mg4 | SkinCon | Telangiectasia | held out | 12.855311 | 0.999934 |
| mg4 | SkinCon | Translucent | 9 | 10.092706 | 0.999963 |
| mg4 | SkinCon | Ulcer | held out | 12.818904 | 1.000046 |
| mg4 | SkinCon | Umbilicated | held out | 10.216372 | 1.000119 |
| mg4 | SkinCon | Vesicle | held out | 14.334350 | 1.000066 |
| mg4 | SkinCon | Warty/Papillomatous | 25 | 13.966811 | 0.999945 |
| mg4 | SkinCon | Wheal | 16 | 8.659824 | 1.000018 |
| mg4 | SkinCon | White(Hypopigmentation) | 167 | 6.963155 | 1.000089 |
| mg4 | SkinCon | Xerosis | 23 | 11.965611 | 1.000061 |
| mg4 | SkinCon | Yellow | 151 | 7.132757 | 0.999958 |

## Audit the spatial and linear edits with common readouts · 2026-12-19T05:47:30Z

Both policies use identical test features, sign choices, readout coefficients, prompt templates, verbalizers and cyclic alternative concepts. The comparison covers 33,773 checklist and SkinCon queries per backbone. Both directions were sealed before opening the labels. The separately frozen decoder was queried for the unedited input and four edit conditions in each direction. These are interventions on model representations with no patient outcome interpretation.

### Paired differences

Every entry subtracts the linear result from the FiLM result in percentage points. The interval is a paired 95% percentile interval from 10,000 draws with seed 2027. Resample paired cases on Derm7pt and content groups on SkinCon. Qwen3.5-9B is abbreviated q9 and MedGemma-4B mg4. A positive difference favors the higher rate for FiLM. More wrong-concept crossings weaken the evidence for specificity. The final column compares the two target-minus-control crossing margins.

| Family | Domain | Names | Probe flip | Positive peers preserved | Selective flip | Decoder margin |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | seen | -1.16 [-1.76, -0.65] | +47.11 [+44.89, +49.30] | +31.54 [+27.29, +35.86] | +77.67 [+74.98, +80.32] |
| q9 | SkinCon | seen | -1.31 [-1.50, -1.13] | +36.42 [+35.72, +37.14] | +59.15 [+57.73, +60.58] | +34.11 [+33.08, +35.14] |
| q9 | SkinCon | unseen | -51.33 [-52.77, -49.89] | +30.90 [+29.92, +31.92] | -5.54 [-7.71, -3.34] | -14.31 [-15.65, -12.99] |
| mg4 | Derm7pt | seen | -0.28 [-0.56, -0.05] | +47.85 [+45.79, +49.92] | +30.50 [+26.26, +34.80] | +84.63 [+80.92, +88.22] |
| mg4 | SkinCon | seen | -0.39 [-0.47, -0.31] | +35.20 [+34.54, +35.87] | +59.19 [+57.79, +60.57] | +32.96 [+31.88, +34.07] |
| mg4 | SkinCon | unseen | -47.80 [-49.14, -46.43] | +30.81 [+29.69, +31.93] | -7.60 [-9.40, -5.81] | -10.42 [-12.34, -8.58] |


| Family | Domain | Names | Erase | Inject | Detected positives preserved | Target decoder flip | Wrong decoder flip |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | seen | +0.00 [+0.00, +0.00] | -1.41 [-2.12, -0.80] | +39.98 [+36.10, +43.68] | +54.21 [+51.42, +56.97] | -23.47 [-25.67, -21.35] |
| q9 | SkinCon | seen | +0.00 [+0.00, +0.00] | -1.38 [-1.58, -1.19] | +40.53 [+39.65, +41.43] | +45.12 [+44.32, +45.92] | +11.01 [+10.33, +11.67] |
| q9 | SkinCon | unseen | -20.99 [-31.25, -11.27] | -51.73 [-53.18, -50.27] | +27.77 [+26.68, +28.88] | -0.05 [-0.56, +0.47] | +14.27 [+12.98, +15.53] |
| mg4 | Derm7pt | seen | +0.00 [+0.00, +0.00] | -0.34 [-0.68, -0.06] | +41.28 [+37.29, +45.27] | +64.79 [+61.77, +67.92] | -19.84 [-22.46, -17.13] |
| mg4 | SkinCon | seen | +0.00 [+0.00, +0.00] | -0.41 [-0.50, -0.32] | +38.77 [+37.97, +39.59] | +32.27 [+31.22, +33.31] | -0.69 [-1.31, -0.07] |
| mg4 | SkinCon | unseen | -16.47 [-25.93, -7.81] | -48.24 [-49.56, -46.85] | +26.04 [+24.98, +27.15] | -8.56 [-9.82, -7.30] | +1.86 [+0.36, +3.41] |

### Independent frozen readouts

All rates are percentages with counts. Analyze flips only when the original probe decision is correct. Erase and inject correspond to originally positive and negative labels. Positive peers count all other annotated positives once per edit. Preservation means that the peer classification stayed unchanged, including previous errors. Detected peers restrict this to correct positive peers. Selective flip requires at least one such peer, a successful target flip and retention of every detected positive peer.

The held-out rows use ten SkinCon names that did not supply any training labels to either editor. The independent probes can have supervision on those names. Matched edit size does not equate the functional form, direction learner or optimization history of the two systems.

| Family | Domain | Names | Edit | Flip | Erase | Inject | Positive peers | Detected peers | Selective flip |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | seen | FiLM | 98.84 (2,134/2,159) | 100.00 (381/381) | 98.59 (1,753/1,778) | 98.24 (4,120/4,194) | 98.69 (2,256/2,286) | 97.76 (874/894) |
| q9 | Derm7pt | seen | Linear | 100.00 (2,159/2,159) | 100.00 (381/381) | 100.00 (1,778/1,778) | 51.12 (2,144/4,194) | 58.71 (1,342/2,286) | 66.22 (592/894) |
| q9 | SkinCon | seen | FiLM | 98.69 (22,836/23,139) | 100.00 (1,255/1,255) | 98.62 (21,581/21,884) | 97.16 (72,281/74,395) | 98.12 (48,581/49,513) | 94.80 (20,948/22,098) |
| q9 | SkinCon | seen | Linear | 100.00 (23,139/23,139) | 100.00 (1,255/1,255) | 100.00 (21,884/21,884) | 60.74 (45,185/74,395) | 57.58 (28,511/49,513) | 35.64 (7,876/22,098) |
| q9 | SkinCon | unseen | FiLM | 43.09 (2,677/6,213) | 79.01 (64/81) | 42.61 (2,613/6,132) | 96.08 (19,108/19,887) | 98.35 (13,060/13,279) | 41.86 (2,495/5,960) |
| q9 | SkinCon | unseen | Linear | 94.41 (5,866/6,213) | 100.00 (81/81) | 94.34 (5,785/6,132) | 65.18 (12,962/19,887) | 70.59 (9,373/13,279) | 47.40 (2,825/5,960) |
| mg4 | Derm7pt | seen | FiLM | 99.72 (2,130/2,136) | 100.00 (363/363) | 99.66 (1,767/1,773) | 98.26 (4,121/4,194) | 99.13 (2,159/2,178) | 98.67 (893/905) |
| mg4 | Derm7pt | seen | Linear | 100.00 (2,136/2,136) | 100.00 (363/363) | 100.00 (1,773/1,773) | 50.41 (2,114/4,194) | 57.85 (1,260/2,178) | 68.18 (617/905) |
| mg4 | SkinCon | seen | FiLM | 99.61 (23,163/23,253) | 100.00 (1,305/1,305) | 99.59 (21,858/21,948) | 96.99 (72,156/74,395) | 97.72 (50,340/51,515) | 94.72 (21,129/22,306) |
| mg4 | SkinCon | seen | Linear | 100.00 (23,253/23,253) | 100.00 (1,305/1,305) | 100.00 (21,948/21,948) | 61.79 (45,969/74,395) | 58.95 (30,366/51,515) | 35.54 (7,927/22,306) |
| mg4 | SkinCon | unseen | FiLM | 34.11 (2,127/6,236) | 77.65 (66/85) | 33.51 (2,061/6,151) | 94.53 (18,800/19,887) | 97.61 (13,485/13,815) | 32.67 (1,961/6,003) |
| mg4 | SkinCon | unseen | Linear | 81.91 (5,108/6,236) | 94.12 (80/85) | 81.74 (5,028/6,151) | 63.72 (12,672/19,887) | 71.57 (9,887/13,815) | 40.26 (2,417/6,003) |

### Decoder specificity

Use present-versus-absent log odds under the original frozen Stage 1 decoder. Count a crossing only when the original log odds were strictly on the correct side and the edited score is strictly on the opposite side. Apply the target's requested direction to the next concept in case-insensitive alphabetical order with wraparound. The query does not change.

| Family | Domain | Names | Edit | Target | Cyclic | Erase | Cyclic erase | Inject | Cyclic inject |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | seen | FiLM | 99.94 (1,580/1,581) | 3.10 (49/1,581) | 100.00 (638/638) | 1.41 (9/638) | 99.89 (942/943) | 4.24 (40/943) |
| q9 | Derm7pt | seen | Linear | 45.73 (723/1,581) | 26.57 (420/1,581) | 18.34 (117/638) | 20.22 (129/638) | 64.26 (606/943) | 30.86 (291/943) |
| q9 | SkinCon | seen | FiLM | 99.56 (14,151/14,214) | 24.16 (3,434/14,214) | 98.77 (1,692/1,713) | 4.79 (82/1,713) | 99.66 (12,459/12,501) | 26.81 (3,352/12,501) |
| q9 | SkinCon | seen | Linear | 54.43 (7,737/14,214) | 13.15 (1,869/14,214) | 19.44 (333/1,713) | 2.34 (40/1,713) | 59.23 (7,404/12,501) | 14.63 (1,829/12,501) |
| q9 | SkinCon | unseen | FiLM | 97.44 (4,119/4,227) | 36.10 (1,526/4,227) | 30.77 (48/156) | 18.59 (29/156) | 100.00 (4,071/4,071) | 36.77 (1,497/4,071) |
| q9 | SkinCon | unseen | Linear | 97.49 (4,121/4,227) | 21.84 (923/4,227) | 57.05 (89/156) | 9.62 (15/156) | 99.04 (4,032/4,071) | 22.30 (908/4,071) |
| mg4 | Derm7pt | seen | FiLM | 88.62 (911/1,028) | 5.35 (55/1,028) | 82.69 (492/595) | 1.01 (6/595) | 96.77 (419/433) | 11.32 (49/433) |
| mg4 | Derm7pt | seen | Linear | 23.83 (245/1,028) | 25.19 (259/1,028) | 15.97 (95/595) | 22.69 (135/595) | 34.64 (150/433) | 28.64 (124/433) |
| mg4 | SkinCon | seen | FiLM | 78.89 (12,409/15,729) | 16.37 (2,575/15,729) | 70.84 (940/1,327) | 10.40 (138/1,327) | 79.63 (11,469/14,402) | 16.92 (2,437/14,402) |
| mg4 | SkinCon | seen | Linear | 46.62 (7,333/15,729) | 17.06 (2,684/15,729) | 52.68 (699/1,327) | 27.58 (366/1,327) | 46.06 (6,634/14,402) | 16.09 (2,318/14,402) |
| mg4 | SkinCon | unseen | FiLM | 85.02 (3,060/3,599) | 26.65 (959/3,599) | 31.29 (46/147) | 10.20 (15/147) | 87.31 (3,014/3,452) | 27.35 (944/3,452) |
| mg4 | SkinCon | unseen | Linear | 93.58 (3,368/3,599) | 24.78 (892/3,599) | 95.24 (140/147) | 40.82 (60/147) | 93.51 (3,228/3,452) | 24.10 (832/3,452) |

### Other checks

Clean BAcc is the unedited probe average over findings with both labels. The twelve ledger rows repeat the clean BAcc as a readout check. Post-success peer retention has its own method-dependent denominator. Matched erasure and injection margins compare the probe flip rate to the mean over other available same-direction edits on that image. Decoder shifts are mean signed log-odds changes in the intended direction. A dash marks insufficient support.

| Family | Domain | Names | Edit | Clean BAcc % | Positive peers on success % | Matched erase pp (n) | Matched inject pp (n) | Target shift | Cyclic shift |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | seen | FiLM | 68.63 | 98.08 (2,956/3,014) | +97.08 (346) | +97.86 (1770) | +6.627 | +0.016 |
| q9 | Derm7pt | seen | Linear | 68.63 | 47.64 (1,441/3,025) | +4.64 (346) | +18.52 (1770) | +1.215 | +0.843 |
| q9 | SkinCon | seen | FiLM | 64.64 | 97.06 (67,349/69,387) | +99.28 (1245) | +98.29 (21884) | +4.956 | +0.310 |
| q9 | SkinCon | seen | Linear | 64.64 | 60.23 (42,319/70,257) | +50.22 (1245) | +84.22 (21884) | +0.716 | +0.049 |
| q9 | SkinCon | unseen | FiLM | 70.25 | 95.80 (8,093/8,448) | +62.18 (81) | +38.92 (6132) | +2.939 | +0.522 |
| q9 | SkinCon | unseen | Linear | 70.25 | 65.67 (11,776/17,931) | +28.40 (81) | +70.91 (6132) | +1.559 | +0.289 |
| mg4 | Derm7pt | seen | FiLM | 66.25 | 98.06 (2,933/2,991) | +98.19 (327) | +98.03 (1765) | +5.652 | +0.276 |
| mg4 | Derm7pt | seen | Linear | 66.25 | 48.61 (1,456/2,995) | +3.81 (327) | +10.35 (1765) | +0.878 | +0.658 |
| mg4 | SkinCon | seen | FiLM | 65.90 | 96.91 (68,109/70,278) | +98.67 (1297) | +99.23 (21948) | +6.458 | +0.992 |
| mg4 | SkinCon | seen | Linear | 65.90 | 61.26 (43,203/70,519) | +51.29 (1297) | +84.15 (21948) | +3.562 | -0.428 |
| mg4 | SkinCon | unseen | FiLM | 71.82 | 94.20 (6,463/6,861) | +60.41 (85) | +29.86 (6151) | +6.830 | +1.567 |
| mg4 | SkinCon | unseen | Linear | 71.82 | 63.23 (9,879/15,625) | +22.63 (85) | +59.82 (6151) | +8.180 | +0.104 |

### Restricted cohorts

Keep all controls, thresholds and training amplitudes fixed. Each estimate is a FiLM-minus-linear difference in percentage points. The exclusions follow the previous review lists.

| Family | Domain | Names | Review | Cases | Groups | Flip | Positive peers | Selective flip | Decoder flip | Decoder margin |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | seen | Derm7pt_conservative | 342 | 342 | -1.34 [-2.03, -0.76] | +46.39 [+43.96, +48.78] | +31.42 [+26.74, +36.09] | +53.65 [+50.63, +56.63] | +77.01 [+74.15, +79.87] |
| q9 | Derm7pt | seen | Derm7pt_frozen_train | 386 | 386 | -1.19 [-1.81, -0.67] | +47.01 [+44.76, +49.21] | +31.50 [+27.20, +35.82] | +54.05 [+51.20, +56.79] | +77.25 [+74.50, +79.87] |
| q9 | Derm7pt | seen | Derm7pt_single_view | 393 | 393 | -1.16 [-1.76, -0.66] | +47.10 [+44.87, +49.29] | +31.69 [+27.33, +36.00] | +54.07 [+51.28, +56.87] | +77.57 [+74.86, +80.22] |
| q9 | SkinCon | seen | SkinCon_restricted | 602 | 600 | -1.35 [-1.55, -1.16] | +36.25 [+35.51, +36.99] | +58.74 [+57.28, +60.16] | +45.01 [+44.16, +45.87] | +33.96 [+32.89, +35.06] |
| q9 | SkinCon | unseen | SkinCon_restricted | 602 | 600 | -51.81 [-53.29, -50.32] | +30.78 [+29.74, +31.83] | -6.23 [-8.49, -3.96] | +0.00 [-0.53, +0.55] | -14.63 [-16.02, -13.27] |
| mg4 | Derm7pt | seen | Derm7pt_conservative | 342 | 342 | -0.33 [-0.65, -0.05] | +47.29 [+45.06, +49.56] | +30.58 [+26.03, +35.23] | +65.30 [+62.01, +68.62] | +84.13 [+80.17, +87.97] |
| mg4 | Derm7pt | seen | Derm7pt_frozen_train | 386 | 386 | -0.29 [-0.58, -0.05] | +47.72 [+45.63, +49.79] | +30.34 [+25.95, +34.66] | +64.51 [+61.47, +67.61] | +84.10 [+80.39, +87.75] |
| mg4 | Derm7pt | seen | Derm7pt_single_view | 393 | 393 | -0.28 [-0.57, -0.05] | +47.80 [+45.69, +49.88] | +30.52 [+26.13, +34.86] | +64.94 [+61.85, +67.99] | +84.67 [+80.93, +88.24] |
| mg4 | SkinCon | seen | SkinCon_restricted | 602 | 600 | -0.41 [-0.50, -0.33] | +35.09 [+34.41, +35.79] | +58.80 [+57.39, +60.20] | +32.39 [+31.31, +33.48] | +33.25 [+32.15, +34.38] |
| mg4 | SkinCon | unseen | SkinCon_restricted | 602 | 600 | -48.10 [-49.47, -46.68] | +30.86 [+29.69, +32.06] | -7.97 [-9.75, -6.10] | -8.34 [-9.67, -7.06] | -10.04 [-11.99, -8.21] |

### Realized test edit sizes

Average over images, concepts and both directions, measuring the root mean square norm per token. The ratio columns summarize concept-wise linear over FiLM ratios. No ratio was used to rescale test edits.

| Family | Domain | Names | FiLM RMS | Linear RMS | Min ratio | Median ratio | Max ratio |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | seen | 2.78778 | 2.76969 | 0.98909 | 0.99437 | 0.99674 |
| q9 | SkinCon | seen | 4.14184 | 4.13859 | 0.98766 | 0.99857 | 1.01562 |
| q9 | SkinCon | unseen | 3.58542 | 3.57477 | 0.99618 | 0.99696 | 0.99836 |
| mg4 | Derm7pt | seen | 7.22935 | 7.21343 | 0.98346 | 0.99914 | 1.01420 |
| mg4 | SkinCon | seen | 12.49006 | 12.48856 | 0.95537 | 0.99883 | 1.01065 |
| mg4 | SkinCon | unseen | 13.58997 | 13.57995 | 0.99582 | 0.99958 | 1.00430 |

### VGMED spatial support

All VGMED box queries are positive. A global additive vector has a uniform intended spatial profile. Fractional patch coverage gives its exact overlap with the box union. Tied maxima do not supply a unique location. The comparison uses mass inside the box and excess over uniform, in percentage points, with image-level paired intervals. The FiLM gate is the actual spatial multiplier, normalized over valid tokens separately for each direction. No new concept vector is estimated on VGMED.

| Family | Cohort | Queries | Images | Uniform % | Erase gate % | Inject gate % | Erase excess pp | Inject excess pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | all | 12574 | 12252 | 4.821 | 8.137 | 8.116 | 3.316 [3.170, 3.464] | 3.295 [3.153, 3.441] |
| q9 | dermoscopy | 1014 | 833 | 11.815 | 29.508 | 29.131 | 17.693 [17.103, 18.280] | 17.316 [16.733, 17.895] |
| q9 | dermoscopy_restricted | 1012 | 832 | 11.791 | 29.472 | 29.095 | 17.681 [17.102, 18.258] | 17.304 [16.732, 17.869] |
| q9 | restricted | 12571 | 12250 | 4.817 | 8.128 | 8.107 | 3.311 [3.167, 3.456] | 3.290 [3.149, 3.433] |
| mg4 | all | 12574 | 12252 | 4.821 | 5.731 | 5.956 | 0.911 [0.783, 1.040] | 1.135 [1.005, 1.268] |
| mg4 | dermoscopy | 1014 | 833 | 11.815 | 3.386 | 3.563 | -8.429 [-8.911, -7.955] | -8.252 [-8.734, -7.778] |
| mg4 | dermoscopy_restricted | 1012 | 832 | 11.791 | 3.388 | 3.566 | -8.403 [-8.879, -7.948] | -8.225 [-8.705, -7.770] |
| mg4 | restricted | 12571 | 12250 | 4.817 | 5.732 | 5.957 | 0.915 [0.790, 1.047] | 1.139 [1.011, 1.273] |

The densest tenth of patches carries exactly 10% of uniform mass. The last three columns compare the archived attention and realized BF16 token-change magnitudes to the same uniform baseline. Attention, gates and edit magnitudes need not peak at the same locations. No diagnosis is inferred from these maps.

| Family | Cohort | Erase top tenth % | Inject top tenth % | Attention excess pp | Erase magnitude excess pp | Inject magnitude excess pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | all | 63.658 | 61.464 | 6.825 [6.569, 7.074] | 3.523 [3.378, 3.670] | 3.556 [3.412, 3.702] |
| q9 | dermoscopy | 45.569 | 43.830 | 8.117 [7.374, 8.889] | 18.647 [18.084, 19.210] | 18.715 [18.152, 19.275] |
| q9 | dermoscopy_restricted | 45.561 | 43.822 | 8.081 [7.338, 8.835] | 18.635 [18.081, 19.189] | 18.703 [18.151, 19.253] |
| q9 | restricted | 63.658 | 61.463 | 6.821 [6.567, 7.078] | 3.517 [3.374, 3.664] | 3.551 [3.408, 3.696] |
| mg4 | all | 49.358 | 48.061 | 1.650 [1.541, 1.762] | 1.106 [0.976, 1.238] | 1.465 [1.330, 1.604] |
| mg4 | dermoscopy | 75.254 | 75.583 | -6.137 [-6.377, -5.891] | -8.391 [-8.872, -7.917] | -8.208 [-8.689, -7.733] |
| mg4 | dermoscopy_restricted | 75.247 | 75.576 | -6.129 [-6.370, -5.891] | -8.364 [-8.841, -7.910] | -8.181 [-8.661, -7.725] |
| mg4 | restricted | 49.353 | 48.055 | 1.652 [1.542, 1.765] | 1.110 [0.981, 1.244] | 1.470 [1.335, 1.609] |

### Historical replay

The previous single-direction archive supplies an independent check. The paired study uses the newly sealed, common computation for both arms. The table reports disagreements with the earlier FiLM probe and decoder arrays, including numerical differences due to batching if present. All previously published decisions remain unchanged.

| Family | Domain | Cases | Queries | Edited probe disagreements | Decoder sign disagreements | Mean absolute logit difference | Maximum |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | 395 | 2765 | 0/19355 | 5/8295 | 0.0011076 | 0.3750000 |
| q9 | SkinCon | 646 | 31008 | 51/1488384 | 2199/93024 | 0.0357394 | 0.4375000 |
| mg4 | Derm7pt | 395 | 2765 | 0/19355 | 0/8295 | 0.0000000 | 0.0000000 |
| mg4 | SkinCon | 646 | 31008 | 38/1488384 | 0/93024 | 0.0000000 | 0.0000000 |


| Family | Domain | Labels SHA-256 | Probe SHA-256 | Old report SHA-256 | Old decoder SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | 1ce4fd38ed9ce1bb64d7314b7fe1dab0f36e5c40b857038fb1bad344b32d498f | dd45c73b97830b94670f79e2ba8a2a4d272ed4a52c7cc9a6d6d5d8102343ffd6 | 285ec52fe3c5a65a79beaa0c702bd3dc29e7a80d2afd04052c5ea4bf8c7143a2 | 315454f3e2239806819bda4043f2d21211aae2aabe61c3f37388f6faa54acb96 |
| q9 | SkinCon | 072616dda2c5075444dc78b86ddb997409c8496e15992a303bf9973cb5c288c2 | c1e10e7fdaf4d4107c87482a7cfa4ad5f82f984a2bc7e05ccfc57b5156d56efa | 285ec52fe3c5a65a79beaa0c702bd3dc29e7a80d2afd04052c5ea4bf8c7143a2 | b68931000f488fcd2c347ebfc537996c067d95558fdef0ab653c5d155edde46e |
| mg4 | Derm7pt | 1ce4fd38ed9ce1bb64d7314b7fe1dab0f36e5c40b857038fb1bad344b32d498f | f558bbb9e584f00de5d6e1478455a779269ade8f1e8c75eaef167690012292c9 | a7047c97d985090bb8e21955a65e216e52eb90cb85a5e241d8bdfdce766b3657 | b4cd1cd3bab49916b8d01e0bd4dcd8004c36dd986cd550ded50d2aa4e1d046a3 |
| mg4 | SkinCon | 072616dda2c5075444dc78b86ddb997409c8496e15992a303bf9973cb5c288c2 | deb855421fbe263935e6d8c41d62325c98bf8e2febc23ab6248bd9946a85bce8 | a7047c97d985090bb8e21955a65e216e52eb90cb85a5e241d8bdfdce766b3657 | 8f95ea9f63bf83e724eee0196027eb592aec6f270f3cefdaa06c8315332b9d67 |


| Receipt | SHA-256 |
| --- | ---: |
| fit | a5d657b498d4ec2ae7ab86b0d258081225ff996fd170bfaff2ea821a782283b1 |
| seal | f2b10e2641edc693d7c7fec52b8d9844e6650a4de24a69647b0c1578910f9f99 |
| summary | 92a45170ce936138fd3f81f337d9e0a5354fa3f0811a16c8d79994c2aae7d476 |
| boxes | 4f85aef6922e12662466b79f41d1a240c27740f4ec128faf3a58822c22bf42e6 |
| images_masks | 242b45560916fb3de47e885074af9068648cf15a449fcde8eae02e5734c67f71 |
| missing | 1388 |
| raw | 37c351701ed3fa74c7181478baa1827efb408f97b3ade82a457c008397b4f068 |
| guard steering_fit | eca2240ad608123535563c51dadbb28a555f1f2bd8094b42f6c8c03a02e5c27a |
| guard steering_pair | c0341d7c760dd2e668dd5cf85b9e91375cc2fe23fc391e1d386f98ce2c059558 |
| guard steering_seal | 2da7556f38e325b23377427bfa5828b95a04df9ae0e9af58d499eebd75c1ab11 |
| guard steering_score | 3ad74d3774ab0c080c2b44db19e80ea69000fcacc6064cfb1ee69fe29019f640 |

## Check clinical editor counts and paired intervals from each rank · 2026-12-19T05:59:23Z

A second implementation directly counted the polarity and peer events from the 32 sealed clinical readout shards. Across 67,546 target queries, all paired event totals agreed. The maximum difference across 208 rate contrasts and their 416 interval endpoints was 1.11e-16. This includes the original and exclusion-sensitive cohorts on both model families.

The Derm7pt peer result also holds when restricting to co-occurring positives recognized before the intervention. The FiLM retention advantage in that subset was 39.98 percentage points for Qwen and 41.28 points for MedGemma. On the ten unseen SkinCon targets, FiLM flipped the probe less often than global steering. Its decoder response after subtracting the cyclic control was also lower by 14.31 and 10.42 points respectively. The transfer comparison combines the direction construction with the learned editor. Local retention on seen data alone does not establish unseen efficacy.

### Event counts on the full cohorts

Each cell gives the FiLM numerator, the linear numerator and their common denominator. The target rate conditions on a correct unedited probe. Positive peers use one event per annotated co-occurring positive, including initially missed findings. Detected peers further require the peer to have been classified correctly before editing. The decoder denominator uses the unedited log-odds sign.

| Family | Domain | Names | Target flip | Positive peers retained | Detected peers retained | Decoder flip |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | seen | 2,134 / 2,159 / 2,159 | 4,120 / 2,144 / 4,194 | 2,256 / 1,342 / 2,286 | 1,580 / 723 / 1,581 |
| q9 | SkinCon | seen | 22,836 / 23,139 / 23,139 | 72,281 / 45,185 / 74,395 | 48,581 / 28,511 / 49,513 | 14,151 / 7,737 / 14,214 |
| q9 | SkinCon | unseen | 2,677 / 5,866 / 6,213 | 19,108 / 12,962 / 19,887 | 13,060 / 9,373 / 13,279 | 4,119 / 4,121 / 4,227 |
| mg4 | Derm7pt | seen | 2,130 / 2,136 / 2,136 | 4,121 / 2,114 / 4,194 | 2,159 / 1,260 / 2,178 | 911 / 245 / 1,028 |
| mg4 | SkinCon | seen | 23,163 / 23,253 / 23,253 | 72,156 / 45,969 / 74,395 | 50,340 / 30,366 / 51,515 | 12,409 / 7,333 / 15,729 |
| mg4 | SkinCon | unseen | 2,127 / 5,108 / 6,236 | 18,800 / 12,672 / 19,887 | 13,485 / 9,887 / 13,815 | 3,060 / 3,368 / 3,599 |

For each model we recovered reference labels by lesion and concept, selected deletion for true presences and injection for true absences, counted both methods in nested loops and summed within image groups. We redrew group indices using the original seed 2027, summing the selected integer counts directly. After sorting the 10,000 paired differences, linear interpolation at the 2.5th and 97.5th percentiles reproduced every reported interval. The check shares the original data, cohort masks, group definitions and saved predictions. It does not independently validate annotations or model outputs.

Local verification program SHA-256 49b589c494f1cc69038928acb3d745ae84f89be5a4454f3f368b9ea539f03b48

Source SHA-256 92a45170ce936138fd3f81f337d9e0a5354fa3f0811a16c8d79994c2aae7d476

Second calculation SHA-256 3691599977d680c8e2539aeb951fa65e74a6c7e166f7156b8f0bda698b4b5b72

Guard SHA-256 4fe5ef19bd2c2a81f6b1e0fadbe20b8a56420cf7ccdb5e6e398af1c0c1c3482b
