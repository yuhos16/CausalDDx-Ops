# TASK-030 · Verification and detailed evidence

## Registration

The three fixed training endpoints follow TASK-029. The first is the matched MedGemma process control (0.125, 0, unmapped floor 1). Qwen runs (0.25, 0.015) followed by (0.25, 0.025), both at floor 0.25. Each preserves the corresponding TASK-027 settings except the run name and binding coefficient. Training uses 19,200 prompts in their registered order with eight rollouts per prompt. No Derm1M training pair is eligible. Zero dose suppresses all pair assignment on MedGemma. Both Qwen policies use a 200-update warmup. No performance signal changes the order, endpoint or dose.

The four MedGemma policies share paired draws. The process factor includes the mean faithfulness gate, clinical shaping and duplicate handling. The Qwen analysis includes all six pairwise contrasts among four fixed binding doses. Historical MedGemma process variants are shown separately. The fixed-text and autonomous regeneration endpoints are distinct from the standard reciprocal test, leading questions and risk analysis. Specialty evaluation reuses the sealed TASK-028 inputs. No external API or test-based choice is authorized.

## Verify sampled diagnosis spans and all three training recipes · 2026-12-25T17:41:06Z

The registered seed-2027 schedule preserves all prompt positions across the two backbones. The 54 editor directions at both polarities yielded 108 eligible probes in the three in-domain sources and zero of 108 in Derm1M per policy. The direct and observation answer encoders reproduced the reference token spans on both tokenizers across 338,106 checks including the second Qwen dose on the 56,351 training rows. These encoder checks cover legacy paths. We audited sampled diagnosis spans separately.

We replayed archived TASK-025 training responses from saved queues at 3, 200 and 400. The sampled-label implementation used a decode-only tokenizer wrapper on every aligned first-mention path. An independent exhaustive search checked both boundaries against the decoded string. Per-token gradients under synthetic score offsets were zero off the label. We report response counts with multiplicity. Eligibility here requires a correct diagnosis and parsed evidence, before placebo assignment.

| Archived training source | Responses | Diagnosis | Correct with evidence | Aligned | Fallback | Max gradient error | Span SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_hybrid_g025 | 768 | 96 | 68 | 68 | 0 | 0 | 7d4c5412a52f1580877b58eaf3b35268ade8689f7aa021c8660d6d9dd8715332 |
| q9_v2_direct_g045 | 768 | 96 | 81 | 81 | 0 | 0 | 50759b6ad2ef322869fc684141aef2593ccdaa300cd8fa96fa2d91c6df747c7f |
| q9_v2_direct_g045 | 768 | 96 | 81 | 81 | 0 | 3.47e-18 | 50759b6ad2ef322869fc684141aef2593ccdaa300cd8fa96fa2d91c6df747c7f |

Four CPU ranks replayed the actual assignment, loss, collation, advantage and receipt paths with fixed image features and a scalar decoder. The same step-200 training queues appeared on both sides of each warmup transition. No changes to the sampled advantages occurred during the live score pass. The check includes unequal workloads, accumulation, zero-weight padding and response multiplicity. The analytic and automatic derivatives also agreed on 4,106 scalars including both cap boundaries. Maximum discrepancies for loss, intact, cited and placebo were [0.0, 0.0, 0.0, 0.0]. Only the placebo target was detached. These measurements test implementation. They cannot estimate clinical or faithfulness benefits.

| Policy | Responses | Last warmup | Post-boundary step | Pairs at 4 | Last warmup pairs | Post-boundary pairs | Pairs at 401 | DDx span | Fallback | Binary direct | Padded passes | Max gradient error |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_grpo_only_p125_u100 | 1024 | 150 | 151 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_ddx_anchor_p250_g015 | 1024 | 200 | 201 | 0 | 0 | 118 | 113 | 56 | 0 | 175 | 20 | 9.39e-10 |
| q9_ddx_anchor_p250_g025 | 1024 | 200 | 201 | 0 | 0 | 118 | 113 | 56 | 0 | 175 | 20 | 4.67e-10 |

The 0.30 hinge margin and Smooth-L1 term with transition 0.25 share a 1.00 cap. The extra intact NLL uses a 2.00 cap and coefficient 0.50. Each microbatch contains at most two triplets. We will audit strict exceedance of both caps by scoring route and polarity. Each run pauses at sampled KL above 50, more than 150 malformed responses through step 200, or more than 150 after the registered warmup boundary. The last warmup and first active updates have full additional snapshots. All three runs share the same clinical scoring protocol.

