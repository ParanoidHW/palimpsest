# Speculative Decoding

本目录保存投机解码、投机推理和 block diffusion draft 方法的趋势调研与论文精读。

## 阅读顺序

1. [Evolution](surveys/evolution.md)：canonical survey，先看 token draft、tree draft、block diffusion 和推理加速时间线。
2. [Foundations and trends](surveys/foundations-and-trends.md)：看 lossless correctness contract、draft/verify 成本模型、机制分类、KV/serving 约束与开放问题。
3. [Speculator training data lifecycle](topics/speculator-training-data-lifecycle.md)：回答 response 是否独立生成、已有 response 后为何只需一次 prefill、Key-Value（KV）cache 与 hidden-state feature store 如何分工，并比较 Speculators、SpecForge、TorchSpec 与 RL rollout 的框架策略。
4. [投机草稿模型接受率验证与监测](topics/draft-acceptance-validation.md)：看 sampled-prefix、conditional acceptance、EAL/survival curve、confidence calibration、分布偏移与分级离线/在线验证。
5. [投机草稿模型技术栈与思考](topics/speculative-drafter-stack.md)：看训推对齐、feature 生命周期、训练目标、验证调度、框架交付和实验决策树。
6. [现有工作：投机模型训练 Recipes](topics/speculative-training-recipes.md)：先看 Nemotron 3.5 的 MTP 初始化、warmup、hidden-state mixing 和 post-training boosting，再回到项目实验规划。
7. [RL drafter co-training](topics/rl-drafter-cotraining.md)：看 RL rollout 中在线 drafter 的收益排序、hidden-state 漂移、梯度边界和证据等级。
8. [模型自投机](topics/self-speculation.md)：看目标模型自己做草稿时，提案成本、融合前向、接受长度与低并发收益条件。
9. [P-EAGLE](papers/p-eagle.md)、[DFlash](papers/dflash.md)、[D2SD](papers/d2sd.md)、[JetSpec](papers/jetspec.md)：理解 parallel drafting、block diffusion 和 tree drafting 主线。
10. [HyperDFlash](papers/hyperdflash.md) 与 [DSpark](papers/dspark.md)：看架构对齐、半自回归修正和 confidence scheduling。
11. [DeLS-Spec](papers/dels-spec.md)：看 DSpark 发布后的低成本算法增量——冻结 DFlash、独立训练短上下文专家并做 prior-corrected logit fusion。
12. [AngelSpec](papers/angelspec.md) 与 [TorchSpec](papers/torchspec.md)：看 workload-aware drafter、动态验证预算，以及解耦 hidden-state 训练系统。
13. [AcceptMoE](papers/acceptmoe.md)：看 MoE 树验证中的 commitment-weighted、自适应专家集合与 offload cache 剪枝。
14. [LibraSpec](papers/libraspec.md)：看扩散式 drafter 的边际收益驱动动态 speculative length。
15. [Approximate Speculative Decoding](papers/approximate-speculative-decoding.md)：看验证器如何用局部 regret、block cap 和请求级账本接受有界例外，并复用同次目标前向中的连续后缀。
16. [DPara](papers/dpara.md)：看如何枚举所有接受边界，把并行草稿骨干稳定隐藏在目标验证窗口内。
17. [DLoop](papers/dloop.md)、[D-Loop](papers/d-loop.md)、[DRelay](papers/drelay.md)：看 2026-10 新增的验证频率、块内前缀条件化与候选修复分支。
18. [SpecPilot](papers/specpilot.md)：看代理如何按部署诊断成本上限，并整合无损 W12、树验证、两级验证与批处理机制。
19. [DNeo](papers/dneo.md)：看并行草稿器如何用 MoFA 保留目标特征坐标结构、记忆已拒绝后缀，并在 H100 上提升草稿接受数与生成速度。

20. [DFly2](papers/dfly2.md)：看稀疏目标模型的缓存与索引如何被长上下文草稿器直接复用。
21. [PaPaSpec](papers/papaspec.md)：看草稿器如何边验证边取数，以及分支数何时会拖慢生成。
22. [EDR](papers/edr.md)：看并行/半自回归草稿器如何把训练目标直接写成整句期望解码轮数，并理解状态占用、TD 梯度与共享目标轨迹的离线配对评估。
23. [FuseSpec](papers/fusespec.md)：看冻结目标模型如何用行门控 LoRA 同时验证当前草稿并准备下一轮草稿，以及少量候选前缀如何替代全边界枚举。

PaPaSpec 的精读与证据索引已建立。结构和链接验证通过，正式图表的目视 QA 仍受阻，`papers/papaspec.md` 中记录了发布状态。

## 文档索引

