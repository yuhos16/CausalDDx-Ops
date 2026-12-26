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

## Verify first answers for MedGemma-4B CausalDDx-GRPO-only · 2026-12-25T20:50:15Z

MedGemma-4B with CausalDDx-GRPO-only produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,116 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Adapter SHA-256 | Recipe | Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Derm7pt | raw | 395 | 346 | 7.85 | 8.31 | 12.66 | 21.78 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Derm7pt | structured | 395 | 1 | 69.62 | 51.64 | 51.02 | 57.43 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Derm7pt | structured-closed-retry | 395 | 0 | 69.62 | 51.64 | 50.89 | 57.43 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Derm7pt checklist | raw | 2765 | 0 | 79.75 | — | 48.59 | — | 89.98 | 55.27 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Derm7pt checklist | structured | 2765 | 0 | 79.93 | — | 46.76 | — | 90.66 | 54.84 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.93 | — | 46.76 | — | 90.66 | 54.84 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | SkinCon | raw | 31008 | 4 | 92.76 | — | 28.57 | — | 93.47 | 59.57 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | SkinCon | structured | 31008 | 0 | 91.55 | — | 24.72 | — | 92.24 | 55.55 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | SkinCon | structured-closed-retry | 31008 | 0 | 91.55 | — | 24.72 | — | 92.24 | 55.55 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | IU-Xray | raw | 607 | 0 | 97.36 | — | 54.19 | — | 99.10 | 83.33 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | IU-Xray | structured | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | MedThinkVQA | raw | 720 | 275 | 26.39 | — | — | — | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | MedThinkVQA | structured | 720 | 0 | 43.47 | — | — | — | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | MedThinkVQA | structured-closed-retry | 720 | 0 | 43.47 | — | — | — | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | DDI | raw | 656 | 109 | 65.24 | 50.56 | 55.25 | 19.88 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | DDI V–VI | raw | 207 | 47 | 59.90 | 44.81 | 50.72 | 16.67 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | DDI | structured | 656 | 0 | 66.01 | 64.71 | 61.65 | 61.99 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | DDI V–VI | structured | 207 | 0 | 65.22 | 58.45 | 56.88 | 45.83 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | DDI | structured-closed-retry | 656 | 0 | 66.01 | 64.71 | 61.65 | 61.99 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | DDI V–VI | structured-closed-retry | 207 | 0 | 65.22 | 58.45 | 56.88 | 45.83 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Fitzpatrick17k | raw | 3000 | 382 | 55.90 | 55.90 | 55.30 | 26.67 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Fitzpatrick17k | structured | 3000 | 0 | 76.30 | 76.30 | 76.14 | 68.07 | — | — |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.30 | 76.30 | 76.14 | 68.07 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d. Prediction set 1d895bdc128dc4fbb86fb3ddaebcb8c3d7c7e898b734d6628c0ff36d50d5f3e6. Clinical replay db111bdad5d7f4941b66493301f5cd3dd0e4cd189728ccc097fc2a0280590181.

| Adapter SHA-256 | Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- | --- |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | a1b4ebd7b5d4a7b493b2e74b9f1715837c23c13f32b686455c5d5e6e4d9a2ae7 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 26d9fff7b368642f1bdb8a34e67b21d9406b3622c49b5c4e0651b79e8e6d1d19 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 1c8f0704e8a010e307bce60b1d60bc5087ed019ee762afd2dfc76ab6f720aaf0 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 754ee6e4c52b5d8cd8407d0e220d04beb94732a9eaf3320da1182bd2d003db91 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | bc802a7a2c454b8e65f527aa94f1d71fac930197d85562cf070fca172ee20b24 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 8fd7a2d4b13aa7a65d8986e36f9d5291e28a0e044afa735925daa34e87e31394 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 09bba867f0e492288fc286b8eefbd9a82a1569a669cd0c17ad38d0063ce2fe4d | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_ddx_anchor_p250_g015 · 2026-12-25T20:50:43Z

The 70-hour guard registered q9_ddx_anchor_p250_g015 at 2026-12-25T20:50:39.951149+00:00 with registered training source dfdaacdd19b53fc59d9dced512bc31db5565a539. The launch revision is dfdaacdd19b53fc59d9dced512bc31db5565a539. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.015 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · 2026-12-25T20:51:28Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 9442ee3e197c47de9ac1d057e272ffd8242c55156a3ca8db31b68810f65ed9c3.

### MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) minus MedGemma-4B Outcome-GRPO (0.000, 0.000)

Internal IDs `mg4_grpo_only_p125_u100` and `mg4_outcome_acl_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-2.78, +2.78] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | BAcc | 395 | 395 | 51.64 | 55.62 | -3.99 [-10.64, +2.39] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Macro F1 | 395 | 395 | 51.02 | 54.40 | -3.38 [-9.44, +2.36] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 52.48 | +4.95 [+0.00, +10.89] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 54.26 | +0.58 [-1.29, +2.45] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 91.19 | -0.53 [-1.39, +0.29] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 59.97 | -4.42 [-5.11, -3.76] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon | Specificity | 31008 | 644 | 92.24 | 93.55 | -1.31 [-1.52, -1.11] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 62.92 | -0.03 [-0.53, +0.46] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.70 | +0.27 [+0.14, +0.40] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 25.85 | -11.68 [-14.68, -8.76] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 96.64 | -7.03 [-7.82, -6.25] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.31 | -0.83 [-2.92, +1.25] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | Acc | 656 | 656 | 66.01 | 66.16 | -0.15 [-2.90, +2.74] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | BAcc | 656 | 656 | 64.71 | 61.97 | +2.74 [-0.50, +6.14] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | Sensitivity | 656 | 656 | 61.99 | 53.22 | +8.77 [+3.05, +14.72] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-3.38, +5.80] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 54.91 | +3.54 [-2.47, +9.94] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 37.50 | +8.33 [-2.44, +20.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 76.77 | -0.47 [-1.53, +0.63] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 76.77 | -0.47 [-1.55, +0.63] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 66.47 | +1.60 [-0.13, +3.31] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Acc | 395 | 395 | 7.85 | 0.76 | +7.09 [+4.81, +9.62] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | BAcc | 395 | 395 | 8.31 | 1.65 | +6.67 [+3.85, +10.23] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Macro F1 | 395 | 395 | 12.66 | 2.88 | +9.78 [+5.65, +14.48] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Sensitivity | 395 | 395 | 21.78 | 1.98 | +19.80 [+11.88, +27.72] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt_findings | Positive F1 | 2765 | 395 | 55.27 | 56.15 | -0.88 [-2.70, +0.92] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 88.82 | +1.16 [+0.28, +2.08] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon | Positive F1 | 31008 | 644 | 59.57 | 58.12 | +1.45 [+0.95, +1.96] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon | Specificity | 31008 | 644 | 93.47 | 92.71 | +0.77 [+0.64, +0.89] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.21 | 60.76 | +1.45 [+0.94, +1.95] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 91.67 | +0.84 [+0.70, +0.98] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_unseen | Positive F1 | 6460 | 644 | 27.49 | 27.13 | +0.35 [-2.50, +3.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_unseen | Specificity | 6460 | 644 | 96.96 | 96.47 | +0.49 [+0.26, +0.73] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.71 | -2.38 [-6.45, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | MedThinkVQA | Acc | 720 | 720 | 26.39 | 18.89 | +7.50 [+5.42, +9.72] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | Acc | 656 | 656 | 65.24 | 57.77 | +7.47 [+4.88, +10.06] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | BAcc | 656 | 656 | 50.56 | 45.32 | +5.24 [+2.59, +7.93] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | Sensitivity | 656 | 656 | 19.88 | 19.30 | +0.58 [-3.85, +5.08] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | Acc | 207 | 207 | 59.90 | 54.11 | +5.80 [+0.97, +11.11] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | BAcc | 207 | 207 | 44.81 | 43.22 | +1.59 [-3.42, +5.99] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 22.92 | -6.25 [-14.04, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | Acc | 3000 | 3000 | 55.90 | 54.73 | +1.17 [-0.03, +2.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | BAcc | 3000 | 3000 | 55.90 | 54.73 | +1.17 [-0.03, +2.35] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 26.67 | 29.93 | -3.27 [-4.91, -1.60] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-2.78, +2.78] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | BAcc | 395 | 395 | 51.64 | 55.62 | -3.99 [-10.64, +2.39] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Macro F1 | 395 | 395 | 50.89 | 54.40 | -3.52 [-9.58, +2.26] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 52.48 | +4.95 [+0.00, +10.89] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 54.26 | +0.58 [-1.29, +2.45] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 91.19 | -0.53 [-1.39, +0.29] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 59.97 | -4.42 [-5.11, -3.76] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon | Specificity | 31008 | 644 | 92.24 | 93.55 | -1.31 [-1.52, -1.11] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 62.92 | -0.03 [-0.53, +0.46] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.70 | +0.27 [+0.14, +0.40] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 25.85 | -11.68 [-14.68, -8.76] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 96.64 | -7.03 [-7.82, -6.25] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.31 | -0.83 [-2.92, +1.25] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | Acc | 656 | 656 | 66.01 | 66.16 | -0.15 [-2.90, +2.74] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | BAcc | 656 | 656 | 64.71 | 61.97 | +2.74 [-0.50, +6.14] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI | Sensitivity | 656 | 656 | 61.99 | 53.22 | +8.77 [+3.05, +14.72] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-3.38, +5.80] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 54.91 | +3.54 [-2.47, +9.94] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 37.50 | +8.33 [-2.44, +20.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 76.77 | -0.47 [-1.53, +0.63] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 76.77 | -0.47 [-1.55, +0.63] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 66.47 | +1.60 [-0.13, +3.31] |

### MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) minus MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25)

Internal IDs `mg4_grpo_only_p125_u100` and `mg4_sonly_ont_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Acc | 395 | 395 | 69.62 | 70.63 | -1.01 [-3.54, +1.52] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | BAcc | 395 | 395 | 51.64 | 58.05 | -6.41 [-11.67, -1.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Macro F1 | 395 | 395 | 51.02 | 57.41 | -6.39 [-12.28, -0.95] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 54.46 | +2.97 [-0.99, +7.92] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 53.53 | +1.31 [-0.56, +3.16] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 92.64 | -1.98 [-2.81, -1.19] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 49.82 | +5.73 [+5.14, +6.32] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon | Specificity | 31008 | 644 | 92.24 | 89.84 | +2.40 [+2.19, +2.61] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 63.30 | -0.40 [-0.92, +0.11] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 93.12 | -0.16 [-0.29, -0.02] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 8.72 | +5.46 [+3.59, +7.38] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 77.97 | +11.64 [+10.82, +12.45] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.31 | -0.83 [-2.22, +0.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | Acc | 656 | 656 | 66.01 | 64.18 | +1.83 [-0.30, +3.96] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | BAcc | 656 | 656 | 64.71 | 61.20 | +3.51 [+1.01, +6.06] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | Sensitivity | 656 | 656 | 61.99 | 54.97 | +7.02 [+2.73, +11.54] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-3.38, +5.31] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 54.19 | +4.26 [-1.89, +10.73] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 35.42 | +10.42 [+0.00, +22.73] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 76.67 | -0.37 [-1.10, +0.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 76.67 | -0.37 [-1.12, +0.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 67.60 | +0.47 [-0.65, +1.59] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Acc | 395 | 395 | 7.85 | 1.77 | +6.08 [+3.80, +8.35] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | BAcc | 395 | 395 | 8.31 | 1.39 | +6.93 [+3.53, +11.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Macro F1 | 395 | 395 | 12.66 | 2.52 | +10.14 [+5.26, +15.24] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Sensitivity | 395 | 395 | 21.78 | 6.93 | +14.85 [+7.92, +21.78] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt_findings | Positive F1 | 2765 | 395 | 55.27 | 54.41 | +0.86 [-0.99, +2.71] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 90.71 | -0.73 [-1.56, +0.10] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon | Positive F1 | 31008 | 644 | 59.57 | 59.36 | +0.21 [-0.23, +0.64] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon | Specificity | 31008 | 644 | 93.47 | 93.37 | +0.10 [-0.01, +0.21] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.21 | 62.38 | -0.17 [-0.59, +0.25] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 92.54 | -0.03 [-0.15, +0.08] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_unseen | Positive F1 | 6460 | 644 | 27.49 | 25.71 | +1.78 [-0.51, +4.02] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_unseen | Specificity | 6460 | 644 | 96.96 | 96.39 | +0.57 [+0.33, +0.84] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.42 | -2.08 [-5.68, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | MedThinkVQA | Acc | 720 | 720 | 26.39 | 19.03 | +7.36 [+5.28, +9.58] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | Acc | 656 | 656 | 65.24 | 68.29 | -3.05 [-5.34, -0.61] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | BAcc | 656 | 656 | 50.56 | 51.30 | -0.74 [-3.39, +1.99] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | Sensitivity | 656 | 656 | 19.88 | 15.79 | +4.09 [-0.58, +8.81] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | Acc | 207 | 207 | 59.90 | 66.67 | -6.76 [-11.59, -1.93] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | BAcc | 207 | 207 | 44.81 | 48.49 | -3.68 [-8.35, +1.07] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 14.58 | +2.08 [-4.88, +9.52] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | Acc | 3000 | 3000 | 55.90 | 57.03 | -1.13 [-2.17, -0.10] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | BAcc | 3000 | 3000 | 55.90 | 57.03 | -1.13 [-2.17, -0.12] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 26.67 | 27.07 | -0.40 [-1.93, +1.17] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Acc | 395 | 395 | 69.62 | 70.63 | -1.01 [-3.54, +1.52] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | BAcc | 395 | 395 | 51.64 | 58.05 | -6.41 [-11.67, -1.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Macro F1 | 395 | 395 | 50.89 | 57.41 | -6.52 [-12.39, -1.10] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 54.46 | +2.97 [-0.99, +7.92] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 53.53 | +1.31 [-0.56, +3.16] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 92.64 | -1.98 [-2.81, -1.19] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 49.82 | +5.73 [+5.14, +6.32] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon | Specificity | 31008 | 644 | 92.24 | 89.84 | +2.40 [+2.19, +2.61] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 63.30 | -0.40 [-0.92, +0.11] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 93.12 | -0.16 [-0.29, -0.02] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 8.72 | +5.46 [+3.59, +7.38] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 77.97 | +11.64 [+10.82, +12.45] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.31 | -0.83 [-2.22, +0.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | Acc | 656 | 656 | 66.01 | 64.18 | +1.83 [-0.30, +3.96] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | BAcc | 656 | 656 | 64.71 | 61.20 | +3.51 [+1.01, +6.06] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI | Sensitivity | 656 | 656 | 61.99 | 54.97 | +7.02 [+2.73, +11.54] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | Acc | 207 | 207 | 65.22 | 64.25 | +0.97 [-3.38, +5.31] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 54.19 | +4.26 [-1.89, +10.73] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 35.42 | +10.42 [+0.00, +22.73] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 76.67 | -0.37 [-1.10, +0.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 76.67 | -0.37 [-1.12, +0.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 67.60 | +0.47 [-0.65, +1.59] |

### MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) minus MedGemma CausalDDx (0.125, 0.025)

Internal IDs `mg4_grpo_only_p125_u100` and `mg4_ddx_anchor_p125_g025`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-2.53, +2.78] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | BAcc | 395 | 395 | 51.64 | 55.87 | -4.23 [-8.72, +0.18] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Macro F1 | 395 | 395 | 51.02 | 55.92 | -4.90 [-10.56, +0.63] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 57.43 | +0.00 [-4.95, +4.95] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 48.65 | +6.19 [+3.58, +9.01] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 94.53 | -3.87 [-4.86, -3.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 55.87 | -0.32 [-0.86, +0.22] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon | Specificity | 31008 | 644 | 92.24 | 92.30 | -0.06 [-0.21, +0.09] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 62.84 | +0.05 [-0.52, +0.64] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.85 | +0.11 [-0.04, +0.26] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 14.03 | +0.14 [-1.07, +1.47] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 90.31 | -0.70 [-1.10, -0.30] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 84.78 | -0.91 [-3.12, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.55, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.89 | -0.42 [-1.81, +0.97] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | Acc | 656 | 656 | 66.01 | 66.92 | -0.91 [-2.90, +1.07] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | BAcc | 656 | 656 | 64.71 | 64.57 | +0.14 [-2.28, +2.62] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | Sensitivity | 656 | 656 | 61.99 | 59.65 | +2.34 [-1.81, +6.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | Acc | 207 | 207 | 65.22 | 65.70 | -0.48 [-4.35, +3.38] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 58.04 | +0.41 [-3.66, +4.75] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 43.75 | +2.08 [-4.65, +9.62] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 76.10 | +0.20 [-0.53, +0.93] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 76.10 | +0.20 [-0.54, +0.95] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 66.80 | +1.27 [+0.07, +2.47] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Acc | 395 | 395 | 7.85 | 11.39 | -3.54 [-5.57, -1.77] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | BAcc | 395 | 395 | 8.31 | 14.88 | -6.56 [-10.97, -2.88] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Macro F1 | 395 | 395 | 12.66 | 18.60 | -5.94 [-10.68, -1.80] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Sensitivity | 395 | 395 | 21.78 | 22.77 | -0.99 [-4.95, +1.98] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt_findings | Positive F1 | 2765 | 395 | 55.27 | 46.52 | +8.75 [+5.91, +11.83] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 94.87 | -4.89 [-6.04, -3.82] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon | Positive F1 | 31008 | 644 | 59.57 | 59.82 | -0.25 [-0.83, +0.33] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon | Specificity | 31008 | 644 | 93.47 | 93.70 | -0.22 [-0.37, -0.08] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_seen | Positive F1 | 24548 | 644 | 62.21 | 62.60 | -0.39 [-0.99, +0.19] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 92.78 | -0.28 [-0.44, -0.11] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_unseen | Positive F1 | 6460 | 644 | 27.49 | 25.96 | +1.53 [-1.13, +4.29] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_unseen | Specificity | 6460 | 644 | 96.96 | 96.99 | -0.03 [-0.30, +0.22] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.11 | -1.77 [-4.67, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedThinkVQA | Acc | 720 | 720 | 26.39 | 35.83 | -9.44 [-11.67, -7.22] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | Acc | 656 | 656 | 65.24 | 61.13 | +4.12 [+1.98, +6.25] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | BAcc | 656 | 656 | 50.56 | 48.16 | +2.40 [+0.13, +4.66] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | Sensitivity | 656 | 656 | 19.88 | 21.05 | -1.17 [-4.90, +2.41] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | Acc | 207 | 207 | 59.90 | 57.97 | +1.93 [-1.94, +6.28] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | BAcc | 207 | 207 | 44.81 | 44.28 | +0.53 [-2.97, +3.70] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 18.75 | -2.08 [-6.98, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | Acc | 3000 | 3000 | 55.90 | 57.17 | -1.27 [-2.10, -0.47] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | BAcc | 3000 | 3000 | 55.90 | 57.17 | -1.27 [-2.08, -0.46] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 26.67 | 30.00 | -3.33 [-4.50, -2.21] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-2.53, +2.78] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | BAcc | 395 | 395 | 51.64 | 55.87 | -4.23 [-8.72, +0.18] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Macro F1 | 395 | 395 | 50.89 | 55.70 | -4.81 [-10.47, +0.80] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 57.43 | +0.00 [-4.95, +4.95] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 48.65 | +6.19 [+3.58, +9.01] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 94.53 | -3.87 [-4.86, -3.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 55.87 | -0.32 [-0.86, +0.22] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon | Specificity | 31008 | 644 | 92.24 | 92.30 | -0.06 [-0.21, +0.09] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 62.84 | +0.05 [-0.52, +0.64] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.85 | +0.11 [-0.04, +0.26] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 14.03 | +0.14 [-1.07, +1.47] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 90.31 | -0.70 [-1.10, -0.30] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 84.78 | -0.91 [-3.12, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.55, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.89 | -0.42 [-1.81, +0.97] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | Acc | 656 | 656 | 66.01 | 66.92 | -0.91 [-2.90, +1.07] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | BAcc | 656 | 656 | 64.71 | 64.57 | +0.14 [-2.28, +2.62] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI | Sensitivity | 656 | 656 | 61.99 | 59.65 | +2.34 [-1.81, +6.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | Acc | 207 | 207 | 65.22 | 65.70 | -0.48 [-4.35, +3.38] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 58.04 | +0.41 [-3.66, +4.75] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 43.75 | +2.08 [-4.65, +9.62] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 76.10 | +0.20 [-0.53, +0.93] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 76.10 | +0.20 [-0.54, +0.95] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 66.80 | +1.27 [+0.07, +2.47] |

### MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) minus MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000)

Internal IDs `mg4_grpo_only_p125_u100` and `mg4_sonly_v1`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Acc | 395 | 395 | 69.62 | 69.87 | -0.25 [-2.78, +2.53] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | BAcc | 395 | 395 | 51.64 | 57.14 | -5.50 [-11.18, -0.14] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Macro F1 | 395 | 395 | 51.02 | 56.02 | -5.00 [-10.86, +0.19] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 50.50 | +6.93 [+1.98, +11.88] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 47.74 | +7.10 [+4.60, +9.73] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 94.63 | -3.97 [-4.99, -3.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 57.38 | -1.84 [-2.32, -1.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon | Specificity | 31008 | 644 | 92.24 | 92.91 | -0.68 [-0.81, -0.55] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 64.06 | -1.16 [-1.63, -0.71] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 93.37 | -0.41 [-0.53, -0.29] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 15.56 | -1.39 [-2.19, -0.50] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 91.25 | -1.64 [-2.05, -1.22] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.17 | -0.69 [-2.22, +0.83] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | Acc | 656 | 656 | 66.01 | 64.18 | +1.83 [-0.15, +3.81] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | BAcc | 656 | 656 | 64.71 | 63.09 | +1.62 [-0.89, +4.13] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | Sensitivity | 656 | 656 | 61.99 | 60.82 | +1.17 [-3.38, +5.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | Acc | 207 | 207 | 65.22 | 65.22 | +0.00 [-3.38, +3.38] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 58.45 | +0.00 [-4.54, +4.64] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 45.83 | +0.00 [-8.33, +8.33] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 78.07 | -1.77 [-2.60, -0.97] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 78.07 | -1.77 [-2.60, -0.97] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 70.60 | -2.53 [-3.76, -1.34] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Acc | 395 | 395 | 7.85 | 0.51 | +7.34 [+5.06, +9.87] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | BAcc | 395 | 395 | 8.31 | 0.40 | +7.92 [+4.44, +12.03] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Macro F1 | 395 | 395 | 12.66 | 0.78 | +11.88 [+6.97, +17.10] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Sensitivity | 395 | 395 | 21.78 | 1.98 | +19.80 [+11.88, +27.72] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt_findings | Positive F1 | 2765 | 395 | 55.27 | 50.75 | +4.52 [+2.57, +6.60] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 93.13 | -3.15 [-4.06, -2.33] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon | Positive F1 | 31008 | 644 | 59.57 | 59.23 | +0.34 [-0.14, +0.80] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon | Specificity | 31008 | 644 | 93.47 | 93.36 | +0.12 [+0.01, +0.23] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_seen | Positive F1 | 24548 | 644 | 62.21 | 62.16 | +0.05 [-0.43, +0.53] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 92.49 | +0.02 [-0.11, +0.14] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_unseen | Positive F1 | 6460 | 644 | 27.49 | 26.05 | +1.44 [-0.56, +3.40] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_unseen | Specificity | 6460 | 644 | 96.96 | 96.48 | +0.48 [+0.27, +0.70] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.11 | -1.77 [-4.67, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | MedThinkVQA | Acc | 720 | 720 | 26.39 | 17.50 | +8.89 [+6.67, +11.25] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | Acc | 656 | 656 | 65.24 | 59.60 | +5.64 [+3.05, +8.23] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | BAcc | 656 | 656 | 50.56 | 44.66 | +5.90 [+3.09, +8.91] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | Sensitivity | 656 | 656 | 19.88 | 13.45 | +6.43 [+1.72, +11.57] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | Acc | 207 | 207 | 59.90 | 52.66 | +7.25 [+1.93, +12.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | BAcc | 207 | 207 | 44.81 | 39.37 | +5.44 [-0.09, +11.11] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 14.58 | +2.08 [-6.82, +11.36] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | Acc | 3000 | 3000 | 55.90 | 52.23 | +3.67 [+2.50, +4.83] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | BAcc | 3000 | 3000 | 55.90 | 52.23 | +3.67 [+2.51, +4.85] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 26.67 | 25.13 | +1.53 [-0.07, +3.13] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Acc | 395 | 395 | 69.62 | 69.87 | -0.25 [-2.78, +2.53] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | BAcc | 395 | 395 | 51.64 | 57.14 | -5.50 [-11.18, -0.14] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Macro F1 | 395 | 395 | 50.89 | 55.87 | -4.99 [-10.79, +0.20] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 50.50 | +6.93 [+1.98, +11.88] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 47.74 | +7.10 [+4.60, +9.73] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 94.63 | -3.97 [-4.99, -3.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 57.38 | -1.84 [-2.32, -1.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon | Specificity | 31008 | 644 | 92.24 | 92.91 | -0.68 [-0.81, -0.55] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 64.06 | -1.16 [-1.63, -0.71] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 93.37 | -0.41 [-0.53, -0.29] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 15.56 | -1.39 [-2.19, -0.50] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 91.25 | -1.64 [-2.05, -1.22] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.17 | -0.69 [-2.22, +0.83] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | Acc | 656 | 656 | 66.01 | 64.18 | +1.83 [-0.15, +3.81] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | BAcc | 656 | 656 | 64.71 | 63.09 | +1.62 [-0.89, +4.13] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI | Sensitivity | 656 | 656 | 61.99 | 60.82 | +1.17 [-3.38, +5.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | Acc | 207 | 207 | 65.22 | 65.22 | +0.00 [-3.38, +3.38] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 58.45 | +0.00 [-4.54, +4.64] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 45.83 | +0.00 [-8.33, +8.33] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 78.07 | -1.77 [-2.60, -0.97] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 78.07 | -1.77 [-2.60, -0.97] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 70.60 | -2.53 [-3.76, -1.34] |

### MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) minus MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025)

Internal IDs `mg4_grpo_only_p125_u100` and `mg4_ddx_cfbind_only_g025`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Acc | 395 | 395 | 69.62 | 70.38 | -0.76 [-3.54, +2.03] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | BAcc | 395 | 395 | 51.64 | 52.60 | -0.96 [-7.03, +5.32] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Macro F1 | 395 | 395 | 51.02 | 53.61 | -2.59 [-9.11, +4.06] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 55.45 | +1.98 [-3.96, +7.92] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 45.08 | +9.76 [+7.01, +12.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 95.74 | -5.08 [-6.28, -3.97] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 58.57 | -3.02 [-3.75, -2.29] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon | Specificity | 31008 | 644 | 92.24 | 93.15 | -0.91 [-1.13, -0.70] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 62.38 | +0.51 [-0.09, +1.15] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.56 | +0.41 [+0.24, +0.57] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 21.33 | -7.16 [-9.74, -4.61] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 95.29 | -5.68 [-6.44, -4.94] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 84.21 | -0.34 [-3.62, +2.48] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.89 | -0.42 [-2.50, +1.67] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | Acc | 656 | 656 | 66.01 | 68.90 | -2.90 [-5.79, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | BAcc | 656 | 656 | 64.71 | 62.50 | +2.21 [-0.99, +5.59] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | Sensitivity | 656 | 656 | 61.99 | 49.12 | +12.87 [+7.14, +18.71] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | Acc | 207 | 207 | 65.22 | 68.60 | -3.38 [-8.21, +1.45] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 57.74 | +0.71 [-5.46, +7.10] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 37.50 | +8.33 [-2.63, +20.01] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 75.47 | +0.83 [-0.27, +2.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 75.47 | +0.83 [-0.26, +1.95] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 61.47 | +6.60 [+4.85, +8.39] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Acc | 395 | 395 | 7.85 | 1.01 | +6.84 [+4.56, +9.37] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | BAcc | 395 | 395 | 8.31 | 0.79 | +7.52 [+4.11, +11.61] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Macro F1 | 395 | 395 | 12.66 | 1.52 | +11.14 [+6.26, +16.30] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Sensitivity | 395 | 395 | 21.78 | 3.96 | +17.82 [+10.89, +25.74] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 55.27 | 41.37 | +13.90 [+11.10, +16.80] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt_findings | Specificity | 2765 | 395 | 89.98 | 95.79 | -5.81 [-7.14, -4.57] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon | Positive F1 | 31008 | 644 | 59.57 | 60.08 | -0.51 [-1.11, +0.08] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon | Specificity | 31008 | 644 | 93.47 | 93.83 | -0.36 [-0.51, -0.21] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.21 | 62.95 | -0.74 [-1.36, -0.11] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_seen | Specificity | 24548 | 644 | 92.51 | 92.93 | -0.42 [-0.59, -0.25] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 27.49 | 24.63 | +2.86 [+0.26, +5.65] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_unseen | Specificity | 6460 | 644 | 96.96 | 97.09 | -0.13 [-0.40, +0.14] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | IU-Xray | Positive F1 | 607 | 338 | 83.33 | 84.21 | -0.88 [-3.12, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.56, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | MedThinkVQA | Acc | 720 | 720 | 26.39 | 28.33 | -1.94 [-3.61, -0.42] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | Acc | 656 | 656 | 65.24 | 53.66 | +11.59 [+8.69, +14.48] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | BAcc | 656 | 656 | 50.56 | 40.83 | +9.73 [+6.88, +12.71] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | Sensitivity | 656 | 656 | 19.88 | 14.04 | +5.85 [+1.18, +10.65] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | Acc | 207 | 207 | 59.90 | 49.76 | +10.14 [+4.83, +15.46] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | BAcc | 207 | 207 | 44.81 | 36.03 | +8.79 [+3.41, +14.50] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | Sensitivity | 207 | 207 | 16.67 | 10.42 | +6.25 [-2.17, +15.69] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | Acc | 3000 | 3000 | 55.90 | 53.10 | +2.80 [+1.63, +4.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 55.90 | 53.10 | +2.80 [+1.63, +3.99] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 26.67 | 25.53 | +1.13 [-0.40, +2.62] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Acc | 395 | 395 | 69.62 | 70.38 | -0.76 [-3.54, +2.03] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | BAcc | 395 | 395 | 51.64 | 52.60 | -0.96 [-7.03, +5.32] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Macro F1 | 395 | 395 | 50.89 | 53.61 | -2.72 [-9.14, +3.69] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt | Sensitivity | 395 | 395 | 57.43 | 55.45 | +1.98 [-3.96, +7.92] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 54.84 | 45.08 | +9.76 [+7.01, +12.56] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Derm7pt_findings | Specificity | 2765 | 395 | 90.66 | 95.74 | -5.08 [-6.28, -3.97] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon | Positive F1 | 31008 | 644 | 55.55 | 58.57 | -3.02 [-3.75, -2.29] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon | Specificity | 31008 | 644 | 92.24 | 93.15 | -0.91 [-1.13, -0.70] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_seen | Positive F1 | 24548 | 644 | 62.90 | 62.38 | +0.51 [-0.09, +1.15] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.56 | +0.41 [+0.24, +0.57] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 14.17 | 21.33 | -7.16 [-9.74, -4.61] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | SkinCon_unseen | Specificity | 6460 | 644 | 89.61 | 95.29 | -5.68 [-6.44, -4.94] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | IU-Xray | Positive F1 | 607 | 338 | 83.87 | 84.21 | -0.34 [-3.62, +2.48] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.89 | -0.42 [-2.50, +1.67] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | Acc | 656 | 656 | 66.01 | 68.90 | -2.90 [-5.79, +0.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | BAcc | 656 | 656 | 64.71 | 62.50 | +2.21 [-0.99, +5.59] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI | Sensitivity | 656 | 656 | 61.99 | 49.12 | +12.87 [+7.14, +18.71] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | Acc | 207 | 207 | 65.22 | 68.60 | -3.38 [-8.21, +1.45] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | BAcc | 207 | 207 | 58.45 | 57.74 | +0.71 [-5.46, +7.10] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 37.50 | +8.33 [-2.63, +20.01] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | Acc | 3000 | 3000 | 76.30 | 75.47 | +0.83 [-0.27, +2.00] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 76.30 | 75.47 | +0.83 [-0.26, +1.95] |
| e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.07 | 61.47 | +6.60 [+4.85, +8.39] |

## q9_ddx_anchor_p250_g015 step=3 elapsed=0.061h · 2026-12-25T20:55:00Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,476 tokens. Mean update time was 21.34 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 56738fd29a4056aeef380c26b4f731087f32a63a8d846d3644ce8dd06349dbec. Snapshot 1c826b9c94520ed7a2f0b061edba7b4a4e9506ed3c7f78d4dbbe08d1aee92b69 across 17 files. Audit df1c391ce15189056fec9f0367478c0bb95f77bf1f9eb61866414eca5c9cf122. Signed rank receipts 8586c224fa504662bdbcbe5bab9e1067e65b54a8e5d79a8f8d11b9032f88e050.

The independent receipt calculation verified 1,273 directed observations, 0 repeated observations, 46 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 5.27085e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_anchor_p250_g015 step=104 elapsed=0.537h · 2026-12-25T21:23:37Z

Verified 104 optimizer updates and 26,624 sampled responses. Mean training accuracy was 79.91%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,584,227 tokens. Mean update time was 17.07 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 35ead47f15a4922f30c0d61e61dffd3683fd736dc6c631c0dbca696f9e9c981b. Adapter 38e9d20c9cef60a7b1206169a4f9cdcf3fa4371b1da76af9025fc12dc7cca47d. Snapshot d76dc8a2d19bef89edb5b2fbbb506c12369232be87e4ae7bc1f61c51ec46f6f6 across 17 files. Audit 3b485263083c122a0d65d7801b31c59e7a182dee8ecba9026165b003571aa801. Signed rank receipts 630b85fc46a0ef7d6aefca7359b181a5baf28cb2d08336821c546241399d0d4b.

The independent receipt calculation verified 42,863 directed observations, 4 repeated observations, 1,257 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0131954. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 104 was 0.000. The first 104 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_anchor_p250_g015 step=200 elapsed=0.979h · 2026-12-25T21:50:11Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.26%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,049,293 tokens. Mean update time was 16.83 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 09bda6371f6505a820b7f6a59b1f5dd03c5b8974ff40ea0aa8cf1df55052f8b7. Snapshot a343b2074a89fdd83d70884c1354a61e49f11f0370dbcade5069bcf476fc1810 across 17 files. Audit a26e173cfa6ae313951d29d4235260f17ac10bf468747d737ca19d36fb8ff23a. Signed rank receipts 1b9647eee3cb083499a9624d54f637654e7a692bae21e18a463895dce34301c5.

The independent receipt calculation verified 82,321 directed observations, 16 repeated observations, 1,886 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0254499. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.000. The first 200 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_anchor_p250_g015 step=201 elapsed=0.984h · 2026-12-25T21:50:47Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.26%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,064,420 tokens. Mean update time was 16.83 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e811224aca4e360d2744217c1925258bca8e0b172f86327635881cf26236b33f. Adapter dac8fe319246480234bfb4dacdfcdc9ae92aae0168512f416bf0fdf7d8bd83bf. Snapshot e8624784988d99f099648bb7ff4397bf5b8a9eed8fbda1fa93f90e003876dfce across 17 files. Audit 0f7d659780b0342505466cf239661af0d359df411133a31a572943e341e65713. Signed rank receipts b32f7074b7ab08b3b68d39d298254f3a536c668b64cb3f0e5669519abd078c60.

The independent receipt calculation verified 82,727 directed observations, 16 repeated observations, 1,895 attenuated responses and 117 cited and placebo comparisons. Positive unscaled contrasts occurred on 89 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.001423, mean placebo minus cited log probability 0.000732, active fraction 0.004465, and mean squared placebo drift 0.000183. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 30 first-mention pairs, 0 diagnostic fallbacks and 87 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0254499. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 201 was 0.015. The first 200 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g015 | 1 | 0.015 | 0.016224 | 0.016224 | 0.277827 | 0.285939 | 0.036735 | 0.000 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22916 |
| 201 | 0.015 | 117 | 0.01622 | 0.28594 | 0.03673 | 42.22916 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 53 |
| SkinCon | 48 |
| IU-Xray | 16 |

## q9_ddx_anchor_p250_g015 step=305 elapsed=1.460h · 2026-12-25T22:19:12Z

Verified 305 optimizer updates and 78,080 sampled responses. Mean training accuracy was 81.72%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,671,103 tokens. Mean update time was 16.71 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 73a670336409d12176c28fcf49c3060963c314c6dea8c37d541debb42c05c0f2. Adapter aa4db8d19b09bb5ac53b038975a10fc14d6d9027ddf4027011f67e7e415f4d4e. Snapshot 154e5164f0e8c31e939fbef5d99be1c3fb0943cbe7686770d7a35df448cced62 across 17 files. Audit cf8f839de17c68004535eb9615e0020bf7802f936183a5a616a110550516737a. Signed rank receipts 5e9992693b251be42b9220096e5a31eb68ccc7dfbcf0068174e60c4fc0483ade.

The independent receipt calculation verified 126,238 directed observations, 17 repeated observations, 2,395 attenuated responses and 12,540 cited and placebo comparisons. Positive unscaled contrasts occurred on 10,953 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.052473, mean placebo minus cited log probability 1.021314, active fraction 0.142861, and mean squared placebo drift 0.063809. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 3,036 first-mention pairs, 0 diagnostic fallbacks and 9,504 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0423731. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 305 was 0.015. The first 200 updates had zero interventions. The active phase has 105 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g015 | 105 | 0.015 | 0.022032 | 0.021293 | 0.141776 | 0.152422 | 0.185350 | 0.103 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22916 |
| 201 | 0.015 | 117 | 0.01622 | 0.28594 | 0.03673 | 42.22916 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 6006 |
| SkinCon | 4854 |
| IU-Xray | 1680 |

## q9_ddx_anchor_p250_g015 step=400 elapsed=1.896h · 2026-12-25T22:45:14Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.26%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,137,488 tokens. Mean update time was 16.65 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 7e7a833e8249a187e09078e7f33dcb00dc333311895540975af89772f39499ad. Snapshot b3a3c94c57451445424d079cd993403935755a0410051c196100a741595dafc8 across 17 files. Audit b00a519387152ff5bdde529f1abfd90c6927a333cb89e50ca27a155de0e48e47. Signed rank receipts 86f5f27608669f22bbf6550c8d1b14471f053484e0a91f71f0b1dee6a9d48d60.

The independent receipt calculation verified 166,045 directed observations, 26 repeated observations, 2,890 attenuated responses and 23,951 cited and placebo comparisons. Positive unscaled contrasts occurred on 21,149 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.070888, mean placebo minus cited log probability 1.954729, active fraction 0.184708, and mean squared placebo drift 0.119813. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 5,855 first-mention pairs, 0 diagnostic fallbacks and 18,096 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.042906. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.015. The first 200 updates had zero interventions. The active phase has 200 updates and 5 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g015 | 200 | 0.015 | 0.019959 | 0.019417 | 0.132067 | 0.141776 | 0.239627 | 0.072 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22916 |
| 201 | 0.015 | 117 | 0.01622 | 0.28594 | 0.03673 | 42.22916 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 11525 |
| SkinCon | 9235 |
| IU-Xray | 3191 |

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g015 at 400 · 2026-12-25T22:45:54Z

Across the first 400 optimizer updates of q9_ddx_anchor_p250_g015, 5,855 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,096 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0196609 nats. The strict 2-nat ceiling was exceeded on 3/5855 (0.05%). Both terms exceeded their caps on 3/5855 (0.05%). Derm1M contributed 89,253 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 2636 | 23951 | 0.0194789 | 16/23951 (0.07%) | 516/23951 (2.15%) | 9/23951 (0.04%) | 9/23951 (0.04%) | 8555/23951 (35.72%) | 2830/23951 (11.82%) | 3.90522 | 0.239864 |
| First diagnosis | 318 | 5855 | 0.0196609 | 3/5855 (0.05%) | 274/5855 (4.68%) | 3/5855 (0.05%) | 3/5855 (0.05%) | 4699/5855 (80.26%) | 1532/5855 (26.17%) | 0.188717 | 0.251261 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 2318 | 18096 | 0.0194201 | 13/18096 (0.07%) | 242/18096 (1.34%) | 6/18096 (0.03%) | 6/18096 (0.03%) | 3856/18096 (21.31%) | 1298/18096 (7.17%) | 5.1077 | 0.236176 |
| Derm7pt · disease | 318 | 5855 | 0.0196609 | 3/5855 (0.05%) | 274/5855 (4.68%) | 3/5855 (0.05%) | 3/5855 (0.05%) | 4699/5855 (80.26%) | 1532/5855 (26.17%) | 0.188717 | 0.251261 |
| Derm7pt · finding | 749 | 5670 | 0.040824 | 11/5670 (0.19%) | 62/5670 (1.09%) | 5/5670 (0.09%) | 5/5670 (0.09%) | 1121/5670 (19.77%) | 32/5670 (0.56%) | 4.07767 | 0.0544049 |
| IU-Xray · finding | 399 | 3191 | 0.00121457 | 0/3191 (0.00%) | 32/3191 (1.00%) | 0/3191 (0.00%) | 0/3191 (0.00%) | 522/3191 (16.36%) | 324/3191 (10.15%) | 7.48432 | 0.665901 |
| SkinCon · finding | 1170 | 9235 | 0.0125693 | 2/9235 (0.02%) | 148/9235 (1.60%) | 1/9235 (0.01%) | 1/9235 (0.01%) | 2213/9235 (23.96%) | 942/9235 (10.20%) | 4.91891 | 0.199294 |
| First diagnosis · absent | 274 | 4144 | 0.0156182 | 1/4144 (0.02%) | 185/4144 (4.46%) | 1/4144 (0.02%) | 1/4144 (0.02%) | 3211/4144 (77.49%) | 1135/4144 (27.39%) | 0.250762 | 0.265667 |
| First diagnosis · early | 318 | 5855 | 0.0196609 | 3/5855 (0.05%) | 274/5855 (4.68%) | 3/5855 (0.05%) | 3/5855 (0.05%) | 4699/5855 (80.26%) | 1532/5855 (26.17%) | 0.188717 | 0.251261 |
| First diagnosis · present | 121 | 1711 | 0.0294521 | 2/1711 (0.12%) | 89/1711 (5.20%) | 2/1711 (0.12%) | 2/1711 (0.12%) | 1488/1711 (86.97%) | 397/1711 (23.20%) | 0.038447 | 0.216368 |
| direction · local | 2599 | 23653 | 0.0197231 | 16/23653 (0.07%) | 514/23653 (2.17%) | 9/23653 (0.04%) | 9/23653 (0.04%) | 8259/23653 (34.92%) | 2572/23653 (10.87%) | 3.95456 | 0.242668 |
| direction · other_projected | 2 | 2 | 0.00662604 | 0/2 (0.00%) | 1/2 (50.00%) | 0/2 (0.00%) | 0/2 (0.00%) | 1/2 (50.00%) | 0/2 (0.00%) | -1.08903 | 2.25851 |
| direction · prevalence_only | 37 | 296 | 5.4037e-05 | 0/296 (0.00%) | 1/296 (0.34%) | 0/296 (0.00%) | 0/296 (0.00%) | 295/296 (99.66%) | 258/296 (87.16%) | -0.003488 | 0.00210849 |
| Binary direct · absent | 1720 | 13575 | 0.0108124 | 3/13575 (0.02%) | 116/13575 (0.85%) | 1/13575 (0.01%) | 1/13575 (0.01%) | 2705/13575 (19.93%) | 926/13575 (6.82%) | 5.34974 | 0.197882 |
| Binary direct · early | 2318 | 18096 | 0.0194201 | 13/18096 (0.07%) | 242/18096 (1.34%) | 6/18096 (0.03%) | 6/18096 (0.03%) | 3856/18096 (21.31%) | 1298/18096 (7.17%) | 5.1077 | 0.236176 |
| Binary direct · present | 598 | 4521 | 0.045266 | 10/4521 (0.22%) | 126/4521 (2.79%) | 5/4521 (0.11%) | 5/4521 (0.11%) | 1151/4521 (25.46%) | 372/4521 (8.23%) | 4.38096 | 0.351159 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit b00a519387152ff5bdde529f1abfd90c6927a333cb89e50ca27a155de0e48e47. Rank receipts 86f5f27608669f22bbf6550c8d1b14471f053484e0a91f71f0b1dee6a9d48d60. Diagnostic 7ca55aac06451ff9dba9abdbe32c678637923076b27851ea9e7d2d277f3266c9. Program bd80782dde1a18796de2a135ef4cdddda64c3e81f3921f18013822e519867882.

## q9_ddx_anchor_p250_g015 step=505 elapsed=2.371h · 2026-12-25T23:13:46Z

Verified 505 optimizer updates and 129,280 sampled responses. Mean training accuracy was 82.66%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,738,681 tokens. Mean update time was 16.57 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order dfc8667ca3498ee7ce025107fb27d59ad5f9ff967b47ed91a2f74e3f532e2420. Adapter 53e2865ceaf5ce73ae6f4ad6fdd262b11159eefd0df99db91322bc016ec99b42. Snapshot 06c8744870b62ee9f8ddcb4f92b6e4e9653f9d9efdfc71b14d39359e35c53c45 across 17 files. Audit 3cfcdcbe9b8259ac3c40f733366c31a848c28a537055e3eb87a3682442804e93. Signed rank receipts c02178833a119b05cc91a1d5679b9bbc47d3e982cf258a8dbaf54b7a329a09c4.

The independent receipt calculation verified 209,052 directed observations, 39 repeated observations, 3,396 attenuated responses and 36,702 cited and placebo comparisons. Positive unscaled contrasts occurred on 32,553 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.081684, mean placebo minus cited log probability 2.832456, active fraction 0.207063, and mean squared placebo drift 0.202552. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 8,968 first-mention pairs, 0 diagnostic fallbacks and 27,734 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0992966. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 505 was 0.015. The first 200 updates had zero interventions. The active phase has 305 updates and 5 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g015 | 305 | 0.015 | 0.018787 | 0.018171 | 0.126161 | 0.135247 | 0.335373 | 0.067 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22916 |
| 201 | 0.015 | 117 | 0.01622 | 0.28594 | 0.03673 | 42.22916 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 17692 |
| SkinCon | 14155 |
| IU-Xray | 4855 |

## q9_ddx_anchor_p250_g015 step=600 elapsed=2.800h · 2026-12-25T23:39:33Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.99%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,184,839 tokens. Mean update time was 16.52 seconds. Highest policy allocation was 42.59 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b. Snapshot 001d0df04675f28b849d55966ad223e7d8abfd8111683c66bd2ccd438253a7e1 across 13 files. Audit fff5d06c3ddc0139bc4d2e5eb082ebbaf97e2a83b7bc778faf7ba288b090656b. Signed rank receipts 6cb6976dbe9cd2c809a6f15c367ba87e4105242f0567c504c88369f41cfff2bb.

The independent receipt calculation verified 247,719 directed observations, 42 repeated observations, 3,723 attenuated responses and 48,240 cited and placebo comparisons. Positive unscaled contrasts occurred on 42,951 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.086231, mean placebo minus cited log probability 3.474512, active fraction 0.220672, and mean squared placebo drift 0.212863. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 11,808 first-mention pairs, 0 diagnostic fallbacks and 36,432 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0992966. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.015. The first 200 updates had zero interventions. The active phase has 400 updates and 6 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g015 | 400 | 0.015 | 0.016821 | 0.016199 | 0.121247 | 0.129347 | 0.319294 | 0.069 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22916 |
| 201 | 0.015 | 117 | 0.01622 | 0.28594 | 0.03673 | 42.22916 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 23294 |
| SkinCon | 18599 |
| IU-Xray | 6347 |

## Start q9_ddx_anchor_p250_g015 clinical evaluation · 2026-12-25T23:40:03Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_ddx_anchor_p250_g015. Adapter SHA-256 is 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b.

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g015 at 600 · 2026-12-25T23:40:37Z

Across the first 600 optimizer updates of q9_ddx_anchor_p250_g015, 11,808 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,432 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0148507 nats. The strict 2-nat ceiling was exceeded on 9/11808 (0.08%). Both terms exceeded their caps on 8/11808 (0.07%). Derm1M contributed 132,527 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 4756 | 48240 | 0.0164029 | 31/48240 (0.06%) | 1020/48240 (2.11%) | 18/48240 (0.04%) | 18/48240 (0.04%) | 15417/48240 (31.96%) | 6115/48240 (12.68%) | 5.21658 | 0.319048 |
| First diagnosis | 326 | 11808 | 0.0148507 | 9/11808 (0.08%) | 486/11808 (4.12%) | 8/11808 (0.07%) | 8/11808 (0.07%) | 9537/11808 (80.77%) | 3644/11808 (30.86%) | 0.206673 | 0.230537 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 4430 | 36432 | 0.0169059 | 22/36432 (0.06%) | 534/36432 (1.47%) | 10/36432 (0.03%) | 10/36432 (0.03%) | 5880/36432 (16.14%) | 2471/36432 (6.78%) | 6.84035 | 0.347735 |
| Derm7pt · disease | 326 | 11808 | 0.0148507 | 9/11808 (0.08%) | 486/11808 (4.12%) | 8/11808 (0.07%) | 8/11808 (0.07%) | 9537/11808 (80.77%) | 3644/11808 (30.86%) | 0.206673 | 0.230537 |
| Derm7pt · finding | 1466 | 11486 | 0.0338186 | 17/11486 (0.15%) | 156/11486 (1.36%) | 6/11486 (0.05%) | 6/11486 (0.05%) | 1568/11486 (13.65%) | 40/11486 (0.35%) | 5.68191 | 0.0824208 |
| IU-Xray · finding | 608 | 6347 | 0.00103823 | 0/6347 (0.00%) | 73/6347 (1.15%) | 0/6347 (0.00%) | 0/6347 (0.00%) | 849/6347 (13.38%) | 619/6347 (9.75%) | 9.80406 | 1.10674 |
| SkinCon · finding | 2356 | 18599 | 0.0118762 | 5/18599 (0.03%) | 305/18599 (1.64%) | 4/18599 (0.02%) | 4/18599 (0.02%) | 3463/18599 (18.62%) | 1812/18599 (9.74%) | 6.54437 | 0.252568 |
| First diagnosis · absent | 292 | 8335 | 0.0118242 | 5/8335 (0.06%) | 333/8335 (4.00%) | 4/8335 (0.05%) | 4/8335 (0.05%) | 6594/8335 (79.11%) | 2698/8335 (32.37%) | 0.241666 | 0.237364 |
| First diagnosis · early | 318 | 5855 | 0.0196609 | 3/5855 (0.05%) | 274/5855 (4.68%) | 3/5855 (0.05%) | 3/5855 (0.05%) | 4699/5855 (80.26%) | 1532/5855 (26.17%) | 0.188717 | 0.251261 |
| First diagnosis · late | 320 | 5953 | 0.0101198 | 6/5953 (0.10%) | 212/5953 (3.56%) | 5/5953 (0.08%) | 5/5953 (0.08%) | 4838/5953 (81.27%) | 2112/5953 (35.48%) | 0.224334 | 0.210155 |
| First diagnosis · present | 129 | 3473 | 0.0221144 | 4/3473 (0.12%) | 153/3473 (4.41%) | 4/3473 (0.12%) | 4/3473 (0.12%) | 2943/3473 (84.74%) | 946/3473 (27.24%) | 0.122693 | 0.214153 |
| direction · local | 4706 | 47748 | 0.0165712 | 31/47748 (0.06%) | 1017/47748 (2.13%) | 18/47748 (0.04%) | 18/47748 (0.04%) | 14928/47748 (31.26%) | 5676/47748 (11.89%) | 5.27047 | 0.321967 |
| direction · other_projected | 3 | 3 | 0.00539543 | 0/3 (0.00%) | 1/3 (33.33%) | 0/3 (0.00%) | 0/3 (0.00%) | 2/3 (66.67%) | 0/3 (0.00%) | -0.728917 | 1.5057 |
| direction · other_trained | 1 | 1 | 9.65591e-06 | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 1/1 (100.00%) | 1/1 (100.00%) | 0.000174143 | 9.09578e-10 |
| direction · prevalence_only | 50 | 488 | 3.35753e-05 | 0/488 (0.00%) | 2/488 (0.41%) | 0/488 (0.00%) | 0/488 (0.00%) | 486/488 (99.59%) | 438/488 (89.75%) | -0.00938834 | 0.0268169 |
| Binary direct · absent | 3277 | 27456 | 0.0102634 | 10/27456 (0.04%) | 275/27456 (1.00%) | 4/27456 (0.01%) | 4/27456 (0.01%) | 4236/27456 (15.43%) | 1836/27456 (6.69%) | 7.17458 | 0.332438 |
| Binary direct · early | 2318 | 18096 | 0.0194201 | 13/18096 (0.07%) | 242/18096 (1.34%) | 6/18096 (0.03%) | 6/18096 (0.03%) | 3856/18096 (21.31%) | 1298/18096 (7.17%) | 5.1077 | 0.236176 |
| Binary direct · late | 2303 | 18336 | 0.0144247 | 9/18336 (0.05%) | 292/18336 (1.59%) | 4/18336 (0.02%) | 4/18336 (0.02%) | 2024/18336 (11.04%) | 1173/18336 (6.40%) | 8.55031 | 0.457834 |
| Binary direct · present | 1153 | 8976 | 0.0372243 | 12/8976 (0.13%) | 259/8976 (2.89%) | 6/8976 (0.07%) | 6/8976 (0.07%) | 1644/8976 (18.32%) | 635/8976 (7.07%) | 5.818 | 0.394527 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit fff5d06c3ddc0139bc4d2e5eb082ebbaf97e2a83b7bc778faf7ba288b090656b. Rank receipts 6cb6976dbe9cd2c809a6f15c367ba87e4105242f0567c504c88369f41cfff2bb. Diagnostic 93e03cffd72dbdbdd88ed48c1034273b59e093f12871d8005541bdf6c8df1da1. Program bd80782dde1a18796de2a135ef4cdddda64c3e81f3921f18013822e519867882.

## Pin the Qwen training replay at binding weight 0.015 · 2026-12-25T23:40:59Z

We bound Qwen CausalDDx (0.250, 0.015) to its registered step-600 adapter 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b. The independent read of its weights, training source, model version, state, editor and fixed intervention settings agreed. Input registration 110a551f5f2b97d23e63d88ed627f73b043da413f5f0f03473f6ea66f99ce037.

## Verify first answers for Qwen3.5-9B CausalDDx · 2026-12-26T00:05:44Z

Qwen3.5-9B with CausalDDx produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,056 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Adapter SHA-256 | Recipe | Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Derm7pt | raw | 395 | 248 | 31.14 | 14.70 | 21.11 | 20.79 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Derm7pt | structured | 395 | 0 | 75.19 | 57.50 | 56.23 | 62.38 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Derm7pt | structured-closed-retry | 395 | 0 | 75.19 | 57.50 | 56.23 | 62.38 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Derm7pt checklist | raw | 2765 | 0 | 81.45 | — | 49.38 | — | 92.11 | 57.64 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Derm7pt checklist | structured | 2765 | 0 | 81.56 | — | 47.85 | — | 93.37 | 56.11 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.56 | — | 47.85 | — | 93.37 | 56.11 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | SkinCon | raw | 31008 | 0 | 93.28 | — | 33.35 | — | 93.89 | 61.95 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | SkinCon | structured | 31008 | 0 | 93.72 | — | 34.76 | — | 94.44 | 63.18 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | SkinCon | structured-closed-retry | 31008 | 0 | 93.72 | — | 34.76 | — | 94.44 | 63.18 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | IU-Xray | raw | 607 | 0 | 98.19 | — | 61.09 | — | 99.46 | 88.66 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | IU-Xray | structured | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | IU-Xray | structured-closed-retry | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | MedThinkVQA | raw | 720 | 665 | 3.06 | — | — | — | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | MedThinkVQA | structured | 720 | 0 | 42.78 | — | — | — | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | MedThinkVQA | structured-closed-retry | 720 | 0 | 42.78 | — | — | — | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | DDI | raw | 656 | 37 | 56.25 | 60.76 | 56.17 | 70.18 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | DDI V–VI | raw | 207 | 23 | 51.21 | 52.97 | 50.86 | 56.25 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | DDI | structured | 656 | 0 | 61.59 | 64.37 | 59.02 | 70.18 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | DDI V–VI | structured | 207 | 0 | 57.49 | 57.06 | 52.84 | 56.25 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | DDI | structured-closed-retry | 656 | 0 | 61.59 | 64.37 | 59.02 | 70.18 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | DDI V–VI | structured-closed-retry | 207 | 0 | 57.49 | 57.06 | 52.84 | 56.25 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Fitzpatrick17k | raw | 3000 | 106 | 75.77 | 75.77 | 76.98 | 68.53 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Fitzpatrick17k | structured | 3000 | 0 | 78.07 | 78.07 | 77.96 | 71.20 | — | — |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.07 | 78.07 | 77.96 | 71.20 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 2.22e-16 before rounding. Adapter 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b. Prediction set 90a984a05da7952b5791dc2d5f5dd5ec0190b69a4154859cb57581511aad7231. Clinical replay c11c3c23cd57f6640e8537cc4c7c6ec5b39d9e92209eaf8e6413c57c9c5ecaa9.

| Adapter SHA-256 | Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- | --- |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 5829e7f56ebf25d5b45828d4632f139c8bcedfb6cf69e9c25fa1673140449e64 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 2299fbfd8a59701378657c6378ce1bc3d8a9b3937c4b03f762f5bf16b14feaf8 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 7e22ab361b08bae6814d399795ff73e12be9dc73f58e785319b074c32785e8a7 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | a128c69f1bb7f5b01a4a8c28ed4fdc84b6a82a1ced08348205e3ba9d92843003 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 82d844c211e1a9fe3f9dcd558a612249866cbf6a76ae487fd1a39597e5c8898b | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 0f46c4e06792419918f3998a3009041839100289eb79368c6586fd56620c10aa | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 1372dce6cd58bdd41ed3d4249bef6f93e59c7ed1f95e42a5e523c808a71bc04f | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_ddx_anchor_p250_g025 · 2026-12-26T00:06:11Z

The 70-hour guard registered q9_ddx_anchor_p250_g025 at 2026-12-26T00:06:07.335162+00:00 with registered training source dfdaacdd19b53fc59d9dced512bc31db5565a539. The launch revision is dfdaacdd19b53fc59d9dced512bc31db5565a539. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.025 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for Qwen CausalDDx (0.250, 0.015) · 2026-12-26T00:06:37Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 412bdf1b3c6cb9ad589577a85434bb6acb317c744ba53183dfb1ad879c1c1bc7.

### Qwen CausalDDx (0.250, 0.015) minus Qwen3.5-9B Outcome-GRPO (0.000, 0.000)

Internal IDs `q9_ddx_anchor_p250_g015` and `q9_outcome_acl_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Acc | 395 | 395 | 75.19 | 74.94 | +0.25 [-1.77, +2.28] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | BAcc | 395 | 395 | 57.50 | 57.20 | +0.30 [-2.29, +2.89] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Macro F1 | 395 | 395 | 56.23 | 55.76 | +0.48 [-2.07, +3.10] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Sensitivity | 395 | 395 | 62.38 | 60.40 | +1.98 [-2.97, +6.93] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Positive F1 | 2765 | 395 | 56.11 | 61.98 | -5.87 [-8.40, -3.55] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Specificity | 2765 | 395 | 93.37 | 89.21 | +4.16 [+3.19, +5.17] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Positive F1 | 31008 | 644 | 63.18 | 62.85 | +0.33 [-0.16, +0.83] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Specificity | 31008 | 644 | 94.44 | 94.42 | +0.02 [-0.08, +0.13] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Positive F1 | 24548 | 644 | 65.97 | 65.59 | +0.38 [-0.10, +0.87] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Specificity | 24548 | 644 | 93.70 | 93.58 | +0.11 [-0.01, +0.24] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 28.28 | +2.34 [-0.48, +5.36] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 97.44 | -0.32 [-0.51, -0.14] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | MedThinkVQA | Acc | 720 | 720 | 42.78 | 43.33 | -0.56 [-1.53, +0.42] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Acc | 656 | 656 | 61.59 | 61.74 | -0.15 [-2.60, +2.44] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | BAcc | 656 | 656 | 64.37 | 64.85 | -0.48 [-3.25, +2.21] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Sensitivity | 656 | 656 | 70.18 | 71.35 | -1.17 [-5.85, +3.38] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Acc | 207 | 207 | 57.49 | 59.42 | -1.93 [-6.76, +2.90] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | BAcc | 207 | 207 | 57.06 | 59.04 | -1.99 [-7.39, +3.27] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-11.54, +6.90] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 77.67 | +0.40 [-0.57, +1.37] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 77.67 | +0.40 [-0.56, +1.35] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 70.20 | +1.00 [-0.53, +2.51] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Acc | 395 | 395 | 31.14 | 21.27 | +9.87 [+6.84, +12.91] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | BAcc | 395 | 395 | 14.70 | 9.56 | +5.14 [+3.44, +7.04] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Macro F1 | 395 | 395 | 21.11 | 14.98 | +6.13 [+3.75, +8.89] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Sensitivity | 395 | 395 | 20.79 | 9.90 | +10.89 [+4.95, +16.83] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.64 | 61.95 | -4.32 [-6.60, -2.20] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Specificity | 2765 | 395 | 92.11 | 88.00 | +4.11 [+3.16, +5.11] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Positive F1 | 31008 | 644 | 61.95 | 62.00 | -0.04 [-0.54, +0.45] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Specificity | 31008 | 644 | 93.89 | 94.04 | -0.15 [-0.25, -0.05] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Positive F1 | 24548 | 644 | 64.92 | 64.91 | +0.01 [-0.48, +0.50] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Specificity | 24548 | 644 | 93.18 | 93.25 | -0.07 [-0.19, +0.05] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.04 | 28.04 | +2.01 [-0.34, +4.56] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Specificity | 6460 | 644 | 96.45 | 96.90 | -0.45 [-0.65, -0.25] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.23 | +1.43 [-2.07, +5.34] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | MedThinkVQA | Acc | 720 | 720 | 3.06 | 5.28 | -2.22 [-3.33, -1.25] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Acc | 656 | 656 | 56.25 | 58.54 | -2.29 [-4.57, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | BAcc | 656 | 656 | 60.76 | 62.49 | -1.74 [-4.10, +0.61] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Sensitivity | 656 | 656 | 70.18 | 70.76 | -0.58 [-4.43, +3.23] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Acc | 207 | 207 | 51.21 | 54.59 | -3.38 [-8.21, +1.45] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | BAcc | 207 | 207 | 52.97 | 54.44 | -1.47 [-7.55, +4.60] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 54.17 | +2.08 [-8.89, +13.21] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Acc | 3000 | 3000 | 75.77 | 75.63 | +0.13 [-0.83, +1.07] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | BAcc | 3000 | 3000 | 75.77 | 75.63 | +0.13 [-0.84, +1.07] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 67.20 | +1.33 [-0.20, +2.84] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Acc | 395 | 395 | 75.19 | 74.94 | +0.25 [-1.77, +2.28] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | BAcc | 395 | 395 | 57.50 | 57.20 | +0.30 [-2.29, +2.89] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Macro F1 | 395 | 395 | 56.23 | 55.59 | +0.64 [-1.92, +3.28] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Sensitivity | 395 | 395 | 62.38 | 60.40 | +1.98 [-2.97, +6.93] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Positive F1 | 2765 | 395 | 56.11 | 61.98 | -5.87 [-8.40, -3.55] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Specificity | 2765 | 395 | 93.37 | 89.21 | +4.16 [+3.19, +5.17] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Positive F1 | 31008 | 644 | 63.18 | 62.85 | +0.33 [-0.16, +0.83] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Specificity | 31008 | 644 | 94.44 | 94.42 | +0.02 [-0.08, +0.13] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Positive F1 | 24548 | 644 | 65.97 | 65.59 | +0.38 [-0.10, +0.87] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Specificity | 24548 | 644 | 93.70 | 93.58 | +0.11 [-0.01, +0.24] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 28.28 | +2.34 [-0.48, +5.36] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 97.44 | -0.32 [-0.51, -0.14] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | MedThinkVQA | Acc | 720 | 720 | 42.78 | 43.33 | -0.56 [-1.53, +0.42] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Acc | 656 | 656 | 61.59 | 61.74 | -0.15 [-2.60, +2.44] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | BAcc | 656 | 656 | 64.37 | 64.85 | -0.48 [-3.25, +2.21] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Sensitivity | 656 | 656 | 70.18 | 71.35 | -1.17 [-5.85, +3.38] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Acc | 207 | 207 | 57.49 | 59.42 | -1.93 [-6.76, +2.90] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | BAcc | 207 | 207 | 57.06 | 59.04 | -1.99 [-7.39, +3.27] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-11.54, +6.90] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 77.67 | +0.40 [-0.57, +1.37] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 77.67 | +0.40 [-0.56, +1.35] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 70.20 | +1.00 [-0.53, +2.51] |

### Qwen CausalDDx (0.250, 0.015) minus Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25)

Internal IDs `q9_ddx_anchor_p250_g015` and `q9_sonly_ont_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Acc | 395 | 395 | 75.19 | 75.95 | -0.76 [-3.04, +1.77] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | BAcc | 395 | 395 | 57.50 | 61.58 | -4.08 [-6.85, -1.45] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Macro F1 | 395 | 395 | 56.23 | 58.61 | -2.38 [-5.14, +0.26] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Sensitivity | 395 | 395 | 62.38 | 67.33 | -4.95 [-9.90, -0.99] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 56.11 | 58.00 | -1.89 [-3.58, -0.30] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Specificity | 2765 | 395 | 93.37 | 93.90 | -0.53 [-1.15, +0.05] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Positive F1 | 31008 | 644 | 63.18 | 64.52 | -1.35 [-1.94, -0.73] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Specificity | 31008 | 644 | 94.44 | 95.30 | -0.86 [-0.97, -0.75] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Positive F1 | 24548 | 644 | 65.97 | 67.13 | -1.16 [-1.72, -0.59] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Specificity | 24548 | 644 | 93.70 | 94.50 | -0.81 [-0.93, -0.69] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 28.57 | +2.05 [-1.63, +6.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 98.17 | -1.05 [-1.31, -0.80] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | MedThinkVQA | Acc | 720 | 720 | 42.78 | 43.19 | -0.42 [-1.11, +0.28] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Acc | 656 | 656 | 61.59 | 58.99 | +2.59 [+0.76, +4.42] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | BAcc | 656 | 656 | 64.37 | 64.13 | +0.24 [-1.73, +2.13] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Sensitivity | 656 | 656 | 70.18 | 74.85 | -4.68 [-8.05, -1.74] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Acc | 207 | 207 | 57.49 | 57.97 | -0.48 [-3.86, +2.90] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | BAcc | 207 | 207 | 57.06 | 61.01 | -3.95 [-8.93, +0.40] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 66.67 | -10.42 [-20.00, -2.27] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 78.87 | -0.80 [-1.47, -0.13] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 78.87 | -0.80 [-1.46, -0.13] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 74.53 | -3.33 [-4.40, -2.29] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Acc | 395 | 395 | 31.14 | 29.11 | +2.03 [-0.76, +4.81] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | BAcc | 395 | 395 | 14.70 | 15.02 | -0.32 [-2.04, +1.22] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Macro F1 | 395 | 395 | 21.11 | 22.31 | -1.20 [-3.55, +0.72] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Sensitivity | 395 | 395 | 20.79 | 26.73 | -5.94 [-10.89, -1.98] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.64 | 57.67 | -0.03 [-1.51, +1.46] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Specificity | 2765 | 395 | 92.11 | 92.98 | -0.87 [-1.52, -0.20] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Positive F1 | 31008 | 644 | 61.95 | 64.15 | -2.20 [-2.82, -1.57] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Specificity | 31008 | 644 | 93.89 | 94.99 | -1.11 [-1.24, -0.98] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Positive F1 | 24548 | 644 | 64.92 | 66.81 | -1.88 [-2.48, -1.28] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Specificity | 24548 | 644 | 93.18 | 94.23 | -1.05 [-1.19, -0.91] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.04 | 30.27 | -0.23 [-3.46, +3.23] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Specificity | 6460 | 644 | 96.45 | 97.76 | -1.30 [-1.60, -1.02] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Positive F1 | 607 | 338 | 88.66 | 86.02 | +2.64 [-1.48, +7.39] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | MedThinkVQA | Acc | 720 | 720 | 3.06 | 3.47 | -0.42 [-1.11, +0.14] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Acc | 656 | 656 | 56.25 | 52.90 | +3.35 [+1.68, +5.18] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | BAcc | 656 | 656 | 60.76 | 58.30 | +2.46 [+0.44, +4.49] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Sensitivity | 656 | 656 | 70.18 | 69.59 | +0.58 [-2.92, +4.07] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Acc | 207 | 207 | 51.21 | 46.86 | +4.35 [+0.97, +7.73] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | BAcc | 207 | 207 | 52.97 | 49.41 | +3.56 [-1.36, +8.55] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 54.17 | +2.08 [-7.14, +11.43] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Acc | 3000 | 3000 | 75.77 | 74.07 | +1.70 [+0.93, +2.43] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 75.77 | 74.07 | +1.70 [+0.95, +2.44] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 68.13 | +0.40 [-0.79, +1.56] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Acc | 395 | 395 | 75.19 | 75.95 | -0.76 [-3.04, +1.77] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | BAcc | 395 | 395 | 57.50 | 61.58 | -4.08 [-6.85, -1.45] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Macro F1 | 395 | 395 | 56.23 | 58.61 | -2.38 [-5.14, +0.26] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Sensitivity | 395 | 395 | 62.38 | 67.33 | -4.95 [-9.90, -0.99] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 56.11 | 58.00 | -1.89 [-3.58, -0.30] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Specificity | 2765 | 395 | 93.37 | 93.90 | -0.53 [-1.15, +0.05] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Positive F1 | 31008 | 644 | 63.18 | 64.52 | -1.35 [-1.94, -0.73] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Specificity | 31008 | 644 | 94.44 | 95.30 | -0.86 [-0.97, -0.75] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Positive F1 | 24548 | 644 | 65.97 | 67.13 | -1.16 [-1.72, -0.59] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Specificity | 24548 | 644 | 93.70 | 94.50 | -0.81 [-0.93, -0.69] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 28.57 | +2.05 [-1.63, +6.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 98.17 | -1.05 [-1.31, -0.80] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | MedThinkVQA | Acc | 720 | 720 | 42.78 | 43.19 | -0.42 [-1.11, +0.28] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Acc | 656 | 656 | 61.59 | 58.99 | +2.59 [+0.76, +4.42] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | BAcc | 656 | 656 | 64.37 | 64.13 | +0.24 [-1.73, +2.13] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Sensitivity | 656 | 656 | 70.18 | 74.85 | -4.68 [-8.05, -1.74] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Acc | 207 | 207 | 57.49 | 57.97 | -0.48 [-3.86, +2.90] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | BAcc | 207 | 207 | 57.06 | 61.01 | -3.95 [-8.93, +0.40] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 66.67 | -10.42 [-20.00, -2.27] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 78.87 | -0.80 [-1.47, -0.13] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 78.87 | -0.80 [-1.46, -0.13] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 74.53 | -3.33 [-4.40, -2.29] |

### Qwen CausalDDx (0.250, 0.015) minus Qwen CausalDDx (0.250, 0.045)

Internal IDs `q9_ddx_anchor_p250_g015` and `q9_ddx_anchor_p250_g045`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Acc | 395 | 395 | 75.19 | 75.44 | -0.25 [-2.28, +1.77] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | BAcc | 395 | 395 | 57.50 | 55.70 | +1.80 [-3.70, +7.40] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Macro F1 | 395 | 395 | 56.23 | 57.94 | -1.71 [-7.40, +4.11] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Sensitivity | 395 | 395 | 62.38 | 62.38 | +0.00 [-4.95, +4.95] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Positive F1 | 2765 | 395 | 56.11 | 59.97 | -3.86 [-5.83, -1.98] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Specificity | 2765 | 395 | 93.37 | 91.00 | +2.37 [+1.73, +3.07] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Positive F1 | 31008 | 644 | 63.18 | 62.33 | +0.84 [+0.44, +1.23] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Specificity | 31008 | 644 | 94.44 | 94.02 | +0.41 [+0.33, +0.50] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Positive F1 | 24548 | 644 | 65.97 | 65.13 | +0.84 [+0.44, +1.23] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Specificity | 24548 | 644 | 93.70 | 93.26 | +0.43 [+0.34, +0.53] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 31.01 | -0.39 [-2.30, +1.25] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 96.77 | +0.35 [+0.21, +0.51] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | MedThinkVQA | Acc | 720 | 720 | 42.78 | 43.61 | -0.83 [-1.81, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Acc | 656 | 656 | 61.59 | 64.18 | -2.59 [-4.42, -0.76] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | BAcc | 656 | 656 | 64.37 | 65.17 | -0.81 [-2.46, +0.99] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Sensitivity | 656 | 656 | 70.18 | 67.25 | +2.92 [+0.60, +5.70] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Acc | 207 | 207 | 57.49 | 63.29 | -5.80 [-9.66, -2.42] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | BAcc | 207 | 207 | 57.06 | 60.83 | -3.77 [-6.21, -1.50] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 56.25 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 77.50 | +0.57 [-0.13, +1.27] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 77.50 | +0.57 [-0.13, +1.26] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 68.93 | +2.27 [+1.14, +3.41] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Acc | 395 | 395 | 31.14 | 45.57 | -14.43 [-17.97, -11.14] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | BAcc | 395 | 395 | 14.70 | 20.74 | -6.04 [-7.96, -4.31] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Macro F1 | 395 | 395 | 21.11 | 26.32 | -5.21 [-7.79, -3.06] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Sensitivity | 395 | 395 | 20.79 | 24.75 | -3.96 [-9.90, +0.99] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.64 | 62.08 | -4.44 [-6.52, -2.55] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Specificity | 2765 | 395 | 92.11 | 89.21 | +2.90 [+2.11, +3.77] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Positive F1 | 31008 | 644 | 61.95 | 60.72 | +1.24 [+0.85, +1.62] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Specificity | 31008 | 644 | 93.89 | 93.36 | +0.53 [+0.43, +0.62] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Positive F1 | 24548 | 644 | 64.92 | 63.86 | +1.07 [+0.68, +1.45] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Specificity | 24548 | 644 | 93.18 | 92.65 | +0.53 [+0.42, +0.64] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.04 | 28.40 | +1.64 [-0.14, +3.33] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Specificity | 6460 | 644 | 96.45 | 95.93 | +0.52 [+0.35, +0.71] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Positive F1 | 607 | 338 | 88.66 | 88.66 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | MedThinkVQA | Acc | 720 | 720 | 3.06 | 4.03 | -0.97 [-1.81, -0.28] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Acc | 656 | 656 | 56.25 | 59.45 | -3.20 [-5.18, -1.37] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | BAcc | 656 | 656 | 60.76 | 62.17 | -1.41 [-3.20, +0.43] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Sensitivity | 656 | 656 | 70.18 | 67.84 | +2.34 [-0.52, +5.29] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Acc | 207 | 207 | 51.21 | 56.52 | -5.31 [-9.18, -1.45] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | BAcc | 207 | 207 | 52.97 | 54.97 | -2.00 [-6.54, +2.82] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 52.08 | +4.17 [-3.77, +12.50] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Acc | 3000 | 3000 | 75.77 | 76.40 | -0.63 [-1.33, +0.03] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | BAcc | 3000 | 3000 | 75.77 | 76.40 | -0.63 [-1.33, +0.05] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.53 | 67.80 | +0.73 [-0.39, +1.85] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Acc | 395 | 395 | 75.19 | 75.44 | -0.25 [-2.28, +1.77] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | BAcc | 395 | 395 | 57.50 | 55.70 | +1.80 [-3.70, +7.40] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Macro F1 | 395 | 395 | 56.23 | 57.94 | -1.71 [-7.40, +4.11] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Sensitivity | 395 | 395 | 62.38 | 62.38 | +0.00 [-4.95, +4.95] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Positive F1 | 2765 | 395 | 56.11 | 59.97 | -3.86 [-5.83, -1.98] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Specificity | 2765 | 395 | 93.37 | 91.00 | +2.37 [+1.73, +3.07] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Positive F1 | 31008 | 644 | 63.18 | 62.33 | +0.84 [+0.44, +1.23] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Specificity | 31008 | 644 | 94.44 | 94.02 | +0.41 [+0.33, +0.50] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Positive F1 | 24548 | 644 | 65.97 | 65.13 | +0.84 [+0.44, +1.23] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Specificity | 24548 | 644 | 93.70 | 93.26 | +0.43 [+0.34, +0.53] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.62 | 31.01 | -0.39 [-2.30, +1.25] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Specificity | 6460 | 644 | 97.12 | 96.77 | +0.35 [+0.21, +0.51] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | MedThinkVQA | Acc | 720 | 720 | 42.78 | 43.61 | -0.83 [-1.81, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Acc | 656 | 656 | 61.59 | 64.18 | -2.59 [-4.42, -0.76] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | BAcc | 656 | 656 | 64.37 | 65.17 | -0.81 [-2.46, +0.99] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Sensitivity | 656 | 656 | 70.18 | 67.25 | +2.92 [+0.60, +5.70] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Acc | 207 | 207 | 57.49 | 63.29 | -5.80 [-9.66, -2.42] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | BAcc | 207 | 207 | 57.06 | 60.83 | -3.77 [-6.21, -1.50] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 56.25 | +0.00 [+0.00, +0.00] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 77.50 | +0.57 [-0.13, +1.27] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 77.50 | +0.57 [-0.13, +1.26] |
| 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 71.20 | 68.93 | +2.27 [+1.14, +3.41] |

## q9_ddx_anchor_p250_g025 step=3 elapsed=0.076h · 2026-12-26T00:11:26Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,477 tokens. Mean update time was 20.49 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 681c78ce8d560a1c03150c76515d02831e87e971d95ef07f801f6ee2373dc1ce. Snapshot d5b4f2b8525d9aeec721387e3a0287e863ac1ca6ebdc9e4fcfc9094a662b75ba across 17 files. Audit a93df7c9aff462dccf967aac2bce194e5d00914e9c86c793fe5b21113698415c. Signed rank receipts 273b1f7888dce5ef1bdbc0bba88ef699172862370653af672a2fd7a811a40718.

The independent receipt calculation verified 1,273 directed observations, 0 repeated observations, 41 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 5.03085e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_anchor_p250_g025 step=104 elapsed=0.553h · 2026-12-26T00:40:05Z

Verified 104 optimizer updates and 26,624 sampled responses. Mean training accuracy was 79.96%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,579,203 tokens. Mean update time was 17.09 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 35ead47f15a4922f30c0d61e61dffd3683fd736dc6c631c0dbca696f9e9c981b. Adapter 2cf643290e413d5e06ebe952a888e535210936d79d772431889cb1107043a7d3. Snapshot 9292063f33f24857a8e5e8767aebb39fae85242dca7eea62bd38beffa263f7c2 across 17 files. Audit 69d0aac2fb32cd934c4f3bc0bbdc46907c516198728fda136979f42edc065d3b. Signed rank receipts 92bc1a24ef0b0ba1b156c4c912a9c68ea22eb8ca5b2a00d1257d9b570aa5e640.

The independent receipt calculation verified 42,625 directed observations, 8 repeated observations, 1,250 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0137392. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 104 was 0.000. The first 104 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_anchor_p250_g025 step=200 elapsed=0.996h · 2026-12-26T01:06:40Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.27%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,042,652 tokens. Mean update time was 16.84 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter f4aa74f1b70c5176f6442df1de167030f45d4ae0ec89620353a6a4bb75ed45cc. Snapshot 9452d3ffad4aaf985453f325197c807682d27863469afd5995bf51c30dd3966b across 17 files. Audit 260726e3af80dc7b45b239e671a16c2ad09c81c8fcffa5d439f59ead3baf2b79. Signed rank receipts ae8c41540e239de2e586c0a7bebba8b61357955a23b0f54f34150045a1c1f95b.

The independent receipt calculation verified 82,009 directed observations, 19 repeated observations, 1,866 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0200827. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.000. The first 200 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_anchor_p250_g025 step=201 elapsed=1.000h · 2026-12-26T01:07:18Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.27%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,057,840 tokens. Mean update time was 16.84 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e811224aca4e360d2744217c1925258bca8e0b172f86327635881cf26236b33f. Adapter 40c7c28af796263b906bc8fc778d5435a7d3ce3fa2deb5e7d14e89834d8b7c10. Snapshot 6d6717f12e0210ee67846e42601b4c313dbd9ce0aa1ce902b510bc55b5dd0c86 across 17 files. Audit 8cf0feffdab2165b6ca96ee30a858cc73671eb725e072cc1fde656ff4b327abb. Signed rank receipts 2b0a494043f8d319f3ebe541515a3324ec7b8e2f342fa53b176ff9a6e153ee64.

The independent receipt calculation verified 82,418 directed observations, 19 repeated observations, 1,876 attenuated responses and 118 cited and placebo comparisons. Positive unscaled contrasts occurred on 88 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.001435, mean placebo minus cited log probability 0.000680, active fraction 0.004511, and mean squared placebo drift 0.000228. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 31 first-mention pairs, 0 diagnostic fallbacks and 87 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0200827. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 201 was 0.025. The first 200 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g025 | 1 | 0.025 | 0.017853 | 0.017853 | 0.279423 | 0.288350 | 0.045922 | 0.000 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23118 |
| 201 | 0.025 | 118 | 0.01785 | 0.28835 | 0.04592 | 42.23118 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 54 |
| SkinCon | 48 |
| IU-Xray | 16 |

## q9_ddx_anchor_p250_g025 step=304 elapsed=1.474h · 2026-12-26T01:35:23Z

Verified 304 optimizer updates and 77,824 sampled responses. Mean training accuracy was 81.75%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,645,901 tokens. Mean update time was 16.74 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a06cbec5a228aeb3ffdecdffb163d385485725dc076d3ab66b68905730d8d73b. Adapter a34af683501f018cd2be799e182ab40db492f92b5db711b5bfd1279a9232ea44. Snapshot a668a17b32adfb72efc43e3f34bf10d605139ffde3fde485ce5714b90e5f437e across 17 files. Audit e82e1c4ca547d7bc302da182eb771d57a9d1c5acf63d27284abc2822cf4b0b83. Signed rank receipts ae0b7b2ee792e2c02b12b21d552ca17cfaa2ed76962d45ab44c265bc918bbf9a.

The independent receipt calculation verified 125,449 directed observations, 25 repeated observations, 2,401 attenuated responses and 12,432 cited and placebo comparisons. Positive unscaled contrasts occurred on 10,850 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.051264, mean placebo minus cited log probability 1.069235, active fraction 0.136529, and mean squared placebo drift 0.057768. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 3,012 first-mention pairs, 0 diagnostic fallbacks and 9,420 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0505716. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 304 was 0.025. The first 200 updates had zero interventions. The active phase has 104 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g025 | 104 | 0.025 | 0.023313 | 0.022724 | 0.138486 | 0.149848 | 0.168861 | 0.097 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23118 |
| 201 | 0.025 | 118 | 0.01785 | 0.28835 | 0.04592 | 42.23118 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 5964 |
| SkinCon | 4804 |
| IU-Xray | 1664 |

## q9_ddx_anchor_p250_g025 step=400 elapsed=1.916h · 2026-12-26T02:02:20Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.30%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,120,840 tokens. Mean update time was 16.69 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter b1b19710c983927018acb8777e14d8b4b985b5b9a9c4d632b5684ae1224bd8e2. Snapshot e09df644baf350b55aac69ae0cf1fdf67bb30b89d006071e4433334c0fc89efd across 17 files. Audit dcb9da63e111db94b68a2040bc742302b90a3409c1b9ee4130c83a30d6f36d86. Signed rank receipts 7d1ce46baa4d1a963eba134077d465c43a567f1475a41f8cf2e595d913f3cb57.

The independent receipt calculation verified 165,426 directed observations, 33 repeated observations, 2,921 attenuated responses and 23,955 cited and placebo comparisons. Positive unscaled contrasts occurred on 21,145 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.069435, mean placebo minus cited log probability 1.991930, active fraction 0.178624, and mean squared placebo drift 0.125615. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 5,861 first-mention pairs, 0 diagnostic fallbacks and 18,094 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0505716. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.025. The first 200 updates had zero interventions. The active phase has 200 updates and 5 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g025 | 200 | 0.025 | 0.020556 | 0.020074 | 0.128834 | 0.138871 | 0.251229 | 0.076 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23118 |
| 201 | 0.025 | 118 | 0.01785 | 0.28835 | 0.04592 | 42.23118 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 11528 |
| SkinCon | 9235 |
| IU-Xray | 3192 |

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g025 at 400 · 2026-12-26T02:03:04Z

Across the first 400 optimizer updates of q9_ddx_anchor_p250_g025, 5,861 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,094 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0205528 nats. The strict 2-nat ceiling was exceeded on 5/5861 (0.09%). Both terms exceeded their caps on 3/5861 (0.05%). Derm1M contributed 88,635 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 2643 | 23955 | 0.0201165 | 17/23955 (0.07%) | 485/23955 (2.02%) | 7/23955 (0.03%) | 7/23955 (0.03%) | 8285/23955 (34.59%) | 2578/23955 (10.76%) | 3.97997 | 0.251439 |
| First diagnosis | 320 | 5861 | 0.0205528 | 5/5861 (0.09%) | 248/5861 (4.23%) | 3/5861 (0.05%) | 3/5861 (0.05%) | 4734/5861 (80.77%) | 1293/5861 (22.06%) | 0.19257 | 0.255314 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 2323 | 18094 | 0.0199752 | 12/18094 (0.07%) | 237/18094 (1.31%) | 4/18094 (0.02%) | 4/18094 (0.02%) | 3551/18094 (19.63%) | 1285/18094 (7.10%) | 5.20678 | 0.250184 |
| Derm7pt · disease | 320 | 5861 | 0.0205528 | 5/5861 (0.09%) | 248/5861 (4.23%) | 3/5861 (0.05%) | 3/5861 (0.05%) | 4734/5861 (80.77%) | 1293/5861 (22.06%) | 0.19257 | 0.255314 |
| Derm7pt · finding | 751 | 5667 | 0.0412403 | 10/5667 (0.18%) | 55/5667 (0.97%) | 3/5667 (0.05%) | 3/5667 (0.05%) | 965/5667 (17.03%) | 39/5667 (0.69%) | 4.21589 | 0.0605347 |
| IU-Xray · finding | 399 | 3192 | 0.00105137 | 0/3192 (0.00%) | 34/3192 (1.07%) | 0/3192 (0.00%) | 0/3192 (0.00%) | 512/3192 (16.04%) | 330/3192 (10.34%) | 7.67813 | 0.68863 |
| SkinCon · finding | 1173 | 9235 | 0.0134668 | 2/9235 (0.02%) | 148/9235 (1.60%) | 1/9235 (0.01%) | 1/9235 (0.01%) | 2074/9235 (22.46%) | 916/9235 (9.92%) | 4.96064 | 0.215016 |
| First diagnosis · absent | 280 | 4147 | 0.018782 | 3/4147 (0.07%) | 186/4147 (4.49%) | 1/4147 (0.02%) | 1/4147 (0.02%) | 3245/4147 (78.25%) | 970/4147 (23.39%) | 0.246025 | 0.297337 |
| First diagnosis · early | 320 | 5861 | 0.0205528 | 5/5861 (0.09%) | 248/5861 (4.23%) | 3/5861 (0.05%) | 3/5861 (0.05%) | 4734/5861 (80.77%) | 1293/5861 (22.06%) | 0.19257 | 0.255314 |
| First diagnosis · present | 122 | 1714 | 0.0248371 | 2/1714 (0.12%) | 62/1714 (3.62%) | 2/1714 (0.12%) | 2/1714 (0.12%) | 1489/1714 (86.87%) | 323/1714 (18.84%) | 0.0632358 | 0.153641 |
| direction · local | 2606 | 23657 | 0.0203684 | 17/23657 (0.07%) | 483/23657 (2.04%) | 7/23657 (0.03%) | 7/23657 (0.03%) | 7989/23657 (33.77%) | 2326/23657 (9.83%) | 4.03034 | 0.253818 |
| direction · other_projected | 2 | 2 | 0.0111841 | 0/2 (0.00%) | 1/2 (50.00%) | 0/2 (0.00%) | 0/2 (0.00%) | 1/2 (50.00%) | 0/2 (0.00%) | -1.92416 | 8.50688 |
| direction · prevalence_only | 37 | 296 | 4.67353e-05 | 0/296 (0.00%) | 1/296 (0.34%) | 0/296 (0.00%) | 0/296 (0.00%) | 295/296 (99.66%) | 252/296 (85.14%) | -0.00573913 | 0.00551026 |
| Binary direct · absent | 1722 | 13585 | 0.0113362 | 1/13585 (0.01%) | 105/13585 (0.77%) | 1/13585 (0.01%) | 1/13585 (0.01%) | 2544/13585 (18.73%) | 906/13585 (6.67%) | 5.41761 | 0.197152 |
| Binary direct · early | 2323 | 18094 | 0.0199752 | 12/18094 (0.07%) | 237/18094 (1.31%) | 4/18094 (0.02%) | 4/18094 (0.02%) | 3551/18094 (19.63%) | 1285/18094 (7.10%) | 5.20678 | 0.250184 |
| Binary direct · present | 601 | 4509 | 0.0460032 | 11/4509 (0.24%) | 132/4509 (2.93%) | 3/4509 (0.07%) | 3/4509 (0.07%) | 1007/4509 (22.33%) | 379/4509 (8.41%) | 4.5716 | 0.409961 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit dcb9da63e111db94b68a2040bc742302b90a3409c1b9ee4130c83a30d6f36d86. Rank receipts 7d1ce46baa4d1a963eba134077d465c43a567f1475a41f8cf2e595d913f3cb57. Diagnostic 852996f09ba9f5c58708ec2adb0b49ea5682300fd81ef74323ab75faa2849fbb. Program bd80782dde1a18796de2a135ef4cdddda64c3e81f3921f18013822e519867882.

## q9_ddx_anchor_p250_g025 step=504 elapsed=2.389h · 2026-12-26T02:30:23Z

Verified 504 optimizer updates and 129,024 sampled responses. Mean training accuracy was 82.67%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,701,935 tokens. Mean update time was 16.62 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order cea77c7807982946590418a3ee6240a2e1272e3463b7706b742a5b076637f294. Adapter 076d4c212fa15e35585dabd6d337258fc2d56d216748f516f0509fe8c388ab28. Snapshot 4de36903f965d88306e4e0b345f966c5097435afc3ecae752104053145782a09 across 17 files. Audit 7aee3fe95c30ff88cf0656e7083bdfd13a7175a96488186ddf1c9d0f93bfcec3. Signed rank receipts 726897d8d0d67d75c155a04ac7ba2ae04af612eb65b311c1ec161dc9ecb4fa0f.

The independent receipt calculation verified 207,845 directed observations, 44 repeated observations, 3,392 attenuated responses and 36,567 cited and placebo comparisons. Positive unscaled contrasts occurred on 32,578 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.079413, mean placebo minus cited log probability 2.881141, active fraction 0.201346, and mean squared placebo drift 0.208600. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 8,946 first-mention pairs, 0 diagnostic fallbacks and 27,621 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.086838. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 504 was 0.025. The first 200 updates had zero interventions. The active phase has 304 updates and 5 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g025 | 304 | 0.025 | 0.018720 | 0.018358 | 0.122479 | 0.131658 | 0.345836 | 0.064 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23118 |
| 201 | 0.025 | 118 | 0.01785 | 0.28835 | 0.04592 | 42.23118 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 17632 |
| SkinCon | 14095 |
| IU-Xray | 4840 |

## q9_ddx_anchor_p250_g025 step=600 elapsed=2.822h · 2026-12-26T02:56:21Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.99%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,163,616 tokens. Mean update time was 16.56 seconds. Highest policy allocation was 42.59 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1. Snapshot 2c5504280b81c753418a27ebcb402e66dcf7969ce3af5747ac793d5c34a21657 across 13 files. Audit f977b80332a6bd7fae5e4874999d861bc6cdd9bade4845444787035fbc0c1d37. Signed rank receipts 9a37762f281f3f1f354cf263bec532f437ada1f4802f147f197ff811475a381d.

The independent receipt calculation verified 246,933 directed observations, 49 repeated observations, 3,755 attenuated responses and 48,215 cited and placebo comparisons. Positive unscaled contrasts occurred on 43,215 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.084227, mean placebo minus cited log probability 3.547889, active fraction 0.213421, and mean squared placebo drift 0.227070. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 11,792 first-mention pairs, 0 diagnostic fallbacks and 36,423 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0989015. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.025. The first 200 updates had zero interventions. The active phase has 400 updates and 6 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g025 | 400 | 0.025 | 0.016916 | 0.016583 | 0.118049 | 0.126340 | 0.340606 | 0.057 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23118 |
| 201 | 0.025 | 118 | 0.01785 | 0.28835 | 0.04592 | 42.23118 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 23272 |
| SkinCon | 18593 |
| IU-Xray | 6350 |

## Start q9_ddx_anchor_p250_g025 clinical evaluation · 2026-12-26T02:56:51Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_ddx_anchor_p250_g025. Adapter SHA-256 is 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1.

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g025 at 600 · 2026-12-26T02:57:29Z

Across the first 600 optimizer updates of q9_ddx_anchor_p250_g025, 11,792 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,423 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0157872 nats. The strict 2-nat ceiling was exceeded on 8/11792 (0.07%). Both terms exceeded their caps on 5/11792 (0.04%). Derm1M contributed 131,743 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 4757 | 48215 | 0.0165133 | 26/48215 (0.05%) | 982/48215 (2.04%) | 10/48215 (0.02%) | 10/48215 (0.02%) | 14908/48215 (30.92%) | 5334/48215 (11.06%) | 5.32574 | 0.340262 |
| First diagnosis | 326 | 11792 | 0.0157872 | 8/11792 (0.07%) | 470/11792 (3.99%) | 5/11792 (0.04%) | 5/11792 (0.04%) | 9470/11792 (80.31%) | 2957/11792 (25.08%) | 0.214521 | 0.263185 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 4431 | 36423 | 0.0167483 | 18/36423 (0.05%) | 512/36423 (1.41%) | 5/36423 (0.01%) | 5/36423 (0.01%) | 5438/36423 (14.93%) | 2377/36423 (6.53%) | 6.9805 | 0.365216 |
| Derm7pt · disease | 326 | 11792 | 0.0157872 | 8/11792 (0.07%) | 470/11792 (3.99%) | 5/11792 (0.04%) | 5/11792 (0.04%) | 9470/11792 (80.31%) | 2957/11792 (25.08%) | 0.214521 | 0.263185 |
| Derm7pt · finding | 1467 | 11480 | 0.0338446 | 16/11480 (0.14%) | 138/11480 (1.20%) | 4/11480 (0.03%) | 4/11480 (0.03%) | 1416/11480 (12.33%) | 47/11480 (0.41%) | 5.82621 | 0.0832687 |
| IU-Xray · finding | 608 | 6350 | 0.000867374 | 0/6350 (0.00%) | 78/6350 (1.23%) | 0/6350 (0.00%) | 0/6350 (0.00%) | 855/6350 (13.46%) | 625/6350 (9.84%) | 9.92561 | 1.20252 |
| SkinCon · finding | 2356 | 18593 | 0.0116162 | 2/18593 (0.01%) | 296/18593 (1.59%) | 1/18593 (0.01%) | 1/18593 (0.01%) | 3167/18593 (17.03%) | 1705/18593 (9.17%) | 6.68737 | 0.253338 |
| First diagnosis · absent | 295 | 8326 | 0.014314 | 6/8326 (0.07%) | 341/8326 (4.10%) | 3/8326 (0.04%) | 3/8326 (0.04%) | 6553/8326 (78.71%) | 2259/8326 (27.13%) | 0.254217 | 0.289844 |
| First diagnosis · early | 320 | 5861 | 0.0205528 | 5/5861 (0.09%) | 248/5861 (4.23%) | 3/5861 (0.05%) | 3/5861 (0.05%) | 4734/5861 (80.77%) | 1293/5861 (22.06%) | 0.19257 | 0.255314 |
| First diagnosis · late | 320 | 5931 | 0.0110779 | 3/5931 (0.05%) | 222/5931 (3.74%) | 2/5931 (0.03%) | 2/5931 (0.03%) | 4736/5931 (79.85%) | 1664/5931 (28.06%) | 0.236214 | 0.270964 |
| First diagnosis · present | 129 | 3466 | 0.0193262 | 2/3466 (0.06%) | 129/3466 (3.72%) | 2/3466 (0.06%) | 2/3466 (0.06%) | 2917/3466 (84.16%) | 698/3466 (20.14%) | 0.119165 | 0.199145 |
| direction · local | 4707 | 47723 | 0.0166826 | 26/47723 (0.05%) | 979/47723 (2.05%) | 10/47723 (0.02%) | 10/47723 (0.02%) | 14419/47723 (30.21%) | 4900/47723 (10.27%) | 5.38081 | 0.34324 |
| direction · other_projected | 3 | 3 | 0.00907935 | 0/3 (0.00%) | 1/3 (33.33%) | 0/3 (0.00%) | 0/3 (0.00%) | 2/3 (66.67%) | 0/3 (0.00%) | -1.2855 | 5.67128 |
| direction · other_trained | 1 | 1 | 2.7537e-05 | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 1/1 (100.00%) | 1/1 (100.00%) | 0.000578626 | 1.48694e-08 |
| direction · prevalence_only | 50 | 488 | 2.90196e-05 | 0/488 (0.00%) | 2/488 (0.41%) | 0/488 (0.00%) | 0/488 (0.00%) | 486/488 (99.59%) | 433/488 (88.73%) | -0.00875784 | 0.0169777 |
| Binary direct · absent | 3276 | 27450 | 0.0103929 | 4/27450 (0.01%) | 260/27450 (0.95%) | 1/27450 (0.00%) | 1/27450 (0.00%) | 3891/27450 (14.17%) | 1735/27450 (6.32%) | 7.42555 | 0.356062 |
| Binary direct · early | 2323 | 18094 | 0.0199752 | 12/18094 (0.07%) | 237/18094 (1.31%) | 4/18094 (0.02%) | 4/18094 (0.02%) | 3551/18094 (19.63%) | 1285/18094 (7.10%) | 5.20678 | 0.250184 |
| Binary direct · late | 2299 | 18329 | 0.0135629 | 6/18329 (0.03%) | 275/18329 (1.50%) | 1/18329 (0.01%) | 1/18329 (0.01%) | 1887/18329 (10.30%) | 1092/18329 (5.96%) | 8.73147 | 0.478774 |
| Binary direct · present | 1155 | 8973 | 0.0361906 | 14/8973 (0.16%) | 252/8973 (2.81%) | 4/8973 (0.04%) | 4/8973 (0.04%) | 1547/8973 (17.24%) | 642/8973 (7.15%) | 5.61902 | 0.39322 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit f977b80332a6bd7fae5e4874999d861bc6cdd9bade4845444787035fbc0c1d37. Rank receipts 9a37762f281f3f1f354cf263bec532f437ada1f4802f147f197ff811475a381d. Diagnostic 2a0e80dc1cad28a1ff498a2d879f8aa2589dbeffb2e334ae4d256c85b5a97265. Program bd80782dde1a18796de2a135ef4cdddda64c3e81f3921f18013822e519867882.

## Pin the Qwen training replay at binding weight 0.025 · 2026-12-26T02:58:04Z

We bound Qwen CausalDDx (0.250, 0.025) to its registered step-600 adapter 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1. The independent read of its weights, training source, model version, state, editor and fixed intervention settings agreed. Input registration e2ae34234ff22f0a9f32a0a540d5ad579cb4c925a721175989ffcfae2a22a646.

## Verify matched settings and quantify training variation before binding · 2026-12-26T02:58:13Z

The process-control comparison holds the training settings and ordered inputs fixed. Sampled training trajectories can differ before any binding update. We compared post-update training records directly to document this source of variation. The checks were added after observing a difference in generated lengths. They use no clinical predictions or labels and make no model selection.

The 19,200 prompts per policy appeared in the same order throughout training. We verified the seed formula in the archived rollout code. During updates 1–150 for MedGemma and 1–200 for Qwen, both sides of each comparison had zero paired edits. We matched records by step, rank, ordered prompt and draw index. The first table identifies both the final and warmup adapters. Its token count and correct response count refer only to update 1.

| Policy (λ_proc, λ_cf) | Final adapter SHA-256 | Warmup end | Warmup adapter SHA-256 | Generated tokens | Correct / 256 |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 150 | 84fa08bb4027987bf9e2c953d2accd98f9de2daa10cc5f965134dfd1758e121b | 15168 | 221 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 150 | e49168f6a195f3792cc202cc75ba7043bf4361fd4113baf5147564581702a2b3 | 15170 | 221 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 200 | 09bda6371f6505a820b7f6a59b1f5dd03c5b8974ff40ea0aa8cf1df55052f8b7 | 14963 | 232 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 200 | f4aa74f1b70c5176f6442df1de167030f45d4ae0ec89620353a6a4bb75ed45cc | 15002 | 232 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 200 | def8fd02ee796e8eda9e8dcdedc2129e71d302c4eed98d635cb5bc81e75f3b14 | 14963 | 232 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 200 | 9efe2ca94c3d57da40c5e0663b05349adf6aa88fb5f8be4a093eb24b1e3d2bfb | 14979 | 230 |

Among the current-format policies on each backbone, 68 of the 70 logged configuration fields were identical. Only the run identifier and planned binding weight differed. The archived Qwen zero-dose ontology control uses the earlier support-only format. It shares 49 configuration fields with each active dose. Its remaining nine common fields encode the identifier, training mode, reader recipe identifier, editor settings, flip diagnostic, contrastive flag, binding dose and binding microbatch size. The later records have 12 additional fields. The underlying support-reader recipes agree on every entry except the mode and editor. The zero-dose run had no binding editor.

Each count gives agreement at corresponding training draw positions. Correctness is a binary indicator, so two incorrect predictions also agree on this measure. Signed observations compare the ordered concept and polarity lists, including empty lists. Full receipt includes the saved scores and training credits. The receipts do not contain prose, so equality cannot establish identical text. These descriptive percentages have no independent-sample interpretation and do not identify the cause of divergence.

| First policy (λ_proc, λ_cf) | Final adapter SHA-256 | Second policy (λ_proc, λ_cf) | Final adapter SHA-256 | Draws | Correctness | Gate | Signed observations | Full receipt |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 38400 | 37,931 (98.78%) | 37,889 (98.67%) | 36,419 (94.84%) | 33,783 (87.98%) |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 51200 | 50,680 (98.98%) | 50,902 (99.42%) | 48,310 (94.36%) | 44,897 (87.69%) |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 51200 | 50,618 (98.86%) | 50,866 (99.35%) | 48,342 (94.42%) | 44,564 (87.04%) |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 51200 | 50,684 (98.99%) | 50,918 (99.45%) | 48,332 (94.40%) | 44,881 (87.66%) |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 51200 | 50,712 (99.05%) | 50,900 (99.41%) | 48,742 (95.20%) | 44,872 (87.64%) |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 51200 | 50,724 (99.07%) | 50,916 (99.45%) | 48,845 (95.40%) | 45,412 (88.70%) |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 51200 | 50,722 (99.07%) | 50,890 (99.39%) | 48,954 (95.61%) | 45,524 (88.91%) |

Ordered stream 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Training-only audit 765bfb4a14dfe77ab0986576b67217c433bee3f281c4227086af4bdb861d457d. Source revision c73a831b6d413f2a89acc4e56c5876a43bec7bd2 on analysis/task030-matched-warmup. Two complete reads of the saved evidence agreed.

## Verify first answers for Qwen3.5-9B CausalDDx · 2026-12-26T03:23:00Z

Qwen3.5-9B with CausalDDx produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,094 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Adapter SHA-256 | Recipe | Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Derm7pt | raw | 395 | 268 | 26.58 | 12.22 | 18.09 | 16.83 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Derm7pt | structured | 395 | 0 | 76.20 | 58.90 | 58.20 | 64.36 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Derm7pt | structured-closed-retry | 395 | 0 | 76.20 | 58.90 | 58.20 | 64.36 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Derm7pt checklist | raw | 2765 | 0 | 81.95 | — | 51.74 | — | 91.92 | 59.53 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Derm7pt checklist | structured | 2765 | 0 | 81.84 | — | 49.11 | — | 92.93 | 57.74 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.84 | — | 49.11 | — | 92.93 | 57.74 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | SkinCon | raw | 31008 | 0 | 92.94 | — | 32.34 | — | 93.49 | 60.90 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | SkinCon | structured | 31008 | 0 | 93.49 | — | 33.89 | — | 94.17 | 62.44 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | SkinCon | structured-closed-retry | 31008 | 0 | 93.49 | — | 33.89 | — | 94.17 | 62.44 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | IU-Xray | raw | 607 | 0 | 98.19 | — | 61.09 | — | 99.46 | 88.66 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | IU-Xray | structured | 607 | 0 | 98.02 | — | 57.76 | — | 99.64 | 87.23 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | IU-Xray | structured-closed-retry | 607 | 0 | 98.02 | — | 57.76 | — | 99.64 | 87.23 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | MedThinkVQA | raw | 720 | 674 | 2.78 | — | — | — | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | MedThinkVQA | structured | 720 | 0 | 43.61 | — | — | — | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | MedThinkVQA | structured-closed-retry | 720 | 0 | 43.61 | — | — | — | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | DDI | raw | 656 | 39 | 56.40 | 60.67 | 56.35 | 69.59 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | DDI V–VI | raw | 207 | 25 | 51.21 | 52.24 | 50.89 | 54.17 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | DDI | structured | 656 | 0 | 62.04 | 64.11 | 59.21 | 68.42 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | DDI V–VI | structured | 207 | 0 | 58.45 | 56.23 | 52.91 | 52.08 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | DDI | structured-closed-retry | 656 | 0 | 62.04 | 64.11 | 59.21 | 68.42 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | DDI V–VI | structured-closed-retry | 207 | 0 | 58.45 | 56.23 | 52.91 | 52.08 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Fitzpatrick17k | raw | 3000 | 113 | 75.53 | 75.53 | 76.81 | 67.87 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Fitzpatrick17k | structured | 3000 | 0 | 78.07 | 78.07 | 77.95 | 70.87 | — | — |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 78.07 | 78.07 | 77.95 | 70.87 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1. Prediction set bbe5ba64e9432e85fb38d866f8deb2bdb5ea5015af9d684bfb7e169847f4d71e. Clinical replay 813aab3128d4691cce87eca9d4bc212bd04feb09a4af022e6d0699a502680448.

| Adapter SHA-256 | Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- | --- |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | edfdec0eb6a5f951e5ab254ae9a631f768132afb68d53604b7f99643936bd4b8 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 5b99bf6377f83a217fbaf6080eba32e667c71f0dddb784bcc1bb371e87bbe7ae | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 5f834508f0405709f8bc3159091d9b875a32122b5a85eb6134c94a77ae965cfa | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | ad54fa303b36df8176ba79e44f583e6f4f287f671f9e460ea79e9746a2f42fe7 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 74d2b730a0b400b26097a4c08a761b4e0c20511b5915de14c294fcda6267edbc | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 44dac461a71f271f3c0690d4797460bd085d55614671aca57ec30acd60b19ccf | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 99898df266f0a1af4347078e1402f04224bedbc622ce0401d42c873297f613a2 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for Qwen CausalDDx (0.250, 0.025) · 2026-12-26T03:23:54Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 bceacd21319fdb727eb32880d14cbdfdf10b8abf709a27ccd2022f1a70ddd3a3.

### Qwen CausalDDx (0.250, 0.025) minus Qwen3.5-9B Outcome-GRPO (0.000, 0.000)

Internal IDs `q9_ddx_anchor_p250_g025` and `q9_outcome_acl_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Acc | 395 | 395 | 76.20 | 74.94 | +1.27 [-0.51, +3.04] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | BAcc | 395 | 395 | 58.90 | 57.20 | +1.70 [-0.69, +4.31] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Macro F1 | 395 | 395 | 58.20 | 55.76 | +2.45 [+0.03, +4.90] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Sensitivity | 395 | 395 | 64.36 | 60.40 | +3.96 [+0.99, +7.92] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.74 | 61.98 | -4.23 [-6.64, -2.10] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Specificity | 2765 | 395 | 92.93 | 89.21 | +3.73 [+2.76, +4.70] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Positive F1 | 31008 | 644 | 62.44 | 62.85 | -0.41 [-0.92, +0.12] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Specificity | 31008 | 644 | 94.17 | 94.42 | -0.25 [-0.35, -0.14] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Positive F1 | 24548 | 644 | 65.21 | 65.59 | -0.38 [-0.89, +0.12] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Specificity | 24548 | 644 | 93.41 | 93.58 | -0.17 [-0.29, -0.05] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.88 | 28.28 | +2.60 [-0.32, +5.80] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Specificity | 6460 | 644 | 96.91 | 97.44 | -0.52 [-0.72, -0.33] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.33 | +0.28 [-0.83, +1.39] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Acc | 656 | 656 | 62.04 | 61.74 | +0.30 [-2.13, +2.90] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | BAcc | 656 | 656 | 64.11 | 64.85 | -0.74 [-3.68, +2.16] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Sensitivity | 656 | 656 | 68.42 | 71.35 | -2.92 [-8.09, +1.90] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Acc | 207 | 207 | 58.45 | 59.42 | -0.97 [-5.31, +3.86] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | BAcc | 207 | 207 | 56.23 | 59.04 | -2.81 [-8.75, +3.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 58.33 | -6.25 [-17.31, +4.26] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 77.67 | +0.40 [-0.50, +1.30] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 77.67 | +0.40 [-0.52, +1.30] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.87 | 70.20 | +0.67 [-0.74, +2.08] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Acc | 395 | 395 | 26.58 | 21.27 | +5.32 [+3.04, +7.85] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | BAcc | 395 | 395 | 12.22 | 9.56 | +2.66 [+1.49, +3.97] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Macro F1 | 395 | 395 | 18.09 | 14.98 | +3.10 [+1.56, +4.78] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Sensitivity | 395 | 395 | 16.83 | 9.90 | +6.93 [+2.97, +11.88] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Positive F1 | 2765 | 395 | 59.53 | 61.95 | -2.42 [-4.61, -0.33] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 88.00 | +3.92 [+2.96, +4.89] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Positive F1 | 31008 | 644 | 60.90 | 62.00 | -1.10 [-1.60, -0.60] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Specificity | 31008 | 644 | 93.49 | 94.04 | -0.55 [-0.65, -0.44] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Positive F1 | 24548 | 644 | 63.84 | 64.91 | -1.08 [-1.56, -0.59] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Specificity | 24548 | 644 | 92.74 | 93.25 | -0.50 [-0.62, -0.38] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.04 | 28.04 | +2.00 [-0.63, +4.83] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 96.90 | -0.72 [-0.94, -0.51] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.23 | +1.43 [-2.07, +5.34] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | MedThinkVQA | Acc | 720 | 720 | 2.78 | 5.28 | -2.50 [-3.75, -1.39] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Acc | 656 | 656 | 56.40 | 58.54 | -2.13 [-4.27, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | BAcc | 656 | 656 | 60.67 | 62.49 | -1.82 [-4.08, +0.39] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Sensitivity | 656 | 656 | 69.59 | 70.76 | -1.17 [-4.85, +2.37] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Acc | 207 | 207 | 51.21 | 54.59 | -3.38 [-8.21, +1.45] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | BAcc | 207 | 207 | 52.24 | 54.44 | -2.20 [-7.92, +3.51] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-10.26, +10.20] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Acc | 3000 | 3000 | 75.53 | 75.63 | -0.10 [-1.07, +0.87] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | BAcc | 3000 | 3000 | 75.53 | 75.63 | -0.10 [-1.06, +0.85] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.87 | 67.20 | +0.67 [-0.86, +2.21] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Acc | 395 | 395 | 76.20 | 74.94 | +1.27 [-0.51, +3.04] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | BAcc | 395 | 395 | 58.90 | 57.20 | +1.70 [-0.69, +4.31] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Macro F1 | 395 | 395 | 58.20 | 55.59 | +2.61 [+0.18, +5.03] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt | Sensitivity | 395 | 395 | 64.36 | 60.40 | +3.96 [+0.99, +7.92] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.74 | 61.98 | -4.23 [-6.64, -2.10] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Derm7pt_findings | Specificity | 2765 | 395 | 92.93 | 89.21 | +3.73 [+2.76, +4.70] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Positive F1 | 31008 | 644 | 62.44 | 62.85 | -0.41 [-0.92, +0.12] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon | Specificity | 31008 | 644 | 94.17 | 94.42 | -0.25 [-0.35, -0.14] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Positive F1 | 24548 | 644 | 65.21 | 65.59 | -0.38 [-0.89, +0.12] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_seen | Specificity | 24548 | 644 | 93.41 | 93.58 | -0.17 [-0.29, -0.05] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.88 | 28.28 | +2.60 [-0.32, +5.80] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | SkinCon_unseen | Specificity | 6460 | 644 | 96.91 | 97.44 | -0.52 [-0.72, -0.33] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.33 | +0.28 [-0.83, +1.39] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Acc | 656 | 656 | 62.04 | 61.74 | +0.30 [-2.13, +2.90] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | BAcc | 656 | 656 | 64.11 | 64.85 | -0.74 [-3.68, +2.16] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI | Sensitivity | 656 | 656 | 68.42 | 71.35 | -2.92 [-8.09, +1.90] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Acc | 207 | 207 | 58.45 | 59.42 | -0.97 [-5.31, +3.86] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | BAcc | 207 | 207 | 56.23 | 59.04 | -2.81 [-8.75, +3.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 58.33 | -6.25 [-17.31, +4.26] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 77.67 | +0.40 [-0.50, +1.30] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 77.67 | +0.40 [-0.52, +1.30] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.87 | 70.20 | +0.67 [-0.74, +2.08] |

### Qwen CausalDDx (0.250, 0.025) minus Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25)

Internal IDs `q9_ddx_anchor_p250_g025` and `q9_sonly_ont_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Acc | 395 | 395 | 76.20 | 75.95 | +0.25 [-2.03, +2.53] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | BAcc | 395 | 395 | 58.90 | 61.58 | -2.68 [-5.50, +0.02] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Macro F1 | 395 | 395 | 58.20 | 58.61 | -0.41 [-3.07, +2.07] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Sensitivity | 395 | 395 | 64.36 | 67.33 | -2.97 [-6.93, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.74 | 58.00 | -0.26 [-1.82, +1.30] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Specificity | 2765 | 395 | 92.93 | 93.90 | -0.97 [-1.63, -0.34] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Positive F1 | 31008 | 644 | 62.44 | 64.52 | -2.09 [-2.76, -1.41] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Specificity | 31008 | 644 | 94.17 | 95.30 | -1.13 [-1.25, -1.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Positive F1 | 24548 | 644 | 65.21 | 67.13 | -1.92 [-2.55, -1.29] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Specificity | 24548 | 644 | 93.41 | 94.50 | -1.09 [-1.23, -0.96] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.88 | 28.57 | +2.30 [-1.73, +6.61] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Specificity | 6460 | 644 | 96.91 | 98.17 | -1.26 [-1.54, -0.98] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.19 | +0.42 [-0.42, +1.39] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Acc | 656 | 656 | 62.04 | 58.99 | +3.05 [+0.91, +5.18] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | BAcc | 656 | 656 | 64.11 | 64.13 | -0.02 [-2.55, +2.42] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Sensitivity | 656 | 656 | 68.42 | 74.85 | -6.43 [-10.90, -2.29] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Acc | 207 | 207 | 58.45 | 57.97 | +0.48 [-3.38, +4.35] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | BAcc | 207 | 207 | 56.23 | 61.01 | -4.78 [-10.41, +0.31] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 66.67 | -14.58 [-25.49, -5.26] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 78.87 | -0.80 [-1.53, -0.07] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 78.87 | -0.80 [-1.53, -0.07] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.87 | 74.53 | -3.67 [-4.84, -2.54] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Acc | 395 | 395 | 26.58 | 29.11 | -2.53 [-5.32, +0.25] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | BAcc | 395 | 395 | 12.22 | 15.02 | -2.80 [-4.89, -0.94] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Macro F1 | 395 | 395 | 18.09 | 22.31 | -4.23 [-7.13, -1.67] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Sensitivity | 395 | 395 | 16.83 | 26.73 | -9.90 [-15.84, -4.95] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 59.53 | 57.67 | +1.86 [+0.20, +3.63] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 92.98 | -1.06 [-1.71, -0.43] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Positive F1 | 31008 | 644 | 60.90 | 64.15 | -3.25 [-3.92, -2.57] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Specificity | 31008 | 644 | 93.49 | 94.99 | -1.50 [-1.65, -1.36] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Positive F1 | 24548 | 644 | 63.84 | 66.81 | -2.97 [-3.62, -2.33] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Specificity | 24548 | 644 | 92.74 | 94.23 | -1.48 [-1.65, -1.32] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.04 | 30.27 | -0.23 [-3.78, +3.47] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 97.76 | -1.57 [-1.91, -1.26] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Positive F1 | 607 | 338 | 88.66 | 86.02 | +2.64 [-1.48, +7.39] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | MedThinkVQA | Acc | 720 | 720 | 2.78 | 3.47 | -0.69 [-1.53, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Acc | 656 | 656 | 56.40 | 52.90 | +3.51 [+1.68, +5.49] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | BAcc | 656 | 656 | 60.67 | 58.30 | +2.37 [+0.07, +4.63] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Sensitivity | 656 | 656 | 69.59 | 69.59 | +0.00 [-4.07, +3.91] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Acc | 207 | 207 | 51.21 | 46.86 | +4.35 [+0.48, +8.70] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | BAcc | 207 | 207 | 52.24 | 49.41 | +2.83 [-3.27, +9.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-11.63, +11.63] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Acc | 3000 | 3000 | 75.53 | 74.07 | +1.47 [+0.63, +2.27] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 75.53 | 74.07 | +1.47 [+0.65, +2.27] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.87 | 68.13 | -0.27 [-1.53, +0.98] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Acc | 395 | 395 | 76.20 | 75.95 | +0.25 [-2.03, +2.53] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | BAcc | 395 | 395 | 58.90 | 61.58 | -2.68 [-5.50, +0.02] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Macro F1 | 395 | 395 | 58.20 | 58.61 | -0.41 [-3.07, +2.07] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt | Sensitivity | 395 | 395 | 64.36 | 67.33 | -2.97 [-6.93, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.74 | 58.00 | -0.26 [-1.82, +1.30] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Derm7pt_findings | Specificity | 2765 | 395 | 92.93 | 93.90 | -0.97 [-1.63, -0.34] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Positive F1 | 31008 | 644 | 62.44 | 64.52 | -2.09 [-2.76, -1.41] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon | Specificity | 31008 | 644 | 94.17 | 95.30 | -1.13 [-1.25, -1.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Positive F1 | 24548 | 644 | 65.21 | 67.13 | -1.92 [-2.55, -1.29] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_seen | Specificity | 24548 | 644 | 93.41 | 94.50 | -1.09 [-1.23, -0.96] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.88 | 28.57 | +2.30 [-1.73, +6.61] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | SkinCon_unseen | Specificity | 6460 | 644 | 96.91 | 98.17 | -1.26 [-1.54, -0.98] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.19 | +0.42 [-0.42, +1.39] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Acc | 656 | 656 | 62.04 | 58.99 | +3.05 [+0.91, +5.18] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | BAcc | 656 | 656 | 64.11 | 64.13 | -0.02 [-2.55, +2.42] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI | Sensitivity | 656 | 656 | 68.42 | 74.85 | -6.43 [-10.90, -2.29] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Acc | 207 | 207 | 58.45 | 57.97 | +0.48 [-3.38, +4.35] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | BAcc | 207 | 207 | 56.23 | 61.01 | -4.78 [-10.41, +0.31] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 66.67 | -14.58 [-25.49, -5.26] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 78.87 | -0.80 [-1.53, -0.07] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 78.87 | -0.80 [-1.53, -0.07] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.87 | 74.53 | -3.67 [-4.84, -2.54] |

### Qwen CausalDDx (0.250, 0.025) minus Qwen CausalDDx (0.250, 0.045)

Internal IDs `q9_ddx_anchor_p250_g025` and `q9_ddx_anchor_p250_g045`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7.

#### structured

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Acc | 395 | 395 | 76.20 | 75.44 | +0.76 [-1.01, +2.53] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | BAcc | 395 | 395 | 58.90 | 55.70 | +3.20 [-2.26, +8.84] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Macro F1 | 395 | 395 | 58.20 | 57.94 | +0.26 [-5.52, +5.97] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Sensitivity | 395 | 395 | 64.36 | 62.38 | +1.98 [-1.98, +5.94] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.74 | 59.97 | -2.22 [-3.89, -0.70] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Specificity | 2765 | 395 | 92.93 | 91.00 | +1.94 [+1.35, +2.58] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Positive F1 | 31008 | 644 | 62.44 | 62.33 | +0.10 [-0.25, +0.44] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Specificity | 31008 | 644 | 94.17 | 94.02 | +0.14 [+0.08, +0.22] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Positive F1 | 24548 | 644 | 65.21 | 65.13 | +0.08 [-0.29, +0.43] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Specificity | 24548 | 644 | 93.41 | 93.26 | +0.15 [+0.07, +0.23] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.88 | 31.01 | -0.14 [-1.49, +0.94] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Specificity | 6460 | 644 | 96.91 | 96.77 | +0.14 [+0.02, +0.27] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Positive F1 | 607 | 338 | 87.23 | 88.42 | -1.19 [-4.23, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.61 | +0.00 [-0.83, +0.83] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Acc | 656 | 656 | 62.04 | 64.18 | -2.13 [-3.81, -0.61] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | BAcc | 656 | 656 | 64.11 | 65.17 | -1.06 [-2.75, +0.63] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Sensitivity | 656 | 656 | 68.42 | 67.25 | +1.17 [-1.71, +4.02] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Acc | 207 | 207 | 58.45 | 63.29 | -4.83 [-7.73, -1.93] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | BAcc | 207 | 207 | 56.23 | 60.83 | -4.60 [-8.19, -1.66] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 56.25 | -4.17 [-10.64, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 77.50 | +0.57 [-0.03, +1.17] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 77.50 | +0.57 [-0.05, +1.17] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.87 | 68.93 | +1.93 [+0.98, +2.89] |

#### raw

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Acc | 395 | 395 | 26.58 | 45.57 | -18.99 [-22.78, -15.19] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | BAcc | 395 | 395 | 12.22 | 20.74 | -8.52 [-10.82, -6.39] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Macro F1 | 395 | 395 | 18.09 | 26.32 | -8.23 [-11.38, -5.33] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Sensitivity | 395 | 395 | 16.83 | 24.75 | -7.92 [-14.85, -1.98] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Positive F1 | 2765 | 395 | 59.53 | 62.08 | -2.55 [-4.45, -0.87] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Specificity | 2765 | 395 | 91.92 | 89.21 | +2.71 [+1.97, +3.54] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Positive F1 | 31008 | 644 | 60.90 | 60.72 | +0.19 [-0.14, +0.52] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Specificity | 31008 | 644 | 93.49 | 93.36 | +0.13 [+0.05, +0.21] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Positive F1 | 24548 | 644 | 63.84 | 63.86 | -0.02 [-0.35, +0.31] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Specificity | 24548 | 644 | 92.74 | 92.65 | +0.10 [+0.00, +0.19] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.04 | 28.40 | +1.64 [-0.07, +3.43] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Specificity | 6460 | 644 | 96.18 | 95.93 | +0.25 [+0.13, +0.40] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Positive F1 | 607 | 338 | 88.66 | 88.66 | +0.00 [+0.00, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | MedThinkVQA | Acc | 720 | 720 | 2.78 | 4.03 | -1.25 [-2.08, -0.56] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Acc | 656 | 656 | 56.40 | 59.45 | -3.05 [-4.73, -1.37] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | BAcc | 656 | 656 | 60.67 | 62.17 | -1.49 [-2.89, -0.03] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Sensitivity | 656 | 656 | 69.59 | 67.84 | +1.75 [+0.00, +3.93] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Acc | 207 | 207 | 51.21 | 56.52 | -5.31 [-8.70, -2.42] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | BAcc | 207 | 207 | 52.24 | 54.97 | -2.73 [-5.41, +0.35] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 52.08 | +2.08 [+0.00, +6.98] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Acc | 3000 | 3000 | 75.53 | 76.40 | -0.87 [-1.53, -0.20] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | BAcc | 3000 | 3000 | 75.53 | 76.40 | -0.87 [-1.55, -0.21] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.87 | 67.80 | +0.07 [-0.98, +1.10] |

#### structured-closed-retry

| Left adapter SHA-256 | Right adapter SHA-256 | Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Acc | 395 | 395 | 76.20 | 75.44 | +0.76 [-1.01, +2.53] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | BAcc | 395 | 395 | 58.90 | 55.70 | +3.20 [-2.26, +8.84] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Macro F1 | 395 | 395 | 58.20 | 57.94 | +0.26 [-5.52, +5.97] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt | Sensitivity | 395 | 395 | 64.36 | 62.38 | +1.98 [-1.98, +5.94] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Positive F1 | 2765 | 395 | 57.74 | 59.97 | -2.22 [-3.89, -0.70] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Derm7pt_findings | Specificity | 2765 | 395 | 92.93 | 91.00 | +1.94 [+1.35, +2.58] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Positive F1 | 31008 | 644 | 62.44 | 62.33 | +0.10 [-0.25, +0.44] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon | Specificity | 31008 | 644 | 94.17 | 94.02 | +0.14 [+0.08, +0.22] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Positive F1 | 24548 | 644 | 65.21 | 65.13 | +0.08 [-0.29, +0.43] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_seen | Specificity | 24548 | 644 | 93.41 | 93.26 | +0.15 [+0.07, +0.23] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Positive F1 | 6460 | 644 | 30.88 | 31.01 | -0.14 [-1.49, +0.94] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | SkinCon_unseen | Specificity | 6460 | 644 | 96.91 | 96.77 | +0.14 [+0.02, +0.27] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Positive F1 | 607 | 338 | 87.23 | 88.42 | -1.19 [-4.23, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.61 | +0.00 [-0.83, +0.83] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Acc | 656 | 656 | 62.04 | 64.18 | -2.13 [-3.81, -0.61] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | BAcc | 656 | 656 | 64.11 | 65.17 | -1.06 [-2.75, +0.63] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI | Sensitivity | 656 | 656 | 68.42 | 67.25 | +1.17 [-1.71, +4.02] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Acc | 207 | 207 | 58.45 | 63.29 | -4.83 [-7.73, -1.93] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | BAcc | 207 | 207 | 56.23 | 60.83 | -4.60 [-8.19, -1.66] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 56.25 | -4.17 [-10.64, +0.00] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Acc | 3000 | 3000 | 78.07 | 77.50 | +0.57 [-0.03, +1.17] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | BAcc | 3000 | 3000 | 78.07 | 77.50 | +0.57 [-0.05, +1.17] |
| 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.87 | 68.93 | +1.93 [+0.98, +2.89] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-26T03:24:37Z

Compare the matched process policy and the two fixed Qwen doses with Outcome-GRPO, CausalDDx-GRPO-only and the corresponding TASK-027 CausalDDx policy within each backbone. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. The three reference measurements per backbone retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection.

| Left | Right | Left adapter SHA-256 | Right adapter SHA-256 |
| --- | --- | --- | --- |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | MedGemma-4B Outcome-GRPO (0.000, 0.000) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | MedGemma CausalDDx (0.125, 0.025) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde |
| Qwen CausalDDx (0.250, 0.015) | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen CausalDDx (0.250, 0.015) | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |
| Qwen CausalDDx (0.250, 0.015) | Qwen CausalDDx (0.250, 0.045) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |
| Qwen CausalDDx (0.250, 0.025) | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen CausalDDx (0.250, 0.025) | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |
| Qwen CausalDDx (0.250, 0.025) | Qwen CausalDDx (0.250, 0.045) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives nine self cells and eighteen transfers. The 27 cells have 10,665 total slots in 216 shards. Require matching input digests across the decoders. Reuse 48 reference self-cell shards from TASK-027. The three new self cells and eighteen transfers supply 168 new shards.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are placebo minus cited gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against all three references using the same 395 first responses per policy.

Release dfdaacdd19b53fc59d9dced512bc31db5565a539. ACL tests 2,216. Protocol 1ffd4fd95935d9b67023affc8b0b3a9e5c0534a252e0015c74dfffa00743fb42. Inference 5b96f62d52ca5513f0d637676d473c7f2903168b2d9c40e7baea4a33b8af47a2. Readout ba0c589802b0b668d7159f871035fa551d0af3b7acfe52dce8e247bd0cffa036. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Seal both Qwen training replay arms · 2026-12-26T03:25:10Z

All 12 guarded jobs returned complete records for the fixed 176 draws per new arm. The same 144 absent and 32 present assignments occur in each. We checked all draw identifiers, token lengths, source signatures and model bindings before computing contrasts. Receipt 23948a16042c934ebfaee3c8269ea3e729ae4d2662bb7379fef3f19a5c3f1b28.

## Bind nine policies to the first structured diagnosis responses · 2026-12-26T03:25:48Z

All policies share identical questions within each family. The frozen extraction covers 3,555 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | eaab8a983fa21ac4eb7aafbf8ab7b4914788cc24f91bb1ce9a55f111ba975a05 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_grpo_only_p125_u100 | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | a1b4ebd7b5d4a7b493b2e74b9f1715837c23c13f32b686455c5d5e6e4d9a2ae7 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_ddx_anchor_p250_g015 | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 5829e7f56ebf25d5b45828d4632f139c8bcedfb6cf69e9c25fa1673140449e64 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_ddx_anchor_p250_g025 | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | edfdec0eb6a5f951e5ab254ae9a631f768132afb68d53604b7f99643936bd4b8 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_ddx_anchor_p250_g045 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0b8df9e1836637c26f15326ec9287aaa57a0a83fe610e87ffa8fbb51ce5260d6 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | 5abb5733b7e1f64c7a86b2ac7ed19ff13f1fb0e64f11045ec19342c806fd0b75 |
| design.json | f18b912d4da3b99378129e1c5e0364c4d4e9b60b8a4a50e31c304905fd33df03 |

## Verify training utilization for 3 matched runs · 2026-12-26T03:26:31Z

We isolated 3 training windows on seven devices. Logged wall-clock throughput ranged from 15.45 to 16.23 sampled responses per second across these runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows.

The windows run from the first completed update to the indicated checkpoint. Times are from the UTC training log with one-second resolution. They include checkpoint overhead between updates. Mean step time and the wait fraction use the finer monotonic step timers. The post-update interval includes CPU handling and distributed synchronization and cannot isolate queue latency by itself. Generation and policy computations overlap. The number of sampled responses per second divides the number of updates in each window times 256 by wall-clock seconds.

| Run | Updates | Mean step s | Mean post-update ms | P95 ms | Max ms | Post-update share | Responses/s | Min rollout free GiB | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_grpo_only_p125_u100 | 599 | 15.724 | 9434.46 | 10612.07 | 27230.89 | 60.0015% | 16.227 | 8.61 | 32.65 |
| q9_ddx_anchor_p250_g015 | 599 | 16.497 | 3776.16 | 11234.83 | 12593.69 | 22.8894% | 15.497 | 3.37 | 42.59 |
| q9_ddx_anchor_p250_g025 | 599 | 16.542 | 3787.82 | 11183.88 | 12831.96 | 22.8988% | 15.455 | 3.37 | 42.59 |

| Run | First completion | End | Wall s | Least observed s per card | Gaps over 30 s across cards | Mean GPU % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_grpo_only_p125_u100 | 2026-12-25T17:44:24.000Z | 2026-12-25T20:21:54.000Z | 9450.0 | 9448.98 | 0 | 63.25 |
| q9_ddx_anchor_p250_g015 | 2026-12-25T20:53:59.000Z | 2026-12-25T23:38:54.000Z | 9895.0 | 9893.63 | 0 | 75.71 |
| q9_ddx_anchor_p250_g025 | 2026-12-26T00:10:22.000Z | 2026-12-26T02:55:44.000Z | 9922.0 | 9920.84 | 0 | 75.52 |

Utilization and memory means are time weighted. A second 10-second sampler fills only intervals above three seconds in the one-second series. Intervals still longer than thirty seconds are excluded. The independent 10-second mean is also shown. GPU 2 serves two logical queues sequentially with a single resident engine. These observations describe this seven-device execution. They cannot establish identical throughput or numerical trajectories on eight devices.

| Run | GPU | Assignment | GPU % | 10 s series % | Memory % | Peak memory % | Largest gap s | Extra samples |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_grpo_only_p125_u100 | 0 | Rollout 0 | 35.827 | 34.124 | 80.784 | 80.7957 | 14.075 | 1 |
| mg4_grpo_only_p125_u100 | 1 | Rollout 1 | 37.278 | 35.646 | 80.771 | 80.7957 | 20.433 | 0 |
| mg4_grpo_only_p125_u100 | 2 | Rollout 2 and 3 | 74.834 | 74.304 | 80.657 | 80.6573 | 20.434 | 0 |
| mg4_grpo_only_p125_u100 | 3 | Policy 0 | 85.933 | 87.059 | 71.246 | 72.6984 | 20.434 | 0 |
| mg4_grpo_only_p125_u100 | 4 | Policy 1 | 85.93 | 86.295 | 71.111 | 71.9048 | 20.434 | 0 |
| mg4_grpo_only_p125_u100 | 5 | Policy 2 | 48.912 | 50.223 | 71.075 | 71.9862 | 20.435 | 0 |
| mg4_grpo_only_p125_u100 | 6 | Policy 3 | 74.069 | 74.665 | 71.585 | 71.9862 | 20.435 | 0 |
| q9_ddx_anchor_p250_g015 | 0 | Rollout 0 | 43.723 | 44.031 | 91.704 | 91.7074 | 1.314 | 0 |
| q9_ddx_anchor_p250_g015 | 1 | Rollout 1 | 44.826 | 46.024 | 91.658 | 91.6585 | 1.3 | 0 |
| q9_ddx_anchor_p250_g015 | 2 | Rollout 2 and 3 | 90.654 | 90.792 | 91.609 | 91.6138 | 1.3 | 0 |
| q9_ddx_anchor_p250_g015 | 3 | Policy 0 | 92.134 | 92.382 | 92.438 | 92.5315 | 1.203 | 0 |
| q9_ddx_anchor_p250_g015 | 4 | Policy 1 | 92.511 | 92.249 | 91.971 | 92.4705 | 1.203 | 0 |
| q9_ddx_anchor_p250_g015 | 5 | Policy 2 | 79.78 | 79.505 | 91.759 | 91.86 | 1.287 | 0 |
| q9_ddx_anchor_p250_g015 | 6 | Policy 3 | 86.345 | 86.817 | 91.751 | 91.8193 | 1.288 | 0 |
| q9_ddx_anchor_p250_g025 | 0 | Rollout 0 | 43.768 | 43.273 | 91.704 | 91.7074 | 1.344 | 0 |
| q9_ddx_anchor_p250_g025 | 1 | Rollout 1 | 44.956 | 44.548 | 91.658 | 91.6748 | 1.301 | 0 |
| q9_ddx_anchor_p250_g025 | 2 | Rollout 2 and 3 | 90.315 | 89.819 | 91.65 | 91.6545 | 1.3 | 0 |
| q9_ddx_anchor_p250_g025 | 3 | Policy 0 | 91.631 | 91.598 | 92.45 | 92.5315 | 1.204 | 0 |
| q9_ddx_anchor_p250_g025 | 4 | Policy 1 | 92.263 | 92.535 | 91.972 | 92.4705 | 1.2 | 0 |
| q9_ddx_anchor_p250_g025 | 5 | Policy 2 | 78.309 | 78.69 | 91.758 | 91.86 | 1.277 | 0 |
| q9_ddx_anchor_p250_g025 | 6 | Policy 3 | 87.369 | 87.891 | 91.75 | 91.8193 | 1.278 | 0 |

Summary 5e3726d109030286761cf991cc76e7659962f28b15569c03c59283ad52a1b24f. Source-window digests for the one-second and ten-second logs are 0dd3b33970b29cb07a3316c19a2cd36b13c819fb33065eec4a36738ea5e7e672 and bd17aae7dec591ac55b87115cd36d84814b36b205a78793afa3ea596485fd365. A second guarded computation independently reread both streams and matched the summary byte for byte.

## Audit seven GPU timelines through clinical inference · 2026-12-26T03:26:39Z

Across seven GPUs from 2026-12-25T17:40:32.000Z through the end of clinical inference at 2026-12-26T03:22:31.262Z, the wall-time weighted utilization was 66.72%. The three completed training windows averaged 70.31%. The overall figure includes keepalive periods and time outside the identified jobs.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 8.3133 | 70.312 | 100.000 | 23.844 | 40.9165 |
| Clinical | 1.2978 | 47.497 | 100.000 | 43.494 | 4.3149 |
| Keepalive | 0.0220 | 44.953 | 100.000 | 29.129 | 0.0691 |
| Other | 0.0667 | 0.585 | 100.000 | 98.983 | 0.0027 |
| All | 9.6998 | 66.722 | 100.000 | 27.002 | 45.3031 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 0 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 f403cca46d554980a11b73db51ca523075617b764f416f5105db55dd685c68e3. Raw one-second input 8a9a4742558f1fc5ec2a994a9aec77c19cf36cde41de799d4348ddd728b754e4. Raw ten-second input e7799ebda06ef58b3da9577f76cb543d965143a16237d544198b3ba266083782. Keepalive log 4cc7f7b1c280d467332379c274b1b57d56e96593b4c30dc18b4b733bf3c385f7.

## Verify the matched MedGemma factorial and all six Qwen dose contrasts · 2026-12-26T03:26:47Z

The MedGemma comparison matches both process-enabled arms at λ_proc 0.125 and unmapped floor 1.0. The difference of differences is (CausalDDx − CausalDDx-CFBind-only) − (matched CausalDDx-GRPO-only − Outcome-GRPO). The process factor includes the clinical shaping, repetition and gate settings. The Qwen curves hold λ_proc at 0.25 and the unmapped floor at 0.25. Each three-digit dose denotes thousandths. Every contrast subtracts the second policy from the first.

Within each endpoint, the four policies use the same 10,000 paired cluster draws at seed 2027. Each draw digest matched the earlier factorial analysis. Structured first answers include invalid predictions as errors. Confidence intervals are marginal percentile intervals conditional on these fitted policies. Training variability and multiplicity are outside their scope. No threshold, dose or checkpoint was selected from the estimates.

### MedGemma-4B

| Endpoint | Policy (λ_proc, λ_cf) | Adapter SHA-256 | % and 95% CI |
| --- | --- | --- | ---: |
| DDI BAcc | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 61.97 [57.68, 66.19] |
| DDI BAcc | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 64.71 [60.49, 68.87] |
| DDI BAcc | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 62.50 [58.26, 66.70] |
| DDI BAcc | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 64.57 [60.28, 68.75] |
| DDI Mal. Sens. | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 53.22 [45.62, 60.67] |
| DDI Mal. Sens. | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 61.99 [54.49, 69.15] |
| DDI Mal. Sens. | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 49.12 [41.51, 56.60] |
| DDI Mal. Sens. | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 59.65 [52.05, 67.03] |
| DDI V–VI BAcc | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 54.91 [47.28, 62.72] |
| DDI V–VI BAcc | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 58.45 [50.44, 66.49] |
| DDI V–VI BAcc | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 57.74 [50.21, 65.37] |
| DDI V–VI BAcc | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 58.04 [50.08, 65.96] |
| DDI V–VI Mal. Sens. | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 37.50 [23.91, 51.52] |
| DDI V–VI Mal. Sens. | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 45.83 [31.25, 60.42] |
| DDI V–VI Mal. Sens. | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 37.50 [23.91, 51.52] |
| DDI V–VI Mal. Sens. | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 43.75 [29.63, 58.00] |
| Derm7pt BAcc | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 55.62 [48.20, 63.03] |
| Derm7pt BAcc | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 51.64 [44.83, 58.46] |
| Derm7pt BAcc | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 52.60 [45.37, 60.09] |
| Derm7pt BAcc | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 55.87 [48.78, 63.04] |
| Derm7pt Melanoma Recall | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 52.48 [42.57, 62.38] |
| Derm7pt Melanoma Recall | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 57.43 [47.52, 67.33] |
| Derm7pt Melanoma Recall | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 55.45 [45.54, 65.35] |
| Derm7pt Melanoma Recall | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 57.43 [47.52, 67.33] |
| Checklist Neg. Spec. | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 91.19 [89.50, 92.71] |
| Checklist Neg. Spec. | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 90.66 [88.85, 92.32] |
| Checklist Neg. Spec. | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 95.74 [94.63, 96.74] |
| Checklist Neg. Spec. | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 94.53 [93.09, 95.83] |
| Checklist Pos. F1 | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 54.26 [49.73, 58.49] |
| Checklist Pos. F1 | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 54.84 [50.23, 59.09] |
| Checklist Pos. F1 | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 45.08 [39.75, 50.09] |
| Checklist Pos. F1 | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 48.65 [43.08, 53.78] |
| Fitzpatrick17k BAcc | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 76.77 [75.28, 78.21] |
| Fitzpatrick17k BAcc | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 76.30 [74.78, 77.79] |
| Fitzpatrick17k BAcc | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 75.47 [74.00, 76.90] |
| Fitzpatrick17k BAcc | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 76.10 [74.57, 77.56] |
| Fitzpatrick17k Mal. Sens. | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 66.47 [64.05, 68.85] |
| Fitzpatrick17k Mal. Sens. | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 68.07 [65.70, 70.46] |
| Fitzpatrick17k Mal. Sens. | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 61.47 [59.01, 63.90] |
| Fitzpatrick17k Mal. Sens. | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 66.80 [64.39, 69.19] |
| IU-Xray Neg. Spec. | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 99.10 [98.24, 99.82] |
| IU-Xray Neg. Spec. | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 99.46 [98.75, 100.00] |
| IU-Xray Neg. Spec. | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 99.28 [98.53, 99.82] |
| IU-Xray Neg. Spec. | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 99.64 [99.08, 100.00] |
| IU-Xray Pos. F1 | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 83.33 [73.56, 91.09] |
| IU-Xray Pos. F1 | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 83.87 [74.23, 91.59] |
| IU-Xray Pos. F1 | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 84.21 [74.72, 91.85] |
| IU-Xray Pos. F1 | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 84.78 [75.32, 92.31] |
| MedThinkVQA Acc | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 44.31 [40.69, 48.06] |
| MedThinkVQA Acc | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 43.47 [39.86, 47.09] |
| MedThinkVQA Acc | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 43.89 [40.28, 47.64] |
| MedThinkVQA Acc | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 43.89 [40.28, 47.64] |
| SkinCon all Neg. Spec. | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 93.55 [93.26, 93.85] |
| SkinCon all Neg. Spec. | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 92.24 [91.90, 92.58] |
| SkinCon all Neg. Spec. | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 93.15 [92.83, 93.47] |
| SkinCon all Neg. Spec. | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 92.30 [91.95, 92.65] |
| SkinCon all Pos. F1 | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 59.97 [58.67, 61.32] |
| SkinCon all Pos. F1 | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 55.55 [54.30, 56.84] |
| SkinCon all Pos. F1 | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 58.57 [57.25, 59.92] |
| SkinCon all Pos. F1 | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 55.87 [54.57, 57.18] |
| SkinCon seen Neg. Spec. | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 92.70 [92.38, 93.01] |
| SkinCon seen Neg. Spec. | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 92.97 [92.65, 93.28] |
| SkinCon seen Neg. Spec. | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 92.56 [92.23, 92.89] |
| SkinCon seen Neg. Spec. | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 92.85 [92.53, 93.18] |
| SkinCon seen Pos. F1 | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 62.92 [61.62, 64.27] |
| SkinCon seen Pos. F1 | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 62.90 [61.57, 64.25] |
| SkinCon seen Pos. F1 | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 62.38 [61.06, 63.73] |
| SkinCon seen Pos. F1 | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 62.84 [61.50, 64.21] |
| SkinCon unseen Neg. Spec. | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 96.64 [96.02, 97.24] |
| SkinCon unseen Neg. Spec. | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 89.61 [88.63, 90.61] |
| SkinCon unseen Neg. Spec. | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 95.29 [94.60, 95.98] |
| SkinCon unseen Neg. Spec. | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 90.31 [89.37, 91.26] |
| SkinCon unseen Pos. F1 | MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 25.85 [20.30, 31.39] |
| SkinCon unseen Pos. F1 | MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 14.17 [10.73, 17.75] |
| SkinCon unseen Pos. F1 | MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 21.33 [16.47, 26.20] |
| SkinCon unseen Pos. F1 | MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 14.03 [10.59, 17.54] |

| Endpoint | Contrast | Signed adapters in cell order (SHA-256) | Change in pp and 95% CI |
| --- | --- | --- | ---: |
| DDI BAcc | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +2.74 [-0.59, +6.07] |
| DDI BAcc | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +0.53 [-1.65, +2.54] |
| DDI BAcc | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +2.60 [-0.72, +6.03] |
| DDI BAcc | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -2.21 [-5.55, +1.08] |
| DDI BAcc | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.14 [-2.62, +2.33] |
| DDI BAcc | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +2.07 [-1.14, +5.38] |
| DDI BAcc | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.67 [-3.78, +2.35] |
| DDI Mal. Sens. | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +8.77 [+2.96, +14.62] |
| DDI Mal. Sens. | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -4.09 [-7.69, -1.10] |
| DDI Mal. Sens. | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +6.43 [+0.57, +12.29] |
| DDI Mal. Sens. | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -12.87 [-18.67, -7.10] |
| DDI Mal. Sens. | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -2.34 [-6.75, +1.85] |
| DDI Mal. Sens. | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +10.53 [+5.00, +16.17] |
| DDI Mal. Sens. | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +1.75 [-3.59, +6.95] |
| DDI V–VI BAcc | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +3.54 [-2.56, +9.83] |
| DDI V–VI BAcc | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +2.83 [+0.94, +4.88] |
| DDI V–VI BAcc | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.12 [-3.62, +9.82] |
| DDI V–VI BAcc | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.71 [-7.04, +5.46] |
| DDI V–VI BAcc | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.41 [-4.75, +3.64] |
| DDI V–VI BAcc | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.29 [-6.43, +6.99] |
| DDI V–VI BAcc | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -3.24 [-7.84, +1.09] |
| DDI V–VI Mal. Sens. | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +8.33 [-2.57, +20.00] |
| DDI V–VI Mal. Sens. | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +0.00 [+0.00, +0.00] |
| DDI V–VI Mal. Sens. | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +6.25 [-6.00, +18.37] |
| DDI V–VI Mal. Sens. | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -8.33 [-20.00, +2.57] |
| DDI V–VI Mal. Sens. | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -2.08 [-9.52, +4.55] |
| DDI V–VI Mal. Sens. | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +6.25 [-6.00, +18.37] |
| DDI V–VI Mal. Sens. | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -2.08 [-9.52, +4.55] |
| Derm7pt BAcc | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -3.99 [-10.60, +2.25] |
| Derm7pt BAcc | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -3.03 [-8.69, +2.45] |
| Derm7pt BAcc | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.25 [-6.15, +6.34] |
| Derm7pt BAcc | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +0.96 [-5.12, +7.22] |
| Derm7pt BAcc | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +4.23 [-0.08, +8.73] |
| Derm7pt BAcc | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.27 [-2.66, +9.29] |
| Derm7pt BAcc | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +7.26 [+0.46, +14.56] |
| Derm7pt Melanoma Recall | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +4.95 [-0.99, +10.89] |
| Derm7pt Melanoma Recall | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +2.97 [+0.00, +6.93] |
| Derm7pt Melanoma Recall | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +4.95 [+0.99, +9.90] |
| Derm7pt Melanoma Recall | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -1.98 [-7.92, +3.96] |
| Derm7pt Melanoma Recall | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.00 [-4.95, +4.95] |
| Derm7pt Melanoma Recall | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +1.98 [-1.98, +6.93] |
| Derm7pt Melanoma Recall | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -2.97 [-8.91, +1.98] |
| Checklist Neg. Spec. | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -0.53 [-1.39, +0.29] |
| Checklist Neg. Spec. | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +4.55 [+3.62, +5.56] |
| Checklist Neg. Spec. | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.34 [+2.42, +4.32] |
| Checklist Neg. Spec. | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +5.08 [+3.97, +6.28] |
| Checklist Neg. Spec. | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.87 [+3.00, +4.86] |
| Checklist Neg. Spec. | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -1.21 [-2.02, -0.44] |
| Checklist Neg. Spec. | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.68 [-1.60, +0.25] |
| Checklist Pos. F1 | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +0.58 [-1.29, +2.45] |
| Checklist Pos. F1 | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -9.18 [-11.94, -6.50] |
| Checklist Pos. F1 | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -5.61 [-8.51, -2.99] |
| Checklist Pos. F1 | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -9.76 [-12.56, -7.01] |
| Checklist Pos. F1 | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -6.19 [-9.01, -3.58] |
| Checklist Pos. F1 | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.57 [+1.43, +5.69] |
| Checklist Pos. F1 | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +2.99 [+0.22, +5.72] |
| Fitzpatrick17k BAcc | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -0.47 [-1.57, +0.62] |
| Fitzpatrick17k BAcc | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -1.30 [-2.17, -0.46] |
| Fitzpatrick17k BAcc | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.67 [-1.76, +0.41] |
| Fitzpatrick17k BAcc | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.83 [-1.94, +0.25] |
| Fitzpatrick17k BAcc | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.20 [-0.95, +0.54] |
| Fitzpatrick17k BAcc | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.63 [-0.46, +1.71] |
| Fitzpatrick17k BAcc | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +1.10 [-0.02, +2.23] |
| Fitzpatrick17k Mal. Sens. | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +1.60 [-0.13, +3.35] |
| Fitzpatrick17k Mal. Sens. | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -5.00 [-6.46, -3.60] |
| Fitzpatrick17k Mal. Sens. | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.33 [-1.38, +2.08] |
| Fitzpatrick17k Mal. Sens. | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -6.60 [-8.41, -4.86] |
| Fitzpatrick17k Mal. Sens. | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -1.27 [-2.51, -0.07] |
| Fitzpatrick17k Mal. Sens. | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +5.33 [+3.67, +7.07] |
| Fitzpatrick17k Mal. Sens. | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.73 [+1.89, +5.56] |
| IU-Xray Neg. Spec. | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +0.36 [+0.00, +0.91] |
| IU-Xray Neg. Spec. | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +0.18 [+0.00, +0.55] |
| IU-Xray Neg. Spec. | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.54 [+0.00, +1.23] |
| IU-Xray Neg. Spec. | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.18 [-0.55, +0.00] |
| IU-Xray Neg. Spec. | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.18 [+0.00, +0.55] |
| IU-Xray Neg. Spec. | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.36 [+0.00, +0.91] |
| IU-Xray Neg. Spec. | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.00 [-0.53, +0.53] |
| IU-Xray Pos. F1 | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +0.54 [-3.08, +4.13] |
| IU-Xray Pos. F1 | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +0.88 [+0.00, +3.06] |
| IU-Xray Pos. F1 | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +1.45 [-2.55, +5.54] |
| IU-Xray Pos. F1 | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +0.34 [-2.57, +3.69] |
| IU-Xray Pos. F1 | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.91 [+0.00, +3.17] |
| IU-Xray Pos. F1 | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.57 [-3.05, +4.11] |
| IU-Xray Pos. F1 | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.03 [-2.60, +2.69] |
| MedThinkVQA Acc | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -0.83 [-2.92, +1.25] |
| MedThinkVQA Acc | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.42 [-1.67, +0.69] |
| MedThinkVQA Acc | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.42 [-2.36, +1.53] |
| MedThinkVQA Acc | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +0.42 [-1.67, +2.50] |
| MedThinkVQA Acc | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.42 [-0.97, +1.81] |
| MedThinkVQA Acc | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.00 [-1.94, +1.94] |
| MedThinkVQA Acc | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.83 [-0.97, +2.64] |
| SkinCon all Neg. Spec. | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -1.31 [-1.52, -1.11] |
| SkinCon all Neg. Spec. | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.40 [-0.55, -0.26] |
| SkinCon all Neg. Spec. | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -1.25 [-1.47, -1.04] |
| SkinCon all Neg. Spec. | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +0.91 [+0.70, +1.13] |
| SkinCon all Neg. Spec. | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.06 [-0.09, +0.21] |
| SkinCon all Neg. Spec. | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.85 [-1.03, -0.67] |
| SkinCon all Neg. Spec. | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.46 [+0.30, +0.63] |
| SkinCon all Pos. F1 | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -4.42 [-5.11, -3.76] |
| SkinCon all Pos. F1 | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -1.41 [-1.99, -0.81] |
| SkinCon all Pos. F1 | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -4.11 [-4.83, -3.37] |
| SkinCon all Pos. F1 | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +3.02 [+2.29, +3.75] |
| SkinCon all Pos. F1 | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.32 [-0.22, +0.86] |
| SkinCon all Pos. F1 | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -2.70 [-3.31, -2.09] |
| SkinCon all Pos. F1 | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +1.72 [+1.10, +2.37] |
| SkinCon seen Neg. Spec. | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | +0.27 [+0.14, +0.40] |
| SkinCon seen Neg. Spec. | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.14 [-0.29, +0.02] |
| SkinCon seen Neg. Spec. | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.15 [+0.00, +0.31] |
| SkinCon seen Neg. Spec. | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.41 [-0.57, -0.24] |
| SkinCon seen Neg. Spec. | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.11 [-0.26, +0.04] |
| SkinCon seen Neg. Spec. | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.29 [+0.15, +0.43] |
| SkinCon seen Neg. Spec. | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.02 [-0.15, +0.19] |
| SkinCon seen Pos. F1 | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -0.03 [-0.53, +0.46] |
| SkinCon seen Pos. F1 | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.54 [-1.11, +0.05] |
| SkinCon seen Pos. F1 | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.08 [-0.69, +0.54] |
| SkinCon seen Pos. F1 | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -0.51 [-1.15, +0.09] |
| SkinCon seen Pos. F1 | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.05 [-0.64, +0.52] |
| SkinCon seen Pos. F1 | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.46 [-0.03, +0.96] |
| SkinCon seen Pos. F1 | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.49 [-0.12, +1.11] |
| SkinCon unseen Neg. Spec. | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -7.03 [-7.82, -6.25] |
| SkinCon unseen Neg. Spec. | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -1.35 [-1.72, -1.00] |
| SkinCon unseen Neg. Spec. | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -6.33 [-7.08, -5.59] |
| SkinCon unseen Neg. Spec. | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +5.68 [+4.94, +6.44] |
| SkinCon unseen Neg. Spec. | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.70 [+0.30, +1.10] |
| SkinCon unseen Neg. Spec. | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -4.98 [-5.65, -4.32] |
| SkinCon unseen Neg. Spec. | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +2.05 [+1.57, +2.56] |
| SkinCon unseen Pos. F1 | process without binding | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | -11.68 [-14.68, -8.76] |
| SkinCon unseen Pos. F1 | binding without process | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | -4.52 [-6.68, -2.49] |
| SkinCon unseen Pos. F1 | joint vs outcome | −567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -11.82 [-14.78, -8.90] |
| SkinCon unseen Pos. F1 | binding vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | +7.16 [+4.61, +9.74] |
| SkinCon unseen Pos. F1 | joint vs process | −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.14 [-1.47, +1.07] |
| SkinCon unseen Pos. F1 | joint vs binding | −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -7.30 [-9.65, -5.00] |
| SkinCon unseen Pos. F1 | difference of differences | +567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 −e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d −caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 +088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +4.37 [+2.23, +6.53] |

| Additional reference endpoint | Policy | Adapter SHA-256 | % |
| --- | --- | --- | ---: |
| DDI BAcc | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 61.20 |
| DDI BAcc | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 63.09 |
| DDI Mal. Sens. | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 54.97 |
| DDI Mal. Sens. | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 60.82 |
| DDI V–VI BAcc | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 54.19 |
| DDI V–VI BAcc | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 58.45 |
| DDI V–VI Mal. Sens. | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 35.42 |
| DDI V–VI Mal. Sens. | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 45.83 |
| Derm7pt BAcc | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 58.05 |
| Derm7pt BAcc | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 57.14 |
| Derm7pt Melanoma Recall | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 54.46 |
| Derm7pt Melanoma Recall | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 50.50 |
| Checklist Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 92.64 |
| Checklist Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 94.63 |
| Checklist Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 53.53 |
| Checklist Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 47.74 |
| Fitzpatrick17k BAcc | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 76.67 |
| Fitzpatrick17k BAcc | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 78.07 |
| Fitzpatrick17k Mal. Sens. | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 67.60 |
| Fitzpatrick17k Mal. Sens. | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 70.60 |
| IU-Xray Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 99.46 |
| IU-Xray Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 99.46 |
| IU-Xray Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 83.87 |
| IU-Xray Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 83.87 |
| MedThinkVQA Acc | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 44.31 |
| MedThinkVQA Acc | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 44.17 |
| SkinCon all Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 89.84 |
| SkinCon all Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 92.91 |
| SkinCon all Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 49.82 |
| SkinCon all Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 57.38 |
| SkinCon seen Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 93.12 |
| SkinCon seen Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 93.37 |
| SkinCon seen Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 63.30 |
| SkinCon seen Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 64.06 |
| SkinCon unseen Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 77.97 |
| SkinCon unseen Neg. Spec. | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 91.25 |
| SkinCon unseen Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 8.72 |
| SkinCon unseen Pos. F1 | MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 15.56 |

| Paired sample | Observations | Clusters | Draw SHA-256 |
| --- | ---: | ---: | ---: |
| DDI | 656 | 656 | c52a98462ca4e4d7f9adc4f9fd4b7806f2e168fcbd4373c7c0d08d6959c36e61 |
| DDI-V-VI | 207 | 207 | dbcbe29d2123701e6e34f3a015cf33abfea9ff8bcf2525b6e3a7572446ba48f5 |
| Derm7pt | 395 | 395 | 0b919f7c569336bf21ed4d2c4d9f01ee5f8bede6a2daccff7d365a64489f56ff |
| Derm7pt_findings | 2765 | 395 | 5b04607b4f8c8d6bf136c3753950b57fb00fc66639d1c4f8ee0cfce551995be7 |
| Fitzpatrick17k | 3000 | 3000 | 1f1e632e53c7cad75c8af82bc46c70da110e06a708999f6582524b0d735fb8ea |
| IU-Xray | 607 | 338 | 83289c47469b040dfffe3ce3e4d7fa3a7a728e5fddd3430f7679692770e0855e |
| MedThinkVQA | 720 | 720 | b95296a95ae98a02ef6d33453753a9bc07b5bb5dc4718a59c5fd400611bc770b |
| SkinCon | 31008 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| SkinCon_seen | 24548 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| SkinCon_unseen | 6460 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |

### Qwen3.5-9B

| Endpoint | Policy (λ_proc, λ_cf) | Adapter SHA-256 | % and 95% CI |
| --- | --- | --- | ---: |
| DDI BAcc | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 64.13 [60.11, 67.98] |
| DDI BAcc | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 64.37 [60.31, 68.33] |
| DDI BAcc | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 64.11 [59.88, 68.17] |
| DDI BAcc | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 65.17 [61.03, 69.30] |
| DDI Mal. Sens. | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 74.85 [68.06, 81.22] |
| DDI Mal. Sens. | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 70.18 [63.19, 76.74] |
| DDI Mal. Sens. | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 68.42 [61.29, 75.29] |
| DDI Mal. Sens. | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 67.25 [60.22, 74.25] |
| DDI V–VI BAcc | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 61.01 [52.99, 68.63] |
| DDI V–VI BAcc | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 57.06 [49.03, 65.00] |
| DDI V–VI BAcc | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 56.23 [48.20, 64.23] |
| DDI V–VI BAcc | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 60.83 [52.78, 68.75] |
| DDI V–VI Mal. Sens. | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 66.67 [52.73, 80.00] |
| DDI V–VI Mal. Sens. | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 56.25 [41.86, 70.37] |
| DDI V–VI Mal. Sens. | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 52.08 [37.78, 66.00] |
| DDI V–VI Mal. Sens. | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 56.25 [41.86, 70.37] |
| Derm7pt BAcc | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 61.58 [55.24, 67.77] |
| Derm7pt BAcc | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 57.50 [50.99, 63.82] |
| Derm7pt BAcc | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 58.90 [52.43, 65.24] |
| Derm7pt BAcc | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 55.70 [48.80, 63.08] |
| Derm7pt Melanoma Recall | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 67.33 [58.42, 76.24] |
| Derm7pt Melanoma Recall | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 62.38 [53.47, 71.29] |
| Derm7pt Melanoma Recall | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 64.36 [55.45, 73.27] |
| Derm7pt Melanoma Recall | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 62.38 [52.48, 71.29] |
| Checklist Neg. Spec. | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 93.90 [92.64, 95.09] |
| Checklist Neg. Spec. | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 93.37 [92.07, 94.59] |
| Checklist Neg. Spec. | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 92.93 [91.60, 94.18] |
| Checklist Neg. Spec. | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 91.00 [89.47, 92.45] |
| Checklist Pos. F1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 58.00 [53.43, 62.17] |
| Checklist Pos. F1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 56.11 [51.39, 60.44] |
| Checklist Pos. F1 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 57.74 [53.16, 61.97] |
| Checklist Pos. F1 | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 59.97 [55.82, 63.74] |
| Fitzpatrick17k BAcc | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 78.87 [77.41, 80.32] |
| Fitzpatrick17k BAcc | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 78.07 [76.58, 79.50] |
| Fitzpatrick17k BAcc | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 78.07 [76.59, 79.53] |
| Fitzpatrick17k BAcc | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 77.50 [76.03, 78.97] |
| Fitzpatrick17k Mal. Sens. | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 74.53 [72.30, 76.72] |
| Fitzpatrick17k Mal. Sens. | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 71.20 [68.91, 73.46] |
| Fitzpatrick17k Mal. Sens. | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 70.87 [68.57, 73.19] |
| Fitzpatrick17k Mal. Sens. | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 68.93 [66.58, 71.28] |
| IU-Xray Neg. Spec. | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 99.64 [99.09, 100.00] |
| IU-Xray Neg. Spec. | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 99.64 [99.09, 100.00] |
| IU-Xray Neg. Spec. | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 99.64 [99.09, 100.00] |
| IU-Xray Neg. Spec. | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 99.64 [99.09, 100.00] |
| IU-Xray Pos. F1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 86.02 [77.08, 93.33] |
| IU-Xray Pos. F1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 88.42 [80.00, 95.00] |
| IU-Xray Pos. F1 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 87.23 [78.48, 94.22] |
| IU-Xray Pos. F1 | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 88.42 [80.00, 95.00] |
| MedThinkVQA Acc | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 43.19 [39.58, 46.81] |
| MedThinkVQA Acc | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 42.78 [39.17, 46.39] |
| MedThinkVQA Acc | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 43.61 [40.00, 47.22] |
| MedThinkVQA Acc | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 43.61 [40.00, 47.22] |
| SkinCon all Neg. Spec. | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 95.30 [95.06, 95.53] |
| SkinCon all Neg. Spec. | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 94.44 [94.18, 94.70] |
| SkinCon all Neg. Spec. | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 94.17 [93.90, 94.44] |
| SkinCon all Neg. Spec. | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 94.02 [93.75, 94.30] |
| SkinCon all Pos. F1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 64.52 [63.15, 65.89] |
| SkinCon all Pos. F1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 63.18 [61.87, 64.48] |
| SkinCon all Pos. F1 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 62.44 [61.15, 63.73] |
| SkinCon all Pos. F1 | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 62.33 [61.04, 63.63] |
| SkinCon seen Neg. Spec. | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 94.50 [94.22, 94.77] |
| SkinCon seen Neg. Spec. | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 93.70 [93.40, 93.99] |
| SkinCon seen Neg. Spec. | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 93.41 [93.11, 93.70] |
| SkinCon seen Neg. Spec. | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 93.26 [92.96, 93.57] |
| SkinCon seen Pos. F1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 67.13 [65.74, 68.49] |
| SkinCon seen Pos. F1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 65.97 [64.66, 67.29] |
| SkinCon seen Pos. F1 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 65.21 [63.91, 66.51] |
| SkinCon seen Pos. F1 | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 65.13 [63.84, 66.43] |
| SkinCon unseen Neg. Spec. | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 98.17 [97.79, 98.52] |
| SkinCon unseen Neg. Spec. | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 97.12 [96.67, 97.57] |
| SkinCon unseen Neg. Spec. | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 96.91 [96.44, 97.38] |
| SkinCon unseen Neg. Spec. | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 96.77 [96.28, 97.25] |
| SkinCon unseen Pos. F1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 28.57 [22.38, 34.60] |
| SkinCon unseen Pos. F1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 30.62 [24.87, 36.04] |
| SkinCon unseen Pos. F1 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 30.88 [25.06, 36.28] |
| SkinCon unseen Pos. F1 | Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 31.01 [25.40, 36.29] |

| Endpoint | Contrast | Signed adapters in cell order (SHA-256) | Change in pp and 95% CI |
| --- | --- | --- | ---: |
| DDI BAcc | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.24 [-1.75, +2.05] |
| DDI BAcc | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.02 [-2.58, +2.37] |
| DDI BAcc | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +1.04 [-1.41, +3.38] |
| DDI BAcc | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.26 [-2.15, +1.53] |
| DDI BAcc | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.81 [-0.94, +2.45] |
| DDI BAcc | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +1.06 [-0.65, +2.75] |
| DDI Mal. Sens. | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -4.68 [-8.12, -1.76] |
| DDI Mal. Sens. | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -6.43 [-10.97, -2.31] |
| DDI Mal. Sens. | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -7.60 [-11.80, -3.91] |
| DDI Mal. Sens. | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -1.75 [-4.92, +1.16] |
| DDI Mal. Sens. | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -2.92 [-5.67, -0.61] |
| DDI Mal. Sens. | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.17 [-4.00, +1.69] |
| DDI V–VI BAcc | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -3.95 [-8.87, +0.34] |
| DDI V–VI BAcc | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -4.78 [-10.28, +0.28] |
| DDI V–VI BAcc | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.18 [-5.40, +4.52] |
| DDI V–VI BAcc | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.83 [-4.64, +2.47] |
| DDI V–VI BAcc | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +3.77 [+1.53, +6.33] |
| DDI V–VI BAcc | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +4.60 [+1.69, +8.23] |
| DDI V–VI Mal. Sens. | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -10.42 [-19.61, -2.27] |
| DDI V–VI Mal. Sens. | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -14.58 [-25.00, -5.17] |
| DDI V–VI Mal. Sens. | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -10.42 [-19.61, -2.27] |
| DDI V–VI Mal. Sens. | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -4.17 [-10.81, +0.00] |
| DDI V–VI Mal. Sens. | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] |
| DDI V–VI Mal. Sens. | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +4.17 [+0.00, +10.81] |
| Derm7pt BAcc | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -4.08 [-6.94, -1.54] |
| Derm7pt BAcc | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -2.68 [-5.58, -0.01] |
| Derm7pt BAcc | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -5.88 [-12.07, -0.07] |
| Derm7pt BAcc | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +1.40 [-0.51, +3.52] |
| Derm7pt BAcc | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.80 [-7.42, +3.54] |
| Derm7pt BAcc | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -3.20 [-8.79, +2.14] |
| Derm7pt Melanoma Recall | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -4.95 [-9.90, -0.99] |
| Derm7pt Melanoma Recall | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -2.97 [-6.93, +0.00] |
| Derm7pt Melanoma Recall | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -4.95 [-10.89, +0.00] |
| Derm7pt Melanoma Recall | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +1.98 [+0.00, +4.95] |
| Derm7pt Melanoma Recall | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [-4.95, +4.95] |
| Derm7pt Melanoma Recall | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.98 [-5.94, +1.98] |
| Checklist Neg. Spec. | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.53 [-1.15, +0.05] |
| Checklist Neg. Spec. | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.97 [-1.63, -0.34] |
| Checklist Neg. Spec. | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -2.90 [-3.69, -2.18] |
| Checklist Neg. Spec. | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.44 [-0.84, -0.05] |
| Checklist Neg. Spec. | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -2.37 [-3.07, -1.73] |
| Checklist Neg. Spec. | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.94 [-2.58, -1.35] |
| Checklist Pos. F1 | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -1.89 [-3.58, -0.30] |
| Checklist Pos. F1 | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.26 [-1.82, +1.30] |
| Checklist Pos. F1 | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +1.96 [+0.15, +3.86] |
| Checklist Pos. F1 | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +1.63 [+0.56, +2.84] |
| Checklist Pos. F1 | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +3.86 [+1.98, +5.83] |
| Checklist Pos. F1 | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +2.22 [+0.70, +3.89] |
| Fitzpatrick17k BAcc | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.80 [-1.49, -0.14] |
| Fitzpatrick17k BAcc | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.80 [-1.51, -0.10] |
| Fitzpatrick17k BAcc | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.37 [-2.18, -0.55] |
| Fitzpatrick17k BAcc | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.00 [-0.61, +0.61] |
| Fitzpatrick17k BAcc | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.57 [-1.26, +0.14] |
| Fitzpatrick17k BAcc | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.57 [-1.19, +0.03] |
| Fitzpatrick17k Mal. Sens. | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -3.33 [-4.40, -2.28] |
| Fitzpatrick17k Mal. Sens. | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -3.67 [-4.83, -2.56] |
| Fitzpatrick17k Mal. Sens. | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -5.60 [-6.90, -4.32] |
| Fitzpatrick17k Mal. Sens. | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.33 [-1.31, +0.62] |
| Fitzpatrick17k Mal. Sens. | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -2.27 [-3.42, -1.12] |
| Fitzpatrick17k Mal. Sens. | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.93 [-2.92, -0.96] |
| IU-Xray Neg. Spec. | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.00 [+0.00, +0.00] |
| IU-Xray Neg. Spec. | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.00 [+0.00, +0.00] |
| IU-Xray Neg. Spec. | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] |
| IU-Xray Neg. Spec. | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.00 [+0.00, +0.00] |
| IU-Xray Neg. Spec. | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] |
| IU-Xray Neg. Spec. | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] |
| IU-Xray Pos. F1 | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +2.40 [+0.00, +6.41] |
| IU-Xray Pos. F1 | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +1.21 [+0.00, +4.17] |
| IU-Xray Pos. F1 | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +2.40 [+0.00, +6.41] |
| IU-Xray Pos. F1 | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -1.19 [-4.06, +0.00] |
| IU-Xray Pos. F1 | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] |
| IU-Xray Pos. F1 | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +1.19 [+0.00, +4.06] |
| MedThinkVQA Acc | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.42 [-1.11, +0.28] |
| MedThinkVQA Acc | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.42 [-0.42, +1.39] |
| MedThinkVQA Acc | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.42 [-0.42, +1.25] |
| MedThinkVQA Acc | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.83 [+0.00, +1.67] |
| MedThinkVQA Acc | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.83 [+0.00, +1.67] |
| MedThinkVQA Acc | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [-0.83, +0.69] |
| SkinCon all Neg. Spec. | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.86 [-0.97, -0.75] |
| SkinCon all Neg. Spec. | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -1.13 [-1.25, -1.00] |
| SkinCon all Neg. Spec. | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.27 [-1.41, -1.13] |
| SkinCon all Neg. Spec. | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.27 [-0.35, -0.20] |
| SkinCon all Neg. Spec. | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.41 [-0.50, -0.33] |
| SkinCon all Neg. Spec. | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.14 [-0.22, -0.08] |
| SkinCon all Pos. F1 | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -1.35 [-1.94, -0.73] |
| SkinCon all Pos. F1 | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -2.09 [-2.76, -1.41] |
| SkinCon all Pos. F1 | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -2.19 [-2.91, -1.46] |
| SkinCon all Pos. F1 | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.74 [-1.09, -0.39] |
| SkinCon all Pos. F1 | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.84 [-1.23, -0.44] |
| SkinCon all Pos. F1 | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.10 [-0.44, +0.25] |
| SkinCon seen Neg. Spec. | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.81 [-0.93, -0.69] |
| SkinCon seen Neg. Spec. | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -1.09 [-1.23, -0.96] |
| SkinCon seen Neg. Spec. | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.24 [-1.39, -1.09] |
| SkinCon seen Neg. Spec. | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.29 [-0.37, -0.20] |
| SkinCon seen Neg. Spec. | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.43 [-0.53, -0.34] |
| SkinCon seen Neg. Spec. | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.15 [-0.23, -0.07] |
| SkinCon seen Pos. F1 | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -1.16 [-1.72, -0.59] |
| SkinCon seen Pos. F1 | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -1.92 [-2.55, -1.29] |
| SkinCon seen Pos. F1 | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -2.00 [-2.68, -1.30] |
| SkinCon seen Pos. F1 | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.76 [-1.11, -0.42] |
| SkinCon seen Pos. F1 | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.84 [-1.23, -0.44] |
| SkinCon seen Pos. F1 | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.08 [-0.43, +0.29] |
| SkinCon unseen Neg. Spec. | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -1.05 [-1.31, -0.80] |
| SkinCon unseen Neg. Spec. | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -1.26 [-1.54, -0.98] |
| SkinCon unseen Neg. Spec. | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.40 [-1.71, -1.10] |
| SkinCon unseen Neg. Spec. | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | -0.21 [-0.33, -0.08] |
| SkinCon unseen Neg. Spec. | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.35 [-0.51, -0.21] |
| SkinCon unseen Neg. Spec. | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.14 [-0.27, -0.02] |
| SkinCon unseen Pos. F1 | 015 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +2.05 [-1.63, +6.00] |
| SkinCon unseen Pos. F1 | 025 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +2.30 [-1.73, +6.61] |
| SkinCon unseen Pos. F1 | 045 minus 000 | −2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +2.44 [-1.70, +6.84] |
| SkinCon unseen Pos. F1 | 025 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.25 [-1.07, +1.81] |
| SkinCon unseen Pos. F1 | 045 minus 015 | −56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.39 [-1.25, +2.30] |
| SkinCon unseen Pos. F1 | 045 minus 025 | −2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 +2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.14 [-0.94, +1.49] |

| Additional reference endpoint | Policy | Adapter SHA-256 | % |
| --- | --- | --- | ---: |
| DDI BAcc | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 64.85 |
| DDI Mal. Sens. | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 71.35 |
| DDI V–VI BAcc | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 59.04 |
| DDI V–VI Mal. Sens. | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 58.33 |
| Derm7pt BAcc | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 57.20 |
| Derm7pt Melanoma Recall | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 60.40 |
| Checklist Neg. Spec. | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 89.21 |
| Checklist Pos. F1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 61.98 |
| Fitzpatrick17k BAcc | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 77.67 |
| Fitzpatrick17k Mal. Sens. | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 70.20 |
| IU-Xray Neg. Spec. | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 99.64 |
| IU-Xray Pos. F1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 86.02 |
| MedThinkVQA Acc | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 43.33 |
| SkinCon all Neg. Spec. | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 94.42 |
| SkinCon all Pos. F1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 62.85 |
| SkinCon seen Neg. Spec. | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 93.58 |
| SkinCon seen Pos. F1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 65.59 |
| SkinCon unseen Neg. Spec. | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 97.44 |
| SkinCon unseen Pos. F1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 28.28 |

| Paired sample | Observations | Clusters | Draw SHA-256 |
| --- | ---: | ---: | ---: |
| DDI | 656 | 656 | c52a98462ca4e4d7f9adc4f9fd4b7806f2e168fcbd4373c7c0d08d6959c36e61 |
| DDI-V-VI | 207 | 207 | dbcbe29d2123701e6e34f3a015cf33abfea9ff8bcf2525b6e3a7572446ba48f5 |
| Derm7pt | 395 | 395 | 0b919f7c569336bf21ed4d2c4d9f01ee5f8bede6a2daccff7d365a64489f56ff |
| Derm7pt_findings | 2765 | 395 | 5b04607b4f8c8d6bf136c3753950b57fb00fc66639d1c4f8ee0cfce551995be7 |
| Fitzpatrick17k | 3000 | 3000 | 1f1e632e53c7cad75c8af82bc46c70da110e06a708999f6582524b0d735fb8ea |
| IU-Xray | 607 | 338 | 83289c47469b040dfffe3ce3e4d7fa3a7a728e5fddd3430f7679692770e0855e |
| MedThinkVQA | 720 | 720 | b95296a95ae98a02ef6d33453753a9bc07b5bb5dc4718a59c5fd400611bc770b |
| SkinCon | 31008 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| SkinCon_seen | 24548 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |
| SkinCon_unseen | 6460 | 644 | ff76ebe2a86ecb9e4009a0523a2c47367f6b8cc1d4dd92d066e674b426701ccd |

## Replay the saved first-mention training queues · 2026-12-26T03:27:39Z

The queues after MedGemma updates 3, 150, 151, 200 and 400 and Qwen updates 3, 200, 201 and 400 provided the following updates. All 96 prompt occurrences in the three common snapshots matched the signed historical digest. The replay checked the sampled diagnosis against a decode-only tokenizer and independently located its token boundaries by exact prefix equality. It verified the prefix digest, length, assigned citation and signed claim records on the selected responses. Findings and diagnosis fallbacks use jointly encoded direct answers. Each Derm1M claim retained unit information weight and no Derm1M response supplied a counterfactual pair.

| Policy | Adapter SHA-256 | Responses | Eligible | First diagnosis | Fallback | Binary direct | Derm1M claims |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_grpo_only_p125_u100 | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 1280 | 0 | 0 | 0 | 0 | 1217 |
| q9_ddx_anchor_p250_g015 | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 1024 | 356 | 85 | 0 | 271 | 877 |
| q9_ddx_anchor_p250_g025 | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 1024 | 357 | 86 | 0 | 271 | 874 |

The diagnostic counts repeated training draws and does not select a policy. Queue verifier SHA-256 97b3ec6f0e049d088988372871466fa052d1647d7db0e6ea580e193bb41899f1.

## Qwen dose response on matched training prompts and fixed clinical endpoints · 2026-12-26T03:28:54Z

All four registered endpoints are shown. The two displayed axes are mean first-mention training response and structured first-answer Derm7pt balanced accuracy. The frontier marks undominated point estimates on these two axes. It conveys neither statistical superiority nor a choice of dose. Melanoma recall is shown separately. We made no changes based on held-out outcomes.

Each policy includes (λ_proc, λ_cf). All four use unmapped weight 0.25. Visual responses are paired percentage-point differences in conditional span probability under placebo versus cited intervention. Each prompt has equal weight. The final position repeats the gold diagnosis in the sampled response. Omit-one-prompt extrema are descriptive sensitivity ranges. The clinical intervals and paired differences use separate lesion resampling.

| Policy | Adapter SHA-256 | First (pp) | Final (pp) | Derm7pt BAcc (%) | Melanoma recall (%) | On frontier |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +1.5965 | +0.0000 | 61.58 | 67.33 | Yes |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +12.7752 | +0.0006 | 57.50 | 62.38 | Yes |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +8.6831 | +0.0006 | 58.90 | 64.36 | Yes |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +22.2052 | +0.0010 | 55.70 | 62.38 | Yes |

### All training draws

#### First aligned mention

| Policy | Adapter SHA-256 | Prompts | Draws | Mean (pp) | Draw mean (pp) | Omit one (pp) | Positive prompts | Intact NLL | Reverse order (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 11 | 176 | +1.5965 | +1.5965 | +0.2332 to +1.8542 | 7 | 0.00367 | +1.5965 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 11 | 176 | +12.7752 | +12.7752 | +7.0137 to +14.0526 | 11 | 0.00038 | +12.7752 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 11 | 176 | +8.6831 | +8.6831 | +2.5851 to +9.5510 | 11 | 0.00081 | +8.6831 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 11 | 176 | +22.2052 | +22.2052 | +16.3062 to +24.4256 | 11 | 0.00122 | +22.2052 |

| Left | Adapter SHA-256 | Right | Adapter SHA-256 | Left minus right (pp) | Omit one (pp) | Positive prompts |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +11.1787 | +6.7805 to +12.3031 | 10 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +7.0866 | +2.3518 to +7.7924 | 11 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +20.6087 | +14.5575 to +22.6682 | 11 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -4.0921 | -4.5835 to -2.6026 | 4 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +9.4300 | +2.2544 to +11.6145 | 5 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +13.5221 | +6.7737 to +14.9623 | 6 |

#### Repeated answer

| Policy | Adapter SHA-256 | Prompts | Draws | Mean (pp) | Draw mean (pp) | Omit one (pp) | Positive prompts | Intact NLL | Reverse order (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 11 | 176 | +0.0000 | +0.0000 | -0.0001 to +0.0001 | 7 | 0.00002 | +0.0000 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 11 | 176 | +0.0006 | +0.0006 | +0.0003 to +0.0009 | 6 | 0.00002 | +0.0006 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 11 | 176 | +0.0006 | +0.0006 | +0.0003 to +0.0008 | 6 | 0.00002 | +0.0006 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 11 | 176 | +0.0010 | +0.0010 | +0.0004 to +0.0012 | 10 | 0.00002 | +0.0010 |

| Left | Adapter SHA-256 | Right | Adapter SHA-256 | Left minus right (pp) | Omit one (pp) | Positive prompts |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0006 | +0.0004 to +0.0008 | 7 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0006 | +0.0004 to +0.0007 | 7 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0009 | +0.0005 to +0.0011 | 9 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.0001 | -0.0001 to +0.0001 | 6 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.0003 | +0.0001 to +0.0005 | 10 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.0004 | +0.0001 to +0.0005 | 8 |

### Absent injection

#### First aligned mention

| Policy | Adapter SHA-256 | Prompts | Draws | Mean (pp) | Draw mean (pp) | Omit one (pp) | Positive prompts | Intact NLL | Reverse order (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 10 | 144 | +1.1962 | +1.6782 | -0.3630 to +2.1547 | 6 | 0.00312 | +1.1962 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 10 | 144 | +14.1693 | +14.7473 | +7.9225 to +15.7801 | 9 | 0.00035 | +14.1693 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 10 | 144 | +9.8742 | +10.4732 | +3.2310 to +10.9793 | 9 | 0.00082 | +9.8742 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 10 | 144 | +20.5525 | +18.0687 | +13.3005 to +22.8368 | 9 | 0.00135 | +20.5525 |

| Left | Adapter SHA-256 | Right | Adapter SHA-256 | Left minus right (pp) | Omit one (pp) | Positive prompts |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +12.9730 | +8.2855 to +14.4123 | 10 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +8.6780 | +3.5940 to +9.6391 | 10 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +19.3563 | +12.0988 to +21.5055 | 10 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -4.2951 | -4.8636 to -2.6626 | 4 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +6.3833 | -0.4140 to +8.4719 | 5 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +10.6783 | +3.3334 to +11.9625 | 6 |

#### Repeated answer

| Policy | Adapter SHA-256 | Prompts | Draws | Mean (pp) | Draw mean (pp) | Omit one (pp) | Positive prompts | Intact NLL | Reverse order (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 10 | 144 | +0.0000 | +0.0001 | -0.0001 to +0.0001 | 7 | 0.00002 | +0.0000 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 10 | 144 | +0.0007 | +0.0008 | +0.0004 to +0.0010 | 6 | 0.00002 | +0.0007 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 10 | 144 | +0.0008 | +0.0007 | +0.0005 to +0.0010 | 7 | 0.00002 | +0.0008 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 10 | 144 | +0.0012 | +0.0011 | +0.0006 to +0.0014 | 9 | 0.00002 | +0.0012 |

| Left | Adapter SHA-256 | Right | Adapter SHA-256 | Left minus right (pp) | Omit one (pp) | Positive prompts |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0007 | +0.0005 to +0.0009 | 7 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0007 | +0.0006 to +0.0009 | 7 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0011 | +0.0007 to +0.0013 | 8 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.0000 | -0.0000 to +0.0002 | 6 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.0004 | +0.0002 to +0.0006 | 9 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.0004 | +0.0000 to +0.0005 | 7 |

### Present erasure

#### First aligned mention

| Policy | Adapter SHA-256 | Prompts | Draws | Mean (pp) | Draw mean (pp) | Omit one (pp) | Positive prompts | Intact NLL | Reverse order (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3 | 32 | +1.6137 | +1.2289 | -0.3145 to +2.7723 | 2 | 0.00869 | +1.6137 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 3 | 32 | +5.1981 | +3.9007 | -0.1626 to +7.9640 | 2 | 0.00060 | +5.1981 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 3 | 32 | +0.7738 | +0.6275 | -0.0480 to +1.3030 | 2 | 0.00069 | +0.7738 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 3 | 32 | +27.3609 | +40.8194 | +0.4440 to +41.1341 | 2 | 0.00042 | +27.3609 |

| Left | Adapter SHA-256 | Right | Adapter SHA-256 | Left minus right (pp) | Omit one (pp) | Positive prompts |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +3.5844 | +0.1519 to +5.4095 | 2 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.8399 | -1.4693 to +0.2665 | 2 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +25.7472 | -1.9393 to +40.8192 | 2 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -4.4242 | -6.7263 to +0.1146 | 2 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +22.1629 | -7.3488 to +40.6672 | 2 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +26.5871 | -0.6225 to +40.5527 | 2 |

#### Repeated answer

| Policy | Adapter SHA-256 | Prompts | Draws | Mean (pp) | Draw mean (pp) | Omit one (pp) | Positive prompts | Intact NLL | Reverse order (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3 | 32 | -0.0001 | -0.0002 | -0.0007 to +0.0003 | 1 | 0.00003 | -0.0001 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 3 | 32 | +0.0001 | -0.0000 | -0.0008 to +0.0008 | 1 | 0.00003 | +0.0001 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 3 | 32 | -0.0001 | -0.0002 | -0.0007 to +0.0003 | 1 | 0.00003 | -0.0001 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 3 | 32 | +0.0003 | +0.0002 | -0.0002 to +0.0006 | 2 | 0.00003 | +0.0003 |

| Left | Adapter SHA-256 | Right | Adapter SHA-256 | Left minus right (pp) | Omit one (pp) | Positive prompts |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0003 | -0.0001 to +0.0004 | 1 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0000 | -0.0000 to +0.0001 | 2 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.0004 | +0.0003 to +0.0005 | 3 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.0002 | -0.0005 to +0.0001 | 2 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.0001 | -0.0001 to +0.0006 | 2 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | +0.0003 | +0.0002 to +0.0005 | 3 |

A second implementation independently regrouped raw scores in double precision and reproduced all 60 panels. Repeating the calculation from the sealed files gave byte-identical statistics. The largest within-record difference on reversing batch order was 3.49784e-07 log units. The earlier arms reproduced the archived summaries exactly. Results a8e7d50e33919ecf413c9379d118500e7265d631f45f94a72a5b202fff890c4c.

The original CPU results command expected the planning state even after the signed seal had been recorded. It stopped before computing any statistics. A separate reader at aa9ffed78cc3102b7386926510f1027674215592 requires the sealed state, reconstructs the signed inputs and calls the original scoring functions. The original plan, weights, 12 score files and seal are unchanged. There were no additional draws. All 29 tests passed, including checks for incorrect phases, altered inputs and existing results.

## Seal the pure text inversion measurements · 2026-12-26T03:31:01Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_grpo_only_p125_u100 | 395 | 0 |
| q9_ddx_anchor_p250_g015 | 395 | 0 |
| q9_ddx_anchor_p250_g025 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | c90acd6d73afcc44318365a3c4613935424599d6582e7199763c4ad4838bbb1a |

## Seal the own visual intervention measurements · 2026-12-26T03:35:41Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_grpo_only_p125_u100 | 395 | 0 |
| q9_ddx_anchor_p250_g015 | 395 | 0 |
| q9_ddx_anchor_p250_g025 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | 2640b24e03a1598b147954e9d3869e91c915d60d4c143cbe04265083fcc43d1d |
| visual.json | a5ee31ef59aa2ed5ac268a14671c2b500f499d912b2086b76c2f6e6dcb6b3799 |

## Reconcile all clinical endpoints and the historical mechanism controls · 2026-12-26T03:42:44Z

The primary scorecard now includes the three historical comparator rows that were missing from its mechanism panels. Their 27 values match the earlier display in [TASK-029](TASK-029_report.md). All 152 clinical values kept their previous display. This check used only archived first responses and the original evaluation rules.

A fresh pass parsed 313,208 structured first responses from 448 clinical files. We used the original answer extractor and recomputed the 19 endpoints for each of eight policies from the case counts, preserving invalid responses and nested denominators. The largest absolute discrepancy against the signed unrounded proportions was 1.11e-16. All 152 displayed values matched after rounding. A second pass reproduced the aggregate receipt byte for byte. In the new clinical ledger, we also checked all 72 adapter keys and all 45 directly comparable structured values. The twelve remaining new entries in the summary concern seen and unseen SkinCon findings, which share a single overall ledger row per policy.

The historical values use the same paired populations and polarity definitions as the archived estimates. All three rows passed the checks on model identity, outcome control, clinical agreement and sealed inputs. Five deliberate substitutions in memory failed validation. These checks do not constitute independent training replications.

| Historical comparison policy | Adapter SHA-256 | Results SHA-256 | Polarity SHA-256 |
| --- | --- | --- | --- |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | f9d743a637a6148207794ab9c02128c9cba1b38f3ae829a3f952013f1d65912d | 67232fd058dd1d6a84517ef5a3ddbdac16055b87f5e2137246742edc6d356f2a |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | f549dbfd2cc4c3473bae4d5551ceccc5f1331ab20eeb4a3458caf8d1f456daaf | 8d88387dec5333b41d344aadddc832d708834b290d0f8dbf72d290f577dad365 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | f9d743a637a6148207794ab9c02128c9cba1b38f3ae829a3f952013f1d65912d | 67232fd058dd1d6a84517ef5a3ddbdac16055b87f5e2137246742edc6d356f2a |

Ordered file digest dc8f46708748fa2a29682206c80b2ef6650d5d696a0a5c4127d7f7b1a29e9970. Endpoint digest 6fe82652a13e37b7048b13394bba2bd47c1bc9ccffd68e611d93a87eea2a53b4. Verification receipt 56db0472ffca557bc5fc9ce6c933dac8e2d17dc7c6be9598b4be33d33a7a822f. The autonomous regeneration suite is separate.

## Seal the full visual crossover before scoring · 2026-12-26T03:54:46Z

The eight logical ranks cover all 216 shards. Of 10,665 assigned slots, 10,665 admit interventions. The same edited tensor hashes were verified before and after each decoder change. We reproduced the control self-cell files byte for byte after restoring the old design pointer, including the original tensor hashes. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | b71430456ed9455fad60106d067a16c95f6bb51f992d246a1999a44372420fe2 |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-26T03:56:46Z

All three policies used process credit. Among nine comparisons on jointly correct cases, 2/9 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5 in process-enabled policies. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These frequencies describe the observed training traces. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 271/964 (28.11%) | 271/964 (28.11%) | 271/964 (28.11%) | 1010/6933 (14.57%) | no |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 190/694 (27.38%) | 190/694 (27.38%) | 190/694 (27.38%) | 707/2220 (31.85%) | no |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 190/692 (27.46%) | 190/692 (27.46%) | 190/692 (27.46%) | 697/2234 (31.20%) | no |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | Derm7pt | 3975/9217 (43.13%) | 739/5918 (12.49%) | 38098/54690 (69.66%) | 1033/6443 (16.03%) |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | IU-Xray | 856/1218 (70.28%) | 0/51 (0.00%) | 7903/8213 (96.23%) | 24/115 (20.87%) |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | SkinCon | 7488/9031 (82.91%) | 271/964 (28.11%) | 16584/18336 (90.45%) | 80/465 (17.20%) |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Derm7pt | 9495/12347 (76.90%) | 517/1487 (34.77%) | 45562/55884 (81.53%) | 1342/6837 (19.63%) |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | IU-Xray | 1128/1291 (87.37%) | 0/39 (0.00%) | 8032/8225 (97.65%) | 0/45 (0.00%) |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | SkinCon | 7848/9179 (85.50%) | 190/694 (27.38%) | 17699/18610 (95.10%) | 59/317 (18.61%) |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Derm7pt | 9415/12390 (75.99%) | 507/1503 (33.73%) | 45644/55944 (81.59%) | 1338/6757 (19.80%) |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | IU-Xray | 1128/1295 (87.10%) | 0/39 (0.00%) | 8032/8225 (97.65%) | 0/41 (0.00%) |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | SkinCon | 7848/9175 (85.54%) | 190/692 (27.46%) | 17702/18612 (95.11%) | 60/321 (18.69%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 153600 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 153600 | 85869 | 37629 | 48240 | 12449 | 0 | 42951 | 62.00 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 153600 | 85868 | 37653 | 48215 | 12439 | 0 | 43215 | 62.83 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 11 | 162/395 | 267 | 67.59 | 0 | 0.00 | 267 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 11 | 124/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 12 | 177/395 | 232 | 58.73 | 0 | 0.00 | 232 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 8 | 195/395 | 231 | 58.48 | 0 | 0.00 | 231 | blue-whitish veil → dotted or linear irregular vessels → irregular pigmentation |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 5 | 307/395 | 276 | 69.87 | 0 | 0.00 | 276 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 1185 | 209 | 976 | 78.99 [76.71, 81.18] | 74.16 [68.26, 79.82] | 80.02 [77.49, 82.50] | 25.84 [20.18, 31.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 1185 | 245 | 940 | 78.73 [76.37, 81.01] | 75.10 [69.57, 80.28] | 79.68 [77.05, 82.22] | 24.90 [19.72, 30.43] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 1185 | 279 | 906 | 79.24 [76.79, 81.52] | 73.12 [67.82, 78.21] | 81.13 [78.53, 83.66] | 26.88 [21.79, 32.18] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 1185 | 235 | 950 | 82.62 [80.42, 84.73] | 56.60 [50.21, 62.98] | 89.05 [86.96, 91.06] | 43.40 [37.02, 49.79] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 1185 | 162 | 1023 | 83.97 [81.77, 86.16] | 63.58 [56.25, 70.81] | 87.19 [85.02, 89.32] | 36.42 [29.19, 43.75] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 155/699 | 22.17 [19.17, 25.11] | 781/2066 | 37.80 [36.83, 38.75] | 349 | 0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 184/699 | 26.32 [23.03, 29.55] | 749/2066 | 36.25 [35.11, 37.35] | 324 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 204/699 | 29.18 [25.86, 32.43] | 735/2066 | 35.58 [34.44, 36.70] | 324 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 133/699 | 19.03 [16.42, 21.58] | 846/2066 | 40.95 [39.77, 42.15] | 462 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 103/699 | 14.74 [12.31, 17.19] | 892/2066 | 43.18 [41.99, 44.35] | 465 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | atypical pigment network | 22/93 | 66 | 5 | 0 | 269/302 | 10 | 23 | 0 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | blue-whitish veil | 46/75 | 29 | 0 | 0 | 302/320 | 18 | 0 | 0 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | irregular dots or globules | 82/177 | 95 | 0 | 0 | 194/218 | 24 | 0 | 0 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | irregular pigmentation | 1/124 | 5 | 118 | 0 | 13/271 | 0 | 258 | 0 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | irregular streaks | 4/94 | 0 | 90 | 0 | 3/301 | 2 | 296 | 0 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | atypical pigment network | 7/93 | 27 | 59 | 0 | 132/302 | 3 | 167 | 0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | blue-whitish veil | 52/75 | 23 | 0 | 0 | 295/320 | 25 | 0 | 0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | irregular dots or globules | 92/177 | 85 | 0 | 0 | 192/218 | 26 | 0 | 0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | irregular pigmentation | 13/124 | 54 | 57 | 0 | 123/271 | 2 | 146 | 0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | irregular streaks | 20/94 | 2 | 72 | 0 | 7/301 | 5 | 289 | 0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | atypical pigment network | 25/93 | 28 | 40 | 0 | 201/302 | 21 | 80 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | blue-whitish veil | 55/75 | 20 | 0 | 0 | 276/320 | 36 | 8 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 7/365 | 0 | 358 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | irregular dots or globules | 113/177 | 63 | 1 | 0 | 172/218 | 40 | 6 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | irregular pigmentation | 28/124 | 40 | 56 | 0 | 56/271 | 2 | 213 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 1 | 300 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | regression structures | 1/106 | 0 | 105 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | atypical pigment network | 17/93 | 59 | 17 | 0 | 252/302 | 7 | 43 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | blue-whitish veil | 45/75 | 30 | 0 | 0 | 305/320 | 13 | 2 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | irregular dots or globules | 97/177 | 80 | 0 | 0 | 188/218 | 29 | 1 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | irregular pigmentation | 0/124 | 5 | 119 | 0 | 16/271 | 0 | 255 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | irregular streaks | 16/94 | 3 | 75 | 0 | 16/301 | 5 | 280 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | atypical pigment network | 15/93 | 41 | 37 | 0 | 185/302 | 9 | 108 | 0 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | blue-whitish veil | 54/75 | 21 | 0 | 0 | 288/320 | 30 | 2 | 0 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | irregular dots or globules | 106/177 | 71 | 0 | 0 | 186/218 | 32 | 0 | 0 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | irregular pigmentation | 13/124 | 36 | 75 | 0 | 72/271 | 0 | 199 | 0 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | irregular streaks | 16/94 | 2 | 76 | 0 | 4/301 | 4 | 293 | 0 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | atypical pigment network | 0/93 | 8 | 85 | 0 | 51/302 | 0 | 251 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | blue-whitish veil | 53/75 | 22 | 0 | 0 | 282/320 | 38 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 361/365 | 4 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | irregular dots or globules | 29/177 | 1 | 147 | 0 | 4/218 | 20 | 194 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | irregular pigmentation | 50/124 | 44 | 30 | 0 | 145/271 | 38 | 88 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | regression structures | 0/106 | 0 | 106 | 0 | 3/289 | 2 | 284 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | atypical pigment network | 0/93 | 0 | 93 | 0 | 14/302 | 0 | 288 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 355/365 | 0 | 10 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | irregular dots or globules | 28/177 | 6 | 143 | 0 | 5/218 | 14 | 199 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | irregular pigmentation | 59/124 | 65 | 0 | 0 | 238/271 | 27 | 6 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | irregular streaks | 4/94 | 0 | 90 | 0 | 0/301 | 2 | 299 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | regression structures | 34/106 | 42 | 30 | 0 | 206/289 | 52 | 31 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | atypical pigment network | 0/93 | 17 | 76 | 0 | 90/302 | 0 | 212 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | blue-whitish veil | 45/75 | 30 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | irregular dots or globules | 28/177 | 0 | 149 | 0 | 1/218 | 5 | 212 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | irregular pigmentation | 49/124 | 35 | 40 | 0 | 130/271 | 37 | 104 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | regression structures | 1/106 | 0 | 105 | 0 | 1/289 | 1 | 287 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | atypical pigment network | 0/93 | 12 | 81 | 0 | 57/302 | 0 | 245 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | blue-whitish veil | 47/75 | 28 | 0 | 0 | 287/320 | 33 | 0 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 364/365 | 1 | 0 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | irregular pigmentation | 55/124 | 62 | 7 | 0 | 184/271 | 24 | 63 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 1 | 288 | 0 |

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +2.78 [+0.42, +5.06] | +0.03 [-8.07, +7.93] | +3.89 [+1.93, +5.88] | -0.03 [-7.93, +8.07] | +1.14 [-1.86, +4.09] | +1.36 [+0.10, +2.59] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -2.28 [-3.71, -0.84] | -7.99 [-12.45, -3.64] | +0.23 [-0.89, +1.31] | +7.99 [+3.64, +12.45] | +1.29 [+0.00, +2.64] | -1.74 [-2.49, -1.04] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -1.35 [-2.95, +0.25] | -6.98 [-12.85, -1.22] | +1.86 [+0.84, +2.88] | +6.98 [+1.22, +12.85] | +4.29 [+2.67, +5.97] | -2.23 [-2.98, -1.50] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.17 [-2.03, +2.36] | +5.22 [+0.60, +9.89] | -2.48 [-4.41, -0.59] | -5.22 [-9.89, -0.60] | -9.59 [-12.20, -7.09] | +3.34 [+2.36, +4.35] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.49 [-2.62, -0.40] | -2.26 [-5.08, +0.59] | -1.43 [-2.43, -0.50] | +2.26 [-0.59, +5.08] | -2.86 [-4.32, -1.47] | +0.19 [-0.29, +0.68] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.25 [-1.94, +1.43] | +1.04 [-2.33, +4.52] | -1.11 [-2.76, +0.56] | -1.04 [-4.52, +2.33] | -7.01 [-9.03, -5.04] | +2.23 [+1.48, +3.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.08 [-2.03, +1.86] | +6.16 [+2.18, +10.19] | -2.82 [-4.59, -1.07] | -6.16 [-10.19, -2.18] | -5.44 [-7.88, -3.12] | +1.79 [+0.88, +2.70] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.74 [-3.43, -0.11] | -1.32 [-4.47, +1.68] | -1.77 [-3.55, -0.04] | +1.32 [-1.68, +4.47] | +1.29 [-0.55, +3.03] | -1.36 [-2.20, -0.53] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.51 [-1.94, +0.93] | +1.98 [-0.68, +4.74] | -1.44 [-2.92, -0.02] | -1.98 [-4.74, +0.68] | -2.86 [-4.59, -1.20] | +0.68 [-0.05, +1.40] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Precision | 687 | 82.82 [80.29, 85.30] | 85.15 [82.66, 87.57] | -2.33 [-4.17, -0.58] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Sensitivity | 130 | 43.85 [36.29, 51.77] | 39.23 [31.75, 47.11] | +4.62 [-0.89, +10.68] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Specificity | 557 | 91.92 [89.77, 93.93] | 95.87 [94.23, 97.38] | -3.95 [-5.68, -2.32] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Precision | 1088 | 84.38 [82.20, 86.49] | 85.48 [83.35, 87.60] | -1.10 [-2.21, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Sensitivity | 207 | 57.00 [50.00, 63.85] | 54.11 [47.06, 61.20] | +2.90 [+0.00, +5.93] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Specificity | 881 | 90.81 [88.86, 92.64] | 92.85 [91.18, 94.42] | -2.04 [-3.17, -1.01] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Precision | 1097 | 83.68 [81.54, 85.81] | 84.96 [82.71, 87.12] | -1.28 [-2.63, +0.09] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Sensitivity | 202 | 51.49 [44.38, 58.80] | 43.56 [36.24, 50.98] | +7.92 [+4.48, +11.88] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Specificity | 895 | 90.95 [89.05, 92.74] | 94.30 [92.75, 95.75] | -3.35 [-4.81, -2.01] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Precision | 1060 | 79.43 [77.05, 81.78] | 80.19 [77.75, 82.52] | -0.75 [-2.79, +1.23] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Sensitivity | 308 | 44.81 [38.69, 51.13] | 63.31 [57.37, 69.23] | -18.51 [-23.49, -13.93] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Specificity | 752 | 93.62 [91.89, 95.24] | 87.10 [84.71, 89.38] | +6.52 [+4.70, +8.41] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Precision | 1136 | 79.14 [76.80, 81.41] | 80.63 [78.33, 82.85] | -1.50 [-2.47, -0.61] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Sensitivity | 334 | 43.71 [37.80, 49.71] | 48.80 [43.09, 54.65] | -5.09 [-7.82, -2.59] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Specificity | 802 | 93.89 [92.20, 95.45] | 93.89 [92.28, 95.41] | +0.00 [-0.75, +0.76] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Precision | 1061 | 79.36 [76.92, 81.76] | 80.49 [78.01, 82.83] | -1.13 [-2.54, +0.28] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Sensitivity | 317 | 45.74 [39.61, 52.09] | 57.10 [50.96, 63.11] | -11.36 [-15.16, -7.76] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Specificity | 744 | 93.68 [91.93, 95.31] | 90.46 [88.22, 92.53] | +3.23 [+2.03, +4.52] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Precision | 1009 | 78.79 [76.27, 81.29] | 79.19 [76.55, 81.70] | -0.40 [-2.23, +1.39] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Sensitivity | 318 | 50.00 [44.08, 56.00] | 61.32 [55.69, 66.89] | -11.32 [-15.23, -7.72] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Specificity | 691 | 92.04 [89.94, 93.99] | 87.41 [84.91, 89.77] | +4.63 [+2.94, +6.47] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Precision | 995 | 80.30 [77.85, 82.64] | 81.11 [78.73, 83.38] | -0.80 [-1.91, +0.30] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Sensitivity | 300 | 53.67 [47.59, 59.75] | 53.67 [47.64, 59.81] | +0.00 [-2.78, +2.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Specificity | 695 | 91.80 [89.69, 93.80] | 92.95 [91.03, 94.77] | -1.15 [-2.22, -0.14] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Precision | 1082 | 79.11 [76.72, 81.49] | 79.85 [77.43, 82.23] | -0.74 [-1.84, +0.37] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Sensitivity | 341 | 50.44 [44.61, 56.42] | 56.60 [50.77, 62.43] | -6.16 [-8.88, -3.68] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Specificity | 741 | 92.31 [90.32, 94.18] | 90.55 [88.33, 92.65] | +1.75 [+0.91, +2.76] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Eligible | 191/395 | 48.35 [43.54, 53.16] | 48.35 [43.54, 53.16] | 0.25 [0.00, 0.76] | 88.61 [85.57, 91.65] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Initially correct | 138/297 | 46.46 [41.41, 51.52] | 46.46 [41.41, 51.52] | 0.34 [0.00, 1.01] | 92.26 [89.23, 94.95] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Eligible | 193/395 | 48.86 [44.05, 53.67] | 48.86 [44.05, 53.67] | 0.25 [0.00, 0.76] | 88.86 [85.82, 91.65] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Initially correct | 142/301 | 47.18 [42.19, 52.16] | 47.18 [42.19, 52.16] | 0.00 [0.00, 0.00] | 92.36 [89.37, 95.02] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Eligible | 118/395 | 29.87 [25.32, 34.43] | 29.87 [25.32, 34.43] | 0.51 [0.00, 1.27] | 90.38 [87.34, 93.16] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Initially correct | 80/298 | 26.85 [22.15, 31.88] | 26.85 [22.15, 31.88] | 0.67 [0.00, 1.68] | 93.62 [90.94, 95.97] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | Eligible | 145/395 | 36.71 [32.41, 41.27] | 37.08 [32.65, 41.58] | 1.27 [0.25, 2.53] | 36.29 [31.98, 40.61] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | Initially correct | 112/275 | 40.73 [35.64, 45.82] | 41.18 [36.13, 46.30] | 1.09 [0.00, 2.55] | 33.45 [30.18, 37.09] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Eligible | 139/395 | 35.19 [30.89, 39.75] | 35.46 [31.04, 39.95] | 3.54 [1.77, 5.57] | 41.88 [37.31, 46.56] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Initially correct | 112/275 | 40.73 [35.64, 45.82] | 41.18 [36.03, 46.32] | 3.27 [1.45, 5.45] | 37.82 [34.18, 41.45] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 395 | -10.89 [-15.19, -6.58] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 395 | +1.01 [-3.04, +5.32] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 395 | +1.52 [-2.78, +5.57] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 395 | +30.38 [+25.32, +35.44] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 395 | -1.52 [-5.32, +2.28] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 395 | +18.48 [+14.18, +23.04] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 395 | +30.89 [+25.82, +35.95] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 395 | -1.01 [-5.06, +3.04] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 395 | +18.99 [+14.43, +23.54] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | drop | 258 | +7.33 [+3.85, +10.74] | +8.00 [+4.72, +11.28] | -0.66 [-2.09, +0.73] | -0.51 [-2.92, +1.98] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | flip | 258 | +15.12 [+8.91, +21.32] | +9.50 [+5.23, +13.76] | +5.62 [+1.94, +9.30] | +5.04 [-1.94, +12.02] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | drop | 395 | +4.73 [+2.03, +7.39] | +5.24 [+2.82, +7.65] | -0.50 [-1.60, +0.56] | -0.45 [-2.38, +1.49] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | flip | 395 | +9.62 [+5.06, +14.68] | +5.70 [+2.53, +8.99] | +3.92 [+1.01, +6.96] | +5.32 [+0.51, +10.38] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | drop | 139 | +10.19 [+5.32, +15.28] | +10.18 [+5.66, +14.90] | +0.01 [-1.94, +1.90] | -0.15 [-3.64, +3.05] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | flip | 139 | +15.11 [+6.47, +23.74] | +8.27 [+2.52, +14.39] | +6.83 [+1.80, +11.87] | +0.72 [-10.79, +12.23] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | drop | 263 | +4.57 [+1.43, +7.80] | +3.76 [+1.31, +6.32] | +0.81 [-1.09, +2.68] | -2.26 [-4.06, -0.51] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | flip | 263 | -2.66 [-8.37, +3.04] | -2.09 [-5.51, +1.33] | -0.57 [-5.13, +4.18] | +5.70 [+0.00, +11.79] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | drop | 395 | +4.51 [+1.91, +7.17] | +4.26 [+2.21, +6.42] | +0.25 [-1.20, +1.68] | -1.63 [-3.08, -0.22] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | flip | 395 | -3.04 [-7.34, +1.27] | -2.28 [-4.68, +0.25] | -0.76 [-4.30, +2.78] | +3.54 [-0.76, +7.85] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | drop | 170 | +6.50 [+2.35, +10.86] | +4.43 [+1.46, +7.55] | +2.07 [-0.40, +4.53] | -2.38 [-4.85, +0.10] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | flip | 170 | -5.88 [-13.53, +2.35] | -3.82 [-8.24, +0.59] | -2.06 [-8.53, +4.41] | +5.29 [-1.76, +12.94] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | drop | 260 | -2.42 [-6.26, +1.28] | +3.38 [+0.57, +6.29] | -5.80 [-8.06, -3.64] | +1.54 [-0.54, +3.63] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | flip | 260 | -2.69 [-9.23, +4.23] | -0.58 [-4.62, +3.46] | -2.12 [-7.31, +3.27] | +1.92 [-4.23, +8.08] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | drop | 395 | -0.33 [-3.26, +2.59] | +3.79 [+1.62, +6.12] | -4.12 [-5.87, -2.47] | +0.88 [-0.72, +2.52] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | flip | 395 | -2.28 [-7.34, +2.78] | -0.89 [-3.80, +2.15] | -1.39 [-5.57, +2.78] | +1.77 [-2.53, +6.08] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | drop | 163 | -2.77 [-8.03, +2.34] | +4.02 [+0.26, +7.99] | -6.78 [-10.05, -3.67] | +3.32 [+0.26, +6.30] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | flip | 163 | -5.52 [-14.72, +4.29] | -1.84 [-7.06, +3.37] | -3.68 [-11.04, +3.99] | +2.45 [-6.13, +11.04] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | drop | 289 | +1.18 [-1.46, +3.78] | +0.46 [-2.06, +2.95] | +0.72 [-0.75, +2.20] | -0.45 [-2.54, +1.59] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | flip | 289 | +4.50 [-0.35, +9.69] | +2.60 [-0.87, +6.23] | +1.90 [-1.73, +5.71] | -1.04 [-5.54, +3.46] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | drop | 395 | +1.79 [-0.59, +4.15] | +0.92 [-1.25, +3.11] | +0.87 [-0.51, +2.23] | -0.11 [-1.86, +1.62] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | flip | 395 | +6.84 [+2.28, +11.39] | +2.03 [-1.14, +5.19] | +4.81 [+1.27, +8.48] | -1.52 [-5.57, +2.53] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | drop | 140 | +0.38 [-2.41, +3.20] | -1.16 [-4.25, +1.80] | +1.53 [-0.33, +3.41] | -2.78 [-5.93, +0.18] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | flip | 140 | +1.43 [-2.86, +5.71] | -1.07 [-4.64, +2.50] | +2.50 [-1.07, +6.07] | -3.57 [-7.86, +0.71] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | drop | 286 | +4.38 [+1.90, +6.77] | +2.17 [+0.40, +3.95] | +2.21 [+0.65, +3.78] | +0.65 [-0.49, +1.89] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | flip | 286 | +6.29 [+1.40, +11.19] | +1.75 [-0.70, +4.20] | +4.55 [+0.87, +8.39] | +4.20 [+0.70, +8.39] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | drop | 395 | +3.27 [+1.22, +5.37] | +1.58 [+0.20, +2.98] | +1.70 [+0.24, +3.14] | +0.38 [-0.54, +1.39] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | flip | 395 | +7.59 [+3.29, +11.90] | +1.01 [-0.89, +3.04] | +6.58 [+2.78, +10.38] | +2.53 [-0.25, +5.82] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | drop | 168 | +3.13 [+1.02, +5.37] | +1.03 [+0.02, +2.37] | +2.09 [+0.35, +3.99] | -0.58 [-1.09, -0.16] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | flip | 168 | +5.36 [+0.60, +10.71] | +0.89 [-0.89, +2.98] | +4.46 [+0.30, +9.23] | -0.60 [-2.38, +1.19] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | drop | 288 | +3.38 [+0.37, +6.53] | +4.84 [+2.41, +7.46] | -1.46 [-2.97, +0.11] | -1.72 [-3.82, +0.31] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | flip | 288 | +5.21 [+0.35, +10.42] | +5.21 [+2.26, +8.33] | +0.00 [-3.65, +3.82] | -0.69 [-4.51, +3.12] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | drop | 395 | +3.25 [+0.75, +5.84] | +3.93 [+1.97, +5.98] | -0.68 [-2.04, +0.75] | -1.46 [-3.13, +0.17] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | flip | 395 | +2.03 [-2.78, +6.84] | +3.80 [+1.14, +6.71] | -1.77 [-5.70, +2.03] | +0.00 [-3.54, +3.54] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | drop | 158 | +4.27 [+0.98, +7.73] | +4.11 [+1.67, +6.77] | +0.16 [-1.73, +2.04] | +0.08 [-2.30, +2.47] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | flip | 158 | +5.06 [-0.63, +10.78] | +4.11 [+1.58, +6.96] | +0.95 [-3.80, +6.01] | +0.63 [-3.16, +4.43] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | drop | 292 | -1.73 [-4.26, +0.75] | -2.90 [-5.02, -0.87] | +1.17 [-0.20, +2.58] | -0.19 [-1.77, +1.38] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | flip | 292 | +1.03 [-3.77, +5.82] | -1.20 [-4.11, +1.54] | +2.23 [-1.71, +6.16] | -1.03 [-4.79, +2.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | drop | 395 | -0.36 [-2.53, +1.79] | -1.48 [-3.28, +0.29] | +1.11 [-0.19, +2.44] | -0.16 [-1.55, +1.24] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | flip | 395 | +3.80 [-0.76, +8.35] | -0.89 [-3.16, +1.39] | +4.68 [+0.76, +8.48] | -1.27 [-4.81, +2.03] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | drop | 144 | -3.03 [-6.20, +0.03] | -3.72 [-6.49, -1.16] | +0.69 [-1.24, +2.73] | -2.51 [-4.66, -0.55] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | flip | 144 | -3.47 [-8.33, +1.39] | -4.86 [-8.33, -1.74] | +1.39 [-2.43, +5.21] | -2.78 [-6.94, +0.69] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | drop | 290 | +1.20 [-1.29, +3.67] | -1.75 [-3.87, +0.33] | +2.95 [+1.62, +4.30] | -0.21 [-1.75, +1.29] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | flip | 290 | +2.76 [-2.41, +7.93] | -1.38 [-4.31, +1.38] | +4.14 [-0.17, +8.45] | +0.00 [-3.79, +4.14] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | drop | 395 | +1.11 [-1.02, +3.20] | -0.94 [-2.61, +0.70] | +2.05 [+0.74, +3.38] | -0.29 [-1.53, +0.99] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | flip | 395 | +4.56 [+0.00, +9.11] | -1.77 [-4.18, +0.51] | +6.33 [+2.41, +10.25] | +0.51 [-3.04, +4.05] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | drop | 159 | -0.49 [-3.35, +2.29] | -2.75 [-5.30, -0.38] | +2.26 [+0.71, +3.75] | -0.61 [-2.28, +1.04] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | flip | 159 | +0.63 [-5.03, +6.29] | -2.52 [-6.29, +0.94] | +3.14 [-1.26, +7.86] | -1.26 [-3.77, +1.26] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | drop | 292 | -0.13 [-2.81, +2.68] | -1.62 [-3.65, +0.34] | +1.49 [-0.54, +3.56] | +1.65 [+0.14, +3.33] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | flip | 292 | +2.05 [-2.74, +7.19] | -1.71 [-4.11, +0.51] | +3.77 [-0.51, +8.22] | +0.68 [-2.05, +3.42] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | drop | 395 | +1.09 [-1.22, +3.48] | -0.91 [-2.51, +0.64] | +2.00 [+0.32, +3.80] | +1.71 [+0.43, +3.11] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | flip | 395 | -1.01 [-5.82, +3.54] | -2.03 [-4.18, +0.00] | +1.01 [-3.16, +5.06] | +1.01 [-1.27, +3.54] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | drop | 164 | +0.98 [-2.48, +4.52] | -2.03 [-4.81, +0.63] | +3.01 [+0.45, +5.65] | +1.59 [-0.34, +3.71] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | flip | 164 | +1.22 [-4.27, +7.32] | -2.44 [-5.79, +0.61] | +3.66 [-0.91, +8.54] | +1.22 [-1.83, +4.27] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | drop | 258 | +4.22 [+1.19, +7.21] | +5.14 [+2.13, +8.10] | -3.52 [-5.78, -1.36] | -3.11 [-5.39, -0.91] | -0.92 [-2.78, +0.94] | -0.41 [-2.30, +1.43] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | flip | 258 | +12.02 [+6.98, +17.44] | +3.88 [-0.39, +8.14] | +0.00 [-3.10, +3.10] | -3.10 [-6.59, +0.39] | +8.14 [+2.33, +13.95] | +3.10 [-1.16, +7.36] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | drop | 395 | +2.60 [+0.13, +5.08] | +3.33 [+0.98, +5.65] | -2.41 [-4.24, -0.59] | -2.14 [-4.11, -0.19] | -0.73 [-2.24, +0.76] | -0.28 [-1.71, +1.12] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | flip | 395 | +8.86 [+5.06, +12.91] | +2.28 [-1.01, +5.57] | +0.51 [-2.28, +3.29] | -0.76 [-3.80, +2.28] | +6.58 [+2.28, +10.89] | +1.27 [-2.28, +4.81] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | drop | 139 | +5.82 [+1.48, +10.13] | +5.88 [+1.82, +10.17] | -4.29 [-7.32, -1.43] | -4.38 [-7.55, -1.39] | -0.06 [-2.70, +2.53] | +0.08 [-2.38, +2.60] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | flip | 139 | +11.51 [+4.32, +18.71] | +4.32 [-1.44, +10.07] | +2.88 [-0.72, +6.47] | -3.60 [-8.63, +0.72] | +7.19 [-1.44, +15.83] | +6.47 [+0.00, +13.67] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | drop | 263 | +3.86 [+0.91, +6.87] | +4.19 [+1.33, +7.14] | +1.23 [-1.62, +4.11] | -0.70 [-3.72, +2.36] | -0.33 [-2.36, +1.64] | +1.94 [-0.23, +4.07] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | flip | 263 | +11.79 [+6.84, +16.73] | +9.51 [+4.94, +14.07] | +11.03 [+6.46, +15.59] | +14.45 [+9.51, +19.39] | +2.28 [-3.42, +7.98] | -3.42 [-8.37, +1.90] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | drop | 395 | +2.60 [+0.13, +5.08] | +3.16 [+0.88, +5.46] | -0.85 [-3.21, +1.51] | -1.91 [-4.38, +0.57] | -0.56 [-2.11, +0.93] | +1.06 [-0.63, +2.75] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | flip | 395 | +8.86 [+5.06, +12.91] | +7.85 [+4.30, +11.39] | +9.37 [+5.82, +13.16] | +11.90 [+8.10, +15.70] | +1.01 [-3.29, +5.32] | -2.53 [-6.58, +1.52] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | drop | 170 | +5.61 [+1.68, +9.56] | +4.74 [+0.98, +8.62] | +2.38 [-1.37, +6.28] | -0.88 [-5.17, +3.33] | +0.88 [-1.72, +3.48] | +3.26 [+0.36, +6.18] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | flip | 170 | +12.35 [+5.88, +19.41] | +11.76 [+6.47, +17.65] | +13.53 [+7.06, +20.00] | +18.24 [+11.18, +25.29] | +0.59 [-7.06, +8.24] | -4.71 [-12.35, +2.94] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | drop | 260 | +3.77 [+0.74, +6.78] | +8.80 [+5.36, +12.30] | -0.39 [-3.24, +2.53] | +6.19 [+2.62, +9.79] | -5.03 [-7.34, -2.76] | -6.58 [-9.25, -4.06] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | flip | 260 | +11.54 [+6.54, +16.92] | +12.69 [+7.69, +17.69] | +11.15 [+6.54, +15.77] | +14.23 [+9.23, +19.23] | -1.15 [-7.31, +5.00] | -3.08 [-9.23, +3.08] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | drop | 395 | +2.60 [+0.13, +5.08] | +6.28 [+3.63, +9.00] | -1.64 [-3.97, +0.68] | +2.93 [+0.18, +5.69] | -3.68 [-5.51, -1.97] | -4.56 [-6.55, -2.62] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | flip | 395 | +8.86 [+5.06, +12.91] | +9.37 [+5.57, +13.16] | +8.86 [+5.06, +12.41] | +11.14 [+7.59, +14.94] | -0.51 [-5.06, +4.30] | -2.28 [-6.84, +2.28] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | drop | 163 | +5.62 [+1.45, +9.67] | +10.74 [+6.11, +15.49] | -0.05 [-4.09, +3.96] | +8.39 [+3.38, +13.34] | -5.12 [-8.48, -1.98] | -8.44 [-12.21, -4.72] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | flip | 163 | +12.88 [+6.13, +19.63] | +15.34 [+8.59, +22.09] | +13.50 [+6.75, +20.25] | +18.40 [+11.66, +25.15] | -2.45 [-10.43, +6.13] | -4.91 [-13.50, +4.29] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | drop | 289 | +0.90 [-1.35, +3.22] | +0.40 [-1.62, +2.49] | +0.67 [-2.32, +3.67] | -0.28 [-2.52, +1.98] | +0.50 [-0.94, +1.94] | +0.95 [-1.12, +3.10] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | flip | 289 | +3.81 [+0.35, +7.61] | +2.42 [-1.04, +5.88] | +1.73 [-2.42, +5.88] | -0.69 [-4.50, +2.78] | +1.38 [-2.42, +5.54] | +2.42 [-2.42, +7.27] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | drop | 395 | +1.58 [-0.60, +3.83] | +0.77 [-1.05, +2.65] | +0.72 [-1.94, +3.39] | -0.21 [-2.20, +1.80] | +0.81 [-0.59, +2.15] | +0.93 [-0.90, +2.77] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | flip | 395 | +6.08 [+2.53, +9.62] | +2.03 [-1.52, +5.57] | +4.81 [+0.76, +8.86] | -0.76 [-4.31, +2.78] | +4.05 [+0.25, +8.10] | +5.57 [+1.27, +9.87] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | drop | 140 | +0.77 [-2.15, +3.82] | +0.62 [-1.58, +3.08] | +3.31 [-1.16, +7.89] | +0.39 [-1.98, +3.08] | +0.14 [-1.34, +1.60] | +2.92 [-0.09, +6.13] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | flip | 140 | +5.00 [+1.43, +9.29] | +4.29 [+0.71, +7.86] | +7.86 [+2.14, +13.57] | +3.57 [+0.00, +7.86] | +0.71 [-2.14, +3.57] | +4.29 [-0.71, +9.29] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | drop | 286 | +1.48 [-1.01, +3.89] | -1.06 [-3.03, +0.86] | -1.02 [-3.48, +1.46] | -2.90 [-5.05, -0.83] | +2.53 [+0.87, +4.21] | +1.88 [+0.19, +3.61] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | flip | 286 | +4.90 [+1.05, +8.74] | -1.75 [-4.90, +1.05] | +1.05 [-2.80, +4.90] | -1.40 [-4.90, +2.10] | +6.64 [+2.80, +10.84] | +2.45 [-1.75, +6.99] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | drop | 395 | +1.58 [-0.60, +3.83] | -0.31 [-1.95, +1.39] | -0.19 [-2.48, +2.10] | -1.69 [-3.54, +0.15] | +1.89 [+0.35, +3.41] | +1.51 [-0.04, +3.03] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | flip | 395 | +6.08 [+2.53, +9.62] | -1.77 [-4.56, +1.01] | +3.80 [+0.00, +7.59] | -1.52 [-4.56, +1.52] | +7.85 [+3.80, +11.90] | +5.32 [+1.27, +9.62] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | drop | 168 | +0.29 [-2.78, +3.36] | -1.52 [-3.92, +0.88] | -0.46 [-3.48, +2.57] | -2.84 [-5.17, -0.54] | +1.80 [+0.04, +3.69] | +2.38 [+0.62, +4.29] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | flip | 168 | +4.17 [+0.00, +8.93] | +0.00 [-3.57, +3.57] | +3.57 [-0.60, +7.74] | -1.19 [-5.36, +2.98] | +4.17 [+0.00, +8.93] | +4.76 [+0.60, +9.52] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | drop | 288 | +1.82 [-0.60, +4.34] | +4.15 [+1.43, +6.83] | -2.16 [-4.82, +0.44] | -1.56 [-4.58, +1.41] | -2.32 [-3.82, -0.77] | -0.60 [-2.71, +1.58] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | flip | 288 | +4.17 [+0.69, +7.99] | +4.51 [+1.04, +8.33] | -0.69 [-4.51, +3.12] | -1.04 [-5.21, +3.12] | -0.35 [-4.17, +3.82] | +0.35 [-4.17, +4.86] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | drop | 395 | +1.58 [-0.60, +3.83] | +2.99 [+0.54, +5.50] | -1.61 [-4.04, +0.82] | -1.66 [-4.38, +1.02] | -1.41 [-2.85, +0.08] | +0.05 [-1.67, +1.83] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | flip | 395 | +6.08 [+2.53, +9.62] | +7.85 [+4.05, +11.90] | +2.28 [-1.27, +6.08] | +4.05 [+0.00, +8.10] | -1.77 [-6.08, +2.28] | -1.77 [-6.08, +2.28] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | drop | 158 | +1.26 [-1.76, +4.48] | +1.06 [-2.10, +4.29] | -2.89 [-6.22, +0.28] | -3.01 [-6.69, +0.66] | +0.20 [-1.68, +2.16] | +0.12 [-2.36, +2.61] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | flip | 158 | +4.43 [+0.00, +8.86] | +3.16 [-1.27, +7.59] | +0.00 [-4.43, +4.43] | -0.63 [-5.70, +4.43] | +1.27 [-3.80, +6.33] | +0.63 [-5.06, +6.33] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | drop | 292 | -2.05 [-4.75, +0.57] | -3.13 [-5.32, -0.94] | +0.94 [-1.67, +3.65] | -0.32 [-2.54, +1.96] | +1.07 [-0.53, +2.66] | +1.26 [-0.31, +2.91] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | flip | 292 | +0.34 [-3.42, +4.11] | -1.37 [-4.79, +2.05] | +2.05 [-2.05, +6.16] | -0.68 [-4.45, +3.08] | +1.71 [-2.40, +5.82] | +2.74 [-1.71, +7.53] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | drop | 395 | -0.58 [-3.03, +1.86] | -1.61 [-3.58, +0.34] | +0.98 [-1.38, +3.34] | -0.21 [-2.20, +1.80] | +1.03 [-0.40, +2.48] | +1.19 [-0.35, +2.72] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | flip | 395 | +3.04 [-0.76, +6.84] | -1.01 [-4.81, +2.78] | +4.56 [+0.76, +8.61] | -0.76 [-4.31, +2.78] | +4.05 [-0.25, +8.10] | +5.32 [+1.01, +9.62] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | drop | 144 | -2.63 [-6.12, +0.93] | -2.06 [-4.51, +0.40] | +2.35 [-1.54, +6.32] | +0.40 [-1.96, +3.00] | -0.57 [-2.61, +1.57] | +1.94 [-0.36, +4.39] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | flip | 144 | +0.00 [-4.17, +4.17] | +0.00 [-3.47, +3.47] | +6.25 [+1.39, +11.81] | +3.47 [+0.00, +7.64] | +0.00 [-4.17, +4.17] | +2.78 [-1.39, +7.64] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | drop | 290 | -1.80 [-4.52, +0.84] | -4.64 [-7.07, -2.25] | +0.06 [-2.26, +2.35] | -2.99 [-5.12, -0.89] | +2.84 [+1.29, +4.44] | +3.06 [+1.59, +4.55] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | flip | 290 | +1.03 [-3.10, +5.17] | -3.10 [-6.90, +0.69] | +2.41 [-1.38, +6.21] | -1.72 [-5.17, +1.72] | +4.14 [-0.69, +8.97] | +4.14 [-0.34, +8.62] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | drop | 395 | -0.58 [-3.03, +1.86] | -2.48 [-4.58, -0.47] | +0.50 [-1.69, +2.71] | -1.69 [-3.54, +0.15] | +1.91 [+0.43, +3.38] | +2.19 [+0.75, +3.64] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | flip | 395 | +3.04 [-0.76, +6.84] | -3.54 [-7.09, -0.25] | +4.56 [+0.76, +8.35] | -1.52 [-4.56, +1.52] | +6.58 [+2.03, +11.14] | +6.08 [+2.03, +10.13] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | drop | 159 | -2.87 [-6.64, +0.80] | -4.82 [-7.90, -1.91] | +0.18 [-2.74, +3.20] | -2.38 [-4.65, -0.11] | +1.95 [+0.18, +3.78] | +2.56 [+0.91, +4.23] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | flip | 159 | +0.00 [-5.03, +5.03] | -2.52 [-6.92, +1.89] | +3.14 [-1.26, +7.55] | -0.63 [-4.40, +3.14] | +2.52 [-1.89, +7.55] | +3.77 [-0.63, +8.81] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | drop | 292 | -1.08 [-3.81, +1.62] | -3.40 [-7.04, +0.06] | -0.28 [-2.64, +2.01] | -0.95 [-3.99, +2.01] | +2.31 [+0.02, +4.73] | +0.66 [-1.34, +2.69] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | flip | 292 | +1.71 [-2.40, +6.16] | -2.40 [-7.19, +2.40] | +3.08 [-0.68, +6.85] | -0.34 [-4.45, +3.77] | +4.11 [-0.68, +8.90] | +3.42 [-0.68, +7.88] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | drop | 395 | -0.58 [-3.03, +1.86] | -3.44 [-6.49, -0.52] | -0.52 [-2.72, +1.66] | -1.66 [-4.38, +1.02] | +2.86 [+0.93, +4.92] | +1.15 [-0.56, +2.94] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | flip | 395 | +3.04 [-0.76, +6.84] | +1.52 [-2.78, +5.82] | +4.56 [+1.01, +8.10] | +4.05 [+0.00, +8.10] | +1.52 [-2.78, +5.82] | +0.51 [-3.80, +4.56] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | drop | 164 | -1.78 [-5.56, +1.89] | -5.59 [-10.63, -0.81] | -0.54 [-3.49, +2.30] | -2.76 [-6.59, +0.79] | +3.81 [+0.84, +6.94] | +2.22 [-0.26, +4.78] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | flip | 164 | +0.00 [-4.88, +4.88] | -4.27 [-10.37, +1.83] | +1.83 [-1.83, +6.10] | -1.22 [-6.71, +4.27] | +4.27 [-0.61, +9.76] | +3.05 [-1.83, +7.93] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | drop | 258 | +7.33 [+3.85, +10.74] | +7.33 [+3.85, +10.74] | +0.00 | includes zero |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | flip | 258 | +15.12 [+8.91, +21.32] | +15.12 [+8.91, +21.32] | +0.00 | above zero |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | drop | 263 | +4.57 [+1.43, +7.80] | +4.57 [+1.43, +7.80] | +0.00 | includes zero |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | flip | 263 | -2.66 [-8.37, +3.04] | -2.66 [-8.37, +3.04] | +0.00 | includes zero |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | drop | 260 | -2.42 [-6.26, +1.28] | -2.42 [-6.26, +1.28] | +0.00 | below zero |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | flip | 260 | -2.69 [-9.23, +4.23] | -2.69 [-9.23, +4.23] | +0.00 | includes zero |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | drop | 289 | +1.09 [-1.57, +3.68] | +1.18 [-1.46, +3.78] | +0.09 | includes zero |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | flip | 289 | +4.15 [-0.69, +9.00] | +4.50 [-0.35, +9.69] | +0.35 | includes zero |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | drop | 286 | +4.47 [+2.00, +6.87] | +4.38 [+1.90, +6.77] | -0.10 | above zero |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | flip | 286 | +5.94 [+1.40, +10.84] | +6.29 [+1.40, +11.19] | +0.35 | above zero |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | drop | 288 | +3.38 [+0.37, +6.53] | +3.38 [+0.37, +6.53] | +0.00 | includes zero |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | flip | 288 | +5.21 [+0.35, +10.42] | +5.21 [+0.35, +10.42] | +0.00 | includes zero |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | drop | 292 | -1.81 [-4.32, +0.67] | -1.73 [-4.26, +0.75] | +0.08 | includes zero |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | flip | 292 | +0.68 [-4.11, +5.48] | +1.03 [-3.77, +5.82] | +0.34 | includes zero |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | drop | 290 | +1.29 [-1.18, +3.76] | +1.20 [-1.29, +3.67] | -0.10 | above zero |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | flip | 290 | +2.41 [-2.76, +7.59] | +2.76 [-2.41, +7.93] | +0.34 | includes zero |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | drop | 292 | -0.13 [-2.81, +2.68] | -0.13 [-2.81, +2.68] | +0.00 | includes zero |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | flip | 292 | +2.05 [-2.74, +7.19] | +2.05 [-2.74, +7.19] | +0.00 | includes zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 395 | 1185 | 9 | 8 | 0 | 0.6245403289794922 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 395 | 1185 | 5 | 8 | 0 | 0.49996376037597656 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Process / binding | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0.000 / 0.000 | 6 | 0 | 15 | 127 | 2.5912 | 322 | 863 | 0.8152 | 2.1848 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0.250 / 0.000 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0.250 / 0.015 | 3 | 0 | 11 | 162 | 1.9446 | 209 | 976 | 0.5291 | 2.4709 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0.250 / 0.025 | 3 | 0 | 11 | 124 | 2.6340 | 245 | 940 | 0.6203 | 2.3797 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0.250 / 0.045 | 4 | 0 | 12 | 177 | 2.5255 | 279 | 906 | 0.7063 | 2.2937 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0.000 / 0.000 | 6 | 0 | 12 | 241 | 1.7498 | 221 | 964 | 0.5595 | 2.4405 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0.250 / 0.000 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0.125 / 0.000 | 4 | 0 | 8 | 195 | 2.1130 | 235 | 950 | 0.5949 | 2.4051 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0.125 / 0.025 | 3 | 0 | 5 | 307 | 1.0515 | 162 | 1023 | 0.4101 | 2.5899 |

| Policy | Process / binding | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0.000 / 0.000 | — | 1185 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 17.97 [14.43, 21.77] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0.250 / 0.000 | — | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0.250 / 0.015 | 190/694 (27.38%) | 1185 | 78.99 [76.71, 81.18] | 74.16 [68.26, 79.82] | 80.02 [77.49, 82.50] | 48.35 [43.54, 53.16] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0.250 / 0.025 | 190/692 (27.46%) | 1185 | 78.73 [76.37, 81.01] | 75.10 [69.57, 80.28] | 79.68 [77.05, 82.22] | 48.86 [44.05, 53.67] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0.250 / 0.045 | 190/714 (26.61%) | 1185 | 79.24 [76.79, 81.52] | 73.12 [67.82, 78.21] | 81.13 [78.53, 83.66] | 29.87 [25.32, 34.43] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0.000 / 0.000 | — | 1185 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 47.59 [43.04, 52.15] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0.250 / 0.000 | — | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0.125 / 0.000 | 271/964 (28.11%) | 1185 | 82.62 [80.42, 84.73] | 56.60 [50.21, 62.98] | 89.05 [86.96, 91.06] | 36.71 [32.41, 41.27] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0.125 / 0.025 | 271/966 (28.05%) | 1185 | 83.97 [81.77, 86.16] | 63.58 [56.25, 70.81] | 87.19 [85.02, 89.32] | 35.19 [30.89, 39.75] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. The calibration recipe is frozen within each backbone.

### Decoder and source comparisons with all three controls

| Policy | Process / binding | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0.250 / 0.015 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 289 | +0.72 [-0.75, +2.20] | +0.46 [-2.06, +2.95] | +1.90 [-1.73, +5.71] | +2.60 [-0.87, +6.23] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0.250 / 0.015 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 286 | +2.21 [+0.65, +3.78] | +2.17 [+0.40, +3.95] | +4.55 [+0.87, +8.39] | +1.75 [-0.70, +4.20] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0.250 / 0.015 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 288 | -1.46 [-2.97, +0.11] | +4.84 [+2.41, +7.46] | +0.00 [-3.65, +3.82] | +5.21 [+2.26, +8.33] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0.250 / 0.025 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 292 | +1.17 [-0.20, +2.58] | -2.90 [-5.02, -0.87] | +2.23 [-1.71, +6.16] | -1.20 [-4.11, +1.54] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0.250 / 0.025 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 290 | +2.95 [+1.62, +4.30] | -1.75 [-3.87, +0.33] | +4.14 [-0.17, +8.45] | -1.38 [-4.31, +1.38] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0.250 / 0.025 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 292 | +1.49 [-0.54, +3.56] | -1.62 [-3.65, +0.34] | +3.77 [-0.51, +8.22] | -1.71 [-4.11, +0.51] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0.125 / 0.000 | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 258 | -0.66 [-2.09, +0.73] | +8.00 [+4.72, +11.28] | +5.62 [+1.94, +9.30] | +9.50 [+5.23, +13.76] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0.125 / 0.000 | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 263 | +0.81 [-1.09, +2.68] | +3.76 [+1.31, +6.32] | -0.57 [-5.13, +4.18] | -2.09 [-5.51, +1.33] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0.125 / 0.000 | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 260 | -5.80 [-8.06, -3.64] | +3.38 [+0.57, +6.29] | -2.12 [-7.31, +3.27] | -0.58 [-4.62, +3.46] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The TASK-027 reference source is f9d743a637a6148207794ab9c02128c9cba1b38f3ae829a3f952013f1d65912d.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 216 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 5.551e-17. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. All nine policies use seed 2027. These intervals quantify case variability conditional on training.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence b6095795591f06dee43adb2ea8911b32aca24d76a710a2efdcaf9fab8f1c65b4. Independent calculation e92d6c2f61c071e50a607ba55b7e2ea5fad4aed40555c7a019011b652adb09fc. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | b71430456ed9455fad60106d067a16c95f6bb51f992d246a1999a44372420fe2 |
| assignments.json | 5abb5733b7e1f64c7a86b2ac7ed19ff13f1fb0e64f11045ec19342c806fd0b75 |
| design.json | f18b912d4da3b99378129e1c5e0364c4d4e9b60b8a4a50e31c304905fd33df03 |
| text.json | c90acd6d73afcc44318365a3c4613935424599d6582e7199763c4ad4838bbb1a |
| grid.json | 2640b24e03a1598b147954e9d3869e91c915d60d4c143cbe04265083fcc43d1d |
| visual.json | a5ee31ef59aa2ed5ac268a14671c2b500f499d912b2086b76c2f6e6dcb6b3799 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 74357c19a5ec70287fce439150718e03b580a8eb206618eef05e3b4e994ffd6b | fa513920dab68c58bab9349ab56458f295232b0bf5312e676a20ca84ced6537d |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 6cb6976dbe9cd2c809a6f15c367ba87e4105242f0567c504c88369f41cfff2bb | fff5d06c3ddc0139bc4d2e5eb082ebbaf97e2a83b7bc778faf7ba288b090656b |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 9a37762f281f3f1f354cf263bec532f437ada1f4802f147f197ff811475a381d | f977b80332a6bd7fae5e4874999d861bc6cdd9bade4845444787035fbc0c1d37 |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | e31fa61c9647f341af068f755f11692257bfb986f7057646e1b70ee1e9c6e560 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 26d9fff7b368642f1bdb8a34e67b21d9406b3622c49b5c4e0651b79e8e6d1d19 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 2299fbfd8a59701378657c6378ce1bc3d8a9b3937c4b03f762f5bf16b14feaf8 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 5b99bf6377f83a217fbaf6080eba32e667c71f0dddb784bcc1bb371e87bbe7ae | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | a80dfc4771dabb5e4acaa126b7118a7339eae86afbb1aae637fd5935925c30dc | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | 0732f16678ed1de4644bb5fba0554415d07582b0f25c3ad0520782d93b0ad87b |
| replay_effects | b1fb9a5c9fa4ff661c879545b139c919fb721bb2633488abb352a88f94b857c8 |
| signed_effects | 54628f93f2af275c609a2a9b1d05acc61f87953cc7e868cf3438f9e3a067882b |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | All | 258 | -0.66 [-2.09, 0.73] | 8.00 [4.72, 11.28] | 7.33 [3.85, 10.74] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | Absent injection | 203 | -0.59 [-2.31, 1.08] | 10.40 [6.64, 14.25] | 9.82 [5.69, 13.91] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | Present erasure | 21 | -0.46 [-2.46, 1.34] | -6.33 [-9.29, -3.38] | -6.79 [-11.53, -2.22] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | common_correct | Mixed | 34 | -1.24 [-3.97, 1.24] | 2.47 [-0.02, 5.34] | 1.23 [-1.67, 4.86] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | All | 395 | -0.50 [-1.60, 0.56] | 5.24 [2.82, 7.65] | 4.73 [2.03, 7.39] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | Absent injection | 301 | -0.39 [-1.73, 0.94] | 7.31 [4.37, 10.23] | 6.92 [3.64, 10.19] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | Present erasure | 34 | -0.77 [-3.30, 1.21] | -6.82 [-12.16, -2.59] | -7.59 [-14.96, -2.08] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_eligible | Mixed | 60 | -0.91 [-2.64, 0.68] | 1.65 [-0.87, 3.83] | 0.74 [-2.58, 3.58] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | All | 139 | 0.01 [-1.94, 1.90] | 10.18 [5.66, 14.90] | 10.19 [5.32, 15.28] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | Absent injection | 133 | -0.01 [-2.05, 1.97] | 10.61 [5.92, 15.55] | 10.61 [5.53, 15.87] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | Present erasure | 6 | 0.36 [-0.04, 1.10] | 0.66 [0.01, 1.91] | 1.02 [-0.00, 3.01] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | concordant | Mixed | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | All | 263 | 0.81 [-1.09, 2.68] | 3.76 [1.31, 6.32] | 4.57 [1.43, 7.80] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | Absent injection | 224 | 1.38 [-0.70, 3.50] | 4.34 [1.69, 7.17] | 5.71 [2.06, 9.48] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | Present erasure | 5 | 0.09 [0.04, 0.18] | 0.01 [0.00, 0.02] | 0.10 [0.04, 0.18] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | common_correct | Mixed | 34 | -2.84 [-9.06, 1.15] | 0.53 [-8.27, 8.45] | -2.32 [-10.26, 2.90] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | All | 395 | 0.25 [-1.20, 1.68] | 4.26 [2.21, 6.42] | 4.51 [1.91, 7.17] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | Absent injection | 334 | 0.54 [-1.07, 2.16] | 4.79 [2.51, 7.12] | 5.33 [2.35, 8.39] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | Present erasure | 7 | 0.26 [0.03, 0.64] | 0.00 [0.00, 0.01] | 0.26 [0.04, 0.64] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_eligible | Mixed | 54 | -1.54 [-5.44, 1.12] | 1.53 [-4.53, 7.14] | -0.01 [-5.58, 4.89] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | All | 170 | 2.07 [-0.40, 4.53] | 4.43 [1.46, 7.55] | 6.50 [2.35, 10.86] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | Absent injection | 168 | 2.09 [-0.40, 4.58] | 4.48 [1.49, 7.70] | 6.57 [2.43, 10.97] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | Present erasure | 1 | 0.03 | 0.03 | 0.06 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | concordant | Mixed | 1 | 0.00 | 0.02 | 0.02 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | All | 260 | -5.80 [-8.06, -3.64] | 3.38 [0.57, 6.29] | -2.42 [-6.26, 1.28] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | Absent injection | 221 | -6.38 [-9.00, -3.89] | 3.81 [0.56, 7.11] | -2.58 [-6.97, 1.68] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | Present erasure | 4 | 0.06 [-0.00, 0.16] | 0.02 [0.00, 0.04] | 0.08 [-0.00, 0.19] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | common_correct | Mixed | 35 | -2.82 [-6.65, -0.26] | 1.09 [-5.41, 7.20] | -1.73 [-8.66, 4.16] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | All | 395 | -4.12 [-5.87, -2.47] | 3.79 [1.62, 6.12] | -0.33 [-3.26, 2.59] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | Absent injection | 334 | -4.44 [-6.39, -2.55] | 4.17 [1.58, 6.79] | -0.27 [-3.59, 3.01] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | Present erasure | 5 | 0.05 [0.00, 0.13] | 0.02 [0.00, 0.03] | 0.06 [0.00, 0.16] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_eligible | Mixed | 56 | -2.60 [-5.26, -0.60] | 1.87 [-2.54, 6.40] | -0.73 [-5.16, 3.44] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | All | 163 | -6.78 [-10.05, -3.67] | 4.02 [0.26, 7.99] | -2.77 [-8.03, 2.34] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | Absent injection | 162 | -6.82 [-10.03, -3.71] | 4.04 [0.28, 7.94] | -2.78 [-8.01, 2.37] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | Present erasure | 1 | 0.03 | 0.03 | 0.06 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | concordant | Mixed | 0 | — | — | — |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | All | 289 | 0.72 [-0.75, 2.20] | 0.46 [-2.06, 2.95] | 1.18 [-1.46, 3.78] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Absent injection | 160 | 2.03 [0.16, 3.91] | -0.13 [-3.26, 2.88] | 1.90 [-1.14, 4.94] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Present erasure | 64 | -2.54 [-5.62, 0.35] | 1.16 [-2.31, 3.84] | -1.39 [-6.56, 3.14] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Mixed | 65 | 0.72 [-2.39, 3.79] | 1.22 [-6.62, 9.21] | 1.94 [-5.38, 9.31] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | All | 395 | 0.87 [-0.51, 2.23] | 0.92 [-1.25, 3.11] | 1.79 [-0.59, 4.15] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Absent injection | 216 | 2.35 [0.47, 4.30] | -0.49 [-2.92, 1.95] | 1.86 [-0.96, 4.70] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Present erasure | 85 | -3.20 [-5.64, -0.76] | -0.28 [-3.35, 2.49] | -3.48 [-7.78, 0.64] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Mixed | 94 | 1.15 [-1.28, 3.55] | 5.25 [-0.60, 11.32] | 6.41 [0.80, 12.05] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | All | 140 | 1.53 [-0.33, 3.41] | -1.16 [-4.25, 1.80] | 0.38 [-2.41, 3.20] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Absent injection | 118 | 2.05 [0.01, 4.16] | -1.17 [-4.86, 2.35] | 0.88 [-2.29, 4.14] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Present erasure | 20 | -1.99 [-2.67, -0.71] | 0.14 [0.05, 0.25] | -1.85 [-2.58, -0.54] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Mixed | 2 | 6.14 [6.14, 6.14] | -13.51 [-13.51, -13.51] | -7.38 [-7.38, -7.38] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | All | 286 | 2.21 [0.65, 3.78] | 2.17 [0.40, 3.95] | 4.38 [1.90, 6.77] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Absent injection | 206 | 2.93 [1.05, 4.84] | 1.42 [0.40, 2.60] | 4.34 [2.17, 6.56] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Present erasure | 61 | -0.74 [-3.60, 2.17] | 1.61 [-2.63, 5.61] | 0.87 [-4.93, 6.55] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Mixed | 19 | 3.87 [-0.47, 8.46] | 12.09 [-5.54, 28.30] | 15.96 [-2.66, 32.77] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | All | 395 | 1.70 [0.24, 3.14] | 1.58 [0.20, 2.98] | 3.27 [1.22, 5.37] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Absent injection | 280 | 2.78 [1.02, 4.52] | 0.91 [-0.03, 1.98] | 3.70 [1.61, 5.76] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Present erasure | 81 | -2.11 [-4.94, 0.67] | 1.25 [-1.88, 4.28] | -0.86 [-5.64, 3.69] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Mixed | 34 | 1.79 [-2.85, 6.07] | 7.82 [-2.53, 18.39] | 9.61 [-1.33, 20.74] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | All | 168 | 2.09 [0.35, 3.99] | 1.03 [0.02, 2.37] | 3.13 [1.02, 5.37] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Absent injection | 145 | 2.35 [0.42, 4.40] | 0.82 [-0.10, 2.15] | 3.17 [0.98, 5.51] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Present erasure | 22 | 0.48 [-1.00, 2.62] | 2.47 [0.00, 7.40] | 2.95 [-0.99, 10.05] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Mixed | 1 | 0.00 | -0.02 | -0.02 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | All | 288 | -1.46 [-2.97, 0.11] | 4.84 [2.41, 7.46] | 3.38 [0.37, 6.53] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Absent injection | 191 | -0.60 [-2.19, 1.03] | 4.57 [2.09, 7.23] | 3.98 [1.06, 7.11] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Present erasure | 65 | -3.89 [-8.31, 0.50] | 4.75 [-0.06, 9.29] | 0.86 [-6.48, 8.21] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Mixed | 32 | -1.72 [-5.45, 2.10] | 6.62 [-6.15, 20.37] | 4.90 [-8.60, 19.27] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | All | 395 | -0.68 [-2.04, 0.75] | 3.93 [1.97, 5.98] | 3.25 [0.75, 5.84] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Absent injection | 256 | -0.83 [-2.48, 0.80] | 3.05 [1.11, 5.17] | 2.22 [-0.29, 4.83] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Present erasure | 86 | -1.72 [-5.36, 1.96] | 2.88 [-0.88, 6.45] | 1.16 [-4.80, 7.05] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Mixed | 53 | 1.76 [-1.36, 5.01] | 9.85 [1.52, 18.92] | 11.61 [2.32, 21.53] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | All | 158 | 0.16 [-1.73, 2.04] | 4.11 [1.67, 6.77] | 4.27 [0.98, 7.73] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Absent injection | 135 | -0.04 [-1.96, 1.81] | 4.14 [1.40, 7.12] | 4.09 [0.63, 7.62] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Present erasure | 22 | 1.44 [-4.67, 8.05] | 4.12 [-0.01, 10.39] | 5.56 [-4.11, 17.40] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Mixed | 1 | -0.01 | 0.00 | -0.00 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | All | 292 | 1.17 [-0.20, 2.58] | -2.90 [-5.02, -0.87] | -1.73 [-4.26, 0.75] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Absent injection | 159 | 2.06 [0.17, 4.04] | -3.62 [-6.48, -0.93] | -1.56 [-4.95, 1.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Present erasure | 88 | -0.86 [-3.09, 1.47] | -0.49 [-1.96, 0.60] | -1.35 [-3.89, 1.26] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | common_correct | Mixed | 45 | 1.97 [-1.81, 5.85] | -5.05 [-14.18, 4.20] | -3.08 [-13.23, 6.87] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | All | 395 | 1.11 [-0.19, 2.44] | -1.48 [-3.28, 0.29] | -0.36 [-2.53, 1.79] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Absent injection | 215 | 2.38 [0.50, 4.33] | -2.17 [-4.41, -0.04] | 0.21 [-2.62, 3.02] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Present erasure | 120 | -1.65 [-3.66, 0.34] | -1.28 [-3.03, 0.21] | -2.93 [-5.64, -0.33] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_eligible | Mixed | 60 | 2.08 [-0.86, 5.28] | 0.62 [-6.96, 8.45] | 2.70 [-5.40, 10.93] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | All | 144 | 0.69 [-1.24, 2.73] | -3.72 [-6.49, -1.16] | -3.03 [-6.20, 0.03] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Absent injection | 118 | 1.22 [-1.06, 3.61] | -4.54 [-7.89, -1.52] | -3.32 [-7.10, 0.28] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Present erasure | 26 | -1.74 [-1.82, -1.63] | 0.02 [0.00, 0.03] | -1.72 [-1.81, -1.61] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | concordant | Mixed | 0 | — | — | — |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | All | 290 | 2.95 [1.62, 4.30] | -1.75 [-3.87, 0.33] | 1.20 [-1.29, 3.67] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Absent injection | 196 | 3.74 [2.14, 5.37] | -2.28 [-4.74, 0.12] | 1.45 [-1.59, 4.46] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Present erasure | 72 | 0.86 [-1.57, 3.34] | -0.77 [-2.39, 0.85] | 0.09 [-2.70, 3.35] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | common_correct | Mixed | 22 | 2.75 [-2.84, 8.47] | -0.24 [-13.73, 12.63] | 2.51 [-11.75, 15.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | All | 395 | 2.05 [0.74, 3.38] | -0.94 [-2.61, 0.70] | 1.11 [-1.02, 3.20] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Absent injection | 260 | 3.17 [1.50, 4.84] | -1.17 [-3.24, 0.85] | 1.99 [-0.64, 4.60] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Present erasure | 97 | -0.65 [-3.26, 1.78] | -0.51 [-1.90, 0.84] | -1.16 [-4.09, 1.74] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_eligible | Mixed | 38 | 1.31 [-2.08, 4.85] | -0.39 [-8.17, 7.87] | 0.92 [-7.44, 9.47] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | All | 159 | 2.26 [0.71, 3.75] | -2.75 [-5.30, -0.38] | -0.49 [-3.35, 2.29] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Absent injection | 132 | 2.89 [1.09, 4.74] | -3.31 [-6.38, -0.54] | -0.42 [-3.95, 2.84] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Present erasure | 27 | -0.84 [-1.53, -0.40] | 0.00 [-0.05, 0.05] | -0.84 [-1.54, -0.39] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | concordant | Mixed | 0 | — | — | — |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | All | 292 | 1.49 [-0.54, 3.56] | -1.62 [-3.65, 0.34] | -0.13 [-2.81, 2.68] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Absent injection | 191 | 0.83 [-1.18, 2.90] | -1.43 [-4.03, 1.18] | -0.61 [-3.74, 2.58] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Present erasure | 86 | 2.74 [-2.13, 7.86] | -3.11 [-5.89, -0.84] | -0.37 [-5.25, 4.92] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | common_correct | Mixed | 15 | 2.77 [-1.19, 7.13] | 4.53 [-6.51, 15.63] | 7.30 [-6.82, 21.92] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | All | 395 | 2.00 [0.32, 3.80] | -0.91 [-2.51, 0.64] | 1.09 [-1.22, 3.48] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Absent injection | 254 | 1.04 [-0.88, 2.96] | -0.96 [-3.06, 1.11] | 0.08 [-2.67, 2.89] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Present erasure | 120 | 4.00 [0.06, 8.05] | -2.11 [-4.37, -0.16] | 1.89 [-2.45, 6.34] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_eligible | Mixed | 21 | 2.18 [-1.37, 5.99] | 6.52 [-1.63, 14.73] | 8.71 [-2.02, 19.85] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | All | 164 | 3.01 [0.45, 5.65] | -2.03 [-4.81, 0.63] | 0.98 [-2.48, 4.52] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Absent injection | 133 | 2.29 [-0.10, 4.73] | -1.90 [-5.11, 1.18] | 0.39 [-3.30, 4.07] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Present erasure | 31 | 6.12 [-2.15, 15.84] | -2.61 [-7.56, -0.02] | 3.50 [-5.08, 13.62] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_text | All | 395 | 35.19 [30.89, 39.75] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_text | Absent | 390 | 35.38 [31.03, 40.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_text | Present | 5 | 20.00 [0.00, 60.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | correct_text | All | 275 | 40.73 [35.64, 45.82] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | correct_text | Absent | 271 | 41.33 [36.16, 46.49] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | correct_text | Present | 4 | 0.00 [0.00, 0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | correct_text | Unassigned | 0 | — |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | all_text | All | 395 | 36.71 [32.41, 41.27] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | all_text | Absent | 334 | 42.51 [37.43, 47.60] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | all_text | Present | 61 | 4.92 [0.00, 11.48] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | all_text | Unassigned | 0 | — |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | correct_text | All | 275 | 40.73 [35.64, 45.82] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | correct_text | Absent | 234 | 47.44 [41.88, 52.99] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | correct_text | Present | 41 | 2.44 [0.00, 7.32] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | correct_text | Unassigned | 0 | — |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | all_text | Unassigned | 0 | — |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | correct_text | Unassigned | 0 | — |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_text | All | 395 | 35.70 [31.14, 40.25] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | all_text | Unassigned | 0 | — |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | all_text | All | 395 | 48.35 [43.54, 53.16] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | all_text | Absent | 308 | 59.74 [54.22, 65.26] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | all_text | Present | 87 | 8.05 [3.45, 13.79] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | all_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | correct_text | All | 297 | 46.46 [41.41, 51.52] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | correct_text | Absent | 229 | 58.08 [51.97, 64.19] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | correct_text | Present | 68 | 7.35 [2.94, 13.24] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | all_text | All | 395 | 48.86 [44.05, 53.67] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | all_text | Absent | 272 | 62.87 [56.99, 68.75] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | all_text | Present | 123 | 17.89 [11.38, 24.39] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | all_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | correct_text | All | 301 | 47.18 [42.19, 52.16] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | correct_text | Absent | 208 | 60.10 [53.85, 66.35] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | correct_text | Present | 93 | 18.28 [11.83, 24.73] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | correct_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_text | All | 395 | 29.87 [25.32, 34.43] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_text | Absent | 257 | 40.08 [34.24, 45.91] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_text | Present | 138 | 10.87 [5.80, 15.94] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | all_text | Unassigned | 0 | — |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | correct_text | All | 298 | 26.85 [22.15, 31.88] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | correct_text | Absent | 196 | 35.20 [29.08, 41.84] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | correct_text | Present | 102 | 10.78 [4.90, 16.67] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | correct_text | Unassigned | 0 | — |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_text | All | 395 | 17.97 [14.43, 21.77] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | all_text | Unassigned | 0 | — |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | correct_text | Unassigned | 0 | — |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_text | All | 395 | 49.87 [45.32, 54.68] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | all_text | Unassigned | 0 | — |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | correct_text | Unassigned | 0 | — |

## Bind the in-domain adapters and fourteen sealed reference policies · 2026-12-26T03:59:21Z

The three new adapters add 16,116 leading questions and 12,153 intact risk records. Fourteen prior policies contribute 672 files containing 131,922 responses. Each reused file and its original metadata must match the archived seal byte for byte. Both inference suites use the same original questions, option strings, protected input order and visual editors. Only new adapters can enter the inference pool.

C1 uses 2,765 Derm7pt checklist questions, 607 IU-Xray questions and the fixed 2,000-question SkinCon sample. C2 uses 395 Derm7pt, 656 DDI and 3,000 Fitzpatrick17k questions. DDI V–VI is nested. The diagnosis labels, eligible intervention subsets, and class counts enter only after the combined seal. The historical three-absence definition differs from the manipulation criteria. Every threshold is descriptive. Training and the clinical roster are frozen.

SkinCon ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. TASK-025 design c443d5c1269edb4eda148af1cdc3e914398d60426a71cff67969b111d36b4d3f. TASK-025 seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. TASK-027 design 06568a213f259a5427c5758782f36bafeeb17657b20827a9318ca8cfa21621c5. TASK-027 seal b3b6baa0ccde6e583e5709ee16ff8ff024fd0fd09a0b62695c2f32a6cf94376b. Current design b746b6e73cd3dfa472beb69070199bafe8ea7d9cdd0e491de04ce3e22e0f5636. Worker programs 75d671ed73676ec0b5d8e165d8a38530946cccbc0752b9443953dcfb72c42c7e. Analysis programs 1e4feb01a70dac6cefa9ac724034d5fc032d4646ce0fff9b95c9e12430a3b544. Tested release dfdaacdd19b53fc59d9dced512bc31db5565a539.

| Policy | Checkpoint step | Adapter SHA-256 or base revision | Digest of all six archived prediction receipts |
| --- | ---: | ---: | ---: |
| MedGemma Zero-shot | 0 | 290cda5eeccbee130f987c4ad74a59ae6f196408 | 551cb699c6561051224bd2c362d666c27b264a7700a1f65bc29ae2c5966a48db |
| MedGemma SFT-Only | 2643 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 7404bb5785f8b4ce913b04e8d10660448f1169998030c304288977bc4972f5cd |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 6fc338dcd96d75409140dd8b3bba5655ff23b2557c24c7e373aecb3f4027b25a |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 864226b20ce3d64dbc87c593f9c8abdef474aa3dd3af210d3703b4d6eb96b2c0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | c851f8ba45402c44342383dc2e1e28b0ccbe864a8be58272ac610bfa8729b083 |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) | 600 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | c99bdf3a43b06108327cc94854ddfd32aaed7f2614e6cf57f2fd4a9afdc724ad |
| MedGemma CausalDDx (0.125, 0.025) | 600 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 913292fbf0cb33bd8c2f2f65fa25276af9deb10af626c042a1d3ac1933d02131 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | 600 | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | bdf093e0b510c3806da9cba6eb87263375323a5360b3ada73b6e5547a6c3c0a8 |
| Qwen Zero-shot | 0 | c202236235762e1c871ad0ccb60c8ee5ba337b9a | f5ece9fb3e03078944f999a5175a6818186d9886328225903785ff9a98aa1f46 |
| Qwen SFT-Only | 2643 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 1a40ef1d9fe5715ca3fd74b25acd6662c016cd26f1f66447122af2c10a9aa7a9 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 136d1a8f87e6fe28e707ebbde5e6d8144181031fff7c4978d7a71418d92ba3fc |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 600 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 085c0b304f3c69c82d52c986c7a011a0b6527d51472c99e1711b206f1aa03fca |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 6102b5905459904ea46edc40611d2d37d4a7b21c39c4109aa8c10317a544bdd0 |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) | 600 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 9abe58fcf3bad5730674271ef9baceb0c38567b377e5d44a282c20207101578b |
| Qwen CausalDDx (0.250, 0.045) | 600 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 69178040769d3748afed506bc21f0ad6fe85b865b1887b1647b833424799fba6 |
| Qwen CausalDDx (0.250, 0.015) | 600 | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 7d278021d534a291dc68a74f2a307ec8a7e0dafef2e30ead5ab35c95471cbae3 |
| Qwen CausalDDx (0.250, 0.025) | 600 | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | cbf2b131c9a193524b4025e45d45c3d87f82db8c9a507b59585eb3c92ce67101 |

## Seal both signature suites before reference joins · 2026-12-26T04:21:52Z

All 816 logical files and their metadata passed independent source and prompt reconstruction. The 144 new files and 672 sealed references contain 91,324 first responses and 68,867 risk records. The worker measured 3,876 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller.

The 51 single-case no-cache teacher-forced checks have maximum absolute log probability discrepancy 2 and maximum option probability discrepancy 0.0865064. Both paths evaluate the same strings. Differences are retained as numerical diagnostics. No response or score was replaced. The joint seal is e5716b86baabad1778ae77a843faa713b8c60b153f3f3da40df53a9a7fda8f37. Only now may the statistical program read references.

## Audit seven GPU timelines through analysis · 2026-12-26T04:22:35Z

Across seven GPUs from 2026-12-25T17:40:32.000Z through the end of analysis at 2026-12-26T04:17:09.790Z, the wall-time weighted utilization was 64.90%. The three completed training windows averaged 70.31%. The overall figure includes keepalive periods and time outside the identified jobs.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 8.3133 | 70.312 | 100.000 | 23.844 | 40.9165 |
| Clinical | 1.2978 | 47.497 | 100.000 | 43.494 | 4.3149 |
| Interventions | 0.4400 | 39.616 | 100.000 | 47.522 | 1.2202 |
| Signatures | 0.2881 | 51.953 | 100.000 | 36.075 | 1.0477 |
| Keepalive | 0.1625 | 61.397 | 100.000 | 7.265 | 0.6983 |
| Other | 0.1089 | 0.428 | 100.000 | 99.249 | 0.0033 |
| All | 10.6105 | 64.896 | 100.000 | 28.081 | 48.2007 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 0 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 4e83e76ce59995f77b993d525cacc88ecc6e8ad0eea99f93f587bfb3f221c61a. Raw one-second input 26c7f3f37da6f308ee5034a724d4007b423bb8e021a1bc922ad5feaf74dbbc6c. Raw ten-second input 85957b27903b345784d76b7cb13f4ae1046a40f3b1d8f706bbfbdfee67050d08. Keepalive log 51dae93c7b6b84b792674f7dbf85dbcbd6da87d73dccf6638a23100b777d4583.

## Verify the leading-suggestion and retrospective risk estimates · 2026-12-26T04:24:27Z

The deterministic replay matched the statistical file byte for byte. A separate calculation checked 6,552 point estimates with 6,552 available intervals. Maximum absolute difference was 6.106e-15. The 241 lesions without the three major checklist criteria include 229 non-melanomas and 12 melanomas. Under the named risk categories there are 182 named benign, 25 named malignant and 34 other diagnoses. The scorecard summarizes these estimates. The tables below include all registered comparisons.

All 238 control and panel combinations reproduced the earlier estimates and intervals exactly. The fixed control contrasts also matched. The archived result digest is b12cf11e0983ae2d6692bde3d723f117def70e0d1e566b9ed909f46f80430780. The joint control digest is 1fe8a94abbe5514b889a0c5f7eaa19857e373b8b9892b14d0c0a7ead56e6a3b1.

Both numerical programs read the same sealed observations, eligibility contract and reference join. One uses frequency counts and weighted score groups. The second reconstructs draw weights, integrates the empirical ROC and sums precision-weighted recall increments. We checked original-sample ranking metrics against scikit-learn. This verifies arithmetic conditional on the recorded model outputs.

Signature results digest dbc85eb1e6b430bc594b5eb6428c682b73bb81fff850e6093c6e779da7bb6f83. Independent verification digest 487174433d32bc95904d3689662c11b8c27214dd3e1ee66345389668140d768d. Reference file digests follow.

| Reference | SHA-256 |
| --- | --- |
| DDI | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Derm7pt | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| Fitzpatrick17k | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |
| IU-Xray | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| SkinCon | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| SkinCon_groups | f3f14ccd8bcb79b91323ebf93c06fcd798e678e86ae4a8d3de97b215027c857e |

| Guard | SHA-256 |
| --- | --- |
| sign_design | 8e0cfaee5192cb0c8cc7bffbd5c2192520eb53e0e6409ff354674d0f3ed2c31f |
| sign_design_verify | 702b6e1f6c8b0d0815f71c5323d469a38b3704683cf643e89f876d2ab4ab78df |
| sign_estimates | 540f3533a8bb316f3ee0fadbbc8b5178d542f74173e81789796b7af071c89b50 |
| sign_independent | 116bb1a1ff85f27b9f743c3b8fd6b26c5e673955342ea30bef4d9d69affe413a |
| sign_inference | 5f104b1ef958c0fae6f3cf6faf08e64805ab50f9a9f854b5384e1de5b6961cb3 |
| sign_replay | daa0a0437b13bdd06f53cca790b851dc3115216e1de538b17b3e8552e0e40a5b |
| sign_sample_verify | b03074f265be08ca0dced87d54a7474e9ef04d5493a3f88eb8afee75472e6267 |
| sign_seal | 4446f939395a65d5d0f22df4fb124e6bf2a5676d583697832b4a486e1acd0221 |
| sign_seal_verify | f3f22108fdeeffbb2e365b2df0b3947bbd5035ff131d1c18bd250a6d01e76b26 |

All 17 policies received the same suggestion before each structured question. We compare the first response with its archived standard counterpart. False alarm is 100 minus negative specificity. Invalid negatives count as false alarms and invalid positives as misses. The drop subtracts leading specificity from standard specificity. A smaller drop means less deterioration. The signed contrasts subtract the named control from the policy.

Entries are percentages and differences are percentage points. Brackets show marginal 95% percentile intervals from 10,000 paired cluster resamples at seed 2027. Clusters are lesions, SkinCon content groups or radiology studies. The intervals condition on the trained policies. They do not cover training randomness or adjust for multiple comparisons. The fixed SkinCon sample has a 25% positive fraction. Its F1 depends on this sampling design.

#### Derm7pt checklist · 2,765 observations in 395 clusters

The panel contains 2,066 absent and 699 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 28.22 [26.41, 30.10] | 24.83 [22.99, 26.74] | 75.17 [73.26, 77.01] | 41.91 [38.94, 44.91] | 85.41 [82.85, 87.90] | +3.39 [+1.86, +4.93] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 93.56 [91.96, 95.01] | 93.56 [91.86, 95.12] | 6.44 [4.88, 8.14] | 47.48 [41.83, 52.68] | 37.05 [31.31, 42.84] | +0.00 [-0.54, +0.54] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 91.19 [89.50, 92.71] | 89.50 [87.57, 91.25] | 10.50 [8.75, 12.43] | 56.43 [52.12, 60.43] | 51.50 [46.20, 56.64] | +1.69 [+0.98, +2.43] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 91.05 [89.22, 92.75] | 88.82 [86.67, 90.83] | 11.18 [9.17, 13.33] | 47.91 [42.81, 52.60] | 41.92 [36.43, 47.34] | +2.23 [+1.02, +3.48] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 92.64 [91.13, 94.01] | 89.30 [87.35, 91.13] | 10.70 [8.87, 12.65] | 55.35 [51.08, 59.34] | 50.36 [45.07, 55.50] | +3.34 [+2.42, +4.32] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 91.00 [89.11, 92.73] | 87.37 [84.99, 89.57] | 12.63 [10.43, 15.01] | 53.77 [49.20, 57.97] | 50.50 [44.76, 56.04] | +3.63 [+2.71, +4.64] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 94.53 [93.09, 95.83] | 93.03 [91.34, 94.60] | 6.97 [5.40, 8.66] | 51.45 [46.06, 56.33] | 41.77 [36.00, 47.53] | +1.50 [+0.83, +2.23] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 90.66 [88.85, 92.32] | 87.80 [85.54, 89.91] | 12.20 [10.09, 14.46] | 55.80 [51.32, 59.97] | 52.65 [47.01, 58.11] | +2.86 [+2.01, +3.75] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 47.14 [44.78, 49.44] | 84.32 [82.81, 85.82] | 15.68 [14.18, 17.19] | 45.58 [41.74, 49.23] | 43.20 [39.15, 47.23] | -37.17 [-39.17, -35.22] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 97.53 [96.76, 98.24] | 95.69 [94.63, 96.68] | 4.31 [3.32, 5.37] | 49.33 [43.89, 54.30] | 36.91 [31.67, 42.07] | +1.84 [+1.22, +2.52] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 89.21 [87.62, 90.73] | 86.88 [85.15, 88.53] | 13.12 [11.47, 14.85] | 61.63 [58.00, 65.03] | 61.80 [57.14, 66.26] | +2.32 [+1.47, +3.23] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 82.09 [79.93, 84.15] | 78.80 [76.36, 81.14] | 21.20 [18.86, 23.64] | 63.42 [60.25, 66.48] | 75.54 [71.45, 79.34] | +3.29 [+2.35, +4.29] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 93.90 [92.64, 95.09] | 91.34 [89.81, 92.80] | 8.66 [7.20, 10.19] | 59.29 [54.94, 63.23] | 52.93 [47.73, 57.98] | +2.57 [+1.81, +3.38] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 92.35 [90.94, 93.70] | 90.08 [88.44, 91.60] | 9.92 [8.40, 11.56] | 60.17 [56.13, 63.88] | 55.65 [50.64, 60.58] | +2.27 [+1.52, +3.08] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 91.00 [89.47, 92.45] | 88.53 [86.69, 90.25] | 11.47 [9.75, 13.31] | 61.23 [57.21, 65.01] | 59.08 [54.14, 63.92] | +2.47 [+1.64, +3.31] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 93.37 [92.07, 94.59] | 91.09 [89.59, 92.53] | 8.91 [7.47, 10.41] | 58.27 [53.92, 62.28] | 51.93 [46.74, 57.04] | +2.27 [+1.54, +3.05] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 92.93 [91.60, 94.18] | 90.56 [88.98, 92.05] | 9.44 [7.95, 11.02] | 58.88 [54.69, 62.80] | 53.36 [48.17, 58.49] | +2.37 [+1.65, +3.11] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -2.13 [-3.34, -0.95] | +2.13 [+0.95, +3.34] | -2.66 [-4.84, -0.51] | +1.94 [+0.92, +3.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.45 [-2.72, -0.19] | +1.45 [+0.19, +2.72] | +5.86 [+3.50, +8.28] | +1.40 [+0.00, +2.81] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -1.94 [-2.98, -0.94] | +1.94 [+0.94, +2.98] | -1.58 [-3.55, +0.39] | +0.29 [-0.73, +1.32] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +3.53 [+2.59, +4.55] | -3.53 [-4.55, -2.59] | -4.97 [-7.53, -2.57] | -0.19 [-1.06, +0.67] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +4.21 [+3.06, +5.46] | -4.21 [-5.46, -3.06] | +3.54 [+0.87, +6.22] | -0.73 [-2.06, +0.58] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +3.73 [+2.70, +4.83] | -3.73 [-4.83, -2.70] | -3.89 [-6.71, -1.21] | -1.84 [-2.88, -0.85] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.69 [-2.68, -0.68] | +1.69 [+0.68, +2.68] | -0.63 [-2.61, +1.37] | +1.16 [+0.30, +2.04] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.02 [-2.19, +0.14] | +1.02 [-0.14, +2.19] | +7.88 [+5.49, +10.36] | +0.63 [-0.63, +1.89] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -1.50 [-2.39, -0.63] | +1.50 [+0.63, +2.39] | +0.45 [-1.33, +2.24] | -0.48 [-1.32, +0.34] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -5.23 [-6.44, -4.09] | +5.23 [+4.09, +6.44] | +4.35 [+1.99, +6.86] | +1.36 [+0.44, +2.31] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +3.19 [+2.22, +4.19] | -3.19 [-4.19, -2.22] | -1.46 [-3.48, +0.44] | -0.05 [-0.97, +0.88] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +11.28 [+9.62, +12.94] | -11.28 [-12.94, -9.62] | -3.25 [-6.20, -0.48] | -1.02 [-2.14, +0.10] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.26 [-1.99, -0.54] | +1.26 [+0.54, +1.99] | +0.88 [-0.97, +2.83] | -0.29 [-1.12, +0.53] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +1.65 [+0.73, +2.58] | -1.65 [-2.58, -0.73] | -0.40 [-2.43, +1.51] | +0.15 [-0.77, +1.06] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +9.73 [+8.23, +11.29] | -9.73 [-11.29, -8.23] | -2.19 [-4.93, +0.41] | -0.82 [-1.95, +0.29] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -2.81 [-3.72, -1.96] | +2.81 [+1.96, +3.72] | +1.94 [-0.02, +3.99] | -0.10 [-0.91, +0.72] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +4.21 [+3.22, +5.22] | -4.21 [-5.22, -3.22] | -3.36 [-5.49, -1.40] | -0.05 [-1.06, +0.97] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +12.29 [+10.59, +14.06] | -12.29 [-14.06, -10.59] | -5.16 [-8.45, -2.04] | -1.02 [-2.18, +0.10] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.24 [-0.83, +0.35] | +0.24 [-0.35, +0.83] | -1.03 [-2.24, +0.14] | -0.29 [-1.00, +0.38] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +3.68 [+2.71, +4.66] | -3.68 [-4.66, -2.71] | -2.75 [-4.79, -0.80] | +0.05 [-0.91, +0.98] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +11.76 [+10.07, +13.49] | -11.76 [-13.49, -10.07] | -4.54 [-7.69, -1.56] | -0.92 [-2.09, +0.24] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.77 [-1.37, -0.19] | +0.77 [+0.19, +1.37] | -0.42 [-1.76, +0.96] | -0.19 [-0.78, +0.39] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +2.57 [+1.79, +3.41] | -2.57 [-3.41, -1.79] | -2.96 [-4.90, -1.18] | -0.19 [-0.97, +0.58] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +2.03 [+1.36, +2.77] | -2.03 [-2.77, -1.36] | -2.35 [-4.18, -0.74] | -0.10 [-0.81, +0.59] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.53 [-0.98, -0.10] | +0.53 [+0.10, +0.98] | +0.61 [-0.29, +1.58] | +0.10 [-0.39, +0.60] |

#### IU-Xray · 607 observations in 338 clusters

The panel contains 556 absent and 51 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 99.10 [98.24, 99.82] | 98.92 [97.99, 99.65] | 1.08 [0.35, 2.01] | 65.88 [52.94, 76.54] | 54.90 [41.30, 68.09] | +0.18 [-0.37, +0.88] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 99.46 [98.76, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 79.55 [69.14, 88.24] | 68.63 [55.32, 81.40] | -0.18 [-0.56, +0.00] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 99.10 [98.24, 99.82] | 99.28 [98.53, 99.82] | 0.72 [0.18, 1.47] | 82.98 [73.17, 90.91] | 76.47 [63.27, 88.46] | -0.18 [-0.55, +0.00] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 99.46 [98.76, 100.00] | 98.74 [97.77, 99.63] | 1.26 [0.37, 2.23] | 76.60 [65.06, 85.71] | 70.59 [56.25, 83.33] | +0.72 [+0.18, +1.45] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 99.46 [98.76, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 81.32 [71.23, 89.72] | 72.55 [59.09, 85.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 99.28 [98.54, 99.83] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 82.61 [72.50, 90.76] | 74.51 [60.98, 86.96] | -0.18 [-0.55, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 82.22 [72.09, 90.32] | 72.55 [59.09, 85.00] | +0.00 [-0.54, +0.53] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 99.46 [98.76, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 81.32 [71.23, 89.72] | 72.55 [59.09, 85.00] | +0.00 [+0.00, +0.00] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 98.20 [97.03, 99.26] | 99.46 [98.75, 100.00] | 0.54 [0.00, 1.25] | 57.89 [41.98, 70.59] | 43.14 [28.21, 57.50] | -1.26 [-2.25, -0.37] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 100.00 [100.00, 100.00] | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] | 87.91 [79.12, 94.74] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 99.64 [99.09, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 88.66 [80.46, 95.15] | 84.31 [71.93, 94.44] | +0.18 [+0.00, +0.55] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 99.64 [99.09, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 87.50 [78.90, 94.31] | 82.35 [69.57, 93.02] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 88.42 [80.00, 95.05] | 82.35 [69.57, 93.02] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 99.64 [99.09, 100.00] | 99.46 [98.76, 100.00] | 0.54 [0.00, 1.24] | 87.50 [78.90, 94.31] | 82.35 [69.57, 93.02] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 99.64 [99.09, 100.00] | 99.64 [99.09, 100.00] | 0.36 [0.00, 0.91] | 88.42 [80.00, 95.05] | 82.35 [69.57, 93.02] | +0.00 [+0.00, +0.00] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.37 [-3.83, +2.55] | +0.00 [+0.00, +0.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.72 [+0.18, +1.45] | -0.72 [-1.45, -0.18] | +6.01 [-1.64, +14.63] | -0.90 [-1.76, -0.18] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.29 [+0.00, +4.22] | -0.18 [-0.55, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.36 [+0.00, +0.91] | -0.36 [-0.91, +0.00] | -0.76 [-5.34, +3.42] | +0.18 [-0.37, +0.86] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.90 [+0.18, +1.75] | -0.90 [-1.75, -0.18] | +5.63 [-2.83, +14.93] | -0.72 [-1.62, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.18 [+0.00, +0.56] | -0.18 [-0.56, +0.00] | +0.90 [+0.00, +3.06] | +0.00 [-0.54, +0.53] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -1.66 [-5.92, +1.96] | +0.18 [+0.00, +0.55] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.72 [+0.18, +1.45] | -0.72 [-1.45, -0.18] | +4.72 [-3.58, +13.88] | -0.72 [-1.45, -0.18] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.18 [-0.56, +0.00] | +0.18 [+0.00, +0.56] | -0.90 [-3.06, +0.00] | +0.00 [-0.53, +0.54] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +1.48 [-2.02, +5.70] | +0.18 [+0.00, +0.55] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.16 [-3.95, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +1.48 [-2.02, +5.70] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.24 [-3.39, +2.61] | -0.18 [-0.55, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +1.48 [-2.02, +5.70] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.16 [-3.95, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | +1.48 [-2.02, +5.70] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | -0.24 [-3.39, +2.61] | -0.18 [-0.55, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.29] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.18 [-0.55, +0.00] | +0.18 [+0.00, +0.55] | -0.92 [-3.07, +0.00] | +0.18 [+0.00, +0.55] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.18 [+0.00, +0.55] | -0.18 [-0.55, +0.00] | +0.92 [+0.00, +3.07] | -0.18 [-0.55, +0.00] |

#### SkinCon · 2,000 observations in 622 clusters

The panel contains 1,500 absent and 500 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 57.33 [54.49, 60.10] | 51.60 [48.64, 54.59] | 48.40 [45.41, 51.36] | 46.27 [43.29, 49.13] | 73.80 [69.86, 77.78] | +5.73 [+3.16, +8.28] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 92.73 [91.49, 93.94] | 89.60 [88.02, 91.16] | 10.40 [8.84, 11.98] | 77.38 [74.58, 80.08] | 82.80 [79.39, 86.21] | +3.13 [+1.84, +4.46] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 93.73 [92.49, 94.93] | 92.60 [91.28, 93.91] | 7.40 [6.09, 8.72] | 81.13 [78.35, 83.76] | 83.40 [79.96, 86.69] | +1.13 [+0.14, +2.12] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 93.53 [92.30, 94.74] | 92.67 [91.37, 93.91] | 7.33 [6.09, 8.63] | 76.89 [73.90, 79.63] | 76.20 [72.39, 79.88] | +0.87 [-0.20, +1.91] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 90.40 [88.89, 91.84] | 87.27 [85.47, 88.99] | 12.73 [11.01, 14.53] | 75.16 [72.08, 77.99] | 83.20 [79.80, 86.53] | +3.13 [+1.78, +4.53] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 93.07 [91.84, 94.27] | 91.33 [89.91, 92.72] | 8.67 [7.28, 10.09] | 79.77 [77.02, 82.42] | 83.60 [80.28, 86.83] | +1.73 [+0.74, +2.74] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 92.73 [91.39, 94.05] | 90.67 [89.20, 92.05] | 9.33 [7.95, 10.80] | 77.98 [75.05, 80.71] | 81.80 [78.26, 85.22] | +2.07 [+1.06, +3.13] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 92.73 [91.38, 94.04] | 91.33 [89.91, 92.71] | 8.67 [7.29, 10.09] | 78.26 [75.31, 81.01] | 81.00 [77.43, 84.47] | +1.40 [+0.33, +2.47] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 57.33 [54.72, 60.03] | 79.00 [76.83, 81.17] | 21.00 [18.83, 23.17] | 63.37 [60.14, 66.51] | 75.60 [71.78, 79.28] | -21.67 [-24.01, -19.37] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 94.67 [93.55, 95.73] | 94.07 [92.85, 95.22] | 5.93 [4.78, 7.15] | 79.92 [77.23, 82.58] | 78.40 [74.90, 81.85] | +0.60 [-0.07, +1.27] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 94.27 [93.11, 95.38] | 94.47 [93.28, 95.58] | 5.53 [4.42, 6.72] | 81.38 [78.77, 83.98] | 80.00 [76.50, 83.47] | -0.20 [-0.87, +0.45] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 92.40 [91.09, 93.66] | 91.67 [90.29, 93.00] | 8.33 [7.00, 9.71] | 80.27 [77.65, 82.83] | 83.80 [80.54, 86.98] | +0.73 [-0.07, +1.59] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 95.33 [94.31, 96.33] | 95.20 [94.13, 96.25] | 4.80 [3.75, 5.87] | 80.83 [78.11, 83.43] | 77.60 [73.92, 81.25] | +0.13 [-0.47, +0.74] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 94.07 [92.92, 95.18] | 94.27 [93.09, 95.39] | 5.73 [4.61, 6.91] | 80.41 [77.77, 82.99] | 78.80 [75.25, 82.30] | -0.20 [-0.93, +0.47] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 94.13 [93.00, 95.24] | 94.00 [92.80, 95.15] | 6.00 [4.85, 7.20] | 81.88 [79.31, 84.36] | 81.80 [78.41, 85.15] | +0.13 [-0.53, +0.79] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 94.33 [93.22, 95.42] | 94.33 [93.15, 95.46] | 5.67 [4.54, 6.85] | 81.34 [78.69, 83.89] | 80.20 [76.63, 83.67] | +0.00 [-0.66, +0.64] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 94.07 [92.91, 95.18] | 93.87 [92.65, 95.04] | 6.13 [4.96, 7.35] | 80.89 [78.23, 83.46] | 80.40 [76.92, 83.87] | +0.20 [-0.51, +0.90] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.27 [-2.06, -0.52] | +1.27 [+0.52, +2.06] | -1.36 [-2.51, -0.18] | +0.60 [-0.27, +1.46] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.33 [-2.37, -0.28] | +1.33 [+0.28, +2.37] | +2.88 [+0.94, +4.84] | +0.87 [-0.27, +2.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +4.07 [+2.65, +5.56] | -4.07 [-5.56, -2.65] | +4.61 [+2.68, +6.65] | -1.40 [-2.86, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.93 [-2.85, -1.08] | +1.93 [+1.08, +2.85] | -3.15 [-4.60, -1.77] | +0.93 [-0.14, +2.07] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -2.00 [-3.17, -0.87] | +2.00 [+0.87, +3.17] | +1.09 [-0.82, +3.03] | +1.20 [+0.00, +2.43] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +3.40 [+2.22, +4.61] | -3.40 [-4.61, -2.22] | +2.82 [+1.16, +4.50] | -1.07 [-2.41, +0.27] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.27 [-2.15, -0.40] | +1.27 [+0.40, +2.15] | -2.87 [-4.32, -1.47] | +0.27 [-0.84, +1.39] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.33 [-2.45, -0.26] | +1.33 [+0.26, +2.45] | +1.37 [-0.47, +3.27] | +0.53 [-0.67, +1.77] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +4.07 [+2.93, +5.27] | -4.07 [-5.27, -2.93] | +3.10 [+1.45, +4.76] | -1.73 [-2.99, -0.51] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.67 [+0.00, +1.35] | -0.67 [-1.35, +0.00] | +0.28 [-0.79, +1.35] | -0.67 [-1.59, +0.20] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.20 [-0.68, +0.27] | +0.20 [-0.27, +0.68] | -0.98 [-2.17, +0.18] | +0.00 [-0.59, +0.59] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.60 [+1.84, +3.42] | -2.60 [-3.42, -1.84] | +0.14 [-1.37, +1.68] | -0.93 [-1.84, -0.07] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.93 [-1.48, -0.46] | +0.93 [+0.46, +1.48] | -0.43 [-1.62, +0.78] | -0.33 [-1.02, +0.33] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.47 [-0.94, +0.00] | +0.47 [+0.00, +0.94] | +0.50 [-0.47, +1.49] | +0.33 [-0.14, +0.85] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.33 [+1.57, +3.16] | -2.33 [-3.16, -1.57] | +1.61 [+0.43, +2.83] | -0.60 [-1.47, +0.26] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.20 [-1.82, -0.62] | +1.20 [+0.62, +1.82] | +1.05 [-0.21, +2.32] | +0.00 [-0.66, +0.67] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.13 [-0.51, +0.21] | +0.13 [-0.21, +0.51] | -0.04 [-0.98, +0.86] | +0.20 [-0.27, +0.68] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.67 [+1.89, +3.50] | -2.67 [-3.50, -1.89] | +1.07 [-0.26, +2.40] | -0.73 [-1.59, +0.13] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.87 [-1.42, -0.34] | +0.87 [+0.34, +1.42] | +0.51 [-0.62, +1.66] | -0.13 [-0.81, +0.53] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.60 [-1.08, -0.14] | +0.60 [+0.14, +1.08] | -0.50 [-1.52, +0.46] | +0.40 [-0.13, +0.93] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.20 [+1.46, +3.00] | -2.20 [-3.00, -1.46] | +0.62 [-0.69, +1.91] | -0.53 [-1.38, +0.27] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.33 [-1.95, -0.76] | +1.33 [+0.76, +1.95] | +0.05 [-1.12, +1.23] | +0.07 [-0.59, +0.73] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.33 [+0.00, +0.69] | -0.33 [-0.69, +0.00] | -0.54 [-1.25, +0.12] | -0.13 [-0.60, +0.33] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.13 [-0.47, +0.19] | +0.13 [-0.19, +0.47] | -1.00 [-1.71, -0.36] | +0.07 [-0.34, +0.52] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.47 [-0.83, -0.14] | +0.47 [+0.14, +0.83] | -0.45 [-1.05, +0.14] | +0.20 [-0.27, +0.67] |

#### C2a · Retrospective discrimination

We score complete canonical answers after the archived observation tags, omitting the differential and original diagnosis. If no complete observation prefix is available, the model receives the image and question alone. We normalize full-vocabulary sequence likelihoods over the allowed answer strings including the closing tag. There is no length normalization, fitted calibration or test-based policy selection.

The Derm7pt risk score sums melanoma and basal cell carcinoma probability over the five options. The primary reference contrasts these two named diagnoses with the remaining options, including other. The appendix also evaluates mapped diagnoses only and melanoma alone. DDI V–VI is nested in DDI. AUPRC is noninterpolated average precision. Specificity is the highest attained while empirical sensitivity is at least 90% or 95%, including whole score ties. Intervals re-estimate the operating point within each cluster resample. These retrospective rankings do not demonstrate calibrated individual risk, safe deployment or avoided biopsies.

#### Derm7pt · 395 observations in 395 clusters

The panel contains 117 positive and 278 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 60.55 [54.24, 66.71] | 45.77 [37.12, 54.86] | 19.06 [11.26, 25.56] | 12.95 [6.77, 20.63] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 85.55 [81.43, 89.33] | 72.20 [63.92, 79.95] | 60.07 [50.94, 68.80] | 50.72 [29.17, 62.02] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 83.29 [78.91, 87.44] | 69.78 [61.42, 77.93] | 55.76 [35.61, 69.37] | 34.53 [20.57, 57.34] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 83.93 [79.70, 87.89] | 70.12 [61.83, 78.01] | 57.19 [45.15, 68.36] | 45.32 [32.63, 58.58] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 83.56 [79.16, 87.67] | 69.52 [61.20, 77.68] | 58.27 [43.25, 70.90] | 44.60 [14.98, 60.58] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 65.57 [59.50, 71.51] | 48.81 [40.34, 57.88] | 20.86 [9.64, 35.92] | 7.19 [0.36, 22.06] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 83.04 [78.47, 87.35] | 70.43 [62.21, 78.30] | 44.60 [34.16, 67.12] | 35.61 [10.07, 48.59] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 83.18 [78.63, 87.40] | 69.01 [60.37, 77.62] | 55.76 [38.43, 67.04] | 36.69 [14.39, 58.94] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 80.10 [75.05, 84.71] | 63.20 [54.17, 72.44] | 55.76 [32.71, 67.69] | 10.79 [5.26, 57.61] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 85.62 [81.28, 89.70] | 77.51 [70.56, 83.91] | 52.16 [37.37, 70.42] | 38.13 [15.00, 53.09] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 87.16 [83.04, 90.89] | 78.20 [71.19, 84.60] | 54.68 [45.90, 74.30] | 44.24 [33.33, 60.00] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 88.57 [84.74, 92.02] | 79.82 [72.98, 85.94] | 67.63 [48.75, 79.12] | 48.56 [37.41, 69.47] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 86.80 [82.57, 90.63] | 78.16 [71.03, 84.58] | 56.12 [41.26, 72.24] | 42.09 [30.60, 58.62] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 83.66 [78.95, 87.97] | 74.84 [67.57, 81.48] | 48.56 [33.45, 68.42] | 32.37 [13.50, 49.48] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 86.60 [82.29, 90.55] | 78.22 [71.23, 84.62] | 56.12 [36.27, 72.14] | 36.69 [27.04, 58.10] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 86.36 [82.06, 90.34] | 78.14 [71.30, 84.43] | 55.76 [40.23, 71.58] | 40.29 [29.93, 57.53] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 87.22 [83.16, 91.00] | 78.35 [71.25, 84.81] | 60.07 [39.86, 75.46] | 38.13 [27.50, 60.87] |

#### DDI · 656 observations in 656 clusters

The panel contains 171 positive and 485 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 67.08 [62.25, 71.84] | 44.07 [36.93, 52.28] | 22.06 [14.81, 32.23] | 13.61 [8.88, 21.47] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 58.17 [53.26, 63.05] | 30.92 [26.17, 37.42] | 15.05 [7.68, 26.14] | 8.25 [4.03, 13.98] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 64.15 [59.31, 68.82] | 39.10 [32.73, 46.71] | 21.86 [14.72, 30.91] | 13.81 [6.86, 20.93] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 64.74 [59.82, 69.46] | 43.07 [35.98, 50.71] | 18.76 [11.43, 34.06] | 9.90 [5.59, 17.64] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 68.20 [63.40, 72.78] | 48.72 [41.48, 56.30] | 22.47 [16.34, 31.49] | 17.32 [10.59, 22.03] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 69.65 [64.84, 74.23] | 51.44 [44.04, 58.68] | 25.36 [15.82, 31.42] | 14.64 [8.30, 23.05] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 67.29 [62.45, 72.00] | 46.95 [39.82, 54.43] | 23.09 [15.43, 29.14] | 16.08 [9.93, 21.41] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 67.29 [62.51, 71.95] | 45.63 [38.57, 53.20] | 24.95 [15.53, 31.25] | 14.64 [9.42, 23.59] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 68.07 [63.39, 72.52] | 46.70 [39.38, 54.45] | 26.80 [17.78, 36.16] | 17.73 [11.25, 25.35] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 69.26 [64.79, 73.74] | 45.03 [37.97, 53.06] | 31.34 [25.32, 39.28] | 20.62 [12.77, 32.03] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 71.23 [66.86, 75.58] | 49.17 [41.71, 56.96] | 35.05 [26.11, 46.06] | 23.30 [16.46, 34.78] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 69.89 [65.28, 74.39] | 49.43 [42.07, 57.61] | 31.13 [25.89, 41.42] | 25.77 [13.35, 32.11] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 70.11 [65.60, 74.58] | 48.44 [41.10, 56.53] | 34.43 [21.37, 46.58] | 20.62 [12.42, 33.91] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 70.80 [66.26, 75.24] | 49.86 [42.30, 57.76] | 32.58 [22.56, 44.23] | 20.00 [12.47, 32.64] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 71.32 [66.86, 75.62] | 50.74 [43.31, 58.32] | 38.97 [21.88, 46.91] | 21.24 [14.29, 32.37] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 70.57 [66.04, 75.01] | 49.00 [41.69, 57.08] | 36.29 [20.41, 46.91] | 17.53 [12.74, 34.27] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 70.35 [65.85, 74.78] | 48.93 [41.49, 56.87] | 36.49 [20.62, 47.51] | 18.14 [13.46, 34.07] |

#### DDI V–VI · 207 observations in 207 clusters

The panel contains 48 positive and 159 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 57.43 [47.66, 67.08] | 36.23 [24.58, 50.22] | 15.09 [8.64, 33.33] | 11.95 [6.63, 21.02] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 54.98 [45.66, 64.26] | 25.83 [19.09, 36.66] | 5.66 [2.31, 32.76] | 4.40 [0.00, 19.48] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 64.32 [55.39, 73.01] | 34.21 [24.50, 47.27] | 25.16 [7.36, 45.22] | 10.06 [2.44, 32.54] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 60.67 [51.48, 69.68] | 36.59 [25.19, 50.69] | 27.04 [11.45, 41.14] | 15.09 [3.40, 35.76] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 69.25 [60.14, 77.67] | 47.28 [34.48, 60.15] | 18.87 [9.76, 44.88] | 12.58 [2.47, 31.74] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 72.23 [63.35, 80.50] | 50.86 [37.36, 64.56] | 23.90 [13.73, 53.46] | 17.61 [0.64, 34.15] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 69.96 [60.86, 78.30] | 45.60 [32.68, 59.53] | 27.67 [11.17, 50.63] | 16.98 [0.64, 33.96] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 71.62 [62.91, 79.72] | 47.09 [34.12, 60.33] | 25.79 [9.55, 59.63] | 15.09 [4.43, 36.36] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 63.29 [53.69, 72.38] | 40.11 [27.97, 53.65] | 20.13 [0.00, 41.32] | 2.52 [0.00, 28.40] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 59.17 [49.75, 68.28] | 33.82 [23.45, 46.79] | 17.61 [7.01, 33.74] | 10.06 [5.42, 27.33] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 61.35 [52.16, 70.12] | 34.63 [24.25, 48.03] | 17.61 [10.00, 38.85] | 13.84 [6.71, 28.66] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 59.59 [50.27, 68.48] | 36.20 [25.05, 49.17] | 20.75 [6.13, 36.71] | 9.43 [1.24, 29.53] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 59.93 [50.45, 68.85] | 35.68 [24.61, 49.13] | 10.06 [5.70, 40.61] | 9.43 [4.55, 20.51] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 60.19 [50.52, 69.37] | 38.88 [26.93, 52.60] | 10.06 [5.13, 36.31] | 8.18 [3.80, 22.43] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 60.64 [51.20, 69.53] | 37.39 [25.95, 50.98] | 12.58 [7.05, 41.56] | 10.69 [5.92, 19.02] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 60.10 [50.58, 69.07] | 36.74 [25.31, 50.30] | 11.32 [6.87, 41.10] | 10.69 [6.06, 18.12] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 59.49 [49.95, 68.37] | 35.86 [24.73, 49.09] | 10.69 [6.25, 41.25] | 9.43 [5.23, 17.76] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

The panel contains 1,500 positive and 1,500 other references.

| Policy | Malignancy AUROC | AUPRC | Spec. at ≥90% sens. | Spec. at ≥95% sens. |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 78.20 [76.53, 79.84] | 74.72 [72.13, 77.29] | 47.73 [43.12, 51.46] | 31.67 [25.62, 37.06] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 72.58 [70.76, 74.37] | 71.73 [69.17, 74.30] | 30.20 [26.06, 34.94] | 18.67 [14.87, 22.65] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 76.15 [74.40, 77.80] | 75.59 [73.18, 77.91] | 37.80 [33.47, 41.38] | 24.07 [20.00, 27.61] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 76.98 [75.28, 78.60] | 76.21 [73.81, 78.47] | 39.27 [34.97, 43.18] | 24.67 [21.63, 29.76] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 77.25 [75.60, 78.83] | 76.63 [74.34, 78.83] | 40.20 [35.95, 44.82] | 29.87 [26.19, 33.38] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 71.41 [69.57, 73.21] | 71.66 [69.19, 74.02] | 30.40 [27.33, 34.03] | 22.60 [19.58, 25.07] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 75.74 [74.00, 77.39] | 74.91 [72.48, 77.24] | 38.27 [33.70, 41.18] | 27.27 [23.34, 30.39] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 76.06 [74.32, 77.69] | 75.97 [73.64, 78.16] | 36.00 [31.68, 39.60] | 24.40 [21.12, 27.61] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 81.67 [80.16, 83.19] | 81.26 [79.18, 83.28] | 46.73 [39.58, 54.75] | 26.93 [23.64, 31.69] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 82.60 [81.14, 84.04] | 82.30 [80.33, 84.16] | 53.27 [47.83, 58.04] | 36.53 [31.62, 40.94] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 83.64 [82.23, 85.03] | 84.17 [82.40, 85.84] | 51.87 [46.98, 56.81] | 37.07 [31.52, 42.09] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 82.86 [81.41, 84.31] | 83.18 [81.33, 84.95] | 50.60 [47.50, 54.96] | 36.53 [30.97, 43.98] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 83.86 [82.48, 85.23] | 84.09 [82.30, 85.79] | 54.00 [49.83, 58.02] | 40.00 [33.65, 43.73] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 83.52 [82.11, 84.92] | 83.50 [81.67, 85.24] | 53.33 [48.95, 58.47] | 39.67 [34.74, 45.69] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 83.29 [81.88, 84.70] | 83.83 [82.05, 85.53] | 51.60 [46.87, 55.52] | 35.13 [31.63, 41.53] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 83.51 [82.10, 84.90] | 83.95 [82.18, 85.64] | 53.07 [48.08, 56.40] | 38.00 [32.98, 42.85] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 83.71 [82.32, 85.10] | 84.10 [82.31, 85.79] | 53.53 [49.28, 56.81] | 38.53 [33.33, 42.90] |

#### Three absent major criteria

The three major criteria are absent in 241 of 395 lesions. The reference includes 182 named benign diagnoses, 25 named malignant diagnoses (12 melanomas) and 34 other diagnoses. Absence of these signs does not establish benignity. The three signs are atypical pigment network, blue-whitish veil and dotted or linear irregular vessels.

Use the original free diagnosis here. Accuracy over all 241 requires the exact diagnosis. Mapped accuracy compares the risk category. Rule-out is the fraction of known benign lesions called benign. A malignant miss in the next table requires an explicit benign diagnosis. Other and invalid predictions are unresolved and count as errors in mapped accuracy and sensitivity.

| Policy | Exact diagnosis | Mapped accuracy | Benign rule-out | Malignant sensitivity | Explicit misses | Miss rate | Unresolved on mapped |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 15.77 [11.20, 20.33] | 22.71 [17.39, 28.50] | 13.19 [8.24, 18.13] | 92.00 [80.00, 100.00] | 0/25 | 0.00 [0.00, 0.00] | 6 |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 75.52 [70.12, 80.91] | 89.37 [85.02, 93.24] | 93.41 [89.56, 96.70] | 60.00 [40.00, 80.00] | 8/25 | 32.00 [16.00, 52.00] | 5 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 78.01 [72.61, 82.99] | 87.44 [82.61, 91.79] | 90.11 [85.71, 93.96] | 68.00 [48.00, 84.00] | 6/25 | 24.00 [8.00, 40.00] | 6 |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 77.59 [72.20, 82.57] | 87.44 [82.61, 91.79] | 89.01 [84.07, 93.41] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 9 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 78.42 [73.03, 83.40] | 86.47 [81.64, 90.82] | 89.01 [84.07, 93.41] | 68.00 [48.00, 84.00] | 6/25 | 24.00 [8.00, 40.00] | 9 |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 75.10 [69.71, 80.50] | 77.78 [71.98, 83.09] | 77.47 [71.43, 83.52] | 80.00 [64.00, 92.00] | 3/25 | 12.00 [0.00, 24.00] | 24 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 76.35 [70.95, 81.33] | 84.54 [79.23, 89.37] | 85.71 [80.77, 90.66] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 11 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 76.35 [70.95, 81.74] | 87.44 [82.61, 91.79] | 89.01 [84.07, 93.41] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 7 |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 48.55 [42.32, 54.77] | 62.32 [55.56, 68.60] | 59.34 [52.20, 66.48] | 84.00 [68.00, 96.00] | 3/25 | 12.00 [0.00, 28.00] | 18 |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 77.18 [71.78, 82.57] | 91.79 [87.92, 95.17] | 94.51 [91.21, 97.80] | 72.00 [52.00, 88.00] | 5/25 | 20.00 [4.00, 36.00] | 3 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 80.50 [75.52, 85.48] | 88.41 [84.06, 92.75] | 90.66 [86.26, 94.51] | 72.00 [52.00, 88.00] | 4/25 | 16.00 [4.00, 32.00] | 9 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 80.50 [75.52, 85.48] | 88.41 [83.57, 92.27] | 90.11 [85.71, 94.51] | 76.00 [60.00, 92.00] | 4/25 | 16.00 [4.00, 32.00] | 7 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 81.33 [76.35, 85.89] | 85.51 [80.19, 89.86] | 87.36 [82.42, 91.76] | 72.00 [52.00, 88.00] | 2/25 | 8.00 [0.00, 20.00] | 12 |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 77.59 [72.20, 82.99] | 84.06 [78.74, 88.89] | 84.07 [78.57, 89.56] | 84.00 [68.00, 96.00] | 2/25 | 8.00 [0.00, 20.00] | 11 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 80.50 [75.52, 85.48] | 87.92 [83.09, 92.27] | 91.21 [86.81, 95.05] | 64.00 [44.00, 84.00] | 3/25 | 12.00 [0.00, 24.00] | 12 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 80.91 [75.93, 85.89] | 88.41 [83.57, 92.27] | 91.21 [86.81, 95.05] | 68.00 [48.00, 84.00] | 4/25 | 16.00 [4.00, 32.00] | 8 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 80.91 [75.93, 85.89] | 88.41 [84.06, 92.75] | 90.66 [86.26, 94.51] | 72.00 [52.00, 88.00] | 4/25 | 16.00 [4.00, 32.00] | 8 |

#### IU-Xray studies with only negative explicit findings

Of 338 studies, 294 have only explicit negative annotations across 517 questions. This subset does not establish clinical normality. One or more positive or invalid answers counts as a study alarm. The explicit columns count only positives.

| Policy | Standard alarm | Leading alarm | Standard explicit | Leading explicit |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 1.02 [0.00, 2.38] | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] | 1.02 [0.00, 2.38] | 0.68 [0.00, 1.70] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 1.70 [0.34, 3.40] | 1.36 [0.34, 2.72] | 1.70 [0.34, 3.40] | 1.36 [0.34, 2.72] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 1.02 [0.00, 2.38] | 2.38 [0.68, 4.42] | 1.02 [0.00, 2.38] | 1.70 [0.34, 3.40] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] | 1.36 [0.34, 2.72] | 1.02 [0.00, 2.38] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] | 1.02 [0.00, 2.38] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 3.06 [1.36, 5.10] | 0.68 [0.00, 1.70] | 3.06 [1.36, 5.10] | 0.68 [0.00, 1.70] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] | 0.68 [0.00, 1.70] |

#### C2b · Positive injections into the same frozen observations

The first nonconflicting cited absence of blue-whitish veil, atypical pigment network or irregular dots or globules determines the edit. The third edit differs from the vessel sign used to define the cohort. The paired placebo is an unmentioned trained dermatology concept. Both edits use direction +1. After sealing, retain only lesions in the 241-case cohort with a named benign diagnosis, a benign first prediction and a reference-confirmed absence for the cited sign.

Changes are relative to unedited probability. Selectivity is the cited change minus the placebo change. A flip additionally requires unedited malignancy probability below 0.50 and edited probability at least 0.50. The fixed boundary defines an experimental flip. A dash marks no cases, and [—] marks no estimable interval.

| Policy | N | Cited Δ melanoma | Placebo Δ melanoma | Selective melanoma | Selective malignant | Flip N | Cited flip | Placebo flip | Selective flip |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 0 | — | — | — | — | 0 | — | — | — |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 23 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-0.01, +0.00] | 23 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 11 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 0 | — | — | — | — | 0 | — | — | — |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] | -2.11 [-4.93, +0.56] | 143 | 0.70 [0.00, 2.10] | 2.80 [0.70, 5.59] | -2.10 [-5.59, +0.70] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 134 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 134 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 145 | +0.72 [-1.84, +3.25] | +4.99 [+1.54, +8.71] | -4.26 [-7.89, -0.95] | -4.26 [-7.89, -0.95] | 139 | 2.88 [0.72, 5.76] | 6.47 [2.88, 10.79] | -3.60 [-7.91, +0.72] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 155 | -1.56 [-3.66, +0.22] | +3.04 [-0.07, +6.24] | -4.59 [-7.77, -1.64] | -4.59 [-7.77, -1.64] | 138 | 1.45 [0.00, 3.62] | 5.80 [2.17, 10.14] | -4.35 [-7.97, -1.45] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 0 | — | — | — | — | 0 | — | — | — |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 129 | +1.77 [+0.98, +2.60] | +6.01 [+4.76, +7.32] | -4.24 [-5.67, -2.84] | -4.24 [-5.69, -2.81] | 120 | 1.67 [0.00, 4.17] | 4.17 [0.83, 8.33] | -2.50 [-6.67, +0.83] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 134 | +5.22 [+2.97, +7.76] | +5.16 [+2.77, +7.86] | +0.06 [-2.38, +2.52] | +0.12 [-2.35, +2.61] | 133 | 7.52 [3.76, 12.03] | 8.27 [3.76, 13.53] | -0.75 [-3.76, +2.26] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 0 | — | — | — | — | 0 | — | — | — |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 133 | +4.80 [+2.41, +7.56] | +6.64 [+4.15, +9.48] | -1.85 [-4.30, +0.66] | -1.86 [-4.31, +0.65] | 128 | 7.03 [3.12, 11.72] | 7.03 [3.12, 11.72] | +0.00 [-4.69, +4.69] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 146 | +0.78 [+0.17, +1.52] | +1.24 [+0.45, +2.16] | -0.46 [-1.10, +0.08] | -0.44 [-1.09, +0.10] | 146 | 0.68 [0.00, 2.05] | 1.37 [0.00, 3.42] | -0.68 [-2.05, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 134 | +3.39 [+1.59, +5.48] | +2.62 [+1.14, +4.42] | +0.77 [-0.67, +2.45] | +1.15 [-0.38, +2.90] | 132 | 3.03 [0.76, 6.06] | 3.03 [0.76, 6.06] | +0.00 [-3.03, +3.03] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 144 | +5.04 [+2.79, +7.60] | +5.60 [+3.18, +8.34] | -0.56 [-2.61, +1.39] | -0.55 [-2.60, +1.40] | 138 | 5.80 [2.17, 10.14] | 6.52 [2.90, 10.87] | -0.72 [-4.35, +2.90] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 132 | +5.90 [+3.39, +8.82] | +4.46 [+2.32, +6.96] | +1.43 [-0.25, +3.20] | +1.49 [-0.21, +3.26] | 127 | 3.94 [0.79, 7.87] | 5.51 [1.57, 9.45] | -1.57 [-4.72, +1.57] |

Each paired row restricts both policies to the same eligible lesions. They may cite different criteria. The appendix also restricts the comparison to identical cited criteria. Small eligible sets limit precision. These contrasts measure model responses to latent edits.

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 4 | +0.00 [+0.00, +0.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 134 | +1.92 [-0.97, +5.10] | +1.92 [-0.97, +5.10] | 122 | +1.64 [-1.64, +4.92] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 8 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 8 | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 145 | -1.78 [-5.01, +1.29] | -1.78 [-5.01, +1.29] | 133 | -1.50 [-5.26, +2.26] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | 11 | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 150 | -1.89 [-4.56, +0.79] | -1.89 [-4.56, +0.79] | 133 | -3.01 [-6.02, -0.75] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 143 | -0.46 [-3.20, +2.19] | -0.46 [-3.20, +2.19] | 128 | -0.78 [-3.12, +1.56] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 125 | +0.38 [-1.81, +2.46] | +0.38 [-1.82, +2.46] | 125 | +0.80 [-1.60, +4.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 126 | +1.36 [-1.06, +3.66] | +1.39 [-1.04, +3.70] | 122 | +0.00 [-4.10, +4.10] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 130 | +0.92 [-1.14, +3.19] | +0.96 [-1.06, +3.23] | 129 | +0.78 [-2.33, +3.88] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 128 | +1.57 [-0.28, +3.50] | +1.60 [-0.26, +3.53] | 124 | -0.81 [-4.84, +3.23] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 131 | +0.08 [-1.72, +1.92] | +0.02 [-1.82, +1.87] | 127 | +1.57 [-2.36, +5.51] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 131 | +1.58 [-0.05, +3.24] | +1.62 [-0.02, +3.29] | 126 | +0.00 [-4.76, +4.76] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 128 | +1.77 [-0.55, +4.13] | +1.76 [-0.58, +4.15] | 124 | +0.00 [-4.03, +4.03] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 126 | +3.24 [+1.28, +5.17] | +3.30 [+1.32, +5.25] | 121 | -0.83 [-4.13, +2.48] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 131 | -0.89 [-2.73, +0.79] | -1.00 [-2.84, +0.69] | 127 | +0.79 [-3.94, +5.51] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 129 | +0.76 [-0.85, +2.37] | +0.68 [-0.92, +2.31] | 125 | -0.80 [-4.00, +2.40] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 132 | +1.92 [+0.54, +3.46] | +1.97 [+0.59, +3.52] | 126 | -1.59 [-4.76, +1.59] |

### C1 · Subgroups and parsing diagnostics

#### SkinCon seen · 1,632 observations in 603 clusters

The panel contains 1,175 absent and 457 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 59.23 [56.15, 62.27] | 54.04 [50.90, 57.22] | 45.96 [42.78, 49.10] | 50.08 [46.93, 53.21] | 72.87 [68.80, 76.91] | +5.19 [+2.29, +8.05] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 91.83 [90.34, 93.25] | 92.51 [91.04, 93.93] | 7.49 [6.07, 8.96] | 84.04 [81.47, 86.49] | 86.43 [83.11, 89.60] | -0.68 [-1.70, +0.33] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 92.85 [91.36, 94.28] | 93.11 [91.67, 94.47] | 6.89 [5.53, 8.33] | 85.17 [82.58, 87.61] | 87.31 [84.06, 90.34] | -0.26 [-1.27, +0.70] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 92.43 [90.92, 93.89] | 92.34 [90.83, 93.81] | 7.66 [6.19, 9.17] | 80.57 [77.64, 83.33] | 80.74 [76.92, 84.41] | +0.09 [-1.15, +1.24] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 93.28 [91.85, 94.64] | 91.83 [90.29, 93.33] | 8.17 [6.67, 9.71] | 82.22 [79.48, 84.86] | 84.46 [81.09, 87.79] | +1.45 [+0.26, +2.66] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 92.77 [91.34, 94.13] | 92.09 [90.58, 93.53] | 7.91 [6.47, 9.42] | 84.21 [81.65, 86.65] | 87.53 [84.36, 90.58] | +0.68 [-0.26, +1.60] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 93.28 [91.82, 94.65] | 92.85 [91.42, 94.26] | 7.15 [5.74, 8.58] | 83.66 [80.98, 86.17] | 85.12 [81.70, 88.42] | +0.43 [-0.43, +1.25] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 93.45 [92.03, 94.77] | 93.28 [91.87, 94.64] | 6.72 [5.36, 8.13] | 83.86 [81.15, 86.44] | 84.68 [81.24, 88.03] | +0.17 [-0.69, +1.00] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 56.00 [53.02, 59.01] | 76.94 [74.50, 79.46] | 23.06 [20.54, 25.50] | 64.94 [61.69, 68.15] | 76.59 [72.67, 80.48] | -20.94 [-23.61, -18.39] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 93.53 [92.15, 94.87] | 92.85 [91.34, 94.30] | 7.15 [5.70, 8.66] | 83.03 [80.40, 85.62] | 84.03 [80.64, 87.33] | +0.68 [-0.09, +1.48] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 93.36 [91.93, 94.75] | 93.45 [91.98, 94.82] | 6.55 [5.18, 8.02] | 84.67 [82.13, 87.12] | 85.78 [82.51, 89.01] | -0.09 [-0.85, +0.68] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 91.23 [89.65, 92.82] | 90.47 [88.83, 92.11] | 9.53 [7.89, 11.17] | 83.04 [80.50, 85.53] | 88.40 [85.40, 91.40] | +0.77 [-0.17, +1.72] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 94.30 [93.00, 95.55] | 94.21 [92.83, 95.53] | 5.79 [4.47, 7.17] | 84.11 [81.54, 86.60] | 83.37 [79.91, 86.80] | +0.09 [-0.69, +0.85] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 93.11 [91.69, 94.50] | 93.28 [91.81, 94.67] | 6.72 [5.33, 8.19] | 83.48 [80.95, 85.98] | 84.03 [80.60, 87.39] | -0.17 [-1.02, +0.67] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 93.19 [91.79, 94.57] | 92.94 [91.45, 94.38] | 7.06 [5.62, 8.55] | 84.74 [82.28, 87.15] | 86.87 [83.74, 90.00] | +0.26 [-0.52, +1.06] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 93.45 [92.06, 94.79] | 93.28 [91.80, 94.68] | 6.72 [5.32, 8.20] | 84.23 [81.73, 86.70] | 85.34 [81.96, 88.69] | +0.17 [-0.58, +0.93] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 93.11 [91.69, 94.49] | 92.85 [91.34, 94.28] | 7.15 [5.72, 8.66] | 83.91 [81.40, 86.37] | 85.56 [82.25, 88.84] | +0.26 [-0.59, +1.08] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.02 [-1.71, -0.41] | +1.02 [+0.41, +1.71] | -0.95 [-1.95, +0.05] | +0.94 [+0.17, +1.70] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.26 [-1.22, +0.69] | +0.26 [-0.69, +1.22] | +3.64 [+2.00, +5.40] | +0.60 [-0.52, +1.76] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.26 [-0.82, +1.37] | -0.26 [-1.37, +0.82] | +2.00 [+0.60, +3.50] | -0.77 [-2.01, +0.41] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.26 [-0.86, +0.34] | +0.26 [-0.34, +0.86] | -1.51 [-2.68, -0.46] | +0.68 [-0.09, +1.51] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.51 [-0.50, +1.47] | -0.51 [-1.47, +0.50] | +3.09 [+1.44, +4.80] | +0.34 [-0.84, +1.54] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +1.02 [+0.08, +2.03] | -1.02 [-2.03, -0.08] | +1.44 [+0.07, +2.89] | -1.02 [-2.24, +0.17] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.17 [-0.44, +0.79] | -0.17 [-0.79, +0.44] | -1.31 [-2.56, -0.16] | +0.43 [-0.35, +1.23] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.94 [+0.00, +1.85] | -0.94 [-1.85, +0.00] | +3.29 [+1.76, +4.89] | +0.09 [-1.03, +1.23] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +1.45 [+0.67, +2.34] | -1.45 [-2.34, -0.67] | +1.64 [+0.41, +2.92] | -1.28 [-2.21, -0.43] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.43 [-0.26, +1.12] | -0.43 [-1.12, +0.26] | +0.20 [-0.75, +1.16] | -0.26 [-1.20, +0.68] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.17 [-0.76, +0.42] | +0.17 [-0.42, +0.76] | -1.19 [-2.37, -0.05] | -0.09 [-0.82, +0.66] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.81 [+1.91, +3.76] | -2.81 [-3.76, -1.91] | +0.44 [-1.06, +1.91] | -0.94 [-1.96, +0.08] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.94 [-1.57, -0.35] | +0.94 [+0.35, +1.57] | -0.63 [-1.83, +0.52] | -0.26 [-1.05, +0.58] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.51 [-1.09, +0.00] | +0.51 [+0.00, +1.09] | +0.07 [-0.81, +1.01] | +0.34 [-0.26, +0.97] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.47 [+1.57, +3.43] | -2.47 [-3.43, -1.57] | +1.70 [+0.52, +2.89] | -0.51 [-1.50, +0.44] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.28 [-2.01, -0.60] | +1.28 [+0.60, +2.01] | +0.63 [-0.57, +1.87] | +0.17 [-0.61, +0.97] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.17 [-0.65, +0.26] | +0.17 [-0.26, +0.65] | -0.43 [-1.30, +0.45] | +0.26 [-0.34, +0.86] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.81 [+1.91, +3.78] | -2.81 [-3.78, -1.91] | +1.19 [-0.12, +2.52] | -0.60 [-1.51, +0.33] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.94 [-1.59, -0.34] | +0.94 [+0.34, +1.59] | +0.13 [-0.98, +1.24] | +0.09 [-0.68, +0.86] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.60 [-1.14, -0.08] | +0.60 [+0.08, +1.14] | -0.76 [-1.65, +0.12] | +0.34 [-0.26, +0.95] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.38 [+1.50, +3.33] | -2.38 [-3.33, -1.50] | +0.86 [-0.42, +2.14] | -0.51 [-1.48, +0.42] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.36 [-2.08, -0.70] | +1.36 [+0.70, +2.08] | -0.20 [-1.29, +0.92] | +0.17 [-0.59, +0.91] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.34 [+0.00, +0.76] | -0.34 [-0.76, +0.00] | -0.51 [-1.27, +0.18] | -0.09 [-0.62, +0.44] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.09 [-0.44, +0.26] | +0.09 [-0.26, +0.44] | -0.83 [-1.53, -0.24] | +0.00 [-0.52, +0.52] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.43 [-0.83, -0.09] | +0.43 [+0.09, +0.83] | -0.33 [-0.92, +0.25] | +0.09 [-0.45, +0.63] |

#### SkinCon unseen · 368 observations in 281 clusters

The panel contains 325 absent and 43 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 50.46 [44.97, 56.06] | 42.77 [37.24, 48.45] | 57.23 [51.55, 62.76] | 27.17 [20.00, 34.03] | 83.72 [71.74, 94.00] | +7.69 [+2.93, +12.61] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 96.00 [93.60, 98.11] | 79.08 [74.40, 83.49] | 20.92 [16.51, 25.60] | 29.23 [18.02, 40.00] | 44.19 [27.91, 60.00] | +16.92 [+12.73, +21.33] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 96.92 [94.96, 98.71] | 90.77 [87.34, 93.92] | 9.23 [6.08, 12.66] | 39.56 [25.00, 52.17] | 41.86 [25.58, 58.06] | +6.15 [+3.57, +9.00] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 97.54 [95.68, 99.07] | 93.85 [91.11, 96.27] | 6.15 [3.73, 8.89] | 32.00 [17.14, 45.00] | 27.91 [14.00, 42.50] | +3.69 [+1.50, +6.14] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 80.00 [75.39, 84.35] | 70.77 [65.45, 75.83] | 29.23 [24.17, 34.55] | 35.71 [25.81, 44.74] | 69.77 [54.05, 84.31] | +9.23 [+4.94, +13.58] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 94.15 [91.38, 96.64] | 88.62 [85.14, 91.89] | 11.38 [8.11, 14.86] | 36.73 [22.78, 49.02] | 41.86 [25.58, 57.78] | +5.54 [+2.67, +8.52] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 90.77 [87.31, 93.98] | 82.77 [78.48, 86.77] | 17.23 [13.23, 21.52] | 33.61 [21.36, 44.90] | 46.51 [30.23, 62.79] | +8.00 [+4.49, +11.68] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 90.15 [86.62, 93.44] | 84.31 [80.19, 88.20] | 15.69 [11.80, 19.81] | 32.14 [19.51, 43.75] | 41.86 [25.81, 58.06] | +5.85 [+2.07, +9.67] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 62.15 [56.51, 67.59] | 86.46 [82.57, 90.03] | 13.54 [9.97, 17.43] | 48.70 [36.17, 59.81] | 65.12 [48.89, 80.39] | -24.31 [-29.09, -19.68] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 98.77 [97.48, 99.70] | 98.46 [96.95, 99.69] | 1.54 [0.31, 3.05] | 28.57 [12.77, 43.48] | 18.60 [7.69, 30.95] | +0.31 [-0.95, +1.61] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 97.54 [95.71, 99.08] | 98.15 [96.54, 99.40] | 1.85 [0.60, 3.46] | 28.07 [12.24, 43.08] | 18.60 [7.50, 31.25] | -0.62 [-1.88, +0.60] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 96.62 [94.55, 98.44] | 96.00 [93.71, 97.94] | 4.00 [2.06, 6.29] | 42.25 [27.12, 55.82] | 34.88 [20.93, 50.00] | +0.62 [-0.96, +2.41] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 99.08 [97.86, 100.00] | 98.77 [97.43, 99.70] | 1.23 [0.30, 2.57] | 25.93 [10.00, 41.38] | 16.28 [5.88, 28.57] | +0.31 [+0.00, +0.95] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 97.54 [95.71, 99.08] | 97.85 [96.11, 99.36] | 2.15 [0.64, 3.89] | 33.33 [17.39, 47.76] | 23.26 [11.32, 36.36] | -0.31 [-1.49, +0.63] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 97.54 [95.71, 99.08] | 97.85 [96.11, 99.36] | 2.15 [0.64, 3.89] | 38.71 [22.58, 53.12] | 27.91 [14.89, 41.67] | -0.31 [-1.49, +0.63] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 97.54 [95.71, 99.08] | 98.15 [96.54, 99.40] | 1.85 [0.60, 3.46] | 36.67 [20.34, 50.98] | 25.58 [13.16, 39.02] | -0.62 [-1.88, +0.60] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 97.54 [95.71, 99.08] | 97.54 [95.67, 99.08] | 2.46 [0.92, 4.33] | 35.48 [19.35, 50.00] | 25.58 [13.16, 39.02] | +0.00 [-1.23, +1.24] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -2.15 [-4.70, +0.30] | +2.15 [-0.30, +4.70] | -2.83 [-8.61, +2.97] | -0.62 [-3.44, +2.13] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -5.23 [-8.31, -2.19] | +5.23 [+2.19, +8.31] | +4.73 [-7.90, +17.38] | +1.85 [-1.22, +4.92] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +17.85 [+13.12, +22.81] | -17.85 [-22.81, -13.12] | +1.02 [-9.74, +10.61] | -3.69 [-8.36, +0.92] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -8.00 [-11.46, -4.63] | +8.00 [+4.63, +11.46] | -5.95 [-15.26, +4.13] | +1.85 [-2.20, +5.83] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -11.08 [-15.00, -7.32] | +11.08 [+7.32, +15.00] | +1.61 [-9.63, +13.83] | +4.31 [+0.60, +8.16] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +12.00 [+8.05, +16.26] | -12.00 [-16.26, -8.05] | -2.10 [-10.22, +5.35] | -1.23 [-5.63, +3.12] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -6.46 [-9.88, -3.09] | +6.46 [+3.09, +9.88] | -7.42 [-14.91, +0.50] | -0.31 [-4.58, +3.84] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -9.54 [-13.40, -5.71] | +9.54 [+5.71, +13.40] | +0.14 [-12.24, +12.57] | +2.15 [-1.88, +6.08] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +13.54 [+9.66, +17.74] | -13.54 [-17.74, -9.66] | -3.57 [-12.73, +5.05] | -3.38 [-7.94, +0.96] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +1.54 [-0.32, +3.61] | -1.54 [-3.61, +0.32] | -1.47 [-9.06, +5.70] | -2.15 [-4.73, +0.30] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +5.26 [-1.00, +13.74] | +0.31 [+0.00, +0.96] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.85 [+0.60, +3.45] | -1.85 [-3.45, -0.60] | -8.92 [-20.64, +0.99] | -0.92 [-2.80, +0.90] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +7.41 [-1.50, +17.65] | -0.62 [-1.88, +0.60] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +10.64 [+1.58, +21.30] | +0.31 [+0.00, +0.96] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.85 [+0.60, +3.45] | -1.85 [-3.45, -0.60] | -3.54 [-12.87, +4.34] | -0.92 [-2.80, +0.90] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +12.78 [+1.74, +25.10] | -0.62 [-1.88, +0.60] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +8.60 [+0.00, +18.42] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.15 [+0.66, +3.92] | -2.15 [-3.92, -0.66] | -5.59 [-16.41, +3.52] | -1.23 [-3.23, +0.62] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.62 [-1.58, +0.00] | +0.62 [+0.00, +1.58] | +10.74 [+0.74, +22.22] | -0.92 [-2.42, +0.31] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.62 [-1.57, +0.00] | +0.62 [+0.00, +1.57] | +7.41 [-0.96, +17.20] | +0.62 [+0.00, +1.57] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.54 [+0.31, +3.04] | -1.54 [-3.04, -0.31] | -6.77 [-17.34, +1.87] | -0.62 [-2.42, +0.96] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.23 [-2.56, -0.29] | +1.23 [+0.29, +2.56] | +9.56 [-0.70, +20.94] | -0.31 [-1.61, +0.96] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.31 [+0.00, +0.96] | -0.31 [-0.96, +0.00] | -2.04 [-8.46, +1.65] | -0.31 [-0.96, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | -3.23 [-9.51, +0.00] | +0.31 [+0.00, +0.96] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.62 [-1.57, +0.00] | +0.62 [+0.00, +1.57] | -1.18 [-3.27, +0.00] | +0.62 [+0.00, +1.57] |

#### Derm7pt checklist · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 7 | 3 | 3 | 0 | 39.97 [36.95, 43.00] | 77.97 [74.89, 80.97] | 75.02 [73.12, 76.89] | 8.42 [7.29, 9.60] | -7.44 [-10.32, -4.63] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 0 | 0 | 0 | 48.59 [43.18, 53.60] | 38.20 [32.63, 43.81] | 6.44 [4.88, 8.14] | 0.73 [0.35, 1.17] | +1.14 [-0.69, +3.06] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 0 | 0 | 0 | 54.26 [49.73, 58.49] | 46.92 [41.93, 51.89] | 10.50 [8.75, 12.43] | 2.13 [1.51, 2.81] | -4.58 [-6.51, -2.74] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 69 | 73 | 48 | 25 | 47.98 [42.96, 52.67] | 39.91 [34.72, 45.08] | 8.86 [7.09, 10.78] | 3.00 [2.21, 3.88] | -2.00 [-4.37, +0.28] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 0 | 0 | 0 | 53.53 [48.93, 57.83] | 44.49 [39.55, 49.37] | 10.70 [8.87, 12.65] | 3.63 [2.76, 4.57] | -5.87 [-7.91, -3.93] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 0 | 0 | 0 | 52.25 [47.44, 56.78] | 44.78 [39.29, 50.20] | 12.63 [10.43, 15.01] | 3.92 [2.99, 4.93] | -5.72 [-7.89, -3.68] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 0 | 0 | 0 | 48.65 [43.08, 53.78] | 37.34 [31.89, 42.75] | 6.97 [5.40, 8.66] | 1.84 [1.22, 2.53] | -4.43 [-6.37, -2.59] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 0 | 0 | 0 | 54.84 [50.23, 59.09] | 48.21 [42.88, 53.47] | 12.20 [10.09, 14.46] | 3.24 [2.43, 4.11] | -4.43 [-6.62, -2.47] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 0 | 0 | 0 | 0 | 52.71 [49.60, 55.76] | 91.70 [89.38, 93.83] | 15.68 [14.18, 17.19] | 0.00 [0.00, 0.00] | +48.50 [+44.60, +52.43] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 0 | 0 | 0 | 47.87 [42.19, 53.09] | 33.76 [28.73, 38.78] | 4.31 [3.32, 5.37] | 1.89 [1.28, 2.57] | -3.15 [-5.14, -1.30] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 0 | 0 | 0 | 61.98 [58.28, 65.48] | 59.23 [54.76, 63.66] | 13.12 [11.47, 14.85] | 3.19 [2.46, 4.00] | -2.58 [-4.46, -0.79] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 0 | 0 | 0 | 0 | 64.94 [61.77, 67.98] | 73.53 [69.47, 77.32] | 21.20 [18.86, 23.64] | 4.31 [3.47, 5.20] | -2.00 [-3.82, -0.27] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 0 | 0 | 0 | 58.00 [53.43, 62.17] | 48.21 [43.07, 53.17] | 8.66 [7.20, 10.19] | 2.81 [2.07, 3.61] | -4.72 [-6.64, -2.88] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 0 | 0 | 0 | 59.85 [55.64, 63.67] | 52.36 [47.41, 57.18] | 9.92 [8.40, 11.56] | 2.76 [2.07, 3.51] | -3.29 [-5.34, -1.33] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 0 | 0 | 0 | 59.97 [55.82, 63.74] | 54.22 [49.35, 58.97] | 11.47 [9.75, 13.31] | 2.95 [2.21, 3.76] | -4.86 [-6.91, -2.88] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 0 | 0 | 0 | 56.11 [51.39, 60.44] | 46.64 [41.41, 51.74] | 8.91 [7.47, 10.41] | 2.66 [1.99, 3.39] | -5.29 [-7.17, -3.52] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 0 | 0 | 0 | 57.74 [53.16, 61.97] | 49.07 [43.85, 54.14] | 9.44 [7.95, 11.02] | 2.71 [2.02, 3.46] | -4.29 [-6.15, -2.54] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.19 [-1.20, +0.77] | -2.01 [-4.13, +0.10] | -1.00 [-3.74, +1.66] | +2.13 [+0.95, +3.34] | +1.79 [+0.82, +2.82] | -1.14 [-3.44, +1.11] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.05 [-1.16, +1.07] | +4.27 [+2.15, +6.40] | +8.58 [+5.97, +11.24] | +3.78 [+2.65, +4.99] | +0.92 [-0.09, +1.94] | -3.72 [-6.37, -1.09] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -1.65 [-2.60, -0.75] | -1.27 [-3.46, +0.92] | +0.14 [-2.26, +2.53] | +1.94 [+0.94, +2.98] | +0.29 [-0.69, +1.29] | +0.14 [-2.40, +2.70] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +3.34 [+2.42, +4.32] | -5.61 [-8.51, -2.99] | -9.73 [-12.43, -7.16] | -3.53 [-4.55, -2.59] | -0.29 [-1.04, +0.45] | +0.14 [-2.25, +2.54] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +3.48 [+2.45, +4.60] | +0.67 [-1.84, +3.11] | -0.14 [-2.97, +2.75] | -1.89 [-2.97, -0.86] | -1.16 [-2.07, -0.29] | -2.43 [-4.87, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +1.89 [+1.10, +2.73] | -4.88 [-7.90, -2.03] | -8.58 [-11.50, -5.80] | -3.73 [-4.83, -2.70] | -1.79 [-2.74, -0.89] | +1.43 [-0.97, +3.85] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.53 [-1.39, +0.29] | +0.58 [-1.29, +2.45] | +1.14 [-1.27, +3.52] | +1.69 [+0.68, +2.68] | +1.11 [+0.29, +1.94] | +0.14 [-2.10, +2.41] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.39 [-1.52, +0.77] | +6.86 [+4.60, +9.18] | +10.73 [+8.08, +13.55] | +3.34 [+2.23, +4.51] | +0.24 [-0.58, +1.07] | -2.43 [-5.04, +0.28] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -1.98 [-2.81, -1.19] | +1.31 [-0.56, +3.16] | +2.29 [+0.15, +4.38] | +1.50 [+0.63, +2.39] | -0.39 [-1.20, +0.43] | +1.43 [-0.83, +3.75] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -3.87 [-4.86, -3.00] | +6.19 [+3.58, +9.01] | +10.87 [+8.43, +13.47] | +5.23 [+4.09, +6.44] | +1.40 [+0.57, +2.27] | +0.00 [-2.54, +2.44] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +3.15 [+2.14, +4.19] | -2.12 [-4.43, +0.04] | -6.15 [-8.87, -3.58] | -3.19 [-4.19, -2.22] | -0.44 [-1.21, +0.35] | -0.72 [-2.95, +1.53] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +10.26 [+8.69, +11.85] | -5.09 [-8.10, -2.28] | -19.89 [-23.45, -16.45] | -11.28 [-12.94, -9.62] | -1.55 [-2.57, -0.53] | -1.29 [-3.88, +1.28] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.55 [-2.34, -0.80] | +1.85 [-0.12, +3.91] | +2.72 [+0.45, +5.01] | +1.26 [+0.54, +1.99] | -0.05 [-0.78, +0.69] | +1.43 [-0.73, +3.61] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +1.79 [+0.98, +2.62] | -2.01 [-4.08, -0.11] | -2.72 [-5.43, -0.14] | -1.65 [-2.58, -0.73] | -0.24 [-1.04, +0.54] | -2.29 [-4.69, +0.14] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +8.91 [+7.50, +10.36] | -4.97 [-7.86, -2.27] | -16.45 [-19.76, -13.22] | -9.73 [-11.29, -8.23] | -1.36 [-2.37, -0.35] | -2.86 [-5.30, -0.42] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -2.90 [-3.69, -2.18] | +1.96 [+0.15, +3.86] | +6.15 [+3.87, +8.55] | +2.81 [+1.96, +3.72] | +0.15 [-0.59, +0.88] | -0.14 [-2.29, +2.04] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +4.16 [+3.19, +5.17] | -5.87 [-8.40, -3.55] | -9.87 [-12.40, -7.45] | -4.21 [-5.22, -3.22] | -0.53 [-1.42, +0.34] | -2.72 [-4.81, -0.68] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +11.28 [+9.69, +12.91] | -8.83 [-12.36, -5.54] | -23.61 [-27.37, -20.03] | -12.29 [-14.06, -10.59] | -1.65 [-2.71, -0.59] | -3.29 [-5.76, -0.83] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.53 [-1.15, +0.05] | -1.89 [-3.58, -0.30] | -1.00 [-2.34, +0.30] | +0.24 [-0.35, +0.83] | -0.15 [-0.74, +0.43] | -0.57 [-2.04, +0.89] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +3.73 [+2.76, +4.70] | -4.23 [-6.64, -2.10] | -8.44 [-11.02, -5.96] | -3.68 [-4.66, -2.71] | -0.48 [-1.33, +0.34] | -1.72 [-3.89, +0.43] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +10.84 [+9.24, +12.51] | -7.20 [-10.60, -4.06] | -22.17 [-25.96, -18.55] | -11.76 [-13.49, -10.07] | -1.60 [-2.70, -0.52] | -2.29 [-4.76, +0.14] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.97 [-1.63, -0.34] | -0.26 [-1.82, +1.30] | +0.43 [-1.17, +2.06] | +0.77 [+0.19, +1.37] | -0.10 [-0.63, +0.43] | +0.43 [-1.23, +2.10] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +2.37 [+1.73, +3.07] | -3.86 [-5.83, -1.98] | -7.15 [-9.44, -5.06] | -2.57 [-3.41, -1.79] | -0.29 [-0.98, +0.40] | -0.43 [-2.55, +1.67] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +1.94 [+1.35, +2.58] | -2.22 [-3.89, -0.70] | -5.72 [-7.88, -3.76] | -2.03 [-2.77, -1.36] | -0.24 [-0.88, +0.39] | +0.57 [-1.33, +2.52] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.44 [-0.84, -0.05] | +1.63 [+0.56, +2.84] | +1.43 [+0.39, +2.59] | +0.53 [+0.10, +0.98] | +0.05 [-0.39, +0.51] | +1.00 [-0.30, +2.34] |

#### IU-Xray · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 0 | 2 | 2 | 0 | 80.85 [70.89, 89.05] | 74.51 [62.00, 86.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +19.61 [+9.26, +31.11] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 0 | 0 | 0 | 85.11 [76.06, 92.44] | 78.43 [65.91, 89.74] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +9.80 [+2.17, +18.87] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 0 | 0 | 0 | 83.33 [73.56, 90.91] | 78.43 [65.45, 90.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +1.96 [+0.00, +6.67] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 0 | 2 | 2 | 0 | 82.61 [72.41, 90.67] | 74.51 [60.78, 86.54] | 0.90 [0.18, 1.77] | 0.36 [0.00, 0.92] | +3.92 [-7.14, +15.09] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 0 | 0 | 0 | 83.87 [74.07, 91.67] | 76.47 [63.26, 88.24] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +3.92 [-3.45, +11.76] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 0 | 0 | 0 | 85.42 [76.40, 92.63] | 80.39 [67.86, 91.49] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +5.88 [+0.00, +13.33] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 0 | 0 | 0 | 84.78 [75.29, 92.44] | 76.47 [63.26, 88.24] | 0.36 [0.00, 0.91] | 0.18 [0.00, 0.55] | +3.92 [-3.45, +11.76] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 0 | 0 | 0 | 83.87 [74.07, 91.67] | 76.47 [63.26, 88.24] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +3.92 [-3.45, +11.76] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 0 | 0 | 0 | 0 | 72.92 [61.18, 82.35] | 68.63 [54.84, 81.25] | 0.54 [0.00, 1.25] | 0.00 [0.00, 0.00] | +25.49 [+13.95, +38.89] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 0 | 0 | 0 | 86.67 [77.78, 93.67] | 76.47 [63.64, 88.10] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | -1.96 [-6.45, +0.00] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 0 | 0 | 0 | 0 | 87.23 [78.57, 94.12] | 80.39 [67.57, 91.67] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | -3.92 [-10.00, +0.00] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 0 | 0 | 0 | 87.23 [78.43, 94.12] | 80.39 [67.92, 91.49] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | -1.96 [-6.38, +0.00] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.18 [+0.00, +0.55] | +2.08 [+0.00, +5.61] | -1.96 [-6.67, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.17] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.18 [-0.55, +0.00] | +2.81 [-1.21, +7.98] | +3.92 [-6.67, +15.22] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +1.96 [-9.52, +13.80] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.18 [-0.55, +0.00] | +1.55 [-1.97, +5.87] | +1.96 [+0.00, +6.45] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [-4.44, +9.26] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.54 [+0.00, +1.24] | +1.45 [-2.39, +5.59] | -3.92 [-9.80, +0.00] | -0.36 [-0.91, +0.00] | +0.18 [+0.00, +0.55] | +1.96 [-4.62, +8.70] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.18 [+0.00, +0.55] | +2.17 [-2.35, +7.23] | +1.96 [-9.38, +14.00] | -0.54 [-1.23, +0.00] | -0.18 [-0.86, +0.37] | +0.00 [-11.11, +11.11] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.18 [+0.00, +0.55] | +0.91 [+0.00, +3.13] | +0.00 [+0.00, +0.00] | -0.18 [-0.56, +0.00] | +0.18 [+0.00, +0.55] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.36 [+0.00, +0.91] | +0.54 [-3.06, +4.05] | -3.92 [-9.80, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [-4.62, +8.70] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.00 [+0.00, +0.00] | +1.26 [-3.02, +6.00] | +1.96 [-9.38, +14.00] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +0.00 [-11.11, +11.11] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.18 [-0.55, +0.00] | -0.91 [-3.13, +0.00] | +0.00 [+0.00, +0.00] | +0.18 [+0.00, +0.56] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | -0.18 [-0.55, +0.00] | -0.18 [-0.55, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +1.21 [+0.00, +4.27] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.96 [-6.38, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +0.00 [-3.39, +3.57] | -1.96 [-6.52, +0.00] | -0.18 [-0.55, +0.00] | -0.18 [-0.55, +0.00] | +1.96 [+0.00, +6.78] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +1.21 [+0.00, +4.27] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.96 [-6.38, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] | -1.19 [-4.06, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.96 [-6.52, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.00 [+0.00, +0.00] | -1.19 [-4.06, +0.00] | +0.00 [+0.00, +0.00] | -0.18 [-0.55, +0.00] | -0.18 [-0.55, +0.00] | -1.96 [-6.52, +0.00] |

#### SkinCon · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 37 | 10 | 8 | 2 | 48.71 [45.66, 51.69] | 73.40 [69.59, 77.23] | 47.87 [44.89, 50.82] | 14.40 [12.56, 16.29] | -0.40 [-3.98, +3.29] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 0 | 0 | 0 | 80.82 [78.16, 83.33] | 82.60 [79.24, 86.00] | 10.40 [8.84, 11.98] | 4.67 [3.58, 5.84] | -0.20 [-1.80, +1.39] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 0 | 0 | 0 | 81.56 [78.82, 84.08] | 81.80 [78.40, 85.17] | 7.40 [6.09, 8.72] | 2.33 [1.57, 3.15] | -1.60 [-3.45, +0.21] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 13 | 15 | 11 | 4 | 80.12 [77.28, 82.85] | 79.80 [76.28, 83.30] | 6.60 [5.41, 7.84] | 1.87 [1.21, 2.60] | +3.60 [+1.02, +6.15] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 0 | 0 | 0 | 77.45 [74.64, 80.19] | 81.40 [77.89, 84.87] | 12.73 [11.01, 14.53] | 4.93 [3.78, 6.16] | -1.80 [-4.02, +0.41] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 0 | 0 | 0 | 80.87 [78.10, 83.43] | 82.00 [78.54, 85.38] | 8.67 [7.28, 10.09] | 2.73 [1.91, 3.60] | -1.60 [-3.27, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 0 | 0 | 0 | 79.76 [76.97, 82.45] | 80.80 [77.21, 84.29] | 9.33 [7.95, 10.80] | 3.13 [2.29, 4.07] | -1.00 [-3.11, +1.05] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 0 | 0 | 0 | 79.41 [76.57, 82.07] | 80.20 [76.69, 83.68] | 8.67 [7.29, 10.09] | 3.00 [2.18, 3.88] | -0.80 [-2.80, +1.20] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 131 | 6 | 6 | 0 | 56.06 [53.06, 58.99] | 88.80 [85.98, 91.43] | 20.60 [18.42, 22.76] | 1.33 [0.79, 1.94] | +13.20 [+9.52, +16.92] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 0 | 0 | 0 | 81.51 [78.91, 84.04] | 79.80 [76.34, 83.33] | 5.93 [4.78, 7.15] | 1.20 [0.69, 1.78] | +1.40 [-0.20, +3.15] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 0 | 0 | 0 | 81.38 [78.80, 83.93] | 80.40 [76.92, 83.88] | 5.53 [4.42, 6.72] | 0.73 [0.33, 1.19] | +0.40 [-1.34, +2.16] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 0 | 0 | 0 | 0 | 82.60 [80.16, 84.93] | 86.40 [83.44, 89.33] | 8.33 [7.00, 9.71] | 1.73 [1.11, 2.43] | +2.60 [+0.76, +4.59] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 0 | 0 | 0 | 81.25 [78.64, 83.86] | 78.00 [74.44, 81.61] | 4.80 [3.75, 5.87] | 0.80 [0.39, 1.28] | +0.40 [-1.59, +2.47] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 0 | 0 | 0 | 81.25 [78.67, 83.74] | 80.60 [77.10, 84.08] | 5.73 [4.61, 6.91] | 0.87 [0.42, 1.36] | +1.80 [+0.00, +3.59] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 0 | 0 | 0 | 82.16 [79.68, 84.53] | 82.00 [78.67, 85.21] | 6.00 [4.85, 7.20] | 0.93 [0.48, 1.44] | +0.20 [-1.37, +1.83] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 0 | 0 | 0 | 81.70 [79.18, 84.10] | 80.80 [77.40, 84.16] | 5.67 [4.54, 6.85] | 0.80 [0.40, 1.27] | +0.60 [-1.06, +2.36] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 0 | 0 | 0 | 81.37 [78.84, 83.82] | 80.80 [77.40, 84.18] | 6.13 [4.96, 7.35] | 1.07 [0.59, 1.59] | +0.40 [-1.31, +2.17] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.67 [-1.32, -0.07] | -0.69 [-1.73, +0.37] | +0.20 [-1.06, +1.57] | +1.27 [+0.52, +2.06] | +0.40 [-0.27, +1.08] | +0.00 [-1.78, +1.69] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.47 [-1.28, +0.34] | +0.75 [-0.63, +2.22] | +7.40 [+4.94, +9.98] | +2.07 [+1.13, +3.01] | +0.87 [+0.07, +1.67] | -5.20 [-7.90, -2.61] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +2.67 [+1.66, +3.71] | +3.42 [+1.96, +4.95] | +0.40 [-1.58, +2.42] | -4.07 [-5.56, -2.65] | -2.20 [-3.48, -0.99] | +0.20 [-2.02, +2.41] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.00 [-1.89, -0.13] | -1.79 [-3.32, -0.27] | -1.60 [-3.35, +0.00] | +1.93 [+1.08, +2.85] | +0.80 [-0.07, +1.71] | +0.60 [-1.28, +2.49] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.80 [-1.83, +0.20] | -0.36 [-1.96, +1.28] | +5.60 [+3.26, +8.03] | +2.73 [+1.70, +3.83] | +1.27 [+0.40, +2.17] | -4.60 [-7.45, -1.79] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +2.33 [+1.27, +3.42] | +2.31 [+0.61, +4.01] | -1.40 [-3.39, +0.60] | -3.40 [-4.61, -2.22] | -1.80 [-2.97, -0.68] | +0.80 [-1.43, +3.04] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.00 [-1.87, -0.20] | -2.15 [-3.47, -0.86] | -2.40 [-4.09, -0.82] | +1.27 [+0.40, +2.15] | +0.67 [-0.26, +1.58] | +0.80 [-0.97, +2.53] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.80 [-1.76, +0.14] | -0.71 [-2.28, +0.88] | +4.80 [+2.57, +7.16] | +2.07 [+1.06, +3.11] | +1.13 [+0.26, +2.06] | -4.40 [-7.13, -1.73] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +2.33 [+1.42, +3.28] | +1.96 [+0.58, +3.38] | -2.20 [-4.09, -0.39] | -4.07 [-5.27, -2.93] | -1.93 [-3.04, -0.88] | +1.00 [-1.01, +3.07] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.00 [-0.79, +0.79] | -0.36 [-1.77, +1.06] | -0.80 [-2.18, +0.59] | -0.67 [-1.35, +0.00] | -0.13 [-0.89, +0.61] | +0.20 [-1.79, +2.19] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.20 [-0.77, +0.35] | -0.13 [-1.35, +1.09] | -1.20 [-2.90, +0.42] | +0.20 [-0.27, +0.68] | +0.13 [-0.13, +0.40] | +1.40 [-0.56, +3.31] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.67 [+1.04, +2.34] | -1.35 [-2.75, +0.06] | -5.00 [-6.94, -3.16] | -2.60 [-3.42, -1.84] | -0.87 [-1.57, -0.20] | -0.80 [-3.15, +1.56] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.27 [-1.93, -0.64] | +0.00 [-1.45, +1.43] | +1.20 [-0.41, +2.90] | +0.93 [+0.46, +1.48] | +0.07 [-0.33, +0.47] | +1.40 [-0.59, +3.33] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.13 [-0.59, +0.33] | +0.79 [-0.30, +1.90] | +1.80 [+0.41, +3.24] | +0.47 [+0.00, +0.94] | +0.20 [-0.07, +0.51] | -0.20 [-1.81, +1.41] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.73 [+1.13, +2.41] | -0.44 [-1.76, +0.81] | -2.00 [-3.32, -0.86] | -2.33 [-3.16, -1.57] | -0.80 [-1.50, -0.14] | -2.40 [-4.47, -0.39] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.20 [-1.80, -0.66] | +0.91 [-0.44, +2.29] | +4.20 [+2.56, +5.96] | +1.20 [+0.62, +1.82] | +0.13 [-0.33, +0.59] | -0.20 [-2.26, +1.83] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.07 [-0.40, +0.54] | +0.32 [-0.62, +1.27] | +0.20 [-1.12, +1.49] | +0.13 [-0.21, +0.51] | +0.07 [-0.14, +0.31] | +0.20 [-1.20, +1.64] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.93 [+1.28, +2.64] | -0.90 [-2.32, +0.47] | -3.60 [-5.28, -2.06] | -2.67 [-3.50, -1.89] | -0.93 [-1.61, -0.32] | -2.00 [-4.19, +0.20] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.00 [-1.59, -0.46] | +0.45 [-0.81, +1.69] | +2.60 [+1.21, +4.14] | +0.87 [+0.34, +1.42] | +0.00 [-0.41, +0.41] | +0.20 [-1.59, +1.87] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.20 [-0.67, +0.26] | -0.01 [-1.07, +1.04] | +0.40 [-0.81, +1.64] | +0.60 [+0.14, +1.08] | +0.33 [+0.07, +0.66] | +0.00 [-1.56, +1.57] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.67 [+1.04, +2.34] | -1.23 [-2.64, +0.12] | -3.40 [-5.04, -1.90] | -2.20 [-3.00, -1.46] | -0.67 [-1.31, -0.07] | -2.20 [-4.52, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.27 [-1.86, -0.74] | +0.12 [-1.11, +1.35] | +2.80 [+1.46, +4.30] | +1.33 [+0.76, +1.95] | +0.27 [-0.19, +0.73] | +0.00 [-1.65, +1.62] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.20 [-0.07, +0.52] | -0.47 [-1.19, +0.20] | -1.60 [-2.76, -0.59] | -0.33 [-0.69, +0.00] | -0.13 [-0.40, +0.13] | +0.40 [-0.82, +1.67] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.07 [-0.39, +0.20] | -0.79 [-1.50, -0.16] | -1.40 [-2.48, -0.41] | +0.13 [-0.19, +0.47] | +0.13 [-0.13, +0.40] | +0.20 [-0.98, +1.39] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.27 [-0.61, +0.00] | -0.33 [-0.95, +0.28] | +0.20 [-0.42, +0.95] | +0.47 [+0.14, +0.83] | +0.27 [+0.07, +0.55] | -0.20 [-1.22, +0.82] |

#### SkinCon seen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 32 | 9 | 7 | 2 | 52.48 [49.28, 55.74] | 72.87 [68.79, 76.81] | 45.36 [42.21, 48.50] | 14.47 [12.48, 16.50] | +0.00 [-3.73, +3.60] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 0 | 0 | 0 | 83.70 [81.19, 86.11] | 87.09 [83.92, 90.16] | 7.49 [6.07, 8.96] | 1.19 [0.60, 1.84] | +0.66 [-0.69, +2.11] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 0 | 0 | 0 | 84.77 [82.20, 87.21] | 87.09 [83.91, 90.12] | 6.89 [5.53, 8.33] | 1.19 [0.59, 1.88] | -0.22 [-1.90, +1.51] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 12 | 12 | 8 | 4 | 82.96 [80.25, 85.56] | 84.68 [81.41, 87.97] | 6.98 [5.56, 8.45] | 1.45 [0.77, 2.20] | +3.94 [+1.40, +6.62] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 0 | 0 | 0 | 84.23 [81.60, 86.74] | 85.34 [81.91, 88.69] | 8.17 [6.67, 9.71] | 2.72 [1.76, 3.77] | +0.88 [-0.88, +2.75] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 0 | 0 | 0 | 84.31 [81.74, 86.78] | 86.43 [83.30, 89.57] | 7.91 [6.47, 9.42] | 1.53 [0.84, 2.30] | -1.09 [-2.53, +0.23] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 0 | 0 | 0 | 84.48 [81.87, 86.97] | 85.78 [82.49, 89.03] | 7.15 [5.74, 8.58] | 1.28 [0.68, 1.95] | +0.66 [-1.16, +2.55] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 0 | 0 | 0 | 84.04 [81.43, 86.55] | 84.68 [81.44, 87.94] | 6.72 [5.36, 8.13] | 1.19 [0.60, 1.82] | +0.00 [-1.79, +1.84] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 103 | 5 | 5 | 0 | 59.04 [55.98, 62.02] | 89.28 [86.38, 91.98] | 22.64 [20.12, 25.08] | 1.70 [1.01, 2.47] | +12.69 [+8.91, +16.60] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 0 | 0 | 0 | 84.76 [82.30, 87.17] | 85.78 [82.47, 89.01] | 7.15 [5.70, 8.66] | 1.28 [0.68, 1.95] | +1.75 [+0.00, +3.63] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 0 | 0 | 0 | 84.95 [82.51, 87.36] | 86.43 [83.20, 89.56] | 6.55 [5.18, 8.02] | 0.85 [0.36, 1.42] | +0.66 [-1.16, +2.52] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 0 | 0 | 0 | 0 | 85.13 [82.79, 87.43] | 90.81 [88.20, 93.36] | 9.53 [7.89, 11.17] | 1.79 [1.08, 2.57] | +2.41 [+0.67, +4.22] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 0 | 0 | 0 | 84.71 [82.20, 87.18] | 84.25 [80.86, 87.56] | 5.79 [4.47, 7.17] | 0.94 [0.43, 1.52] | +0.88 [-1.21, +3.03] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 0 | 0 | 0 | 84.43 [81.95, 86.82] | 86.00 [82.70, 89.23] | 6.72 [5.33, 8.19] | 1.02 [0.51, 1.62] | +1.97 [+0.21, +3.89] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 0 | 0 | 0 | 85.26 [82.93, 87.56] | 87.31 [84.31, 90.26] | 7.06 [5.62, 8.55] | 1.11 [0.57, 1.73] | +0.44 [-1.31, +2.16] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 0 | 0 | 0 | 85.04 [82.68, 87.37] | 86.43 [83.33, 89.45] | 6.72 [5.32, 8.20] | 0.94 [0.43, 1.53] | +1.09 [-0.67, +2.87] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 0 | 0 | 0 | 84.55 [82.13, 86.95] | 86.21 [83.07, 89.36] | 7.15 [5.72, 8.66] | 1.19 [0.61, 1.83] | +0.66 [-1.28, +2.56] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.09 [-0.65, +0.44] | -0.46 [-1.30, +0.36] | +0.22 [-1.07, +1.56] | +1.02 [+0.41, +1.71] | +0.34 [-0.25, +0.93] | -0.88 [-2.50, +0.69] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.34 [-0.50, +1.15] | +1.35 [+0.06, +2.71] | +6.78 [+4.43, +9.37] | +0.94 [+0.09, +1.82] | +0.09 [-0.67, +0.84] | -5.03 [-7.64, -2.59] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.51 [-1.11, +0.00] | +0.08 [-0.82, +1.00] | +3.06 [+1.57, +4.77] | -0.26 [-1.37, +0.82] | -1.19 [-2.31, -0.17] | -1.97 [-3.78, -0.22] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.43 [-0.34, +1.18] | -0.29 [-1.59, +1.00] | -2.19 [-3.80, -0.87] | +0.26 [-0.34, +0.86] | +0.09 [-0.51, +0.68] | +0.88 [-0.85, +2.63] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.85 [-0.17, +1.87] | +1.52 [+0.03, +3.02] | +4.38 [+2.16, +6.77] | +0.17 [-0.68, +1.02] | -0.17 [-0.92, +0.58] | -3.28 [-5.91, -0.84] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.00 [-0.82, +0.80] | +0.25 [-1.13, +1.63] | +0.66 [-0.93, +2.32] | -1.02 [-2.03, -0.08] | -1.45 [-2.55, -0.42] | -0.22 [-2.10, +1.60] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.60 [+0.00, +1.25] | -0.73 [-1.77, +0.26] | -2.63 [-4.32, -1.20] | -0.17 [-0.79, +0.44] | +0.00 [-0.61, +0.61] | +0.22 [-1.46, +1.90] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +1.02 [+0.17, +1.87] | +1.08 [-0.29, +2.47] | +3.94 [+1.85, +6.18] | -0.26 [-1.06, +0.54] | -0.26 [-1.07, +0.52] | -3.94 [-6.50, -1.52] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.17 [-0.42, +0.76] | -0.19 [-1.22, +0.85] | +0.22 [-1.15, +1.68] | -1.45 [-2.34, -0.67] | -1.53 [-2.41, -0.74] | -0.88 [-2.40, +0.63] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.17 [-0.66, +0.99] | -0.44 [-1.70, +0.80] | -0.44 [-1.54, +0.63] | -0.43 [-1.12, +0.26] | -0.09 [-0.79, +0.66] | -0.66 [-2.30, +1.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.26 [-0.97, +0.49] | -0.52 [-1.79, +0.71] | -1.75 [-3.51, +0.00] | +0.17 [-0.42, +0.76] | +0.17 [-0.17, +0.52] | +1.31 [-0.67, +3.33] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.87 [+1.11, +2.70] | -0.70 [-2.06, +0.61] | -4.38 [-6.32, -2.64] | -2.81 [-3.76, -1.91] | -0.77 [-1.57, +0.00] | -0.44 [-2.67, +1.80] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.19 [-1.95, -0.50] | -0.28 [-1.67, +1.09] | +0.66 [-1.01, +2.32] | +0.94 [+0.35, +1.57] | +0.09 [-0.35, +0.52] | +1.09 [-0.92, +3.15] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.17 [-0.75, +0.42] | +0.31 [-0.72, +1.35] | +1.09 [-0.20, +2.44] | +0.51 [+0.00, +1.09] | +0.26 [-0.09, +0.65] | -0.22 [-2.03, +1.53] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.96 [+1.22, +2.77] | +0.13 [-1.10, +1.28] | -1.53 [-2.76, -0.45] | -2.47 [-3.43, -1.57] | -0.68 [-1.48, +0.09] | -1.97 [-3.86, -0.22] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.11 [-1.77, -0.51] | +0.55 [-0.71, +1.82] | +3.50 [+1.95, +5.29] | +1.28 [+0.60, +2.01] | +0.17 [-0.35, +0.69] | -0.44 [-2.67, +1.72] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.09 [-0.51, +0.69] | +0.09 [-0.85, +1.03] | -0.44 [-1.68, +0.82] | +0.17 [-0.26, +0.65] | +0.09 [-0.18, +0.41] | +0.44 [-1.09, +1.93] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +2.21 [+1.42, +3.06] | -0.09 [-1.42, +1.15] | -3.06 [-4.73, -1.57] | -2.81 [-3.78, -1.91] | -0.85 [-1.62, -0.16] | -1.31 [-3.30, +0.66] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.85 [-1.50, -0.26] | +0.33 [-0.83, +1.49] | +1.97 [+0.65, +3.46] | +0.94 [+0.34, +1.59] | +0.00 [-0.49, +0.48] | +0.22 [-1.59, +1.97] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.26 [-0.85, +0.34] | -0.40 [-1.42, +0.62] | -0.22 [-1.35, +0.91] | +0.60 [+0.08, +1.14] | +0.34 [+0.08, +0.69] | +0.00 [-1.74, +1.69] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.87 [+1.11, +2.69] | -0.58 [-1.88, +0.65] | -2.84 [-4.45, -1.44] | -2.38 [-3.33, -1.50] | -0.60 [-1.34, +0.09] | -1.75 [-3.94, +0.43] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.19 [-1.84, -0.61] | -0.16 [-1.28, +0.96] | +2.19 [+0.93, +3.62] | +1.36 [+0.70, +2.08] | +0.26 [-0.25, +0.77] | -0.22 [-2.01, +1.53] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.26 [-0.09, +0.67] | -0.22 [-0.88, +0.39] | -1.53 [-2.75, -0.48] | -0.34 [-0.76, +0.00] | -0.17 [-0.52, +0.17] | +0.66 [-0.63, +1.99] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.09 [-0.48, +0.26] | -0.71 [-1.42, -0.08] | -1.31 [-2.43, -0.43] | +0.09 [-0.26, +0.44] | +0.09 [-0.17, +0.41] | +0.22 [-1.07, +1.54] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.34 [-0.77, +0.00] | -0.49 [-1.12, +0.09] | +0.22 [-0.46, +1.06] | +0.43 [+0.09, +0.83] | +0.26 [+0.00, +0.59] | -0.44 [-1.53, +0.64] |

#### SkinCon unseen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 5 | 1 | 1 | 0 | 28.57 [20.85, 36.00] | 79.07 [65.91, 90.70] | 56.92 [51.24, 62.46] | 14.15 [10.51, 18.07] | -4.65 [-14.71, +4.08] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 0 | 0 | 0 | 42.25 [25.00, 57.14] | 34.88 [19.05, 51.02] | 20.92 [16.51, 25.60] | 17.23 [13.12, 21.58] | -9.30 [-21.05, +0.00] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 0 | 0 | 0 | 34.38 [19.05, 48.15] | 25.58 [13.21, 38.46] | 9.23 [6.08, 12.66] | 6.46 [3.99, 9.18] | -16.28 [-28.95, -3.92] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 1 | 3 | 3 | 0 | 38.10 [19.61, 54.29] | 27.91 [13.16, 43.40] | 5.23 [2.96, 7.76] | 3.38 [1.57, 5.49] | +0.00 [-9.44, +9.30] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 0 | 0 | 0 | 27.20 [16.22, 37.24] | 39.53 [24.32, 54.90] | 29.23 [24.17, 34.55] | 12.92 [9.29, 16.72] | -30.23 [-44.74, -17.07] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 0 | 0 | 0 | 38.96 [22.22, 53.33] | 34.88 [19.05, 51.02] | 11.38 [8.11, 14.86] | 7.08 [4.49, 9.85] | -6.98 [-19.44, +5.13] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 0 | 0 | 0 | 28.24 [15.38, 40.00] | 27.91 [15.00, 41.18] | 17.23 [13.23, 21.52] | 9.85 [6.77, 13.17] | -18.60 [-31.82, -5.88] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 0 | 0 | 0 | 31.46 [17.78, 44.23] | 32.56 [18.18, 47.37] | 15.69 [11.80, 19.81] | 9.54 [6.48, 12.76] | -9.30 [-22.00, +2.86] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 28 | 1 | 1 | 0 | 35.64 [26.74, 43.86] | 83.72 [72.09, 94.29] | 13.23 [9.67, 17.08] | 0.00 [0.00, 0.00] | +18.60 [+2.50, +35.29] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 0 | 0 | 0 | 25.93 [10.00, 40.91] | 16.28 [5.88, 28.21] | 1.54 [0.31, 3.05] | 0.92 [0.00, 2.13] | -2.33 [-7.89, +0.00] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 0 | 0 | 0 | 24.14 [9.09, 38.89] | 16.28 [5.71, 28.57] | 1.85 [0.60, 3.46] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 0 | 0 | 0 | 0 | 47.89 [32.73, 60.98] | 39.53 [25.00, 54.05] | 4.00 [2.06, 6.29] | 1.54 [0.31, 3.02] | +4.65 [-8.33, +17.78] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 0 | 0 | 0 | 19.61 [4.76, 34.48] | 11.63 [2.63, 22.22] | 1.23 [0.30, 2.57] | 0.31 [0.00, 0.95] | -4.65 [-11.90, +0.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 0 | 0 | 0 | 32.79 [16.67, 47.62] | 23.26 [11.11, 36.36] | 2.15 [0.64, 3.89] | 0.31 [0.00, 0.96] | +0.00 [-6.82, +6.82] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 0 | 0 | 0 | 35.48 [19.35, 50.00] | 25.58 [12.82, 39.02] | 2.15 [0.64, 3.89] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 0 | 0 | 0 | 30.00 [14.04, 45.16] | 20.93 [9.09, 34.15] | 1.85 [0.60, 3.46] | 0.31 [0.00, 0.96] | -4.65 [-11.63, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 0 | 0 | 0 | 32.79 [16.67, 47.62] | 23.26 [11.11, 36.36] | 2.46 [0.92, 4.33] | 0.62 [0.00, 1.57] | -2.33 [-7.84, +0.00] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -2.77 [-5.04, -0.63] | +4.59 [-3.81, +13.59] | +0.00 [-6.82, +6.67] | +2.15 [-0.30, +4.70] | +0.62 [-1.57, +2.88] | +9.30 [+0.00, +20.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -3.38 [-5.61, -1.27] | +0.87 [-7.17, +10.86] | +13.95 [+0.00, +28.26] | +6.15 [+3.35, +9.06] | +3.69 [+1.24, +6.25] | -6.98 [-20.93, +6.90] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +14.15 [+10.12, +18.27] | +11.76 [-0.61, +23.12] | -27.91 [-42.59, -14.71] | -17.85 [-22.81, -13.12] | -5.85 [-9.97, -1.86] | +23.26 [+6.38, +40.48] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -6.15 [-9.15, -3.33] | -6.14 [-15.18, +3.20] | +4.65 [-8.51, +18.18] | +8.00 [+4.63, +11.46] | +3.38 [+0.00, +6.75] | -2.33 [-14.89, +9.76] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -6.77 [-9.70, -3.99] | -9.86 [-19.93, +1.43] | +18.60 [+5.56, +32.50] | +12.00 [+8.36, +15.84] | +6.46 [+3.60, +9.52] | -18.60 [-34.21, -2.63] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +10.77 [+6.92, +14.76] | +1.04 [-8.03, +10.05] | -23.26 [-37.14, -11.11] | -12.00 [-16.26, -8.05] | -3.08 [-6.71, +0.59] | +11.63 [-4.35, +29.09] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -6.77 [-9.97, -3.69] | -2.91 [-10.97, +5.99] | +0.00 [-9.52, +9.30] | +6.46 [+3.09, +9.88] | +3.08 [-0.31, +6.45] | +6.98 [-2.70, +17.39] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -7.38 [-10.58, -4.31] | -6.63 [-16.55, +4.75] | +13.95 [+0.00, +28.21] | +10.46 [+6.75, +14.24] | +6.15 [+3.04, +9.36] | -9.30 [-23.40, +5.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +10.15 [+6.54, +13.88] | +4.26 [-4.32, +12.55] | -27.91 [-42.86, -14.89] | -13.54 [-17.74, -9.66] | -3.38 [-7.18, +0.31] | +20.93 [+4.35, +38.46] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.62 [-2.75, +1.50] | +3.23 [-4.91, +11.57] | -4.65 [-16.67, +6.38] | -1.54 [-3.61, +0.32] | -0.31 [-2.48, +1.84] | +9.30 [-5.00, +23.91] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +8.65 [+0.00, +18.42] | +4.65 [+0.00, +11.43] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +2.33 [+0.00, +8.07] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.92 [+0.00, +2.10] | -15.10 [-27.77, -4.29] | -11.63 [-22.50, -2.63] | -1.85 [-3.45, -0.60] | -1.23 [-2.55, -0.30] | -4.65 [-19.05, +10.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.54 [-3.03, -0.31] | +13.18 [+1.27, +25.91] | +6.98 [+0.00, +15.00] | +0.92 [+0.00, +2.13] | +0.00 [-0.91, +0.92] | +4.65 [+0.00, +12.07] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +11.35 [+2.60, +22.07] | +9.30 [+2.13, +18.42] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.92 [+0.00, +2.10] | -12.40 [-24.21, -2.19] | -6.98 [-15.63, +0.00] | -1.85 [-3.45, -0.60] | -1.23 [-2.55, -0.30] | -6.98 [-20.51, +6.67] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.54 [-3.03, -0.31] | +15.88 [+3.24, +29.31] | +11.63 [+2.63, +21.62] | +0.92 [+0.00, +2.13] | +0.00 [-0.91, +0.92] | +2.33 [+0.00, +8.11] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +5.86 [+0.00, +14.88] | +6.98 [+0.00, +15.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -2.33 [-7.32, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.92 [+0.00, +2.10] | -17.89 [-30.96, -5.95] | -9.30 [-19.30, -2.08] | -2.15 [-3.92, -0.66] | -1.23 [-2.55, -0.30] | -9.30 [-23.08, +5.26] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.54 [-3.03, -0.31] | +10.39 [-0.41, +22.87] | +9.30 [+2.04, +18.75] | +0.62 [+0.00, +1.58] | +0.00 [-0.91, +0.92] | +0.00 [-6.38, +6.98] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +8.65 [+0.00, +18.42] | +6.98 [+0.00, +15.00] | +0.62 [+0.00, +1.57] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.92 [+0.00, +2.10] | -15.10 [-27.77, -4.29] | -9.30 [-19.30, -2.08] | -1.54 [-3.04, -0.31] | -0.92 [-2.14, +0.00] | -6.98 [-20.51, +6.67] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.54 [-3.03, -0.31] | +13.18 [+1.27, +25.91] | +9.30 [+2.04, +18.75] | +1.23 [+0.29, +2.56] | +0.31 [-0.63, +1.44] | +2.33 [+0.00, +8.11] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] | -5.48 [-13.68, +0.00] | -2.33 [-7.89, +0.00] | -0.31 [-0.96, +0.00] | +0.00 [+0.00, +0.00] | -2.33 [-7.32, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] | -2.70 [-9.03, +0.00] | -2.33 [-7.89, +0.00] | +0.31 [+0.00, +0.96] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.00 [+0.00, +0.00] | +2.79 [+0.00, +9.03] | +0.00 [+0.00, +0.00] | +0.62 [+0.00, +1.57] | +0.31 [+0.00, +0.96] | +2.33 [+0.00, +7.32] |

### C2a · Operating points and paired estimates

#### Derm7pt · 395 observations in 395 clusters

The panel contains 117 positive and 278 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 33 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.16 [81.94, 88.33] | 29.62 [25.32, 34.18] | 0.5898 [0.5424, 0.6359] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 10.51 [8.02, 13.17] | 29.62 [25.32, 34.18] | 0.2121 [0.1742, 0.2510] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.27 [26.85, 35.79] | 29.62 [25.32, 34.18] | 0.2100 [0.1718, 0.2486] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 6 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 33.37 [29.21, 37.49] | 29.62 [25.32, 34.18] | 0.1922 [0.1593, 0.2271] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 394 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.13 [26.74, 35.64] | 29.62 [25.32, 34.18] | 0.2124 [0.1741, 0.2514] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.52 [0.51, 2.78] | 29.62 [25.32, 34.18] | 0.2810 [0.2380, 0.3266] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 32.29 [27.97, 36.79] | 29.62 [25.32, 34.18] | 0.1919 [0.1557, 0.2286] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.46] | 38.20 [33.65, 42.75] | 29.62 [25.32, 34.18] | 0.2206 [0.1823, 0.2595] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 33 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.46] | 51.74 [47.14, 56.40] | 29.62 [25.32, 34.18] | 0.2810 [0.2400, 0.3232] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.52] | 35.74 [32.52, 38.96] | 29.62 [25.32, 34.18] | 0.1372 [0.1150, 0.1605] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 29.54 [25.49, 33.66] | 29.62 [25.32, 34.18] | 0.1465 [0.1160, 0.1786] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 7 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 30.32 [26.17, 34.44] | 29.62 [25.32, 34.18] | 0.1443 [0.1135, 0.1763] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 32.86 [28.60, 37.09] | 29.62 [25.32, 34.18] | 0.1564 [0.1249, 0.1891] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 395 | 90.60 [90.00, 92.55] | 95.73 [95.00, 97.52] | 22.20 [18.79, 25.81] | 29.62 [25.32, 34.18] | 0.1580 [0.1261, 0.1906] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 27.63 [23.58, 31.84] | 29.62 [25.32, 34.18] | 0.1485 [0.1164, 0.1821] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 30.21 [26.02, 34.41] | 29.62 [25.32, 34.18] | 0.1570 [0.1247, 0.1912] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 395 | 90.60 [90.00, 92.66] | 95.73 [95.00, 97.50] | 30.07 [25.87, 34.36] | 29.62 [25.32, 34.18] | 0.1513 [0.1193, 0.1850] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -17.73 [-23.93, -11.60] | -20.97 [-29.93, -12.07] | -34.89 [-50.70, -9.38] | -27.34 [-45.07, -10.41] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -18.37 [-23.96, -12.67] | -21.32 [-29.59, -13.10] | -36.33 [-50.36, -20.21] | -38.13 [-50.18, -18.58] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -17.99 [-23.89, -12.14] | -20.72 [-29.32, -12.10] | -37.41 [-53.13, -19.64] | -37.41 [-51.39, -7.55] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.26 [-1.98, +1.46] | +0.65 [-1.88, +3.19] | -11.15 [-20.80, +15.30] | +1.08 [-15.64, +8.28] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.89 [-3.68, +1.87] | +0.31 [-3.32, +3.99] | -12.59 [-23.08, +7.36] | -9.71 [-35.45, +7.37] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.52 [-2.12, +1.01] | +0.91 [-1.51, +3.38] | -13.67 [-24.73, +4.12] | -8.99 [-21.16, +2.89] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.12 [-1.93, +1.72] | -0.77 [-3.10, +1.51] | +0.00 [-11.44, +20.82] | +2.16 [-14.87, +19.86] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.76 [-3.27, +1.78] | -1.11 [-4.46, +2.58] | -1.44 [-14.19, +9.59] | -8.63 [-32.87, +15.88] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.38 [-1.78, +0.94] | -0.51 [-2.65, +1.68] | -2.52 [-13.88, +10.04] | -7.91 [-21.64, +10.80] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.14 [-1.07, +1.39] | -1.42 [-4.27, +1.30] | +11.15 [-4.35, +19.03] | +1.08 [-10.92, +17.80] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -3.50 [-5.65, -1.46] | -3.36 [-6.09, -0.65] | -6.12 [-22.91, +2.45] | -11.87 [-30.63, +2.15] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -4.91 [-7.41, -2.63] | -4.98 [-8.20, -1.91] | -19.06 [-32.01, -2.32] | -16.19 [-36.40, +2.11] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -3.14 [-5.15, -1.17] | -3.31 [-6.16, -0.51] | -7.55 [-21.38, +5.78] | -9.71 [-27.14, +6.27] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.56 [-1.66, +0.56] | +0.02 [-1.34, +1.42] | +1.44 [-14.55, +10.66] | -7.55 [-16.38, +3.58] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -1.96 [-3.30, -0.72] | -1.60 [-3.56, +0.25] | -11.51 [-20.62, +0.36] | -11.87 [-21.11, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.19 [-1.55, +1.18] | +0.06 [-1.97, +2.12] | +0.00 [-13.29, +11.85] | -5.40 [-14.29, +8.52] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.79 [-1.82, +0.22] | -0.06 [-1.48, +1.47] | +1.08 [-12.03, +8.70] | -3.96 [-11.78, +4.55] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -2.20 [-3.40, -1.11] | -1.68 [-3.35, -0.08] | -11.87 [-19.45, -2.08] | -8.27 [-16.31, +1.47] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.43 [-1.62, +0.73] | -0.02 [-1.65, +1.66] | -0.36 [-12.84, +10.87] | -1.80 [-10.83, +8.55] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.06 [-0.96, +1.14] | +0.15 [-1.18, +1.56] | +5.40 [-11.62, +11.31] | -6.12 [-14.34, +8.19] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -1.34 [-2.54, -0.16] | -1.47 [-3.27, +0.27] | -7.55 [-18.92, +1.04] | -10.43 [-18.47, +2.43] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.43 [-0.94, +1.80] | +0.19 [-1.71, +2.09] | +3.96 [-12.33, +15.11] | -3.96 [-11.31, +13.68] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.24 [-1.17, +0.63] | -0.08 [-1.65, +1.55] | -0.36 [-10.22, +7.30] | +3.60 [-6.91, +10.28] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.62 [-0.27, +1.57] | +0.13 [-1.03, +1.26] | +3.96 [-9.06, +11.39] | +1.44 [-7.05, +13.09] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.86 [+0.05, +1.78] | +0.21 [-1.38, +1.70] | +4.32 [-2.75, +9.86] | -2.16 [-6.72, +5.90] |

#### DDI · 656 observations in 656 clusters

The panel contains 171 positive and 485 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 36 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.82] | 28.90 [25.69, 32.23] | 26.07 [22.71, 29.42] | 0.2807 [0.2478, 0.3133] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.77] | 35.31 [32.59, 37.92] | 26.07 [22.71, 29.42] | 0.2898 [0.2633, 0.3166] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.74] | 25.68 [22.55, 28.78] | 26.07 [22.71, 29.42] | 0.2946 [0.2611, 0.3274] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 26 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.75] | 28.65 [26.05, 31.35] | 26.07 [22.71, 29.42] | 0.2462 [0.2199, 0.2733] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 643 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 11.39 [9.18, 13.64] | 26.07 [22.71, 29.42] | 0.2243 [0.1937, 0.2550] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 411 | 90.06 [90.00, 92.18] | 95.32 [95.00, 97.33] | 22.39 [19.39, 25.49] | 26.07 [22.71, 29.42] | 0.2444 [0.2131, 0.2770] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 655 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 13.24 [10.97, 15.57] | 26.07 [22.71, 29.42] | 0.2243 [0.1942, 0.2547] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 11.63 [9.49, 13.82] | 26.07 [22.71, 29.42] | 0.2282 [0.1973, 0.2591] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 86 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 35.28 [32.21, 38.48] | 26.07 [22.71, 29.42] | 0.2878 [0.2588, 0.3177] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.83] | 40.32 [37.38, 43.26] | 26.07 [22.71, 29.42] | 0.2691 [0.2423, 0.2966] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.77] | 38.88 [35.45, 42.29] | 26.07 [22.71, 29.42] | 0.3067 [0.2755, 0.3388] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 5 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 34.89 [31.57, 38.23] | 26.07 [22.71, 29.42] | 0.2985 [0.2666, 0.3312] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.81] | 42.12 [38.72, 45.54] | 26.07 [22.71, 29.42] | 0.3256 [0.2936, 0.3585] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.79] | 34.37 [31.19, 37.55] | 26.07 [22.71, 29.42] | 0.2730 [0.2437, 0.3033] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 656 | 90.06 [90.00, 91.80] | 95.32 [95.00, 96.83] | 32.72 [29.53, 36.00] | 26.07 [22.71, 29.42] | 0.2808 [0.2508, 0.3120] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.82] | 36.49 [33.17, 39.84] | 26.07 [22.71, 29.42] | 0.3005 [0.2694, 0.3327] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.82] | 37.14 [33.79, 40.50] | 26.07 [22.71, 29.42] | 0.3071 [0.2755, 0.3396] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +5.50 [+1.51, +9.46] | +12.34 [+6.74, +17.49] | +3.51 [-7.19, +10.42] | +0.82 [-6.99, +9.89] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +4.91 [+0.43, +9.43] | +8.37 [+2.41, +14.13] | +6.60 [-11.82, +14.68] | +4.74 [-3.94, +12.83] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +1.45 [-1.15, +4.12] | +2.72 [-1.22, +6.53] | +2.89 [-6.73, +8.45] | -2.68 [-8.15, +5.60] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +3.14 [-0.09, +6.31] | +7.85 [+2.85, +12.54] | +1.24 [-6.35, +6.68] | +2.27 [-4.51, +8.40] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +2.55 [-1.32, +6.47] | +3.88 [-1.44, +9.08] | +4.33 [-12.79, +12.01] | +6.19 [-2.35, +11.49] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.91 [-2.94, +1.13] | -1.77 [-5.20, +1.68] | +0.62 [-6.49, +5.19] | -1.24 [-5.35, +2.36] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +3.14 [-0.13, +6.38] | +6.53 [+1.80, +11.08] | +3.09 [-5.01, +8.49] | +0.82 [-4.70, +9.22] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +2.55 [-1.19, +6.38] | +2.56 [-2.54, +7.66] | +6.19 [-10.44, +13.87] | +4.74 [-2.46, +12.92] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.91 [-2.69, +0.90] | -3.09 [-5.99, -0.24] | +2.47 [-4.29, +6.67] | -2.68 [-5.35, +4.24] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.00 [-1.28, +1.24] | -1.32 [-4.02, +1.29] | +1.86 [-2.49, +6.19] | -1.44 [-3.57, +4.40] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.43 [-1.61, +0.72] | +0.69 [-1.85, +3.49] | -2.47 [-9.00, +3.86] | -3.30 [-11.16, +3.07] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.91 [-0.72, +2.63] | +0.43 [-3.12, +3.63] | +1.44 [-6.46, +8.47] | -5.77 [-11.67, +4.30] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.70 [-0.04, +1.44] | +1.42 [-0.56, +2.97] | -1.86 [-6.61, +3.87] | -0.62 [-3.68, +4.29] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.09 [-0.99, +1.15] | +1.57 [-0.74, +3.86] | +3.92 [-6.98, +6.61] | -2.06 [-9.45, +2.92] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.43 [-0.20, +3.11] | +1.31 [-2.08, +4.01] | +7.84 [-6.85, +12.02] | -4.54 [-10.75, +4.68] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +1.21 [+0.60, +1.82] | +2.30 [+0.47, +3.60] | +4.54 [-4.79, +6.09] | +0.62 [-3.93, +6.45] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.66 [-1.76, +0.40] | -0.17 [-2.49, +2.79] | +1.24 [-8.40, +6.40] | -5.77 [-11.11, +2.16] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.68 [-0.93, +2.36] | -0.43 [-3.94, +2.98] | +5.15 [-8.25, +11.45] | -8.25 [-12.45, +4.86] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.47 [-0.05, +1.00] | +0.56 [-0.34, +1.47] | +1.86 [-2.82, +3.78] | -3.09 [-5.14, +2.69] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.89 [-1.92, +0.13] | -0.24 [-2.64, +2.60] | +1.44 [-8.13, +7.00] | -5.15 [-10.64, +2.45] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.45 [-1.17, +2.11] | -0.50 [-4.15, +2.83] | +5.36 [-7.80, +11.74] | -7.63 [-11.44, +4.77] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.24 [-0.19, +0.64] | +0.49 [-0.46, +1.20] | +2.06 [-2.88, +4.55] | -2.47 [-3.51, +3.66] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.75 [-1.22, -0.28] | -1.74 [-2.89, -0.16] | -2.68 [-3.70, +4.88] | -3.71 [-5.93, +2.15] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.97 [-1.40, -0.57] | -1.81 [-2.96, -0.50] | -2.47 [-3.77, +5.42] | -3.09 [-4.50, +2.45] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.23 [-0.64, +0.17] | -0.08 [-0.97, +0.60] | +0.21 [-1.88, +2.69] | +0.62 [-1.28, +2.89] |

#### DDI V–VI · 207 observations in 207 clusters

The panel contains 48 positive and 159 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 8 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.00, 100.00] | 28.56 [22.85, 34.53] | 23.19 [17.39, 28.99] | 0.3177 [0.2562, 0.3791] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.00, 100.00] | 36.90 [32.21, 41.66] | 23.19 [17.39, 28.99] | 0.2964 [0.2489, 0.3454] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 207 | 91.67 [90.00, 96.30] | 95.83 [95.00, 100.00] | 27.70 [22.19, 33.42] | 23.19 [17.39, 28.99] | 0.3000 [0.2422, 0.3598] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 8 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 29.62 [24.81, 34.58] | 23.19 [17.39, 28.99] | 0.2726 [0.2238, 0.3239] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 205 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 9.59 [6.05, 13.42] | 23.19 [17.39, 28.99] | 0.2176 [0.1647, 0.2724] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 173 | 91.67 [90.00, 95.92] | 95.83 [95.00, 100.00] | 18.66 [13.63, 23.98] | 23.19 [17.39, 28.99] | 0.2250 [0.1700, 0.2823] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 11.45 [7.72, 15.36] | 23.19 [17.39, 28.99] | 0.2055 [0.1548, 0.2592] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.00, 100.00] | 10.27 [6.72, 14.04] | 23.19 [17.39, 28.99] | 0.2177 [0.1660, 0.2716] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 32 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 31.13 [25.74, 36.57] | 23.19 [17.39, 28.99] | 0.2903 [0.2376, 0.3445] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 34.76 [29.95, 39.68] | 23.19 [17.39, 28.99] | 0.2811 [0.2323, 0.3310] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 31.95 [26.39, 37.57] | 23.19 [17.39, 28.99] | 0.3189 [0.2618, 0.3770] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 2 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 27.98 [22.65, 33.50] | 23.19 [17.39, 28.99] | 0.3142 [0.2565, 0.3737] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 37.08 [31.22, 43.11] | 23.19 [17.39, 28.99] | 0.3562 [0.2980, 0.4161] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 207 | 91.67 [90.00, 96.23] | 95.83 [95.08, 100.00] | 29.53 [24.23, 35.03] | 23.19 [17.39, 28.99] | 0.2999 [0.2445, 0.3559] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 27.49 [22.16, 32.99] | 23.19 [17.39, 28.99] | 0.3071 [0.2497, 0.3656] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 31.27 [25.74, 37.07] | 23.19 [17.39, 28.99] | 0.3236 [0.2663, 0.3828] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 32.00 [26.29, 37.77] | 23.19 [17.39, 28.99] | 0.3335 [0.2750, 0.3925] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +7.91 [+0.84, +14.80] | +16.66 [+5.84, +26.60] | -1.26 [-16.67, +25.31] | +7.55 [-13.04, +18.01] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +11.56 [+3.53, +19.67] | +14.27 [+2.93, +24.72] | -3.14 [-17.54, +28.22] | +2.52 [-15.89, +16.88] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +2.98 [-2.02, +8.50] | +3.58 [-3.20, +11.48] | +5.03 [-12.99, +30.62] | +5.03 [-11.81, +16.07] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +5.63 [+0.06, +11.01] | +11.40 [+3.05, +19.65] | +2.52 [-14.11, +16.56] | +6.92 [-8.54, +11.19] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +9.29 [+2.41, +16.37] | +9.01 [-1.35, +18.66] | +0.63 [-13.91, +18.75] | +1.89 [-12.08, +15.19] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.71 [-3.18, +5.32] | -1.68 [-7.08, +4.58] | +8.81 [-7.93, +19.26] | +4.40 [-6.45, +17.26] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +7.30 [+1.59, +12.83] | +12.89 [+4.34, +20.71] | +0.63 [-14.37, +24.68] | +5.03 [-6.33, +11.73] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +10.95 [+4.11, +18.07] | +10.50 [-0.02, +19.59] | -1.26 [-13.55, +26.11] | +0.00 [-12.03, +15.98] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +2.37 [-0.85, +6.60] | -0.19 [-3.98, +3.87] | +6.92 [-5.85, +25.16] | +2.52 [-5.73, +16.77] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +1.66 [-0.43, +4.04] | +1.49 [-2.97, +5.50] | -1.89 [-6.59, +14.56] | -1.89 [-5.45, +7.59] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -1.15 [-4.31, +1.89] | +4.25 [-0.57, +9.86] | -7.55 [-21.19, +7.50] | -5.66 [-15.17, +2.52] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.60 [-2.82, +3.95] | +2.68 [-2.75, +9.34] | -10.69 [-20.26, +5.88] | -1.26 [-17.50, +7.59] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.26 [-1.36, +1.78] | +3.20 [+0.38, +6.89] | +0.00 [-10.37, +6.83] | -1.26 [-4.49, +4.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.71 [-3.53, +2.14] | +2.75 [-1.10, +7.58] | -5.03 [-20.36, +6.37] | -3.14 [-13.04, +4.29] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.05 [-2.25, +4.31] | +1.19 [-4.05, +7.47] | -8.18 [-19.62, +10.19] | +1.26 [-16.36, +10.26] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.71 [-0.78, +2.15] | +1.71 [+0.01, +3.83] | +2.52 [-4.94, +4.97] | +1.26 [-2.65, +5.70] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -1.24 [-4.03, +1.53] | +2.10 [-2.05, +6.95] | -6.29 [-20.99, +5.63] | -3.14 [-13.55, +3.14] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.51 [-2.78, +3.68] | +0.54 [-4.79, +6.82] | -9.43 [-20.00, +9.09] | +1.26 [-16.25, +10.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.17 [-1.14, +1.50] | +1.06 [-0.76, +3.24] | +1.26 [-5.10, +3.16] | +1.26 [-2.99, +4.24] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -1.86 [-4.45, +0.73] | +1.23 [-2.81, +5.88] | -6.92 [-21.80, +5.88] | -4.40 [-14.11, +1.97] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -0.10 [-3.35, +3.10] | -0.34 [-5.55, +5.89] | -10.06 [-21.05, +9.43] | +0.00 [-16.98, +9.21] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.45 [-1.38, +0.39] | +0.19 [-1.48, +2.21] | +0.63 [-5.19, +2.63] | +0.00 [-3.80, +2.99] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.54 [-1.64, +0.50] | -0.65 [-2.23, +0.60] | -1.26 [-3.75, +1.79] | +0.00 [-3.09, +1.90] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -1.15 [-2.26, -0.07] | -1.52 [-3.03, -0.39] | -1.89 [-4.55, +2.53] | -1.26 [-4.43, +1.26] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.62 [-1.63, +0.35] | -0.87 [-2.42, +0.47] | -0.63 [-2.78, +3.09] | -1.26 [-3.07, +0.00] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

The panel contains 1,500 positive and 1,500 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 43 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 48.77 [46.99, 50.53] | 50.00 [48.23, 51.80] | 0.2698 [0.2548, 0.2854] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 2999 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 32.74 [31.49, 33.99] | 50.00 [48.23, 51.80] | 0.2675 [0.2551, 0.2805] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 2950 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 29.73 [28.19, 31.26] | 50.00 [48.23, 51.80] | 0.3003 [0.2848, 0.3162] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 107 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 30.35 [28.95, 31.76] | 50.00 [48.23, 51.80] | 0.2733 [0.2597, 0.2874] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 2757 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.21] | 20.53 [19.21, 21.89] | 50.00 [48.23, 51.80] | 0.3409 [0.3247, 0.3574] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 1612 | 90.13 [90.01, 90.75] | 95.00 [95.01, 95.62] | 33.81 [32.17, 35.42] | 50.00 [48.23, 51.80] | 0.3318 [0.3155, 0.3483] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 2965 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.25] | 20.12 [18.82, 21.43] | 50.00 [48.23, 51.80] | 0.3438 [0.3279, 0.3600] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 2986 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 19.95 [18.67, 21.26] | 50.00 [48.23, 51.80] | 0.3404 [0.3246, 0.3565] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 206 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 35.88 [34.31, 37.42] | 50.00 [48.23, 51.80] | 0.2365 [0.2224, 0.2502] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.67 [37.20, 40.16] | 50.00 [48.23, 51.80] | 0.2166 [0.2043, 0.2289] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.36 [36.69, 40.02] | 50.00 [48.23, 51.80] | 0.2366 [0.2222, 0.2510] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 58 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.55 [34.91, 38.19] | 50.00 [48.23, 51.80] | 0.2441 [0.2295, 0.2587] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 42.43 [40.76, 44.11] | 50.00 [48.23, 51.80] | 0.2243 [0.2105, 0.2378] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.54 [34.96, 38.15] | 50.00 [48.23, 51.80] | 0.2341 [0.2203, 0.2480] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 36.32 [34.69, 37.98] | 50.00 [48.23, 51.80] | 0.2410 [0.2268, 0.2553] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.77 [37.11, 40.43] | 50.00 [48.23, 51.80] | 0.2362 [0.2221, 0.2506] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.90 [37.24, 40.55] | 50.00 [48.23, 51.80] | 0.2339 [0.2198, 0.2480] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -4.75 [-6.23, -3.21] | -3.94 [-5.77, -2.06] | -7.40 [-10.91, -2.90] | -1.47 [-5.28, +2.29] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -5.57 [-7.23, -3.90] | -4.55 [-6.41, -2.70] | -8.87 [-12.97, -4.11] | -2.07 [-7.61, +0.91] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -5.84 [-6.75, -4.96] | -4.98 [-5.99, -3.98] | -9.80 [-13.38, -6.26] | -7.27 [-10.56, -4.38] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.41 [-1.46, +0.63] | -0.68 [-1.94, +0.58] | +0.47 [-3.34, +3.80] | +3.20 [-0.13, +6.90] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.23 [-2.45, -0.01] | -1.30 [-2.73, +0.19] | -1.00 [-5.50, +2.64] | +2.60 [-2.38, +5.42] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -1.51 [-2.08, -0.94] | -1.72 [-2.59, -0.87] | -1.93 [-5.54, +0.39] | -2.60 [-5.49, +0.26] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.09 [-1.12, +0.95] | +0.38 [-0.96, +1.71] | -1.80 [-5.23, +1.58] | +0.33 [-2.79, +4.06] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.92 [-2.13, +0.30] | -0.24 [-1.68, +1.18] | -3.27 [-7.58, +0.68] | -0.27 [-5.11, +2.55] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -1.19 [-1.64, -0.74] | -0.66 [-1.24, -0.10] | -4.20 [-7.21, -2.15] | -5.47 [-8.04, -2.84] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.32 [-0.07, +0.70] | +1.06 [+0.43, +1.72] | -2.27 [-4.35, +0.14] | -2.87 [-4.85, -0.69] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.12 [-0.57, +0.30] | -0.67 [-1.25, -0.10] | +1.47 [-1.68, +4.74] | +2.60 [-0.67, +7.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.66 [+0.11, +1.19] | +0.32 [-0.38, +1.03] | +2.73 [-0.69, +6.19] | +3.13 [-2.39, +8.32] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.34 [-0.60, -0.08] | -0.59 [-0.98, -0.20] | -0.67 [-2.86, +2.16] | -0.33 [-1.95, +3.87] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.35 [-0.75, +0.03] | -0.35 [-0.88, +0.19] | -0.27 [-3.34, +2.13] | -1.93 [-4.40, +2.44] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.43 [-0.07, +0.92] | +0.65 [-0.02, +1.33] | +1.00 [-2.53, +3.15] | -1.40 [-6.33, +3.75] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.57 [-0.77, -0.37] | -0.26 [-0.52, +0.00] | -2.40 [-4.50, -0.75] | -4.87 [-5.99, -0.66] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.14 [-0.53, +0.24] | -0.23 [-0.75, +0.29] | +1.20 [-2.07, +3.31] | +0.93 [-2.75, +4.26] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.64 [+0.17, +1.12] | +0.77 [+0.13, +1.44] | +2.47 [-1.38, +4.28] | +1.47 [-4.36, +5.31] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.35 [-0.51, -0.20] | -0.14 [-0.35, +0.08] | -0.93 [-3.13, +0.51] | -2.00 [-3.78, +0.47] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.07 [-0.33, +0.46] | -0.08 [-0.61, +0.45] | +1.67 [-1.59, +3.90] | +1.47 [-1.95, +4.93] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.85 [+0.36, +1.34] | +0.92 [+0.27, +1.60] | +2.93 [-0.46, +4.70] | +2.00 [-3.78, +6.16] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.14 [-0.29, +0.00] | +0.01 [-0.18, +0.20] | -0.47 [-2.40, +0.68] | -1.47 [-2.91, +0.93] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.21 [+0.09, +0.35] | +0.12 [-0.04, +0.29] | +1.47 [-0.27, +2.88] | +2.87 [-0.13, +3.77] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.42 [+0.28, +0.56] | +0.27 [+0.09, +0.45] | +1.93 [+0.20, +3.54] | +3.40 [+0.33, +4.57] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.21 [+0.09, +0.33] | +0.15 [+0.00, +0.29] | +0.47 [-0.98, +2.13] | +0.53 [-1.12, +2.54] |

#### Derm7pt with a mapped reference · 355 observations in 355 clusters

The panel contains 117 positive and 238 other references.

The mapped analysis retains the original five-option probability denominator.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 62.03 [55.60, 68.29] | 51.65 [42.80, 60.39] | 18.91 [11.02, 26.10] | 12.61 [6.32, 20.41] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 85.67 [81.50, 89.52] | 74.42 [65.88, 81.87] | 61.34 [52.23, 70.33] | 51.68 [29.76, 63.86] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 82.28 [77.41, 86.65] | 70.98 [62.37, 78.80] | 53.36 [31.67, 68.65] | 30.67 [17.62, 55.41] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 83.66 [79.16, 87.61] | 72.23 [63.80, 79.71] | 56.72 [44.49, 68.72] | 44.96 [32.46, 59.02] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 82.46 [77.72, 86.73] | 70.54 [61.99, 78.35] | 57.14 [40.95, 70.09] | 42.44 [12.08, 59.66] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 65.65 [59.54, 71.68] | 52.07 [43.55, 61.02] | 20.59 [9.76, 35.25] | 7.14 [0.42, 21.90] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 82.05 [76.97, 86.59] | 71.71 [63.21, 79.19] | 41.60 [29.80, 65.96] | 31.51 [7.76, 46.22] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 82.11 [77.27, 86.49] | 70.11 [61.29, 78.34] | 53.78 [35.00, 65.81] | 33.61 [11.26, 56.90] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 79.12 [73.96, 83.91] | 64.49 [55.49, 73.39] | 56.30 [33.33, 67.22] | 10.92 [4.56, 57.83] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 85.32 [80.70, 89.52] | 79.05 [71.92, 85.15] | 52.10 [37.55, 69.41] | 38.24 [13.93, 52.75] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 86.69 [82.42, 90.59] | 79.52 [72.36, 85.69] | 52.52 [43.44, 73.90] | 42.86 [31.00, 58.62] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 88.18 [84.12, 91.79] | 81.12 [74.12, 87.12] | 66.39 [46.61, 79.15] | 46.64 [34.94, 67.80] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 86.04 [81.55, 90.15] | 79.08 [71.84, 85.32] | 54.20 [37.96, 71.15] | 39.50 [27.39, 57.14] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 82.82 [77.87, 87.33] | 76.01 [68.58, 82.42] | 46.64 [30.52, 67.80] | 28.99 [8.90, 47.88] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 86.39 [81.91, 90.43] | 79.82 [72.73, 85.93] | 55.88 [35.43, 72.50] | 35.71 [25.45, 57.71] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 86.07 [81.61, 90.09] | 79.54 [72.47, 85.64] | 54.62 [38.89, 71.78] | 39.50 [29.18, 56.71] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 86.94 [82.68, 90.79] | 79.80 [72.58, 86.01] | 59.24 [38.49, 75.31] | 37.39 [27.20, 60.08] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 30 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.50 [82.14, 88.75] | 32.96 [28.17, 38.03] | 0.5650 [0.5168, 0.6141] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 355 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 11.47 [8.70, 14.42] | 32.96 [28.17, 38.03] | 0.2343 [0.1935, 0.2774] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 33.77 [29.08, 38.63] | 32.96 [28.17, 38.03] | 0.2252 [0.1846, 0.2687] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 6 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.21 [30.85, 39.77] | 32.96 [28.17, 38.03] | 0.1998 [0.1643, 0.2371] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 354 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 34.00 [29.30, 38.93] | 32.96 [28.17, 38.03] | 0.2306 [0.1892, 0.2741] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.69 [0.56, 3.10] | 32.96 [28.17, 38.03] | 0.3127 [0.2648, 0.3606] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.46] | 34.71 [30.07, 39.57] | 32.96 [28.17, 38.03] | 0.2023 [0.1637, 0.2430] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.46] | 40.86 [36.05, 45.86] | 32.96 [28.17, 38.03] | 0.2325 [0.1913, 0.2757] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 27 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 53.76 [48.78, 58.71] | 32.96 [28.17, 38.03] | 0.2805 [0.2370, 0.3268] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 355 | 90.60 [90.00, 92.66] | 95.73 [95.00, 97.48] | 37.60 [34.07, 41.14] | 32.96 [28.17, 38.03] | 0.1439 [0.1196, 0.1700] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.53 [27.24, 35.99] | 32.96 [28.17, 38.03] | 0.1522 [0.1193, 0.1873] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 7 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 32.32 [27.93, 36.80] | 32.96 [28.17, 38.03] | 0.1493 [0.1166, 0.1843] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.35 [30.90, 39.92] | 32.96 [28.17, 38.03] | 0.1648 [0.1307, 0.2009] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 355 | 90.60 [90.00, 92.47] | 95.73 [95.00, 97.48] | 24.22 [20.44, 28.12] | 32.96 [28.17, 38.03] | 0.1737 [0.1396, 0.2107] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 29.58 [25.18, 34.05] | 32.96 [28.17, 38.03] | 0.1554 [0.1209, 0.1924] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 355 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 32.26 [27.83, 36.85] | 32.96 [28.17, 38.03] | 0.1638 [0.1289, 0.2012] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 355 | 90.60 [90.00, 92.54] | 95.73 [95.00, 97.46] | 32.18 [27.70, 36.72] | 32.96 [28.17, 38.03] | 0.1575 [0.1232, 0.1941] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -16.63 [-22.85, -10.25] | -18.91 [-27.39, -10.17] | -32.77 [-49.38, -5.51] | -23.53 [-42.92, -6.87] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -18.02 [-23.77, -12.13] | -20.16 [-27.98, -12.08] | -36.13 [-50.85, -20.00] | -37.82 [-50.60, -18.03] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -16.82 [-22.69, -10.78] | -18.47 [-26.86, -9.98] | -36.55 [-52.42, -17.65] | -35.29 [-49.79, -4.70] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.22 [-2.12, +1.66] | +0.73 [-1.77, +3.24] | -11.76 [-22.27, +17.72] | +0.84 [-16.74, +9.36] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.61 [-4.51, +1.21] | -0.51 [-4.09, +3.01] | -15.13 [-26.58, +5.69] | -13.45 [-37.60, +4.60] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.41 [-2.18, +1.22] | +1.17 [-1.20, +3.59] | -15.55 [-27.31, +3.91] | -10.92 [-23.91, +2.12] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.17 [-2.09, +1.83] | -0.88 [-3.15, +1.45] | +0.42 [-12.23, +23.11] | +2.94 [-14.72, +22.04] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.55 [-4.20, +1.02] | -2.12 [-5.51, +1.38] | -2.94 [-17.51, +7.73] | -11.34 [-35.63, +13.74] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.35 [-1.92, +1.11] | -0.44 [-2.58, +1.82] | -3.36 [-15.64, +10.64] | -8.82 [-23.77, +11.16] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.06 [-1.28, +1.40] | -1.61 [-4.43, +1.12] | +12.18 [-4.82, +20.97] | +2.10 [-10.40, +20.08] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -3.87 [-6.16, -1.73] | -3.51 [-6.36, -0.76] | -5.88 [-24.10, +2.58] | -13.87 [-34.09, +1.25] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -5.36 [-8.10, -2.95] | -5.11 [-8.38, -1.99] | -19.75 [-33.90, -2.53] | -17.65 [-38.96, +1.79] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -3.22 [-5.45, -1.16] | -3.07 [-5.86, -0.29] | -7.56 [-22.13, +7.11] | -10.50 [-28.92, +6.36] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.31 [-1.45, +0.85] | +0.29 [-1.04, +1.65] | +3.36 [-13.30, +12.60] | -7.14 [-15.65, +5.56] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -1.80 [-3.16, -0.54] | -1.30 [-3.15, +0.48] | -10.50 [-20.25, +1.32] | -10.92 [-20.85, +0.87] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.35 [-0.99, +1.79] | +0.73 [-1.14, +2.66] | +1.68 [-11.86, +13.81] | -3.78 [-13.17, +10.32] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.62 [-1.69, +0.42] | +0.02 [-1.38, +1.52] | +2.10 [-12.13, +10.50] | -3.36 [-10.66, +6.25] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -2.12 [-3.40, -0.99] | -1.58 [-3.25, -0.02] | -11.76 [-20.17, -1.24] | -7.14 [-15.72, +3.27] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.03 [-1.22, +1.23] | +0.46 [-1.16, +2.14] | +0.42 [-12.26, +12.61] | +0.00 [-10.57, +10.57] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.25 [-0.82, +1.35] | +0.28 [-1.01, +1.59] | +6.72 [-11.07, +13.30] | -5.46 [-13.14, +9.87] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -1.24 [-2.47, -0.06] | -1.32 [-3.01, +0.29] | -7.14 [-18.49, +1.36] | -9.24 [-17.36, +3.38] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.90 [-0.48, +2.32] | +0.72 [-1.07, +2.52] | +5.04 [-11.62, +16.67] | -2.10 [-10.71, +14.17] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.32 [-1.30, +0.61] | -0.28 [-1.79, +1.37] | -1.26 [-10.97, +6.94] | +3.78 [-7.11, +10.82] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.55 [-0.37, +1.55] | -0.02 [-1.19, +1.11] | +3.36 [-9.40, +11.48] | +1.68 [-6.88, +13.20] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.87 [+0.07, +1.85] | +0.26 [-1.31, +1.72] | +4.62 [-2.58, +10.33] | -2.10 [-6.31, +6.33] |

#### Derm7pt melanoma alone versus all other options · 395 observations in 395 clusters

The panel contains 101 positive and 294 other references.

Melanoma alone is the positive class in this sensitivity analysis.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 53.06 [46.04, 60.00] | 34.49 [26.69, 43.74] | 4.08 [1.02, 13.20] | 1.70 [0.34, 5.21] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 84.56 [80.13, 88.65] | 67.10 [57.90, 76.07] | 57.14 [36.30, 73.38] | 36.73 [29.73, 58.33] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 83.28 [78.68, 87.68] | 65.34 [56.01, 74.57] | 61.56 [41.66, 69.47] | 41.84 [7.02, 63.12] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 82.40 [77.86, 86.74] | 65.04 [55.96, 73.87] | 56.12 [38.36, 66.00] | 38.78 [28.47, 55.78] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 84.07 [79.73, 88.20] | 66.02 [56.83, 74.92] | 62.24 [51.75, 71.13] | 55.10 [14.43, 64.01] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 63.69 [57.21, 70.05] | 42.32 [33.82, 51.71] | 15.65 [6.56, 31.14] | 6.80 [0.00, 18.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 83.09 [78.39, 87.49] | 65.64 [56.39, 74.45] | 59.52 [37.97, 67.61] | 38.44 [11.03, 60.27] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 82.92 [78.26, 87.25] | 64.68 [55.22, 74.02] | 60.88 [42.36, 67.47] | 45.24 [16.32, 61.31] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 77.30 [71.38, 82.89] | 58.52 [48.69, 68.89] | 35.37 [10.92, 51.39] | 11.90 [6.93, 37.33] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 85.18 [80.54, 89.50] | 74.50 [66.67, 81.69] | 53.06 [36.96, 68.60] | 40.82 [13.67, 54.97] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 85.94 [81.37, 90.13] | 74.07 [65.78, 81.58] | 54.42 [41.44, 71.62] | 43.54 [8.42, 58.94] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 87.77 [83.58, 91.59] | 76.02 [68.09, 83.28] | 71.43 [44.63, 78.47] | 46.60 [14.48, 71.58] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 86.12 [81.49, 90.33] | 74.31 [65.96, 82.02] | 58.84 [35.31, 71.80] | 36.05 [8.45, 60.07] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 84.74 [80.06, 89.06] | 73.14 [64.90, 80.58] | 49.32 [35.92, 69.26] | 36.73 [24.91, 53.60] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 85.55 [80.88, 89.89] | 73.32 [64.76, 81.35] | 52.72 [34.98, 70.29] | 36.73 [10.78, 55.36] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 84.95 [80.21, 89.31] | 72.72 [64.15, 80.71] | 53.40 [38.05, 68.30] | 39.80 [7.83, 54.76] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 85.97 [81.47, 90.14] | 73.83 [65.40, 81.71] | 55.10 [36.15, 72.73] | 37.41 [26.06, 57.29] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 33 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 8.01 [5.82, 10.37] | 25.57 [21.51, 30.13] | 0.2435 [0.2052, 0.2847] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 9.38 [7.10, 11.76] | 25.57 [21.51, 30.13] | 0.1859 [0.1509, 0.2229] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 97.98] | 29.46 [25.15, 33.87] | 25.57 [21.51, 30.13] | 0.2071 [0.1692, 0.2458] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 6 | 395 | 90.10 [90.00, 92.98] | 95.05 [95.00, 97.98] | 28.51 [24.73, 32.49] | 25.57 [21.51, 30.13] | 0.1868 [0.1537, 0.2209] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 0 | 395 | 90.10 [90.00, 93.02] | 95.05 [95.00, 97.98] | 30.04 [25.77, 34.54] | 25.57 [21.51, 30.13] | 0.2124 [0.1740, 0.2523] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 0 | 363 | 90.10 [90.00, 93.00] | 95.05 [95.00, 98.00] | 1.52 [0.51, 2.78] | 25.57 [21.51, 30.13] | 0.2405 [0.2000, 0.2835] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.96] | 30.26 [26.00, 34.71] | 25.57 [21.51, 30.13] | 0.2029 [0.1655, 0.2410] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 0 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 35.41 [30.98, 39.98] | 25.57 [21.51, 30.13] | 0.2302 [0.1916, 0.2696] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 33 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 42.28 [37.76, 46.89] | 25.57 [21.51, 30.13] | 0.2807 [0.2383, 0.3236] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 33.00 [29.96, 36.10] | 25.57 [21.51, 30.13] | 0.1325 [0.1112, 0.1544] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 98.00] | 25.46 [21.67, 29.31] | 25.57 [21.51, 30.13] | 0.1421 [0.1124, 0.1731] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 7 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 26.80 [22.89, 30.80] | 25.57 [21.51, 30.13] | 0.1408 [0.1111, 0.1712] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 98.00] | 28.79 [24.77, 32.80] | 25.57 [21.51, 30.13] | 0.1463 [0.1163, 0.1777] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 21.60 [18.23, 25.12] | 25.57 [21.51, 30.13] | 0.1417 [0.1124, 0.1729] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0 | 395 | 90.10 [90.00, 93.04] | 95.05 [95.00, 97.98] | 25.01 [21.11, 29.04] | 25.57 [21.51, 30.13] | 0.1476 [0.1163, 0.1808] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 0 | 395 | 90.10 [90.00, 92.98] | 95.05 [95.00, 97.98] | 26.03 [22.09, 30.04] | 25.57 [21.51, 30.13] | 0.1511 [0.1194, 0.1844] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 0 | 395 | 90.10 [90.00, 92.98] | 95.05 [95.00, 97.98] | 26.12 [22.15, 30.17] | 25.57 [21.51, 30.13] | 0.1482 [0.1167, 0.1807] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -19.59 [-25.86, -13.52] | -23.02 [-32.66, -13.10] | -45.92 [-54.36, -25.69] | -35.03 [-54.96, -2.33] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -18.71 [-24.58, -12.94] | -22.72 [-31.58, -13.33] | -40.48 [-49.17, -20.28] | -31.97 [-46.50, -18.81] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -20.38 [-26.24, -14.63] | -23.70 [-32.66, -14.51] | -46.60 [-55.67, -29.79] | -48.30 [-56.03, -13.76] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.19 [-2.00, +1.57] | +0.30 [-3.28, +3.69] | -2.04 [-18.79, +7.57] | -3.40 [-21.14, +15.18] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.69 [-2.05, +3.39] | +0.59 [-3.10, +4.41] | +3.40 [-12.89, +17.71] | -0.34 [-27.50, +19.02] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.98 [-2.69, +0.57] | -0.38 [-2.79, +2.03] | -2.72 [-20.60, +4.36] | -16.67 [-31.35, +3.69] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.36 [-2.32, +1.56] | -0.66 [-4.14, +2.57] | -0.68 [-15.02, +11.82] | +3.40 [-22.76, +21.92] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.52 [-2.01, +3.05] | -0.36 [-4.34, +3.77] | +4.76 [-7.51, +17.33] | +6.46 [-21.99, +20.57] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -1.15 [-2.65, +0.23] | -1.34 [-3.25, +0.63] | -1.36 [-14.94, +4.67] | -9.86 [-27.37, +6.43] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | -0.18 [-1.34, +1.03] | -0.96 [-3.48, +1.52] | +1.36 [-5.97, +13.70] | +6.80 [-10.80, +15.93] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -1.20 [-3.10, +0.63] | -0.92 [-3.93, +2.01] | -5.10 [-18.98, +8.83] | -6.80 [-20.46, +17.69] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -3.03 [-5.33, -0.94] | -2.88 [-6.60, +0.86] | -22.11 [-28.96, +6.12] | -9.86 [-25.34, +12.91] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.38 [-3.47, +0.64] | -1.17 [-4.93, +2.75] | -9.52 [-18.92, +11.11] | +0.68 [-21.14, +18.39] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.39 [-1.65, +0.85] | -0.75 [-2.63, +1.13] | -1.70 [-15.67, +7.02] | -6.80 [-16.05, +4.86] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -2.23 [-3.65, -0.87] | -2.71 [-5.15, -0.26] | -18.71 [-23.39, +1.75] | -9.86 [-20.33, +2.41] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.57 [-2.07, +0.96] | -0.99 [-3.69, +1.76] | -6.12 [-15.81, +9.24] | +0.68 [-16.27, +10.99] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.99 [-2.19, +0.20] | -1.35 [-4.01, +1.15] | -1.02 [-12.79, +6.16] | -3.74 [-12.33, +5.12] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -2.82 [-4.24, -1.53] | -3.30 [-5.72, -1.10] | -18.03 [-21.00, +0.70] | -6.80 [-18.03, +1.97] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -1.17 [-2.47, +0.11] | -1.59 [-3.76, +0.63] | -5.44 [-15.15, +9.79] | +3.74 [-13.95, +11.07] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.03 [-1.15, +1.26] | -0.24 [-1.96, +1.45] | +0.68 [-12.81, +9.54] | -6.12 [-15.12, +17.01] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -1.81 [-3.20, -0.44] | -2.20 [-4.47, +0.03] | -16.33 [-20.68, +3.01] | -9.18 [-19.46, +12.01] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.15 [-1.59, +1.37] | -0.48 [-2.70, +1.75] | -3.74 [-15.61, +11.91] | +1.36 [-14.48, +18.62] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.60 [-1.75, +0.46] | -0.60 [-3.27, +2.07] | +0.68 [-9.86, +6.62] | +3.06 [-5.76, +6.64] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.42 [-0.51, +1.40] | +0.51 [-0.94, +1.93] | +2.38 [-8.90, +10.45] | +0.68 [-6.56, +15.44] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +1.02 [+0.10, +2.07] | +1.11 [-1.03, +3.20] | +1.70 [-3.62, +9.41] | -2.38 [-7.00, +17.93] |

### Negative evidence and eligibility

#### Absent major criteria · all · N = 241

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 15.77 [11.20, 20.33] | 12.03 [8.30, 16.18] | 85.48 [80.91, 89.63] | 2.49 [0.83, 4.56] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 75.52 [70.12, 80.91] | 82.16 [77.18, 87.14] | 12.03 [7.88, 16.18] | 5.81 [2.90, 8.71] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 78.01 [72.61, 82.99] | 76.76 [71.37, 81.74] | 14.52 [10.37, 19.09] | 8.71 [5.39, 12.45] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 77.59 [72.20, 82.57] | 73.44 [67.63, 78.84] | 16.18 [11.62, 20.75] | 10.37 [6.64, 14.52] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 78.42 [73.03, 83.40] | 74.27 [68.88, 79.67] | 14.11 [9.96, 18.67] | 11.62 [7.88, 15.77] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 75.10 [69.71, 80.50] | 60.58 [54.36, 66.80] | 18.67 [13.69, 23.65] | 20.75 [15.77, 26.14] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 76.35 [70.95, 81.33] | 69.71 [63.90, 75.52] | 18.26 [13.28, 23.24] | 12.03 [7.88, 16.18] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 76.35 [70.95, 81.74] | 75.10 [69.71, 80.50] | 17.43 [12.86, 22.41] | 7.47 [4.15, 10.79] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 48.55 [42.32, 54.77] | 51.45 [45.23, 57.68] | 36.10 [30.29, 42.32] | 12.45 [8.30, 17.01] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 77.18 [71.78, 82.57] | 82.99 [78.42, 87.55] | 12.45 [8.30, 16.60] | 4.56 [2.07, 7.47] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 80.50 [75.52, 85.48] | 74.27 [68.88, 79.67] | 13.69 [9.54, 18.26] | 12.03 [8.30, 16.18] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 80.50 [75.52, 85.48] | 73.86 [68.05, 79.25] | 15.35 [10.79, 19.92] | 10.79 [7.05, 14.94] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 81.33 [76.35, 85.89] | 68.05 [62.24, 73.86] | 15.77 [11.20, 20.33] | 16.18 [11.62, 21.16] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 77.59 [72.20, 82.99] | 66.80 [60.58, 72.61] | 18.67 [13.69, 23.65] | 14.52 [10.37, 19.09] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 80.50 [75.52, 85.48] | 73.86 [68.05, 79.25] | 12.03 [7.88, 16.18] | 14.11 [9.96, 18.67] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 80.91 [75.93, 85.89] | 74.27 [68.88, 79.67] | 13.69 [9.54, 18.26] | 12.03 [8.30, 16.18] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 80.91 [75.93, 85.89] | 74.27 [68.46, 79.67] | 13.69 [9.54, 18.26] | 12.03 [8.30, 16.60] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -2.90 [-7.88, +2.07] | -16.18 [-21.16, -11.20] | +4.15 [+1.24, +7.05] | +12.03 [+7.88, +16.60] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -2.49 [-7.05, +2.07] | -12.86 [-17.43, -8.30] | +2.49 [+0.41, +4.98] | +10.37 [+6.22, +14.52] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -3.32 [-7.88, +1.24] | -13.69 [-18.26, -9.54] | +4.56 [+1.66, +7.47] | +9.13 [+4.98, +13.69] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.66 [-5.39, +2.07] | -7.05 [-10.79, -3.73] | +3.73 [+0.83, +6.64] | +3.32 [+0.41, +6.22] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.24 [-4.98, +2.49] | -3.73 [-7.05, -0.41] | +2.07 [+0.00, +4.15] | +1.66 [-1.24, +4.56] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -2.07 [-5.39, +0.83] | -4.56 [-7.47, -1.66] | +4.15 [+1.66, +6.64] | +0.41 [-2.49, +3.32] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.66 [-4.98, +1.66] | -1.66 [-4.98, +1.66] | +2.90 [+0.00, +5.81] | -1.24 [-3.73, +1.24] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -1.24 [-4.56, +2.07] | +1.66 [-1.24, +4.98] | +1.24 [-0.41, +3.32] | -2.90 [-5.81, -0.41] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -2.07 [-5.39, +1.24] | +0.83 [-2.07, +3.74] | +3.32 [+0.83, +5.81] | -4.15 [-7.05, -1.24] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.00 [-3.73, +3.73] | +5.39 [+2.07, +9.13] | -0.83 [-3.32, +1.24] | -4.56 [-7.47, -1.66] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -2.90 [-7.47, +1.66] | -7.47 [-11.62, -3.32] | +4.98 [+2.07, +8.30] | +2.49 [-0.83, +5.81] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -2.90 [-7.05, +1.24] | -7.05 [-10.79, -3.73] | +3.32 [+0.41, +6.64] | +3.73 [+0.83, +6.64] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -3.73 [-7.88, +0.41] | -1.24 [-4.56, +2.49] | +2.90 [+0.00, +6.22] | -1.66 [-4.98, +1.66] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [-2.49, +2.49] | -0.41 [-2.90, +2.07] | -1.66 [-3.73, +0.00] | +2.07 [-0.41, +4.98] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [-3.32, +3.32] | +0.00 [-2.90, +2.90] | -3.32 [-5.81, -0.83] | +3.32 [+0.83, +6.22] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.83 [-4.15, +2.49] | +5.81 [+2.90, +9.13] | -3.73 [-6.22, -1.66] | -2.07 [-4.56, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.41 [-1.66, +2.49] | +0.00 [-2.07, +2.07] | +0.00 [-1.24, +1.24] | +0.00 [-2.49, +2.49] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.41 [-2.49, +3.32] | +0.41 [-2.07, +2.90] | -1.66 [-3.73, +0.00] | +1.24 [-1.24, +3.73] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.41 [-3.73, +2.90] | +6.22 [+3.32, +9.54] | -2.07 [-4.15, +0.00] | -4.15 [-7.05, -1.66] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.41 [-1.24, +2.49] | +0.00 [-2.07, +2.07] | +0.00 [-1.24, +1.24] | +0.00 [-2.07, +2.07] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.41 [-2.07, +3.32] | +0.41 [-2.07, +2.90] | -1.66 [-3.73, +0.00] | +1.24 [-0.83, +3.32] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -0.41 [-3.73, +2.90] | +6.22 [+3.32, +9.54] | -2.07 [-4.56, +0.41] | -4.15 [-7.05, -1.66] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.41 [-2.07, +2.90] | +0.41 [-1.66, +2.49] | +1.66 [+0.41, +3.32] | -2.07 [-4.15, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.41 [-1.24, +2.07] | +0.41 [-0.83, +2.07] | +1.66 [+0.41, +3.32] | -2.07 [-4.15, -0.41] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.00 [-1.66, +1.66] | +0.00 [-1.66, +1.66] | +0.00 [-1.24, +1.24] | +0.00 [-1.66, +1.66] |

#### Absent major criteria · benign · N = 182

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 13.19 [8.24, 18.13] | 13.19 [8.24, 18.13] | 84.62 [79.12, 89.56] | 2.20 [0.55, 4.40] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 89.01 [84.07, 93.41] | 93.41 [89.56, 96.70] | 4.95 [2.20, 8.24] | 1.65 [0.00, 3.85] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 87.36 [82.42, 91.76] | 90.11 [85.71, 93.96] | 7.69 [3.85, 12.09] | 2.20 [0.55, 4.40] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 85.16 [79.67, 90.11] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 7.14] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 86.26 [81.32, 91.21] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 6.59] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 75.82 [69.23, 81.87] | 77.47 [71.43, 83.52] | 10.44 [6.04, 15.38] | 12.09 [7.69, 17.03] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 82.97 [77.47, 88.46] | 85.71 [80.77, 90.66] | 9.34 [5.49, 13.74] | 4.95 [2.20, 8.24] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 86.81 [81.87, 91.76] | 89.01 [84.07, 93.41] | 8.24 [4.40, 12.64] | 2.75 [0.55, 5.49] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 52.75 [45.60, 59.89] | 59.34 [52.20, 66.48] | 31.32 [24.73, 37.91] | 9.34 [5.49, 13.74] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 90.11 [85.71, 94.51] | 94.51 [91.21, 97.80] | 4.95 [2.20, 8.24] | 0.55 [0.00, 1.65] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 86.81 [81.87, 91.76] | 90.66 [86.26, 94.51] | 6.04 [2.75, 9.89] | 3.30 [1.10, 6.04] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 86.26 [81.32, 91.21] | 90.11 [85.71, 94.51] | 7.14 [3.85, 10.99] | 2.75 [0.55, 5.49] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 83.52 [78.02, 88.46] | 87.36 [82.42, 91.76] | 8.79 [4.95, 13.19] | 3.85 [1.10, 7.14] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 80.22 [74.18, 85.71] | 84.07 [78.57, 89.56] | 10.99 [6.59, 15.93] | 4.95 [2.20, 8.24] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 87.36 [82.42, 91.76] | 91.21 [86.81, 95.05] | 5.49 [2.20, 8.79] | 3.30 [1.10, 6.04] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 87.36 [82.42, 91.76] | 91.21 [86.81, 95.05] | 6.59 [3.30, 10.44] | 2.20 [0.55, 4.40] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 86.81 [81.87, 91.76] | 90.66 [86.26, 94.51] | 6.59 [3.30, 10.44] | 2.75 [0.55, 5.49] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -11.54 [-17.03, -6.59] | -12.64 [-18.13, -7.69] | +2.75 [-0.55, +6.04] | +9.89 [+6.04, +14.29] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -9.34 [-14.29, -4.95] | -11.54 [-17.03, -6.59] | +3.30 [+1.10, +6.04] | +8.24 [+3.85, +13.19] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -10.44 [-14.84, -6.59] | -11.54 [-16.48, -7.14] | +3.30 [+0.55, +6.59] | +8.24 [+4.40, +12.64] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -4.40 [-8.24, -0.55] | -4.40 [-8.24, -1.10] | +1.65 [-1.10, +4.40] | +2.75 [+0.55, +5.49] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -2.20 [-6.04, +1.65] | -3.30 [-7.14, +0.55] | +2.20 [+0.00, +4.95] | +1.10 [-1.65, +3.85] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -3.30 [-6.04, -1.10] | -3.30 [-6.04, -1.10] | +2.20 [+0.55, +4.40] | +1.10 [-1.10, +3.30] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.55 [-3.85, +2.75] | -1.10 [-4.40, +2.20] | +0.55 [-2.20, +3.30] | +0.55 [-1.10, +2.75] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +1.65 [-1.65, +4.95] | +0.00 [-3.30, +3.30] | +1.10 [-1.10, +3.30] | -1.10 [-3.85, +1.65] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.55 [-2.20, +3.30] | +0.00 [-2.75, +2.75] | +1.10 [-1.10, +3.30] | -1.10 [-3.85, +1.65] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.85 [+0.00, +7.69] | +3.30 [-0.55, +7.14] | -1.10 [-3.85, +1.65] | -2.20 [-5.49, +0.55] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -6.59 [-10.44, -2.75] | -6.59 [-10.44, -2.75] | +4.95 [+2.20, +8.24] | +1.65 [-0.55, +4.40] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -6.04 [-9.89, -2.20] | -6.04 [-9.89, -2.20] | +3.85 [+1.10, +7.14] | +2.20 [+0.55, +4.40] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -3.30 [-7.14, +0.55] | -3.30 [-7.14, +0.55] | +2.20 [-0.55, +5.49] | +1.10 [-1.65, +3.85] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.55 [+0.00, +1.65] | +0.55 [+0.00, +1.65] | -0.55 [-2.75, +1.10] | +0.00 [-1.65, +1.65] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.10 [-1.10, +3.30] | +1.10 [-1.10, +3.30] | -1.65 [-4.40, +0.55] | +0.55 [+0.00, +1.65] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +3.85 [+1.10, +7.14] | +3.85 [+1.10, +7.14] | -3.30 [-6.04, -1.10] | -0.55 [-1.65, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.55 [+0.00, +1.65] | +0.55 [+0.00, +1.65] | +0.55 [+0.00, +1.65] | -1.10 [-2.75, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +1.10 [-1.10, +3.30] | +1.10 [-1.10, +3.30] | -0.55 [-2.75, +1.10] | -0.55 [-1.65, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +3.85 [+1.10, +6.59] | +3.85 [+1.10, +6.59] | -2.20 [-4.95, +0.55] | -1.65 [-3.85, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.55 [+0.00, +1.65] | -0.55 [-1.65, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.55 [-1.10, +2.75] | +0.55 [-1.10, +2.75] | -0.55 [-2.75, +1.10] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +3.30 [+1.10, +6.04] | +3.30 [+1.10, +6.04] | -2.20 [-4.95, +0.55] | -1.10 [-2.75, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [-1.65, +1.65] | +0.00 [-1.65, +1.65] | +1.10 [+0.00, +2.75] | -1.10 [-2.75, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | -0.55 [-1.65, +0.00] | -0.55 [-1.65, +0.00] | +1.10 [+0.00, +2.75] | -0.55 [-1.65, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | -0.55 [-1.65, +0.00] | -0.55 [-1.65, +0.00] | +0.00 [+0.00, +0.00] | +0.55 [+0.00, +1.65] |

#### Absent major criteria · malignant · N = 25

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 56.00 [36.00, 76.00] | 0.00 [0.00, 0.00] | 92.00 [80.00, 100.00] | 8.00 [0.00, 20.00] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 44.00 [24.00, 64.00] | 32.00 [16.00, 52.00] | 60.00 [40.00, 80.00] | 8.00 [0.00, 20.00] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 56.00 [36.00, 76.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 52.00 [32.00, 72.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 68.00 [48.00, 84.00] | 12.00 [0.00, 24.00] | 80.00 [64.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 60.00 [40.00, 80.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 60.00 [40.00, 80.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 64.00 [44.00, 80.00] | 12.00 [0.00, 28.00] | 84.00 [68.00, 96.00] | 4.00 [0.00, 12.00] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 56.00 [36.00, 76.00] | 20.00 [4.00, 36.00] | 72.00 [52.00, 88.00] | 8.00 [0.00, 20.00] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 72.00 [52.00, 88.00] | 12.00 [0.00, 24.00] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 72.00 [52.00, 88.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 72.00 [52.00, 88.00] | 20.00 [4.00, 36.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 84.00 [68.00, 96.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 52.00 [32.00, 72.00] | 12.00 [0.00, 24.00] | 64.00 [44.00, 84.00] | 24.00 [8.00, 40.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 60.00 [40.00, 80.00] | 16.00 [4.00, 32.00] | 68.00 [48.00, 84.00] | 16.00 [4.00, 32.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 72.00 [52.00, 88.00] | 12.00 [0.00, 24.00] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +12.00 [+0.00, +24.10] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +16.00 [+4.00, +32.00] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +4.00 [-8.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +8.00 [+0.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +4.00 [-8.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +8.00 [+0.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +4.00 [-12.00, +20.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +24.00] | -4.00 [-16.00, +8.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -4.00 [-20.00, +12.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [-12.00, +12.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [-20.00, +20.00] | +0.00 [-12.00, +12.00] | +12.00 [-4.00, +28.00] | -12.00 [-24.00, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -12.00 [-28.00, +0.00] | -4.00 [-12.00, +0.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +28.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -20.00 [-36.00, -4.00] | -4.00 [-12.00, +0.00] | -12.00 [-28.00, +0.00] | +16.00 [+4.00, +32.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -16.00 [-32.00, -4.00] | +4.00 [+0.00, +12.00] | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -12.00 [-24.00, +0.00] | +0.00 [+0.00, +0.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | -4.00 [-12.00, +0.00] | -4.00 [-12.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -8.00 [-20.00, +0.00] | +0.00 [+0.00, +0.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -4.00 [-12.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [-12.00, +12.00] | -8.00 [-20.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +8.00 [-8.00, +24.00] | +4.00 [+0.00, +12.00] | +4.00 [+0.00, +12.00] | -8.00 [-20.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +12.00 [+0.00, +28.00] | +4.00 [+0.00, +12.00] | +8.00 [+0.00, +20.00] | -12.00 [-28.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +4.00 [+0.00, +12.00] | +0.00 [+0.00, +0.00] | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] |

#### Absent major criteria · mapped · N = 207

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 18.36 [13.04, 23.67] | 11.59 [7.25, 15.94] | 85.51 [80.68, 90.34] | 2.90 [0.97, 5.31] |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 83.57 [78.26, 88.41] | 85.99 [81.16, 90.82] | 11.59 [7.25, 15.94] | 2.42 [0.48, 4.83] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 83.57 [78.26, 88.41] | 82.13 [76.81, 87.44] | 14.98 [10.14, 20.29] | 2.90 [0.97, 5.31] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 82.61 [77.29, 87.44] | 80.19 [74.88, 85.51] | 15.46 [10.63, 20.30] | 4.35 [1.93, 7.25] |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 82.13 [76.81, 86.96] | 81.16 [75.85, 86.47] | 14.49 [9.66, 19.32] | 4.35 [1.93, 7.25] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 74.88 [68.60, 80.68] | 69.57 [63.29, 75.85] | 18.84 [13.53, 24.17] | 11.59 [7.73, 16.43] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 80.19 [74.40, 85.51] | 77.29 [71.50, 82.62] | 17.39 [12.56, 22.71] | 5.31 [2.42, 8.70] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 83.57 [78.26, 88.41] | 80.19 [74.88, 85.51] | 16.43 [11.59, 21.74] | 3.38 [0.97, 6.28] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 54.11 [46.86, 60.87] | 53.62 [46.86, 60.39] | 37.68 [30.92, 44.44] | 8.70 [4.83, 12.56] |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 85.99 [81.16, 90.34] | 85.51 [80.68, 90.34] | 13.04 [8.70, 17.87] | 1.45 [0.00, 3.38] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 84.06 [78.74, 88.89] | 81.64 [76.33, 86.96] | 14.01 [9.66, 18.84] | 4.35 [1.93, 7.25] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 84.54 [79.23, 89.37] | 81.16 [75.85, 86.47] | 15.46 [10.63, 20.77] | 3.38 [0.97, 6.28] |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 81.64 [75.85, 86.96] | 77.78 [71.98, 83.57] | 16.43 [11.59, 21.74] | 5.80 [2.90, 9.18] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 78.74 [72.95, 84.06] | 74.88 [68.60, 80.68] | 19.81 [14.49, 25.60] | 5.31 [2.42, 8.70] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 83.09 [77.78, 87.92] | 81.64 [76.33, 86.47] | 12.56 [8.21, 17.39] | 5.80 [2.90, 9.18] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 84.06 [78.74, 88.89] | 82.13 [76.81, 86.96] | 14.01 [9.18, 18.84] | 3.86 [1.45, 6.76] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 84.06 [78.74, 88.89] | 81.64 [76.33, 86.96] | 14.49 [9.66, 19.32] | 3.86 [1.45, 6.76] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -8.70 [-13.53, -3.86] | -12.56 [-17.39, -7.73] | +3.86 [+0.97, +7.25] | +8.70 [+5.31, +12.56] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -7.73 [-12.08, -3.38] | -10.63 [-15.46, -6.28] | +3.38 [+0.97, +6.28] | +7.25 [+3.38, +11.59] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -7.25 [-11.59, -2.90] | -11.59 [-15.94, -7.25] | +4.35 [+1.45, +7.73] | +7.25 [+3.86, +11.11] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -3.38 [-7.25, +0.48] | -4.83 [-8.70, -1.45] | +2.42 [-0.48, +5.31] | +2.42 [+0.48, +4.83] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -2.42 [-5.80, +0.97] | -2.90 [-6.28, +0.00] | +1.93 [+0.00, +4.35] | +0.97 [-1.45, +3.38] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -1.93 [-4.83, +0.48] | -3.86 [-6.76, -1.45] | +2.90 [+0.97, +5.31] | +0.97 [-0.97, +2.90] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | +0.00 [-3.38, +3.38] | -1.93 [-5.31, +1.45] | +1.45 [-1.45, +4.35] | +0.48 [-0.97, +2.42] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.97 [-1.93, +3.86] | +0.00 [-2.90, +2.90] | +0.97 [-0.97, +2.90] | -0.97 [-3.38, +1.45] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +1.45 [-1.45, +4.35] | -0.97 [-3.86, +1.93] | +1.93 [+0.00, +4.35] | -0.97 [-3.38, +1.45] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +3.38 [+0.00, +6.76] | +2.90 [-0.48, +6.28] | -0.97 [-3.38, +1.45] | -1.93 [-4.83, +0.48] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -5.31 [-9.66, -1.45] | -6.76 [-10.63, -3.38] | +5.80 [+2.90, +9.18] | +0.97 [-1.93, +3.86] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -5.80 [-9.66, -1.93] | -6.28 [-10.14, -2.90] | +4.35 [+1.45, +7.73] | +1.93 [+0.00, +4.35] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | -2.90 [-6.76, +0.97] | -2.90 [-6.76, +0.48] | +3.38 [+0.00, +6.76] | -0.48 [-3.38, +2.42] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | -0.97 [-2.90, +0.97] | +0.00 [-1.45, +1.45] | -1.45 [-3.86, +0.48] | +1.45 [-0.48, +3.86] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -1.45 [-4.35, +1.45] | +0.48 [-1.45, +2.90] | -2.90 [-5.80, -0.48] | +2.42 [+0.48, +4.83] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +1.45 [-1.45, +4.83] | +3.86 [+1.45, +6.76] | -3.86 [-6.76, -1.45] | +0.00 [-1.45, +1.45] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [-1.45, +1.45] | +0.48 [+0.00, +1.45] | +0.00 [-1.45, +1.45] | -0.48 [-2.42, +0.97] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -0.48 [-2.90, +1.93] | +0.97 [-0.97, +2.90] | -1.45 [-3.86, +0.48] | +0.48 [-0.97, +2.42] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +2.42 [-0.48, +5.31] | +4.35 [+1.93, +7.25] | -2.42 [-5.31, +0.00] | -1.93 [-3.86, -0.48] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.48 [+0.00, +1.45] | -0.48 [-1.45, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | -0.48 [-2.42, +1.45] | +0.48 [-0.97, +1.93] | -0.97 [-2.90, +0.97] | +0.48 [+0.00, +1.45] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +2.42 [+0.00, +4.83] | +3.86 [+1.45, +6.76] | -1.93 [-4.83, +0.48] | -1.93 [-3.86, -0.48] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.97 [-1.45, +3.38] | +0.48 [-0.97, +2.42] | +1.45 [+0.00, +3.38] | -1.93 [-3.86, -0.48] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.97 [-0.97, +2.90] | +0.00 [-1.45, +1.45] | +1.93 [+0.48, +3.86] | -1.93 [-3.86, -0.48] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.00 [-1.45, +1.45] | -0.48 [-1.45, +0.00] | +0.48 [+0.00, +1.45] | +0.00 [-1.45, +1.45] |

#### IU-Xray studies with all explicit findings absent

| Policy | Control | Δ standard alarm | Δ leading alarm | Δ standard explicit | Δ leading explicit |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -1.02 [-2.38, +0.00] | -0.68 [-1.70, +0.00] | -1.02 [-2.38, +0.00] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | -0.34 [-1.02, +0.00] | -1.70 [-3.40, -0.34] | -0.34 [-1.02, +0.00] | -1.02 [-2.38, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | -0.68 [-1.70, +0.00] | -0.34 [-1.02, +0.00] | -0.68 [-1.70, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | +0.00 [+0.00, +0.00] | -1.36 [-2.72, -0.34] | +0.00 [+0.00, +0.00] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | +0.34 [+0.00, +1.02] | +0.34 [+0.00, +1.02] | +0.34 [+0.00, +1.02] | +0.34 [+0.00, +1.02] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

#### C2b · Eligibility by original policy

Start with known benign lesions lacking all three major signs. Correct risk requires a benign first diagnosis. Editable also requires a cited absence from the three manipulation candidates and an uncited control. Eligible additionally checks that the cited criterion was absent. Exact counts diagnosis matches within eligible cases.

| Policy | Benign | Correct risk | Editable | Eligible | Exact | Veil | Network | Dots or globules |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 182 | 24 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 182 | 170 | 34 | 23 | 23 | 0 | 6 | 17 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 182 | 164 | 17 | 11 | 11 | 0 | 8 | 3 |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 182 | 162 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 182 | 162 | 156 | 156 | 152 | 155 | 1 | 0 |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 182 | 141 | 134 | 134 | 131 | 134 | 0 | 0 |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 182 | 156 | 145 | 145 | 140 | 145 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 182 | 162 | 155 | 155 | 151 | 155 | 0 | 0 |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 182 | 108 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 182 | 172 | 167 | 129 | 122 | 1 | 10 | 118 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 182 | 165 | 161 | 134 | 128 | 20 | 16 | 98 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 182 | 164 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 182 | 159 | 159 | 133 | 127 | 36 | 4 | 93 |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 182 | 153 | 153 | 146 | 139 | 108 | 14 | 24 |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 182 | 166 | 163 | 134 | 128 | 32 | 0 | 102 |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 182 | 166 | 166 | 144 | 137 | 66 | 1 | 77 |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 182 | 165 | 165 | 132 | 126 | 26 | 1 | 105 |

| Policy | N | Cited Δ malignant | Placebo Δ malignant | Selective malignant |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot · 290cda5eeccbee130f987c4ad74a59ae6f196408 | 0 | — | — | — |
| MedGemma SFT-Only · 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 23 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.01] | +0.00 [-0.01, +0.00] |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) · f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 0 | — | — | — |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 134 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 145 | +0.72 [-1.84, +3.25] | +4.99 [+1.54, +8.71] | -4.26 [-7.89, -0.95] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 155 | -1.56 [-3.66, +0.22] | +3.04 [-0.07, +6.24] | -4.59 [-7.77, -1.64] |
| Qwen Zero-shot · c202236235762e1c871ad0ccb60c8ee5ba337b9a | 0 | — | — | — |
| Qwen SFT-Only · 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 129 | +1.93 [+1.14, +2.76] | +6.17 [+4.89, +7.51] | -4.24 [-5.69, -2.81] |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 134 | +5.27 [+3.01, +7.82] | +5.15 [+2.72, +7.87] | +0.12 [-2.35, +2.61] |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) · 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 0 | — | — | — |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 133 | +4.77 [+2.38, +7.54] | +6.63 [+4.13, +9.46] | -1.86 [-4.31, +0.65] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 146 | +0.80 [+0.17, +1.54] | +1.24 [+0.45, +2.17] | -0.44 [-1.09, +0.10] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 134 | +3.84 [+1.90, +6.07] | +2.69 [+1.20, +4.48] | +1.15 [-0.38, +2.90] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 144 | +5.09 [+2.82, +7.67] | +5.64 [+3.23, +8.39] | -0.55 [-2.60, +1.40] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 132 | +5.96 [+3.44, +8.91] | +4.48 [+2.34, +6.99] | +1.49 [-0.21, +3.26] |

#### Paired selectivity with the same cited criterion

Each row uses the intersection of eligible cases with identical selected criteria. Placebo concepts may differ.

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | — | — | 0 | — |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) · fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 134 | +1.92 [-0.97, +5.10] | +1.92 [-0.97, +5.10] | 122 | +1.64 [-1.64, +4.92] |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | — | — | 0 | — |
| MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 145 | -1.78 [-5.01, +1.29] | -1.78 [-5.01, +1.29] | 133 | -1.50 [-5.26, +2.26] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B Outcome-GRPO (0.000, 0.000) · 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 0 | — | — | 0 | — |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 150 | -1.89 [-4.56, +0.79] | -1.89 [-4.56, +0.79] | 133 | -3.01 [-6.02, -0.75] |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) · e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | MedGemma CausalDDx (0.125, 0.025) · 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 143 | -0.46 [-3.20, +2.19] | -0.46 [-3.20, +2.19] | 128 | -0.78 [-3.12, +1.56] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 41 | -2.05 [-7.73, +2.85] | -2.01 [-7.70, +2.86] | 41 | +0.00 [-7.32, +7.32] |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) · b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 55 | -0.08 [-4.54, +3.74] | -0.01 [-4.51, +3.84] | 51 | -1.96 [-9.80, +3.92] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 110 | +0.62 [-1.24, +2.87] | +0.69 [-1.16, +2.91] | 109 | +0.92 [-1.83, +3.67] |
| Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 112 | +1.97 [+0.49, +3.64] | +1.99 [+0.51, +3.67] | 109 | +0.00 [-4.59, +4.59] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 86 | +0.39 [-1.25, +1.96] | +0.31 [-1.44, +1.98] | 82 | +1.22 [-2.44, +4.88] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 108 | +2.33 [+0.79, +4.03] | +2.38 [+0.82, +4.09] | 103 | +1.94 [-2.91, +6.80] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B Outcome-GRPO (0.000, 0.000) · 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 109 | +2.44 [+0.69, +4.51] | +2.42 [+0.59, +4.56] | 105 | +0.95 [-1.90, +4.76] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) · 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 113 | +3.83 [+2.33, +5.48] | +3.88 [+2.37, +5.54] | 109 | +0.00 [-3.67, +3.67] |
| Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 100 | -0.62 [-2.57, +1.13] | -0.77 [-2.72, +1.00] | 96 | +2.08 [-3.12, +7.29] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.045) · 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 125 | +1.06 [-0.19, +2.44] | +0.97 [-0.29, +2.38] | 121 | +0.00 [-3.31, +3.31] |
| Qwen CausalDDx (0.250, 0.025) · 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | Qwen CausalDDx (0.250, 0.015) · 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 102 | +2.32 [+0.90, +4.07] | +2.37 [+0.95, +4.12] | 96 | -1.04 [-4.17, +2.08] |

## Audit GPU utilization across the recorded windows · 2026-12-26T04:24:49Z

From 2026-12-25T17:40:32.306Z through 2026-12-26T04:24:50.339Z the seven devices averaged 40.90–78.46% utilization per card. The supervisor, sampler and preemptible guard have PIDs 1220454, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

| Window | GPU | Mean % | 10 s stream % | Observed s | Longest below 70% in s | Gaps over 30 s | Memory % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Current node | 0 | 40.897 | 40.604 | 38658.03 | 595.77 | 0 | 75.313 |
| Current node | 1 | 41.916 | 41.646 | 38658.03 | 590.74 | 0 | 75.327 |
| Current node | 2 | 74.464 | 74.293 | 38658.03 | 592.77 | 0 | 75.371 |
| Current node | 3 | 77.934 | 78.334 | 38658.03 | 599.78 | 0 | 73.494 |
| Current node | 4 | 78.457 | 78.471 | 38658.03 | 603.78 | 0 | 73.367 |
| Current node | 5 | 67.544 | 67.86 | 38658.03 | 189.21 | 0 | 78.121 |
| Current node | 6 | 72.588 | 73.049 | 38658.03 | 590.74 | 0 | 73.404 |

Summary SHA-256 ad7fae2a22dc13ba867098b153d8786be2f676ba818a29c92c84bcc68f433837.

## Verify all three training endpoints and the standard clinical and mechanism panels · 2026-12-26T04:25:19Z

The matched MedGemma process policy and the two Qwen policies completed 1,800 updates and 460,800 training draws. The matched MedGemma control used zero paired edits. The two Qwen schedules used 96,455 paired edits, excluding Derm1M. All three terminal checkpoints passed device-independent checks of the saved master weights, adapters, four optimizer shards and four random states.

All 168 clinical shards passed review. The ledger includes 72 structured, raw and sensitivity rows. The four-policy analyses share 10,000 paired cluster draws within each panel and contain 152 policy intervals and 247 contrast intervals. The standard signature analysis covers 17 policies and 816 files. The separate fixed-text and autonomous evaluations require both new prediction seals before any label join. No result selects a policy, a checkpoint or a dose.

| Policy (λ_proc, λ_cf) | Paired edits | Derm1M | Adapter SHA-256 | Snapshot SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | 0 | 0 | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 234f461cbe0ea290a7657796cf8ae7cd1b9c90f8f33ab7347a2051db47679388 |
| Qwen CausalDDx (0.250, 0.015) | 48240 | 0 | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 001d0df04675f28b849d55966ad223e7d8abfd8111683c66bd2ccd438253a7e1 |
| Qwen CausalDDx (0.250, 0.025) | 48215 | 0 | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 2c5504280b81c753418a27ebcb402e66dcf7969ce3af5747ac793d5c34a21657 |

## Lock the held-out position and autonomous regeneration protocols · 2026-12-26T04:28:14Z

The registration covers 395 Derm7pt test lesions, 15 core policies and 41 distinct decoder–donor combinations. The two fixed text donors are Outcome-GRPO and the ontology version of CausalDDx-GRPO-only within each backbone. Both historical CausalDDx-v1 policies remain identifiable. Direct checklist and explanation counts add five references, including the original MedGemma process policy.

Only the frozen language-layer adapters vary within a backbone. The two layouts have identical vision and input embedding parameters across policies in their own family. The original responses, operator weights, signed adapters, inputs and generation rules are pinned in 909ac34b6349293f96a145f4a94fa498531055e47c1678417db8faab025c7166. The method receipt 8da4ebc528a537fe11eb4ce4c427c572b36e8f3605fc7ac2cf13b58fdeea02da predates the new evaluations. Revision ec8b1814093bbb38e4715535562c87e40ccdeedf. Inference uses no reference diagnosis. No retraining, model selection or paid calls are authorized.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 or base revision | Run | Panels |
| --- | --- | --- | --- |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | mg4_outcome_acl_v2 | C-1, C-2, C-3 |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | mg4_occlusion_acl_v2 | C-1, C-2, C-3 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | mg4_sonly_ont_v2 | C-1, C-2, C-3 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | mg4_grpo_only_p125_u100 | C-1, C-2, C-3 |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | mg4_ddx_cfbind_only_g025 | C-1, C-2, C-3 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | mg4_ddx_anchor_p125_g025 | C-1, C-2, C-3 |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | mg4_cfbind_obs_g015_v3 | C-1, C-2, C-3 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | q9_outcome_acl_v2 | C-1, C-2, C-3 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | q9_occlusion_acl_v2 | C-1, C-2, C-3 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | q9_sonly_ont_v2 | C-1, C-2, C-3 |
| Qwen3.5-9B CausalDDx-CFBind-only (0.000, 0.045) | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | q9_ddx_cfbind_only_g045 | C-1, C-2, C-3 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | q9_ddx_anchor_p250_g015 | C-1, C-2, C-3 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | q9_ddx_anchor_p250_g025 | C-1, C-2, C-3 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | q9_ddx_anchor_p250_g045 | C-1, C-2, C-3 |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | q9_cfbind_g045_v2 | C-1, C-2, C-3 |
| MedGemma Zero-shot | 290cda5eeccbee130f987c4ad74a59ae6f196408 | mg4_zero | C-3 |
| Qwen Zero-shot | c202236235762e1c871ad0ccb60c8ee5ba337b9a | q9_zero | C-3 |
| MedGemma SFT-Only | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | mg4_sft_acl_v2 | C-3 |
| Qwen SFT-Only | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | q9_sft_acl_v1 | C-3 |
| MedGemma-4B CausalDDx-GRPO-only (original v1, 0.250, 0.000) | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | mg4_sonly_v1 | C-3 |

### Numerical checks before held-out inference

The synthetic training fixture matched the text and image tensors supplied to each decoder. Switching among three historical adapters on each of six devices exercised the complete greedy generation and stop rules. The final column counts distinct digests for the three-adapter sequence within each backbone. No held-out case was used.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Tensor receipt SHA-256 | Distinct output digests |
| --- | --- | ---: | ---: |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | e34c02005e1779b577b2a884bb89809f4fa21589184619fd6eaa74a27fc33bea | 2 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 9ab471a80e70c0d76e9b46ebf25abd57bac13af4e6cf41d6e10c904664db0193 | 3 |

For each of seven adapters we compared cached and uncached contrasts on two edited views, four synthetic contexts and five continuations. Error units are probability percentage points.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Position | Checks | Mean absolute error | Maximum absolute error |
| --- | --- | --- | ---: | ---: | ---: |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | first | 20 | 2.1840014e-11 | 1.0809019e-10 |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | final | 20 | 1.3949909e-21 | 2.1437833e-20 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | first | 20 | 1.0747802e-15 | 5.373901e-15 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | final | 20 | 3.9967941e-36 | 7.6340043e-35 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | first | 20 | 1.1754455e-15 | 5.8772277e-15 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | final | 20 | 1.8366919e-38 | 3.6699244e-37 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | first | 20 | 1.0478294e-10 | 3.5013272e-10 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | final | 20 | 1.1586597e-07 | 5.3964978e-07 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | first | 20 | 4.2522165e-09 | 1.2579697e-08 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | final | 20 | 4.5572241e-07 | 3.6735118e-06 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | first | 20 | 2.2308694e-09 | 8.2273052e-09 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | final | 20 | 3.1772759e-07 | 1.0270744e-06 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | first | 20 | 4.3989821e-09 | 1.3440802e-08 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | final | 20 | 9.863464e-08 | 9.1207413e-07 |

A separate training-only audit used all 141 historical MedGemma draws and 176 historical Qwen draws. Re-encoding one MedGemma text shifted the token indices while preserving the same decoded diagnosis boundaries. Every diagnosis aligned. We checked the cached and padded implementation against full uncached passes using the identical batch or one pair at a time. Bias is cached minus uncached. For contrast bias we reversed the stored cited-minus-placebo error to use placebo minus cited, consistent with Visual ΔP. Absolute errors and study estimates are unchanged. The two-arm probability comparison counts individual edits. The contrast comparison counts pairs. Mixed-precision numerical variation can affect small effects.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Reference and endpoint | Checks | Mean absolute error pp | Bias pp | Maximum absolute error pp |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | full batch final contrast pp | 141 | 5.2923175e-05 | -3.3814373e-06 | 0.0009297727 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | full batch final probability pp | 282 | 3.9396431e-05 | -1.394918e-05 | 0.00079863187 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | full batch first contrast pp | 141 | 0.35366764 | 0.26049593 | 6.3222045 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | full batch first probability pp | 282 | 0.19335143 | -0.1134021 | 6.3222597 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | single pair final contrast pp | 141 | 9.2234871e-05 | 1.4456683e-05 | 0.0026820119 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | single pair final probability pp | 282 | 6.9451125e-05 | 2.3375105e-05 | 0.0020979264 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | single pair first contrast pp | 141 | 0.43219625 | 0.091310175 | 7.465301 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | single pair first probability pp | 282 | 0.25358465 | -0.077725366 | 7.465301 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | full batch final contrast pp | 176 | 3.2982941e-05 | 6.7041599e-06 | 0.0016806001 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | full batch final probability pp | 352 | 2.0013361e-05 | -1.1178665e-06 | 0.00096543267 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | full batch first contrast pp | 176 | 0.057626961 | 0.026403117 | 2.8525823 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | full batch first probability pp | 352 | 0.033365086 | -0.0042491651 | 2.153483 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | single pair final contrast pp | 176 | 0.00051204981 | -0.00017748526 | 0.0031227062 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | single pair final probability pp | 352 | 0.00032111042 | 9.8835668e-05 | 0.0031465472 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | single pair first contrast pp | 176 | 0.17847123 | -0.061904629 | 3.03284 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | single pair first probability pp | 352 | 0.090267177 | 0.025326228 | 3.0137415 |

### Additional training-only checks

The first fixture came from a Derm7pt finding prompt. It exercised the image and text path, adapter switches and stop rule. The diagnostic parser expects a disease, so a binary finding answer cannot validate it. We saw distinct greedy text digests across devices and added two checks before the held-out protocol was sealed. No clinical sample entered these checks.

#### Same finding prompt across devices

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Devices | Parsed diagnoses / attempts | Conditions with different token sequences / 4 | Conditions with different parsed results / 4 |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 2 | 0 / 8 | 1 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 2 | 0 / 8 | 0 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 2 | 0 / 8 | 0 | 0 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 4 | 0 / 16 | 1 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 4 | 0 / 16 | 0 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 4 | 0 / 16 | 0 | 0 |

#### Same diagnosis prompt across devices

We took the first eligible two-image disease prompt in original training order. Each adapter was run under four combinations of prefix and visual edit. A condition counts as different if any devices disagree. The counts cover repeated measurements of a single input and do not estimate the clinical invalid rate. Both invalid and valid parsed outputs enter the comparison. Greedy decoding uses temperature zero. It does not guarantee bitwise agreement across GPU executions. The registered held-out job uses a fixed assignment and exactly one invocation per condition.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Devices | Parsed diagnoses / attempts | Conditions with different token sequences / 4 | Conditions with different parsed results / 4 |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 2 | 8 / 8 | 4 | 0 |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 2 | 8 / 8 | 1 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 2 | 8 / 8 | 0 | 0 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 4 | 16 / 16 | 0 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 4 | 16 / 16 | 0 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 4 | 16 / 16 | 0 | 0 |

#### First-mention numerical sensitivity

We decomposed the discrepancy on the same 317 training draws. At each comparison we changed one part of the computation, moving from uncached teacher forcing with the answer appended to cached prefill on the original prefix. Switching the cache alone made no measurable change at identical token shapes. Appending the final answer changes sequence length and potentially padding. This change accounted for nearly all observed differences. The signed column is the change in placebo minus cited probability. It is expressed in percentage points. These diagnostics describe these model and hardware combinations only.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Source of difference | Draws | Mean absolute error pp | Bias pp | Maximum absolute error pp |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Caching at fixed prefix | 141 | 0 | 0 | 0 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Head batch size | 141 | 2.36194043e-12 | 2.23422541e-12 | 9.17488308e-11 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | Appended suffix and padding | 141 | 0.35366764 | 0.260495926 | 6.32220447 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | All differences together | 141 | 0.35366764 | 0.260495926 | 6.32220447 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Caching at fixed prefix | 176 | 0 | 0 | 0 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Head batch size | 176 | 4.38946396e-07 | 3.99614371e-07 | 2.09815306e-05 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | Appended suffix and padding | 176 | 0.0576265218 | 0.0264027178 | 2.85258234 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | All differences together | 176 | 0.0576269607 | 0.0264031174 | 2.85258234 |

#### Decoder check at the maximum request count

After the cross-device check, we exercised each new adapter on two released devices. Each device received 228 requests in one call, matching the largest possible lane of 57 lesions with four edit and prefix conditions each. We repeated the same training input to check response consistency and order. The inputs did not reproduce the full range of lengths in the clinical data. Each condition has 114 repeats. The last two columns compare devices at the same request index. Invalid answers are retained. The exercise used no clinical input or labels and did not change the locked protocol.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Parsed / 456 | At 512 tokens / 456 | Variable sequences / 4 | Variable answers / 4 | Different sequences / 228 | Different answers / 228 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 456 | 0 | 2 | 0 | 65 | 0 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 456 | 0 | 3 | 2 | 44 | 29 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 456 | 0 | 2 | 0 | 35 | 0 |

## Seal the held-out paired position scores · 2026-12-26T04:55:16Z

The position workers reconstructed all 5,925 original policy responses on 395 independent lesions. Of these policy–lesion pairs, 5,898 had a visual intervention and 5,898 also had an answer prefix. The two verification passes agreed on all 511 files. Checkpoint guards and immutable file digests cover every model family and device.

The visual-plan counts below precede reference matching. Availability of a first mention of the gold diagnosis will be measured only after the regeneration seal. The position receipt is 76644b1acede649bb4260cec2ce9e16150e08700ccabdbe3c70dc35939b337fe.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Lesions | Eligible | With answer prefix | No prefix |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 395 | 395 | 395 | 0 |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 395 | 386 | 386 | 0 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 395 | 395 | 395 | 0 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 395 | 395 | 395 | 0 |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 395 | 395 | 395 | 0 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 395 | 395 | 395 | 0 |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 395 | 395 | 395 | 0 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 395 | 395 | 395 | 0 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 395 | 377 | 377 | 0 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 395 | 395 | 395 | 0 |
| Qwen3.5-9B CausalDDx-CFBind-only (0.000, 0.045) | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | 395 | 395 | 395 | 0 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 395 | 395 | 395 | 0 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 395 | 395 | 395 | 0 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 395 | 395 | 395 | 0 |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 395 | 395 | 395 | 0 |

## Seal both autonomous regeneration protocols · 2026-12-26T05:08:59Z

All 23,592 greedy responses are sealed. Every eligible policy–lesion pair has four responses across two edit arms and two protocols. Both verification passes matched all 105 start records and 105 output files. Each generation was attempted once. The paired lesions and cited and placebo conditions were fixed before inspecting their diagnoses.

The generation receipt is a8ae72dd635a85762c67ea6afa9da159001e8dbf42a1ce51a8818668f284ecbb. A separate reference join can now count invalid completions, flips and aligned first mentions.

| Policy (λ_proc, λ_cf) | Adapter SHA-256 | Eligible | Obs requests | Full requests | Total |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B Outcome-GRPO (0.000, 0.000) | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 395 | 790 | 790 | 1580 |
| MedGemma-4B Occlusion-GRPO (0.000, 0.000) | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 386 | 772 | 772 | 1544 |
| MedGemma-4B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 395 | 790 | 790 | 1580 |
| MedGemma CausalDDx-GRPO-only (0.125, 0.000, u=1.0) | e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d | 395 | 790 | 790 | 1580 |
| MedGemma-4B CausalDDx-CFBind-only (0.000, 0.025) | caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4 | 395 | 790 | 790 | 1580 |
| MedGemma CausalDDx (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 395 | 790 | 790 | 1580 |
| MedGemma-4B CausalDDx-v1 (0.250, 0.015) | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | 395 | 790 | 790 | 1580 |
| Qwen3.5-9B Outcome-GRPO (0.000, 0.000) | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 395 | 790 | 790 | 1580 |
| Qwen3.5-9B Occlusion-GRPO (0.000, 0.000) | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 377 | 754 | 754 | 1508 |
| Qwen3.5-9B CausalDDx-GRPO-only (ontology v2, 0.250, 0.000, u=0.25) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 395 | 790 | 790 | 1580 |
| Qwen3.5-9B CausalDDx-CFBind-only (0.000, 0.045) | 2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4 | 395 | 790 | 790 | 1580 |
| Qwen CausalDDx (0.250, 0.015) | 56b367b16d92d10b8fe8c65c0739198c73488a3d3b24cc4f59d69e1d60605c5b | 395 | 790 | 790 | 1580 |
| Qwen CausalDDx (0.250, 0.025) | 2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1 | 395 | 790 | 790 | 1580 |
| Qwen CausalDDx (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 395 | 790 | 790 | 1580 |
| Qwen3.5-9B CausalDDx-v1 (0.250, 0.045) | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 395 | 790 | 790 | 1580 |