The matched process control retains clinical risk shaping, mean faithfulness gating, repeat penalties and process credit at 0.125 with no binding updates. Its two boundary snapshots test that the pair count stays at zero. Both Qwen runs retain those rewards at process weight 0.25. The clinical panels share 10,000 draws within each endpoint and backbone. C1 and C2 reuse 672 sealed files and add 144 for the three policies. Preflight checks refer to source and reader hashes because the adapters do not exist yet.

Design 3a94045195277a6f3ba93442774539936c7f7658cab6108cf6ba25f1a0305d9b. Span replay 767a42a497cc8c4dacf60f59366884df6aae848be9560100f34fc823d98d7cf6. Distributed replay 628229ce90ebba2b694d070877e1930e1d2b042341d045a8332097d52bf9c5ed. Historical verifier 30a5f57c3481eacd269770c1f25118558633e407cf3e0e2ea2d9bbf5bc8f7bbc. Revision dfdaacdd19b53fc59d9dced512bc31db5565a539. Inference 75d671ed73676ec0b5d8e165d8a38530946cccbc0752b9443953dcfb72c42c7e. Analysis 1e4feb01a70dac6cefa9ac724034d5fc032d4646ce0fff9b95c9e12430a3b544. Four-cell analysis 6a3591cb1430f0c2c4de609fae7c1f3a73b8787f7b8608123c4773db2826419f. Reciprocal interventions 179f67f68070a983dd65311541307edc42719e9668feae88c2b4dff826c7e2b9.

| Policy | Warmup | First active | Process weight | Binding weight | Unmapped | Reader | Cache |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_grpo_only_p125_u100 | 150 | none | 0.125 | 0.0 | 1.0 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 |
| q9_ddx_anchor_p250_g015 | 200 | 201 | 0.25 | 0.015 | 0.25 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f |
| q9_ddx_anchor_p250_g025 | 200 | 201 | 0.25 | 0.025 | 0.25 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f |

| Cohort | Passed | Expected skips | Log SHA-256 |
| --- | ---: | ---: | ---: |
| derm7pt_acl_v1 | 2216 | 0 | 18b2547b29a8d8fd4ed90cc61a4d1d30e48c507db2127b7526d18a27712951d8 |
| derm7pt_v1 | 2215 | 1 | e2cb55c779a17289b2892e5b2e04f335bf5b035351b87ff82e9d9dbba04f1f47 |
| train_filtered_v1 | 2215 | 1 | caa914b089bc2e962c42f1fe6744c0f75db48102e2a483091f9d6511765f11fd |
| original | 2215 | 1 | 7255993aeffb1e39653dbb140b0a627722a16d1b84061cce6540c4491286365c |

## Start mg4_grpo_only_p125_u100 · 2026-12-25T17:41:32Z

The 70-hour guard registered mg4_grpo_only_p125_u100 at 2026-12-25T17:41:28.643429+00:00 with registered training source dfdaacdd19b53fc59d9dced512bc31db5565a539. The launch revision is dfdaacdd19b53fc59d9dced512bc31db5565a539. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.125, flip coefficient 0.0 and a binding coefficient of zero through 150, then 0.0 from 151 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Lock the Qwen train-only projection before evaluating either gentle dose · 2026-12-25T17:42:38Z

The four doses use the same 176 correct historical training draws from 11 prompts. We fixed all six paired contrasts before looking at either new adapter. Each prompt contributes 16 draws. We average across draws within prompt and then across prompts. All four endpoints remain in the report.

The stored image features, original token sequence, intervention, placebo, reader and editor are identical across doses. The response is 100 × (placebo probability − cited probability) for the complete first aligned gold diagnosis inside the differential. The secondary position is the repeated final answer. We report separate sign slices and omit-one-prompt ranges. These ranges describe sensitivity to individual prompts. Selection of correct earlier outputs and repeated prompts preclude a population interpretation.

No parameter changes, model selection or held-out data enter this computation. The frozen bridge was reconstructed in full twice in the active study. The implementation passed 18 tests including independent adapter and base revision checks. Source e76d419ef3df0244815f2afdb10248325a5864f9. Preflight a8415a8bbebf72d2391019207139130577c6e184f24b702666174685f9c54258. Plan b2d37c02fa706cf3122e31541effa649debf7e8545a20a0a4fe83c8d4c925ac1.

