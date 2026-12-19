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