- Surveys：[Evolution](surveys/evolution.md)，[Foundations and trends](surveys/foundations-and-trends.md)， [AcceptMoE](papers/acceptmoe.md)
- Papers：[P-EAGLE](papers/p-eagle.md)，[DFlash](papers/dflash.md)，[D2SD](papers/d2sd.md)，[JetSpec](papers/jetspec.md)，[HyperDFlash](papers/hyperdflash.md)，[DSpark](papers/dspark.md)，[DeLS-Spec](papers/dels-spec.md)，[AngelSpec](papers/angelspec.md)，[TorchSpec](papers/torchspec.md)，[AcceptMoE](papers/acceptmoe.md)，[LibraSpec](papers/libraspec.md)，[Approximate Speculative Decoding](papers/approximate-speculative-decoding.md)，[DPara](papers/dpara.md)，[DLoop](papers/dloop.md)，[D-Loop](papers/d-loop.md)，[DRelay](papers/drelay.md)，[SpecPilot](papers/specpilot.md)，[DNeo](papers/dneo.md)，[DFly2](papers/dfly2.md)，[PaPaSpec](papers/papaspec.md)，[EDR](papers/edr.md)，[FuseSpec](papers/fusespec.md)
- Topics：[Speculator training data lifecycle](topics/speculator-training-data-lifecycle.md)，[投机草稿模型接受率验证与监测](topics/draft-acceptance-validation.md)，[投机草稿模型技术栈与思考](topics/speculative-drafter-stack.md)，[原始投机草稿模型技术笔记](topics/投机草稿模型技术栈与思考.md)，[现有工作：投机模型训练 Recipes](topics/speculative-training-recipes.md)，[RL drafter co-training](topics/rl-drafter-cotraining.md)，[模型自投机](topics/self-speculation.md)，[DeepSpec online_train 后续算法与实验规划](topics/deepspec-online-train-followup-planning.md)
- Evidence：[Figure inventory](evidence/figure-inventory.md)，[2026-10 figure inventory](evidence/2610-figure-inventory.md)，[2026-10 DFlash/DSpark lineage scan](evidence/2026-10-dflash-lineage-scan.md)，[Speculator training data lifecycle evidence](evidence/speculator-training-data-lifecycle.md)，[RL drafter co-training evidence](evidence/rl-drafter-cotraining.md)，[AcceptMoE figure inventory](evidence/acceptmoe-figure-inventory.md)，[LibraSpec figure inventory](evidence/libraspec-figure-inventory.md)，[ASD figure inventory](evidence/approximate-speculative-decoding-figure-inventory.md)，[DPara figure inventory](evidence/dpara-figure-inventory.md)，[SpecPilot figure inventory](evidence/specpilot-figure-inventory.md)，[DNeo figure inventory](evidence/dneo-figure-inventory.md)，[DFly2 figure inventory](evidence/dfly2-figure-inventory.md)，[PaPaSpec 图表清单](evidence/papaspec-figure-inventory.md)，[EDR figure inventory](evidence/edr-figure-inventory.md)，[FuseSpec figure inventory](evidence/fusespec-figure-inventory.md)
- Supplement：[投机草稿模型训推一体全栈知识库](supplements/speculative-drafter-training-kb.html)，[投机算法调研](supplements/speculative-algorithm-survey.html)，[Target–Draft 推理优化](supplements/speculative-inference-optimization.html)，[训练与评测数据集](supplements/speculative-dataset-catalog.html)，[投机解码的接受率与接受长度](supplements/speculative-acceptance-metrics.md)，[DeepSpec-npu 在线训练](supplements/speculative-deepspec-npu.html)，[RL + 投机协训](supplements/speculative-rl-cotraining.html)，[模型自投机](supplements/speculative-drafter-training-kb.html#part1-self-speculation)

## Obsidian Properties

本领域 `22/22` 篇 canonical Paper 已加入统一的 Obsidian YAML Properties：

- 共同标签：`paper`、`collection/speculative-decoding`、`domain/model-systems`、`status/deep-review`。
- 每篇另有一项 `topic/*` 和一项 `method/*`，分别表达研究问题与 draft/verification 方法。
- 独立属性：`document_type`、`domain`、`collection`、`review_status`、`canonical`，用于 Properties view、Bases 和程序化筛选。
- 搜索示例：`tag:#collection/speculative-decoding` 查看本领域全部精读；`tag:#topic/block-diffusion-drafting` 查看 block diffusion 分支。

## 资产说明

- `assets/surveys/evolution/` 保存时间线汇总图。
- `assets/papers/<paper-slug>/` 保存各论文的正式图表证据。
- JetSpec 的 contact sheet 和 source-material 中间素材为零引用资产，已从正式目录移除。

## 维护规则

- 论文精读保留“资料与配图索引”，但正式引用只指向 Git 跟踪的资产和公开一手来源。
- 趋势类笔记需要区分 token-level speculative decoding、step/semantic speculation、tree draft 和 block diffusion draft。
- 加速结论必须同时看 acceptance、draft cost、verify cost、KV 增量和 serving backend。