## mg4_grpo_only_p125_u100 step=3 elapsed=0.053h · 2026-12-25T17:45:38Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.30%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,643 tokens. Mean update time was 19.21 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter c544694f9ca159418e666abe13a3333ba63e1420c6c19c42de58586513f6b5b8. Snapshot 9cecc6c781cc2bb789919a279ad89c3b87dd930baaa3737ff111ddacd8216e05 across 17 files. Audit deda2d16a25b5f8d724801f11150cea15b8dceffaee32b05a946a312627ef106. Signed rank receipts 8bebf0bbc7fb6a6caf5e2002b1cdfe737c00f5448b477a463f2df5d647640e2d.

The independent receipt calculation verified 1,294 directed observations, 2 repeated observations, 68 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 5.42376e-05.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_grpo_only_p125_u100 step=106 elapsed=0.528h · 2026-12-25T18:14:07Z

Verified 106 optimizer updates and 27,136 sampled responses. Mean training accuracy was 75.58%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,660,099 tokens. Mean update time was 16.63 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4f7ccdff7e740e6eac8a1eb05421b0b7b175ad3406ce01ef6ef47f411662f606. Adapter c763618b4c62285fd7fba9dbc1ff56c1a739eb3a880ad7abeb9e9e31bbd88353. Snapshot d99834246e2baef741a6281bf3668a820db3be4e6850134992ab9bc9e3f80699 across 17 files. Audit 05e72af081695ef8a3ebbf3391fb9178e4258764748ecfbb886d47f99bd37c54. Signed rank receipts dbd648853515e0152d5ced1f790a3ca20bfb62e4941c04580dd1830e74667435.

The independent receipt calculation verified 46,133 directed observations, 17 repeated observations, 2,278 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 0.00607618.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_grpo_only_p125_u100 step=150 elapsed=0.728h · 2026-12-25T18:26:16Z

Verified 150 optimizer updates and 38,400 sampled responses. Mean training accuracy was 76.19%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,353,442 tokens. Mean update time was 16.52 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 55e301318b4cebdcca2fbc092ec6722a75fe4f429a57c1a06744d5c14cdea9bb. Adapter e49168f6a195f3792cc202cc75ba7043bf4361fd4113baf5147564581702a2b3. Snapshot facd128c5eb41ada029521fee9b21e9a6aa8611424beebe4c77258c790415808 across 17 files. Audit 41a151f0a25809b6f71fc83565f4f49b4759541459be9735df340e065ac7bc99. Signed rank receipts 37206e7ce69d4a9127f92662358ba7cb483b98c30e5d3e1a8d466782b5722046.

The independent receipt calculation verified 65,364 directed observations, 24 repeated observations, 2,920 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 0.0102613.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_grpo_only_p125_u100 step=151 elapsed=0.733h · 2026-12-25T18:27:07Z

Verified 151 optimizer updates and 38,656 sampled responses. Mean training accuracy was 76.22%, with 1 invalid traces and 0 at the token limit. The ranks generated 2,369,735 tokens. Mean update time was 16.52 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e517aafc48d9412518e59895f5ecb671919f673e7d9c97c5984fc7024bb3d97c. Adapter beb4b492b8051daa8c04a5ebdfb87cd08be0f1b88957908a883c489b5b40b6f2. Snapshot 27dae77f7061b57ede7f4bc2d559c725d1f6c302f29c763d38270b84f3ba46a3 across 17 files. Audit 729e77196c8bed7dd64df7b072cfa0646c57af4404b55d2c7160254bdfb23562. Signed rank receipts 0090b2de0b0229dd11c3dfab3f84f51c4171b13ba1758c8d8641e5948e94492b.

The independent receipt calculation verified 65,820 directed observations, 24 repeated observations, 2,924 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 0.0102613.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_grpo_only_p125_u100 step=200 elapsed=0.952h · 2026-12-25T18:39:37Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.59%, with 3 invalid traces and 1 at the token limit. The ranks generated 3,141,123 tokens. Mean update time was 16.39 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter aa06e222756aafcb27589af0b2cbbe53ab0c01d801412d84b1a93f701f663c5d. Snapshot d947119cbe1757e7fc4dd247ec087310463ef015c54b9ac50045d94a0e03f0a4 across 17 files. Audit e19e4bccd3f206ec3a9e2864a564fdeb81360be1622495f65408975a2e998bd9. Signed rank receipts 82b143131df23b956a8a8691910ba6e9628d16edebcf4850147400f7c4f79e1b.

