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

## Verify first answers for mg4_cfbind_obs_g015_v3 · 2026-12-22T13:09:52Z

MedGemma-4B with CausalDDx-Obs-015-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 209 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 14 | 18.99 | 26.93 | 13.63 | 34.65 | — | — |
| Derm7pt | structured | 395 | 0 | 67.85 | 54.42 | 46.66 | 53.47 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 67.85 | 54.42 | 46.66 | 53.47 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 77.79 | — | 46.90 | — | 88.09 | 51.88 |
| Derm7pt checklist | structured | 2765 | 0 | 79.31 | — | 44.98 | — | 91.00 | 52.25 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.31 | — | 44.98 | — | 91.00 | 52.25 |
| SkinCon | raw | 31008 | 0 | 91.58 | — | 27.54 | — | 91.99 | 56.82 |
| SkinCon | structured | 31008 | 0 | 92.17 | — | 27.32 | — | 92.81 | 57.84 |
| SkinCon | structured-closed-retry | 31008 | 0 | 92.17 | — | 27.32 | — | 92.81 | 57.84 |
| IU-Xray | raw | 607 | 0 | 97.69 | — | 56.08 | — | 98.92 | 86.00 |
| IU-Xray | structured | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.69 | — | 55.52 | — | 99.28 | 85.42 |
| MedThinkVQA | raw | 720 | 129 | 35.28 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.31 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.31 | — | — | — | — | — |
| DDI | raw | 656 | 12 | 76.07 | 55.80 | 54.77 | 13.45 | — | — |
| DDI V–VI | raw | 207 | 7 | 78.26 | 57.49 | 58.97 | 18.75 | — | — |
| DDI | structured | 656 | 0 | 67.68 | 63.76 | 61.98 | 55.56 | — | — |
| DDI V–VI | structured | 207 | 0 | 66.67 | 57.21 | 56.52 | 39.58 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 67.68 | 63.76 | 61.98 | 55.56 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 66.67 | 57.21 | 56.52 | 39.58 | — | — |
| Fitzpatrick17k | raw | 3000 | 54 | 55.70 | 55.70 | 48.07 | 16.47 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 75.23 | 75.23 | 74.90 | 63.67 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 75.23 | 75.23 | 74.90 | 63.67 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c. Prediction set afe77fc543d788ac5a18fcdeb96a15fd4cfa3d23ac009cb235d4e82819cfc789. Clinical replay 5b42038063c98dff12fe6e509c9d49a75cc8e93bd9f1aa9901d7184740a8dc5f.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | e7324372fe460bf69389a44adb3dcac4525a746d9156d73bea7f442183057396 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | a3696c86b90008c14d3898b6de3232da62a0ceffb7a5bedbc7002c1854832035 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | c0dce0634f1fd8462de5e7f531fcd021167e352cce7efc4a06b22b726f1ec0ee | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 6e10f022b04d78bf4488c6d5049a25054390f4db712526e4223a783161300ea3 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | de2785e157af90e2eba78b4ce88ec402899e6284eeccbbd5005621ca4025d3f0 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | d9185aed604afed664650582f862ee19e530b2e2750151c66f995199f6ee9bff | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 30e6417911acd9ab24084b4d6dfdc9b749eefc0d7e4fef40e53a0463d0dfa5b3 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start mg4_cfbind_obs_g005_v3 · 2026-12-22T13:10:17Z

The 70-hour guard registered mg4_cfbind_obs_g005_v3 at 2026-12-22T13:10:14.909704+00:00 with registered training source ce13840b9536e687193fd34367405a42f9535389. The launch revision is ce13840b9536e687193fd34367405a42f9535389. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.005. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Pair clinical outcomes for mg4_cfbind_obs_g015_v3 · 2026-12-22T13:10:52Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 4838861f8ff6cf8ec36a5605a82db304bcd9ba2d11e549245d5c5711162009b5.

