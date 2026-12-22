# TASK-021 · Audit details

## Registered observation experiment · 2026-12-22T09:36:32Z

Training first measures MedGemma at 0.015. Run 2 uses 0.045 only if the signed step-600 history has at most 20 invalid traces, the correct count is within 3,840 of the ontology-floor control or higher, and mean squared drift is at most 0.50. Otherwise it uses 0.005. The choice is sealed before clinical evaluation. Qwen 0.045 runs last. No other dose or seed is authorized.

The hypothesis is that training without observations can weaken a policy's sensitivity to observation edits. A direct comparison tests the change at equal binding weight. All other training settings, including frozen FiLM, remain fixed. The new training run starts from the same SFT policy. Revision ce13840b9536e687193fd34367405a42f9535389. Training stream 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

| Frozen comparator | Training history | Step 600 audit |
| --- | ---: | ---: |
| mg4_cfbind_g015_v2 | e5f33a08ae343e0885e6654ba254cf04e0fadbf176a67c20a1f00b6e4143226e | de586e1760e54836788497e66ad80baf5a1bfdabd2009a8ebe63dd38d814f6b2 |
| mg4_sonly_ont_v2 | d670a90e6d2cbfd1168fec64f3d8c5d56e7b67540e43a88a9d350a651a756c1d | 2efc7ed2692923e57e04949b8cd665aa50d71b1636896f6f67892eec03925315 |
| q9_cfbind_g045_v2 | b968009dfe83f09b0d5cc12006b182ccdc188c187f28897557a168fa8a29a0fa | f5bbb1073fa87703aea324632225512e355a72c924ddfb53ad53749dc1199f89 |
| q9_sonly_ont_v2 | d49184976103004ff376b11f7c9bb8cbca4578a29cde3fed30d20ae219c93d73 | 51d028dfa3011ed3f4d072d59ed149704f7e89e8c81391233789d8d356a24760 |

## Verify prefix exclusion and registered training streams · 2026-12-22T09:37:31Z

The four registered configurations cover three training runs. MedGemma 0.015 comes first. The signed training rule will allow one of 0.045 and 0.005. Qwen 0.045 comes last. Each uses seed 2027 and the same 600-step prompt stream. Design digest f7fe8489fb08b6f05f412ae6d6a60e6dd971d37f2219275a2d8a367120a36b00.

The original sampled token IDs through the last complete observation are retained. A diagnostic, differential or answer tag inside this prefix aborts scoring. The prefix and answer opener are excluded from the log probability sum. Each pair uses the same gold target, a margin of 0.30, a detached intact anchor, Smooth L1 beta 0.25 and a loss cap of 1.0. The scalar flip coefficient and gamma remain zero. The unmapped weight is 0.25 on Derm7pt, SkinCon and IU-Xray and 1.0 on Derm1M.

The 32 focused tests include exact token boundaries, forbidden tags, gold-only supervision, signed gradients, anchor detachment and bitwise replay of all five receipt fields. The ACL regression suite passed 1,899 tests. No SFT or FiLM training occurred. Clinical comparisons use 10,000 paired bootstrap draws against Outcome, S-only, S-only ontology and the direct reference for each backbone.

## Start mg4_cfbind_obs_g015_v3 · 2026-12-22T09:37:50Z

The 70-hour guard registered mg4_cfbind_obs_g015_v3 at 2026-12-22T09:37:48.710816+00:00 with registered training source ce13840b9536e687193fd34367405a42f9535389. The launch revision is ce13840b9536e687193fd34367405a42f9535389. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## mg4_cfbind_obs_g015_v3 step=3 elapsed=0.051h · 2026-12-22T09:41:51Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.30%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,591 tokens. Mean update time was 21.97 seconds. Highest policy allocation was 31.23 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 022fc44944d30544adc047a76e149ab87ad9bfa6b0c1c936dd14906629d2a356. Snapshot 86d2f403b31af1e67721537a4cdb655cf8ccb265b5830a53d3c9f79d950cb54c across 17 files. Audit eee08446f58a204aad1e91e423f222fae10f519db5fef3dda8af770176cd00ec. Signed rank receipts a7ed40b5788f5a0bd40220140052b3a9aa0653cd540f6222bf0e1929325ebfc7.