The independent receipt calculation verified 87,069 directed observations, 37 repeated observations, 3,480 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 0.0669103.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_grpo_only_p125_u100 step=308 elapsed=1.428h · 2026-12-25T19:08:03Z

Verified 308 optimizer updates and 78,848 sampled responses. Mean training accuracy was 77.39%, with 6 invalid traces and 1 at the token limit. The ranks generated 4,857,451 tokens. Mean update time was 16.18 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a1ab2ca89d78dba57ec35911f113f3fd062a87f153c8822508f57dd5c80b7415. Adapter dffbb96dc62640ac8edc55702cd020668ef34e4874aacff61b87db5aa8f2a595. Snapshot f25943daa90710217590d8365d9e446abb0b6703a8f7e4a9d4a4d2333d2da3ed across 17 files. Audit 3de4d7dc4c6d3eef2839cf95f83d0ba2b82ed8c38e80c56a6b10f6f8b71627c3. Signed rank receipts 61df5f9ecacf56b0a64970857686fb9d6eeeec4dfba4e3b0d0055d64d785c59b.

The independent receipt calculation verified 134,579 directed observations, 54 repeated observations, 4,482 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 0.0669103.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_grpo_only_p125_u100 step=400 elapsed=1.821h · 2026-12-25T19:31:49Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.90%, with 6 invalid traces and 1 at the token limit. The ranks generated 6,311,739 tokens. Mean update time was 16.00 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 95769f604efe36a0eb26bb54d3855c37f4cdfaddea31f5e321e34ac0a6cce17c. Snapshot 00194d2992bd73a56f1f9c808a5ebd9b948c3163b32e6042039f4b7931ead898 across 17 files. Audit a2fe7be85dc4b55d10845cb7eb2dbf96f7aaa55f4e1acf9fa15a3765581088d4. Signed rank receipts 31758ab536fe1121e2277b3dfebb6fe77f26ba90794a9efb500d636c37a7de26.

The independent receipt calculation verified 174,414 directed observations, 63 repeated observations, 5,105 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 0.0669103.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_grpo_only_p125_u100 step=511 elapsed=2.295h · 2026-12-25T20:00:09Z

Verified 511 optimizer updates and 130,816 sampled responses. Mean training accuracy was 78.31%, with 7 invalid traces and 1 at the token limit. The ranks generated 8,073,698 tokens. Mean update time was 15.85 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 992ca7c4cdd834144e818356826f66b32c8d0bbff5ccaf5a0d7b44a8b65e2ae9. Adapter a06a6167f398139c9cd4ff76c7f14ed1249860d1fad7a588bdff9b5152f41ed2. Snapshot bf45dced80a0b72c71305709971fa5b681b7b7ec16c01d4e17a3d61023296132 across 17 files. Audit 98a3524f8786fc56ba84d71b9d294de2f311d18ba132b8a2c32fdb33a5490ef4. Signed rank receipts 4f5fb0ce1a8495a9ddecca47fc61f0e8f23b791eb776e4ada547dc7710b322e8.

The independent receipt calculation verified 222,638 directed observations, 90 repeated observations, 5,687 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 0.0669103.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_grpo_only_p125_u100 step=600 elapsed=2.669h · 2026-12-25T20:22:36Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.67%, with 9 invalid traces and 1 at the token limit. The ranks generated 9,494,950 tokens. Mean update time was 15.74 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d. Snapshot 234f461cbe0ea290a7657796cf8ae7cd1b9c90f8f33ab7347a2051db47679388 across 13 files. Audit fa513920dab68c58bab9349ab56458f295232b0bf5312e676a20ca84ced6537d. Signed rank receipts 74357c19a5ec70287fce439150718e03b580a8eb206618eef05e3b4e994ffd6b.

The independent receipt calculation verified 261,586 directed observations, 100 repeated observations, 6,054 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

The matched process control retained the mean faithfulness gate, risk shaping and duplicate penalty. Binding contributed no pairs, loss or updates. Peak sampled KL was 0.0669103.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Start mg4_grpo_only_p125_u100 clinical evaluation · 2026-12-25T20:23:02Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_grpo_only_p125_u100. Adapter SHA-256 is e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d.