### mg4_cfbind_obs_g015_v3 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.85 | 69.62 | -1.77 [-5.32, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 54.42 | 55.62 | -1.20 [-8.20, +5.72] |
| Derm7pt | Macro F1 | 395 | 395 | 46.66 | 54.40 | -7.75 [-13.62, -1.51] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 52.48 | +0.99 [-4.95, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.25 | 54.26 | -2.01 [-4.13, +0.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 91.19 | -0.19 [-1.20, +0.77] |
| SkinCon | Positive F1 | 31008 | 644 | 57.84 | 59.97 | -2.13 [-2.67, -1.60] |
| SkinCon | Specificity | 31008 | 644 | 92.81 | 93.55 | -0.74 [-0.90, -0.59] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.05 | 62.92 | -0.87 [-1.35, -0.40] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 92.70 | -0.29 [-0.44, -0.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.44 | 25.85 | -4.41 [-6.73, -2.01] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.27 | 96.64 | -2.37 [-2.84, -1.94] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-1.94, +1.94] |
| DDI | Acc | 656 | 656 | 67.68 | 66.16 | +1.52 [-1.37, +4.42] |
| DDI | BAcc | 656 | 656 | 63.76 | 61.97 | +1.79 [-1.64, +5.27] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 53.22 | +2.34 [-3.70, +8.43] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 64.25 | +2.42 [-3.38, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 57.21 | 54.91 | +2.30 [-5.20, +9.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 37.50 | +2.08 [-11.76, +15.79] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.23 | 76.77 | -1.53 [-2.77, -0.30] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.23 | 76.77 | -1.53 [-2.76, -0.29] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.67 | 66.47 | -2.80 [-4.80, -0.79] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 18.99 | 0.76 | +18.23 [+15.95, +20.51] |
| Derm7pt | BAcc | 395 | 395 | 26.93 | 1.65 | +25.28 [+21.99, +27.92] |
| Derm7pt | Macro F1 | 395 | 395 | 13.63 | 2.88 | +10.75 [+6.29, +14.35] |
| Derm7pt | Sensitivity | 395 | 395 | 34.65 | 1.98 | +32.67 [+23.76, +41.58] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.88 | 56.15 | -4.27 [-6.43, -2.18] |
| Derm7pt_findings | Specificity | 2765 | 395 | 88.09 | 88.82 | -0.73 [-1.87, +0.39] |
| SkinCon | Positive F1 | 31008 | 644 | 56.82 | 58.12 | -1.30 [-1.80, -0.79] |
| SkinCon | Specificity | 31008 | 644 | 91.99 | 92.71 | -0.72 [-0.86, -0.58] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.70 | 60.76 | -1.07 [-1.54, -0.59] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.03 | 91.67 | -0.64 [-0.78, -0.50] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.84 | 27.13 | -0.29 [-2.95, +2.56] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.47 | 96.47 | -1.00 [-1.32, -0.70] |
| IU-Xray | Positive F1 | 607 | 338 | 86.00 | 85.71 | +0.29 [-3.50, +4.21] |
| IU-Xray | Specificity | 607 | 338 | 98.92 | 99.10 | -0.18 [-0.88, +0.37] |
| MedThinkVQA | Acc | 720 | 720 | 35.28 | 18.89 | +16.39 [+13.47, +19.31] |
| DDI | Acc | 656 | 656 | 76.07 | 57.77 | +18.29 [+14.94, +21.65] |
| DDI | BAcc | 656 | 656 | 55.80 | 45.32 | +10.48 [+7.14, +13.80] |
| DDI | Sensitivity | 656 | 656 | 13.45 | 19.30 | -5.85 [-11.31, -0.61] |
| DDI-V-VI | Acc | 207 | 207 | 78.26 | 54.11 | +24.15 [+17.87, +30.92] |
| DDI-V-VI | BAcc | 207 | 207 | 57.49 | 43.22 | +14.27 [+7.92, +20.34] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 22.92 | -4.17 [-14.58, +5.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.70 | 54.73 | +0.97 [-0.67, +2.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.70 | 54.73 | +0.97 [-0.61, +2.50] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 16.47 | 29.93 | -13.47 [-15.84, -11.09] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.85 | 69.62 | -1.77 [-5.32, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 54.42 | 55.62 | -1.20 [-8.20, +5.72] |
| Derm7pt | Macro F1 | 395 | 395 | 46.66 | 54.40 | -7.75 [-13.62, -1.51] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 52.48 | +0.99 [-4.95, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.25 | 54.26 | -2.01 [-4.13, +0.10] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 91.19 | -0.19 [-1.20, +0.77] |
| SkinCon | Positive F1 | 31008 | 644 | 57.84 | 59.97 | -2.13 [-2.67, -1.60] |
| SkinCon | Specificity | 31008 | 644 | 92.81 | 93.55 | -0.74 [-0.90, -0.59] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.05 | 62.92 | -0.87 [-1.35, -0.40] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 92.70 | -0.29 [-0.44, -0.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.44 | 25.85 | -4.41 [-6.73, -2.01] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.27 | 96.64 | -2.37 [-2.84, -1.94] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.33 | +2.08 [+0.00, +5.76] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-1.94, +1.94] |
| DDI | Acc | 656 | 656 | 67.68 | 66.16 | +1.52 [-1.37, +4.42] |
| DDI | BAcc | 656 | 656 | 63.76 | 61.97 | +1.79 [-1.64, +5.27] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 53.22 | +2.34 [-3.70, +8.43] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 64.25 | +2.42 [-3.38, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 57.21 | 54.91 | +2.30 [-5.20, +9.94] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 37.50 | +2.08 [-11.76, +15.79] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.23 | 76.77 | -1.53 [-2.77, -0.30] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.23 | 76.77 | -1.53 [-2.76, -0.29] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.67 | 66.47 | -2.80 [-4.80, -0.79] |

### mg4_cfbind_obs_g015_v3 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.85 | 69.87 | -2.03 [-5.06, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 54.42 | 57.14 | -2.71 [-8.65, +3.07] |
| Derm7pt | Macro F1 | 395 | 395 | 46.66 | 56.02 | -9.36 [-14.90, -3.26] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 50.50 | +2.97 [-1.98, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.25 | 47.74 | +4.51 [+2.26, +6.97] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 94.63 | -3.63 [-4.69, -2.64] |
| SkinCon | Positive F1 | 31008 | 644 | 57.84 | 57.38 | +0.46 [-0.11, +1.02] |
| SkinCon | Specificity | 31008 | 644 | 92.81 | 92.91 | -0.11 [-0.27, +0.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.05 | 64.06 | -2.01 [-2.52, -1.50] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 93.37 | -0.97 [-1.11, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.44 | 15.56 | +5.88 [+3.97, +7.85] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.27 | 91.25 | +3.02 [+2.48, +3.57] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.17 | +0.14 [-1.25, +1.53] |
| DDI | Acc | 656 | 656 | 67.68 | 64.18 | +3.51 [+1.07, +5.95] |
| DDI | BAcc | 656 | 656 | 63.76 | 63.09 | +0.67 [-2.09, +3.38] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 60.82 | -5.26 [-10.05, -0.61] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 65.22 | +1.45 [-2.90, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 57.21 | 58.45 | -1.24 [-7.77, +5.31] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 45.83 | -6.25 [-18.75, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.23 | 78.07 | -2.83 [-3.83, -1.83] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.23 | 78.07 | -2.83 [-3.84, -1.85] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.67 | 70.60 | -6.93 [-8.54, -5.35] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 18.99 | 0.51 | +18.48 [+16.20, +20.76] |
| Derm7pt | BAcc | 395 | 395 | 26.93 | 0.40 | +26.53 [+24.75, +28.32] |
| Derm7pt | Macro F1 | 395 | 395 | 13.63 | 0.78 | +12.86 [+10.75, +14.94] |
| Derm7pt | Sensitivity | 395 | 395 | 34.65 | 1.98 | +32.67 [+23.76, +41.58] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.88 | 50.75 | +1.13 [-0.82, +3.17] |
| Derm7pt_findings | Specificity | 2765 | 395 | 88.09 | 93.13 | -5.03 [-6.28, -3.88] |
| SkinCon | Positive F1 | 31008 | 644 | 56.82 | 59.23 | -2.41 [-3.01, -1.82] |
| SkinCon | Specificity | 31008 | 644 | 91.99 | 93.36 | -1.37 [-1.52, -1.22] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.70 | 62.16 | -2.47 [-3.04, -1.89] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.03 | 92.49 | -1.46 [-1.62, -1.30] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.84 | 26.05 | +0.79 [-1.79, +3.61] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.47 | 96.48 | -1.02 [-1.35, -0.70] |
| IU-Xray | Positive F1 | 607 | 338 | 86.00 | 85.11 | +0.89 [-4.14, +6.42] |
| IU-Xray | Specificity | 607 | 338 | 98.92 | 99.46 | -0.54 [-1.23, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 35.28 | 17.50 | +17.78 [+14.86, +20.83] |
| DDI | Acc | 656 | 656 | 76.07 | 59.60 | +16.46 [+13.41, +19.66] |
| DDI | BAcc | 656 | 656 | 55.80 | 44.66 | +11.13 [+8.16, +14.18] |
| DDI | Sensitivity | 656 | 656 | 13.45 | 13.45 | +0.00 [-4.62, +4.65] |
| DDI-V-VI | Acc | 207 | 207 | 78.26 | 52.66 | +25.60 [+19.32, +31.88] |
| DDI-V-VI | BAcc | 207 | 207 | 57.49 | 39.37 | +18.12 [+11.96, +24.38] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 14.58 | +4.17 [-5.56, +14.55] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.70 | 52.23 | +3.47 [+1.93, +5.03] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.70 | 52.23 | +3.47 [+2.01, +4.94] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 16.47 | 25.13 | -8.67 [-10.86, -6.44] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.85 | 69.87 | -2.03 [-5.06, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 54.42 | 57.14 | -2.71 [-8.65, +3.07] |
| Derm7pt | Macro F1 | 395 | 395 | 46.66 | 55.87 | -9.22 [-14.77, -3.19] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 50.50 | +2.97 [-1.98, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.25 | 47.74 | +4.51 [+2.26, +6.97] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 94.63 | -3.63 [-4.69, -2.64] |
| SkinCon | Positive F1 | 31008 | 644 | 57.84 | 57.38 | +0.46 [-0.11, +1.02] |
| SkinCon | Specificity | 31008 | 644 | 92.81 | 92.91 | -0.11 [-0.27, +0.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.05 | 64.06 | -2.01 [-2.52, -1.50] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 93.37 | -0.97 [-1.11, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.44 | 15.56 | +5.88 [+3.97, +7.85] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.27 | 91.25 | +3.02 [+2.48, +3.57] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.17 | +0.14 [-1.25, +1.53] |
| DDI | Acc | 656 | 656 | 67.68 | 64.18 | +3.51 [+1.07, +5.95] |
| DDI | BAcc | 656 | 656 | 63.76 | 63.09 | +0.67 [-2.09, +3.38] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 60.82 | -5.26 [-10.05, -0.61] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 65.22 | +1.45 [-2.90, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 57.21 | 58.45 | -1.24 [-7.77, +5.31] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 45.83 | -6.25 [-18.75, +6.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.23 | 78.07 | -2.83 [-3.83, -1.83] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.23 | 78.07 | -2.83 [-3.84, -1.85] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.67 | 70.60 | -6.93 [-8.54, -5.35] |

### mg4_cfbind_obs_g015_v3 minus mg4_sonly_ont_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.85 | 70.63 | -2.78 [-6.08, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 54.42 | 58.05 | -3.62 [-10.09, +2.91] |
| Derm7pt | Macro F1 | 395 | 395 | 46.66 | 57.41 | -10.75 [-16.47, -4.59] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 54.46 | -0.99 [-7.92, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.25 | 53.53 | -1.27 [-3.46, +0.92] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 92.64 | -1.65 [-2.60, -0.75] |
| SkinCon | Positive F1 | 31008 | 644 | 57.84 | 49.82 | +8.02 [+7.32, +8.74] |
| SkinCon | Specificity | 31008 | 644 | 92.81 | 89.84 | +2.97 [+2.71, +3.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.05 | 63.30 | -1.24 [-1.80, -0.69] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 93.12 | -0.72 [-0.88, -0.57] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.44 | 8.72 | +12.72 [+9.44, +15.98] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.27 | 77.97 | +16.30 [+15.32, +17.30] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 67.68 | 64.18 | +3.51 [+1.22, +5.79] |
| DDI | BAcc | 656 | 656 | 63.76 | 61.20 | +2.56 [+0.02, +5.14] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 54.97 | +0.58 [-3.87, +5.03] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 64.25 | +2.42 [-1.93, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 57.21 | 54.19 | +3.03 [-3.06, +9.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [-7.32, +16.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.23 | 76.67 | -1.43 [-2.37, -0.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.23 | 76.67 | -1.43 [-2.36, -0.52] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.67 | 67.60 | -3.93 [-5.44, -2.49] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 18.99 | 1.77 | +17.22 [+14.94, +19.49] |
| Derm7pt | BAcc | 395 | 395 | 26.93 | 1.39 | +25.54 [+23.76, +27.33] |
| Derm7pt | Macro F1 | 395 | 395 | 13.63 | 2.52 | +11.11 [+8.97, +13.26] |
| Derm7pt | Sensitivity | 395 | 395 | 34.65 | 6.93 | +27.72 [+18.81, +36.63] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.88 | 54.41 | -2.53 [-4.72, -0.30] |
| Derm7pt_findings | Specificity | 2765 | 395 | 88.09 | 90.71 | -2.61 [-3.78, -1.51] |
| SkinCon | Positive F1 | 31008 | 644 | 56.82 | 59.36 | -2.54 [-3.14, -1.94] |
| SkinCon | Specificity | 31008 | 644 | 91.99 | 93.37 | -1.38 [-1.54, -1.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.70 | 62.38 | -2.68 [-3.24, -2.12] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.03 | 92.54 | -1.51 [-1.67, -1.35] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.84 | 25.71 | +1.14 [-1.50, +4.12] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.47 | 96.39 | -0.92 [-1.26, -0.60] |
| IU-Xray | Positive F1 | 607 | 338 | 86.00 | 85.42 | +0.58 [-3.45, +5.09] |
| IU-Xray | Specificity | 607 | 338 | 98.92 | 99.28 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 35.28 | 19.03 | +16.25 [+13.33, +19.17] |
| DDI | Acc | 656 | 656 | 76.07 | 68.29 | +7.77 [+5.18, +10.37] |
| DDI | BAcc | 656 | 656 | 55.80 | 51.30 | +4.50 [+1.41, +7.60] |
| DDI | Sensitivity | 656 | 656 | 13.45 | 15.79 | -2.34 [-7.74, +3.03] |
| DDI-V-VI | Acc | 207 | 207 | 78.26 | 66.67 | +11.59 [+6.76, +16.43] |
| DDI-V-VI | BAcc | 207 | 207 | 57.49 | 48.49 | +9.00 [+3.29, +15.00] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 14.58 | +4.17 [-5.66, +14.29] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.70 | 57.03 | -1.33 [-2.73, +0.00] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.70 | 57.03 | -1.33 [-2.68, -0.03] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 16.47 | 27.07 | -10.60 [-12.79, -8.47] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.85 | 70.63 | -2.78 [-6.08, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 54.42 | 58.05 | -3.62 [-10.09, +2.91] |
| Derm7pt | Macro F1 | 395 | 395 | 46.66 | 57.41 | -10.75 [-16.47, -4.59] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 54.46 | -0.99 [-7.92, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.25 | 53.53 | -1.27 [-3.46, +0.92] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 92.64 | -1.65 [-2.60, -0.75] |
| SkinCon | Positive F1 | 31008 | 644 | 57.84 | 49.82 | +8.02 [+7.32, +8.74] |
| SkinCon | Specificity | 31008 | 644 | 92.81 | 89.84 | +2.97 [+2.71, +3.23] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.05 | 63.30 | -1.24 [-1.80, -0.69] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 93.12 | -0.72 [-0.88, -0.57] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.44 | 8.72 | +12.72 [+9.44, +15.98] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.27 | 77.97 | +16.30 [+15.32, +17.30] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 83.87 | +1.55 [-1.92, +5.98] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.31 | +0.00 [-1.39, +1.39] |
| DDI | Acc | 656 | 656 | 67.68 | 64.18 | +3.51 [+1.22, +5.79] |
| DDI | BAcc | 656 | 656 | 63.76 | 61.20 | +2.56 [+0.02, +5.14] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 54.97 | +0.58 [-3.87, +5.03] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 64.25 | +2.42 [-1.93, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 57.21 | 54.19 | +3.03 [-3.06, +9.42] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [-7.32, +16.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.23 | 76.67 | -1.43 [-2.37, -0.53] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.23 | 76.67 | -1.43 [-2.36, -0.52] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.67 | 67.60 | -3.93 [-5.44, -2.49] |

### mg4_cfbind_obs_g015_v3 minus mg4_cfbind_g015_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.85 | 68.61 | -0.76 [-4.30, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 54.42 | 55.51 | -1.08 [-7.47, +5.04] |
| Derm7pt | Macro F1 | 395 | 395 | 46.66 | 54.15 | -7.49 [-13.62, -0.86] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 48.51 | +4.95 [-0.99, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.25 | 52.47 | -0.22 [-2.00, +1.62] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 91.92 | -0.92 [-1.76, -0.10] |
| SkinCon | Positive F1 | 31008 | 644 | 57.84 | 56.34 | +1.50 [+0.91, +2.09] |
| SkinCon | Specificity | 31008 | 644 | 92.81 | 92.30 | +0.50 [+0.33, +0.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.05 | 63.04 | -0.98 [-1.50, -0.46] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 92.79 | -0.39 [-0.53, -0.25] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.44 | 15.61 | +5.83 [+3.69, +7.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.27 | 90.54 | +3.74 [+3.20, +4.29] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.44 | -0.14 [-1.53, +1.25] |
| DDI | Acc | 656 | 656 | 67.68 | 68.75 | -1.07 [-2.90, +0.76] |
| DDI | BAcc | 656 | 656 | 63.76 | 63.34 | +0.41 [-1.64, +2.52] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 52.05 | +3.51 [+0.00, +7.18] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 68.12 | -1.45 [-4.35, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 57.21 | 56.70 | +0.51 [-2.44, +4.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [+0.00, +10.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.23 | 75.20 | +0.03 [-0.63, +0.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.23 | 75.20 | +0.03 [-0.62, +0.68] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.67 | 63.20 | +0.47 [-0.61, +1.52] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 18.99 | 55.44 | -36.46 [-38.73, -33.92] |
| Derm7pt | BAcc | 395 | 395 | 26.93 | 20.00 | +6.93 [+5.15, +8.91] |
| Derm7pt | Macro F1 | 395 | 395 | 13.63 | 14.29 | -0.66 [-2.76, +1.30] |
| Derm7pt | Sensitivity | 395 | 395 | 34.65 | 0.00 | +34.65 [+25.74, +44.55] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 51.88 | 41.92 | +9.96 [+6.51, +13.68] |
| Derm7pt_findings | Specificity | 2765 | 395 | 88.09 | 95.50 | -7.41 [-9.07, -5.83] |
| SkinCon | Positive F1 | 31008 | 644 | 56.82 | 62.93 | -6.10 [-7.14, -5.09] |
| SkinCon | Specificity | 31008 | 644 | 91.99 | 95.55 | -3.55 [-3.79, -3.32] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.70 | 65.62 | -5.93 [-6.96, -4.88] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.03 | 94.82 | -3.79 [-4.04, -3.54] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.84 | 26.51 | +0.34 [-4.04, +4.91] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.47 | 98.17 | -2.70 [-3.21, -2.23] |
| IU-Xray | Positive F1 | 607 | 338 | 86.00 | 83.87 | +2.13 [-3.22, +7.94] |
| IU-Xray | Specificity | 607 | 338 | 98.92 | 99.46 | -0.54 [-1.24, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 35.28 | 25.14 | +10.14 [+7.64, +12.64] |
| DDI | Acc | 656 | 656 | 76.07 | 71.04 | +5.03 [+2.74, +7.32] |
| DDI | BAcc | 656 | 656 | 55.80 | 54.67 | +1.13 [-1.61, +3.79] |
| DDI | Sensitivity | 656 | 656 | 13.45 | 20.47 | -7.02 [-11.89, -2.40] |
| DDI-V-VI | Acc | 207 | 207 | 78.26 | 69.08 | +9.18 [+4.83, +14.01] |
| DDI-V-VI | BAcc | 207 | 207 | 57.49 | 52.24 | +5.25 [+0.65, +9.78] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 20.83 | -2.08 [-9.43, +4.84] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.70 | 56.07 | -0.37 [-1.57, +0.83] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.70 | 56.07 | -0.37 [-1.54, +0.78] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 16.47 | 23.87 | -7.40 [-9.35, -5.51] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 67.85 | 68.61 | -0.76 [-4.30, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 54.42 | 55.51 | -1.08 [-7.47, +5.04] |
| Derm7pt | Macro F1 | 395 | 395 | 46.66 | 54.15 | -7.49 [-13.62, -0.86] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 48.51 | +4.95 [-0.99, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.25 | 52.47 | -0.22 [-2.00, +1.62] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 91.92 | -0.92 [-1.76, -0.10] |
| SkinCon | Positive F1 | 31008 | 644 | 57.84 | 56.34 | +1.50 [+0.91, +2.09] |
| SkinCon | Specificity | 31008 | 644 | 92.81 | 92.30 | +0.50 [+0.33, +0.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.05 | 63.04 | -0.98 [-1.50, -0.46] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 92.79 | -0.39 [-0.53, -0.25] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.44 | 15.61 | +5.83 [+3.69, +7.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 94.27 | 90.54 | +3.74 [+3.20, +4.29] |
| IU-Xray | Positive F1 | 607 | 338 | 85.42 | 85.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.31 | 44.44 | -0.14 [-1.53, +1.25] |
| DDI | Acc | 656 | 656 | 67.68 | 68.75 | -1.07 [-2.90, +0.76] |
| DDI | BAcc | 656 | 656 | 63.76 | 63.34 | +0.41 [-1.64, +2.52] |
| DDI | Sensitivity | 656 | 656 | 55.56 | 52.05 | +3.51 [+0.00, +7.18] |
| DDI-V-VI | Acc | 207 | 207 | 66.67 | 68.12 | -1.45 [-4.35, +1.45] |
| DDI-V-VI | BAcc | 207 | 207 | 57.21 | 56.70 | +0.51 [-2.44, +4.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 39.58 | 35.42 | +4.17 [+0.00, +10.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.23 | 75.20 | +0.03 [-0.63, +0.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.23 | 75.20 | +0.03 [-0.62, +0.68] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.67 | 63.20 | +0.47 [-0.61, +1.52] |

## mg4_cfbind_obs_g005_v3 step=3 elapsed=0.052h · 2026-12-22T13:14:11Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,589 tokens. Mean update time was 21.56 seconds. Highest policy allocation was 31.34 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 18d8cdc20e75f5b6a0ae7f70d05cc1e7fc6439f982b27efdb23d39a4726f7fd8. Snapshot 2ca3b322fdac72a7d39991fa34ac4aa479e0ad1fd5d069c664dd3128903f87a2 across 17 files. Audit 36dda8d966ba1eaa14b61732bf85ded0d50bc600d050808f41c8633b2689426c. Signed rank receipts 9edbb51d30f39e9ebcb1c6b35bf75dabe3d20fdc5d4e12b18aa332d9ad232a56.

The independent receipt calculation verified 1,291 directed observations, 2 duplicate penalties, 66 attenuated responses and 323 cited and placebo comparisons. Positive unscaled contrasts occurred on 92 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.356234, mean placebo minus cited log probability -0.013582, active fraction 0.957333, and mean squared placebo drift 0.132873. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 323 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_g005_v3 · 2026-12-22T13:14:59Z

A separate CPU check matched 256 queued training rollouts for mg4_cfbind_obs_g005_v3 to the next update's rank receipts across 1 saved training queues. All 102 eligible contrasts reproduced their exact masked-prefix digests. The check used 3,300 sampled observation tokens and verified the lengths of 169 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only.

Queue and receipt digest f34936c9074decd6b3cfa347cf58dc643a3f134fe1369dd02dc73738bd419e15. CPU guard 35340c5756627b5d2cecda323eef998f994a90e67afdbac6622d2dd09bca442b. Verification script 45387379e5e826f541dff85dc77b6a08af0462f3f966af7964b93018fe147847.

The two MedGemma observation runs share the seed, initial adapter, prompt stream and settings except for the run identifier and binding weight. Their first updates used matching prompt IDs. Among 256 first-update training responses, 1 correctness indicators, 2 pairing assignments and 11 score records differed. The initial observations precede the first weight update. Fixed seeds and identical prompts therefore do not guarantee identical sampled trajectories. The bitwise loss checks above apply within a run. Cross-run effects include sampling variation.

## mg4_cfbind_obs_g005_v3 step=91 elapsed=0.527h · 2026-12-22T13:42:44Z

Verified 91 optimizer updates and 23,296 sampled responses. Mean training accuracy was 74.59%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,423,945 tokens. Mean update time was 19.48 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 49a69ec101cd8eebccfd1c0c15cfe23bab10ba7c5e5cb3fad3bc9b357625b403. Adapter 015270c35d9bfb228a0a80ff7df12725190c8d96f97b1d3ff4c29ec9a0206126. Snapshot 690d34ca180517cb127961573d6907ed7bee6823601031d28d41a06858fb66bf across 17 files. Audit c06f763bd74d08c5599b401ee38fefc453d03a1f3aebf045bbf943ec1941d697. Signed rank receipts c99cfab7c711de4077933ee6019d9128cfaf0b27d825cb2b4c2ee22fe49ee22f.

The independent receipt calculation verified 39,609 directed observations, 12 duplicate penalties, 2,183 attenuated responses and 9,405 cited and placebo comparisons. Positive unscaled contrasts occurred on 877 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.370656, mean placebo minus cited log probability 0.007747, active fraction 0.940603, and mean squared placebo drift 1.432636. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 9,405 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g005_v3 step=178 elapsed=1.001h · 2026-12-22T14:11:16Z

Verified 178 optimizer updates and 45,568 sampled responses. Mean training accuracy was 75.52%, with 8 invalid traces and 0 at the token limit. The ranks generated 2,799,625 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 9b3e2efd7ee5d007b687323a6bf75e865bae2d2af7bd00b8c6a589d9485a3458. Adapter 1f2ec3af9dce85a2d840befae903dfa5410cfbb2e92da09316e33eff11b89e50. Snapshot a795f5c9cb0239b22a7b8d46468494e0b6aa908440f58d571fff06881d673e99 across 17 files. Audit bb18a76345d47d34db70c75e1947b2e05859b5fe6d4ee8fadf93f2ef57fc279b. Signed rank receipts bf4cb2b708fa0920fc747182f8101fbca0dc0032c4dc1ee5fa5a7d46d78c916d.

The independent receipt calculation verified 77,704 directed observations, 31 duplicate penalties, 3,508 attenuated responses and 18,786 cited and placebo comparisons. Positive unscaled contrasts occurred on 1,648 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.372396, mean placebo minus cited log probability 0.026274, active fraction 0.938898, and mean squared placebo drift 2.835782. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 18,786 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g005_v3 step=200 elapsed=1.122h · 2026-12-22T14:18:28Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 75.64%, with 8 invalid traces and 0 at the token limit. The ranks generated 3,146,761 tokens. Mean update time was 19.55 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 65ed56aa17455248cedc10c887ad9987f691decec5a643e5872980a27fc79ada. Snapshot ce84160d8eb96bb06d702819288cc3d6862b1c83745b2c20d3586ca5c5d02b1c across 17 files. Audit 1ed9b1bc142ea4165643539b8325ad522b60e3420a336675e268fdabdd15c138. Signed rank receipts 79640e5914d11d0c46a1c46c38bcaf2e43628ba093af594db3d9ef1653feaf48.

The independent receipt calculation verified 87,239 directed observations, 36 duplicate penalties, 3,824 attenuated responses and 21,207 cited and placebo comparisons. Positive unscaled contrasts occurred on 1,868 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.373359, mean placebo minus cited log probability 0.036521, active fraction 0.937195, and mean squared placebo drift 3.104862. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 21,207 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g005_v3 step=287 elapsed=1.599h · 2026-12-22T14:47:09Z

Verified 287 optimizer updates and 73,472 sampled responses. Mean training accuracy was 76.20%, with 8 invalid traces and 0 at the token limit. The ranks generated 4,541,155 tokens. Mean update time was 19.60 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 5a56acc4ae90423f8876827826821934567fe78edba7881408f72e1665bfd9dd. Adapter a245f253f665ae817a14689a0532de735c3697134e1c60ec53a8f2bed76acd4a. Snapshot 2ab28671265c80ee2dec7cf2d66b8fc3f7bdb6f1deae19908a6734d4f55e35f7 across 17 files. Audit 9d45146de155d6fd6eae07d7b0286d553b7345f1628757a240a4cb50caf01ceb. Signed rank receipts 353d0a43e9756580bac100cccfc6fccfaec9b31fb40cd346370d8348fd6dbc09.

The independent receipt calculation verified 125,955 directed observations, 49 duplicate penalties, 4,772 attenuated responses and 30,773 cited and placebo comparisons. Positive unscaled contrasts occurred on 2,598 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.375847, mean placebo minus cited log probability -0.013979, active fraction 0.937626, and mean squared placebo drift 7.274186. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 30,773 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g005_v3 step=375 elapsed=2.073h · 2026-12-22T15:15:34Z

Verified 375 optimizer updates and 96,000 sampled responses. Mean training accuracy was 76.54%, with 8 invalid traces and 0 at the token limit. The ranks generated 5,947,927 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 40cd0ee339da987a5073946c2948d33205843984b37985f57ad94b12f4773003. Adapter f11c4a48a772fdaea54be3f6915377dd9a1646f0ac71a1bb9542316dedffd89a. Snapshot 74659ef4805cc555930f8f4294f0ce8cfc154ab9ffca81f102258f7ee577b557 across 17 files. Audit c233d65fe0691f582de9b72aa8320457badd29f312472f9259737795968864e5. Signed rank receipts cd41dbf130af6722172fa242a719e7a0900134f5cb9349450958bf06900010a6.

The independent receipt calculation verified 164,715 directed observations, 69 duplicate penalties, 5,603 attenuated responses and 40,472 cited and placebo comparisons. Positive unscaled contrasts occurred on 3,445 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.381633, mean placebo minus cited log probability -0.021218, active fraction 0.934477, and mean squared placebo drift 7.637364. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 40,472 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g005_v3 step=400 elapsed=2.209h · 2026-12-22T15:23:42Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 76.67%, with 9 invalid traces and 0 at the token limit. The ranks generated 6,344,162 tokens. Mean update time was 19.53 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 6d6ab84a45e37d1e7d57ae0be58296bb81028e04284ff46458b253feb20a68da. Snapshot a65e6390e3ae8cc4a4570e53cfd8b9c391b59d856aebfdc1cf323323e6748936 across 17 files. Audit 69f714e41707cc6a4e1248b92fe48dd8bb7d8b893733a9b042d7679fb78d5f13. Signed rank receipts f4beff26f589a54f80c9384cce6d0d3bfeb81cd57c311728ce0361a91ce102f3.

The independent receipt calculation verified 175,544 directed observations, 73 duplicate penalties, 5,805 attenuated responses and 43,207 cited and placebo comparisons. Positive unscaled contrasts occurred on 3,656 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.382865, mean placebo minus cited log probability -0.023445, active fraction 0.934413, and mean squared placebo drift 7.443637. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 43,207 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g005_v3 step=487 elapsed=2.683h · 2026-12-22T15:52:11Z

Verified 487 optimizer updates and 124,672 sampled responses. Mean training accuracy was 76.90%, with 9 invalid traces and 0 at the token limit. The ranks generated 7,720,177 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order d5d0b654fabe9756744c09908dae1c81d7d06bec89718b42cb910c541ad56dc5. Adapter 020e67348fa09d3b008345c550b74c441789b898101b41d2c3c3f3ef9e81954d. Snapshot efc5cb1f4c8bb4a9bb5dba6470f894aeb1a0bd4a23391390988ecb74bb460f15 across 17 files. Audit 9a5e55d9c1202da3acef9c2ebf516cf98978b02efbd355d469170cd16fb9b6fb. Signed rank receipts cdf5b7af2c1b84f61cea308793edf31e833a74cbf8e89569e502b9be3a975b9b.

The independent receipt calculation verified 212,987 directed observations, 88 duplicate penalties, 6,337 attenuated responses and 52,840 cited and placebo comparisons. Positive unscaled contrasts occurred on 4,523 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.387208, mean placebo minus cited log probability -0.028320, active fraction 0.932081, and mean squared placebo drift 10.000929. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 52,840 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g005_v3 step=574 elapsed=3.156h · 2026-12-22T16:20:37Z

Verified 574 optimizer updates and 146,944 sampled responses. Mean training accuracy was 77.28%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,114,139 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 8571e87a4832445b9f8e194ae0ab8a6fd08f0a2141c4c2eb075173303c966132. Adapter 8b1494b5ae6650b3f2ca42a8ac1d0a0e9d558e93a7236ad541e8dec5690ee19e. Snapshot 464b871eb390744d6af3d615330723366ade70a255cf7f4b4cb0f10a9fa15447 across 17 files. Audit da13f6cebc1a8818e2b6f32bfcb1e95af9fd1a39aa6d53e967bbe32fd3cce574. Signed rank receipts 256f72b7320e22d551cce9ba23d39a163c990ae8e262e81f54454bdcefd54199.

The independent receipt calculation verified 250,795 directed observations, 109 duplicate penalties, 6,759 attenuated responses and 62,681 cited and placebo comparisons. Positive unscaled contrasts occurred on 5,307 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.390724, mean placebo minus cited log probability -0.053835, active fraction 0.932104, and mean squared placebo drift 9.548522. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 62,681 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## mg4_cfbind_obs_g005_v3 step=600 elapsed=3.298h · 2026-12-22T16:29:04Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.42%, with 9 invalid traces and 0 at the token limit. The ranks generated 9,528,912 tokens. Mean update time was 19.54 seconds. Highest policy allocation was 32.90 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6. Snapshot 9d7a885d2b7f4cb7dd575c856aab5bad673188ebb38d4e992e0b48695fb51fc4 across 13 files. Audit fa630a5d1c2770aeb7bc6aad0a4f057caf0158c1e0ebd5a6277ace56af22f342. Signed rank receipts 062a39e7baf69d0e6cbf55c82f01f720bb24009e6d88aa8e3b5c2bacf7d1af4d.

The independent receipt calculation verified 261,996 directed observations, 118 duplicate penalties, 6,886 attenuated responses and 65,658 cited and placebo comparisons. Positive unscaled contrasts occurred on 5,557 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.391405, mean placebo minus cited log probability -0.053101, active fraction 0.931408, and mean squared placebo drift 9.317402. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 65,658 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Start mg4_cfbind_obs_g005_v3 clinical evaluation · 2026-12-22T16:29:24Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_cfbind_obs_g005_v3. Adapter SHA-256 is e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6.

## Replay sampled prefixes against actual training receipts for mg4_cfbind_obs_g005_v3 · 2026-12-22T16:29:37Z

A separate CPU check matched 2,304 queued training rollouts for mg4_cfbind_obs_g005_v3 to the next update's rank receipts across 9 saved training queues. All 988 eligible contrasts reproduced their exact masked-prefix digests. The check used 31,142 sampled observation tokens and verified the lengths of 1,826 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only.

Queue and receipt digest dd00822b39ddcf18a9b184cb6a25386c18df3daa60d7fa62360e81a1a1893253. CPU guard ba08cf7b15f103f2d947adcadb28dff7a22c07acdc252a0fdb01441664540e2f. Verification script 45387379e5e826f541dff85dc77b6a08af0462f3f966af7964b93018fe147847.

## Verify first answers for mg4_cfbind_obs_g005_v3 · 2026-12-22T16:43:20Z

MedGemma-4B with CausalDDx-Obs-005-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 503 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 180 | 12.41 | 18.91 | 13.41 | 20.79 | — | — |
| Derm7pt | structured | 395 | 1 | 68.86 | 51.83 | 50.19 | 53.47 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 68.86 | 51.83 | 50.07 | 53.47 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 78.26 | — | 50.96 | — | 85.67 | 56.73 |
| Derm7pt checklist | structured | 2765 | 0 | 78.77 | — | 48.72 | — | 87.22 | 56.16 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 78.77 | — | 48.72 | — | 87.22 | 56.16 |
| SkinCon | raw | 31008 | 0 | 91.69 | — | 27.91 | — | 92.16 | 56.92 |
| SkinCon | structured | 31008 | 0 | 90.42 | — | 26.12 | — | 90.91 | 52.92 |
| SkinCon | structured-closed-retry | 31008 | 0 | 90.42 | — | 26.12 | — | 90.91 | 52.92 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 55.17 | — | 99.10 | 84.54 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.54 | — | 99.28 | 84.21 |
| MedThinkVQA | raw | 720 | 193 | 31.25 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.33 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.33 | — | — | — | — | — |
| DDI | raw | 656 | 26 | 73.32 | 52.81 | 51.23 | 9.94 | — | — |
| DDI V–VI | raw | 207 | 13 | 73.91 | 51.02 | 50.34 | 8.33 | — | — |
| DDI | structured | 656 | 0 | 67.53 | 64.60 | 62.37 | 58.48 | — | — |
| DDI V–VI | structured | 207 | 0 | 68.12 | 57.43 | 57.07 | 37.50 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 67.53 | 64.60 | 62.37 | 58.48 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 68.12 | 57.43 | 57.07 | 37.50 | — | — |
| Fitzpatrick17k | raw | 3000 | 104 | 54.77 | 54.77 | 47.28 | 15.40 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.37 | 76.37 | 76.16 | 67.13 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.37 | 76.37 | 76.16 | 67.13 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6. Prediction set 3e63b7c0c6f43b81965076fc07c5ac8dbf0ad69486617b8521816a1df25a0c37. Clinical replay 0fc6ed2d2d81c0020dbe1e6ed5901edaefad4e5538be6fc16bd342dfb35d730b.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | c7cfc61169c1ae4fbd2bf72e1f3b9defa0e839b8931d98920c2db97a64052412 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 42251271d2cae8e9eb2bf81d62a907f19b24e786a34fbd84ddb471704ef66fbb | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | c9cc60f36e291d3299a49a8937b3d372ba0693aea313d02923d66814a07d7127 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 59ea21424839536e02078ff10069c2d75aa11f67a18f097b3e377f00e256e4fa | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 5b92e635deeb1b19587a00745905ffdc5ad024fdd191cfd00dcaa990276ae1ea | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 49c80b07a6c48f89fecd2a65447529e84f639128946ea001535a97036c1f9daa | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 70131b01a31ca21d185a1e2bc342afc044d016c96f141f892e08aa86bce6631c | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_cfbind_obs_g045_v3 · 2026-12-22T16:43:44Z

The 70-hour guard registered q9_cfbind_obs_g045_v3 at 2026-12-22T16:43:42.370960+00:00 with registered training source ce13840b9536e687193fd34367405a42f9535389. The launch revision is ce13840b9536e687193fd34367405a42f9535389. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.045. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for mg4_cfbind_obs_g005_v3 · 2026-12-22T16:44:20Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 1aa9f5dddd58cfee946ebea074bd63c4bdd8cd234740e282d684d6980a20e23d.

### mg4_cfbind_obs_g005_v3 minus mg4_outcome_acl_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.86 | 69.62 | -0.76 [-3.54, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 51.83 | 55.62 | -3.79 [-9.58, +1.77] |
| Derm7pt | Macro F1 | 395 | 395 | 50.19 | 54.40 | -4.21 [-9.89, +1.01] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 52.48 | +0.99 [-4.95, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.16 | 54.26 | +1.90 [+0.02, +3.81] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.22 | 91.19 | -3.97 [-5.02, -3.00] |
| SkinCon | Positive F1 | 31008 | 644 | 52.92 | 59.97 | -7.06 [-7.77, -6.36] |
| SkinCon | Specificity | 31008 | 644 | 90.91 | 93.55 | -2.64 [-2.87, -2.41] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.08 | 62.92 | -0.84 [-1.32, -0.38] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 92.70 | -0.29 [-0.42, -0.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.82 | 25.85 | -14.03 [-17.56, -10.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.53 | 96.64 | -11.12 [-12.04, -10.22] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.03] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.31 | -0.97 [-2.92, +0.97] |
| DDI | Acc | 656 | 656 | 67.53 | 66.16 | +1.37 [-1.52, +4.42] |
| DDI | BAcc | 656 | 656 | 64.60 | 61.97 | +2.63 [-0.67, +6.00] |
| DDI | Sensitivity | 656 | 656 | 58.48 | 53.22 | +5.26 [-0.57, +10.98] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-1.45, +9.18] |
| DDI-V-VI | BAcc | 207 | 207 | 57.43 | 54.91 | +2.52 [-4.06, +9.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 37.50 | +0.00 [-11.90, +11.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.37 | 76.77 | -0.40 [-1.57, +0.77] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.37 | 76.77 | -0.40 [-1.57, +0.76] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 66.47 | +0.67 [-1.25, +2.57] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 12.41 | 0.76 | +11.65 [+9.37, +14.18] |
| Derm7pt | BAcc | 395 | 395 | 18.91 | 1.65 | +17.26 [+13.96, +20.55] |
| Derm7pt | Macro F1 | 395 | 395 | 13.41 | 2.88 | +10.53 [+8.10, +12.91] |
| Derm7pt | Sensitivity | 395 | 395 | 20.79 | 1.98 | +18.81 [+11.88, +26.73] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.73 | 56.15 | +0.58 [-1.00, +2.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 85.67 | 88.82 | -3.15 [-4.11, -2.23] |
| SkinCon | Positive F1 | 31008 | 644 | 56.92 | 58.12 | -1.20 [-1.72, -0.70] |
| SkinCon | Specificity | 31008 | 644 | 92.16 | 92.71 | -0.55 [-0.69, -0.42] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.77 | 60.76 | -1.00 [-1.47, -0.54] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.19 | 91.67 | -0.48 [-0.62, -0.34] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.74 | 27.13 | -0.39 [-3.29, +2.58] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.64 | 96.47 | -0.83 [-1.12, -0.54] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 85.71 | -1.18 [-4.09, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 31.25 | 18.89 | +12.36 [+9.86, +14.86] |
| DDI | Acc | 656 | 656 | 73.32 | 57.77 | +15.55 [+12.20, +19.05] |
| DDI | BAcc | 656 | 656 | 52.81 | 45.32 | +7.49 [+4.18, +10.77] |
| DDI | Sensitivity | 656 | 656 | 9.94 | 19.30 | -9.36 [-14.71, -4.24] |
| DDI-V-VI | Acc | 207 | 207 | 73.91 | 54.11 | +19.81 [+13.04, +26.57] |
| DDI-V-VI | BAcc | 207 | 207 | 51.02 | 43.22 | +7.80 [+1.24, +13.96] |
| DDI-V-VI | Sensitivity | 207 | 207 | 8.33 | 22.92 | -14.58 [-25.53, -5.36] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.77 | 54.73 | +0.03 [-1.50, +1.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.77 | 54.73 | +0.03 [-1.44, +1.52] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 15.40 | 29.93 | -14.53 [-16.72, -12.34] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.86 | 69.62 | -0.76 [-3.54, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 51.83 | 55.62 | -3.79 [-9.58, +1.77] |
| Derm7pt | Macro F1 | 395 | 395 | 50.07 | 54.40 | -4.33 [-10.04, +0.93] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 52.48 | +0.99 [-4.95, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.16 | 54.26 | +1.90 [+0.02, +3.81] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.22 | 91.19 | -3.97 [-5.02, -3.00] |
| SkinCon | Positive F1 | 31008 | 644 | 52.92 | 59.97 | -7.06 [-7.77, -6.36] |
| SkinCon | Specificity | 31008 | 644 | 90.91 | 93.55 | -2.64 [-2.87, -2.41] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.08 | 62.92 | -0.84 [-1.32, -0.38] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 92.70 | -0.29 [-0.42, -0.16] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.82 | 25.85 | -14.03 [-17.56, -10.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.53 | 96.64 | -11.12 [-12.04, -10.22] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.33 | +0.88 [+0.00, +3.03] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.31 | -0.97 [-2.92, +0.97] |
| DDI | Acc | 656 | 656 | 67.53 | 66.16 | +1.37 [-1.52, +4.42] |
| DDI | BAcc | 656 | 656 | 64.60 | 61.97 | +2.63 [-0.67, +6.00] |
| DDI | Sensitivity | 656 | 656 | 58.48 | 53.22 | +5.26 [-0.57, +10.98] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [-1.45, +9.18] |
| DDI-V-VI | BAcc | 207 | 207 | 57.43 | 54.91 | +2.52 [-4.06, +9.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 37.50 | +0.00 [-11.90, +11.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.37 | 76.77 | -0.40 [-1.57, +0.77] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.37 | 76.77 | -0.40 [-1.57, +0.76] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 66.47 | +0.67 [-1.25, +2.57] |

### mg4_cfbind_obs_g005_v3 minus mg4_sonly_v1

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.86 | 69.87 | -1.01 [-3.80, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 51.83 | 57.14 | -5.30 [-10.11, -0.62] |
| Derm7pt | Macro F1 | 395 | 395 | 50.19 | 56.02 | -5.82 [-11.16, -0.90] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 50.50 | +2.97 [-2.97, +8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.16 | 47.74 | +8.42 [+5.52, +11.50] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.22 | 94.63 | -7.41 [-8.87, -6.04] |
| SkinCon | Positive F1 | 31008 | 644 | 52.92 | 57.38 | -4.47 [-5.06, -3.91] |
| SkinCon | Specificity | 31008 | 644 | 90.91 | 92.91 | -2.00 [-2.18, -1.84] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.08 | 64.06 | -1.98 [-2.48, -1.48] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 93.37 | -0.97 [-1.11, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.82 | 15.56 | -3.75 [-5.22, -2.25] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.53 | 91.25 | -5.73 [-6.32, -5.15] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.61, +3.66] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.17 | -0.83 [-2.08, +0.28] |
| DDI | Acc | 656 | 656 | 67.53 | 64.18 | +3.35 [+1.37, +5.34] |
| DDI | BAcc | 656 | 656 | 64.60 | 63.09 | +1.51 [-0.70, +3.66] |
| DDI | Sensitivity | 656 | 656 | 58.48 | 60.82 | -2.34 [-6.14, +1.17] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 65.22 | +2.90 [-0.97, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 57.43 | 58.45 | -1.02 [-6.62, +4.22] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 45.83 | -8.33 [-18.75, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.37 | 78.07 | -1.70 [-2.47, -0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.37 | 78.07 | -1.70 [-2.47, -0.94] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 70.60 | -3.47 [-4.73, -2.25] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 12.41 | 0.51 | +11.90 [+9.37, +14.43] |
| Derm7pt | BAcc | 395 | 395 | 18.91 | 0.40 | +18.51 [+14.62, +22.71] |
| Derm7pt | Macro F1 | 395 | 395 | 13.41 | 0.78 | +12.64 [+8.81, +17.25] |
| Derm7pt | Sensitivity | 395 | 395 | 20.79 | 1.98 | +18.81 [+11.88, +26.73] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.73 | 50.75 | +5.98 [+3.31, +8.89] |
| Derm7pt_findings | Specificity | 2765 | 395 | 85.67 | 93.13 | -7.45 [-8.90, -6.11] |
| SkinCon | Positive F1 | 31008 | 644 | 56.92 | 59.23 | -2.32 [-2.86, -1.77] |
| SkinCon | Specificity | 31008 | 644 | 92.16 | 93.36 | -1.20 [-1.34, -1.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.77 | 62.16 | -2.40 [-2.92, -1.89] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.19 | 92.49 | -1.30 [-1.46, -1.15] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.74 | 26.05 | +0.70 [-1.87, +3.51] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.64 | 96.48 | -0.84 [-1.15, -0.55] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 85.11 | -0.57 [-4.12, +3.03] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 31.25 | 17.50 | +13.75 [+11.25, +16.39] |
| DDI | Acc | 656 | 656 | 73.32 | 59.60 | +13.72 [+10.67, +16.77] |
| DDI | BAcc | 656 | 656 | 52.81 | 44.66 | +8.14 [+5.33, +10.93] |
| DDI | Sensitivity | 656 | 656 | 9.94 | 13.45 | -3.51 [-7.91, +0.60] |
| DDI-V-VI | Acc | 207 | 207 | 73.91 | 52.66 | +21.26 [+14.98, +27.54] |
| DDI-V-VI | BAcc | 207 | 207 | 51.02 | 39.37 | +11.65 [+5.73, +17.24] |
| DDI-V-VI | Sensitivity | 207 | 207 | 8.33 | 14.58 | -6.25 [-15.91, +2.27] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.77 | 52.23 | +2.53 [+1.03, +4.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.77 | 52.23 | +2.53 [+1.10, +3.99] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 15.40 | 25.13 | -9.73 [-11.79, -7.69] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.86 | 69.87 | -1.01 [-3.80, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 51.83 | 57.14 | -5.30 [-10.11, -0.62] |
| Derm7pt | Macro F1 | 395 | 395 | 50.07 | 55.87 | -5.81 [-11.04, -0.97] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 50.50 | +2.97 [-2.97, +8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.16 | 47.74 | +8.42 [+5.52, +11.50] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.22 | 94.63 | -7.41 [-8.87, -6.04] |
| SkinCon | Positive F1 | 31008 | 644 | 52.92 | 57.38 | -4.47 [-5.06, -3.91] |
| SkinCon | Specificity | 31008 | 644 | 90.91 | 92.91 | -2.00 [-2.18, -1.84] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.08 | 64.06 | -1.98 [-2.48, -1.48] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 93.37 | -0.97 [-1.11, -0.84] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.82 | 15.56 | -3.75 [-5.22, -2.25] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.53 | 91.25 | -5.73 [-6.32, -5.15] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.61, +3.66] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.17 | -0.83 [-2.08, +0.28] |
| DDI | Acc | 656 | 656 | 67.53 | 64.18 | +3.35 [+1.37, +5.34] |
| DDI | BAcc | 656 | 656 | 64.60 | 63.09 | +1.51 [-0.70, +3.66] |
| DDI | Sensitivity | 656 | 656 | 58.48 | 60.82 | -2.34 [-6.14, +1.17] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 65.22 | +2.90 [-0.97, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 57.43 | 58.45 | -1.02 [-6.62, +4.22] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 45.83 | -8.33 [-18.75, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.37 | 78.07 | -1.70 [-2.47, -0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.37 | 78.07 | -1.70 [-2.47, -0.94] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 70.60 | -3.47 [-4.73, -2.25] |

### mg4_cfbind_obs_g005_v3 minus mg4_sonly_ont_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.86 | 70.63 | -1.77 [-4.56, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 51.83 | 58.05 | -6.22 [-11.70, -0.63] |
| Derm7pt | Macro F1 | 395 | 395 | 50.19 | 57.41 | -7.21 [-12.97, -1.68] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 54.46 | -0.99 [-5.94, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.16 | 53.53 | +2.63 [+0.65, +4.72] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.22 | 92.64 | -5.42 [-6.58, -4.34] |
| SkinCon | Positive F1 | 31008 | 644 | 52.92 | 49.82 | +3.10 [+2.58, +3.62] |
| SkinCon | Specificity | 31008 | 644 | 90.91 | 89.84 | +1.07 [+0.88, +1.26] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.08 | 63.30 | -1.22 [-1.73, -0.71] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 93.12 | -0.72 [-0.86, -0.58] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.82 | 8.72 | +3.10 [+1.86, +4.37] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.53 | 77.97 | +7.56 [+6.82, +8.27] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.61, +3.66] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.31 | -0.97 [-2.22, +0.14] |
| DDI | Acc | 656 | 656 | 67.53 | 64.18 | +3.35 [+1.52, +5.18] |
| DDI | BAcc | 656 | 656 | 64.60 | 61.20 | +3.40 [+1.32, +5.52] |
| DDI | Sensitivity | 656 | 656 | 58.48 | 54.97 | +3.51 [+0.00, +7.10] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [+0.97, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 57.43 | 54.19 | +3.24 [-1.50, +8.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-6.98, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.37 | 76.67 | -0.30 [-1.07, +0.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.37 | 76.67 | -0.30 [-1.07, +0.46] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 67.60 | -0.47 [-1.69, +0.73] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 12.41 | 1.77 | +10.63 [+8.35, +12.91] |
| Derm7pt | BAcc | 395 | 395 | 18.91 | 1.39 | +17.52 [+13.68, +21.72] |
| Derm7pt | Macro F1 | 395 | 395 | 13.41 | 2.52 | +10.89 [+7.26, +15.38] |
| Derm7pt | Sensitivity | 395 | 395 | 20.79 | 6.93 | +13.86 [+7.92, +20.79] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.73 | 54.41 | +2.32 [+0.37, +4.34] |
| Derm7pt_findings | Specificity | 2765 | 395 | 85.67 | 90.71 | -5.03 [-6.18, -3.96] |
| SkinCon | Positive F1 | 31008 | 644 | 56.92 | 59.36 | -2.44 [-2.98, -1.90] |
| SkinCon | Specificity | 31008 | 644 | 92.16 | 93.37 | -1.22 [-1.36, -1.08] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.77 | 62.38 | -2.61 [-3.12, -2.10] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.19 | 92.54 | -1.35 [-1.50, -1.19] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.74 | 25.71 | +1.04 [-1.23, +3.63] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.64 | 96.39 | -0.75 [-1.06, -0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 85.42 | -0.88 [-3.09, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 31.25 | 19.03 | +12.22 [+9.86, +14.72] |
| DDI | Acc | 656 | 656 | 73.32 | 68.29 | +5.03 [+2.59, +7.47] |
| DDI | BAcc | 656 | 656 | 52.81 | 51.30 | +1.51 [-1.43, +4.38] |
| DDI | Sensitivity | 656 | 656 | 9.94 | 15.79 | -5.85 [-11.04, -1.05] |
| DDI-V-VI | Acc | 207 | 207 | 73.91 | 66.67 | +7.25 [+2.42, +12.08] |
| DDI-V-VI | BAcc | 207 | 207 | 51.02 | 48.49 | +2.54 [-3.05, +7.69] |
| DDI-V-VI | Sensitivity | 207 | 207 | 8.33 | 14.58 | -6.25 [-15.91, +2.22] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.77 | 57.03 | -2.27 [-3.57, -0.97] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.77 | 57.03 | -2.27 [-3.53, -1.00] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 15.40 | 27.07 | -11.67 [-13.61, -9.67] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.86 | 70.63 | -1.77 [-4.56, +1.01] |
| Derm7pt | BAcc | 395 | 395 | 51.83 | 58.05 | -6.22 [-11.70, -0.63] |
| Derm7pt | Macro F1 | 395 | 395 | 50.07 | 57.41 | -7.34 [-13.09, -1.84] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 54.46 | -0.99 [-5.94, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.16 | 53.53 | +2.63 [+0.65, +4.72] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.22 | 92.64 | -5.42 [-6.58, -4.34] |
| SkinCon | Positive F1 | 31008 | 644 | 52.92 | 49.82 | +3.10 [+2.58, +3.62] |
| SkinCon | Specificity | 31008 | 644 | 90.91 | 89.84 | +1.07 [+0.88, +1.26] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.08 | 63.30 | -1.22 [-1.73, -0.71] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 93.12 | -0.72 [-0.86, -0.58] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.82 | 8.72 | +3.10 [+1.86, +4.37] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.53 | 77.97 | +7.56 [+6.82, +8.27] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 83.87 | +0.34 [-2.61, +3.66] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.31 | -0.97 [-2.22, +0.14] |
| DDI | Acc | 656 | 656 | 67.53 | 64.18 | +3.35 [+1.52, +5.18] |
| DDI | BAcc | 656 | 656 | 64.60 | 61.20 | +3.40 [+1.32, +5.52] |
| DDI | Sensitivity | 656 | 656 | 58.48 | 54.97 | +3.51 [+0.00, +7.10] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 64.25 | +3.86 [+0.97, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 57.43 | 54.19 | +3.24 [-1.50, +8.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-6.98, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.37 | 76.67 | -0.30 [-1.07, +0.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.37 | 76.67 | -0.30 [-1.07, +0.46] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 67.60 | -0.47 [-1.69, +0.73] |

### mg4_cfbind_obs_g005_v3 minus mg4_cfbind_g015_v2

Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+b2bb92668ef9e1d87e241261e9206d4c494630d6a555957a3e16bc9f49b9ef29.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.86 | 68.61 | +0.25 [-2.78, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 51.83 | 55.51 | -3.67 [-8.31, +0.94] |
| Derm7pt | Macro F1 | 395 | 395 | 50.19 | 54.15 | -3.95 [-9.07, +0.88] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 48.51 | +4.95 [+0.00, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.16 | 52.47 | +3.69 [+1.53, +6.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.22 | 91.92 | -4.70 [-5.80, -3.67] |
| SkinCon | Positive F1 | 31008 | 644 | 52.92 | 56.34 | -3.42 [-3.99, -2.86] |
| SkinCon | Specificity | 31008 | 644 | 90.91 | 92.30 | -1.39 [-1.57, -1.21] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.08 | 63.04 | -0.95 [-1.42, -0.48] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 92.79 | -0.39 [-0.52, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.82 | 15.61 | -3.79 [-5.38, -2.16] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.53 | 90.54 | -5.01 [-5.66, -4.38] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.42 | -1.21 [-4.22, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.44 | -1.11 [-2.50, +0.14] |
| DDI | Acc | 656 | 656 | 67.53 | 68.75 | -1.22 [-3.35, +0.91] |
| DDI | BAcc | 656 | 656 | 64.60 | 63.34 | +1.26 [-1.31, +3.90] |
| DDI | Sensitivity | 656 | 656 | 58.48 | 52.05 | +6.43 [+1.88, +11.11] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 68.12 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 57.43 | 56.70 | +0.73 [-4.26, +5.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-7.14, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.37 | 75.20 | +1.17 [+0.30, +2.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.37 | 75.20 | +1.17 [+0.31, +2.04] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 63.20 | +3.93 [+2.59, +5.31] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 12.41 | 55.44 | -43.04 [-45.57, -40.51] |
| Derm7pt | BAcc | 395 | 395 | 18.91 | 20.00 | -1.09 [-4.95, +3.01] |
| Derm7pt | Macro F1 | 395 | 395 | 13.41 | 14.29 | -0.88 [-4.82, +3.70] |
| Derm7pt | Sensitivity | 395 | 395 | 20.79 | 0.00 | +20.79 [+12.87, +28.71] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.73 | 41.92 | +14.82 [+10.76, +19.23] |
| Derm7pt_findings | Specificity | 2765 | 395 | 85.67 | 95.50 | -9.83 [-11.50, -8.23] |
| SkinCon | Positive F1 | 31008 | 644 | 56.92 | 62.93 | -6.01 [-6.98, -5.04] |
| SkinCon | Specificity | 31008 | 644 | 92.16 | 95.55 | -3.39 [-3.61, -3.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 59.77 | 65.62 | -5.86 [-6.86, -4.87] |
| SkinCon_seen | Specificity | 24548 | 644 | 91.19 | 94.82 | -3.63 [-3.87, -3.38] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.74 | 26.51 | +0.24 [-3.86, +4.71] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.64 | 98.17 | -2.53 [-3.02, -2.07] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 83.87 | +0.67 [-3.48, +5.05] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 31.25 | 25.14 | +6.11 [+3.89, +8.33] |
| DDI | Acc | 656 | 656 | 73.32 | 71.04 | +2.29 [-0.15, +4.73] |
| DDI | BAcc | 656 | 656 | 52.81 | 54.67 | -1.86 [-4.88, +1.04] |
| DDI | Sensitivity | 656 | 656 | 9.94 | 20.47 | -10.53 [-16.05, -5.23] |
| DDI-V-VI | Acc | 207 | 207 | 73.91 | 69.08 | +4.83 [+0.00, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 51.02 | 52.24 | -1.22 [-7.47, +4.83] |
| DDI-V-VI | Sensitivity | 207 | 207 | 8.33 | 20.83 | -12.50 [-23.91, -2.04] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 54.77 | 56.07 | -1.30 [-2.43, -0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 54.77 | 56.07 | -1.30 [-2.40, -0.19] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 15.40 | 23.87 | -8.47 [-10.23, -6.78] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.86 | 68.61 | +0.25 [-2.78, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 51.83 | 55.51 | -3.67 [-8.31, +0.94] |
| Derm7pt | Macro F1 | 395 | 395 | 50.07 | 54.15 | -4.08 [-9.17, +0.75] |
| Derm7pt | Sensitivity | 395 | 395 | 53.47 | 48.51 | +4.95 [+0.00, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.16 | 52.47 | +3.69 [+1.53, +6.00] |
| Derm7pt_findings | Specificity | 2765 | 395 | 87.22 | 91.92 | -4.70 [-5.80, -3.67] |
| SkinCon | Positive F1 | 31008 | 644 | 52.92 | 56.34 | -3.42 [-3.99, -2.86] |
| SkinCon | Specificity | 31008 | 644 | 90.91 | 92.30 | -1.39 [-1.57, -1.21] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.08 | 63.04 | -0.95 [-1.42, -0.48] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.40 | 92.79 | -0.39 [-0.52, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.82 | 15.61 | -3.79 [-5.38, -2.16] |
| SkinCon_unseen | Specificity | 6460 | 644 | 85.53 | 90.54 | -5.01 [-5.66, -4.38] |
| IU-Xray | Positive F1 | 607 | 338 | 84.21 | 85.42 | -1.21 [-4.22, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.33 | 44.44 | -1.11 [-2.50, +0.14] |
| DDI | Acc | 656 | 656 | 67.53 | 68.75 | -1.22 [-3.35, +0.91] |
| DDI | BAcc | 656 | 656 | 64.60 | 63.34 | +1.26 [-1.31, +3.90] |
| DDI | Sensitivity | 656 | 656 | 58.48 | 52.05 | +6.43 [+1.88, +11.11] |
| DDI-V-VI | Acc | 207 | 207 | 68.12 | 68.12 | +0.00 [-3.38, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 57.43 | 56.70 | +0.73 [-4.26, +5.80] |
| DDI-V-VI | Sensitivity | 207 | 207 | 37.50 | 35.42 | +2.08 [-7.14, +11.63] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.37 | 75.20 | +1.17 [+0.30, +2.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.37 | 75.20 | +1.17 [+0.31, +2.04] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.13 | 63.20 | +3.93 [+2.59, +5.31] |

## q9_cfbind_obs_g045_v3 step=3 elapsed=0.056h · 2026-12-22T16:47:48Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,460 tokens. Mean update time was 20.16 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 500eff54847e20df950fc23f9a334f621d3b5e1fd2ceaffd8c86cc7ccb1a316a. Snapshot aecb5260fd690e0081fe3d446b8bf0a73147f3e571436786c56846ce6b8ebce9 across 17 files. Audit 536d8b609edb1902667d3ae10eabcc7eafc5793634dafe46c3a18551047be58b. Signed rank receipts db555243d9d8554d1f5af0f89908ba84a0311add4661a583cb8f3119188bc9b3.

The independent receipt calculation verified 1,272 directed observations, 0 duplicate penalties, 41 attenuated responses and 324 cited and placebo comparisons. Positive unscaled contrasts occurred on 263 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.319105, mean placebo minus cited log probability 0.002253, active fraction 0.984133, and mean squared placebo drift 0.020126. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 324 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Replay sampled prefixes against actual training receipts for q9_cfbind_obs_g045_v3 · 2026-12-22T16:48:21Z

A separate CPU check matched 256 queued training rollouts for q9_cfbind_obs_g045_v3 to the next update's rank receipts across 1 saved training queues. All 116 eligible contrasts reproduced their exact masked-prefix digests. The check used 3,964 sampled observation tokens and verified the lengths of 193 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only.

Queue and receipt digest 95cc9cb7936fa479d70449bc6a7a86197c19def6946aef25dad47e6b7645b670. CPU guard 0c35b6034819bc1b1e78a926b39674daf398e151d3c8d585bea18c6863b57198. Verification script 45387379e5e826f541dff85dc77b6a08af0462f3f966af7964b93018fe147847.

## q9_cfbind_obs_g045_v3 step=104 elapsed=0.533h · 2026-12-22T17:16:24Z

Verified 104 optimizer updates and 26,624 sampled responses. Mean training accuracy was 78.64%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,579,664 tokens. Mean update time was 17.07 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 35ead47f15a4922f30c0d61e61dffd3683fd736dc6c631c0dbca696f9e9c981b. Adapter 86e91895be82066743afc151959311cf659223631399c547150d993de4d3d70a. Snapshot 09574fd77fcd6c49355873b24acc8a3279e7941dfb5b63ec194709dd658ee290 across 17 files. Audit 8de3c8cee9d75381981f37c205dcb442e4b3fceee30a76248d47445fe9859816. Signed rank receipts 2524b0758102c623734125320adbb6a19800908fec2335299f85a1950ab28bc5.

The independent receipt calculation verified 42,821 directed observations, 6 duplicate penalties, 1,400 attenuated responses and 11,399 cited and placebo comparisons. Positive unscaled contrasts occurred on 9,274 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.302789, mean placebo minus cited log probability 0.044012, active fraction 0.953649, and mean squared placebo drift 0.031656. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 11,399 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_obs_g045_v3 step=200 elapsed=0.976h · 2026-12-22T17:43:01Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 78.62%, with 0 invalid traces and 0 at the token limit. The ranks generated 3,040,590 tokens. Mean update time was 16.84 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter a76b67ac563dd887aa4b7baff4c1f0d1b47df735e914703bdd63295f1dcde397. Snapshot 0d5befd2649e9466f1b2a931544da2fed2b5c36e1d0e35afa68914453183dc4a across 17 files. Audit 592985d4e80b1f09ec5d2f9a388d1615323469474dd0699b9730e4b92c7d86bb. Signed rank receipts 672e1a78dba25d89d9dc7fb5261fae887356f8ddf5c2dc9c4a8a05a795f0323e.

The independent receipt calculation verified 82,421 directed observations, 9 duplicate penalties, 2,322 attenuated responses and 21,809 cited and placebo comparisons. Positive unscaled contrasts occurred on 18,547 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.250693, mean placebo minus cited log probability 0.185837, active fraction 0.788550, and mean squared placebo drift 0.061175. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 21,809 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_obs_g045_v3 step=302 elapsed=1.451h · 2026-12-22T18:11:31Z

Verified 302 optimizer updates and 77,312 sampled responses. Mean training accuracy was 78.65%, with 2 invalid traces and 0 at the token limit. The ranks generated 4,611,423 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 2da233bb450821f23f6ca40cc32a9ac64997ac46649d7269c585a7b4f9bf6eea. Adapter 8390576a0ec054063a886075e0a9483557c739356594091f13b0e132209767f3. Snapshot 0278b11df5be8869f075099be1a208c6352cc9f62db3f8ee90151127977b3745 across 17 files. Audit 47cd38e03704b7864f5e0f670684c104a28b9ffd65b5f38a70b71715a750dadd. Signed rank receipts 18fb4254b7c425bd8bbd0e494e1d3e71368cc676842c04bf74b2a2fe8de6d898.

The independent receipt calculation verified 125,124 directed observations, 13 duplicate penalties, 3,160 attenuated responses and 33,065 cited and placebo comparisons. Positive unscaled contrasts occurred on 28,896 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.208401, mean placebo minus cited log probability 0.313835, active fraction 0.603198, and mean squared placebo drift 0.268653. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 33,065 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_obs_g045_v3 step=400 elapsed=1.909h · 2026-12-22T18:39:02Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 79.19%, with 5 invalid traces and 0 at the token limit. The ranks generated 6,120,986 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 38e66fbc2d97fc90f5e035c05c1bf667c8f9dda5a7b44da0b6afdb0434bc8136. Snapshot f699e792da132246943b76f81323495c7f7d716a0cc522740f5c09d78427d2ca across 17 files. Audit b2f99af98add3109f6ef61107aabe221554a0b08a84da55d0848f870996d4958. Signed rank receipts 4f6708d938a2eed745aaf0946b21023702e770feae818d7bf4820c7205fcad2d.

The independent receipt calculation verified 166,190 directed observations, 20 duplicate penalties, 3,832 attenuated responses and 44,145 cited and placebo comparisons. Positive unscaled contrasts occurred on 38,963 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.188307, mean placebo minus cited log probability 0.467227, active fraction 0.507690, and mean squared placebo drift 0.610165. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 44,145 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_obs_g045_v3 step=501 elapsed=2.384h · 2026-12-22T19:07:31Z

Verified 501 optimizer updates and 128,256 sampled responses. Mean training accuracy was 79.68%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,667,645 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 42.62 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 0b1feddfcb70e90810ef575b730d97249339685fd4bf1036afd2148cf60fc347. Adapter 7d773ebaed2b11f73bbdeeba7d4e2c42874e3d8e3549a8d98e309156cb97ca59. Snapshot 95d92772e78786a9ff06f4a569ad40cbabdf989c896687c969140c631f4b90fd across 17 files. Audit ce8fe285a30174208803f0396a80c8a9c6402f208372d3024c5e7f7a3d0569d5. Signed rank receipts eb83f5911ec507bab89322b3cc50772313f9d8cfda9a18383333593482238c7e.

The independent receipt calculation verified 208,049 directed observations, 26 duplicate penalties, 4,467 attenuated responses and 55,838 cited and placebo comparisons. Positive unscaled contrasts occurred on 49,975 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.168456, mean placebo minus cited log probability 0.572420, active fraction 0.435444, and mean squared placebo drift 0.767931. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 55,838 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## q9_cfbind_obs_g045_v3 step=600 elapsed=2.845h · 2026-12-22T19:35:14Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 80.08%, with 6 invalid traces and 0 at the token limit. The ranks generated 9,182,203 tokens. Mean update time was 16.80 seconds. Highest policy allocation was 42.62 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 1002822a162817e1c33f66ec307fc3cb5ab057479d675933164dc68d54f21473. Snapshot 2be2496ffd70a750c171ca60ad688c863d548e94325cb7cf499b74623b29d8a4 across 13 files. Audit af972830fc33d6318d75cc71af7e9fbb7cf609c728f4431761a084e4ec590186. Signed rank receipts f341d065574d32975d34f8a16724f9c483d0f8c4bf9655922cb8c2aa3110506d.

The independent receipt calculation verified 248,776 directed observations, 31 duplicate penalties, 5,078 attenuated responses and 67,352 cited and placebo comparisons. Positive unscaled contrasts occurred on 60,751 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.155197, mean placebo minus cited log probability 0.688128, active fraction 0.386899, and mean squared placebo drift 1.095037. These are unweighted step means with zero for empty steps. The CPU replay exactly matched all five fields and the combined objective at every step. All 67,352 eligible pairs carried an observation prefix receipt. The clipped Smooth L1 term uses a detached intact anchor. The loss scores only gold answer tokens.

## Replay sampled prefixes against actual training receipts for q9_cfbind_obs_g045_v3 · 2026-12-22T19:35:36Z

A separate CPU check matched 1,536 queued training rollouts for q9_cfbind_obs_g045_v3 to the next update's rank receipts across 6 saved training queues. All 690 eligible contrasts reproduced their exact masked-prefix digests. The check used 22,565 sampled observation tokens and verified the lengths of 1,298 gold tokens. It found zero ddx, differential or answer tags inside these observation prefixes. Every intact score agreed with its recorded anchor. Unassigned cases had neither a pair nor a prefix receipt. This audits the stored queues only.

Queue and receipt digest 6954aa64bd11c72cc35696fc3c4888a2bf3dfe07c53fd063d60502b3e68e7a3d. CPU guard a0c2ae779a48dbe81722d34fc2f10d7dd482e8b755defefe5ad62c75e450b673. Verification script 45387379e5e826f541dff85dc77b6a08af0462f3f966af7964b93018fe147847.

## Start q9_cfbind_obs_g045_v3 clinical evaluation · 2026-12-22T19:35:42Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_cfbind_obs_g045_v3. Adapter SHA-256 is 1002822a162817e1c33f66ec307fc3cb5ab057479d675933164dc68d54f21473.

## Verify first answers for q9_cfbind_obs_g045_v3 · 2026-12-22T19:49:16Z

Qwen3.5-9B with CausalDDx-Obs-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,189 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 395 | 0.00 | 0.00 | 0.00 | 0.00 | — | — |
| Derm7pt | structured | 395 | 0 | 74.18 | 60.38 | 59.23 | 52.48 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 74.18 | 60.38 | 59.23 | 52.48 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.34 | — | 46.14 | — | 94.63 | 53.26 |
| Derm7pt checklist | structured | 2765 | 0 | 81.66 | — | 44.76 | — | 95.74 | 52.48 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.66 | — | 44.76 | — | 95.74 | 52.48 |
| SkinCon | raw | 31008 | 0 | 92.89 | — | 31.81 | — | 93.48 | 60.56 |
| SkinCon | structured | 31008 | 0 | 93.37 | — | 32.35 | — | 94.05 | 61.97 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.37 | — | 32.35 | — | 94.05 | 61.97 |
| IU-Xray | raw | 607 | 0 | 97.86 | — | 56.75 | — | 99.46 | 86.32 |
| IU-Xray | structured | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.86 | — | 57.26 | — | 99.64 | 86.02 |
| MedThinkVQA | raw | 720 | 674 | 2.92 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.06 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.06 | — | — | — | — | — |
| DDI | raw | 656 | 30 | 56.40 | 60.29 | 55.80 | 68.42 | — | — |
| DDI V–VI | raw | 207 | 21 | 49.76 | 48.39 | 47.74 | 45.83 | — | — |
| DDI | structured | 656 | 0 | 62.80 | 64.62 | 59.85 | 68.42 | — | — |
| DDI V–VI | structured | 207 | 0 | 59.42 | 56.13 | 53.29 | 50.00 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 62.80 | 64.62 | 59.85 | 68.42 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 59.42 | 56.13 | 53.29 | 50.00 | — | — |
| Fitzpatrick17k | raw | 3000 | 90 | 75.47 | 75.47 | 76.41 | 66.80 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.97 | 76.97 | 76.77 | 67.73 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.97 | 76.97 | 76.77 | 67.73 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 1002822a162817e1c33f66ec307fc3cb5ab057479d675933164dc68d54f21473. Prediction set 30c218fb3940506d2eb63293882d33cd1237e08946cb1efe4623ada10f79d928. Clinical replay a525140d973d650209777a6caa0d1454061e363c1e807ef5a8a23a52798e5f7a.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 2e9d846ba7744d22ceeeedeb2d125ed56069e9cbf6be8e5fb421a98b5d078676 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | cea0b2dc80b3133c1248cb2627f452d1673cb679ab3078da197c2581fafa88b4 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 8d1d5863f18875df559655625a965f23e8c17eba6176c623ce953dea62f94d2c | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 764f6f6445c3744e5b69c9395f194268ca4e1b8fb4230db9513b86fa48bfa12b | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 9ef6a40d7d7e915aee1b11369a4ca1278eb886393f336ba754928744b0c5f0b3 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | ba3900ff376b90a06acc188e61a6722d36b28dde036e73d661b0d315ea8b8c9a | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 0d6a5adc66f0d1f36646395b788ee1717f8074dff2b222b82ce63604771563b3 | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Pair clinical outcomes for q9_cfbind_obs_g045_v3 · 2026-12-22T19:50:13Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 e64e3a17469d9d18fc258884d2b6cef17ad36e12e54f1ad832b0291e519edb07.

### q9_cfbind_obs_g045_v3 minus q9_outcome_acl_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1002822a162817e1c33f66ec307fc3cb5ab057479d675933164dc68d54f21473. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.18 | 74.94 | -0.76 [-3.54, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 60.38 | 57.20 | +3.18 [-2.58, +9.15] |
| Derm7pt | Macro F1 | 395 | 395 | 59.23 | 55.76 | +3.47 [-1.82, +9.15] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 60.40 | -7.92 [-14.85, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.48 | 61.98 | -9.49 [-12.92, -6.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 89.21 | +6.53 [+5.35, +7.77] |
| SkinCon | Positive F1 | 31008 | 644 | 61.97 | 62.85 | -0.88 [-1.40, -0.35] |
| SkinCon | Specificity | 31008 | 644 | 94.05 | 94.42 | -0.37 [-0.48, -0.25] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.65 | 65.59 | -0.94 [-1.48, -0.41] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 93.58 | -0.37 [-0.51, -0.24] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.07 | 28.28 | +1.79 [-0.81, +4.57] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 97.44 | -0.35 [-0.53, -0.18] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.33 | -0.28 [-1.53, +0.97] |
| DDI | Acc | 656 | 656 | 62.80 | 61.74 | +1.07 [-1.37, +3.66] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.85 | -0.22 [-3.18, +2.75] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 71.35 | -2.92 [-8.14, +2.31] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 59.42 | +0.00 [-4.83, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 56.13 | 59.04 | -2.91 [-9.36, +3.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 77.67 | -0.70 [-1.77, +0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 77.67 | -0.70 [-1.75, +0.34] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 70.20 | -2.47 [-4.13, -0.81] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.00 | 21.27 | -21.27 [-25.06, -17.72] |
| Derm7pt | BAcc | 395 | 395 | 0.00 | 9.56 | -9.56 [-11.84, -7.52] |
| Derm7pt | Macro F1 | 395 | 395 | 0.00 | 14.98 | -14.98 [-18.43, -11.73] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 9.90 | -9.90 [-15.84, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.26 | 61.95 | -8.69 [-12.03, -5.64] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.63 | 88.00 | +6.63 [+5.43, +7.90] |
| SkinCon | Positive F1 | 31008 | 644 | 60.56 | 62.00 | -1.44 [-1.98, -0.89] |
| SkinCon | Specificity | 31008 | 644 | 93.48 | 94.04 | -0.56 [-0.68, -0.43] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.43 | 64.91 | -1.48 [-2.04, -0.93] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.70 | 93.25 | -0.55 [-0.69, -0.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.54 | 28.04 | +1.50 [-0.82, +4.11] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.33 | 96.90 | -0.57 [-0.78, -0.38] |
| IU-Xray | Positive F1 | 607 | 338 | 86.32 | 87.23 | -0.92 [-3.16, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.92 | 5.28 | -2.36 [-3.47, -1.39] |
| DDI | Acc | 656 | 656 | 56.40 | 58.54 | -2.13 [-4.42, +0.15] |
| DDI | BAcc | 656 | 656 | 60.29 | 62.49 | -2.20 [-4.48, +0.05] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 70.76 | -2.34 [-6.02, +1.14] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 54.59 | -4.83 [-9.66, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 48.39 | 54.44 | -6.05 [-11.80, -0.59] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 54.17 | -8.33 [-18.75, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 75.63 | -0.17 [-1.17, +0.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 75.63 | -0.17 [-1.16, +0.80] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 67.20 | -0.40 [-2.00, +1.20] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.18 | 74.94 | -0.76 [-3.54, +1.77] |
| Derm7pt | BAcc | 395 | 395 | 60.38 | 57.20 | +3.18 [-2.58, +9.15] |
| Derm7pt | Macro F1 | 395 | 395 | 59.23 | 55.59 | +3.63 [-1.67, +9.27] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 60.40 | -7.92 [-14.85, -1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.48 | 61.98 | -9.49 [-12.92, -6.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 89.21 | +6.53 [+5.35, +7.77] |
| SkinCon | Positive F1 | 31008 | 644 | 61.97 | 62.85 | -0.88 [-1.40, -0.35] |
| SkinCon | Specificity | 31008 | 644 | 94.05 | 94.42 | -0.37 [-0.48, -0.25] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.65 | 65.59 | -0.94 [-1.48, -0.41] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 93.58 | -0.37 [-0.51, -0.24] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.07 | 28.28 | +1.79 [-0.81, +4.57] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 97.44 | -0.35 [-0.53, -0.18] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.33 | -0.28 [-1.53, +0.97] |
| DDI | Acc | 656 | 656 | 62.80 | 61.74 | +1.07 [-1.37, +3.66] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.85 | -0.22 [-3.18, +2.75] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 71.35 | -2.92 [-8.14, +2.31] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 59.42 | +0.00 [-4.83, +4.83] |
| DDI-V-VI | BAcc | 207 | 207 | 56.13 | 59.04 | -2.91 [-9.36, +3.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-20.00, +2.44] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 77.67 | -0.70 [-1.77, +0.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 77.67 | -0.70 [-1.75, +0.34] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 70.20 | -2.47 [-4.13, -0.81] |

### q9_cfbind_obs_g045_v3 minus q9_sonly_v1

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1002822a162817e1c33f66ec307fc3cb5ab057479d675933164dc68d54f21473. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.18 | 76.71 | -2.53 [-5.32, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 60.38 | 60.13 | +0.25 [-5.94, +6.60] |
| Derm7pt | Macro F1 | 395 | 395 | 59.23 | 60.70 | -1.47 [-7.50, +4.71] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 64.36 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.48 | 58.99 | -6.51 [-9.36, -3.86] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 93.80 | +1.94 [+1.20, +2.76] |
| SkinCon | Positive F1 | 31008 | 644 | 61.97 | 64.00 | -2.03 [-2.69, -1.38] |
| SkinCon | Specificity | 31008 | 644 | 94.05 | 95.13 | -1.08 [-1.21, -0.95] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.65 | 66.71 | -2.06 [-2.70, -1.42] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 94.35 | -1.14 [-1.29, -0.99] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.07 | 27.59 | +2.49 [-1.03, +6.26] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 97.98 | -0.89 [-1.14, -0.65] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.47 | -0.42 [-1.53, +0.56] |
| DDI | Acc | 656 | 656 | 62.80 | 60.52 | +2.29 [+0.00, +4.57] |
| DDI | BAcc | 656 | 656 | 64.62 | 63.64 | +0.98 [-1.50, +3.40] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 70.18 | -1.75 [-5.88, +2.31] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 57.00 | +2.42 [-1.93, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.13 | 57.47 | -1.34 [-6.72, +4.02] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-18.42, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 78.60 | -1.63 [-2.53, -0.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 78.60 | -1.63 [-2.53, -0.72] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 71.93 | -4.20 [-5.67, -2.76] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.00 | 32.66 | -32.66 [-36.96, -28.35] |
| Derm7pt | BAcc | 395 | 395 | 0.00 | 15.66 | -15.66 [-18.57, -13.01] |
| Derm7pt | Macro F1 | 395 | 395 | 0.00 | 22.37 | -22.37 [-26.14, -18.42] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 20.79 | -20.79 [-28.71, -12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.26 | 59.23 | -5.97 [-8.76, -3.40] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.63 | 92.88 | +1.74 [+0.99, +2.56] |
| SkinCon | Positive F1 | 31008 | 644 | 60.56 | 63.46 | -2.90 [-3.53, -2.26] |
| SkinCon | Specificity | 31008 | 644 | 93.48 | 94.79 | -1.30 [-1.45, -1.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.43 | 66.30 | -2.87 [-3.49, -2.26] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.70 | 94.06 | -1.36 [-1.53, -1.20] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.54 | 29.01 | +0.53 [-2.43, +3.79] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.33 | 97.41 | -1.08 [-1.35, -0.83] |
| IU-Xray | Positive F1 | 607 | 338 | 86.32 | 87.23 | -0.92 [-5.06, +2.98] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.92 | 3.33 | -0.42 [-1.11, +0.28] |
| DDI | Acc | 656 | 656 | 56.40 | 53.51 | +2.90 [+0.46, +5.34] |
| DDI | BAcc | 656 | 656 | 60.29 | 57.58 | +2.72 [+0.11, +5.35] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 66.08 | +2.34 [-1.87, +6.67] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 46.86 | +2.90 [-1.93, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 48.39 | 48.68 | -0.29 [-6.37, +5.74] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 52.08 | -6.25 [-17.39, +4.35] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 74.37 | +1.10 [+0.13, +2.07] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 74.37 | +1.10 [+0.13, +2.07] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 66.80 | +0.00 [-1.59, +1.53] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.18 | 76.71 | -2.53 [-5.32, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 60.38 | 60.13 | +0.25 [-5.94, +6.60] |
| Derm7pt | Macro F1 | 395 | 395 | 59.23 | 60.70 | -1.47 [-7.50, +4.71] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 64.36 | -11.88 [-18.81, -5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.48 | 58.99 | -6.51 [-9.36, -3.86] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 93.80 | +1.94 [+1.20, +2.76] |
| SkinCon | Positive F1 | 31008 | 644 | 61.97 | 64.00 | -2.03 [-2.69, -1.38] |
| SkinCon | Specificity | 31008 | 644 | 94.05 | 95.13 | -1.08 [-1.21, -0.95] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.65 | 66.71 | -2.06 [-2.70, -1.42] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 94.35 | -1.14 [-1.29, -0.99] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.07 | 27.59 | +2.49 [-1.03, +6.26] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 97.98 | -0.89 [-1.14, -0.65] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.47 | -0.42 [-1.53, +0.56] |
| DDI | Acc | 656 | 656 | 62.80 | 60.52 | +2.29 [+0.00, +4.57] |
| DDI | BAcc | 656 | 656 | 64.62 | 63.64 | +0.98 [-1.50, +3.40] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 70.18 | -1.75 [-5.88, +2.31] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 57.00 | +2.42 [-1.93, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 56.13 | 57.47 | -1.34 [-6.72, +4.02] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 58.33 | -8.33 [-18.42, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 78.60 | -1.63 [-2.53, -0.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 78.60 | -1.63 [-2.53, -0.72] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 71.93 | -4.20 [-5.67, -2.76] |

### q9_cfbind_obs_g045_v3 minus q9_sonly_ont_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1002822a162817e1c33f66ec307fc3cb5ab057479d675933164dc68d54f21473. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.18 | 75.95 | -1.77 [-5.06, +1.52] |
| Derm7pt | BAcc | 395 | 395 | 60.38 | 61.58 | -1.20 [-7.12, +4.91] |
| Derm7pt | Macro F1 | 395 | 395 | 59.23 | 58.61 | +0.62 [-4.70, +6.38] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 67.33 | -14.85 [-21.78, -7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.48 | 58.00 | -5.52 [-8.33, -2.91] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 93.90 | +1.84 [+1.10, +2.64] |
| SkinCon | Positive F1 | 31008 | 644 | 61.97 | 64.52 | -2.55 [-3.24, -1.86] |
| SkinCon | Specificity | 31008 | 644 | 94.05 | 95.30 | -1.24 [-1.38, -1.11] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.65 | 67.13 | -2.48 [-3.15, -1.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 94.50 | -1.29 [-1.45, -1.14] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.07 | 28.57 | +1.50 [-2.16, +5.42] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 98.17 | -1.08 [-1.35, -0.83] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.19 | -0.14 [-1.11, +0.83] |
| DDI | Acc | 656 | 656 | 62.80 | 58.99 | +3.81 [+1.37, +6.25] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.13 | +0.49 [-2.25, +3.17] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 74.85 | -6.43 [-11.18, -1.90] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 57.97 | +1.45 [-3.38, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 56.13 | 61.01 | -4.87 [-11.51, +1.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 66.67 | -16.67 [-29.27, -4.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 78.87 | -1.90 [-2.87, -0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 78.87 | -1.90 [-2.85, -0.95] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 74.53 | -6.80 [-8.36, -5.25] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.00 | 29.11 | -29.11 [-33.42, -24.81] |
| Derm7pt | BAcc | 395 | 395 | 0.00 | 15.02 | -15.02 [-17.93, -12.33] |
| Derm7pt | Macro F1 | 395 | 395 | 0.00 | 22.31 | -22.31 [-26.16, -18.35] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 26.73 | -26.73 [-35.64, -17.82] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.26 | 57.67 | -4.41 [-7.04, -1.99] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.63 | 92.98 | +1.65 [+0.87, +2.49] |
| SkinCon | Positive F1 | 31008 | 644 | 60.56 | 64.15 | -3.59 [-4.30, -2.90] |
| SkinCon | Specificity | 31008 | 644 | 93.48 | 94.99 | -1.51 [-1.67, -1.35] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.43 | 66.81 | -3.37 [-4.06, -2.70] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.70 | 94.23 | -1.53 [-1.72, -1.35] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.54 | 30.27 | -0.73 [-4.04, +2.78] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.33 | 97.76 | -1.43 [-1.74, -1.14] |
| IU-Xray | Positive F1 | 607 | 338 | 86.32 | 86.02 | +0.29 [-2.63, +3.67] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 2.92 | 3.47 | -0.56 [-1.39, +0.14] |
| DDI | Acc | 656 | 656 | 56.40 | 52.90 | +3.51 [+1.22, +5.79] |
| DDI | BAcc | 656 | 656 | 60.29 | 58.30 | +1.99 [-0.68, +4.68] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 69.59 | -1.17 [-5.66, +3.39] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 46.86 | +2.90 [-1.93, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 48.39 | 49.41 | -1.02 [-8.01, +5.74] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 54.17 | -8.33 [-21.62, +4.35] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 74.07 | +1.40 [+0.37, +2.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 74.07 | +1.40 [+0.38, +2.41] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 68.13 | -1.33 [-2.98, +0.27] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.18 | 75.95 | -1.77 [-5.06, +1.52] |
| Derm7pt | BAcc | 395 | 395 | 60.38 | 61.58 | -1.20 [-7.12, +4.91] |
| Derm7pt | Macro F1 | 395 | 395 | 59.23 | 58.61 | +0.62 [-4.70, +6.38] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 67.33 | -14.85 [-21.78, -7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.48 | 58.00 | -5.52 [-8.33, -2.91] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 93.90 | +1.84 [+1.10, +2.64] |
| SkinCon | Positive F1 | 31008 | 644 | 61.97 | 64.52 | -2.55 [-3.24, -1.86] |
| SkinCon | Specificity | 31008 | 644 | 94.05 | 95.30 | -1.24 [-1.38, -1.11] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.65 | 67.13 | -2.48 [-3.15, -1.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 94.50 | -1.29 [-1.45, -1.14] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.07 | 28.57 | +1.50 [-2.16, +5.42] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 98.17 | -1.08 [-1.35, -0.83] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 86.02 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 43.19 | -0.14 [-1.11, +0.83] |
| DDI | Acc | 656 | 656 | 62.80 | 58.99 | +3.81 [+1.37, +6.25] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.13 | +0.49 [-2.25, +3.17] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 74.85 | -6.43 [-11.18, -1.90] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 57.97 | +1.45 [-3.38, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 56.13 | 61.01 | -4.87 [-11.51, +1.54] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 66.67 | -16.67 [-29.27, -4.76] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 78.87 | -1.90 [-2.87, -0.93] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 78.87 | -1.90 [-2.85, -0.95] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 74.53 | -6.80 [-8.36, -5.25] |

### q9_cfbind_obs_g045_v3 minus q9_cfbind_g045_v2

Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+1002822a162817e1c33f66ec307fc3cb5ab057479d675933164dc68d54f21473. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.18 | 72.15 | +2.03 [-1.52, +5.57] |
| Derm7pt | BAcc | 395 | 395 | 60.38 | 63.00 | -2.62 [-10.08, +4.82] |
| Derm7pt | Macro F1 | 395 | 395 | 59.23 | 57.67 | +1.55 [-5.00, +8.05] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 63.37 | -10.89 [-18.81, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.48 | 59.85 | -7.37 [-10.19, -4.72] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 92.35 | +3.39 [+2.62, +4.23] |
| SkinCon | Positive F1 | 31008 | 644 | 61.97 | 62.08 | -0.11 [-0.64, +0.43] |
| SkinCon | Specificity | 31008 | 644 | 94.05 | 94.11 | -0.06 [-0.17, +0.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.65 | 64.98 | -0.34 [-0.90, +0.21] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 93.35 | -0.14 [-0.27, -0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.07 | 28.97 | +1.11 [-0.63, +2.80] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 96.83 | +0.25 [+0.10, +0.43] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 88.42 | -2.40 [-6.54, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.31 | -1.25 [-2.36, -0.28] |
| DDI | Acc | 656 | 656 | 62.80 | 62.65 | +0.15 [-1.37, +1.68] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.90 | -0.28 [-2.31, +1.67] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 69.59 | -1.17 [-4.86, +2.35] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 61.35 | -1.93 [-4.83, +0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 56.13 | 58.84 | -2.71 [-7.18, +1.40] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-12.77, +3.78] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 77.90 | -0.93 [-1.67, -0.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 77.90 | -0.93 [-1.68, -0.20] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 70.53 | -2.80 [-3.99, -1.65] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 0.00 | 48.35 | -48.35 [-52.91, -43.80] |
| Derm7pt | BAcc | 395 | 395 | 0.00 | 32.34 | -32.34 [-36.65, -28.17] |
| Derm7pt | Macro F1 | 395 | 395 | 0.00 | 32.26 | -32.26 [-37.04, -28.03] |
| Derm7pt | Sensitivity | 395 | 395 | 0.00 | 30.69 | -30.69 [-39.60, -21.78] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 53.26 | 61.38 | -8.11 [-11.33, -5.20] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.63 | 89.45 | +5.18 [+4.14, +6.36] |
| SkinCon | Positive F1 | 31008 | 644 | 60.56 | 60.22 | +0.33 [-0.18, +0.84] |
| SkinCon | Specificity | 31008 | 644 | 93.48 | 93.15 | +0.33 [+0.21, +0.45] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.43 | 63.29 | +0.15 [-0.39, +0.67] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.70 | 92.45 | +0.24 [+0.10, +0.39] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.54 | 29.83 | -0.29 [-2.71, +1.91] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.33 | 95.67 | +0.65 [+0.44, +0.89] |
| IU-Xray | Positive F1 | 607 | 338 | 86.32 | 87.76 | -1.44 [-5.48, +2.10] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 2.92 | 7.36 | -4.44 [-5.97, -2.92] |
| DDI | Acc | 656 | 656 | 56.40 | 50.91 | +5.49 [+3.20, +7.77] |
| DDI | BAcc | 656 | 656 | 60.29 | 56.39 | +3.90 [+1.53, +6.23] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 67.84 | +0.58 [-3.12, +4.42] |
| DDI-V-VI | Acc | 207 | 207 | 49.76 | 39.13 | +10.63 [+5.80, +15.94] |
| DDI-V-VI | BAcc | 207 | 207 | 48.39 | 41.47 | +6.92 [+1.16, +12.91] |
| DDI-V-VI | Sensitivity | 207 | 207 | 45.83 | 45.83 | +0.00 [-10.20, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.47 | 68.43 | +7.03 [+5.87, +8.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.47 | 68.43 | +7.03 [+5.87, +8.24] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 60.40 | +6.40 [+4.67, +8.17] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 74.18 | 72.15 | +2.03 [-1.52, +5.57] |
| Derm7pt | BAcc | 395 | 395 | 60.38 | 63.00 | -2.62 [-10.08, +4.82] |
| Derm7pt | Macro F1 | 395 | 395 | 59.23 | 57.67 | +1.55 [-5.00, +8.05] |
| Derm7pt | Sensitivity | 395 | 395 | 52.48 | 63.37 | -10.89 [-18.81, -2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.48 | 59.85 | -7.37 [-10.19, -4.72] |
| Derm7pt_findings | Specificity | 2765 | 395 | 95.74 | 92.35 | +3.39 [+2.62, +4.23] |
| SkinCon | Positive F1 | 31008 | 644 | 61.97 | 62.08 | -0.11 [-0.64, +0.43] |
| SkinCon | Specificity | 31008 | 644 | 94.05 | 94.11 | -0.06 [-0.17, +0.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 64.65 | 64.98 | -0.34 [-0.90, +0.21] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 93.35 | -0.14 [-0.27, -0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 30.07 | 28.97 | +1.11 [-0.63, +2.80] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.09 | 96.83 | +0.25 [+0.10, +0.43] |
| IU-Xray | Positive F1 | 607 | 338 | 86.02 | 88.42 | -2.40 [-6.54, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.06 | 44.31 | -1.25 [-2.36, -0.28] |
| DDI | Acc | 656 | 656 | 62.80 | 62.65 | +0.15 [-1.37, +1.68] |
| DDI | BAcc | 656 | 656 | 64.62 | 64.90 | -0.28 [-2.31, +1.67] |
| DDI | Sensitivity | 656 | 656 | 68.42 | 69.59 | -1.17 [-4.86, +2.35] |
| DDI-V-VI | Acc | 207 | 207 | 59.42 | 61.35 | -1.93 [-4.83, +0.48] |
| DDI-V-VI | BAcc | 207 | 207 | 56.13 | 58.84 | -2.71 [-7.18, +1.40] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-12.77, +3.78] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 77.90 | -0.93 [-1.67, -0.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 77.90 | -0.93 [-1.68, -0.20] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.73 | 70.53 | -2.80 [-3.99, -1.65] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-22T19:50:36Z

For each family, compare each dose with Outcome, S-only and ontology-floor S-only. Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. This retrospective protocol uses only the frozen two-backbone clinical cohort. There is no model selection.

| Left | Right |
| --- | --- |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives nine self cells and 18 transfers. The 27 cells have 10,665 total slots in 216 shards. Require matching input digests across the decoders.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the direct reference using the same 395 first responses per policy.

Release ce13840b9536e687193fd34367405a42f9535389. ACL tests 1,899. Protocol fdb15f91aa605c507b860b44347ad83d1b978ea7f989ce2063f542ffaefc8425. Inference 8faec5c1c7ab509ec1d0b95c4f2b0818f4a66df9824e93c3881f3b7e31347ccf. Readout 75df5f65f3f7c4b6c48d966ee0fe5d0faed3560810e786325857faf07f95738d. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Replay the original visual protocol at its frozen revision · 2026-12-22T19:55:40Z

The premeasurement design check halted before any new intervention file was created. The visual archive requires the original evidence helper. TASK-021 had added an optional training-only observation prefix to that helper. All eight original archive digests passed with the unmodified verifier and code in revision 64e6b00262fd224d7fa7fe828ba582832288e7b9. A fresh reconstruction confirmed the identical 27-cell, 10,665-slot design. The current source and the historical source are checked separately.

The only changed source is scripts/dose_forensics.py at revision 15a66a09277af811635378a8bfa84d1d3c40ec7a. It runs the original verifier in an isolated directory, checks its eight returned hashes against the active inputs, and retains the current program seals. The 1,899 ACL tests passed again. The original failure receipt is preserved. Training code, all policies, test answers, assignment rules, intervention workers, statistical analysis and comparisons remain unchanged. No measurement was discarded. The preemptible guard covered the interruption and the detached supervisor has been restored.

## Bind nine policies to the first structured diagnosis responses · 2026-12-22T19:56:33Z

The three new, four support-only and two outcome-only policies share identical questions within each family. The frozen extraction covers 3,555 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_cfbind_obs_g005_v3 | e426c8d243c1729806ea018353a88e220d1f0d7747d88ae93dc8b85fda6cc2f6 | c7cfc61169c1ae4fbd2bf72e1f3b9defa0e839b8931d98920c2db97a64052412 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_cfbind_obs_g015_v3 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | e7324372fe460bf69389a44adb3dcac4525a746d9156d73bea7f442183057396 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_v1 | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | 431431fafdbee51428cca92f04b06818f394f68f8583e2f6ec1c8f691b99afaf | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_cfbind_obs_g045_v3 | 1002822a162817e1c33f66ec307fc3cb5ab057479d675933164dc68d54f21473 | 2e9d846ba7744d22ceeeedeb2d125ed56069e9cbf6be8e5fb421a98b5d078676 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_v1 | 1a27a80dc3d720279cf948be526b6467b398e5fd192330594c9b77d41188c8ab | 848f819d1cf76ea898278e84c91e9b1993168164f82be7057124c11605fa902a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | 8026428ce00af471478365ebf2dbfb8cdf2c72a33bb60c94c42f20cc3ea5b2b5 |
| design.json | cae24c9b986bbd19f99cfe4ecb5d548044d935dcf711efca01f9832b435d14fb |

## TASK-022 inherits the archived visual protocol verifier · 2026-12-22T19:56:52Z

The local candidate 548909830416d5af00c156b134fefd32ed2555de now descends directly from 15a66a09277af811635378a8bfa84d1d3c40ec7a. Only the file for checking the archived visual protocol changed from the original candidate. The two source trees for the rebased and tested versions are identical. Both input manifests were checked again.

The four regression suites passed 1,905, 1,904, 1,904 and 1,904 tests. All 38 focused checks passed. The isolated controller accepted the three launches in order. Replay confirmed 790 reference answers, 1,580 intervention records and 32 shards. TASK-022 remains pending until TASK-021 closes and both repositories are checked again.

## Seal the pure text inversion measurements · 2026-12-22T19:59:22Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_obs_g005_v3 | 395 | 0 |
| mg4_cfbind_obs_g015_v3 | 395 | 0 |
| q9_cfbind_obs_g045_v3 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | 39cbdb25a7bc73bdcb548c8fe78bec03037d8c245244584517180534311e11e1 |

## Seal the own visual intervention measurements · 2026-12-22T20:01:44Z

The three new policies returned 1,185 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_cfbind_obs_g005_v3 | 395 | 0 |
| mg4_cfbind_obs_g015_v3 | 395 | 0 |
| q9_cfbind_obs_g045_v3 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | 33b15e8a90a5788893f4310c32e1d0071fd222433bc72daa45da070f8903ef48 |
| visual.json | b58f959db94dfbe44836ca860485f08353a44d9db705c90c86e0c0586fa9b4d8 |

## Seal the full visual crossover before scoring · 2026-12-22T20:12:02Z

The eight ranks returned all 216 shards. Of 10,665 assigned slots, 10,665 admit interventions. The same edited tensor hashes were verified before and after each decoder change. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | 1ca24fbaa95177157471d9dfd411419d9e94a2dde624eaa729b0d352800a00f2 |