The independent receipt calculation verified 1,292 directed observations, 2 duplicate penalties, 67 attenuated responses and 324 cited and placebo comparisons. Positive unscaled contrasts occurred on 95 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.357357, mean placebo minus cited log probability -0.015962, active fraction 0.957333, and mean squared placebo drift 0.131900. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 324 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_g015_v3 · 2026-12-22T09:43:04Z

A separate CPU check matched 256 queued training rollouts for mg4_cfbind_obs_g015_v3 to the next update's rank receipts across 1 saved training queues. All 101 eligible contrasts reproduced their exact masked-prefix digests. The check used 3,280 sampled observation tokens and verified the lengths of 167 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only.

Queue and receipt digest 3975648cbcc11204e74cd5079098727f6bd8cd628fa4e835e62174557c5ede27. CPU guard 7c65b856d628a65087db8d897500a5d1f7af0def980a8beb93c92d40400bad43. Verification script 45387379e5e826f541dff85dc77b6a08af0462f3f966af7964b93018fe147847.

## mg4_cfbind_obs_g015_v3 step=93 elapsed=0.526h · 2026-12-22T10:10:13Z

Verified 93 optimizer updates and 23,808 sampled responses. Mean training accuracy was 73.30%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,450,876 tokens. Mean update time was 19.05 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 45201a3aede0c3a7b68ce935b1749ab283be85c7b33169312f27a63c532c8a8b. Adapter face555be31f228b8fae540a721a24978d11cdb6ae264fe8a876c645ad83f11d. Snapshot 85e70458b283e93536b960786c2e0e46d7fa7da315c2cba6af7ade1388ec5bc8 across 17 files. Audit e95f6637c37c25bab8c28540668ef7a5d706d3b0628e7edea0f96604948f2e58. Signed rank receipts 54a0c4677bda3208e66b4f67ad9fa074681d0f1e4c699df8ec26378783952385.

The independent receipt calculation verified 40,320 directed observations, 18 duplicate penalties, 2,411 attenuated responses and 9,347 cited and placebo comparisons. Positive unscaled contrasts occurred on 717 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.366588, mean placebo minus cited log probability 0.004376, active fraction 0.946607, and mean squared placebo drift 1.090202. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 9,347 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Verified A2 inputs offline and checked the TASK-022 training streams · 2026-12-22T10:12:04Z

