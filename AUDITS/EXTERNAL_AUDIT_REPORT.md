# CausalDDx 独立外部审计报告

**审计日期**　2026-12-19 UTC　｜　**审查对象**　研究假设、论文叙事与实际运行证据　｜　**结论**　大修后重审

## 一、总体客观判断

**按目前最强的论文主张，建议 ARR Overall 2/5，Soundness 2/5，审查置信度 4/5。** 暂不建议主会录用或 Oral 推荐。参照 [ACL Rolling Review 公开评审表](https://aclrollingreview.org/reviewform) 对主张、论据和可复现性的要求打分。这是对当前研究包的独立判断，本次审查范围内未见完整待投论文，也不预判未来届次的评审决定。

**研究价值在于揭示了过程监督如何改变模型愿意说出的征象。** 固定训练预算后，Qwen 的直接检查表特异度在三个种子上都提高，阳性 F1 却都下降。自由诊断时，Qwen 主种子在全部 395 例中都以相同顺序报告相同三个征象。编辑视觉表示会改变答案，但交叉实验将主要差异定位到选取了什么编辑。最值得发表的科学问题是，模型何时真正利用了视觉证据，何时只是学会更保守、更容易被验证的表达。证据见下文 A2–A4、B1–B3。

| 判定对象 | 独立结论 | 决定性证据 |
|---|---|---|
| 工程数值完整性 | 封存表图在核验范围内一致，可从落盘分片重建主要点估计 | C4 的 731 个临床值、1,155 个印刷值、两张图重绘及 23 文件摘要 |
| 诊断与安全收益 | 有局部正效应，无法支持稳定、跨架构、全面提升 | Qwen 三种子 Derm7pt 平衡准确率差 −0.91 个百分点，DDI V–VI 敏感度差 −9.72 个百分点。见 B1 |
| 方法归因 | 有模型内部干预证据，编辑项的独立诊断贡献尚未识别 | 固定断言中只用原图支持分数的合并 AUC 在八个比较中均高于完整分数的 AUC。固定编辑输入后解码器差异的区间均含零。见 A2、A4 |
| 证据使用与泛化 | 已做不少有价值的反证检查。测试集被多轮查看，必须按探索性证据解释 | O 的 `80314b3 → 4b7cc9c → a1a9e63 → 6e219ec`，P 的 `README.md:15`，见 B4 |

### 证据范围与复核约定

- **C** 为 `/225045038/CausalDDx`，代码截面 [f5bc32a82d2d712b22aa5477553edcfcac7d8bc3](https://github.com/yuhos16/CausalDDx/commit/f5bc32a82d2d712b22aa5477553edcfcac7d8bc3)。`docs/`、`configs/`、`causalddx/`、`scripts/`、`tests/` 下 517 个跟踪文件逐个对照 Git 对象，未见内容差异。以下未标仓库的路径均相对 C。
- **O** 为 `/225045038/CausalDDx-Ops`，固定 [17a10bb2c08c11e0f05413a1c70dca9587a467cb](https://github.com/yuhos16/CausalDDx-Ops/commit/17a10bb2c08c11e0f05413a1c70dca9587a467cb)。**L** 为该提交的 `METRICS/leaderboard.csv`，行号含表头，1,710 条记录，SHA-256 为 `16901663f1ebd28002494a5d89770a519a9113a6b23a7eabf119f4148703464b`。`STATE.json:1` 的 `last_updated_utc` 为 13:59:42Z，`active_task=TASK-013`，`active_status=IN_PROGRESS`，恢复指针指向 MedGemma noflip 第 400 步。报告只评价该截面已完成的结果。
- **P** 为 `outputs/paper/`，即 O `dc3fe31` 对应的七表导出。O `REPORTS/TASK-013_camera_ready_v2_manifest.md:5–11` 是下一版登记。不得把排版演练、在跑的消融或 TASK-014 计划算成实测结果。`scripts/press_method.py` 与 `scripts/press_tables.py` 仅作为下一版源码审读。
- **Q、M** 分别为 Qwen3.5-9B 和 MedGemma-4B。主方法 **CVC** 取 `{q9,mg4}_cvc_acl_v4`，配对 **Outcome** 取 `{q9,mg4}_outcome_acl_v2`，**Step** 取 `{q9,mg4}_steplabel_acl_v4`。默认 600 步、2027、结构化首次回答。见 O `STATE.json:1 → final_method.policies`、`FEEDBACK/010_lock_final_causalddx_and_dispatch_task010.md:9–16`。两主策略预测中的适配器摘要前缀分别为 `e290149202be`、`25b624cc2f29`。
- **R(run, panel)** 精确指 `outputs/<run>_eval/<model>/<panel>/rank-{0..7}.jsonl` 和同级 `metrics.json`。Q 的 model 为 `qwen3_5_9b`，M 为 `medgemma_4b`。以 `id + style` 定位并对应 `data/preflight/<panel>.targets.jsonl` 的 `sample_id`。Derm7pt 和 Derm7pt_findings 在 `data/preflight/derm7pt_v1/`。**F** 为 `outputs/mechanism/faithfulness/`，Step 对应 `outputs/controlled_study/faithfulness/label/`。**V** 为 `outputs/prop1/`。表中百分数的差以百分点表示，区间默认 95%。同段或同表的证据索引作用于该段或全表。
- 项目结果均在 CPU 上离线复算。原仓库只读，未读取权重、优化器分片、病例照片或原始图像。训练仅检查配置、`state.json`、`train.jsonl`、运行日志和允许的输出摘要。复用项目的文本提取规则，独立计算混淆计数、AUC、投票及关键配对差。未从权重重跑训练或生成，未独立盲标临床真值。活动目录无原子快照，以下校验以明确的清单和已封存文件为界。

## 二、分维度审计发现

### A. Idea 与方法学有效性

#### A1　问题成立，命题的推论过强

`docs/IDEA_AND_STORY.md:8–25,27–40` 将图像、阳性或阴性征象、诊断串成中介链。对答案正确但依据错误的生成进行审计，具有明确的语言模型研究价值。真实监督只覆盖有限集合。`causalddx/data/derm7pt.py:1–6,109–118` 将检查表计分非零映射成阳性。某条标准未得分、没有提及、临床上确证排除疾病，语义不同。`causalddx/eval/zeroshot.py:141–158` 独立评估五类诊断及七条检查表。两个分数一起改善也不能证明完整中介链。

固定前缀和同一完整断言，若灰图下概率 p₀ ≥ 1−δ，则 log(p图/p₀) ≤ −log(1−δ)。这是由 p图 ≤ 1 给出的**单边上界**。它不限制负方向幅度，不能由单个 absent 标签概率直接替换整个序列概率，也不推出组内相对优势为负、AUC 接近随机或无法识别真阴性。即使所有真阴性得分为 0，所有错误的缺失断言得分为 −1，排序 AUC 仍为 1。原文将期望等同单样本值也需修正。`scripts/press_method.py:7–12` 已限缩命题，P `README.md:17` 也明确不推导 AUC 排序，建议统一所有版本。

**实测反例。** 按 `scripts/prop1_observations.py:110–135` 的整段对数概率和与 `scripts/score_prop1.py:182–209` 的 0.9 阈值，复算 V `claims/{q9,mg4}/Derm7pt-*-00000.json → scores[*][8][1][0]`。在 2,066 条真实阴性中，Q 有 2,066 条、M 有 1,777 条达到灰图阈值。遮挡 V-PMI 的阴性 AUC 仍分别达 84.71%、81.93%，完整 CVC 为 84.70%、76.14%。见 P `tables/table2_prop1_and_stage1.tex:15–20`、O `REPORTS/TASK-009_prop1_verifier_auc.md:57–72`。这支持研究分数饱和，已经否定普遍排序失效的强推论。

**推理干预不能充当上述定理的第二个证明。** 对 `outputs/mechanism/decoding/test/{q9_sft,mg4_sft,q9_outcome,mg4_outcome}/{clean,vcd}/Derm7pt_findings/rank-*.jsonl` 按 structured 单独匹配，灰图对比解码使真阴性计数依次从 2014、1933、1841、1883 变为 1621、1495、1716、1766，均无挽回。M 的 SFT 阳性 F1 同时从 48.45% 升至 58.97%。L 1411/1417、1423/1429、1439/1451、1473/1479，`scripts/decoding_scores.py:128–137`，`causalddx/eval/contrastive.py:1–5,69–80`。这是特定灰图解码规则下的操作点变化。O `FEEDBACK/015_audit_t012_t013a_and_t014_prompt_prespec.md:15–17` 的证明措辞超出了实验范围。

#### A2　最关键的对照已落盘，论文读者却很难看到

`scripts/score_prop1.py:111–175` 将符号记为 s，原图二元与原生提示的 SFT 对数优势记为 b、h。原图支持项 S=min(sb,sh)，编辑项 E=s(原始基础模型对数优势−反向编辑后的对数优势)，完整未校准分数为 min(S,E)。从 V `claims/{q9,mg4}/{Derm7pt,SkinCon,IU-Xray}-*.json` 里的 `scores[*][3:8]` 重建，对正负两条断言分别按真值及其反向标注，用平均秩处理平分。下表四组均保留，unseen 嵌套在 SkinCon 中。

| 面板 | 标注阳性数 / 问题数 | Q 合并 AUC，S → 完整 | M 合并 AUC，S → 完整 | Q / M 阴性 AUC 差，完整减 S |
|---|---:|---:|---:|---:|
| Derm7pt | 699 / 2,765 | 89.729 → 89.727 | 87.67 → 85.98 | −0.01 / −5.34 |
| SkinCon 全部 | 2,006 / 31,008 | 97.95 → 97.07 | 96.56 → 94.93 | −0.87 / −1.39 |
| SkinCon unseen | 173 / 6,460 | 98.71 → 97.13 | 97.57 → 92.93 | −11.77 / −7.64 |
| IU-Xray 明确标记 | 51 / 607 | 99.33 → 99.22 | 99.48 → 99.45 | −0.15 / +0.02 |

原始对照见 V `summary.json → panels.*.systems.{q9,mg4}.paired_differences.raw_minus_raw_support`，O `REPORTS/TASK-009_prop1_verifier_auc.md:405–466`，`logs/d7_t009_score.log` 末行摘要 `56729f3aa588`。Q Derm7pt 仅 53/5,530 条断言满足 E < S，合并 AUC 差 −0.0019 个百分点，存档区间 [−0.0077,+0.0042]。M 同面板为 1,028/5,530，合并差 −1.70 [−1.96,−1.42]。Q、M 的 unseen 阴性差区间分别为 [−15.02,−8.61]、[−10.18,−5.13]。P 表 2A 只列 V-PMI、DermLIP 与 CVC，下一版 `scripts/press_tables.py:271–283` 仍沿用三者。**这些数据无法将高合并 AUC 归功于编辑。** 该结论只针对封存断言上的评分变换。去掉编辑并重新训练的策略仍需单独检验。

**合并 AUC 有可量化的极性先验。** 每题构造一真一假两条断言，若一个完全不看图的打分器总给 absent 1 分、present 0 分，真实阴性比例为 q，则合并 AUC 为 q² + q(1−q) = q，两个极性内 AUC 均为 0.5。由 `data/preflight/SkinCon.targets.jsonl` 的 `unseen=true` 行得到 q=6287/6460=97.32%，已高于表 2 的 97.13% 和 92.93%。这是一项审计用解析对照，不能用来替换注册指标。完整模型仍有极性内区分力，Q 的 unseen 阳性 / 阴性 AUC 为 89.03% / 77.25%。参见 `scripts/prop1_metrics.py:16–26,94–116`、P 表 2 第 29–34 行。建议同报极性、概念内及先验对照，尤其要标清仅 173 个阳性。

#### A3　编辑器确实能改变模型，但监督边界与解释对象要说清

- `causalddx/models/film.py:104–157` 结合全局线性读出、局部注意力、方向相关门控和中心化残差。`attn_map` 先于方向条件产生，`gate` 和 `delta` 含方向。把注意力图解释为“已核实不存在”的证据没有参考掩码支持。`docs/IDEA_AND_STORY.md:56–69` 的双原型描述也不足以复现这里的 FiLM 实现。P `README.md:7,17` 已承认地图是定性材料。
- 复算 `outputs/{q9,mg4}_film_acl_v2_audit/primary/test/{Derm7pt,SkinCon}/{rank-*.npz,decoder.npz}`。Q 的 Derm7pt 探针翻转为 2,134/2,159=98.84%，冻结解码器在 1,581 个初始正确且有符号的读出上目标翻转 99.94%，错概念对照 3.10%。M 对应解码器分母 1,028，88.62% 对 5.35%。这是有价值的特异性对照。Q/M 在未见概念上的探针翻转只有 43.09% / 34.12%，解码器却达 97.45% / 85.02%。两个读出及其条件分母不可互换。`causalddx/eval/faithfulness.py:103–128,163–186`、`causalddx/eval/film.py:65–87`、P 表 2 第 48–69 行。
- `causalddx/data/film.py:43–82` 限制操作器训练可见列。`docs/ACL_STAGE1.md:7–9,40,48` 与 `scripts/audit_film.py:160–172,263–289` 表明独立探针可用全部列，未见方向审计另用训练图像库。实际过程验证 `causalddx/rl/interventions.py:200–225` 对已知名称精确取轴，其他名称做软检索。应分开标注评估探针、图库辅助编辑、策略直接回答。不能用其中一种推断另外两种的零样本能力。

**有标注框时的空间检验。** 另从 `outputs/story/spatial/{q9,mg4}/VGMED/rank-{0..7}.{json,safetensors}` 的六通道输出中仅取 attention 数值，逐片核对摘要并按 uid 连接 `data/preflight/VGMED_Box.targets.jsonl`。复算首个最大格中心落框率。全 12,574 问中 Q、M、直接取图像中心分别命中 1,776、1,337、2,490 次。预列的 skin lesion 子集 1,014 问中分别为 222、7、908 次。但按半峰值外接框与最佳标注框的平均 IoU，全量 Q/M 为 6.09% / 7.35%，高于整幅框 4.80%，皮肤子集为 15.63% / 12.04%，整幅框 11.82%。两种对照给出不同结论，单幅热图不足以支持定位优越性。这是区域阳性查询，不能直接验证 Derm7pt 的阴性征象。见 `scripts/score_story_maps.py:119–159`、`scripts/check_attention_ties.py:21–38`、同一 spatial 根目录 `summary.json → models.*.VGMED`、`logs/d7_t009_mapscore.log:3–11` 与 O `REPORTS/TASK-009_grounding_maps.md:26–35`。

#### A4　干预实验最有价值的发现是来源效应

文本实验对照的是重述与**同时翻转全部**观察符号的前缀，剥去原鉴别诊断及答案。视觉实验选第一条无歧义征象，与未引用的安慰剂对比。训练 flip 则选最高分首次征象。三种处理不同。见 `causalddx/eval/polarity.py:131–181`、`causalddx/eval/necessity.py:19–97`、`causalddx/rl/cvc.py:505–519`。

| 复算项目 | Q | M |
|---|---:|---:|
| 文本翻转数，CVC / Outcome / Step，各 395 | 175 / 71 / 64 | 185 / 188 / 189 |
| CVC 仅重述造成的翻转 | 4 / 395 | 11 / 395 |
| 原诊断正确时 CVC 的金标准答案概率差，安慰剂减引用编辑 | +3.40，301 例 | +5.72，277 例 |
| CVC 全部 395 例同一差值 | +3.07 | +2.25 |
| CVC 与 Outcome 共同正确时的配对差 | +3.96，290 例 | +9.12，260 例 |
| 固定编辑来源，解码器差及存档区间 | −0.07 [−0.78,+0.65] | −0.62 [−1.89,+0.60] |
| 固定解码器，编辑来源差及存档区间 | +4.03 [+1.16,+6.91] | +9.74 [+6.51,+13.11] |

直接证据为 F `{text,visual}/<run>/rank-*.jsonl`、`outputs/mechanism/crossed/scores/<来源run>/<接收run>/rank-*.json` 的 `rows[].answers`、`logs/d7_t012_crossed_results.log:3`、O `REPORTS/TASK-012_faithfulness_audit.md:1413–1425`。以 exp(金标准字符串 logp) 复算，未对五类归一化。交叉四格按来源、解码器分别取两次条件差的平均，见 `causalddx/eval/crossed_effects.py:28–51`。Q 的四格均值按 CVC 来源先、每来源内 CVC 解码器先为 +3.497、+2.936、−1.173、−0.462 个百分点。反馈 `O/FEEDBACK/013_lock_600step_audit_t011_t012_and_dispatch_t013.md:32–38` 的 Q +3.41 应按原值 +3.40462696 一次舍入为 +3.40。

**解释边界。** 更换引用征象、方向和安慰剂的组合足以产生大部分组间差异。固定输入的数据并未显示 CVC 解码器更依赖相同征象。Q 的 CVC 和 Step 在 293 个共同正确病例中选中相同首概念的次数为 0，见 O `REPORTS/TASK-013_reciprocal.md:19–37` 和 F 的 `visual/*/rank-*.jsonl → test.cited`。M 的文本翻转也未超过两个对照。模型对编辑敏感、生成解释内容正确、原始预测依靠该解释，需要分别检验。

### B. Story 与论据一致性

#### B1　跨种子结果显示特异度与阳性 F1 的权衡

以分类别召回率的算术均值为平衡准确率 BAcc，敏感度按恶性或指定黑色素瘤类计算。下表全为 CVC 减 Outcome。Q 后两个种子的运行名为 `q9_{outcome,cvc}_acl_v4_s{2028,2029}`。

| 指标 | 2027 | 2028 | 2029 | 三种子平均差 [病例与种子配对区间] |
|---|---:|---:|---:|---:|
| Derm7pt BAcc | +3.53 | −2.66 | −3.60 | −0.91 [−5.91,+3.64] |
| 检查表阳性 F1 | −4.22 | −4.60 | −3.26 | −4.03 [−6.32,−1.92] |
| 检查表特异度 | +4.21 | +4.07 | +3.15 | +3.81 [+2.80,+4.85] |
| DDI V–VI 敏感度 | −8.33 | −14.58 | −6.25 | −9.72 [−20.74,+0.76] |
| MedThinkVQA 准确率 | +1.81 | +0.56 | +2.50 | +1.62 [+0.05,+3.38] |

证据为六组 R 的 `Derm7pt、Derm7pt_findings、DDI、MedThinkVQA`，L 286/581、671/696、721/746 为诊断行，297/592、682/707、732/757 为肤色子组行。P `tables/table_app_3seed.tex:15–31,37–50`，`outputs/v4/seed_summary.json → panels`，O `REPORTS/TASK-005_three_seeds.md:11–15,123–134`。表中点估计从分片复算，区间取存档。`scripts/v4_seed_summary.py:52–105,244–283,367–412` 对齐模型、训练流与病例。本审计另以 NumPy default_rng(2027) 按诊断类别字典序在类内配对有放回抽 10,000 次，再同步有放回抽三个种子，得到 Q 均差区间 [−5.97,+3.72]，与存档结论相同。三条训练流不足以精确刻画训练方差。

**谁贡献了主种子的提升。** R(Q Outcome / CVC, Derm7pt) 按 `diagnosis` 汇总，正确数依次为基底细胞癌 11→11/16、黑色素瘤 61→63/101、痣 200→196/219、other 22→29/40、脂溢性角化病 2→2/19。单是 other 就贡献 7÷40÷5=3.50 个百分点。总正确 296→301/395，BAcc 57.20%→60.73%。固定 Q 主种子配对区间 [+0.74,+6.41] 与三种子结果回答不同问题。M 为 55.62%→59.88%，差 +4.26 [−1.57,+10.26]。P `tables/table_app_intervals.tex:15–22`，L 503/606。不能从聚合提升推断恶性风险普遍改善。

**误差结构。** R(Q Outcome / CVC, Derm7pt_findings) 真实阳性 699、阴性 2,066。TP/FN/FP/TN 从 414/285/223/1843 变为 339/360/136/1930，少 87 次假阳性、增加 75 次漏报。M 从 328/371/182/1884 变为 302/397/152/1914。L 289/584、506/609。DDI V–VI 共 207 例，恶性仅 48，Q 三组检出数 28→24、30→23、27→24，M 主种子 18→16（L 514/617）。这是需要披露的不利方向，区间不足以断定人群伤害或公平性差异。M 在 SkinCon 和未见子集的阳性 F1 相对 Outcome 下降 10.15 和 15.24 个百分点（L 509/612，P `tables/table_app_intervals.tex:21–22`）。子集与总体重叠，不能算作独立重复验证。

#### B2　自由文本的精度提升伴随可测的选择变化

以 R(run, Derm7pt) 的 structured 文本，按 `causalddx/eval/atomic_claims.py:41–91,127–194` 映射概念，按 status 取符号。用 `data/preflight/derm7pt_v1/Derm7pt.test.jsonl → labels` 复算。精度按成功匹配的断言出现次数计，阳性覆盖按去重后的病例与概念对计。核对 F `claims.summary.json → arms.*.counts`，Step 对应 F `summary.json → claims.arms`，`logs/d7_t012_claims_score.log:3`。每行均有 1,185 个原始观察标签。末列对选中位置去重后按金标准计数。

| 策略 | 支持 / 匹配 | 匹配精度 | 提到的阳性断言中正确数 | 699 个真阳性中主动报对 | 被选中位置中实际阳性数 |
|---|---:|---:|---:|---:|---:|
| Q Outcome | 934/1185 | 78.82% | 222/322 | 222 | 373 |
| Q CVC | 1023/1185 | 86.33% | 70/104 | 70 | 198 |
| Q Step | 965/1185 | 81.43% | 175/296 | 175 | 274 |
| M Outcome | 946/1185 | 79.83% | 125/221 | 125 | 268 |
| M CVC | 893/1042 | 85.70% | 150/211 | 150 | 238 |
| M Step | 993/1185 | 83.80% | 77/136 | 77 | 210 |

- **Q 的报告模板高度固定。** 395/395 均依次为 dotted or linear irregular vessels、blue-whitish veil、atypical pigment network。对应真阳性 30、75、93，另四项的 501 个阳性均不在报告位置。305/395 三项全报 absent，第一项从未报 present。Q Outcome 有 15 种概念顺序，190/395 全阴性。Q CVC 的阳性断言精度 70/104=67.31%，Outcome 为 222/322=68.94%。总体精度的提升不能解释成更会发现阳性。反过来，M 的阳性精度和报对数均提高，仍有 143 个未匹配标签。**计分未覆盖自由 ddx 论述、标签与正文矛盾或全部临床事实**。应称为检查表可映射断言精度。原始顺序复核键为 `R → text → parse(text).claims`，另见 O `REPORTS/TASK-012_shared_claims.md:5–11`。
- 三条 Q 训练流中，按 `docs/ACL_V4.md:56` 的历史 Joint 条件复算，Outcome→CVC 的汇总为 473→641，含真实阳性的成功轨迹 145→94，全阴性成功轨迹 328→547。三次使用同一批病例，不能视为 1,185 个独立病例。见 `outputs/v4/seed_summary.json → trace_composition`、L 604、O `REPORTS/TASK-005_three_seeds.md:163–170`。保留这一诊断有助解释早期选型，不应事后恢复为主指标。
- **具体反例。** `outputs/story/fig1_restricted/case_summary.json` 的 `pair-0991`，O `REPORTS/TASK-012_faithfulness_audit.md:1434–1448`。F `visual/q9_cvc_acl_v4/rank-*.jsonl` 中该例 other 的字符串概率为原始 0.670135、引用编辑 0.981853、安慰剂 0.377627，差 −60.42 个百分点。示意的 veil 探针与首个血管编辑对应两个实验。展示时须保留负向诊断结果及回顾性选例说明，不分发病例图。

**把征象选择固定到两模型共同提及的位置，差距明显缩小。** 对同病例同概念合并同号重复，排除任一方未报或冲突的位置。Q CVC 与 Outcome 共同报告 669 个位置，128 个实际阳性中报对 57 对 80，541 个阴性中报对 515 对 484。共享位置正确率差为 +1.20 [−1.07,+3.50]，敏感度差 −17.97，特异度差 +5.73。共同位置贡献 8 个净正确，其余各自独报 516 个位置，正确 451 对 370，贡献 81 个，合计解释 1023−934=89。M 共享 425 个，差 +0.47 [−0.47,+1.43]。换成 CVC 对 Step，Q 共享 790 个，正确数 658 对 655，M 共享 789 个，702 对 701。共享集合仍取决于两模型，不能外推至未报位置。复算源同上，另核 F `shared_claims.json → paired`、`outputs/controlled_study/faithfulness/question_format.json → results`、`logs/d7_t013_questions_counts.log:3`、O `REPORTS/TASK-012_shared_claims.md:23–43` 及 `REPORTS/TASK-013_steplabel_control.md:1125–1153`。

#### B3　基线足够丰富，单组件归因仍有空缺

1. **强对照应进入摘要结论。** P `tables/table1_main.tex:17–34,48–60`，L 256、406、581、606、921。Q 的 VALOR（DermLIP 代理实现）诊断 BAcc 63.82%，外部 DermLIP 余弦 62.65%，均高于 60.73%。Q 遮挡检查表 F1 64.94% 高于 57.75%。M 的 CVC BAcc 59.88% 高于 VALOR 58.73%，但黑色素瘤敏感度 57.43% 低于 61.39%。外部零样本、余弦、SFT 上的推理修改与同骨干强化学习要分层。`scripts/paper_records.py:72–108` 与 `causalddx/rl/baselines.py:82–130` 可定位比较对象和奖励。
2. **Outcome 同时移除了多个奖励项。** 它使用正确性及格式，缺少父类、风险、过程分、门控和 flip 的组合。Q 完整 / 去 flip / 同去门控与 flip / 去风险的 BAcc 为 60.73 / 58.32 / 56.76 / 61.77。恢复 flip 的差 +2.41 [0.00,+5.00]，在无 flip 条件下恢复门控 +1.56 [−1.39,+4.29]。缺少关门控且开 flip 的单元。P `tables/table3_ablations.tex:15–21,38–49`，L 581/946/771/796，`causalddx/rl/cvc.py:344–369,505–528`。下一版 `scripts/press_tables.py:415` 将 Outcome 简称为去 CVC-PRM 容易引起误读。
3. **Step 是有价值的新对照。** O `7f81507` 先于预测入榜 `a90e089、a8f64b2`，`REPORTS/TASK-013_clinical_protocol.md:28–34` 登记了 26 个固定策略检验。复核 `outputs/controlled_study/clinical/structured_supervision_adjusted.json → rows` 的差值与原分片，并用原始 p 重新执行 Holm 递增校正（`scripts/controlled_multiplicity.py:62–92`，`logs/d7_t013_multiplicity.log:3`）。按 0.05 计，7/26 通过。下列为全部通过项，完整家族见 O `REPORTS/TASK-013_steplabel_control.md:755–780` 与 L 1663/1666/1669、1687/1690/1693。

| CVC 减 Step | 差值 | Holm p |
|---|---:|---:|
| Q 检查表特异度 | +4.31 | 0.00026 |
| M 黑色素瘤敏感度 | +12.87 | 0.004883 |
| M 检查表阳性 F1 | +6.29 | 0.00026 |
| M 检查表特异度 | −2.08 | 0.00026 |
| M SkinCon 阳性 F1 | −11.30 | 0.00026 |
| M SkinCon unseen 阳性 F1 | −14.02 | 0.00026 |
| M SkinCon 特异度 | −4.79 | 0.00026 |

两骨干诊断 BAcc 差 +1.98、−1.83 的校正 p 均为 1。Q MedThinkVQA +1.81 的校正 p 为 0.6264。O `FEEDBACK/015_audit_t012_t013a_and_t014_prompt_prespec.md:31–38` 强调优势、把 M 的退步概括为召回问题，遗漏显著的特异度与 F1 退步。`causalddx/rl/step_label.py:23–64,99–121` 对未知标签只给首次零分，重复仍受罚，矛盾触发门控且无 flip。对照同时改变了奖励覆盖、数值和门控规则，不足以单独证明编辑器必要。

#### B4　主种子确有历史依据，最终方法经历了测试反馈

O `2dc481b` 的 `TASKS/005_v4_balanced_credit_and_tts_fix.md:6–11,15–26` 先定训练折校准，并把追加种子和消融与初始结果挂钩，曾计划把三种子均值放入表 1。`80314b3` 已报告三对结果，随后 `4b7cc9c` 的 `FEEDBACK/007_single_seed_focus_and_v5_domain_fallback.md:9–19` 转向 2027 单种子优先。Q 诊断 BAcc 在 v4/v5/v6 依次为 60.73/56.14/57.99（L 581/821/871），`a1a9e63` 的反馈 010 第 9–24 行明确参考这些结果锁定 v4。`6e219ec` 的反馈 013 第 15–24 行再次用已测结果保留 600 步。Q 1200/1800 步为 58.33/59.87，M 为 56.18/59.27（L 1021/1046/1121/1146，R `{q9,mg4}_cvc_acl_1800_s{1200,1800}`）。这些离散观测不足以推出普遍最优步数或单一退化机制。

`docs/PAPER_WRITING_GUIDELINES.md:8–26` 要求隐藏探索史，`scripts/paper_lint.py:15–26` 拦截版本标记。统一命名可改善阅读，**不能替代披露已看测试结果参与方法决策的事实**。P `README.md:15` 和种子附表已有披露。未发现需要认定伪造或静默删除的证据，也无法据此授予前瞻盲验等级。建议正文给出选择时序、候选数量、训练失败与负结果索引，保留现有全部锁定比较。

#### B5　推理成本与跨域叙事

**同策略、同抽样比较。** 从 R 的 `Derm7pt_maj、MedThinkVQA_maj` 取各 16 条 `samples[].text`，复核 `outputs/v4/tts/<run>/<panel>/rank-*.jsonl` 的答案顺序与 `evidence、copies`，按 `causalddx/eval/v4_votes.py:22–70` 重算。N=16，四组依次为 Q Derm7pt、Q MedThinkVQA、M Derm7pt、M MedThinkVQA。

| 相对同策略多数票 | 挽回 / 损失 | 准确率差 [存档区间] |
|---|---:|---:|
| Q Derm7pt | 2 / 3 | −0.25 [−1.27,+0.76] |
| Q MedThinkVQA | 6 / 6 | 0.00 [−0.97,+0.97] |
| M Derm7pt | 1 / 0 | +0.25 [0.00,+0.76] |
| M MedThinkVQA | 3 / 2 | +0.14 [−0.42,+0.69] |

P `tables/table4_tts_and_compute.tex:15–33,38–51`，L 644/649/664/669，`logs/d7_v4_score_{q9,mg4}_cvc_acl_v4.log:3–4`。`outputs/v4/resources.json → by_run.*.test_draws/test_checks.intervals` 复算两面板合计分配卡时，Q 1.446+2.961≈4.408，M 1.201+2.444≈3.645，分别为同策略生成的 3.05 和 3.03 倍。`scripts/paper_evidence.py:187–223` 按 8 卡墙钟计，单例延迟需另测。N=16 加权结果确实四处超过 Outcome 多数票，但跨策略差掺有训练变化。N=1 是随机首抽，Q Derm7pt 为 289/395，贪心为 301/395（L 640/581）。反馈 013 第 22–24 行把两者混称。应报告各预算原值，不能声称加权本身稳定增益。

**迁移对提示高度敏感。** 从 `outputs/mechanism/ood/answers/{q9,mg4}/{zero,sft,outcome,occlusion,cvc}/{PathVQA,SLAKE}/rank-*.jsonl` 与 `data/medical_vqa/labels/{PathVQA,SLAKE}.jsonl` 重计全部 155,600 条。`causalddx/eval/medical_vqa.py:23–57` 要求规范化后精确匹配，yes/no 另验合法性。以下是官方全集正确题数，顺序固定。汇总在 `outputs/mechanism/ood/scores.json → datasets.*.results.*.metrics`，日志 `logs/d7_t012_ood_scores.log:3–5`。

| 面板 | raw，零样本 / SFT / Outcome / 遮挡 / CVC | structured，同序 | L 行号，raw / structured |
|---|---|---|---|
| Q PathVQA，6719 | 2798 / 2194 / 2196 / 2191 / 2218 | 2532 / 2087 / 2089 / 2066 / 2060 | 1502–1506 / 1482–1486 |
| M PathVQA，6719 | 2148 / 2256 / 2210 / 2155 / 2220 | 2287 / 716 / 1202 / 1049 / 921 | 1542–1546 / 1522–1526 |
| Q SLAKE，1061 | 655 / 572 / 576 / 571 / 579 | 526 / 446 / 484 / 475 / 442 | 1587–1591 / 1562–1566 |
| M SLAKE，1061 | 331 / 365 / 338 / 337 / 345 | 618 / 237 / 303 / 255 / 261 | 1637–1641 / 1612–1616 |

CVC 在四个 raw 面板均超过 Outcome 与遮挡，在四个 structured 面板均低于 Outcome。Q raw 两项均低于零样本，M raw 两项均低于 SFT。M PathVQA structured 有 1,711 个无效答案，Q SLAKE structured 却在零无效答案下少答对 42 题。格式有影响，不能据此排除训练和提示交互。O 反馈 015 第 22–23、45–46 行和 `17a10bb` 的后续 raw 计划适用于未来实验，不应追溯改变已测任务的主要口径。

### C. 工程实现与可复现性

#### C1　分割在可见标识和精确指纹层面通过，患者独立性未证实

| 复核键 | train / val / test 去重数 | 独立核对 |
|---|---:|---|
| Derm7pt 配对病例 | 413 / 203 / 395 | `data/Derm7pt/meta/{train,valid,test}_indexes.csv` 的 indexes 转 `pair-%04d`，与 `data/preflight/derm7pt_v1/Derm7pt.{train,val,test}.jsonl` 的 id 分折相等，并集 1011。`lock.json → files` 九份清单 SHA-256 全符 |
| SkinCon group | 2247 / 320 / 644 | `data/preflight/SkinCon.{train,val,test}.jsonl` 并集 3211 |
| IU-Xray id | 470 / 192 / 338 | `data/preflight/IU-Xray.{train,val,test}.jsonl` 并集 1000。此处只能验证检查级标识 |

- `scripts/build_derm7pt_corpus.py:22–33`、`scripts/build_acl_corpus.py:125–147,181–207` 按病例排除。`data/corpus_derm7pt_v1/acl_v1/manifest.json:3–17,43–58,73–105` 登记该轮排除 279 例、280 个视图，来源为 Derm1M、SkinCon、IU-Xray。核对同目录 `train.jsonl` 56,351 条、47,688 例与 `val.jsonl` 697 条的文件摘要，分别以 `eaae2a153d14`、`fa441d1491b7` 开头。训练 observations 的键与 10 个保留词忽略大小写精确重叠为 0，不能排除同义词、自由文本或预训练暴露。
- 从这两份语料和 `data/preflight/{DDI,Fitzpatrick17k,SkinCon,IU-Xray}.inputs.jsonl` 加 `data/preflight/derm7pt_v1/Derm7pt.inputs.jsonl` 分别取 images。训练、验证、合并测试的独立路径为 48,496、1,066、5,766。`data/preflight/derm7pt_v1/review/release.json → fingerprints[].{path,sha,pixel}` 覆盖全部路径，按路径、文件摘要和像素摘要各自求三组两两交集，均为 0。依赖已有指纹，未重新读取图像。该检查未覆盖 MedThinkVQA 原始图像、相似裁切或跨库同患者。清单明确 `patient_independence_verified=false`。另见 O `INVENTORY/DATASETS.md:9,11,14,17,30–31`。
- **敏感性分析保留全量为主。** 将 `data/preflight/derm7pt_v1/lock.json → review.exclude_test.conservative` 应用于 R 的原预测，保留 342/395，Q 和 M 的 CVC 减 Outcome BAcc 分别为 +2.82 和 +4.35。候选剔除后主种子仍同向。`outputs/acl_audits/dev_selection.json:1–12` 另记 23 个几何、101 个哈希候选，不能径称确证泄漏。以 `outputs/v4/tts/<run>/{val/rank-*.jsonl,selection.json}` 和 `causalddx/eval/v4_votes.py:14–19,93–151` 重放 80 组验证选择。697→573 后，Q 的 (η,γ_min,γ_flip) 保持 (4,0.25,4)，M 从 (0.5,0.25,0.5) 变为 (0.5,0.25,0)。见 `logs/d7_v4_fit_mg4_cvc_acl_v4.log:3–4`、`outputs/acl_audits/screened_voting.json`、P 表 4 第 58–63 行和 O `REPORTS/TASK-013_exposure.md:9–22,45–48,69–72`。这说明超参数选择对筛查口径有一定敏感性。

#### C2　训练流可追溯，奖励的含义与实际表现需要重写

**预算对齐可以复现。** 逐次检查 Q/M 的 CVC、Outcome、Step、`{q9,mg4}_{valor,occlusion}_acl_v2`，Q 的 `q9_cvc_{noflip,nogate,norisk}_acl_v4` 与 B1 的四个追加种子，共 17 次。`checkpoints/<run>/train.jsonl:1–600` 步号连续，loss、KL、梯度范数均有限，同步核对 `checkpoints/<run>/step_0000600/state.json:1–55` 和 `logs/<run>.log` 末行五个退出码全为 0。骨干内 SFT 摘要一致，Q/M 前缀为 `58967920` / `4a82e00d`。主模型 revision 与 `configs/models_inventory.yaml:4–9,16–21`、O `INVENTORY/SERVER_MODELS.md:7–9` 相符。这里验证的是身份元信息。

`outputs/acl_audits/stratified_v2.json` 的 SHA-256 为 `4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be`。依 `causalddx/rl/strata.py:15–31,60–63,117–135,165–175`、`causalddx/rl/trajectory.py:58–68`，第 k 个进程先拼接 `train[k::8]` 与 `train[k+4::8]`，再按从零计数的 `schedule[k][step]` 取局部索引。各进程 id 列表用紧凑 JSON 计算 SHA-256，依次拼接四个二进制摘要再哈希。重建的每一步均与 17 份日志中的 `prompts_sha256` 相符，串接 600 个十六进制摘要再取 SHA-256 得 `610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5`。19,200 次访问含 16,731 个不同 id、12,194 个病例，步内无病例重复。Derm1M / Derm7pt / SkinCon / IU-Xray 各 9600 / 4800 / 3600 / 1200 次。学习率 5×10⁻⁶，KL 系数 0.02，每步 32 题、每题 8 答，共 153,600 答。`docs/ACL_V4.md:7–22,46–56`。固定输入顺序能控制训练比较，种子实验未覆盖更换数据顺序的变异。

**从调用链还原主奖励。**

1. `causalddx/rl/balanced.py:11–16,35–86`、`causalddx/rl/cvc.py:437–482,494–528` 对 A2 的最小边际按极性取 tanh((m−δ)/τ)，同概念标准化后再次出现给 −0.5。拆分打分在 replay 时检查最大偏差 10⁻⁴。
2. `causalddx/rl/cvc.py:84–105,505–528` 的临床分精确正确给 1，可映射同父类给 0.2，指定恶性错判良性给 −0.5。另加 0.1×格式分和 0.25×flip。只有答对且有征象时才选最高分非重复征象做 flip。`causalddx/rl/interventions.py:49–68` 在原问题后直接接答案标签，未把生成的鉴别诊断放回该条件。
3. `causalddx/rl/rewards.py:156–201` 对末端奖励做组内标准化，仅在正优势且过程均分为负时乘 sigmoid(3×均分)，观察跨度另加 0.25r/(组内标准差+0.25)，此项不减均值。`docs/IDEA_AND_STORY.md:77–100` 的似然、条件与推理加权简式不足以重现最终实验，宜统一到 `scripts/press_method.py:21–51` 和实际配置。

**校准只在拟合分布满足原目标。** O 任务 005 第 9–11 行规定训练折校准时错误断言获正奖比例小于 25%。`outputs/v4/calibration/q9.json → panels.all.present` 为 647/2737=23.64%。在实际策略生成中 Q 为 565/2019=27.98%，`passed_paid` 和 `passed_first` 均 false，M 两项均 true。见 `outputs/v4/train/{q9,mg4}_cvc_acl_v4_600.json → paid.present.false`、`logs/d7_v4_train_{q9,mg4}_cvc_acl_v4_600.log:3–6`。分域后 SkinCon 错误阳性获正奖比例为 Q 428/720=59.44%、M 515/1036=49.71%。`outputs/v4/train/{q9,mg4}_drift_600.json → current.formats.skin.present`，O `REPORTS/TASK-005_drift.md:50–58,152–160`。这是校准迁移失效的直接证据，未见绕过原训练折校验的证据。

**奖励覆盖与事实正确性分开计数。** `outputs/controlled_study/training/step_coverage.json → runs.*.domains.Derm1M` 和 `logs/d7_t013_step_support.log:3–6` 显示两模型各 76,800 个回答，含断言者 76,799 / 76,800，门控 4,839 / 7,926。该处缺少可比对的征象真值。O 反馈 015 第 31 行将门控数直接解释为不忠实轨迹数，并写作 100% 已验证，证据只能支持模型打分覆盖与门控次数。


#### C3　解析、异常与回退

- **可复现的解析差异。** `causalddx/rl/rewards.py:14–19,61–65` 取首个答案，只要求存在观察和非空的 ddx、答案。CPU 构造 `<answer>A</answer><obs concept="x" status="absent"></obs><ddx>d</ddx><answer>B</answer>`，训练端返回 A 且格式有效，`causalddx/eval/zeroshot.py:23–29,80–91` 在 MedThinkVQA structured 判无效。逐条扫 Q/M CVC、Outcome 的七面板各 39,151 个结构化首次回答，未见训练格式失败、多答案标签、空观察正文或超过三条观察。即使标签齐备，闭集仍可能拒答，例如 R(Q Outcome, Derm7pt) 有 1 个无效分类（L 286）。这是边界缺陷，目前无证据表明它造成主差值。
- **局部奖励可能缺失。** `causalddx/rl/baselines.py:24–79` 在字节对齐失败后尝试逐 token 解码，仍不一致便返回空跨度，空正文跳过。`causalddx/rl/interventions.py:57–68` 还过滤概念。`checkpoints/q9_cvc_noflip_acl_v4/train.jsonl:483`、`checkpoints/q9_cvc_nogate_acl_v4/train.jsonl:483`、`checkpoints/q9_cvc_acl_v4_s2029/train.jsonl:533` 的 observations / aligned 分别为 404/403、381/380、420/419。三个差额属实，现有计数不能辨认具体触发分支。两主 CVC 对齐分别为 265861/265861、277919/277919（C2 的 600 步日志第 3 行）。
- **重答有独立记录。** `scripts/eval_zeroshot.py:221–245,375–394`、`causalddx/eval/closed_answers.py:59–97` 只允许首答解析失败项进入 closed_retry。`causalddx/eval/zeroshot.py:103–114,141–158` 在征象任务按真值把无效回答计为 FN 或 FP。R(M 遮挡, Derm7pt_findings) 有 69 个失败和 69 个重答，阳性 F1 为 47.98% / 51.23%（L 899–900）。主表采用前者。Q CVC 的 raw 在 Derm7pt、MedThinkVQA 有 375/395、685/720 个无效，structured 均为 0，见 `logs/d7_clinical_q9_cvc_acl_v4_score.log:1,3`、L 580–581、598–599。提示与解析协议必须和准确率一起发布。
- **基线有极端但有限的更新。** `checkpoints/mg4_occlusion_acl_v2/train.jsonl:413` 的 KL=6279423.5、loss=125588.453125、梯度范数=376192960。`logs/d7_t009_clip_occ_600.log:4`、O `REPORTS/TASK-009_mg4_baselines.md:171–179` 已记录。`causalddx/rl/baselines.py:134–148` 的样本 KL 含指数项。`scripts/grpo_policy.py:277–301` 有有限性检查，`causalddx/training/policy.py:220` 配置裁剪 1.0。退出码正常不能保证数值稳定，日志也不足以归因最终分差。应保留该次结果，按所有策略统一的稳定性规则报告异常和后续复验。

#### C4　从原始分片到论文文件的核验结果

| 层级 | 本次核验与结果 | 一手锚点 |
|---|---|---|
| 临床分片 | 七表覆盖 23 个配置，159 个配置与面板组合，共 1,272 份分片、1,760,468 条含 raw 的记录。按 rank 0→7 拼原字节取 SHA-256，另验输入、目标摘要，均与 metrics 相符。实际重计 899,146 条 structured 首答或余弦预测，每组合 id 无重复、无缺失 | R，另含 `outputs/zero/{qwen3_5_4b,qwen3_5_9b,medgemma_4b,huatuogpt_vision_2,dermlip}/<panel>`。枚举见 `scripts/paper_records.py:72–108`，DermLIP 仅五面板 |
| 排行榜与估计 | 含 DDI 子组共 182 个切分，逐项按方法、骨干、切分、分片摘要前 12 位和数值定位唯一记录。662 个 L 值误差小于 5.01×10⁻⁹。另从原分片派生 69 个 SkinCon unseen 值，合计 731 个指标与 CSV 和全精度 JSON 误差小于 10⁻¹² | L，P `data/clinical.csv`、`data/estimates.json → clinical`。HuatuoGPT 的 L 名含 Qwen2.5VL 后缀。例 L 581 的 `aea1157f7b42` |
| 评测日志 | 在上述配置以外还检查 Step、v5、v6 与长程检查点，总计 32 个配置。找到 26 份对应临床评分日志，182 条面板 evaluation 和 JSON 逐条相等。这里的 182 是 26×7，和上一行统计层级不同 | `logs/d7_clinical_<run>_score.log:1–7`，包括 `q9_sft_acl_v1`、`mg4_sft_acl_v2`、C2 的 17 次训练和 B4 的 7 次扩展 |
| 验证器与编辑器 | 每骨干 34,380 题、每题正反两条，共 137,520 条断言。表 2 的 22×3 个 AUC 和 6×5 个探针及解码器比例都从原始分数或数组复算通过。图 3 极性数据含 seen，56 个点估计与汇总相符 | A2、A3 的 V 与 NPZ，`scripts/paper_evidence.py:54–183`，P `data/polarity.json` |
| 推理曲线 | 2 个骨干×2 个策略×1115 题×16=71,360 个嵌套抽样。按极性均值、最差负证据、平均 flip 和重复扣分求指数权重。无效票不累加权重，全无效仍算错，同票按出现顺序。三个规则在 N=1/2/4/8/16 的 60 个准确率及 N=16 得失均对上 | B5 分片，`causalddx/eval/v4_votes.py:22–70`，P `data/estimates.json → scaling`、表 4 |
| 数字到排版 | 独立追踪每格 JSON 路径、倍率、位数和正负号，十进制就近舍入、半值远离零，逐格与 TeX 顺序吻合。七表各 238、96、92、104、140、333、152，共 1,155 格。另复用项目 PDF 逐页数字及符号计数检查通过 | P `data/table_values.json`、`tables/*.tex`、`review.pdf`，`scripts/paper_lint.py:118–160,202–238`。PDF 计数不能证明每格视觉位置与含义 |
| 图形和封存 | 临时目录重绘图 2/3，PDF 与 PNG 分别逐字节相同，PDF 摘要前缀 `0013f87e4a0e`、`5c5b53bbcd17`。图 4 四个 PDF 共十页，核对页数、清单与存档渲染。发布包 23 份文件摘要均相符 | `scripts/plot_paper_scaling.py:218–253`，P `figures/fig4_grounding_maps/manifest.json`，`outputs/story/publication_sources/fig4_grounding_maps/`，`outputs/ablation/publication.json → publication.files`，O `REPORTS/TASK-010_camera_ready_manifest.md:140–166` |

**可核实的范围。** `logs/d7_t010_paper_check.log:29–33` 的发布回执为 `f3b156585dfbb7e612f30f72cabd314d4063c2f2285c976eab3ade7535f25519`，本次实算 estimates 的 SHA-256 为 `9592794e25432c482920514025c4db1e266844926cc23df64e4a6c58c6b54ba6`。以上未发现主点估计和已封存导出不一致。未逐个重跑所有区间、置换、raw 指标或表外历史任务。图 4 只验证导出与存档一致，未从原始照片或权重重建热图，不能据此确认定位的临床有效性。

**隔离测试。** 在 C 提交的临时归档中以 CPU 跑 `tests/{test_zeroshot,test_atomic_claims,test_closed_answers,test_story_parsing,test_v4_votes,test_necessity,test_polarity,test_crossed_visual}.py`，113 通过，1 条 pynvml 弃用警告。`tests/test_prop1_metrics.py:8` 在 verl 的 Python 3.12 环境因缺少 sklearn 无法收集，另以基础 Python 3.13 环境和可用 pytest 路径运行，6 通过。合计 119 项，尚未证明单一干净环境可跑通全套。


## 三、最亟待解决的 3 个核心问题（按致命程度排序）

### #1　编辑器的独立贡献与因果忠实性尚未识别

**【一手证据】** A1 的上界不推出排序退化。A2 的 8 个合并 AUC 对照均为原图支持项更高，M Derm7pt 差达 1.70 个百分点。A4 交叉复算中，固定来源后 Q/M 的解码器差为 −0.07 / −0.62。B3 的 Outcome 与 Step 各自同时改变多项奖励。定位见 V `summary.json → panels.*.systems.*.paired_differences`、`outputs/mechanism/crossed/scores/` 及 P 表 3。

**【外部审稿人攻击点】** 如果 SFT 已经给出主要判别信号，而且模型只要改选更容易操纵的征象就能提高干预分，现有证据如何证明反事实编辑训练使原始诊断更依赖正确证据？

**【合规且治本的解决路径】** 先将主张限制在模型内部干预和征象选择。把已存在的 S、E、min(S,E)、极性先验及所有极性内结果放在一起。未来另行预注册训练对照，在相同 SFT、数据顺序、种子、预算、临床奖励、重复惩罚、门控与校准流程下，仅切换步骤评分是否包含 E。另交叉开关答案 flip，明确哪些组仍调用编辑器。校准只用训练折。以独立于输出的概念、方向、强度及安慰剂配对评测，按病例报告全体、共同正确和不一致集。若差异仍来自征象选择，按选择行为发表，撤去诊断因果链已成立的措辞。

### #2　选型后的测试结果不足以支持稳定泛化和临床安全

**【一手证据】** B1 的 Q 诊断三次差 +3.53、−2.66、−3.60，DDI V–VI 恶性检出三次均降。B3 的 26 个对照检验校正后有 7 项通过，其中 4 项对 CVC 不利。B4 的 O 提交链和 P `README.md:15` 说明已有测试反馈，B5 还观察到提示方向反转。

**【外部审稿人攻击点】** 主结果能否在从未参与版本、步数和提示决策的病例及训练重复上成立？多次比较和小分母下，凭什么将个别敏感度改善推广至安全性与人群公平？

**【合规且治本的解决路径】** 本轮同步展示最初指定策略、全部配对种子、全部终点、失败和选择时间线，明确哪些分析为事后。将已有数据用于探索和复核。新验证在读取结果前冻结样本量依据、患者或来源隔离、种子、比较家族、无效答案、停止规则及预定多重性控制。对两骨干和关键强基线做配对训练重复，独立测试一次，按组报告恶性例数、错判、不确定性及风险阈值的依据。无法得到新独立样本时，保留探索性结论和不利结果，暂停普遍安全性主张。

### #3　自由断言精度混入征象选择，过程奖励存在可量化偏差

**【一手证据】** B2 中 Q 395/395 使用同一概念顺序，阳性主动报对由 222 降至 70，直接提问也多漏报 75 项（B1）。C2 中 SkinCon 错误阳性获正奖为 59.44% / 49.71%。无标注的 Derm1M 门控计数没有真值确认。证据见 R、F、`outputs/v4/train/{q9,mg4}_drift_600.json`。

**【外部审稿人攻击点】** 模型能否仅用低阳性率的固定三项提高总体精度？能否区分识别真阴性、忽略阳性、未提及和无法映射？哪些诊断解释确经人验证？

**【合规且治本的解决路径】** 维持原精度定义和全部分母，配套报告固定七项机会、正负覆盖、漏报、未知、冲突与共享位置。新研究在看测试结果前固定临床抽样、盲评准则、双人标注和分歧裁决，涵盖正文与标签一致性及无标注域。预先登记分域校准检查与失败处置，用独立训练折和开发折验证，原样保留漂移和重训记录。将未获参考标注的分数称为模型判定。

## 四、次要风险与核查清单

- [ ] **冻结可追溯的发布清单。** 每一版绑定代码、训练与评测 run、语料、提示、解析器、输出摘要及表格路径。尤其注意 M 的 `mg4_sft_acl_v2` 是评测名。`logs/mg4_cvc_acl_v4.log:11,18` 使用 `checkpoints/mg4_sft_acl_v1/step_0002643/`，与 R(mg4_sft_acl_v2, Derm7pt) `rank-0.jsonl:1` 的 revision 后缀 `4a82e00de8f9` 相符。O `REPORTS/TASK-004_exp2_clinical.md:576–582`。只按目录名推断会误判。
- [ ] **披露评测单位和数据访问限制。** 附 C1 的筛查前后分母、同患者未知项和指纹生成版本。保留固定清单、切分守卫与原结果，避免因重叠候选事后替换测试集。受限案例只给合规聚合和可定位编号。见 O `INVENTORY/DATASETS.md` 和 P `README.md:7,15`。
- [ ] **对齐训练和推理的输入校验。** 为 C3 的标签乱序、多答案、空正文、UTF-8 对齐失败建立回归样例，记录分支计数。在新协议中预先版本化规则，保留旧协议全量结果。固定并验证含 sklearn 的单环境 CPU 测试依赖（C4）。
- [ ] **逐项核算代价。** 附训练、编辑器、重答、重复采样和验证的分项卡时，区分卡时与实测延迟。维持同策略、同一抽样前缀比较，报告无改善的预算点。见 B5 及 `outputs/v4/resources.json`。
- [ ] **区分正在生成的证据。** 主审计截面后，C `62dfdd2` 增加跨骨干分析脚本与测试。O `e81658c、eb671f8、7fac9a2` 的 `REPORTS/TASK-013_mg4_ablations.md:47–73` 记录 M 去 flip 训练结束、评测启动和 104 检验计划。抽查 `checkpoints/mg4_cvc_noflip_acl_v4/train.jsonl:1–600` 的顺序摘要与 C2 一致，`logs/mg4_cvc_noflip_acl_v4.log` 末行退出码全 0。此补记不计入 17 次主比较，未用在跑的评测更新结论。下一版应按原计划保留所有交互和无结论项，重新核查导出。

**审稿结论。** 以“过程监督改变了哪些征象被报告，以及这怎样影响诊断与解释评估”为主问题，现有对照、可复核分片和负结果足以形成扎实的实证研究基础。以“反事实编辑已带来跨模型稳定且更安全的因果诊断”为结论，前三项证据缺口仍然成立。
