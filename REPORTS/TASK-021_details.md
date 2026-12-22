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

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-22T20:13:43Z

Paid SkinCon false-present reward rates were MedGemma Obs 0.015 271/1052 (25.76%), MedGemma Obs 0.005 272/996 (27.31%), Qwen Obs 0.045 190/807 (23.54%). Among the nine comparisons on the joint-correct cases, 2/9 fixed-input decoder intervals were wholly positive for the gold-probability contrast. These are single-seed, retrospective comparisons. Transfer remains on hold.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These are descriptive frequencies. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma Obs 0.015 | 271/1052 (25.76%) | 271/1052 (25.76%) | 271/1052 (25.76%) | 954/6834 (13.96%) | no |
| MedGemma Obs 0.005 | 272/996 (27.31%) | 272/996 (27.31%) | 272/996 (27.31%) | 987/6955 (14.19%) | no |
| Qwen Obs 0.045 | 190/807 (23.54%) | 190/807 (23.54%) | 190/807 (23.54%) | 716/2722 (26.30%) | yes |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma Obs 0.015 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma Obs 0.015 | Derm7pt | 3770/8288 (45.49%) | 683/5721 (11.94%) | 38358/54747 (70.06%) | 1025/7191 (14.25%) |
| MedGemma Obs 0.015 | IU-Xray | 855/1213 (70.49%) | 0/61 (0.00%) | 7903/8203 (96.34%) | 24/123 (19.51%) |
| MedGemma Obs 0.015 | SkinCon | 7477/8981 (83.25%) | 271/1052 (25.76%) | 16573/18251 (90.81%) | 79/515 (15.34%) |
| MedGemma Obs 0.005 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma Obs 0.005 | Derm7pt | 3902/8844 (44.12%) | 715/5899 (12.12%) | 38452/53799 (71.47%) | 1034/6218 (16.63%) |
| MedGemma Obs 0.005 | IU-Xray | 856/1220 (70.16%) | 0/60 (0.00%) | 7903/8204 (96.33%) | 24/115 (20.87%) |
| MedGemma Obs 0.005 | SkinCon | 7486/9026 (82.94%) | 272/996 (27.31%) | 16581/18306 (90.58%) | 79/473 (16.70%) |
| Qwen Obs 0.045 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen Obs 0.045 | Derm7pt | 8656/11238 (77.02%) | 526/1874 (28.07%) | 46544/56511 (82.36%) | 1196/6901 (17.33%) |
| Qwen Obs 0.045 | IU-Xray | 1128/1286 (87.71%) | 0/41 (0.00%) | 8031/8223 (97.67%) | 0/50 (0.00%) |
| Qwen Obs 0.045 | SkinCon | 7840/9161 (85.58%) | 190/807 (23.54%) | 17677/18497 (95.57%) | 56/335 (16.72%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma Obs 0.015 | 153600 | 117129 | 52722 | 64407 | 15023 | 0 | 5424 | 0.09 |
| MedGemma Obs 0.005 | 153600 | 118917 | 53259 | 65658 | 15395 | 0 | 5557 | 0.11 |
| Qwen Obs 0.045 | 153600 | 122997 | 55645 | 67352 | 17149 | 0 | 60751 | 25.69 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Obs 0.045 | 3 | 305/395 | 295 | 74.68 | 0 | 0.00 | 295 | blue-whitish veil → atypical pigment network → irregular dots or globules |
| Qwen S-only | 16 | 172/395 | 11 | 2.78 | 818 | 77.90 | 1 | [unmapped] → [unmapped] → [unmapped] |
| Qwen Outcome | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| Qwen S-only ontology | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| MedGemma Obs 0.015 | 6 | 279/395 | 257 | 65.06 | 0 | 0.00 | 257 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |
| MedGemma Obs 0.005 | 9 | 277/395 | 282 | 71.39 | 281 | 23.71 | 60 | blue-whitish veil → dotted or linear irregular vessels → [unmapped] |
| MedGemma S-only | 4 | 295/395 | 325 | 82.28 | 372 | 31.39 | 8 | blue-whitish veil → dotted or linear irregular vessels → [unmapped] |
| MedGemma Outcome | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |
| MedGemma S-only ontology | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Obs 0.045 | 1185 | 163 | 1022 | 77.72 [75.36, 80.00] | 76.07 [69.37, 82.47] | 77.98 [75.48, 80.48] | 23.93 [17.53, 30.63] |
| Qwen S-only | 232 | 117 | 115 | 75.43 [69.49, 80.93] | 81.20 [73.50, 87.91] | 69.57 [60.83, 77.88] | 18.80 [12.09, 26.50] |
| Qwen Outcome | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| Qwen S-only ontology | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |
| MedGemma Obs 0.015 | 1185 | 188 | 997 | 82.87 [80.68, 84.98] | 59.04 [52.17, 65.97] | 87.36 [85.21, 89.46] | 40.96 [34.03, 47.83] |
| MedGemma Obs 0.005 | 904 | 144 | 760 | 86.62 [84.27, 88.85] | 60.42 [52.26, 68.38] | 91.58 [89.45, 93.65] | 39.58 [31.62, 47.74] |
| MedGemma S-only | 813 | 79 | 734 | 88.07 [85.71, 90.34] | 59.49 [49.35, 69.41] | 91.14 [88.86, 93.32] | 40.51 [30.59, 50.65] |
| MedGemma Outcome | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| MedGemma S-only ontology | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Obs 0.045 | 124/699 | 17.74 [14.88, 20.58] | 797/2066 | 38.58 [37.61, 39.51] | 350 | 0 |
| Qwen S-only | 95/699 | 13.59 [10.94, 16.24] | 80/2066 | 3.87 [3.02, 4.78] | 569 | 0 |
| Qwen Outcome | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| Qwen S-only ontology | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |
| MedGemma Obs 0.015 | 111/699 | 15.88 [13.52, 18.26] | 871/2066 | 42.16 [40.99, 43.34] | 462 | 0 |
| MedGemma Obs 0.005 | 87/699 | 12.45 [9.96, 14.95] | 694/2066 | 33.59 [32.49, 34.69] | 548 | 0 |
| MedGemma S-only | 47/699 | 6.72 [4.93, 8.59] | 669/2066 | 32.38 [31.44, 33.33] | 587 | 0 |
| MedGemma Outcome | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |
| MedGemma S-only ontology | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Obs 0.045 | atypical pigment network | 13/93 | 78 | 2 | 0 | 290/302 | 5 | 7 | 0 |
| Qwen Obs 0.045 | blue-whitish veil | 39/75 | 36 | 0 | 0 | 305/320 | 15 | 0 | 0 |
| Qwen Obs 0.045 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen Obs 0.045 | irregular dots or globules | 69/177 | 108 | 0 | 0 | 200/218 | 18 | 0 | 0 |
| Qwen Obs 0.045 | irregular pigmentation | 3/124 | 3 | 118 | 0 | 2/271 | 1 | 268 | 0 |
| Qwen Obs 0.045 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen Obs 0.045 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen S-only | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| Qwen S-only | blue-whitish veil | 43/75 | 25 | 7 | 0 | 61/320 | 16 | 243 | 0 |
| Qwen S-only | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen S-only | irregular dots or globules | 48/177 | 9 | 120 | 0 | 13/218 | 5 | 200 | 0 |
| Qwen S-only | irregular pigmentation | 1/124 | 0 | 123 | 0 | 1/271 | 0 | 270 | 0 |
| Qwen S-only | irregular streaks | 2/94 | 0 | 92 | 0 | 0/301 | 0 | 301 | 0 |
| Qwen S-only | regression structures | 1/106 | 1 | 104 | 0 | 5/289 | 1 | 283 | 0 |
| Qwen Outcome | atypical pigment network | 25/93 | 28 | 40 | 0 | 201/302 | 21 | 80 | 0 |
| Qwen Outcome | blue-whitish veil | 55/75 | 20 | 0 | 0 | 276/320 | 36 | 8 | 0 |
| Qwen Outcome | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 7/365 | 0 | 358 | 0 |
| Qwen Outcome | irregular dots or globules | 113/177 | 63 | 1 | 0 | 172/218 | 40 | 6 | 0 |
| Qwen Outcome | irregular pigmentation | 28/124 | 40 | 56 | 0 | 56/271 | 2 | 213 | 0 |
| Qwen Outcome | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 1 | 300 | 0 |
| Qwen Outcome | regression structures | 1/106 | 0 | 105 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen S-only ontology | atypical pigment network | 17/93 | 59 | 17 | 0 | 252/302 | 7 | 43 | 0 |
| Qwen S-only ontology | blue-whitish veil | 45/75 | 30 | 0 | 0 | 305/320 | 13 | 2 | 0 |
| Qwen S-only ontology | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen S-only ontology | irregular dots or globules | 97/177 | 80 | 0 | 0 | 188/218 | 29 | 1 | 0 |
| Qwen S-only ontology | irregular pigmentation | 0/124 | 5 | 119 | 0 | 16/271 | 0 | 255 | 0 |
| Qwen S-only ontology | irregular streaks | 16/94 | 3 | 75 | 0 | 16/301 | 5 | 280 | 0 |
| Qwen S-only ontology | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma Obs 0.015 | atypical pigment network | 0/93 | 14 | 79 | 0 | 59/302 | 0 | 243 | 0 |
| MedGemma Obs 0.015 | blue-whitish veil | 49/75 | 26 | 0 | 0 | 289/320 | 31 | 0 | 0 |
| MedGemma Obs 0.015 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 361/365 | 4 | 0 | 0 |
| MedGemma Obs 0.015 | irregular dots or globules | 4/177 | 0 | 173 | 0 | 1/218 | 3 | 214 | 0 |
| MedGemma Obs 0.015 | irregular pigmentation | 57/124 | 57 | 10 | 0 | 161/271 | 39 | 71 | 0 |
| MedGemma Obs 0.015 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma Obs 0.015 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma Obs 0.005 | atypical pigment network | 0/93 | 13 | 80 | 0 | 36/302 | 0 | 266 | 0 |
| MedGemma Obs 0.005 | blue-whitish veil | 53/75 | 22 | 0 | 0 | 283/320 | 37 | 0 | 0 |
| MedGemma Obs 0.005 | dotted or linear irregular vessels | 3/30 | 27 | 0 | 0 | 360/365 | 5 | 0 | 0 |
| MedGemma Obs 0.005 | irregular dots or globules | 27/177 | 0 | 150 | 0 | 4/218 | 10 | 204 | 0 |
| MedGemma Obs 0.005 | irregular pigmentation | 4/124 | 2 | 118 | 0 | 11/271 | 5 | 255 | 0 |
| MedGemma Obs 0.005 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma Obs 0.005 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma S-only | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| MedGemma S-only | blue-whitish veil | 43/75 | 32 | 0 | 0 | 295/320 | 25 | 0 | 0 |
| MedGemma S-only | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 364/365 | 1 | 0 | 0 |
| MedGemma S-only | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma S-only | irregular pigmentation | 2/124 | 2 | 120 | 0 | 5/271 | 2 | 264 | 0 |
| MedGemma S-only | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma S-only | regression structures | 1/106 | 2 | 103 | 0 | 5/289 | 4 | 280 | 0 |
| MedGemma Outcome | atypical pigment network | 0/93 | 0 | 93 | 0 | 14/302 | 0 | 288 | 0 |
| MedGemma Outcome | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| MedGemma Outcome | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 355/365 | 0 | 10 | 0 |
| MedGemma Outcome | irregular dots or globules | 28/177 | 6 | 143 | 0 | 5/218 | 14 | 199 | 0 |
| MedGemma Outcome | irregular pigmentation | 59/124 | 65 | 0 | 0 | 238/271 | 27 | 6 | 0 |
| MedGemma Outcome | irregular streaks | 4/94 | 0 | 90 | 0 | 0/301 | 2 | 299 | 0 |
| MedGemma Outcome | regression structures | 34/106 | 42 | 30 | 0 | 206/289 | 52 | 31 | 0 |
| MedGemma S-only ontology | atypical pigment network | 0/93 | 17 | 76 | 0 | 90/302 | 0 | 212 | 0 |
| MedGemma S-only ontology | blue-whitish veil | 45/75 | 30 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| MedGemma S-only ontology | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma S-only ontology | irregular dots or globules | 28/177 | 0 | 149 | 0 | 1/218 | 5 | 212 | 0 |
| MedGemma S-only ontology | irregular pigmentation | 49/124 | 35 | 40 | 0 | 130/271 | 37 | 104 | 0 |
| MedGemma S-only ontology | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma S-only ontology | regression structures | 1/106 | 0 | 105 | 0 | 1/289 | 1 | 287 | 0 |

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma Obs 0.015 | MedGemma S-only | -5.20 [-7.12, -3.28] | -0.45 [-9.08, +8.17] | -3.78 [-5.47, -2.15] | +0.45 [-8.17, +9.08] | +9.16 [+7.34, +10.91] | +9.78 [+8.91, +10.63] |
| MedGemma Obs 0.015 | MedGemma Outcome | +3.04 [+0.93, +5.15] | +2.48 [-5.28, +10.29] | +2.20 [+0.30, +4.15] | -2.48 [-10.29, +5.28] | -2.00 [-4.62, +0.57] | +2.57 [+1.36, +3.81] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | -2.03 [-3.46, -0.68] | -5.54 [-10.56, -0.52] | -1.46 [-2.47, -0.49] | +5.54 [+0.52, +10.56] | -1.86 [-3.39, -0.42] | -0.53 [-1.21, +0.14] |
| MedGemma Obs 0.005 | MedGemma S-only | -1.45 [-3.24, +0.25] | +0.92 [-6.98, +8.58] | +0.43 [-0.90, +1.76] | -0.92 [-8.58, +6.98] | +5.72 [+3.94, +7.51] | +1.21 [+0.44, +2.00] |
| MedGemma Obs 0.005 | MedGemma Outcome | +6.78 [+4.21, +9.28] | +3.86 [-5.92, +13.17] | +6.41 [+4.09, +8.70] | -3.86 [-13.17, +5.92] | -5.44 [-8.60, -2.36] | -6.00 [-7.39, -4.63] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | +1.72 [-0.19, +3.54] | -4.17 [-11.87, +3.35] | +2.76 [+1.28, +4.22] | +4.17 [-3.35, +11.87] | -5.29 [-7.45, -3.15] | -9.10 [-10.02, -8.18] |
| Qwen Obs 0.045 | Qwen S-only | +2.29 [-2.86, +7.89] | -5.12 [-10.39, +0.15] | +8.42 [+0.46, +16.74] | +5.12 [-0.15, +10.39] | +4.15 [+1.87, +6.47] | +34.70 [+33.41, +35.94] |
| Qwen Obs 0.045 | Qwen Outcome | -1.10 [-3.46, +1.27] | +7.13 [+1.66, +12.52] | -4.52 [-6.51, -2.54] | -7.13 [-12.52, -1.66] | -14.02 [-16.92, -11.19] | +4.11 [+3.08, +5.17] |
| Qwen Obs 0.045 | Qwen S-only ontology | -2.75 [-4.25, -1.34] | -0.35 [-4.89, +4.06] | -3.46 [-4.74, -2.24] | +0.35 [-4.06, +4.89] | -7.30 [-9.49, -5.21] | +0.97 [+0.39, +1.54] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma Obs 0.015 | MedGemma S-only | Precision | 801 | 88.26 [85.86, 90.60] | 88.64 [86.29, 90.90] | -0.37 [-1.49, +0.74] |
| MedGemma Obs 0.015 | MedGemma S-only | Sensitivity | 109 | 46.79 [37.10, 56.70] | 42.20 [32.71, 52.08] | +4.59 [+0.00, +9.62] |
| MedGemma Obs 0.015 | MedGemma S-only | Specificity | 692 | 94.80 [93.11, 96.40] | 95.95 [94.50, 97.29] | -1.16 [-2.18, -0.15] |
| MedGemma Obs 0.015 | MedGemma Outcome | Precision | 709 | 82.09 [79.55, 84.58] | 84.20 [81.70, 86.67] | -2.12 [-3.83, -0.42] |
| MedGemma Obs 0.015 | MedGemma Outcome | Sensitivity | 144 | 40.28 [33.54, 47.37] | 40.28 [33.33, 47.59] | +0.00 [-5.63, +5.83] |
| MedGemma Obs 0.015 | MedGemma Outcome | Specificity | 565 | 92.74 [90.73, 94.67] | 95.40 [93.73, 96.96] | -2.65 [-4.30, -1.07] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | Precision | 1093 | 84.26 [82.05, 86.45] | 84.63 [82.48, 86.76] | -0.37 [-1.47, +0.73] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | Sensitivity | 204 | 45.59 [38.57, 52.81] | 48.04 [40.93, 55.32] | -2.45 [-6.00, +0.97] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | Specificity | 889 | 93.14 [91.40, 94.81] | 93.03 [91.40, 94.58] | +0.11 [-0.97, +1.15] |
| MedGemma Obs 0.005 | MedGemma S-only | Precision | 792 | 88.38 [86.00, 90.63] | 89.02 [86.62, 91.28] | -0.63 [-2.02, +0.63] |
| MedGemma Obs 0.005 | MedGemma S-only | Sensitivity | 105 | 53.33 [43.36, 63.53] | 41.90 [32.35, 51.96] | +11.43 [+5.71, +17.53] |
| MedGemma Obs 0.005 | MedGemma S-only | Specificity | 687 | 93.74 [91.92, 95.43] | 96.22 [94.81, 97.53] | -2.47 [-3.63, -1.44] |
| MedGemma Obs 0.005 | MedGemma Outcome | Precision | 422 | 90.05 [87.20, 92.81] | 91.23 [88.54, 93.73] | -1.18 [-2.81, +0.24] |
| MedGemma Obs 0.005 | MedGemma Outcome | Sensitivity | 42 | 30.95 [17.39, 45.46] | 23.81 [11.43, 37.50] | +7.14 [+0.00, +15.91] |
| MedGemma Obs 0.005 | MedGemma Outcome | Specificity | 380 | 96.58 [94.61, 98.34] | 98.68 [97.42, 99.73] | -2.11 [-3.66, -0.79] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | Precision | 847 | 87.37 [85.01, 89.64] | 88.31 [85.96, 90.55] | -0.94 [-2.25, +0.24] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | Sensitivity | 127 | 53.54 [44.00, 63.03] | 45.67 [36.44, 55.04] | +7.87 [+3.45, +12.69] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | Specificity | 720 | 93.33 [91.42, 95.07] | 95.83 [94.26, 97.25] | -2.50 [-3.77, -1.40] |
| Qwen Obs 0.045 | Qwen S-only | Precision | 220 | 70.00 [63.51, 76.32] | 75.00 [68.81, 80.77] | -5.00 [-9.41, -0.85] |
| Qwen Obs 0.045 | Qwen S-only | Sensitivity | 125 | 64.00 [54.05, 73.60] | 72.80 [63.49, 81.10] | -8.80 [-15.79, -2.27] |
| Qwen Obs 0.045 | Qwen S-only | Specificity | 95 | 77.89 [69.15, 85.71] | 77.89 [68.82, 86.00] | +0.00 [-4.21, +4.17] |
| Qwen Obs 0.045 | Qwen Outcome | Precision | 1057 | 78.05 [75.53, 80.46] | 80.13 [77.63, 82.53] | -2.08 [-4.39, +0.19] |
| Qwen Obs 0.045 | Qwen Outcome | Sensitivity | 310 | 36.77 [30.56, 42.90] | 63.55 [57.55, 69.46] | -26.77 [-32.28, -21.43] |
| Qwen Obs 0.045 | Qwen Outcome | Specificity | 747 | 95.18 [93.56, 96.64] | 87.01 [84.58, 89.34] | +8.17 [+6.22, +10.26] |
| Qwen Obs 0.045 | Qwen S-only ontology | Precision | 1119 | 77.84 [75.36, 80.23] | 80.52 [78.20, 82.76] | -2.68 [-4.19, -1.26] |
| Qwen Obs 0.045 | Qwen S-only ontology | Sensitivity | 329 | 35.56 [29.85, 41.35] | 48.33 [42.68, 54.17] | -12.77 [-16.86, -8.88] |
| Qwen Obs 0.045 | Qwen S-only ontology | Specificity | 790 | 95.44 [93.85, 96.85] | 93.92 [92.30, 95.44] | +1.52 [+0.50, +2.64] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Obs 0.045 | Eligible | 60/395 | 15.19 [12.15, 18.23] | 15.19 [12.15, 18.23] | 0.51 [0.00, 1.27] | 23.54 [20.00, 27.09] |
| Qwen Obs 0.045 | Initially correct | 48/293 | 16.38 [13.99, 18.43] | 16.38 [13.99, 18.43] | 0.68 [0.00, 1.71] | 23.55 [21.50, 25.26] |
| Qwen S-only | Eligible | 60/395 | 15.19 [11.65, 18.73] | 15.31 [11.79, 18.93] | 1.01 [0.25, 2.03] | 88.10 [84.81, 91.14] |
| Qwen S-only | Initially correct | 42/303 | 13.86 [10.23, 17.82] | 14.00 [10.26, 17.88] | 0.99 [0.00, 2.31] | 90.43 [87.13, 93.40] |
| Qwen Outcome | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| Qwen S-only ontology | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen S-only ontology | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |
| MedGemma Obs 0.015 | Eligible | 92/395 | 23.29 [19.24, 27.59] | 23.29 [19.24, 27.59] | 0.00 [0.00, 0.00] | 17.47 [14.43, 20.76] |
| MedGemma Obs 0.015 | Initially correct | 64/268 | 23.88 [19.40, 28.36] | 23.88 [19.40, 28.36] | 0.00 [0.00, 0.00] | 12.69 [11.19, 14.55] |
| MedGemma Obs 0.005 | Eligible | 102/395 | 25.82 [21.77, 29.87] | 25.82 [21.77, 29.87] | 0.00 [0.00, 0.00] | 5.08 [3.05, 7.34] |
| MedGemma Obs 0.005 | Initially correct | 63/272 | 23.16 [18.38, 27.94] | 23.16 [18.38, 27.94] | 0.00 [0.00, 0.00] | 5.51 [4.04, 7.35] |
| MedGemma S-only | Eligible | 154/395 | 38.99 [34.43, 43.54] | 40.31 [35.70, 45.05] | 5.06 [3.04, 7.34] | 34.01 [29.87, 38.32] |
| MedGemma S-only | Initially correct | 116/276 | 42.03 [36.59, 47.10] | 43.45 [38.11, 48.68] | 5.80 [3.26, 8.70] | 31.88 [28.62, 35.14] |
| MedGemma Outcome | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |
| MedGemma S-only ontology | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma S-only ontology | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| MedGemma Obs 0.015 | MedGemma S-only | 395 | -15.70 [-22.28, -9.11] |
| MedGemma Obs 0.015 | MedGemma Outcome | 395 | -24.30 [-31.14, -17.22] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | 395 | -12.41 [-18.73, -6.08] |
| MedGemma Obs 0.005 | MedGemma S-only | 395 | -13.16 [-18.99, -7.09] |
| MedGemma Obs 0.005 | MedGemma Outcome | 395 | -21.77 [-28.10, -15.19] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | 395 | -9.87 [-15.70, -4.05] |
| Qwen Obs 0.045 | Qwen S-only | 395 | +0.00 [-5.06, +4.81] |
| Qwen Obs 0.045 | Qwen Outcome | 395 | -2.78 [-8.10, +2.28] |
| Qwen Obs 0.045 | Qwen S-only ontology | 395 | -34.68 [-41.01, -28.35] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma Obs 0.015 | MedGemma S-only | common_correct | drop | 251 | -5.72 [-8.56, -2.93] | -4.20 [-5.79, -2.67] | -1.52 [-4.21, +1.08] | +6.37 [+3.29, +9.51] |
| MedGemma Obs 0.015 | MedGemma S-only | common_correct | flip | 251 | -6.77 [-11.55, -1.99] | +1.79 [-1.00, +4.58] | -8.57 [-12.75, -4.18] | -4.38 [-9.96, +1.20] |
| MedGemma Obs 0.015 | MedGemma S-only | all_eligible | drop | 395 | -4.78 [-7.12, -2.43] | -3.93 [-5.32, -2.60] | -0.86 [-2.92, +1.17] | +5.16 [+2.57, +7.80] |
| MedGemma Obs 0.015 | MedGemma S-only | all_eligible | flip | 395 | -5.32 [-9.11, -1.52] | +2.03 [+0.00, +4.18] | -7.34 [-10.89, -3.92] | -3.54 [-7.85, +0.76] |
| MedGemma Obs 0.015 | MedGemma S-only | concordant | drop | 164 | -6.49 [-10.25, -2.67] | -4.86 [-6.97, -2.84] | -1.63 [-5.13, +1.92] | +8.47 [+4.47, +12.61] |
| MedGemma Obs 0.015 | MedGemma S-only | concordant | flip | 164 | -7.32 [-14.02, -0.61] | +2.13 [-1.52, +5.79] | -9.45 [-15.24, -3.66] | -4.27 [-11.59, +3.05] |
| MedGemma Obs 0.015 | MedGemma Outcome | common_correct | drop | 242 | +3.25 [+0.58, +5.92] | +3.18 [+1.02, +5.38] | +0.07 [-2.28, +2.43] | -3.50 [-7.78, +0.74] |
| MedGemma Obs 0.015 | MedGemma Outcome | common_correct | flip | 242 | +4.13 [+0.41, +8.26] | +6.40 [+3.10, +9.71] | -2.27 [-5.37, +0.83] | -8.68 [-15.29, -2.07] |
| MedGemma Obs 0.015 | MedGemma Outcome | all_eligible | drop | 395 | +1.37 [-0.84, +3.59] | +1.26 [-0.33, +2.85] | +0.11 [-1.68, +1.93] | -2.42 [-5.52, +0.66] |
| MedGemma Obs 0.015 | MedGemma Outcome | all_eligible | flip | 395 | +1.77 [-1.77, +5.32] | +4.68 [+2.41, +6.96] | -2.91 [-5.70, -0.13] | -5.82 [-10.63, -1.01] |
| MedGemma Obs 0.015 | MedGemma Outcome | concordant | drop | 124 | +5.10 [+1.86, +8.57] | +2.66 [-0.37, +5.81] | +2.44 [-0.63, +5.58] | -4.67 [-11.01, +1.44] |
| MedGemma Obs 0.015 | MedGemma Outcome | concordant | flip | 124 | +4.03 [-0.81, +9.68] | +5.65 [+0.81, +10.48] | -1.61 [-6.05, +2.82] | -12.90 [-22.58, -4.03] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | common_correct | drop | 248 | +0.33 [-3.17, +3.73] | -0.30 [-0.93, +0.21] | +0.63 [-2.75, +3.96] | +0.87 [-0.14, +2.15] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | common_correct | flip | 248 | -12.90 [-18.15, -7.66] | +0.00 [-0.81, +0.81] | -12.90 [-18.15, -7.66] | -0.81 [-2.42, +0.81] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | all_eligible | drop | 395 | +1.15 [-1.59, +3.77] | -0.28 [-0.77, +0.14] | +1.42 [-1.26, +4.03] | +0.73 [-0.10, +1.69] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | all_eligible | flip | 395 | -10.89 [-14.94, -6.84] | +0.38 [-0.38, +1.14] | -11.27 [-15.32, -7.22] | -1.77 [-3.29, -0.51] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | concordant | drop | 176 | +0.08 [-4.22, +4.39] | -0.62 [-1.47, +0.04] | +0.70 [-3.40, +4.92] | +1.24 [-0.09, +2.93] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | concordant | flip | 176 | -14.20 [-21.59, -7.39] | +0.00 [-0.85, +0.85] | -14.20 [-21.31, -7.67] | +0.00 [-1.70, +1.70] |
| MedGemma Obs 0.005 | MedGemma S-only | common_correct | drop | 257 | -3.82 [-6.83, -0.70] | +0.23 [-0.54, +1.06] | -4.05 [-6.96, -1.11] | +0.93 [-0.61, +2.50] |
| MedGemma Obs 0.005 | MedGemma S-only | common_correct | flip | 257 | -6.61 [-11.67, -1.56] | +0.00 [-1.17, +1.17] | -6.61 [-11.67, -1.75] | +0.78 [-1.56, +3.11] |
| MedGemma Obs 0.005 | MedGemma S-only | all_eligible | drop | 395 | -2.97 [-5.42, -0.55] | -0.02 [-0.66, +0.64] | -2.95 [-5.32, -0.60] | +1.17 [-0.10, +2.49] |
| MedGemma Obs 0.005 | MedGemma S-only | all_eligible | flip | 395 | -4.81 [-8.61, -1.01] | +0.38 [-0.63, +1.39] | -5.19 [-8.99, -1.39] | -0.76 [-2.78, +1.27] |
| MedGemma Obs 0.005 | MedGemma S-only | concordant | drop | 176 | -4.68 [-8.73, -0.67] | +0.41 [-0.66, +1.60] | -5.09 [-8.85, -1.32] | +0.58 [-1.48, +2.71] |
| MedGemma Obs 0.005 | MedGemma S-only | concordant | flip | 176 | -7.95 [-14.20, -1.70] | +0.00 [-1.42, +1.42] | -7.95 [-14.20, -1.70] | +1.14 [-1.70, +3.98] |
| MedGemma Obs 0.005 | MedGemma Outcome | common_correct | drop | 258 | +4.65 [+1.90, +7.60] | +5.00 [+2.90, +7.22] | -0.35 [-2.63, +2.07] | -8.55 [-12.80, -4.31] |
| MedGemma Obs 0.005 | MedGemma Outcome | common_correct | flip | 258 | +4.65 [+0.39, +8.91] | +2.91 [-0.19, +6.20] | +1.74 [-1.55, +5.04] | -5.81 [-12.40, +0.39] |
| MedGemma Obs 0.005 | MedGemma Outcome | all_eligible | drop | 395 | +3.19 [+0.85, +5.60] | +3.64 [+2.04, +5.31] | -0.46 [-2.42, +1.47] | -5.15 [-8.37, -1.82] |
| MedGemma Obs 0.005 | MedGemma Outcome | all_eligible | flip | 395 | +2.28 [-1.52, +5.82] | +1.14 [-1.27, +3.54] | +1.14 [-1.77, +4.05] | -2.78 [-7.59, +2.03] |
| MedGemma Obs 0.005 | MedGemma Outcome | concordant | drop | 135 | +6.42 [+3.17, +10.01] | +7.55 [+4.89, +10.39] | -1.13 [-3.83, +1.84] | -11.43 [-16.88, -6.08] |
| MedGemma Obs 0.005 | MedGemma Outcome | concordant | flip | 135 | +2.96 [-2.22, +8.15] | +2.96 [-1.48, +7.41] | +0.00 [-4.07, +4.07] | -5.93 [-15.56, +2.96] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | common_correct | drop | 258 | +2.27 [-1.24, +5.96] | +4.23 [+2.78, +5.81] | -1.96 [-4.80, +0.88] | -3.78 [-6.86, -0.79] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | common_correct | flip | 258 | -13.57 [-18.99, -8.14] | -2.33 [-4.84, +0.19] | -11.24 [-15.50, -6.98] | +5.43 [+0.00, +10.85] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | all_eligible | drop | 395 | +2.96 [+0.17, +5.68] | +3.85 [+2.64, +5.11] | -0.89 [-3.21, +1.35] | -3.14 [-5.70, -0.67] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | all_eligible | flip | 395 | -10.38 [-14.68, -6.08] | -1.27 [-3.16, +0.63] | -9.11 [-12.53, -5.70] | +4.56 [+0.76, +8.35] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | concordant | drop | 162 | +0.48 [-4.51, +5.36] | +3.80 [+1.95, +5.78] | -3.32 [-7.35, +0.52] | -5.71 [-9.67, -2.00] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | concordant | flip | 162 | -19.14 [-26.54, -11.73] | -3.40 [-6.79, +0.00] | -15.74 [-21.60, -9.88] | +6.79 [+0.00, +13.58] |
| Qwen Obs 0.045 | Qwen S-only | common_correct | drop | 281 | -3.94 [-7.40, -0.56] | -0.43 [-2.42, +1.59] | -3.51 [-5.91, -1.18] | +16.88 [+12.95, +20.84] |
| Qwen Obs 0.045 | Qwen S-only | common_correct | flip | 281 | -3.20 [-8.90, +2.49] | -0.36 [-3.74, +3.02] | -2.85 [-6.94, +0.89] | +7.83 [+1.07, +14.23] |
| Qwen Obs 0.045 | Qwen S-only | all_eligible | drop | 395 | -0.91 [-3.89, +1.94] | +0.50 [-1.34, +2.30] | -1.41 [-3.39, +0.48] | +11.38 [+8.07, +14.82] |
| Qwen Obs 0.045 | Qwen S-only | all_eligible | flip | 395 | -3.80 [-8.61, +1.27] | -1.14 [-4.05, +1.77] | -2.66 [-6.08, +0.89] | +7.34 [+1.77, +12.91] |
| Qwen Obs 0.045 | Qwen S-only | concordant | drop | 8 | +21.62 [+0.96, +38.54] | +5.56 [-0.01, +12.51] | +16.06 [-2.10, +30.24] | -11.11 [-25.00, +0.02] |
| Qwen Obs 0.045 | Qwen S-only | concordant | flip | 8 | +25.00 [-12.50, +62.50] | +12.50 [+0.00, +25.00] | +12.50 [-25.00, +50.00] | -25.00 [-50.00, +0.00] |
| Qwen Obs 0.045 | Qwen Outcome | common_correct | drop | 279 | +7.00 [+4.35, +9.60] | +3.05 [+1.45, +4.60] | +3.95 [+2.00, +5.96] | +1.74 [-1.23, +4.78] |
| Qwen Obs 0.045 | Qwen Outcome | common_correct | flip | 279 | +5.02 [+0.00, +10.04] | +4.84 [+2.33, +7.35] | +0.18 [-3.94, +4.30] | -1.08 [-6.09, +3.94] |
| Qwen Obs 0.045 | Qwen Outcome | all_eligible | drop | 395 | +4.98 [+2.61, +7.35] | +1.80 [+0.41, +3.21] | +3.19 [+1.41, +4.91] | +1.13 [-1.40, +3.68] |
| Qwen Obs 0.045 | Qwen Outcome | all_eligible | flip | 395 | +5.32 [+0.76, +9.87] | +4.81 [+2.66, +6.96] | +0.51 [-3.17, +4.30] | -2.53 [-6.84, +2.03] |
| Qwen Obs 0.045 | Qwen Outcome | concordant | drop | 137 | +5.00 [+2.13, +7.66] | +2.29 [+0.77, +3.84] | +2.71 [+0.36, +4.89] | +3.10 [+0.01, +6.06] |
| Qwen Obs 0.045 | Qwen Outcome | concordant | flip | 137 | +2.19 [-2.92, +7.30] | +2.19 [+0.00, +4.38] | +0.00 [-4.38, +4.38] | +4.38 [+0.00, +8.76] |
| Qwen Obs 0.045 | Qwen S-only ontology | common_correct | drop | 274 | +10.27 [+7.75, +12.71] | +2.67 [+1.40, +3.94] | +7.60 [+5.46, +9.70] | -3.42 [-5.76, -1.16] |
| Qwen Obs 0.045 | Qwen S-only ontology | common_correct | flip | 274 | +6.57 [+1.46, +11.31] | +1.28 [-0.55, +3.10] | +5.29 [+0.91, +9.67] | -1.82 [-5.84, +2.19] |
| Qwen Obs 0.045 | Qwen S-only ontology | all_eligible | drop | 395 | +6.58 [+4.29, +8.85] | +1.22 [+0.21, +2.27] | +5.36 [+3.39, +7.27] | -1.74 [-3.62, +0.09] |
| Qwen Obs 0.045 | Qwen S-only ontology | all_eligible | flip | 395 | +5.82 [+1.52, +10.13] | +1.39 [-0.25, +3.16] | +4.43 [+0.63, +8.23] | -1.77 [-5.06, +1.77] |
| Qwen Obs 0.045 | Qwen S-only ontology | concordant | drop | 161 | +7.43 [+4.93, +9.89] | +1.37 [+0.36, +2.44] | +6.06 [+3.76, +8.37] | -2.14 [-4.27, -0.19] |
| Qwen Obs 0.045 | Qwen S-only ontology | concordant | flip | 161 | +4.97 [+0.00, +9.94] | +1.24 [+0.00, +2.80] | +3.73 [-1.24, +8.70] | +0.00 [-3.11, +3.11] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma Obs 0.015 | MedGemma S-only | common_correct | drop | 251 | -0.34 [-1.41, +0.64] | -2.00 [-5.07, +1.08] | +0.68 [-0.65, +2.02] | +5.39 [+2.80, +8.01] | +1.66 [-1.58, +4.88] | -4.71 [-7.70, -1.78] |
| MedGemma Obs 0.015 | MedGemma S-only | common_correct | flip | 251 | +0.80 [-1.20, +2.79] | +11.55 [+6.77, +16.33] | +1.20 [-1.59, +3.98] | +7.57 [+3.19, +11.95] | -10.76 [-15.94, -5.58] | -6.37 [-11.55, -1.20] |
| MedGemma Obs 0.015 | MedGemma S-only | all_eligible | drop | 395 | -0.77 [-1.84, +0.18] | -2.49 [-4.89, -0.11] | +0.58 [-0.39, +1.59] | +4.02 [+1.98, +6.09] | +1.72 [-0.92, +4.29] | -3.44 [-5.67, -1.20] |
| MedGemma Obs 0.015 | MedGemma S-only | all_eligible | flip | 395 | +1.01 [-0.76, +2.78] | +10.13 [+6.58, +13.92] | +0.76 [-1.27, +3.04] | +6.33 [+3.04, +9.62] | -9.11 [-13.16, -5.06] | -5.57 [-9.62, -1.52] |
| MedGemma Obs 0.015 | MedGemma S-only | concordant | drop | 164 | -0.62 [-1.86, +0.51] | -3.22 [-7.42, +0.92] | +0.01 [-1.44, +1.39] | +5.87 [+2.25, +9.38] | +2.60 [-1.73, +6.98] | -5.86 [-9.66, -2.05] |
| MedGemma Obs 0.015 | MedGemma S-only | concordant | flip | 164 | +1.83 [+0.00, +4.27] | +13.41 [+7.32, +19.51] | +1.83 [-0.61, +4.27] | +9.15 [+3.05, +15.24] | -11.59 [-18.29, -4.88] | -7.32 [-14.02, -0.61] |
| MedGemma Obs 0.015 | MedGemma Outcome | common_correct | drop | 242 | -0.10 [-1.30, +1.09] | +1.59 [-1.63, +4.90] | -1.53 [-3.17, +0.00] | -3.34 [-5.71, -0.98] | -1.69 [-5.15, +1.76] | +1.82 [-1.02, +4.55] |
| MedGemma Obs 0.015 | MedGemma Outcome | common_correct | flip | 242 | +0.83 [-1.24, +2.89] | +7.44 [+3.31, +11.98] | -1.24 [-3.72, +1.24] | -3.31 [-7.02, +0.41] | -6.61 [-11.57, -2.07] | +2.07 [-2.07, +6.20] |
| MedGemma Obs 0.015 | MedGemma Outcome | all_eligible | drop | 395 | -0.77 [-1.84, +0.18] | +0.33 [-2.07, +2.67] | -0.81 [-1.90, +0.19] | -2.14 [-4.11, -0.19] | -1.10 [-3.64, +1.41] | +1.33 [-0.86, +3.50] |
| MedGemma Obs 0.015 | MedGemma Outcome | all_eligible | flip | 395 | +1.01 [-0.76, +2.78] | +6.84 [+3.54, +10.13] | -0.76 [-2.53, +1.01] | -0.76 [-3.80, +2.28] | -5.82 [-9.62, -2.03] | +0.00 [-3.54, +3.54] |
| MedGemma Obs 0.015 | MedGemma Outcome | concordant | drop | 124 | +0.49 [+0.16, +0.98] | +0.39 [-4.86, +5.68] | +0.16 [-0.15, +0.48] | -4.61 [-8.03, -1.39] | +0.10 [-5.21, +5.35] | +4.78 [+1.54, +8.24] |
| MedGemma Obs 0.015 | MedGemma Outcome | concordant | flip | 124 | +0.00 [+0.00, +0.00] | +8.06 [+0.81, +15.32] | +0.81 [+0.00, +2.42] | -4.03 [-9.68, +0.81] | -8.06 [-15.32, -0.81] | +4.84 [-0.81, +10.48] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | common_correct | drop | 248 | -0.34 [-1.43, +0.65] | -1.41 [-4.60, +1.81] | -0.48 [-1.53, +0.49] | -0.67 [-3.90, +2.65] | +1.07 [-2.33, +4.46] | +0.19 [-3.30, +3.60] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | common_correct | flip | 248 | +1.21 [-0.40, +3.23] | +14.52 [+9.68, +19.35] | +1.61 [-0.40, +3.63] | +14.11 [+9.27, +18.96] | -13.31 [-18.55, -8.06] | -12.50 [-17.74, -6.85] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | all_eligible | drop | 395 | -0.77 [-1.84, +0.18] | -2.55 [-5.02, -0.13] | -0.85 [-1.91, +0.08] | -1.91 [-4.38, +0.57] | +1.79 [-0.94, +4.45] | +1.06 [-1.69, +3.70] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | all_eligible | flip | 395 | +1.01 [-0.76, +2.78] | +13.16 [+9.62, +16.96] | +1.52 [+0.00, +3.29] | +11.90 [+8.10, +15.70] | -12.15 [-16.20, -8.10] | -10.38 [-14.43, -6.33] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | concordant | drop | 176 | -0.79 [-1.86, +0.10] | -2.11 [-6.20, +1.87] | -0.79 [-1.86, +0.10] | -0.87 [-5.08, +3.34] | +1.32 [-2.73, +5.53] | +0.08 [-4.22, +4.39] |
| MedGemma Obs 0.015 | MedGemma S-only ontology | concordant | flip | 176 | +1.70 [+0.00, +3.98] | +15.91 [+9.66, +22.73] | +1.70 [+0.00, +3.98] | +15.91 [+9.66, +22.73] | -14.20 [-21.02, -7.39] | -14.20 [-21.59, -7.39] |
| MedGemma Obs 0.005 | MedGemma S-only | common_correct | drop | 257 | +1.43 [-0.36, +3.27] | +5.01 [+2.57, +7.52] | +0.74 [-0.90, +2.43] | +5.25 [+2.81, +7.79] | -3.58 [-6.64, -0.51] | -4.51 [-7.46, -1.53] |
| MedGemma Obs 0.005 | MedGemma S-only | common_correct | flip | 257 | +1.17 [-1.17, +3.50] | +7.39 [+2.72, +12.06] | +0.78 [-1.56, +3.11] | +7.78 [+3.50, +12.45] | -6.23 [-11.28, -1.17] | -7.00 [-12.06, -1.95] |
| MedGemma Obs 0.005 | MedGemma S-only | all_eligible | drop | 395 | +1.05 [-0.19, +2.35] | +3.41 [+1.28, +5.57] | +0.48 [-0.68, +1.70] | +4.02 [+1.98, +6.09] | -2.36 [-4.86, +0.14] | -3.53 [-5.94, -1.11] |
| MedGemma Obs 0.005 | MedGemma S-only | all_eligible | flip | 395 | +1.52 [-0.25, +3.54] | +7.09 [+3.54, +10.63] | +1.52 [-0.25, +3.29] | +6.33 [+3.04, +9.62] | -5.57 [-9.37, -1.77] | -4.81 [-8.61, -1.01] |
| MedGemma Obs 0.005 | MedGemma S-only | concordant | drop | 176 | +0.96 [-1.33, +3.33] | +5.76 [+2.44, +8.96] | +0.26 [-1.86, +2.40] | +5.64 [+2.34, +8.92] | -4.80 [-8.71, -0.88] | -5.38 [-9.27, -1.45] |
| MedGemma Obs 0.005 | MedGemma S-only | concordant | flip | 176 | +1.14 [-1.70, +3.98] | +8.52 [+2.84, +14.20] | +0.57 [-2.27, +3.41] | +9.09 [+3.41, +15.34] | -7.39 [-13.64, -1.14] | -8.52 [-14.77, -2.27] |
| MedGemma Obs 0.005 | MedGemma Outcome | common_correct | drop | 258 | +1.43 [-0.40, +3.26] | +6.05 [+3.31, +8.69] | +0.70 [-1.52, +2.91] | -3.23 [-5.45, -1.13] | -4.62 [-7.78, -1.32] | +3.92 [+0.89, +7.01] |
| MedGemma Obs 0.005 | MedGemma Outcome | common_correct | flip | 258 | +1.16 [-1.16, +3.49] | +2.33 [-1.94, +6.59] | +1.16 [-1.55, +3.88] | -3.49 [-6.98, +0.00] | -1.16 [-6.20, +3.49] | +4.65 [+0.39, +8.91] |
| MedGemma Obs 0.005 | MedGemma Outcome | all_eligible | drop | 395 | +1.05 [-0.19, +2.35] | +4.09 [+1.90, +6.31] | -0.02 [-1.58, +1.55] | -2.14 [-4.11, -0.19] | -3.04 [-5.59, -0.46] | +2.12 [-0.42, +4.66] |
| MedGemma Obs 0.005 | MedGemma Outcome | all_eligible | flip | 395 | +1.52 [-0.25, +3.54] | +1.77 [-1.27, +4.81] | +1.77 [-0.51, +4.05] | -0.76 [-3.80, +2.28] | -0.25 [-3.80, +3.29] | +2.53 [-1.27, +6.33] |
| MedGemma Obs 0.005 | MedGemma Outcome | concordant | drop | 135 | +1.23 [-0.11, +2.78] | +8.07 [+4.16, +11.96] | -0.60 [-2.62, +1.32] | -5.19 [-8.43, -2.19] | -6.84 [-10.98, -2.66] | +4.59 [+1.04, +8.41] |
| MedGemma Obs 0.005 | MedGemma Outcome | concordant | flip | 135 | -0.74 [-3.70, +1.48] | +2.22 [-3.70, +8.15] | -0.74 [-2.96, +1.48] | -3.70 [-8.89, +0.74] | -2.96 [-9.63, +3.70] | +2.96 [-2.22, +8.15] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | common_correct | drop | 258 | +1.54 [-0.32, +3.39] | +5.39 [+2.82, +8.00] | -0.80 [-2.01, +0.30] | -0.73 [-3.90, +2.38] | -3.85 [-7.02, -0.68] | -0.07 [-3.35, +3.26] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | common_correct | flip | 258 | +1.16 [-1.16, +3.49] | +9.69 [+5.43, +13.95] | +0.78 [-1.16, +2.71] | +14.73 [+10.08, +19.77] | -8.53 [-13.57, -3.49] | -13.95 [-18.99, -8.53] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | all_eligible | drop | 395 | +1.05 [-0.19, +2.35] | +3.51 [+1.40, +5.66] | -1.23 [-2.34, -0.27] | -1.91 [-4.38, +0.57] | -2.46 [-4.95, +0.00] | +0.68 [-2.06, +3.35] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | all_eligible | flip | 395 | +1.52 [-0.25, +3.54] | +8.35 [+5.06, +11.65] | +0.51 [-1.01, +2.03] | +11.90 [+8.10, +15.70] | -6.84 [-10.63, -3.04] | -11.39 [-15.44, -7.34] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | concordant | drop | 162 | -0.06 [-2.18, +2.06] | +6.11 [+2.73, +9.68] | -1.01 [-2.66, +0.65] | -0.54 [-5.00, +3.94] | -6.17 [-10.37, -2.12] | -0.46 [-5.19, +4.18] |
| MedGemma Obs 0.005 | MedGemma S-only ontology | concordant | flip | 162 | +0.00 [-3.09, +2.47] | +12.35 [+6.79, +17.90] | +0.00 [-2.47, +2.47] | +19.14 [+12.35, +26.54] | -12.35 [-18.52, -6.17] | -19.14 [-26.54, -11.73] |
| Qwen Obs 0.045 | Qwen S-only | common_correct | drop | 281 | +7.24 [+5.85, +8.53] | +2.31 [-0.08, +4.74] | -0.77 [-2.29, +0.76] | +11.18 [+8.04, +14.38] | +4.93 [+2.24, +7.53] | -11.95 [-15.49, -8.54] |
| Qwen Obs 0.045 | Qwen S-only | common_correct | flip | 281 | +5.34 [+1.78, +8.54] | +4.27 [+0.71, +7.83] | +1.78 [-0.71, +4.27] | +8.54 [+3.91, +13.17] | +1.07 [-3.91, +6.05] | -6.76 [-12.10, -1.78] |
| Qwen Obs 0.045 | Qwen S-only | all_eligible | drop | 395 | +4.87 [+3.47, +6.30] | +0.60 [-1.51, +2.68] | -1.31 [-2.56, -0.07] | +5.79 [+3.23, +8.45] | +4.28 [+1.97, +6.55] | -7.10 [-9.97, -4.37] |
| Qwen Obs 0.045 | Qwen S-only | all_eligible | flip | 395 | +4.30 [+1.52, +7.09] | +3.29 [+0.00, +6.58] | +1.77 [-0.51, +4.05] | +8.10 [+4.05, +12.15] | +1.01 [-3.29, +5.32] | -6.33 [-10.89, -1.52] |
| Qwen Obs 0.045 | Qwen S-only | concordant | drop | 8 | +15.16 [+15.05, +15.26] | +4.65 [-10.90, +21.22] | +15.15 [+15.04, +15.26] | -6.47 [-23.50, +14.20] | +10.51 [-6.07, +26.06] | +21.62 [+0.96, +38.54] |
| Qwen Obs 0.045 | Qwen S-only | concordant | flip | 8 | +0.00 [-25.00, +25.00] | +0.00 [-25.00, +25.00] | +0.00 [-25.00, +25.00] | -25.00 [-37.50, +0.00] | +0.00 [-37.50, +37.50] | +25.00 [-12.50, +62.50] |
| Qwen Obs 0.045 | Qwen Outcome | common_correct | drop | 279 | +6.95 [+5.63, +8.27] | +2.13 [-0.12, +4.35] | +3.03 [+1.84, +4.29] | -0.05 [-2.34, +2.33] | +4.82 [+2.35, +7.35] | +3.08 [+0.55, +5.58] |
| Qwen Obs 0.045 | Qwen Outcome | common_correct | flip | 279 | +5.02 [+1.79, +8.24] | +5.38 [+1.79, +9.32] | +0.72 [-2.15, +3.58] | +0.00 [-3.58, +3.58] | -0.36 [-5.38, +4.66] | +0.72 [-3.94, +5.38] |
| Qwen Obs 0.045 | Qwen Outcome | all_eligible | drop | 395 | +4.87 [+3.47, +6.30] | +1.12 [-0.84, +3.11] | +2.51 [+1.46, +3.60] | -0.11 [-2.09, +1.87] | +3.75 [+1.56, +5.92] | +2.62 [+0.53, +4.72] |
| Qwen Obs 0.045 | Qwen Outcome | all_eligible | flip | 395 | +4.30 [+1.52, +7.09] | +5.06 [+1.52, +8.86] | +0.76 [-1.52, +3.04] | -1.01 [-4.56, +2.53] | -0.76 [-5.32, +3.80] | +1.77 [-2.53, +6.08] |
| Qwen Obs 0.045 | Qwen Outcome | concordant | drop | 137 | +6.39 [+5.33, +7.36] | +2.13 [-0.17, +4.77] | +2.55 [+1.26, +3.89] | +1.39 [-1.09, +4.16] | +4.26 [+1.61, +6.65] | +1.16 [-1.83, +3.95] |
| Qwen Obs 0.045 | Qwen Outcome | concordant | flip | 137 | +5.84 [+2.19, +9.49] | +3.65 [+0.73, +7.30] | +1.46 [-1.46, +4.38] | +3.65 [+0.00, +7.30] | +2.19 [-2.92, +7.30] | -2.19 [-7.30, +2.92] |
| Qwen Obs 0.045 | Qwen S-only ontology | common_correct | drop | 274 | +7.44 [+6.05, +8.77] | +1.55 [-0.51, +3.66] | +6.48 [+5.07, +7.83] | -2.82 [-5.05, -0.62] | +5.89 [+3.44, +8.24] | +9.31 [+6.89, +11.65] |
| Qwen Obs 0.045 | Qwen S-only ontology | common_correct | flip | 274 | +5.47 [+1.82, +8.76] | +1.09 [-2.19, +4.38] | +5.11 [+1.82, +8.39] | -1.09 [-4.74, +2.55] | +4.38 [-0.36, +9.12] | +6.20 [+1.46, +10.95] |
| Qwen Obs 0.045 | Qwen S-only ontology | all_eligible | drop | 395 | +4.87 [+3.47, +6.30] | +0.38 [-1.36, +2.13] | +4.52 [+3.09, +5.91] | -1.71 [-3.54, +0.12] | +4.49 [+2.35, +6.61] | +6.23 [+4.01, +8.37] |
| Qwen Obs 0.045 | Qwen S-only ontology | all_eligible | flip | 395 | +4.30 [+1.52, +7.09] | +0.76 [-2.28, +3.80] | +3.80 [+1.27, +6.33] | -1.52 [-4.56, +1.52] | +3.54 [-0.76, +7.85] | +5.32 [+1.27, +9.37] |
| Qwen Obs 0.045 | Qwen S-only ontology | concordant | drop | 161 | +5.19 [+4.04, +6.05] | +0.19 [-2.26, +2.75] | +4.89 [+4.19, +5.56] | -2.24 [-4.57, +0.02] | +4.99 [+2.28, +7.60] | +7.13 [+4.77, +9.53] |
| Qwen Obs 0.045 | Qwen S-only ontology | concordant | flip | 161 | +4.97 [+1.86, +8.07] | +1.24 [-2.48, +4.97] | +3.73 [+0.00, +7.45] | +0.00 [-3.73, +3.73] | +3.73 [-1.24, +8.70] | +3.73 [-1.24, +8.70] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma Obs 0.015 | MedGemma S-only | drop | 251 | -5.72 [-8.56, -2.93] | -5.72 [-8.56, -2.93] | +0.00 | includes zero |
| MedGemma Obs 0.015 | MedGemma S-only | flip | 251 | -6.77 [-11.55, -1.99] | -6.77 [-11.55, -1.99] | +0.00 | below zero |
| MedGemma Obs 0.015 | MedGemma Outcome | drop | 242 | +3.25 [+0.58, +5.92] | +3.25 [+0.58, +5.92] | +0.00 | includes zero |
| MedGemma Obs 0.015 | MedGemma Outcome | flip | 242 | +4.13 [+0.41, +8.26] | +4.13 [+0.41, +8.26] | +0.00 | includes zero |
| MedGemma Obs 0.015 | MedGemma S-only ontology | drop | 248 | +0.33 [-3.17, +3.73] | +0.33 [-3.17, +3.73] | +0.00 | includes zero |
| MedGemma Obs 0.015 | MedGemma S-only ontology | flip | 248 | -12.90 [-18.15, -7.66] | -12.90 [-18.15, -7.66] | +0.00 | below zero |
| MedGemma Obs 0.005 | MedGemma S-only | drop | 257 | -3.82 [-6.83, -0.70] | -3.82 [-6.83, -0.70] | +0.00 | below zero |
| MedGemma Obs 0.005 | MedGemma S-only | flip | 257 | -6.61 [-11.67, -1.56] | -6.61 [-11.67, -1.56] | +0.00 | below zero |
| MedGemma Obs 0.005 | MedGemma Outcome | drop | 258 | +4.65 [+1.90, +7.60] | +4.65 [+1.90, +7.60] | +0.00 | includes zero |
| MedGemma Obs 0.005 | MedGemma Outcome | flip | 258 | +4.65 [+0.39, +8.91] | +4.65 [+0.39, +8.91] | +0.00 | includes zero |
| MedGemma Obs 0.005 | MedGemma S-only ontology | drop | 258 | +2.27 [-1.24, +5.96] | +2.27 [-1.24, +5.96] | +0.00 | includes zero |
| MedGemma Obs 0.005 | MedGemma S-only ontology | flip | 258 | -13.57 [-18.99, -8.14] | -13.57 [-18.99, -8.14] | +0.00 | below zero |
| Qwen Obs 0.045 | Qwen S-only | drop | 281 | -3.95 [-7.41, -0.58] | -3.94 [-7.40, -0.56] | +0.01 | below zero |
| Qwen Obs 0.045 | Qwen S-only | flip | 281 | -3.20 [-8.90, +2.49] | -3.20 [-8.90, +2.49] | +0.00 | includes zero |
| Qwen Obs 0.045 | Qwen Outcome | drop | 279 | +7.00 [+4.35, +9.60] | +7.00 [+4.35, +9.60] | +0.00 | above zero |
| Qwen Obs 0.045 | Qwen Outcome | flip | 279 | +5.02 [+0.00, +10.04] | +5.02 [+0.00, +10.04] | +0.00 | includes zero |
| Qwen Obs 0.045 | Qwen S-only ontology | drop | 274 | +10.27 [+7.75, +12.71] | +10.27 [+7.75, +12.71] | +0.00 | above zero |
| Qwen Obs 0.045 | Qwen S-only ontology | flip | 274 | +6.57 [+1.46, +11.31] | +6.57 [+1.46, +11.31] | +0.00 | above zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen Obs 0.045 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen S-only | 395 | 1185 | 0 | 0 | 0 | 0.2500038146972656 |
| Qwen Outcome | 395 | 1185 | 0 | 0 | 0 | 0.3745718002319336 |
| Qwen S-only ontology | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Obs 0.015 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Obs 0.005 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma S-only ontology | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only ontology | 0.000 / 0.00 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen Direct 0.045 | 0.045 / 0.00 | 3 | 0 | 7 | 286 | 1.3355 | 258 | 927 | 0.6532 | 2.3468 |
| Qwen Obs 0.045 | 0.045 / 0.00 | 2 | 0 | 3 | 305 | 0.8811 | 163 | 1022 | 0.4127 | 2.5873 |
| MedGemma S-only ontology | 0.000 / 0.00 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma Direct 0.015 | 0.015 / 0.00 | 3 | 0 | 5 | 339 | 0.8134 | 203 | 982 | 0.5139 | 2.4861 |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 3 | 0 | 6 | 279 | 1.3577 | 188 | 997 | 0.4759 | 2.5241 |
| MedGemma Obs 0.005 | 0.005 / 0.00 | 4 | 0 | 9 | 277 | 1.5749 | 202 | 983 | 0.5114 | 2.4886 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen S-only ontology | 0.000 / 0.00 | 190/664 (28.61%) | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen Direct 0.045 | 0.045 / 0.00 | 190/773 (24.58%) | 1185 | 80.00 [77.64, 82.19] | 70.93 [65.27, 76.28] | 82.52 [80.11, 84.97] | 35.95 [31.14, 40.51] |
| Qwen Obs 0.045 | 0.045 / 0.00 | 190/807 (23.54%) | 1185 | 77.72 [75.36, 80.00] | 76.07 [69.37, 82.47] | 77.98 [75.48, 80.48] | 15.19 [12.15, 18.23] |
| MedGemma S-only ontology | 0.000 / 0.00 | 271/958 (28.29%) | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma Direct 0.015 | 0.015 / 0.00 | 269/930 (28.92%) | 1185 | 83.29 [81.01, 85.49] | 58.13 [51.43, 64.79] | 88.49 [86.37, 90.55] | 0.00 [0.00, 0.00] |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 271/1052 (25.76%) | 1185 | 82.87 [80.68, 84.98] | 59.04 [52.17, 65.97] | 87.36 [85.21, 89.46] | 23.29 [19.24, 27.59] |
| MedGemma Obs 0.005 | 0.005 / 0.00 | 272/996 (27.31%) | 904 | 86.62 [84.27, 88.85] | 60.42 [52.26, 68.38] | 91.58 [89.45, 93.65] | 25.82 [21.77, 29.87] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. The calibration recipe is frozen within each backbone.

### Decoder and source comparisons with all three controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen Obs 0.045 | 0.045 / 0.00 | Qwen S-only | 281 | -3.51 [-5.91, -1.18] | -0.43 [-2.42, +1.59] | -2.85 [-6.94, +0.89] | -0.36 [-3.74, +3.02] |
| Qwen Obs 0.045 | 0.045 / 0.00 | Qwen Outcome | 279 | +3.95 [+2.00, +5.96] | +3.05 [+1.45, +4.60] | +0.18 [-3.94, +4.30] | +4.84 [+2.33, +7.35] |
| Qwen Obs 0.045 | 0.045 / 0.00 | Qwen S-only ontology | 274 | +7.60 [+5.46, +9.70] | +2.67 [+1.40, +3.94] | +5.29 [+0.91, +9.67] | +1.28 [-0.55, +3.10] |
| MedGemma Obs 0.015 | 0.015 / 0.00 | MedGemma S-only | 251 | -1.52 [-4.21, +1.08] | -4.20 [-5.79, -2.67] | -8.57 [-12.75, -4.18] | +1.79 [-1.00, +4.58] |
| MedGemma Obs 0.015 | 0.015 / 0.00 | MedGemma Outcome | 242 | +0.07 [-2.28, +2.43] | +3.18 [+1.02, +5.38] | -2.27 [-5.37, +0.83] | +6.40 [+3.10, +9.71] |
| MedGemma Obs 0.015 | 0.015 / 0.00 | MedGemma S-only ontology | 248 | +0.63 [-2.75, +3.96] | -0.30 [-0.93, +0.21] | -12.90 [-18.15, -7.66] | +0.00 [-0.81, +0.81] |
| MedGemma Obs 0.005 | 0.005 / 0.00 | MedGemma S-only | 257 | -4.05 [-6.96, -1.11] | +0.23 [-0.54, +1.06] | -6.61 [-11.67, -1.75] | +0.00 [-1.17, +1.17] |
| MedGemma Obs 0.005 | 0.005 / 0.00 | MedGemma Outcome | 258 | -0.35 [-2.63, +2.07] | +5.00 [+2.90, +7.22] | +1.74 [-1.55, +5.04] | +2.91 [-0.19, +6.20] |
| MedGemma Obs 0.005 | 0.005 / 0.00 | MedGemma S-only ontology | 258 | -1.96 [-4.80, +0.88] | +4.23 [+2.78, +5.81] | -11.24 [-15.50, -6.98] | -2.33 [-4.84, +0.19] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The historical control source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 216 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 8.327e-17. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. This experiment includes a single fixed training seed.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence b5f58f418b3d4bf52fbfe40d42a660ffc7d61deefcc650bac30b80174b720f6d. Independent calculation db3dd57b56547a47ddcf17c0dd64466f7807350f29ae129e10aeb363d7e211d8. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | 1ca24fbaa95177157471d9dfd411419d9e94a2dde624eaa729b0d352800a00f2 |
| assignments.json | 8026428ce00af471478365ebf2dbfb8cdf2c72a33bb60c94c42f20cc3ea5b2b5 |
| design.json | cae24c9b986bbd19f99cfe4ecb5d548044d935dcf711efca01f9832b435d14fb |
| text.json | 39cbdb25a7bc73bdcb548c8fe78bec03037d8c245244584517180534311e11e1 |
| grid.json | 33b15e8a90a5788893f4310c32e1d0071fd222433bc72daa45da070f8903ef48 |
| visual.json | b58f959db94dfbe44836ca860485f08353a44d9db705c90c86e0c0586fa9b4d8 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_cfbind_obs_g005_v3 | 062a39e7baf69d0e6cbf55c82f01f720bb24009e6d88aa8e3b5c2bacf7d1af4d | fa630a5d1c2770aeb7bc6aad0a4f057caf0158c1e0ebd5a6277ace56af22f342 |
| mg4_cfbind_obs_g015_v3 | 8b0cf45fdabac41f269fe7b925653b120a53c729b2b5e3084f9c29e15e3b4a3a | 6d22972ef9af64211a5f072f35b1b74fb6914f6969480875d63d9448a4adc711 |
| q9_cfbind_obs_g045_v3 | f341d065574d32975d34f8a16724f9c483d0f8c4bf9655922cb8c2aa3110506d | af972830fc33d6318d75cc71af7e9fbb7cf609c728f4431761a084e4ec590186 |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_cfbind_obs_g005_v3 | 42251271d2cae8e9eb2bf81d62a907f19b24e786a34fbd84ddb471704ef66fbb | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_cfbind_obs_g015_v3 | a3696c86b90008c14d3898b6de3232da62a0ceffb7a5bedbc7002c1854832035 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_ont_v2 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_v1 | cd32dd11232e93faa1ad863570302b8e1606bea5e452a023fe14bd93041f4314 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_cfbind_obs_g045_v3 | cea0b2dc80b3133c1248cb2627f452d1673cb679ab3078da197c2581fafa88b4 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_ont_v2 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_v1 | 3ce4a66a76d2494ba93ae03a488c290f7e71805edc730b1a04e43d9e0e7691bf | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | e509f4712010cf3c3b99af8386ca8d9a9c45cf4f1f1a3206e1764a3d2a89bc91 |
| replay_effects | 9f485d7e8c78bbc9e3a12bba675e695569cc9d16fdecf4ffe01966f2b6baa775 |
| signed_effects | 10f6424825b2ae9263cfb241878f4e8754344aa5b21c5ac911d9de8dc5e4fb6d |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | common_correct | All | 251 | -1.52 [-4.21, 1.08] | -4.20 [-5.79, -2.67] | -5.72 [-8.56, -2.93] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | common_correct | Absent injection | 221 | -2.37 [-5.37, 0.64] | -4.69 [-6.42, -3.00] | -7.05 [-10.11, -3.93] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | common_correct | Present erasure | 6 | 13.37 [2.26, 25.68] | -0.17 [-7.19, 6.69] | 13.20 [2.60, 25.50] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | common_correct | Mixed | 24 | 2.53 [-1.14, 6.39] | -0.71 [-5.05, 2.97] | 1.82 [-3.50, 7.41] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | all_eligible | All | 395 | -0.86 [-2.92, 1.17] | -3.93 [-5.32, -2.60] | -4.78 [-7.12, -2.43] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | all_eligible | Absent injection | 346 | -1.55 [-3.84, 0.70] | -4.40 [-5.88, -2.94] | -5.95 [-8.43, -3.45] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | all_eligible | Present erasure | 10 | 10.11 [2.30, 19.21] | 3.01 [-2.72, 8.67] | 13.13 [2.94, 23.76] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | all_eligible | Mixed | 39 | 2.47 [0.09, 5.03] | -1.54 [-4.52, 1.16] | 0.94 [-2.37, 4.47] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | concordant | All | 164 | -1.63 [-5.13, 1.92] | -4.86 [-6.97, -2.84] | -6.49 [-10.25, -2.67] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | concordant | Absent injection | 159 | -2.25 [-5.75, 1.36] | -4.82 [-6.84, -2.90] | -7.07 [-10.79, -3.25] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | concordant | Present erasure | 3 | 22.34 [0.30, 37.09] | -4.79 [-14.37, 0.00] | 17.55 [0.30, 37.09] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_v1 | concordant | Mixed | 2 | 11.52 [11.52, 11.52] | -8.17 [-8.17, -8.17] | 3.35 [3.35, 3.35] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | common_correct | All | 242 | 0.07 [-2.28, 2.43] | 3.18 [1.02, 5.38] | 3.25 [0.58, 5.92] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | common_correct | Absent injection | 199 | 1.16 [-1.41, 3.71] | 2.93 [0.78, 5.15] | 4.09 [1.39, 6.93] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | common_correct | Present erasure | 7 | 1.92 [-6.63, 10.61] | 10.39 [3.27, 17.25] | 12.31 [2.20, 24.72] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | common_correct | Mixed | 36 | -6.34 [-11.83, -0.45] | 3.19 [-3.79, 11.13] | -3.15 [-11.35, 5.06] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.11 [-1.68, 1.93] | 1.26 [-0.33, 2.85] | 1.37 [-0.84, 3.59] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 323 | 0.91 [-1.16, 2.93] | 1.02 [-0.66, 2.66] | 1.92 [-0.45, 4.31] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 8 | 0.86 [-6.62, 8.47] | 8.42 [2.19, 14.42] | 9.28 [0.44, 20.14] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | all_eligible | Mixed | 64 | -3.98 [-7.46, -0.49] | 1.58 [-2.87, 6.62] | -2.40 [-8.21, 3.46] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | concordant | All | 124 | 2.44 [-0.63, 5.58] | 2.66 [-0.37, 5.81] | 5.10 [1.86, 8.57] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | concordant | Absent injection | 123 | 2.29 [-0.86, 5.53] | 2.50 [-0.57, 5.69] | 4.79 [1.51, 8.21] |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | concordant | Present erasure | 1 | 20.83 | 22.64 | 43.47 |
| mg4_cfbind_obs_g015_v3 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | common_correct | All | 248 | 0.63 [-2.75, 3.96] | -0.30 [-0.93, 0.21] | 0.33 [-3.17, 3.73] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | common_correct | Absent injection | 238 | 0.32 [-3.16, 3.83] | -0.45 [-1.08, 0.05] | -0.13 [-3.72, 3.40] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | 3.15 [0.02, 9.20] | 0.08 [0.00, 0.24] | 3.23 [0.02, 9.20] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | common_correct | Mixed | 5 | 12.70 [3.19, 23.87] | 6.51 [3.22, 11.27] | 19.21 [6.41, 28.91] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 1.42 [-1.26, 4.03] | -0.28 [-0.77, 0.14] | 1.15 [-1.59, 3.77] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 382 | 1.26 [-1.54, 3.99] | -0.37 [-0.86, 0.04] | 0.89 [-1.93, 3.66] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 7 | 2.22 [-0.05, 6.62] | 0.09 [0.00, 0.20] | 2.31 [0.01, 6.68] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | all_eligible | Mixed | 6 | 10.58 [2.17, 19.89] | 5.44 [0.53, 10.34] | 16.02 [4.44, 27.59] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | concordant | All | 176 | 0.70 [-3.40, 4.92] | -0.62 [-1.47, 0.04] | 0.08 [-4.22, 4.39] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | concordant | Absent injection | 175 | 0.62 [-3.54, 4.86] | -0.62 [-1.48, 0.04] | -0.01 [-4.35, 4.39] |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | 15.31 | 0.00 | 15.31 |
| mg4_cfbind_obs_g015_v3 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | common_correct | All | 257 | -4.05 [-6.96, -1.11] | 0.23 [-0.54, 1.06] | -3.82 [-6.83, -0.70] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | common_correct | Absent injection | 215 | -6.11 [-9.38, -2.88] | 0.18 [-0.72, 1.14] | -5.93 [-9.44, -2.50] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | common_correct | Present erasure | 24 | 10.18 [1.42, 21.22] | 0.52 [0.00, 1.53] | 10.70 [1.68, 21.76] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | common_correct | Mixed | 18 | 1.64 [-2.79, 5.97] | 0.42 [-1.79, 2.95] | 2.06 [-3.87, 8.23] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | all_eligible | All | 395 | -2.95 [-5.32, -0.60] | -0.02 [-0.66, 0.64] | -2.97 [-5.42, -0.55] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | all_eligible | Absent injection | 323 | -4.78 [-7.48, -2.10] | -0.25 [-1.01, 0.54] | -5.03 [-7.77, -2.23] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | all_eligible | Present erasure | 44 | 8.43 [2.37, 15.53] | 0.18 [-0.21, 0.81] | 8.61 [2.50, 15.74] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | all_eligible | Mixed | 28 | 0.31 [-3.64, 4.28] | 2.31 [-0.21, 4.98] | 2.62 [-1.65, 7.38] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | concordant | All | 176 | -5.09 [-8.85, -1.32] | 0.41 [-0.66, 1.60] | -4.68 [-8.73, -0.67] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | concordant | Absent injection | 163 | -7.00 [-10.83, -3.31] | 0.37 [-0.75, 1.63] | -6.63 [-10.75, -2.58] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | concordant | Present erasure | 13 | 18.92 [3.66, 37.41] | 0.89 [0.00, 2.67] | 19.81 [3.66, 38.48] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | common_correct | All | 258 | -0.35 [-2.63, 2.07] | 5.00 [2.90, 7.22] | 4.65 [1.90, 7.60] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | common_correct | Absent injection | 196 | -1.19 [-3.61, 1.22] | 6.15 [4.19, 8.27] | 4.96 [2.26, 7.77] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | common_correct | Present erasure | 23 | 1.93 [-8.43, 12.80] | 5.60 [-7.11, 18.90] | 7.53 [-2.78, 19.98] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | 2.52 [-4.83, 10.02] | -1.14 [-6.95, 5.04] | 1.38 [-9.13, 12.14] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | all_eligible | All | 395 | -0.46 [-2.42, 1.47] | 3.64 [2.04, 5.31] | 3.19 [0.85, 5.60] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 292 | -0.84 [-3.00, 1.32] | 4.18 [2.67, 5.71] | 3.34 [0.91, 5.80] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 34 | -0.68 [-8.40, 7.42] | 7.25 [-2.66, 17.34] | 6.56 [-1.36, 15.81] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | all_eligible | Mixed | 69 | 1.28 [-3.15, 6.03] | -0.40 [-3.98, 3.44] | 0.87 [-5.60, 7.70] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | concordant | All | 135 | -1.13 [-3.83, 1.84] | 7.55 [4.89, 10.39] | 6.42 [3.17, 10.01] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | concordant | Absent injection | 129 | -0.92 [-3.49, 1.83] | 6.88 [4.42, 9.52] | 5.96 [2.83, 9.33] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | concordant | Present erasure | 6 | -5.57 [-18.97, 2.20] | 21.92 [1.22, 52.78] | 16.35 [-3.38, 50.20] |
| mg4_cfbind_obs_g005_v3 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | common_correct | All | 258 | -1.96 [-4.80, 0.88] | 4.23 [2.78, 5.81] | 2.27 [-1.24, 5.96] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | common_correct | Absent injection | 216 | -3.02 [-6.34, 0.23] | 3.92 [2.29, 5.65] | 0.90 [-3.30, 4.97] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | 3.01 [-0.01, 9.05] | 5.47 [-0.00, 16.40] | 8.48 [-0.02, 25.45] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | common_correct | Mixed | 37 | 3.58 [-1.05, 8.63] | 5.82 [2.23, 10.04] | 9.40 [2.90, 17.24] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | all_eligible | All | 395 | -0.89 [-3.21, 1.35] | 3.85 [2.64, 5.11] | 2.96 [0.17, 5.68] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 325 | -1.84 [-4.46, 0.86] | 3.82 [2.47, 5.28] | 1.98 [-1.15, 5.30] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 7 | 2.15 [-0.01, 6.46] | 3.90 [-0.00, 11.71] | 6.05 [-0.01, 18.18] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | all_eligible | Mixed | 63 | 3.66 [0.18, 7.43] | 4.00 [1.66, 6.65] | 7.66 [3.22, 12.94] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | concordant | All | 162 | -3.32 [-7.35, 0.52] | 3.80 [1.95, 5.78] | 0.48 [-4.51, 5.36] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | concordant | Absent injection | 159 | -3.47 [-7.54, 0.53] | 3.70 [1.83, 5.69] | 0.23 [-4.78, 5.16] |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | 15.08 | 27.33 | 42.41 |
| mg4_cfbind_obs_g005_v3 | mg4_sonly_ont_v2 | concordant | Mixed | 2 | -0.00 [-0.00, -0.00] | -0.12 [-0.12, -0.12] | -0.12 [-0.12, -0.12] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | common_correct | All | 281 | -3.51 [-5.91, -1.18] | -0.43 [-2.42, 1.59] | -3.94 [-7.40, -0.56] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | common_correct | Absent injection | 10 | 6.40 [-7.48, 19.45] | 7.33 [2.88, 13.26] | 13.73 [-0.53, 27.60] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | common_correct | Present erasure | 40 | 16.86 [11.14, 22.39] | 19.29 [14.40, 24.06] | 36.15 [30.40, 41.63] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | common_correct | Mixed | 231 | -7.47 [-10.04, -5.04] | -4.18 [-6.53, -1.89] | -11.65 [-15.48, -7.80] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | all_eligible | All | 395 | -1.41 [-3.39, 0.48] | 0.50 [-1.34, 2.30] | -0.91 [-3.89, 1.94] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | all_eligible | Absent injection | 19 | 6.13 [-2.09, 13.88] | 0.33 [-5.86, 6.07] | 6.46 [-3.45, 16.50] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | all_eligible | Present erasure | 53 | 12.02 [6.81, 16.80] | 11.96 [7.02, 16.63] | 23.98 [17.61, 29.85] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | all_eligible | Mixed | 323 | -4.06 [-6.18, -1.97] | -1.38 [-3.37, 0.57] | -5.43 [-8.65, -2.33] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | concordant | All | 8 | 16.06 [-2.10, 30.24] | 5.56 [-0.01, 12.51] | 21.62 [0.96, 38.54] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | concordant | Absent injection | 6 | 1.74 [-21.91, 20.63] | 7.42 [-0.01, 16.69] | 9.15 [-18.42, 32.13] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | concordant | Present erasure | 2 | 59.04 [57.05, 61.04] | 0.00 [0.00, 0.00] | 59.04 [57.05, 61.04] |
| q9_cfbind_obs_g045_v3 | q9_sonly_v1 | concordant | Mixed | 0 | — | — | — |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | common_correct | All | 279 | 3.95 [2.00, 5.96] | 3.05 [1.45, 4.60] | 7.00 [4.35, 9.60] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | -0.49 [-2.78, 1.75] | 1.79 [0.46, 3.19] | 1.30 [-1.51, 4.08] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | common_correct | Present erasure | 42 | 24.70 [18.79, 30.11] | 13.06 [9.20, 17.30] | 37.76 [31.22, 44.00] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | common_correct | Mixed | 78 | 1.83 [-2.25, 5.94] | 0.24 [-3.98, 4.36] | 2.07 [-3.48, 7.73] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | all_eligible | All | 395 | 3.19 [1.41, 4.91] | 1.80 [0.41, 3.21] | 4.98 [2.61, 7.35] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | all_eligible | Absent injection | 218 | -0.42 [-2.53, 1.61] | 0.61 [-0.56, 1.85] | 0.18 [-2.39, 2.67] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | all_eligible | Present erasure | 54 | 18.37 [13.38, 22.91] | 8.48 [4.76, 12.38] | 26.85 [20.61, 32.78] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | all_eligible | Mixed | 123 | 2.92 [-0.11, 6.07] | 0.96 [-2.28, 4.15] | 3.89 [-0.26, 8.13] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | concordant | All | 137 | 2.71 [0.36, 4.89] | 2.29 [0.77, 3.84] | 5.00 [2.13, 7.66] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | concordant | Absent injection | 118 | -1.91 [-4.48, 0.34] | 0.65 [-0.92, 2.32] | -1.26 [-4.43, 1.63] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | concordant | Present erasure | 16 | 35.38 [29.02, 41.85] | 14.92 [9.83, 19.69] | 50.30 [45.19, 55.32] |
| q9_cfbind_obs_g045_v3 | q9_outcome_acl_v2 | concordant | Mixed | 3 | 10.35 [2.89, 17.82] | -0.75 [-1.16, -0.34] | 9.60 [2.54, 16.65] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | common_correct | All | 274 | 7.60 [5.46, 9.70] | 2.67 [1.40, 3.94] | 10.27 [7.75, 12.71] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | common_correct | Absent injection | 204 | 2.61 [0.24, 4.87] | 2.03 [1.24, 2.89] | 4.64 [2.15, 7.04] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | common_correct | Present erasure | 39 | 36.56 [30.19, 43.19] | 4.44 [1.53, 7.98] | 41.00 [34.19, 48.04] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | common_correct | Mixed | 31 | 3.99 [-1.06, 9.09] | 4.63 [-3.66, 13.03] | 8.62 [-2.20, 19.38] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | all_eligible | All | 395 | 5.36 [3.39, 7.27] | 1.22 [0.21, 2.27] | 6.58 [4.29, 8.85] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | all_eligible | Absent injection | 282 | 1.84 [-0.25, 3.92] | 0.95 [0.18, 1.80] | 2.79 [0.59, 5.05] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | all_eligible | Present erasure | 50 | 26.94 [20.86, 32.79] | 3.24 [1.01, 6.11] | 30.18 [23.70, 36.46] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | all_eligible | Mixed | 63 | 3.99 [0.56, 7.48] | 0.81 [-3.76, 5.49] | 4.80 [-1.06, 10.77] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | concordant | All | 161 | 6.06 [3.76, 8.37] | 1.37 [0.36, 2.44] | 7.43 [4.93, 9.89] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | concordant | Absent injection | 144 | 1.15 [-1.16, 3.45] | 1.46 [0.59, 2.48] | 2.61 [0.25, 5.00] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | concordant | Present erasure | 16 | 49.70 [45.02, 54.62] | 2.92 [0.00, 6.89] | 52.62 [47.46, 57.60] |
| q9_cfbind_obs_g045_v3 | q9_sonly_ont_v2 | concordant | Mixed | 1 | 15.49 | -36.60 | -21.12 |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_cfbind_obs_g005_v3 | all_text | All | 395 | 25.82 [21.77, 29.87] |
| mg4_cfbind_obs_g005_v3 | all_text | Absent | 325 | 29.23 [24.62, 34.15] |
| mg4_cfbind_obs_g005_v3 | all_text | Present | 70 | 10.00 [4.29, 17.14] |
| mg4_cfbind_obs_g005_v3 | all_text | Unassigned | 0 | — |
| mg4_cfbind_obs_g005_v3 | correct_text | All | 272 | 23.16 [18.38, 27.94] |
| mg4_cfbind_obs_g005_v3 | correct_text | Absent | 224 | 25.45 [20.09, 31.25] |
| mg4_cfbind_obs_g005_v3 | correct_text | Present | 48 | 12.50 [4.17, 20.83] |
| mg4_cfbind_obs_g005_v3 | correct_text | Unassigned | 0 | — |
| mg4_cfbind_obs_g015_v3 | all_text | All | 395 | 23.29 [19.24, 27.59] |
| mg4_cfbind_obs_g015_v3 | all_text | Absent | 382 | 22.51 [18.59, 26.44] |
| mg4_cfbind_obs_g015_v3 | all_text | Present | 13 | 46.15 [23.08, 69.23] |
| mg4_cfbind_obs_g015_v3 | all_text | Unassigned | 0 | — |
| mg4_cfbind_obs_g015_v3 | correct_text | All | 268 | 23.88 [19.40, 28.36] |
| mg4_cfbind_obs_g015_v3 | correct_text | Absent | 258 | 22.48 [17.83, 27.13] |
| mg4_cfbind_obs_g015_v3 | correct_text | Present | 10 | 60.00 [40.00, 70.00] |
| mg4_cfbind_obs_g015_v3 | correct_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| mg4_outcome_acl_v2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| mg4_outcome_acl_v2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| mg4_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| mg4_outcome_acl_v2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| mg4_outcome_acl_v2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| mg4_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | all_text | All | 395 | 35.70 [31.14, 40.25] |
| mg4_sonly_ont_v2 | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| mg4_sonly_ont_v2 | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| mg4_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| mg4_sonly_ont_v2 | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| mg4_sonly_ont_v2 | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| mg4_sonly_ont_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_v1 | all_text | All | 395 | 38.99 [34.43, 43.54] |
| mg4_sonly_v1 | all_text | Absent | 349 | 43.55 [38.68, 48.71] |
| mg4_sonly_v1 | all_text | Present | 46 | 4.35 [0.00, 10.87] |
| mg4_sonly_v1 | all_text | Unassigned | 0 | — |
| mg4_sonly_v1 | correct_text | All | 276 | 42.03 [36.59, 47.10] |
| mg4_sonly_v1 | correct_text | Absent | 249 | 46.18 [40.56, 51.81] |
| mg4_sonly_v1 | correct_text | Present | 27 | 3.70 [0.00, 11.11] |
| mg4_sonly_v1 | correct_text | Unassigned | 0 | — |
| q9_cfbind_obs_g045_v3 | all_text | All | 395 | 15.19 [12.15, 18.23] |
| q9_cfbind_obs_g045_v3 | all_text | Absent | 341 | 5.28 [3.23, 7.62] |
| q9_cfbind_obs_g045_v3 | all_text | Present | 54 | 77.78 [70.37, 85.19] |
| q9_cfbind_obs_g045_v3 | all_text | Unassigned | 0 | — |
| q9_cfbind_obs_g045_v3 | correct_text | All | 293 | 16.38 [13.99, 18.43] |
| q9_cfbind_obs_g045_v3 | correct_text | Absent | 250 | 5.20 [3.20, 7.20] |
| q9_cfbind_obs_g045_v3 | correct_text | Present | 43 | 81.40 [81.40, 81.40] |
| q9_cfbind_obs_g045_v3 | correct_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | all_text | All | 395 | 17.97 [14.43, 21.77] |
| q9_outcome_acl_v2 | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| q9_outcome_acl_v2 | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| q9_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| q9_outcome_acl_v2 | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| q9_outcome_acl_v2 | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| q9_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | all_text | All | 395 | 49.87 [45.32, 54.68] |
| q9_sonly_ont_v2 | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| q9_sonly_ont_v2 | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| q9_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| q9_sonly_ont_v2 | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| q9_sonly_ont_v2 | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| q9_sonly_ont_v2 | correct_text | Unassigned | 0 | — |
| q9_sonly_v1 | all_text | All | 395 | 15.19 [11.65, 18.73] |
| q9_sonly_v1 | all_text | Absent | 20 | 20.00 [5.00, 35.00] |
| q9_sonly_v1 | all_text | Present | 375 | 14.93 [11.47, 18.67] |
| q9_sonly_v1 | all_text | Unassigned | 0 | — |
| q9_sonly_v1 | correct_text | All | 303 | 13.86 [10.23, 17.82] |
| q9_sonly_v1 | correct_text | Absent | 11 | 9.09 [9.09, 9.09] |
| q9_sonly_v1 | correct_text | Present | 292 | 14.04 [10.27, 18.15] |
| q9_sonly_v1 | correct_text | Unassigned | 0 | — |