A2 remains held. The offline manifest commits to all 11,934 Qwen requests over 1,989 cases in both presentation orders. Rebuilding every message produced the same manifest SHA-256 \`873ae23bc1d139305a32cc290cf003802be030d04428c5b8509006ed772a4c8c\`. All 42 local budget, release, time-window and payload checks passed. No A2 calls were sent.

The fixed frame includes 395 Derm7pt cases, 656 DDI cases including 207 V–VI cases, 338 IU-Xray cases, 300 SkinCon cases and 300 Fitzpatrick17k cases. IU-Xray and SkinCon use all questions per case. Proportional allocation uses annotated finding count capped at five crossed with any unseen positive for SkinCon and skin tone crossed with malignancy for Fitzpatrick17k. Sampling is independent of predictions. Planned paired analysis averages both orders per case, counts disagreement as a tie, and separately reports incomplete comparisons and sensitivity bounds. The primary Blind Win Rate denominator includes ties among complete pairs. Intervals use 10,000 case resamples within each panel.

All four historical Qwen Outcome and CVC seed-2028/2029 training logs reused the seed-2027 schedule and prompt order. TASK-022 explicitly requests distinct prompt streams. The native training-only sampler reproduced 2027 exactly and regenerated independent 2028 and 2029 schedules with matching stratum and diagnosis totals. Every step contains 32 distinct cases. The two new seeds vary both the sampled prompts and rollout RNG. Historical controls remain indexed by seed 2027. No Phase II jobs have started.

The isolated implementation passed four focused CPU checks and all three simulated train preflights. The no-process cell uses Outcome accuracy plus the same format term. The local reward, faithfulness gate and clinical risk shaping are all disabled. Selection retains raw reader scores for cited and placebo assignment. On a common fixture, paired edits matched, the process gradient contribution was zero, and all five bounded loss statistics replayed bitwise. The process contrast therefore includes risk shaping and gating. It cannot identify a step bonus alone. Production activation requires complete TASK-021 receipts and regression checks.

## TASK-022 handoff passes the isolated training and evaluation checks · 2026-12-22T10:20:12Z

The isolated Python candidate f113a2472f1a551db34874f27de04384769c7469 is queued locally. Production stays at ce13840b9536e687193fd34367405a42f9535389 throughout TASK-021. The controller will receive the candidate after TASK-021 completion and another instruction check.

The four CPU suites passed 1,905, 1,904, 1,904 and 1,904 tests. The non-ACL configurations each skipped one test. All 38 focused tests passed. Rank-local loaders reproduced all 1,800 ordered batches and all 460,800 rollout seeds were distinct. Negative tests rejected the wrong schedule, seed and horizon. A private state fixture rejected premature activation and then accepted the three training commands in order after simulated completion. The actual queue remains pending.

The two historical comparators account for 790 first answers and 1,580 matching text and visual records. The registered design includes seven clinical and six reciprocal visual comparisons. The latter cover 17 decoder cells and 6,715 case slots. The two summary tables display sample SD only when all three seed estimates exist. No new clinical outcomes were produced by these checks.

## mg4_cfbind_obs_g015_v3 step=180 elapsed=1.002h · 2026-12-22T10:38:48Z

Verified 180 optimizer updates and 46,080 sampled responses. Mean training accuracy was 74.50%, with 4 invalid traces and 0 at the token limit. The ranks generated 2,819,621 tokens. Mean update time was 19.35 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 9e2dd387c2aa4092c69708172fc428dcd33f7adc85db74aef04322c2dbe00397. Adapter b7f3d22a5e138dcc6974b3db3a54d451b70b08baf7c41e6dcd2ecf9218e9ef48. Snapshot 1aaedf7579475b6d43833e3c6d3255bd4752185b729a8816aac636f9b69c7e20 across 17 files. Audit 527586bf74a84afd2da65a4137603e1a06b9147d1f3baac8a25b4abe053703f7. Signed rank receipts 8037dd95ccc408db8c470481d544cdd06bb37bc62395a242c4e46bc6f2a19d8b.

The independent receipt calculation verified 78,285 directed observations, 34 duplicate penalties, 4,189 attenuated responses and 18,629 cited and placebo comparisons. Positive unscaled contrasts occurred on 1,440 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.372422, mean placebo minus cited log probability -0.001179, active fraction 0.943214, and mean squared placebo drift 7.204884. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 18,629 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g015_v3 step=200 elapsed=1.111h · 2026-12-22T10:45:24Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 74.66%, with 4 invalid traces and 0 at the token limit. The ranks generated 3,133,535 tokens. Mean update time was 19.37 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 5555c2ebb6c1f23b92b17ac823ec4bd9b0b7299a36016b7d4ad77c164d7212bb. Snapshot d80a975fc84e1e8aee1c04221f299089d4088cb634547e16a9f81bfe17574af0 across 17 files. Audit ace90af74098f30a909ca6a57edfad137ac7f43f84adb5724d94b18115716871. Signed rank receipts 93c79ce7bca15b1f8010e82e1de83960285ad95c529539947c7eca42b5cb92d7.

The independent receipt calculation verified 86,926 directed observations, 39 duplicate penalties, 4,574 attenuated responses and 20,807 cited and placebo comparisons. Positive unscaled contrasts occurred on 1,571 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.372215, mean placebo minus cited log probability -0.016852, active fraction 0.944217, and mean squared placebo drift 8.314222. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 20,807 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g015_v3 step=288 elapsed=1.589h · 2026-12-22T11:14:05Z

Verified 288 optimizer updates and 73,728 sampled responses. Mean training accuracy was 75.18%, with 14 invalid traces and 0 at the token limit. The ranks generated 4,531,315 tokens. Mean update time was 19.42 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 383190c7a3533be756e03c40a8cb35bec88602fb7c02734115798911bff8b3ef. Adapter 1cbb67102e016015c890aec58629f48ba1524f182b5921f45232b9456e8ad9a5. Snapshot 8aeb3e156aa77f6a27beae0942045c3bbc4226183c4a964587f959922015789b across 17 files. Audit 9d82bb92d19d40e740c8d985aa8c8a2c469f9737b08e8767edc288a9f72657e7. Signed rank receipts 54306dfdccddc2852c2662be14f011da4a9db27c063fbae117494e64bc370a94.

The independent receipt calculation verified 125,626 directed observations, 48 duplicate penalties, 5,882 attenuated responses and 30,276 cited and placebo comparisons. Positive unscaled contrasts occurred on 2,162 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.375645, mean placebo minus cited log probability -0.043391, active fraction 0.943760, and mean squared placebo drift 13.829387. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 30,276 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g015_v3 step=376 elapsed=2.066h · 2026-12-22T11:42:40Z

Verified 376 optimizer updates and 96,256 sampled responses. Mean training accuracy was 75.58%, with 14 invalid traces and 0 at the token limit. The ranks generated 5,931,968 tokens. Mean update time was 19.43 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5f3165655820c35a0fa256a0410125f3fd33d06a0b0d13359dce469f104028c3. Adapter ec840639409eb0ee4021a44a3de0d4e2f9f5d192dd0eee976961f8a4b70da647. Snapshot 8599e4785cba8e0ef3875e3a06d6a277c8cf5e122945055d9ec6cfa0d850d687 across 17 files. Audit e8f8707ea243a7dd9309b43003a190d8e7ab4f2f772fce69af15dc0c982820fd. Signed rank receipts c4b9247b6f53e01adf0359bec66fc5b39355cdc2d52f136d9686adc573f12d01.

The independent receipt calculation verified 164,187 directed observations, 65 duplicate penalties, 7,035 attenuated responses and 39,865 cited and placebo comparisons. Positive unscaled contrasts occurred on 3,273 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.375959, mean placebo minus cited log probability -0.010976, active fraction 0.935914, and mean squared placebo drift 11.524290. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 39,865 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g015_v3 step=400 elapsed=2.196h · 2026-12-22T11:50:29Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 75.70%, with 14 invalid traces and 0 at the token limit. The ranks generated 6,312,191 tokens. Mean update time was 19.43 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter a8514211b612c257a7e4747063898ad71dd6d6a4af6a184a1ce293f24c2fb8a0. Snapshot 856009b2e1b99dc79ea8680d8ff890c7fb08c9c75e6d55a38f2362e2e838008b across 17 files. Audit 940b8b6c6e59fd3a2e87a9e1ecf74bc397f123ae098fdc4e5549a5beff464015. Signed rank receipts 20bc1b3f79713f90ec4fa4365f8208aad12a677aa17a7f34912d04069c51ce74.

The independent receipt calculation verified 174,612 directed observations, 69 duplicate penalties, 7,285 attenuated responses and 42,454 cited and placebo comparisons. Positive unscaled contrasts occurred on 3,549 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.376862, mean placebo minus cited log probability -0.006361, active fraction 0.933861, and mean squared placebo drift 11.562874. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 42,454 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g015_v3 step=488 elapsed=2.674h · 2026-12-22T12:19:14Z

Verified 488 optimizer updates and 124,928 sampled responses. Mean training accuracy was 75.88%, with 14 invalid traces and 0 at the token limit. The ranks generated 7,703,707 tokens. Mean update time was 19.44 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order c4a680be671f8ca5911164bb2ab1b77519f5026be0ce0a23167694368c9f23c9. Adapter 26075d84a0d235047882d67bded6ee122f8b44c5963217f8f6059e65cb343678. Snapshot a285c92ac2c7bdfb978618b42ecfadce90b1fb1941c7d5a459e2d60448c5d3ed across 17 files. Audit 46ce04e3e69fcbda1504614d9a81d093d34c2ce3c362efbdc173989387c245dc. Signed rank receipts e5641c48cf83316e352712c881de73bfefffaf78f3b6cd15286cb4f6af9d2af0.

The independent receipt calculation verified 212,532 directed observations, 83 duplicate penalties, 8,181 attenuated responses and 52,031 cited and placebo comparisons. Positive unscaled contrasts occurred on 4,341 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.378269, mean placebo minus cited log probability -0.027960, active fraction 0.933536, and mean squared placebo drift 12.648400. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 52,031 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g015_v3 step=576 elapsed=3.150h · 2026-12-22T12:47:47Z

Verified 576 optimizer updates and 147,456 sampled responses. Mean training accuracy was 76.16%, with 14 invalid traces and 0 at the token limit. The ranks generated 9,107,678 tokens. Mean update time was 19.45 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 3c40497ef1a21399f156311cb5329caedc0af73e6469940a9afcf06a3253fdd2. Adapter 04f046288364fda7d6b0fa2c4eca56e23c5d7d29685b902238619fd36d389017. Snapshot 05d691db1d63148a496d938dc4ea73a31b618c1121fb3e71e845b75f918c7c85 across 17 files. Audit 778ad61cbb6f4e093374e49cf5ab9079f8bc13c169a0baa9e5da1b98fc86555a. Signed rank receipts 1b83bae741a5dde7858b05bc8291620cedfeab4d512465c768cbca759200b97f.

The independent receipt calculation verified 250,816 directed observations, 89 duplicate penalties, 8,817 attenuated responses and 61,742 cited and placebo comparisons. Positive unscaled contrasts occurred on 5,232 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.380357, mean placebo minus cited log probability -0.037541, active fraction 0.930528, and mean squared placebo drift 14.837434. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 61,742 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g015_v3 step=600 elapsed=3.280h · 2026-12-22T12:55:35Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 76.26%, with 15 invalid traces and 0 at the token limit. The ranks generated 9,486,895 tokens. Mean update time was 19.44 seconds. Highest policy allocation was 32.65 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c. Snapshot fd7e504a496aca7a666d3f591301ad5f9feb1382e83b3fb37410bb9001b93b45 across 13 files. Audit 6d22972ef9af64211a5f072f35b1b74fb6914f6969480875d63d9448a4adc711. Signed rank receipts 8b0cf45fdabac41f269fe7b925653b120a53c729b2b5e3084f9c29e15e3b4a3a.

The independent receipt calculation verified 261,112 directed observations, 89 duplicate penalties, 9,017 attenuated responses and 64,407 cited and placebo comparisons. Positive unscaled contrasts occurred on 5,424 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.381230, mean placebo minus cited log probability -0.064678, active fraction 0.930747, and mean squared placebo drift 15.447993. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 64,407 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Seal the training-only MedGemma decision · 2026-12-22T12:55:53Z

Run 2 is mg4_cfbind_obs_g005_v3. The first MedGemma run has 15 invalid traces, 117,130 correct responses against 120,751 for the control, and mean squared drift 15.447992624. Both training histories contain 153,600 responses. Training accuracy differs by -2.3574 percentage points. The three inclusive thresholds are 20 invalid traces, a maximum deficit of 3,840 correct answers and a drift ceiling of 0.50.

The decision preceded the first new clinical evaluation. Run mg4_cfbind_obs_g045_v3 is excluded. Signed decision 50e1327cf5ac48816d8b7aba6defae1b88cb498781f68d44ce7b1294f1855c20. History digests 1fc51441ba4cede7bcee6043113d8cd7adcee611ea034741acd5bdb9d89a88da and d670a90e6d2cbfd1168fec64f3d8c5d56e7b67540e43a88a9d350a651a756c1d. Receipt digests 8b0cf45fdabac41f269fe7b925653b120a53c729b2b5e3084f9c29e15e3b4a3a and 15041379a3927a4b159f476a0a8732d668d7b503176f06cb607dec4f75c28f88.

## Start mg4_cfbind_obs_g015_v3 clinical evaluation · 2026-12-22T12:56:16Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cfbind_obs_g015_v3. Adapter SHA-256 is fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c.

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_g015_v3 · 2026-12-22T12:56:31Z

A separate CPU check matched 2,304 queued training rollouts for mg4_cfbind_obs_g015_v3 to the next update's rank receipts across 9 saved training queues. All 939 eligible contrasts reproduced their exact masked-prefix digests. The check used 29,098 sampled observation tokens and verified the lengths of 1,716 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only.

Queue and receipt digest 89d0031be1ad4d1b6a25622729fee4778050b1b6acca1c071ec036a436098034. CPU guard bd50fe91d3e63b17c0185820ce9d13158398d5a67f68560960ee08b8266e9abd. Verification script 45387379e5e826f541dff85dc77b6a08af0462f3f966af7964b93018fe147847.
