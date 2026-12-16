Speculative Decoding · Algorithm Survey

# 投机算法调研：从并行草稿到验证预算

[领域入口](../README.md) · [交互原页](speculative-algorithm-survey.html)

以 20 篇 canonical 精读为骨架，梳理 2026 年 token-level 投机算法的四条技术线：因果、树与目标特征；并行执行与跨轮流水线；验证预算；训练/部署系统，并比较各方法的升级方式与训练成本。

[先看同条件对照 ↓](speculative-algorithm-survey.html#algo-compare) [看技术关联图](speculative-algorithm-survey.html#algo-evolution) [返回知识库](speculative-drafter-training-kb.html#part1-algorithm)

20 篇 canonical papers

4 条技术线

10 组 A 级对照

5 个前史锚点

整理日期 2026-12-16 · 覆盖路径：papers/ 下 20 篇 canonical papers

Survey Overview

## 问题谱系与核心判断

把 20 篇论文放回同一组问题：草稿器还能快多少、验证还要花多少、系统还能重叠多少，以及哪些方法改变了正确性合同。

20 篇 canonical papers 4 条技术线 10 组 A 级对照 5 个基线锚点

01

#### 从单一 drafter 到多层预算

2026 年的前沿不只是在“把草稿器做得更准”，还把草稿并行、块内条件、验证长度与频率、系统重叠拆成了不同的可调变量。

02

#### 块扩散带来并行，也暴露因果缺口

DFlash 让一次 forward 的 block proposal 可行；后续 DSpark、D²SD、JetSpec、D-Loop、DRelay 分别处理块内因果、首错后恢复、树路径一致性与候选选择。

03

#### 验证侧分化出近似分支

多数方法仍保持 lossless，只调整验证长度、频率或专家集合；ASD 与 AcceptMoE 改变提交/路由规则，已经进入有损或近似加速的范畴。

04

#### 同条件强对照仍然稀缺

同论文同表的对照最可靠。跨论文虽常出现同名目标模型和同名任务，但温度、草稿预算、任务集、硬件和后端往往不同。

#### 当前并行草稿的典型问题

按失效模式聚合；DFlash、DDTree 等作为基线或前史锚点。每个工作链接到对应卡片，便于从问题回看做法。


| 问题 / 失效模式 | 具体表现 | 代表工作 / 关键改动 |
| --- | --- | --- |
| 块内因果缺失 / 后缀衰减 | 并行 block 中多个位置共享同一 anchor 或原始上下文，left-to-right 依赖弱；长块后缀接受率下降，DFlash 上可观察到 repetition trap。 | DFlash（block diffusion 基线） DSpark（轻量顺序头） D-Loop（prefix reveal + 后缀重生成） DeLS-Spec（短上下文 local head） JetSpec（depth causal mask） |
| 单链覆盖不足 / 树形验证范围 | 一条 block 遇到首个 mismatch 后整段后缀作废；单链在固定预算下覆盖不足，需要树或多分支扩大可验证路径。 | DDTree（DFlash 边际上构树，扩展验证范围） D²SD（confidence 选拒绝边界 + 共享前缀分支） JetSpec（因果头 + 高预算树） |
| 树路径条件不一致 | per-position marginal 可以拼出候选，但分支没有按各自祖先条件化；高预算下树路径可能不自洽。 | JetSpec（causal-parallel head / rank-1 主干） |
| 早期候选选择错误 | 正确 token 可能已在候选池中，但并行或局部选择在早期选错，后续正确后缀被丢弃。 | DRelay（global reader + causal selector） |
| 目标特征 / 架构条件不足 | draft 读取 target hidden states 时，稠密投影可能混合特征坐标；不同 target 架构有各自的条件接口；被拒绝后缀的特征未被保留。 | DFlash（target feature KV injection） DNeo（MoFA + rejected-suffix memory） HyperDFlash（HC-aware 接口） |
| 长上下文缓存 / 位置选择 | 草稿器自建全上下文 KV 或只看最近窗口；target 已选的位置与缓存未被复用。 | DFly2（共享 target sparse cache/index） |
| 验证预算固定 / 提交与专家成本 | 每轮固定长度或频率的验证；first-mismatch 二元提交丢掉已算后缀；MoE target 的验证成本受专家并集与 offload 影响。 | DSpark（confidence / STS） DLoop（多 stage 后少验证） LibraSpec（边际收益动态长度） ASD（局部 regret 近似提交） AcceptMoE（commitment-weighted 专家集合） |
| draft / verify 串行等待 | EAGLE drafter 仍逐 token forward；验证期间下一轮准备要等待；目标各层 hidden state 要全部到齐才能开始。 | P-EAGLE（一次并行 MTP） DPara（验证期间预计算接受边界） PaPaSpec（逐层读取 target 状态） |
| 训练与部署系统瓶颈 | hidden-state 训练被 target 资源绑定或需要离线缓存；workload 异构或部署瓶颈漂移时，固定策略失效。 | TorchSpec（解耦 hidden-state 生产/训练） AngelSpec（workload 路由 + D-cut） SpecPilot（成本模型 + engine search） |


i

范围与边界

覆盖 papers/ 下 20 篇 canonical 精读。内容以现有精读、evolution 与 foundations-and-trends 两份 survey 为依据；关键同条件对照见下文。 本页聚焦算法层；基础接受合同、指标换算、训练与数据闭环见主知识库。

[主知识库 · 算法谱系](speculative-drafter-training-kb.html#part1-algorithm) [训练体系](speculative-drafter-training-kb.html#part2) [指标与验证](speculative-drafter-training-kb.html#part3-metrics) [Evolution survey](../surveys/evolution.md) [Foundations & trends](../surveys/foundations-and-trends.md)

Paper Index

## 20 篇速览

先建立方法名、针对问题、升级方式、手段、合同和一句话贡献的索引。点击方法名进入详细卡片；“A”表示该论文参与了 A 级同条件对照。

按 README 的阅读顺序排列。“针对问题”是该工作要修复的失效模式或约束；自身代价与残留局限放在卡片“代价与边界”和问题谱系表中。升级列区分免训、轻量训练、重训与系统级。

| 方法 | 针对问题 | 升级 | 手段 | 合同 | 同条件 | 一句话贡献 |
|----|----|----|----|----|----|----|
| [**P-EAGLE**](speculative-algorithm-survey.html#paper-p-eagle) | EAGLE draft 串行 | 重训 高 | Parallel MTP EAGLE target hidden states mask precompute | 无损 | — | 把 EAGLE 的多步自回归草稿改成一次并行 MTP 前向，保留 target hidden-state 条件化。 |
| [**DFlash**](speculative-algorithm-survey.html#paper-dflash) | AR draft 串行 | 重训 高 | Block diffusion Target KV injection Block proposal | 无损 | A × 6 | 用 target feature 条件化的 block diffusion drafter 一次并行生成整块候选，把草稿延迟从串行步数中解放出来。 |
| [**D²SD**](speculative-algorithm-survey.html#paper-d2sd) | 单链覆盖不足 首错后后缀浪费 | 重训 高 | Confidence-guided branches Variable-prefix drafter Shared-prefix recovery | 无损 | A × 1 | 先用 confidence 找最可能拒绝的边界，再让第二个 variable-prefix drafter 在这些边界批量修复后缀。 |
| [**JetSpec**](speculative-algorithm-survey.html#paper-jetspec) | 树路径条件不一致 因果条件不足 | 重训 高 | Causal-parallel head High-budget tree Cumulative-logprob tree | 无损 | A × 1 | 在 block 并行 head 的深度维加因果掩码，使一次前向内的树主干更接近 AR，再用累计概率扩树。 |
| [**HyperDFlash**](speculative-algorithm-survey.html#paper-hyperdflash) | HC 特征不对齐 MTP 后位误差 | 重训 高 | Architecture-aware HC alignment KL distillation | 无损 | — | 把 block diffusion drafter 的条件接口对齐到 DeepSeek-V4 的 Hyper-Connection 表示，并用少量 KL 蒸馏约束前几个位置。 |
| [**DSpark**](speculative-algorithm-survey.html#paper-dspark) | 块内因果缺失 验证预算固定 | 重训 高 | Semi-AR Confidence scheduling STS Production adaptation | 无损 | A × 6 | 在并行 block 上加轻量顺序头补齐后缀依赖，并用 confidence 调度按负载裁剪验证预算。 |
| [**DeLS-Spec**](speculative-algorithm-survey.html#paper-dels-spec) | 局部短上下文依赖缺失 重训成本高 | 轻量训练 低 | Frozen DFlash Local RNN/Markov head Prior correction | 无损 | A × 1 | 冻结 DFlash，只训练很小的短上下文 local head，再用先验校正后的 logit 融合低成本增强已有 checkpoint。 |
| [**AngelSpec**](speculative-algorithm-survey.html#paper-angelspec) | workload 异构 固定验证预算 | 重训 高 | System Workload specialization DFly D-cut Production replay | 系统级 | — | 把 drafter 结构、训练配方和 batched verification 预算按 workload 与运行时拆分，组合 DFly 和 D-cut。 |
| [**TorchSpec**](speculative-algorithm-survey.html#paper-torchspec) | hidden-state 离线存储 target 训练资源绑定 | 系统级 | Training system Producer/consumer Hidden-state pipeline | 训练系统 | — | 把 target inference 与 drafter 训练放到独立 GPU 组，通过 Mooncake/Ray 传输 hidden states，解除百 TB 离线存储与资源绑定。 |
| [**AcceptMoE**](speculative-algorithm-survey.html#paper-acceptmoe) | MoE 验证专家并集 offload 传输 | 免训 | MoE Expert union Commitment weighting Offload cache | 近似 | A × 1 | 在 MoE target 的验证阶段估计每个 token 的提交概率，再自适应选择可验证的专家集合，减少专家并集与 offload 传输。 |
| [**LibraSpec**](speculative-algorithm-survey.html#paper-libraspec) | 验证长度固定 verify cost 不敏感 | 免训 | Dynamic length Marginal gain Confidence proxy | 无损 | — | 把 diffusion drafter 的固定草稿长度改成逐请求的边际收益判断：多验证一个位置是否值得其成本。 |
| [**ASD**](speculative-algorithm-survey.html#paper-asd) | 严格 first-mismatch 丢后缀 | 免训 | Relaxed verifier Local regret Budgeted commit | 近似 | A × 1 | 允许有界的局部 target-logit mismatch，从而在已实现的新前缀下复用仍为 target-greedy 的后缀。 |
| [**DPara**](speculative-algorithm-survey.html#paper-dpara) | 验证等待 | 重训 中 | All acceptance boundaries Verification overlap Light AR head | 无损 | A × 1 | 不预测这轮会接受哪条路径，而是在 target 验证期间预先计算所有接受边界的骨干表示，验证后用轻量 AR 头接上真实 bonus。 |
| [**DLoop**](speculative-algorithm-survey.html#paper-dloop) | 每轮验证频率固定 | 重训 中 | Multi-stage drafting Verify less often Loop gate Cumulative KV | 无损 | — | 在验证前让草稿器连续写多个 block，用一个 gate 决定继续或停止，最后一次性验证累积块，减少 target forward 次数。 |
| [**D-Loop**](speculative-algorithm-survey.html#paper-d-loop) | 块内前缀条件缺失 repetition trap | 重训 高 | Prefix conditioning Looped diffusion Repetition trap | 无损 | — | 在 diffusion block 内先 reveal 已选前缀，再让共享 backbone 重生成后缀，缓解重复陷阱和缺少 left-to-right 条件的问题。 |
| [**DRelay**](speculative-algorithm-survey.html#paper-drelay) | 早期候选选择错误 | 重训 高 | Global reader Causal selector Candidate repair | 无损 | — | 读取整个候选块，用 global reader + causal selector 在 verify 前修复早期选错的 token，延长正确前缀。 |
| [**SpecPilot**](speculative-algorithm-survey.html#paper-specpilot) | 部署瓶颈漂移 固定 tree/kernel/batch 策略 | 免训 | Cost model Agentic search W12 Two-level verification Shared node budget | 系统级 | — | 用成本模型诊断当前部署瓶颈，再通过代理寻找和测试代码修改，把树验证、低精度预验证、权重读取和批处理预算组合到具体部署。 |
| [**DNeo**](speculative-algorithm-survey.html#paper-dneo) | target 特征坐标混合 拒绝后缀特征丢弃 | 重训 高 | MoFA Feature encoding Rejected-suffix memory Prefix-only attention | 无损 | A × 1 | 沿目标层深度对隐藏特征逐坐标加权，并把上一轮被拒绝后缀的 target 特征作为下一轮可检索记忆。 |
| [**DFly2**](speculative-algorithm-survey.html#paper-dfly2) | 长上下文 KV 重复 位置选择重复计算 | 重训 高 | Target sparsity sharing Target KV reuse Long context | 无损 | A × 1 | 让长上下文草稿器直接读取稀疏 target 已缓存且已选中的 KV 与索引，不再自建一份全上下文缓存或自己选位置。 |
| [**PaPaSpec**](speculative-algorithm-survey.html#paper-papaspec) | 目标层 hidden state 等待 batch 接受边界匹配 | 重训 高 | Cross-round parallelism Per-layer target-state streaming Branch cache Batch placeholders | 无损 | — | 目标模型还在验证时，草稿器按已到达的目标层隐藏状态提前准备下一块；为不同接受边界缓存候选，批量时用占位分支与修正头补齐。 |

Technology Clusters & Relations

## 技术线聚类与技术关联图

节点按四条技术线聚类，背景色表示主归属；DFlash 位于中心，直接关系加粗。边类型区分继承、适用、复用、替代与相关；完整关系与升级成本见下方表。

← 左右滑动查看完整示意图 →

技术线 05 因果、树与目标特征 9 篇 06 并行执行与跨轮流水线 3 篇 07 验证预算与提交规则 4 篇 08 训练、部署与长上下文 4 篇

边 延续 / 改进 外挂 / 适用于 复用 / 读取 平行替代 相近 / 互补 前史锚点

背景色对应四条技术线；DFlash 位于中心，绿色节点是技术线 05 的中心前作；箭头从主前作/基线指向后续或适用工作；DFlash 的直接边加粗，其他直接边较细。

按四条技术线聚类，DFlash 位于中心的节点关系图。节点包含 20 篇论文和 5 个前史锚点；边为主前作到后续工作的直接关系，DFlash 直接关系加粗。

| 前作      | 后续工作    | 关系        |
|-----------|-------------|-------------|
| eagle3    | p-eagle     | extends     |
| ddtree    | jetspec     | extends     |
| dspark    | dneo        | alternative |
| dspark    | dels-spec   | applies     |
| eagle3    | dloop       | applies     |
| ddtree    | libraspec   | applies     |
| dspark    | asd         | applies     |
| eagle3    | asd         | applies     |
| eagle3    | acceptmoe   | applies     |
| dspark    | dfly2       | alternative |
| dpara     | papaspec    | related     |
| torchspec | angelspec   | extends     |
| dspark    | specpilot   | applies     |
| dspark    | dloop       | applies     |
| mtp       | dloop       | applies     |
| dspark    | dpara       | extends     |
| dflash    | dspark      | extends     |
| dflash    | d2sd        | extends     |
| dflash    | jetspec     | alternative |
| dflash    | d-loop      | extends     |
| dflash    | drelay      | extends     |
| dflash    | dneo        | alternative |
| dflash    | hyperdflash | extends     |
| dflash    | libraspec   | applies     |
| dflash    | dfly2       | extends     |
| dflash    | specpilot   | applies     |
| dflash    | dels-spec   | uses        |
| dflash    | dloop       | applies     |
| dflash    | ddtree      | extends     |
| dflash    | dpara       | uses        |

[查看原图](speculative-algorithm-survey.html#algo-evolution)

**图 A-1 · 技术关联图** 节点按四条技术线聚类，DFlash 为中心前作；DFlash 的直接关系加粗，其他直接关系以细线显示。边类型与方向见上方图例，完整 30 条边和训练升级成本见下方表。

← 左右滑动查看完整示意图 →

依次展示顺序 AR 草稿、并行 MTP、block diffusion、树或修复分支，以及验证期间提前起草下一块的跨轮重叠。青绿色框表示草稿 D，橙色框表示 target 验证 T。

[查看原图](speculative-algorithm-survey.html#algo-evolution)

**图 A-2 · 五类草稿/验证形态** 从顺序 AR、并行 MTP、block diffusion、分支/修复到跨轮重叠；图中只比较时间线的形态，不代表固定预算。

#### 前史锚点

这里展示的是基线局限；论文卡片的“针对”标签表示各工作要解决的问题。

**EAGLE-3**

串行 draft

target feature 条件化的 AR/tree drafter；多数工作的强基线。

**Medusa**

树候选 / head 依赖

target 附加多头/树候选的代表性基线。

**DDTree**

单链覆盖不足

在 DFlash 边际上引入树形候选，扩展验证范围；JetSpec/LibraSpec 的关键基线。

**D-PACE**

跨轮预计算等待

PaPaSpec 的同数据复训并行草稿基线。

**MTP**

MTP 后位误差

target 多 token 预测自草稿基线；DLoop/HyperDFlash/AngelSpec 使用。

边表中的“效果”来自对应精读的报告结果；不同行之间的条件不同，不能相加或排名。图谱只承担结构导航，完整归因和边界以精读为准。

| 前作 / 基线 → 新工作 | 关系 | 优化维度 | 改动 | 报告效果 | 代价 / 边界 |
|----|----|----|----|----|----|
| EAGLE-3 → [P-EAGLE](speculative-algorithm-survey.html#paper-p-eagle) | 延续 / 改进 | 草稿并行 | 把 K 次顺序 EAGLE 前向改为一次并行 MTP 前向，同时保留 target hidden-state 条件化。 | H200 上部分设置相对强 AR baseline 最高约 1.36× OTPS；接受长度大致匹配 1-layer AR。 | 训练/显存和长上下文 mask 成本；个别 K 配置仍可能慢于 AR。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [DSpark](speculative-algorithm-survey.html#paper-dspark) | 延续 / 改进 | 后缀质量 / 验证预算 | 在 block diffusion 骨干上加入轻量 semautoregressive head，并增加 confidence/STS 调度。 | Qwen3-8B 九任务 macro accepted length 相对 DFlash +18.4%；高并发可动态裁剪 verify 窗口。 | 多约 5.9% 参数（4B）；生产调度归因与版本相关；低并发未必收益。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [D²SD](speculative-algorithm-survey.html#paper-d2sd) | 延续 / 改进 | 首错后恢复 | 用 confidence 选拒绝边界，再用第二个 variable-prefix drafter 生成共享前缀分支。 | Qwen3-8B 八任务平均 speedup 4.16→4.98×（greedy）、3.43→4.01×（sampling）。 | 第二模型、cascade 验证和 confidence 校准成本；训练/复现缺口。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [JetSpec](speculative-algorithm-survey.html#paper-jetspec) | 平行替代 | 路径一致性 | 不再直接使用 branch-agnostic diffusion marginals，改为 depth-causal parallel head 后再构树。 | Qwen3-8B tree budget 256、MATH-500 9.64×/τ10.76 vs DDTree 8.78/9.81。 | 非完整 branch-wise 条件；固定 vLLM 路径仅 greedy；kernel 与 head 成本。 |
| DDTree → [JetSpec](speculative-algorithm-survey.html#paper-jetspec) | 延续 / 改进 | 树路径质量 | 在 diffusion-like tree 的深度维加因果掩码，提升 rank-1 主干一致性。 | MATH-500 高预算下稳定高于 DDTree；因果头降低对 γ 的敏感性。 | off-argmax 分支并非各自祖先条件化；非贪心实现缺失。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [D-Loop](speculative-algorithm-survey.html#paper-d-loop) | 延续 / 改进 | 块内条件 / 接受长度 | 在 block 内 reveal 已选前缀，再用共享 backbone 重生成后缀，修复 repetition trap。 | Qwen3-8B 平均接受长度约 8.11（greedy）/6.37（sampling）。 | 额外 loop pass；低接受负载可能不划算；无公开代码。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [DRelay](speculative-algorithm-survey.html#paper-drelay) | 延续 / 改进 | 候选修复 | 读取整个候选块，用 global reader/selector 在 verify 前修复早期选择错误。 | 相对 DFlash speedup +14.7%–16.8%；相对 DSpark +8.1%–9.3%。 | 候选池必须包含正确 token；H×K 状态与 selector 运行时成本。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [DNeo](speculative-algorithm-survey.html#paper-dneo) | 平行替代 | 目标特征 / 拒绝记忆 | 保留并行 drafter，但用 MoFA 沿层加权、明确保留坐标，并记忆 rejected suffix。 | Qwen3-4B 六任务 T=1 均领先 DFlash-2/DSpark；相对 DFlash-2 +16.6%–20.7% speedup。 | 仅一个 target/硬件；无公开代码；merge/表格口径不完全一致。 |
| [DSpark](speculative-algorithm-survey.html#paper-dspark) → [DNeo](speculative-algorithm-survey.html#paper-dneo) | 平行替代 | 目标特征 / 拒绝记忆 | DNeo 的融合头结合 DFlash-2 与 DSpark 的 head；用主特征编码和拒绝记忆替代半自回归/调度层。 | Qwen3-4B T=1 六任务上快于 DSpark；T=0 的 GPQA/MT-Bench 例外。 | 贡献未拆分到具体 head；无跨模型结论。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [HyperDFlash](speculative-algorithm-survey.html#paper-hyperdflash) | 延续 / 改进 | 架构对齐 / 接受长度 | 按 DeepSeek-V4 HC 对齐 pre-collapse residual 和 reducer，并加入前位 KL distillation。 | 7 个 benchmark、T=0：τ 2.14→3.69、speedup 1.73→2.80 vs vanilla DFlash(6)。 | 架构特化；reducer/KL bundle 未拆分；无组件因果与误差条。 |
| [DSpark](speculative-algorithm-survey.html#paper-dspark) → [DeLS-Spec](speculative-algorithm-survey.html#paper-dels-spec) | 外挂 / 适用于 | 升级成本 / 局部条件 | 在 DSpark release 的 DFlash block-7 checkpoint 上外挂短上下文 local head，不重训主体。 | 4B 3.18×/3.92 → 3.38×/4.18；8B 3.23×/3.90 → 3.35×/4.14。 | 只增强 DFlash baseline，不能与完整 DSpark scheduler/seq head 横比；固定融合系数。 |
| EAGLE-3 → [DLoop](speculative-algorithm-survey.html#paper-dloop) | 外挂 / 适用于 | 验证频率 | 在 EAGLE/DFlash/DSpark/MTP 等 drafter 外套 loop gate，多个 draft stage 后再一次性验证。 | 接受长度 +12%–102%，speedup +5%–41%；Qwen3-8B greedy 5.02×。 | 额外 draft 成本、累积 KV 显存；gate 校准；无公开可用 code。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [LibraSpec](speculative-algorithm-survey.html#paper-libraspec) | 外挂 / 适用于 | 验证长度 | 在固定 diffusion 长度上换用 confidence-estimated marginal-gain policy。 | DFlash 部分数据集 2.04–6.09× → 2.40–6.52×；平均额外 +0.39–0.69 speedup 点。 | confidence 未校准；verify cost 近似常量；需要动态 graph/逐请求支持。 |
| DDTree → [LibraSpec](speculative-algorithm-survey.html#paper-libraspec) | 外挂 / 适用于 | 验证长度 | 同样的边际收益 policy 可插拔到 DDTree tree budget 的选择上。 | DDTree 部分数据集 3.07–8.12× → 3.38–8.49×。 | tree budget 搜索与 policy 复杂；代码缺失。 |
| [DSpark](speculative-algorithm-survey.html#paper-dspark) → [ASD](speculative-algorithm-survey.html#paper-asd) | 外挂 / 适用于 | 提交规则 / 近似 | 不改 drafter，改 verifier 的提交决策，允许局部 regret 内复用后缀。 | Qwen3-14B + DSpark-14B 七任务相对严格验证吞吐 +3.64%–11.73%。 | 有损；质量与输出哈希变化；需要按 workload 校准。 |
| EAGLE-3 → [ASD](speculative-algorithm-survey.html#paper-asd) | 外挂 / 适用于 | 提交规则 / 近似 | 同一 relaxed verifier 也可套在 EAGLE-3/Medusa 等候选树上。 | 跨十配置 +3.05%–15.26% 正吞吐收益。 | 不是 lossless；准确率变化双向；公开 code 只覆盖部分流程。 |
| EAGLE-3 → [AcceptMoE](speculative-algorithm-survey.html#paper-acceptmoe) | 外挂 / 适用于 | MoE 验证成本 | 保留 EAGLE-3 候选树，改为 commitment-weighted、自适应专家集合与 cache-aware pruning。 | 12 组平均准确率 −0.27pp；全驻留吞吐约 1.29×、offload 约 2.06×。 | 不是 lossless；只测 batch1/单卡；无公开代码。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [DFly2](speculative-algorithm-survey.html#paper-dfly2) | 延续 / 改进 | 长上下文 / 缓存 | 长上下文 drafter 不再自建全上下文 KV，直接读取 target sparse cache 和上一轮选中索引。 | DS-V4.1 long 平均接受长度 3.23→3.74（greedy） vs DSpark 对照。 | 需要 sparse target cache/index 接口；index 漂移；模型特定。 |
| [DSpark](speculative-algorithm-survey.html#paper-dspark) → [DFly2](speculative-algorithm-survey.html#paper-dfly2) | 平行替代 | 长上下文 / 缓存 | 同一长上下文场景下，DFly2 用共享 target 索引替代 DSpark 式自建缓存/注意力。 | 三个稀疏 target 上 general/long/agent 接受长度均提升，长上下文增益更大。 | 作者重训的实验设置；普通 dense target 不适用。 |
| [DPara](speculative-algorithm-survey.html#paper-dpara) → [PaPaSpec](speculative-algorithm-survey.html#paper-papaspec) | 相近 / 互补 | 跨轮流水线 | 二者都在验证期间预计算下一轮；PaPaSpec 进一步按目标层流式到达组织分支，DPara 预计算所有接受边界。 | 没有同条件直接对照；各自主表显示对不同基线的加速。 | 机制相近但实现、硬件和调度不同，不能直接排序。 |
| [TorchSpec](speculative-algorithm-survey.html#paper-torchspec) → [AngelSpec](speculative-algorithm-survey.html#paper-angelspec) | 延续 / 改进 | 训练/部署系统 | AngelSpec 继承 TorchSpec 式的解耦训练/推理资源组织，再加入 MTP、DFly 与 online eval 调度。 | 系统级吞吐与接受长度结果显著，但算法/框架贡献未独立拆分。 | 依赖私有生产天气与未开源 D-cut；归因受系统混杂。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [SpecPilot](speculative-algorithm-survey.html#paper-specpilot) | 外挂 / 适用于 | 引擎级部署 | SpecPilot 把 DFlash2 当作 stock drafter 之一，用成本模型搜索树/权重/验证/批处理修改。 | H100 单请求 Qwen3.8-27B/DFlash2 3.95× → 8.86×；sealed gain 2.13× vs stock。 | 高搜索成本；依赖部署；收益归因到多组件组合。 |
| [DSpark](speculative-algorithm-survey.html#paper-dspark) → [SpecPilot](speculative-algorithm-survey.html#paper-specpilot) | 外挂 / 适用于 | 引擎级部署 | SpecPilot 也对 FP8 Qwen3.8-27B/DSpark 做 batch 级树/节点预算/调度优化。 | H100 FP8 batching 1.94× sealed gain；batch 中单一树可能变慢。 | 系统迁移和非独立归因；未验证生产尾延迟。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [DeLS-Spec](speculative-algorithm-survey.html#paper-dels-spec) | 复用 / 读取 | 升级成本 / 局部条件 | 冻结 DFlash checkpoint，外挂独立短上下文 local head；可低成本升级已有 DFlash/DSpark release。 | 4B 3.18×/3.92→3.38×/4.18；8B 3.23×/3.90→3.35×/4.14。 | 只增强 DFlash baseline；不能与完整 DSpark scheduler / seq head 横比。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [DLoop](speculative-algorithm-survey.html#paper-dloop) | 外挂 / 适用于 | 验证频率 | loop gate 可套在 DFlash 等并行 drafter 上，多个 draft stage 后再一次性验证。 | DLoop 报告跨 drafter 接受长度 +12%–102%、speedup +5%–41%。 | 额外 draft 成本、累积 KV 显存与 gate 校准。 |
| [DSpark](speculative-algorithm-survey.html#paper-dspark) → [DLoop](speculative-algorithm-survey.html#paper-dloop) | 外挂 / 适用于 | 验证频率 | loop gate 可套在 DSpark 上，多个 draft stage 后再一次性验证。 | DLoop 报告跨 drafter 接受长度 +12%–102%、speedup +5%–41%。 | 额外 draft 成本、累积 KV 显存与 gate 校准。 |
| MTP → [DLoop](speculative-algorithm-survey.html#paper-dloop) | 外挂 / 适用于 | 验证频率 | loop gate 可套在 MTP 等公共 drafter 上，多个 draft stage 后再一次性验证。 | DLoop 报告跨 drafter 接受长度 +12%–102%、speedup +5%–41%。 | 额外 draft 成本、累积 KV 显存与 gate 校准。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → DDTree | 延续 / 改进 | 树形覆盖 / 验证范围 | 在 DFlash 边际上引入树形候选结构，扩展验证范围。 | JetSpec / LibraSpec 的关键基线；树覆盖可换取更高接受前缀。 | 树构造与共享前缀验证开销；branch-agnostic marginal 的路径一致性问题。 |
| [DSpark](speculative-algorithm-survey.html#paper-dspark) → [DPara](speculative-algorithm-survey.html#paper-dpara) | 延续 / 改进 | 跨轮并行 / 验证等待 | DPara 在 DSpark 并行骨干与 AR 头上加入验证期间预计算与接受边界预测，AR head 冻结。 | DPara 报告相对 DSpark 的吞吐提升与验证重叠收益。 | 只微调骨干；额外 GPU、预测回退与流水线复杂度。 |
| [DFlash](speculative-algorithm-survey.html#paper-dflash) → [DPara](speculative-algorithm-survey.html#paper-dpara) | 复用 / 读取 | 跨轮并行 / 验证等待 | DPara 使用 DFlash 式 M-DFlash 并行骨干，并保留 DSpark AR head。 | M-DFlash 替换 DSpark 骨干的消融中，平均 τ 从 3.62 升到 4.73。 | 只适配骨干；仍需 DSpark 头、额外 GPU 与数据生成。 |

#### 升级方式与训练成本

↳

从主前作到本工作的升级成本

**免训**：不改模型权重，直接套用已有 drafter/候选；**轻量训练**：冻结主体，只训练小头或局部头；**重训**：训练 drafter、head 或特征编码；**系统级**：主要改训练/推理管线，模型权重仍按原流程训练。

20 篇中：**4** 免训 · **1** 轻量训练 · **14** 重训 · **1** 系统级

| 方法 | 主前作 / 基线 | 升级方式 | 训练部件 | 成本 / 依据 |
|----|----|----|----|----|
| [**AcceptMoE**](speculative-algorithm-survey.html#paper-acceptmoe) | EAGLE-3 | 免训 | 无新增训练；用已有 drafter 的路由追踪估计 commitment，验证时剪枝专家集合 | **—**推理期系统与验证器改动 |
| [**LibraSpec**](speculative-algorithm-survey.html#paper-libraspec) | [DFlash](speculative-algorithm-survey.html#paper-dflash) / DDTree | 免训 | 无新增训练；在线控制器按 marginal gain 选择验证长度 | **—**无新增参数；部署需要动态 verification shape |
| [**ASD**](speculative-algorithm-survey.html#paper-asd) | [DSpark](speculative-algorithm-survey.html#paper-dspark) / EAGLE-3 | 免训 | 无新增训练；改写 verifier 提交规则，允许有界局部 regret | **—**推理期；需要按 workload 校准质量边界 |
| [**SpecPilot**](speculative-algorithm-survey.html#paper-specpilot) | [DFlash-2](speculative-algorithm-survey.html#paper-dflash) / [DSpark](speculative-algorithm-survey.html#paper-dspark) | 免训 | 无新增训练；直接加载 stock drafter，搜索 tree / 权重 / 验证 / 批处理配置 | **—**系统搜索与部署成本，不是模型重训 |
| [**DeLS-Spec**](speculative-algorithm-survey.html#paper-dels-spec) | [DSpark](speculative-algorithm-survey.html#paper-dspark) / [DFlash](speculative-algorithm-survey.html#paper-dflash) | 轻量训练 | 只训练短上下文 local head（RNN / Markov）与 unigram prior；DFlash backbone 冻结 | **低**独立 NTP 训练，单卡 / 小时级；不加载 target 或 DFlash hidden state |
| [**P-EAGLE**](speculative-algorithm-survey.html#paper-p-eagle) | EAGLE-3 | 重训 | 4-layer P-EAGLE drafter（含 mask embedding 与 shared hidden state）；target 冻结 | **高**8×H200；K_train=8，长序列 8K–20K；训练代码未完整公开 |
| [**DFlash**](speculative-algorithm-survey.html#paper-dflash) | 无直接前作 checkpoint；新 block diffusion drafter（对照 EAGLE 类 AR） | 重训 | draft Transformer + target feature fusion；共享的 target embedding / LM head 冻结 | **高**约 800K prompts ×6 epochs；训练 recipe / 代码未开源 |
| [**D²SD**](speculative-algorithm-survey.html#paper-d2sd) | [DFlash](speculative-algorithm-survey.html#paper-dflash) | 重训 | DFlash 首级 drafter + 第二 VP-Drafter（两个 checkpoint）；target 冻结 | **高**两套 drafter；VP-Drafter 训练规模与权重未完整公开 |
| [**JetSpec**](speculative-algorithm-survey.html#paper-jetspec) | [DFlash](speculative-algorithm-survey.html#paper-dflash) / DDTree | 重训 | 约 1.05B 参数的因果并行 head；target 五层 hidden states 作为冻结条件 | **高**Qwen3-8B head 约 1.05B；8×H100；800K prompts |
| [**HyperDFlash**](speculative-algorithm-survey.html#paper-hyperdflash) | [DFlash](speculative-algorithm-survey.html#paper-dflash) | 重训 | DFlash 式 drafter + inherited HC-Gate Reducer；target 冻结 | **高**8×H20；两阶段 300K→150K 各 5 epochs；代码 / 权重未公开 |
| [**DSpark**](speculative-algorithm-survey.html#paper-dspark) | [DFlash](speculative-algorithm-survey.html#paper-dflash) | 重训 | 5-layer drafter + sequential/Markov head + confidence head；embedding / LM head 冻结 | **高**1.3M prompts ×10 epochs；target hidden cache 约 38TB；完整 scheduler 未开源 |
| [**AngelSpec**](speculative-algorithm-survey.html#paper-angelspec) | [TorchSpec](speculative-algorithm-survey.html#paper-torchspec) | 重训 | MTP / TTT 与 DFly 家族按 workload 训练；target 冻结；服务层做路由与验证调度 | **高**生产级 MoE target 训练框架；成本包含多组件和在线评估 |
| [**DPara**](speculative-algorithm-survey.html#paper-dpara) | [DSpark](speculative-algorithm-survey.html#paper-dspark) / [DFlash](speculative-algorithm-survey.html#paper-dflash) | 重训 | 只微调并行骨干（M-DFlash）；AR head 冻结；target 冻结 | **中**训练 1 epoch；4×GB200 配置；推理仍依赖 H800 / 额外 GPU |
| [**DLoop**](speculative-algorithm-survey.html#paper-dloop) | EAGLE-3 / [DFlash](speculative-algorithm-survey.html#paper-dflash) / [DSpark](speculative-algorithm-survey.html#paper-dspark) / MTP | 重训 | loop-aware 训练 drafter，使其适配未验证 token 的自身 hidden state；target 冻结 | **中**训练预算 / 公开代码未完整披露；可覆盖多种 drafter |
| [**D-Loop**](speculative-algorithm-survey.html#paper-d-loop) | [DFlash](speculative-algorithm-survey.html#paper-dflash) | 重训 | 训练共享 diffusion backbone 的 prefix–suffix 联合目标；target 冻结 | **高**不增加第二模型权重，但需共享 backbone 联合训练；训练预算未披露 |
| [**DRelay**](speculative-algorithm-survey.html#paper-drelay) | [DFlash](speculative-algorithm-survey.html#paper-dflash) | 重训 | 联合训练 draft backbone 与 global reader / causal selector；target、token embedding、vocabulary readout 冻结 | **高**训练 reader / selector 与 backbone；训练规模未在精读中完整报告 |
| [**DNeo**](speculative-algorithm-survey.html#paper-dneo) | [DFlash-2](speculative-algorithm-survey.html#paper-dflash) / [DSpark](speculative-algorithm-survey.html#paper-dspark) | 重训 | 训练并行 drafter、MoFA / 特征编码与融合头；target 冻结 | **高**1.6M rollouts 主训练；结构消融 100K；只测 Qwen3-4B |
| [**DFly2**](speculative-algorithm-survey.html#paper-dfly2) | [DFlash](speculative-algorithm-survey.html#paper-dflash) / [DSpark](speculative-algorithm-survey.html#paper-dspark) | 重训 | 训练草稿器（含共享 target sparse cache / index 接口）；target 冻结 | **高**3 layers；989,861 对话 / 7.42B tokens；3 epochs；多目标模型 |
| [**PaPaSpec**](speculative-algorithm-survey.html#paper-papaspec) | D-PACE | 重训 | 训练并行 drafter（三款 target / drafter 组合）与 D-PACE 复训；target 冻结 | **高**约 288 / 488 / 528 个 H100 GPU-hours；五层 target 状态在线提取 |
| [**TorchSpec**](speculative-algorithm-survey.html#paper-torchspec) | 训练基础设施；服务 EAGLE-3 / DFlash / DSpark 等 drafter | 系统级 | 不改模型算法；解耦 target hidden-state 生产与 drafter 训练；drafter 仍需按自身流程训练 | **—**系统基础设施；不是新增模型训练 |

训练部件与成本来自各精读；未报告训练规模的标为相对量级。前史锚点中，DDTree 是在 DFlash 候选上构树，免训；EAGLE-3 / Medusa / D-PACE / MTP 都是需要训练的基线。

Comparable Results

## 同模型同 benchmark 的对照

先看 A 级：来自同一论文、同一张表、同一目标模型和同一 benchmark 的对照。页面不把 B/C 级数字合并成一张总榜。

A

可比性分级

**A 级：**同论文、同表、同目标模型、同 benchmark、同解码模式/预算/后端、同指标。**B 级：**同论文同目标同 benchmark，但预算、温度、后端或训练条件不同。**C 级：**跨论文同目标同 benchmark，但条件不同。**D 级：**单边结果、只相对 AR、理论或代码证据。本页首批集中展示 A 级；C 级仅作条件索引，不合并数值。

#### 评测条件矩阵

按主指标拆成三张表；同一数字的框架、硬件、并发和长度先在这里对齐，再回到 A 级卡片看逐任务数值。HTML 卡片内保留同一组字段。

##### 条件矩阵 1 · 只报告接受长度

这些卡片的数字只有接受长度，不能直接换算成端到端 speedup；它们与框架吞吐尤其不能互换。

| 对照 | 框架 / 运行时 | 硬件 | 并发 / batch | 输入 / 输出长度 | 采样 / 精度 / 执行 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| [DSpark 主表：Qwen3-8B 九项 accepted length](speculative-algorithm-survey.html#compare-dspark-qwen3-8b) | 论文离线评测栈（表注只写 same framework/data，未点名） | 主表未报告 | 主表未报告；延迟实验使用 batch 128 | 主表未报告；延迟实验为 context 512–4096 均值 | 采样：T=1.0；chain-based；block 7；confidence scheduler 关闭；精度：主表未报告；执行：离线评测；未报告 CUDA Graph / 内核细节 | 本卡只报接受长度，没有端到端 speedup。 |
| [DFly2：稀疏长上下文目标](speculative-algorithm-survey.html#compare-dfly2-sparse) | H20 部署；笔记未写具体 serving 引擎，代码入口在 AngelSpec | H20；短文本 1P1D，长上下文 8P1D | 主表未写；部署吞吐 c1–c128（短）/ c1–c32（长） | 上下文 32K / 64K / 128K；最多生成 2K | 采样：greedy；Hy4 sampling T=0.9，其余 T=1；精度：未报告；执行：整部署吞吐；prefill / decode 实例分离 | 本卡只列接受长度；H20 部署吞吐另表。 |

DSpark 与 DFly2 的接受长度不能与任何框架 serving 吞吐互换。

##### 条件矩阵 2 · 单请求 / 固定 batch 的端到端速度

这些速度来自 HF Transformers 或作者自研 GPU 栈；并发和长度记录不统一，不能跨框架直接排名。

| 对照 | 框架 / 运行时 | 硬件 | 并发 / batch | 输入 / 输出长度 | 采样 / 精度 / 执行 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| [DFlash 主表：Qwen3-8B 多任务平均](speculative-algorithm-survey.html#compare-dflash-qwen3-8b) | Hugging Face Transformers（主表）；SGLang / vLLM 另表 | H200 / B200（主表单卡） | 主表并发参数未写；SGLang 服务表另测 c1–c32 | 2048 max new tokens；prompt 长度未写 | 采样：T=0；DFlash b16；EAGLE-3 tree16 / tree60；精度：BF16（主表）；执行：Transformers；主表非 SGLang / vLLM | 4.86× 是 Transformers 主表结果，不是 SGLang serving。 |
| [D²SD 主表：Qwen3-8B 八任务平均](speculative-algorithm-survey.html#compare-d2sd-qwen3-8b) | 作者实现：PyTorch + FlashAttention-2 + FlashInfer + CUDA Graphs | H200 | batch 1 | 未报告 | 采样：T=0 / T=1；γ=16；K=4；精度：BF16；执行：FlashInfer cascade；预热 CUDA Graphs | 自研评测栈；当前代码 batch-size 只支持 1。 |
| [JetSpec 高预算树：Qwen3-8B 七任务](speculative-algorithm-survey.html#compare-jetspec-qwen3-8b) | 自研 Triton 内核；另有 vLLM 分支 | 8×H100 或 B200（离线主表） | 主表未写；服务表 batch 1 / 16 | 未报告 | 采样：T=0；tree budget 256；greedy；精度：BF16（checkpoint）；执行：自研树验证 / 解码内核；vLLM 分支另表 | 主表与 vLLM 分支不是同一实验。 |
| [DNeo 主表：Qwen3-4B 六项任务](speculative-algorithm-survey.html#compare-dneo-qwen3-4b) | 主表未点名；吞吐表用 SGLang / Transformers | H100 | 主表 batch 1；另表 SGLang batch 64、Transformers batch 32 | 未报告 | 采样：T=1；block b=16；精度：未报告；执行：主表与 SGLang / Transformers 吞吐表分开 | 主表 speedup 与 Table 3 并发吞吐不是同一组实验。 |
| [DPara 主表：Qwen3-8B / Qwen3-14B](speculative-algorithm-survey.html#compare-dpara-qwen3-14b) | 作者实现（未点名 serving 框架） | 8×H800（主表） | 主表 batch 1；附录 batch 16 | 未报告；训练数据长度 4096 | 采样：greedy；draft length 7；附录 T=1；精度：未报告；执行：双 GPU / 单 GPU CUDA stream 两种模式 | batch 1–16；没有通用 serving 框架结论。 |
| [DeLS-Spec 主表：Qwen3-4B / 8B](speculative-algorithm-survey.html#compare-dels-qwen3) | Hugging Face Transformers | L20（单卡） | 未报告多 batch / 并发；实验为单卡 | 2048 max new tokens | 采样：T=0 与 T=1；greedy 路径；精度：未报告；执行：CUDA Graphs；greedy 路径融合 Triton | 没有多卡 / 高并发 serving 结果。 |

DFlash 卡片中的 4.86× 属于 Transformers 主表；其他工作也各有温度、预算、树宽和硬件差异。

##### 条件矩阵 3 · 推理框架 / 服务吞吐

ASD、AcceptMoE 是本页 A 级主卡；DFlash、DNeo、DFly2、DSpark 为另表补充，不能与主卡合并，也不是同一负载下的统一服务吞吐榜。

| 对照 | 框架 / 运行时 | 硬件 | 并发 / batch | 输入 / 输出长度 | 采样 / 精度 / 执行 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| [ASD：Qwen3-14B + DSpark-14B](speculative-algorithm-survey.html#compare-asd-qwen3-14b) | vLLM 0.11.0 | L20（单卡主结果）；接受率另测 8×H20 | 单卡、低 batch；参考 adapter 期望 batch 1；无并发 sweep | 未报告 | 采样：greedy；固定配置 (B,g,M)=(8,0.25,2)；精度：主表未报告；8×H20 接受率实验使用 FP4 目标模型；执行：vLLM verifier-side adapter；参考适配器非融合内核 | TPS 是固定工作量测试，不是高并发生产 serving；ASD 非 lossless。 |
| [AcceptMoE：MoE target 的验证与专家预算](speculative-algorithm-survey.html#compare-acceptmoe-moe) | SGLang 0.5.12.post1 | RTX PRO 6000 Blackwell（全驻留）/ RTX 5090（offload） | batch 1（单请求） | 固定输出 256 tokens；输入长度未报告 | 采样：EAGLE-3 tree；标准 SD 基线；精度：未报告统一设置；论文讨论 BF16 与 packed MXFP4 的影响；执行：全驻留开 CUDA Graph；offload 关闭 CUDA Graph / 调度重叠 | 单卡 batch 1；不是严格 lossless。 |
| [DFlash（Qwen3-8B，另表 serving）](speculative-algorithm-survey.html#compare-dflash-qwen3-8b) | SGLang（B200 + FA4 + Spec-v2） | B200（单卡） | c1–c32 | 未在笔记中给出；主表为 2048 max new tokens | 采样：T=0；Math500 服务测试；精度：BF16；执行：FA4 + Spec-v2 overlap；另有 vLLM Table 12 | 主卡 4.86× 是 Transformers；本行不可与主卡合并。 |
| [DNeo（Qwen3-4B，另表 serving）](speculative-algorithm-survey.html#compare-dneo-qwen3-4b) | SGLang / Transformers | H100 | SGLang batch 64；Transformers batch 32 | 未报告 | 采样：T=1；b=16；精度：未报告；执行：两套后端；论文 Table 3 | 主卡是 batch 1；两后端差异很大。 |
| [DFly2（DS-V4.1 等，另表部署）](speculative-algorithm-survey.html#compare-dfly2-sparse) | H20 部署（笔记未写具体引擎） | H20；1P1D / 8P1D | 短文本 c1–c128；长上下文 c1–c32 | 上下文 32K / 64K / 128K；最多生成 2K | 采样：greedy；Hy4 sampling T=0.9；精度：未报告；执行：整部署吞吐；prefill / decode 分离 | Figure 7 是吞吐–每用户 decode speed frontier，不是主卡接受长度。 |
| [DSpark（Qwen3 等，社区 / 生产，补充）](speculative-algorithm-survey.html#compare-dspark-qwen3-8b) | 私有生产栈；社区 vLLM / vLLM-Ascend / SGLang | 多平台；B300 / Ascend NPU 等，未统一 | SGLang 有 BS1 到高并发对照；vLLM-Ascend 未统一给出 | 未统一；不能与 Table 1 的接受长度设置等同 | 采样：未统一；精度：未报告统一精度；执行：FullGraph / compact-SPS / ZOS；非单因子 | Confidence 调度仅在 SGLang 正式落地且默认未开；不能当作 Table 1 的 speedup。 |

补充行不是 A 级对比卡的主表；DSpark 的生产栈不公开，社区结果也不是同一实验。

#### A 级对照总览

点击组名展开完整表；卡片内同时列出条件、表注和来源。

| 对照 | 目标模型 | benchmark | 关键结果 |
|----|----|----|----|
| [**DSpark 主表：Qwen3-8B 九项 accepted length**](speculative-algorithm-survey.html#compare-dspark-qwen3-8b) | Qwen3-8B | GSM8K、MATH、AIME25、MBPP、HumanEval、LiveCodeBench、MT-Bench、Alpaca、Arena-Hard | Qwen3-8B 的 9 个任务上 DSpark 的 τ 均高于 DFlash 与 EAGLE-3；相对 DFlash 的 macro-average +18.4%。 |
| [**DFlash 主表：Qwen3-8B 多任务平均**](speculative-algorithm-survey.html#compare-dflash-qwen3-8b) | Qwen3-8B | 多任务平均（论文 Table 1 / Figure 1 的任务集，具体以原文为准） | DFlash b16 平均 4.86×/τ=6.49；EAGLE-3 tree16 为 1.76×/2.96。 |
| [**D²SD 主表：Qwen3-8B 八任务平均**](speculative-algorithm-survey.html#compare-d2sd-qwen3-8b) | Qwen3-8B | GSM8K、MATH、AIME25、HumanEval、MBPP、LiveCodeBench、MT-Bench、Alpaca | 八任务平均：greedy 模式下 D²SD speedup 4.16→4.98×，sampling 3.43→4.01×；α 分别为 5.31→7.05、4.33→5.45。 |
| [**JetSpec 高预算树：Qwen3-8B 七任务**](speculative-algorithm-survey.html#compare-jetspec-qwen3-8b) | Qwen3-8B | GSM8K、MATH-500、AIME25、HumanEval、MBPP、LiveCodeBench、MT-Bench | 七项任务的 speedup/τ 均高于 DDTree；MATH-500 为 9.64×/τ=10.76（DDTree 8.78/9.81）。 |
| [**DNeo 主表：Qwen3-4B 六项任务**](speculative-algorithm-survey.html#compare-dneo-qwen3-4b) | Qwen3-4B | GSM8K、MATH-500、HumanEval、MBPP、GPQA、MT-Bench | 六项任务 T=1：DNeo 的 speedup 全部高于 DFlash-2 与 DSpark；相对 DFlash-2 的提升约 16.6%–20.7%。 |
| [**DPara 主表：Qwen3-8B / Qwen3-14B**](speculative-algorithm-survey.html#compare-dpara-qwen3-14b) | Qwen3-8B / Qwen3-14B | 七个 math/code/chat 基准（具体名单见原文） | 七任务平均 speedup 为 Qwen3-8B 3.21×、Qwen3-14B 3.52×；但平均 τ 4.43/4.41 低于 DSpark 的 5.36；Qwen3-14B 相对 DSpark 平均 +5.1%。 |
| [**DeLS-Spec 主表：Qwen3-4B / 8B**](speculative-algorithm-survey.html#compare-dels-qwen3) | Qwen3-4B / Qwen3-8B | 多任务平均（论文 Table 1；具体任务集见原文） | Qwen3-4B T0：DFlash 4.63×/τ6.04 → DeLS 4.82×/6.35；Qwen3-8B：4.43×/6.08 → 4.54×/6.31。 |
| [**ASD：Qwen3-14B + DSpark-14B**](speculative-algorithm-survey.html#compare-asd-qwen3-14b) | Qwen3-14B + DSpark-14B | 七个任务（具体名单见原文） | Qwen3-14B + DSpark-14B 的七任务固定工作量吞吐相对严格验证 +3.64%–11.73%（平均 +7.78%）；跨十配置 +3.05%–15.26%。 |
| [**AcceptMoE：MoE target 的验证与专家预算**](speculative-algorithm-survey.html#compare-acceptmoe-moe) | Qwen3-Instruct / Qwen3-Coder / GPT-OSS-120B | GSM8K、MATH500、HumanEval、MBPP（12 个 model-task 组合） | 平均准确率 90.63% vs 90.90%（−0.27pp）；全驻留吞吐约 1.29×、offload 约 2.06×，平均接受长度都约 4.39。 |
| [**DFly2：稀疏长上下文目标**](speculative-algorithm-survey.html#compare-dfly2-sparse) | DS-V4.1 / GLM-5.3 / Hy4 | General、long-context、agent 任务分组平均 | 三个稀疏 target 上 DFly2 的平均接受长度高于重训 DSpark；长上下文增益更大，DS-V4.1 long 由 3.23→3.74（greedy）。 |

#### DSpark 主表：Qwen3-8B 九项 accepted length

A 目标：Qwen3-8B · GSM8K、MATH、AIME25、MBPP、HumanEval、LiveCodeBench、MT-Bench、Alpaca、Arena-Hard Qwen3-8B 的 9 个任务上 DSpark 的 τ 均高于 DFlash 与 EAGLE-3；相对 DFlash 的 macro-average +18.4%。

**条件：**temperature 1.0；fixed block 7；chain-based drafting；confidence scheduler 关闭；同一 framework/data；accepted length τ 含 bonus；9 个任务。

三者的层数/容量不完全匹配：EAGLE-3 为 1 layer TTT7，DFlash/DSpark 为 5 layers + block7；4B 上 DSpark 参数量比 DFlash 多约 5.9%。

| Benchmark     | EAGLE-3 | DFlash | DSpark |
|---------------|---------|--------|--------|
| GSM8K         | 5.30    | 5.33   | 6.17   |
| MATH          | 4.77    | 4.91   | 5.78   |
| AIME25        | 3.91    | 4.07   | 5.01   |
| MBPP          | 3.96    | 4.36   | 5.16   |
| HumanEval     | 4.33    | 4.64   | 5.52   |
| LiveCodeBench | 4.17    | 4.39   | 5.17   |
| MT-Bench      | 2.66    | 3.11   | 3.72   |
| Alpaca        | 2.54    | 2.98   | 3.58   |
| Arena-Hard    | 2.54    | 2.81   | 3.21   |

Table 1 报的是 accepted length τ，不是 speedup；τ 越高越好。

参与论文：[DSpark](speculative-algorithm-survey.html#paper-dspark)、[DFlash](speculative-algorithm-survey.html#paper-dflash) · 来源：[DSpark §4.5 / §5.1 / Table 1](../papers/dspark.md)

#### DFlash 主表：Qwen3-8B 多任务平均

A 目标：Qwen3-8B · 多任务平均（论文 Table 1 / Figure 1 的任务集，具体以原文为准） DFlash b16 平均 4.86×/τ=6.49；EAGLE-3 tree16 为 1.76×/2.96。

**条件：**temperature 0；Transformers；2048 max new tokens；DFlash b16；EAGLE-3 tree16 与 tree60；同一 Qwen3-8B target。

| 方法 / 配置    | Speedup | τ    |
|----------------|---------|------|
| DFlash b16     | 4.86×   | 6.49 |
| EAGLE-3 tree16 | 1.76×   | 2.96 |

平均值来自论文 Table 1。EAGLE-3 tree60 为不同树预算的性能设定（2.02×/τ=3.40），不放进同预算 A 表；其数值保留在 DFlash 卡片中。Figure 1 另有逐任务 speedup，任务集合与平均口径需按原文核对。

参与论文：[DFlash](speculative-algorithm-survey.html#paper-dflash) · 来源：[DFlash §5.1 / Figure 1 / Table 1](../papers/dflash.md)

#### D²SD 主表：Qwen3-8B 八任务平均

A 目标：Qwen3-8B · GSM8K、MATH、AIME25、HumanEval、MBPP、LiveCodeBench、MT-Bench、Alpaca 八任务平均：greedy 模式下 D²SD speedup 4.16→4.98×，sampling 3.43→4.01×；α 分别为 5.31→7.05、4.33→5.45。

**条件：**γ=16，K=4；DFlash、EAGLE-3、D²SD 用同一 Qwen3-8B checkpoint，matching hardware/hyperparameters；greedy T=0 与 sampling T=1；结果取八任务算术平均。

| Regime         | DFlash speedup | D²SD speedup | DFlash α | D²SD α |
|----------------|----------------|--------------|----------|--------|
| Greedy (T=0)   | 4.16×          | 4.98×        | 5.31     | 7.05   |
| Sampling (T=1) | 3.43×          | 4.01×        | 4.33     | 5.45   |

逐任务数值见原文 Table 3；sampling 下 D²SD 并非每个任务都领先。

参与论文：[D²SD](speculative-algorithm-survey.html#paper-d2sd)、[DFlash](speculative-algorithm-survey.html#paper-dflash) · 来源：[D²SD §5.1 / Table 3](../papers/d2sd.md)

#### JetSpec 高预算树：Qwen3-8B 七任务

A 目标：Qwen3-8B · GSM8K、MATH-500、AIME25、HumanEval、MBPP、LiveCodeBench、MT-Bench 七项任务的 speedup/τ 均高于 DDTree；MATH-500 为 9.64×/τ=10.76（DDTree 8.78/9.81）。

**条件：**temperature 0；tree budget 256；JetSpec vs DDTree；Qwen3-8B。

| 任务          | JetSpec speedup / τ | DDTree speedup / τ |
|---------------|---------------------|--------------------|
| GSM8K         | 7.82 / 8.62         | 7.04 / 7.77        |
| MATH-500      | 9.64 / 10.76        | 8.78 / 9.81        |
| AIME25        | 8.78 / 9.82         | 8.33 / 9.24        |
| HumanEval     | 7.12 / 7.78         | 6.31 / 6.96        |
| MBPP          | 6.73 / 7.43         | 6.09 / 6.70        |
| LiveCodeBench | 7.67 / 8.79         | 6.75 / 7.72        |
| MT-Bench      | 4.58 / 5.94         | 4.26 / 5.41        |

DDTree 是论文的关键基线；这里它是外部参考锚点，不计入 20 篇精读。

参与论文：[JetSpec](speculative-algorithm-survey.html#paper-jetspec) · 来源：[JetSpec §9 / Table 2](../papers/jetspec.md)

#### DNeo 主表：Qwen3-4B 六项任务

A 目标：Qwen3-4B · GSM8K、MATH-500、HumanEval、MBPP、GPQA、MT-Bench 六项任务 T=1：DNeo 的 speedup 全部高于 DFlash-2 与 DSpark；相对 DFlash-2 的提升约 16.6%–20.7%。

**条件：**temperature 1；batch 1；H100；block b=16；除 EAGLE-3 用官方权重外，多个并行 drafter 使用相同 target、数据、损失和训练预算。

| 任务      | DFlash-2 speedup / τ | DSpark speedup / τ | DNeo speedup / τ |
|-----------|----------------------|--------------------|------------------|
| GSM8K     | 2.65× / 3.66         | 2.59× / 3.87       | 3.20× / 4.84     |
| MATH-500  | 2.93× / 4.05         | 2.92× / 4.36       | 3.55× / 5.37     |
| HumanEval | 2.56× / 3.53         | 2.58× / 3.85       | 3.09× / 4.67     |
| MBPP      | 2.60× / 3.60         | 2.65× / 3.96       | 3.08× / 4.66     |
| GPQA      | 2.06× / 2.85         | 2.01× / 3.00       | 2.43× / 3.67     |
| MT-Bench  | 1.93× / 2.68         | 1.87× / 2.80       | 2.25× / 3.41     |

T=0 时 DNeo 在 GPQA 与 MT-Bench 上不是最快；这组表只覆盖 Qwen3-4B/H100。

参与论文：[DNeo](speculative-algorithm-survey.html#paper-dneo)、[DFlash](speculative-algorithm-survey.html#paper-dflash)、[DSpark](speculative-algorithm-survey.html#paper-dspark) · 来源：[DNeo §5.1 / Table 2](../papers/dneo.md)

#### DPara 主表：Qwen3-8B / Qwen3-14B

A 目标：Qwen3-8B / Qwen3-14B · 七个 math/code/chat 基准（具体名单见原文） 七任务平均 speedup 为 Qwen3-8B 3.21×、Qwen3-14B 3.52×；但平均 τ 4.43/4.41 低于 DSpark 的 5.36；Qwen3-14B 相对 DSpark 平均 +5.1%。

**条件：**batch 1、greedy、draft length 7、H800；平均速度相对 AR，平均接受长度与 DSpark 对照。

| Target    | DPara speedup | DPara τ | DSpark τ | DPara vs DSpark |
|-----------|---------------|---------|----------|-----------------|
| Qwen3-8B  | 3.21×         | 4.43    | 5.36     | 未给            |
| Qwen3-14B | 3.52×         | 4.41    | 5.36     | +5.1%           |

接受长度低于 DSpark，速度领先来自骨干与验证时间重叠；这是系统结果，需要额外骨干/重叠资源支撑，不能归因给单一 drafter 模块。

参与论文：[DPara](speculative-algorithm-survey.html#paper-dpara)、[DSpark](speculative-algorithm-survey.html#paper-dspark) · 来源：[DPara §5.1 / Table 1](../papers/dpara.md)

#### DeLS-Spec 主表：Qwen3-4B / 8B

A 目标：Qwen3-4B / Qwen3-8B · 多任务平均（论文 Table 1；具体任务集见原文） Qwen3-4B T0：DFlash 4.63×/τ6.04 → DeLS 4.82×/6.35；Qwen3-8B：4.43×/6.08 → 4.54×/6.31。

**条件：**DFlash block-16 checkpoints；T=0 与 T=1；平均 speedup 与平均 τ；同 target/数据/评估流程。

| Target   | Temp | DFlash speedup / τ | DeLS speedup / τ |
|----------|------|--------------------|------------------|
| Qwen3-4B | 0    | 4.63× / 6.04       | 4.82× / 6.35     |
| Qwen3-8B | 0    | 4.43× / 6.08       | 4.54× / 6.31     |
| Qwen3-4B | 1    | 4.03× / 5.30       | 4.14× / 5.51     |
| Qwen3-8B | 1    | 3.72× / 5.15       | 3.81× / 5.37     |

迁移到 DSpark release 的 DFlash block-7 checkpoint 时：4B 3.18×/3.92 → 3.38×/4.18；8B 3.23×/3.90 → 3.35×/4.14；这不等于优于完整 DSpark。

参与论文：[DeLS-Spec](speculative-algorithm-survey.html#paper-dels-spec)、[DFlash](speculative-algorithm-survey.html#paper-dflash) · 来源：[DeLS-Spec §5.1 / Table 1–2](../papers/dels-spec.md)

#### ASD：Qwen3-14B + DSpark-14B

A 目标：Qwen3-14B + DSpark-14B · 七个任务（具体名单见原文） Qwen3-14B + DSpark-14B 的七任务固定工作量吞吐相对严格验证 +3.64%–11.73%（平均 +7.78%）；跨十配置 +3.05%–15.26%。

**条件：**ASD 对比匹配严格 verifier；固定工作量吞吐；不增加 target forward；仍由 target-logit 规则验证。

| 配置 / 范围 | 相对严格验证的吞吐 | 边界 |
|----|----|----|
| Qwen3-14B + DSpark-14B，七任务 | +3.64%–11.73%（平均 +7.78%） | 输出哈希差异 \>95% on GSM8K/MATH-500 |
| DSpark/EAGLE-3/Medusa 十配置 | +3.05%–15.26% | 不是 lossless；质量变化双向 |

ASD 改变的是 verifier/提交规则，不是 drafter；有损性质需要按任务与 drafter 校准。

参与论文：[ASD](speculative-algorithm-survey.html#paper-asd) · 来源：[ASD §1 / §6 / Figure 6](../papers/approximate-speculative-decoding.md)

#### AcceptMoE：MoE target 的验证与专家预算

A 目标：Qwen3-Instruct / Qwen3-Coder / GPT-OSS-120B · GSM8K、MATH500、HumanEval、MBPP（12 个 model-task 组合） 平均准确率 90.63% vs 90.90%（−0.27pp）；全驻留吞吐约 1.29×、offload 约 2.06×，平均接受长度都约 4.39。

**条件：**batch 1、单卡；全驻留 RTX PRO 6000 / offload RTX 5090；SGLang 0.5.12.post1；标准 SD 为 EAGLE-3 tree + natural routing。

| 指标 | AcceptMoE | 标准 SD | 差异 |
|----|----|----|----|
| 12 组平均准确率 | 90.63% | 90.90% | −0.27pp（单组 −1.83 到 +1.22） |
| 全驻留平均吞吐 | 1.290×（1.217–1.339） | 1.00× | 约 +29% |
| offload 平均吞吐 | 2.06× | 1.00× | 约 +106% |
| 平均接受长度 | 约 4.39 | 约 4.39 | 无明显变化 |

不是严格 lossless：受限路由改变 target 分布；证据限于 batch=1、单卡，未报告 KL/长尾质量。

参与论文：[AcceptMoE](speculative-algorithm-survey.html#paper-acceptmoe) · 来源：[AcceptMoE §5.1 / Table 1–2](../papers/acceptmoe.md)

#### DFly2：稀疏长上下文目标

A 目标：DS-V4.1 / GLM-5.3 / Hy4 · General、long-context、agent 任务分组平均 三个稀疏 target 上 DFly2 的平均接受长度高于重训 DSpark；长上下文增益更大，DS-V4.1 long 由 3.23→3.74（greedy）。

**条件：**block length 5；长上下文包含 32K/64K/128K；H20；作者按同一数据/目标/步数重训 DSpark/DFlash 对照；接受长度取多次运行平均。

| Target  | DSpark general | DFly2 general | DSpark long | DFly2 long  |
|---------|----------------|---------------|-------------|-------------|
| DS-V4.1 | 3.81 / 3.51    | 4.12 / 3.88   | 3.23 / 2.79 | 3.74 / 3.32 |
| GLM-5.3 | 3.68 / 3.35    | 3.96 / 3.69   | 3.05 / 2.64 | 3.85 / 3.36 |
| Hy4     | 3.81 / 3.73    | 3.96 / 3.95   | 3.20 / 3.01 | 3.63 / 3.46 |

每格为 greedy / sampling 的平均每轮提交 token 数；不是速度倍率。匹配每用户速度的吞吐另有部署级结果。

参与论文：[DFly2](speculative-algorithm-survey.html#paper-dfly2)、[DSpark](speculative-algorithm-survey.html#paper-dspark) · 来源：[DFly2 §5.1 / Table 6–7](../papers/dfly2.md)

C 级索引：同目标模型 / 部分同名 benchmark 的跨论文工作

这些论文共享目标模型或部分 benchmark 名称，但温度、草稿预算、任务集合、硬件和后端不同。该表只作为条件化定位，不合并数值，也不排序。

| 目标模型 | 参与工作 | 共同 / 重叠任务 | 条件差异 | 说明 |
|----|----|----|----|----|
| Qwen3-8B | [DSpark](speculative-algorithm-survey.html#paper-dspark)、[DFlash](speculative-algorithm-survey.html#paper-dflash)、[D²SD](speculative-algorithm-survey.html#paper-d2sd)、[JetSpec](speculative-algorithm-survey.html#paper-jetspec)、[DPara](speculative-algorithm-survey.html#paper-dpara)、[D-Loop](speculative-algorithm-survey.html#paper-d-loop)、[DRelay](speculative-algorithm-survey.html#paper-drelay)、[PaPaSpec](speculative-algorithm-survey.html#paper-papaspec) | GSM8K、MATH / MATH-500、AIME25、HumanEval、MBPP、LiveCodeBench、MT-Bench、Alpaca 中的多项 | DSpark 是 9 tasks/T=1/block7；DFlash 是 T=0 平均；D²SD 是 γ=16/K=4；JetSpec 是 tree budget 256；DPara 是 batch1/7 tasks；D-Loop、DRelay 为 8 tasks；PaPaSpec 含额外 GPU/分支。 | 同目标模型和部分同名任务，但温度、预算、硬件、任务集合和指标不同；不能把此表当作统一成绩单。 |
| Qwen3-4B | [DSpark](speculative-algorithm-survey.html#paper-dspark)、[DFlash](speculative-algorithm-survey.html#paper-dflash)、[DNeo](speculative-algorithm-survey.html#paper-dneo)、[DeLS-Spec](speculative-algorithm-survey.html#paper-dels-spec)、[D-Loop](speculative-algorithm-survey.html#paper-d-loop)、[DRelay](speculative-algorithm-survey.html#paper-drelay) | GSM8K、MATH-500、HumanEval、MBPP、MT-Bench 等 | DNeo 是 6 tasks/T=1/b=16/H100；DSpark 是 9 tasks/T=1/block7；DFlash 是 T=0 平均；DeLS 用 block16 checkpoint；D-Loop/DRelay 为 8 tasks。 | DNeo 主表相对 DFlash-2/DSpark 的对照最完整；其他工作不宜与它直接合并。 |
| Qwen3-14B | [DSpark](speculative-algorithm-survey.html#paper-dspark)、[DPara](speculative-algorithm-survey.html#paper-dpara)、[ASD](speculative-algorithm-survey.html#paper-asd) | 数学、代码、对话任务中的多项 | DSpark 是模型质量表；DPara 是 H800 batch1 系统结果；ASD 是 Qwen3-14B+DSpark 的近似 verifier 对照。 | 目标模型相同，但比较对象分别是 drafter、pipeline 和 verifier，指标也不同。 |
| DS-V4.1 / GLM-5.3 / Hy4 | [DFly2](speculative-algorithm-survey.html#paper-dfly2) | general / long-context / agent 任务组 | DFly2 绑定稀疏 target 的缓存与索引接口；普通 dense attention target 没有同样的可复用物件。 | 这是长上下文系统族，不宜与 Qwen3-8B 的通用 benchmark 结果合并。 |
| Qwen3-Instruct/Coder / GPT-OSS-120B | [AcceptMoE](speculative-algorithm-survey.html#paper-acceptmoe) | GSM8K、MATH500、HumanEval、MBPP | MoE target 的验证成本由专家并集/offload 决定；batch=1、单卡；改变路由器会影响分布。 | 只比较验证侧的成本/质量，不能与 dense target 的草稿器表混用。 |

Track 01

## 因果、树与目标特征

块扩散给了一次 forward 的并行提案，但块内位置缺少因果依赖。此处沿着因果恢复、树形分支、候选修复和目标特征条件化继续演化。

9 篇 因果与树

↳

这一线在优化什么

优化维度：块内因果、树形覆盖、候选修复、目标特征利用。

**DFlash**针对 AR draft 串行 无损 Block diffusion Target KV injection Block proposal 用 target feature 条件化的 block diffusion drafter 一次并行生成整块候选，把草稿延迟从串行步数中解放出来。 主优化：块扩散 / 并行提案 · 升级：重训（高） · 直接对照 6 组

DFlash: Block Diffusion for Flash Speculative Decoding · 2026

##### 起点与前作

EAGLE 类 drafter 仍逐 token 串行；单链草稿在首个 mismatch 后丢掉整个后缀。Block diffusion 独立生成质量不足，但作为低延迟 proposal 不必承担最终分布。

##### 基础思路

masked block 一次预测多个位置；target 多层 feature 经每层 KV injection 进入 drafter，使块内位置在并行前向中读到 target 条件。最终输出仍由 target 按 token-level 合同验证。

##### 相对前作

从 EAGLE 类 AR drafter 转向 target-conditioned block diffusion proposal。既降低 draft 延迟，也通过 target 特征提高接受长度。

##### 升级方式

重训 成本 高 前作：无直接前作 checkpoint；新 block diffusion drafter（对照 EAGLE 类 AR）

训练部件：draft Transformer + target feature fusion；共享的 target embedding / LM head 冻结

成本依据：约 800K prompts ×6 epochs；训练 recipe / 代码未开源

##### 报告效果

- Qwen3-8B、temperature 0、Transformers、2048 max new tokens：DFlash b16 平均 4.86×/τ=6.49；EAGLE-3 tree16 为 1.76×/2.96，tree60 为 2.02×/3.40。
- 采样温度升高时接受长度和 speedup 都会回落；Qwen3-8B T=1 时约 4.03×/τ=5.48。

##### 代价与边界

训练不可复现；块内因果依赖弱导致后缀接受率下降；固定 block 不适应所有负载；高并发/开放式采样下增益变窄；端到端结果含系统组件。

##### 证据

论文 + 公开 checkpoint/code；训练数据、监督细节和系统归因留有缺口。

同条件对照：[DFlash 主表](speculative-algorithm-survey.html#compare-dflash-qwen3-8b)[DSpark 主表](speculative-algorithm-survey.html#compare-dspark-qwen3-8b)[D²SD 主表](speculative-algorithm-survey.html#compare-d2sd-qwen3-8b)[DNeo 主表](speculative-algorithm-survey.html#compare-dneo-qwen3-4b)[DeLS-Spec 主表](speculative-algorithm-survey.html#compare-dels-qwen3)[DFly2](speculative-algorithm-survey.html#compare-dfly2-sparse)

来源：[DFlash 精读](../papers/dflash.md)

**DSpark**针对 块内因果缺失 验证预算固定 无损 Semi-AR Confidence scheduling STS Production adaptation 在并行 block 上加轻量顺序头补齐后缀依赖，并用 confidence 调度按负载裁剪验证预算。 主优化：后缀因果 + 验证长度调度 · 升级：重训（高） · 直接对照 6 组

DSpark：置信度调度的半自回归推测解码 · 2026

##### 起点与前作

并行 block 的后缀接受率随长度衰减；固定长验证在高并发下占用 target batch capacity；接受长度与系统吞吐不是同一个目标。

##### 基础思路

并行 backbone + 轻量 Markov/RNN sequential head，保留并行主干；confidence head 估计位置 survival，STS 校准后结合 SPS 成本表选择验证预算；生产栈进一步做两步延迟 relay 与 overlap。

##### 相对前作

DFlash 固定 block/固定 verify → semi-AR drafter + confidence-driven adaptive verify。同一方法横跨模型质量与验证预算两层。

##### 升级方式

重训 成本 高 前作：[DFlash](speculative-algorithm-survey.html#paper-dflash)

训练部件：5-layer drafter + sequential/Markov head + confidence head；embedding / LM head 冻结

成本依据：1.3M prompts ×10 epochs；target hidden cache 约 38TB；完整 scheduler 未开源

##### 报告效果

- 4 targets × 9 benchmarks、temperature 1.0、fixed block 7、confidence off：Qwen3-4B/8B/14B 的 macro-average accepted length 相对 DFlash 为 +16.3%/+18.4%/+18.3%，相对 EAGLE-3 为 +30.9%/+26.7%/+30.0%（以 Table 1 为准）。
- 生产 replay 报告吞吐/交互 frontier 外移；SGLang compact 路径显示高并发时可按请求压紧验证窗口，但默认 static 仍关闭 Confidence。

##### 代价与边界

4B 上比 DFlash 多约 5.9% 参数；生产吞吐与调度、内核、模型版本混杂；vLLM 正式路径未接 Confidence，SGLang 默认静态；低并发/小 batch 时动态裁剪可能没有收益。

##### 证据

Table 1 模型质量证据较强；production scheduler 的纯归因弱；社区接入状态随版本变化。

同条件对照：[DSpark 主表](speculative-algorithm-survey.html#compare-dspark-qwen3-8b)[DNeo 主表](speculative-algorithm-survey.html#compare-dneo-qwen3-4b)[DPara 主表](speculative-algorithm-survey.html#compare-dpara-qwen3-14b)[DFly2](speculative-algorithm-survey.html#compare-dfly2-sparse)[DeLS-Spec 主表](speculative-algorithm-survey.html#compare-dels-qwen3)[ASD](speculative-algorithm-survey.html#compare-asd-qwen3-14b)

来源：[DSpark 精读](../papers/dspark.md)

**D²SD**针对 单链覆盖不足 首错后后缀浪费 无损 Confidence-guided branches Variable-prefix drafter Shared-prefix recovery 先用 confidence 找最可能拒绝的边界，再让第二个 variable-prefix drafter 在这些边界批量修复后缀。 主优化：首错后恢复 / 共享前缀分支 · 升级：重训（高） · 直接对照 1 组

D²SD: Accelerating Speculative Decoding with Dual Diffusion Draft Models · 2026

##### 起点与前作

DFlash 的单条 block 在第一个 mismatch 后丢弃后缀；盲目加长 block 或均匀多采样会撞 block scaling wall，并浪费 verify budget。

##### 基础思路

DFlash 首 block 输出逐位置 confidence，用它构造可能拒绝边界；第二个 variable-prefix drafter 为这些边界生成共享前缀分支；target 用 cascade tree 一次验证并提交最长 accepted prefix。

##### 相对前作

从单链 block proposal 到 confidence-guided shared-prefix recovery。多一个 drafter 与 cascade 验证成本，换更高的接受前缀。

##### 升级方式

重训 成本 高 前作：[DFlash](speculative-algorithm-survey.html#paper-dflash)

训练部件：DFlash 首级 drafter + 第二 VP-Drafter（两个 checkpoint）；target 冻结

成本依据：两套 drafter；VP-Drafter 训练规模与权重未完整公开

##### 报告效果

- Qwen3-8B 八任务平均：greedy T=0 时 DFlash 4.16×/α=5.31 → D²SD 4.98×/7.05；sampling T=1 时 3.43×/4.33 → 4.01×/5.45。
- GPT-OSS-20B 也有平均增益；sampling 下个别任务并不领先，说明每任务严格最优不成立。

##### 代价与边界

confidence 校准证据有限；第二个 drafter 和 cascade attention 增加成本；variable-prefix 训练配方与 checkpoint 配置存在复现缺口；GPT 采样下部分任务不领先。

##### 证据

Qwen3-8B 八任务同目标对照较完整；confidence 与训练配方未完全隔离，checkpoint/config 说明不完全。

同条件对照：[D²SD 主表](speculative-algorithm-survey.html#compare-d2sd-qwen3-8b)

来源：[D²SD 精读](../papers/d2sd.md)

**JetSpec**针对 树路径条件不一致 因果条件不足 无损 Causal-parallel head High-budget tree Cumulative-logprob tree 在 block 并行 head 的深度维加因果掩码，使一次前向内的树主干更接近 AR，再用累计概率扩树。 主优化：路径一致性 / 高预算树 · 升级：重训（高） · 直接对照 1 组

JetSpec：打破推测解码扩展上限的并行树草稿 · 2026

##### 起点与前作

DDTree/DFlash 式 tree 的 per-position marginal 可能拼出路径不一致的候选；高树预算下，分支质量与 rank-1 主干保真限制扩展。

##### 基础思路

冻结 target，融合多层 feature；一个并行 head 用 depth-wise causal mask 锚定 rank-1 主干，同时保持 one-forward 多头；按累计 log-prob 选节点构树，再由 target 验证。

##### 相对前作

从 block diffusion 的边际树改为 causal-parallel head + 累计概率树。主要改善 rank-1 主干和路径一致性，并对深度损失权重更稳。

##### 升级方式

重训 成本 高 前作：[DFlash](speculative-algorithm-survey.html#paper-dflash) / DDTree

训练部件：约 1.05B 参数的因果并行 head；target 五层 hidden states 作为冻结条件

成本依据：Qwen3-8B head 约 1.05B；8×H100；800K prompts

##### 报告效果

- Qwen3-8B、temperature 0、tree budget 256：MATH-500 为 9.64×/τ=10.76（DDTree 8.78/9.81），MT-Bench 为 4.58×/5.94。
- 高预算下优于 DDTree，但收益随树预算扩展，不代表接受长度无上限。

##### 代价与边界

off-argmax 分支不是完整的 branch-wise 条件化；公开 vLLM 树路径只支持 greedy；自研 tree attention/kernel、约 1.049B head；非贪心无损路径未复现。

##### 证据

论文多任务 high-budget 表 + 因果 head 消融；非贪心实现和训练复现不足。

同条件对照：[JetSpec 高预算树](speculative-algorithm-survey.html#compare-jetspec-qwen3-8b)

来源：[JetSpec 精读](../papers/jetspec.md)

**HyperDFlash**针对 HC 特征不对齐 MTP 后位误差 无损 Architecture-aware HC alignment KL distillation 把 block diffusion drafter 的条件接口对齐到 DeepSeek-V4 的 Hyper-Connection 表示，并用少量 KL 蒸馏约束前几个位置。 主优化：架构特征对齐 / 接受长度 · 升级：重训（高） · 未列入 A 级对照

HyperDFlash: 面向 Hyper-Connection 的块并行推测解码 · 2026

##### 起点与前作

通用 DFlash drafter 与超连接 target 的最终残差路径不对齐；MTP 的后位误差会累积；target feature 的注入需要按模型架构改写。

##### 基础思路

对齐 pre-collapse residual 与 gated reducer，继承目标 reducer 的参数高效实现；在 block drafter 中加入前位 KL distillation。目标模型冻结，只训练 draft 侧。

##### 相对前作

vanilla DFlash 的通用特征/头假设 → target-specific HC 接口；优化 target conditioning 质量，不改变 verification 合同。

##### 升级方式

重训 成本 高 前作：[DFlash](speculative-algorithm-survey.html#paper-dflash)

训练部件：DFlash 式 drafter + inherited HC-Gate Reducer；target 冻结

成本依据：8×H20；两阶段 300K→150K 各 5 epochs；代码 / 权重未公开

##### 报告效果

- 7 个公开 benchmark、non-thinking、T=0：τ 2.14→3.69、speedup 1.73→2.80 vs vanilla DFlash(6)；vs matched MTP(6) 3.08→3.69、1.76→2.80。
- think-high 模式同样报告领先；全部表单元最优，但无误差条或显著性检验。

##### 代价与边界

架构特化；reducer、KL、conditioning 已打包，组件因果未拆分；无公开复现/生产 latency；缺少误差条。

##### 证据

面向 DeepSeek-V4 HC 的系统实例；主表支持整体 bundle，组件独立收益弱。

来源：[HyperDFlash 精读](../papers/hyperdflash.md)

**D-Loop**针对 块内前缀条件缺失 repetition trap 无损 Prefix conditioning Looped diffusion Repetition trap 在 diffusion block 内先 reveal 已选前缀，再让共享 backbone 重生成后缀，缓解重复陷阱和缺少 left-to-right 条件的问题。 主优化：块内前缀条件 / 接受长度 · 升级：重训（高） · 未列入 A 级对照

D-Loop: Looped Diffusion Drafting for Speculative Decoding · 2026

##### 起点与前作

DFlash 块内位置共享同一 anchor，后续位置缺少前缀条件，出现 repetition trap；目标按连续前缀接受，重复或错误后缀会浪费验证。

##### 基础思路

共享参数的第一遍产出 block；reveal 已选前缀后再运行 backbone 生成后缀；使用 prefix–suffix loss；不增加第二套模型权重，只增加 loop pass。

##### 相对前作

从单次边际预测 → 前缀条件化的后缀重生成。用额外 draft 计算换 accepted prefix 长度。

##### 升级方式

重训 成本 高 前作：[DFlash](speculative-algorithm-survey.html#paper-dflash)

训练部件：训练共享 diffusion backbone 的 prefix–suffix 联合目标；target 冻结

成本依据：不增加第二模型权重，但需共享 backbone 联合训练；训练预算未披露

##### 报告效果

- Qwen3-8B 八个数据集通常超过 DFlash/DSpark；平均接受长度约 greedy 8.11 / sampling 6.37，对应约 5.67× / 4.45×。

##### 代价与边界

额外 loop pass；低接受任务/温度下可能不划算；prefix reveal 与 gate 增加调度；代码未发布；收益取决于负载；与 DSpark 的参数量和训练条件不完全统一。

##### 证据

Table 5/6 与 repetition 统计；lossless 合同；缺少 runtime code。

来源：[D-Loop 精读](../papers/d-loop.md)

**DRelay**针对 早期候选选择错误 无损 Global reader Causal selector Candidate repair 读取整个候选块，用 global reader + causal selector 在 verify 前修复早期选错的 token，延长正确前缀。 主优化：候选修复 · 升级：重训（高） · 未列入 A 级对照

DRelay: Global Draft Context for Prefix-Aware Parallel Speculative Decoding Repair · 2026

##### 起点与前作

候选池里可能已有正确 token，但并行或局部选择在早期选错，后续被丢弃；prefix-aware 修复不足。

##### 基础思路

全块候选上下文 + causal selector；使用 support/repair loss；在 target verify 前改写早期选择，同时保持原 proposal/verify 合同。

##### 相对前作

从局部独立选择、不再修改 → global context repair。提高 effective prefix，不增加 target model 本体。

##### 升级方式

重训 成本 高 前作：[DFlash](speculative-algorithm-survey.html#paper-dflash)

训练部件：联合训练 draft backbone 与 global reader / causal selector；target、token embedding、vocabulary readout 冻结

成本依据：训练 reader / selector 与 backbone；训练规模未在精读中完整报告

##### 报告效果

- Qwen3-4B/8B、8 tasks：相对 DFlash speedup +14.7%–16.8%；相对 Domino +8.7%–9.3%；相对 DSpark +8.1%–9.3%。
- 并发 32 时 Qwen3-4B/8B 在 AIME25/HumanEval 达 2.34×/2.27×、2.63×/2.89× vs AR。

##### 代价与边界

候选池必须含正确 token；H×K 候选状态与 selector 计算；训练信号和权重；无公开 code commit；高并发、温度和 block length 的敏感性未系统分析。

##### 证据

八个 benchmark、同 target/temperature/硬件 Table 1；selector 运行时成本未完全拆分。

来源：[DRelay 精读](../papers/drelay.md)

**DeLS-Spec**针对 局部短上下文依赖缺失 重训成本高 无损 Frozen DFlash Local RNN/Markov head Prior correction 冻结 DFlash，只训练很小的短上下文 local head，再用先验校正后的 logit 融合低成本增强已有 checkpoint。 主优化：局部因果 / 低成本升级 · 升级：轻量训练（低） · 直接对照 1 组

DeLS-Spec：解耦长短上下文的并行推测草拟 · 2026

##### 起点与前作

DFlash 的纯并行 block 缺少局部依赖；重新训练强 drafter 代价高；DSpark 发布的 DFlash checkpoint 仍可被低成本增强。

##### 基础思路

冻结 DFlash 作为长上下文 expert；训练 RNN/Markov local head 处理短上下文；融合 logits 并减去重复的 unigram prior，默认 α=β=0.3。不改变 verifier 或 scheduler。

##### 相对前作

从重新训练/联训新 drafter → 给既有 DFlash checkpoint 外挂短上下文专家。主要提升 proposal quality，并降低升级成本。

##### 升级方式

轻量训练 成本 低 前作：[DSpark](speculative-algorithm-survey.html#paper-dspark) / [DFlash](speculative-algorithm-survey.html#paper-dflash)

训练部件：只训练短上下文 local head（RNN / Markov）与 unigram prior；DFlash backbone 冻结

成本依据：独立 NTP 训练，单卡 / 小时级；不加载 target 或 DFlash hidden state

##### 报告效果

- Qwen3-4B T0：DFlash 4.63×/τ6.04 → DeLS 4.82×/6.35；Qwen3-8B：4.43×/6.08 → 4.54×/6.31；T1 也有小幅稳定增益。
- 挂到 DSpark 发布的 DFlash block-7 baseline checkpoint：4B 3.18×/3.92 → 3.38×/4.18；8B 3.23×/3.90 → 3.35×/4.14。

##### 代价与边界

固定融合系数、只利用短上下文；增益不大，不能替代完整 DSpark；未与 DSpark sequential/confidence/scheduler 做同条件对比；local head 训练与移植成本。

##### 证据

同 DFlash 设置对照清楚；DSpark release 资产迁移有直接证据；跨模型/长上下文仍有限。

同条件对照：[DeLS-Spec 主表](speculative-algorithm-survey.html#compare-dels-qwen3)

来源：[DeLS-Spec 精读](../papers/dels-spec.md)

**DNeo**针对 target 特征坐标混合 拒绝后缀特征丢弃 无损 MoFA Feature encoding Rejected-suffix memory Prefix-only attention 沿目标层深度对隐藏特征逐坐标加权，并把上一轮被拒绝后缀的 target 特征作为下一轮可检索记忆。 主优化：目标特征 / 拒绝记忆 · 升级：重训（高） · 直接对照 1 组

DNeo：并行草稿器需要更好的目标特征编码 · 2026

##### 起点与前作

并行 drafter 虽然读取 target hidden states，但稠密投影会混合不同特征坐标；层选择与特征编码可能破坏坐标含义；被拒绝后缀的 target 特征通常被丢弃。

##### 基础思路

MoFA 为每个目标层学习一个标量权重，沿层相加而不跨特征坐标混合；对 rejected suffix 再做 MoFA 编码并通过跨注意力供下一轮草稿读取；移除块内双向自注意力，使用 2-tap 卷积与融合头补局部依赖。

##### 相对前作

从通用 feature projection/单轮条件 → 保坐标的层加权编码 + rejected suffix memory。优化 proposal quality，不改变 verify 合同。

##### 升级方式

重训 成本 高 前作：[DFlash-2](speculative-algorithm-survey.html#paper-dflash) / [DSpark](speculative-algorithm-survey.html#paper-dspark)

训练部件：训练并行 drafter、MoFA / 特征编码与融合头；target 冻结

成本依据：1.6M rollouts 主训练；结构消融 100K；只测 Qwen3-4B

##### 报告效果

- Qwen3-4B、T=1、batch1、H100、b=16、六项任务：DNeo 在 GSM8K 3.20×/τ4.84、MATH-500 3.55×/5.37 等六项均最快；DFlash-2 为 2.65/3.66、DSpark 为 2.59/3.87（GSM8K）。
- DNeo 相对 DFlash-2 的六任务 speedup 提升约 16.6%–20.7%；T=0 时 GPQA/MT-Bench 不再最快。

##### 代价与边界

仅 Qwen3-4B；无公开代码/commit；rejected memory 的增量在不同表有 +0.182/+0.189 口径差；target layer selection 跨模型泛化未知；并发结果依赖后端。

##### 证据

同 target 六任务主表 + 消融；缺跨模型/硬件与代码。

同条件对照：[DNeo 主表](speculative-algorithm-survey.html#compare-dneo-qwen3-4b)

来源：[DNeo 精读](../papers/dneo.md)

Track 02

## 并行执行与跨轮流水线

草稿器接受率不低时，瓶颈转移到时间线：把串行 draft 压成一次 forward，或在 target 验证期间提前准备下一块。

3 篇 并行流水线

↳

这一线在优化什么

优化维度：draft 前向次数、验证期间的重叠、额外硬件与显存条件。

**P-EAGLE**针对 EAGLE draft 串行 无损 Parallel MTP EAGLE target hidden states mask precompute 把 EAGLE 的多步自回归草稿改成一次并行 MTP 前向，保留 target hidden-state 条件化。 主优化：草稿并行 / draft latency · 升级：重训（高） · 未列入 A 级对照

P-EAGLE: Parallel-Drafting EAGLE with Scalable Training · 2026

##### 起点与前作

EAGLE 的接受率高，但 K 个草稿 token 需要 K 次 drafter 前向；训练长上下文时，mask 构造与序列切分又会放大训练成本。

##### 基础思路

冻结 target；把 NTP 位置和多个 MTP 位置放进同一次 drafter 输入构造，用共享 hidden state 与 mask token 一次预测多个未来 token。训练侧用 mask 预计算和保持依赖的分片处理长序列。

##### 相对前作

从顺序 feature drafter 改为一次 forward 的并行 feature drafter。改变的是 draft 侧延迟，不改变 target verification 合同。

##### 升级方式

重训 成本 高 前作：EAGLE-3

训练部件：4-layer P-EAGLE drafter（含 mask embedding 与 shared hidden state）；target 冻结

成本依据：8×H200；K_train=8，长序列 8K–20K；训练代码未完整公开

##### 报告效果

- H200 上报告相对强 AR baseline 的 OTPS 最高约 1.36×；9 组设置中接受长度与 1-layer AR 大致匹配或略高。
- 部分 Qwen HumanEval 配置仍可能慢于 AR；并行收益取决于 K、drafter 层数、batch 和 target 模型。

##### 代价与边界

训练代码未完整公开；4-layer drafter 与较长上下文训练有显存/计算成本；并行收益和 verify/batch 配置相互耦合。

##### 证据

论文报告 + 后续 vLLM 集成与公开 checkpoint；组件因果拆分不足，训练复现缺口存在。

来源：[P-EAGLE 精读](../papers/p-eagle.md)

**DPara**针对 验证等待 无损 All acceptance boundaries Verification overlap Light AR head 不预测这轮会接受哪条路径，而是在 target 验证期间预先计算所有接受边界的骨干表示，验证后用轻量 AR 头接上真实 bonus。 主优化：跨轮重叠 / pipeline · 升级：重训（中） · 直接对照 1 组

DPara：并行草稿器与并行投机解码的结合 · 2026

##### 起点与前作

草稿器要等验证完成后才开始下一轮起草，浪费 target forward 窗口；预测接受长度或轨迹又会引入回退。

##### 基础思路

并行 drafter 预计算所有接受边界的表示；验证结束后根据真实接受长度和 bonus 只用轻量 AR 头；backbone 与 verify 使用独立硬件/计算重叠；multi-anchor fine-tuning。

##### 相对前作

从验证后准备下一轮 → 验证期间 precompute all acceptance boundaries。降低等待/空闲时间，而非提高接受长度。

##### 升级方式

重训 成本 中 前作：[DSpark](speculative-algorithm-survey.html#paper-dspark) / [DFlash](speculative-algorithm-survey.html#paper-dflash)

训练部件：只微调并行骨干（M-DFlash）；AR head 冻结；target 冻结

成本依据：训练 1 epoch；4×GB200 配置；推理仍依赖 H800 / 额外 GPU

##### 报告效果

- Qwen3-8B/14B 七个任务平均 3.21×/3.52×；平均 τ 4.43/4.41，低于 DSpark 的 5.36。
- Qwen3-14B 平均相对 DSpark +5.1%，相对 PEARL/SSD +31%/+64%；batch 16 时仍领先，但随着 batch 增大，相对 AR 的加速下降。

##### 代价与边界

需要额外 GPU/并行硬件支撑骨干重叠；更多预计算与调度；接受长度更低；收益来自系统重叠；与 PaPaSpec 没有同条件对比。

##### 证据

论文表格与延迟测量；硬件条件和系统归因明显；跨引擎/跨硬件泛化有限。

同条件对照：[DPara 主表](speculative-algorithm-survey.html#compare-dpara-qwen3-14b)

来源：[DPara 精读](../papers/dpara.md)

**PaPaSpec**针对 目标层 hidden state 等待 batch 接受边界匹配 无损 Cross-round parallelism Per-layer target-state streaming Branch cache Batch placeholders 目标模型还在验证时，草稿器按已到达的目标层隐藏状态提前准备下一块；为不同接受边界缓存候选，批量时用占位分支与修正头补齐。 主优化：跨轮重叠 / 批次调度 · 升级：重训（高） · 未列入 A 级对照

PaPaSpec：大模型还在验证，下一块草稿如何提前写好 · 2026

##### 起点与前作

草稿器要等全部 target layers 和 hidden states 到达才起草下一轮；batch 中每个请求的接受长度不同，全命中概率随并发下降。

##### 基础思路

历史用全部 target 层，当前仍在验证的位置只用已到达的层；候选分支按接受长度/补发 token 缓存；验证后匹配真实边界；batch 用 placeholder branches + Markov correction；可选 CPU/GPU.

##### 相对前作

从 DFlash 式下一轮起草 → layer-streaming cross-round overlap。用额外分支/硬件换等待时间，属于系统级并行。

##### 升级方式

重训 成本 高 前作：D-PACE

训练部件：训练并行 drafter（三款 target / drafter 组合）与 D-PACE 复训；target 冻结

成本依据：约 288 / 488 / 528 个 H100 GPU-hours；五层 target 状态在线提取

##### 报告效果

- Qwen3-8B greedy 表 1：DFlash 4.55×、D-PACE 5.08×、PaPaSpec 5.98×（相对 AR）；PaPaSpec 至少多一张 H100；Qwen3-8B 平均 τ 7.28→7.49（+2.9%）。
- vLLM 单请求 Qwen3-8B 5.78× vs D-PACE 5.26×（+10%）；batch 16/32/64 的结果有升有降，32 路时落后 1.5%–2.3%。

##### 代价与边界

需要额外 GPU/通信；batch 分支可能更慢；placeholder 仍缺少刚补发的真实词；发布状态 blocked（图表目视 QA 未完成）；无公开 code；与 DPara 没有同条件对比。

##### 证据

paper 报告多目标/多并发；部分证据依赖作者双卡环境；代码与视觉 QA 仍有缺口。

来源：[PaPaSpec 精读](../papers/papaspec.md)

Track 03

## 验证预算与提交规则

这一组不主要改变 drafter 质量，而是改变昂贵的 target 侧工作：验证多少个 token、验证多频繁、哪些专家参与，以及哪些 token 允许提交。

4 篇 验证预算

↳

这一线在优化什么

优化维度：target forward 次数、验证 token/节点/专家预算、正确性合同的边界。

**DLoop**针对 每轮验证频率固定 无损 Multi-stage drafting Verify less often Loop gate Cumulative KV 在验证前让草稿器连续写多个 block，用一个 gate 决定继续或停止，最后一次性验证累积块，减少 target forward 次数。 主优化：验证频率 · 升级：重训（中） · 未列入 A 级对照

DLoop: Looped Speculative Decoding · 2026

##### 起点与前作

每个草稿块完成后都立即验证；target forward 昂贵，接受率不低；单 stage 无法按样本和负载决定继续投入。

##### 基础思路

循环执行多个 draft stage，累积未验证 token 与 hidden states，用 acceptance/log-prob gate 决定是否继续，然后一次性 target verify；训练时做 loop-aware training。

##### 相对前作

从每轮一 draft → verify 到 multiple draft stages before verify。优化验证频率，验证合同仍保持。

##### 升级方式

重训 成本 中 前作：EAGLE-3 / [DFlash](speculative-algorithm-survey.html#paper-dflash) / [DSpark](speculative-algorithm-survey.html#paper-dspark) / MTP

训练部件：loop-aware 训练 drafter，使其适配未验证 token 的自身 hidden state；target 冻结

成本依据：训练预算 / 公开代码未完整披露；可覆盖多种 drafter

##### 报告效果

- 论文报告平均接受长度 +12%–102%、wall-clock speedup +5%–41%；Qwen3-8B 平均 speedup 为 greedy 5.02×、sampling 4.03×。

##### 代价与边界

额外 draft 计算和 loop gate 校准；低接受或 target/draft 比例不划算时会亏；累积 KV/hidden state 增加显存；无公开可用 checkpoint/代码；未验证多卡异构部署。

##### 证据

lossless 合同 + Table 1/4；gate 在 Alpaca 有例外；无公开代码。

来源：[DLoop 精读](../papers/dloop.md)

**LibraSpec**针对 验证长度固定 verify cost 不敏感 无损 Dynamic length Marginal gain Confidence proxy 把 diffusion drafter 的固定草稿长度改成逐请求的边际收益判断：多验证一个位置是否值得其成本。 主优化：验证长度 / 边际收益 · 升级：免训 · 未列入 A 级对照

LibraSpec: Dynamic Diffusion-Based Speculative Decoding via Marginal-Gain-Driven Optimization · 2026

##### 起点与前作

固定 block length 不适应样本和负载；学习型 predictor 要训练，且会域外失准；需要显式考虑 verify cost。

##### 基础思路

用 drafter confidence 估计每个位置的目标接受概率，计算新增接受收益与 verify 成本，动态扩展或截断长度；可插拔到 FastdLLM、DFlash、DDTree；无新增训练。

##### 相对前作

从静态长度或启发式 early-stop → 成本感知的边际收益 policy。主要优化 verification 长度，不改变 drafter 本体。

##### 升级方式

免训 前作：[DFlash](speculative-algorithm-survey.html#paper-dflash) / DDTree

训练部件：无新增训练；在线控制器按 marginal gain 选择验证长度

成本依据：无新增参数；部署需要动态 verification shape

##### 报告效果

- 部分数据集：FastdLLM 1.40–3.57× → 2.39–5.45×；DFlash 2.04–6.09× → 2.40–6.52×；DDTree 3.07–8.12× → 3.38–8.49×。
- Qwen2.5-7/14/32B、T0：相对 FastdLLM 平均增加 1.42/1.57/1.29 个 speedup 点；DFlash/DDTree 的额外增益约 0.39–0.69 点。

##### 代价与边界

目标接受概率用 confidence 近似且未校准；verify cost 被当作近似常量；理论最优依赖假设；无公开 code；逐请求长度与 CUDA Graph/批处理形状需要系统改造。

##### 证据

多 drafter/多 target 端到端表；confidence 校准缺；no code。

来源：[LibraSpec 精读](../papers/libraspec.md)

**ASD**针对 严格 first-mismatch 丢后缀 近似 Relaxed verifier Local regret Budgeted commit 允许有界的局部 target-logit mismatch，从而在已实现的新前缀下复用仍为 target-greedy 的后缀。 主优化：提交规则 / 近似验证 · 升级：免训 · 直接对照 1 组

Approximate Speculative Decoding · 2026

##### 起点与前作

严格 first-mismatch 会在一个 token 不符时丢掉 target 已算好的后续结果；只改 drafter 无法改变这个二元规则。

##### 基础思路

局部 target-logit regret gate + 单 block/请求级预算；接受有界 mismatch，并复用在该已实现前缀下仍然 target-greedy 的连续后缀。不新增 drafter，也不增加 target forward。

##### 相对前作

从严格 verifier 到预算化近似 verifier。优化提交规则和 verification rounds，不改变 drafter 结构。

##### 升级方式

免训 前作：[DSpark](speculative-algorithm-survey.html#paper-dspark) / EAGLE-3

训练部件：无新增训练；改写 verifier 提交规则，允许有界局部 regret

成本依据：推理期；需要按 workload 校准质量边界

##### 报告效果

- Qwen3-14B + DSpark-14B，七任务：相对匹配严格验证的固定工作量吞吐 +3.64%–11.73%，平均 +7.78%。
- 跨 DSpark/EAGLE3/Medusa 十个配置：+3.05%–15.26%；GSM8K/MATH-500 输出哈希差异超过 95%，不能当作 lossless。

##### 代价与边界

不是 lossless；局部 regret 不保证语义或任务质量；质量变化双向；主表聚合口径存在冲突；需要逐 workload 校准。

##### 证据

机制有因果支持；质量安全边界明确；公开代码不完整。

同条件对照：[ASD](speculative-algorithm-survey.html#compare-asd-qwen3-14b)

来源：[ASD 精读](../papers/approximate-speculative-decoding.md)

**AcceptMoE**针对 MoE 验证专家并集 offload 传输 近似 MoE Expert union Commitment weighting Offload cache 在 MoE target 的验证阶段估计每个 token 的提交概率，再自适应选择可验证的专家集合，减少专家并集与 offload 传输。 主优化：MoE 验证成本 / 专家访存 · 升级：免训 · 直接对照 1 组

AcceptMoE · 2026

##### 起点与前作

MoE target 的验证成本由所有候选 token 的 top-k 专家并集决定；被拒绝分支仍会触发专家权重访存；固定 expert budget 不适应模型和任务。

##### 基础思路

由 router/commitment 概率估计每个位置的贡献；用需求分布与有效秩自适应决定专家集合大小；在允许集合内重路由；按 GPU 专家驻留状态剪枝并限制重路由预算。

##### 相对前作

从标准 SD 的自然 top-k 路由或固定 MoE-Spec budget → commitment-weighted、自适应且 cache 感知的专家选择。减少的是专家/访存工作，接受节点数不一定下降。

##### 升级方式

免训 前作：EAGLE-3

训练部件：无新增训练；用已有 drafter 的路由追踪估计 commitment，验证时剪枝专家集合

成本依据：推理期系统与验证器改动

##### 报告效果

- 12 组 Qwen3-Instruct/Coder、GPT-OSS-120B × 四项任务：AcceptMoE 平均准确率 90.63% vs 标准 SD 90.90%（−0.27 个百分点；单组 −1.83 到 +1.22）。
- 全驻留平均吞吐 1.290×、offload 平均 2.06×；平均接受长度约 4.39，收益主要来自专家计算/访存，不是接受长度。

##### 代价与边界

不是严格 lossless，约束路由会改变 target 分布；仅 batch=1、单卡；无公开代码/评审；准确率不足以证明分布保真；缺少 KL、长尾和安全评测。

##### 证据

论文 Table 1 与消融；非 lossless 风险未量化；系统吞吐与 SGLang 实现混杂。

同条件对照：[AcceptMoE](speculative-algorithm-survey.html#compare-acceptmoe-moe)

来源：[AcceptMoE 精读](../papers/acceptmoe.md)

Track 04

## 训练、部署与长上下文

当单点算法增益遇到训练规模、长上下文缓存、工作负载差异和多组件调度的限制，优化对象就转移到系统边界。

4 篇 系统与长上下文

↳

这一线在优化什么

优化维度：训练资源解耦、target KV/索引复用、workload 路由、部署专属系统优化。

**DFly2**针对 长上下文 KV 重复 位置选择重复计算 无损 Target sparsity sharing Target KV reuse Long context 让长上下文草稿器直接读取稀疏 target 已缓存且已选中的 KV 与索引，不再自建一份全上下文缓存或自己选位置。 主优化：长上下文 / 显存预算 · 升级：重训（高） · 直接对照 1 组

DFly2：长上下文草稿器借用目标模型已经选好的位置 · 2026

##### 起点与前作

旧 drafter 需自建 KV 或只用最近窗口；长上下文下内存/预填充成本高；target 的 sparse indexer 已有位置选择，草稿器却重做。

##### 基础思路

drafter 层配对 target sparse layer，读取 target 缓存的位置向量；复用目标 indexer 上一轮选中的 top-k 位置，辅以局部窗口；草稿层用自身投影生成 Q/K/V；块内只保留少量 hidden state 做顺序修正；训练时用冻结 target indexer 重算训练索引。

##### 相对前作

从自建上下文缓存/自选 top-k → 共享 target cache/index。主要优化长上下文成本/位置覆盖，不改变 lossless verify。

##### 升级方式

重训 成本 高 前作：[DFlash](speculative-algorithm-survey.html#paper-dflash) / [DSpark](speculative-algorithm-survey.html#paper-dspark)

训练部件：训练草稿器（含共享 target sparse cache / index 接口）；target 冻结

成本依据：3 layers；989,861 对话 / 7.42B tokens；3 epochs；多目标模型

##### 报告效果

- DS-V4.1/GLM-5.3/Hy4 三个稀疏 target，general/long-context/agent tasks：DS-V4.1 平均接受长度 general DSpark 3.81/3.51 → DFly2 4.12/3.88；long 3.23/2.79 → 3.74/3.32。
- DS-V4.1 单请求仅解码 speedup 2.93×/2.80 → 3.14×/2.97；long 2.47/1.91 → 2.87/2.11；匹配每用户速度的吞吐 +28%/62%/81%（短/CodeSpan 64K/SWE 64K）。

##### 代价与边界

依赖稀疏 target cache/index 接口；index 只来自块前一步，可能快速漂移；32K 训练外推到更长上下文有限；固定读取预算；自身块内修正有额外开销；模型特定。

##### 证据

三个 targets、匹配重训；官方仓库有分支，但独立训练/吞吐复测未完成。

同条件对照：[DFly2](speculative-algorithm-survey.html#compare-dfly2-sparse)

来源：[DFly2 精读](../papers/dfly2.md)

**TorchSpec**针对 hidden-state 离线存储 target 训练资源绑定 训练系统 Training system Producer/consumer Hidden-state pipeline 把 target inference 与 drafter 训练放到独立 GPU 组，通过 Mooncake/Ray 传输 hidden states，解除百 TB 离线存储与资源绑定。 主优化：训练扩展 / hidden-state 供给 · 升级：系统级 · 未列入 A 级对照

TorchSpec: Speculative Decoding Training at Scale · 2026

##### 起点与前作

EAGLE-3 训练需要 target 多层 hidden states；128K 样本可达数 GB，100k 样本离线存盘约 700 TB；co-located 时 target 权重挤占 draft activation 显存。

##### 基础思路

target inference group 生成 response 与 hidden states，写入 Mooncake tensor store；training group 拉取 tensor 用 FSDP2 训练；Ray 只搬 metadata；sample pool 与 backpressure 平衡生产与消费。

##### 相对前作

从离线 hidden-state cache 或 co-location → 可独立扩展的 producer-consumer 训练流水线。主要改变训练上限和资源组织。

##### 升级方式

系统级 前作：训练基础设施；服务 EAGLE-3 / DFlash / DSpark 等 drafter

训练部件：不改模型算法；解耦 target hidden-state 生产与 drafter 训练；drafter 仍需按自身流程训练

成本依据：系统基础设施；不是新增模型训练

##### 报告效果

- H200 最大序列由约 65k 提升到 128k、B200 由 128k 到 218k；H100 co-located 对照为 OOM。
- Kimi drafter serving batch1 121.8→198.4 tok/s（启用 EAGLE-3 的训练结果），batch8 +30%、batch16 +26%；不能把这个差值归因给框架单项。

##### 代价与边界

来自 PyTorch 技术博客与仓库，不是同名论文/同行评审；性能图缺少严格资源控制；网络、RDMA、FSDP 与算法配方混杂；运维复杂度上升。

##### 证据

官方博客 + repo；系统机制可信，独立性能归因弱。

来源：[TorchSpec 精读](../papers/torchspec.md)

**AngelSpec**针对 workload 异构 固定验证预算 系统级 System Workload specialization DFly D-cut Production replay 把 drafter 结构、训练配方和 batched verification 预算按 workload 与运行时拆分，组合 DFly 和 D-cut。 主优化：系统调度 / 工作负载划分 · 升级：重训（高） · 未列入 A 级对照

AngelSpec: Towards Real-World High Performance Inference with Speculative Decoding · 2026

##### 起点与前作

单一 drafter/单一验证策略无法覆盖不同 workload；高并发下固定验证预算浪费；训练配方和 serving 资源互相制约。

##### 基础思路

按 workload 分工使用不同 drafter 管线；DFly 用目标稀疏索引与 hidden-state correction；D-cut 在 batched verification 中按全局预算裁剪低价值后缀；MTP 一侧用 TTT/rollout 配方改善后缀接受率。

##### 相对前作

从单点 drafter 演进到 workload-aware 多 drafter + 全局验证预算系统。收益必须在系统层看。

##### 升级方式

重训 成本 高 前作：[TorchSpec](speculative-algorithm-survey.html#paper-torchspec)

训练部件：MTP / TTT 与 DFly 家族按 workload 训练；target 冻结；服务层做路由与验证调度

成本依据：生产级 MoE target 训练框架；成本包含多组件和在线评估

##### 报告效果

- Qwen3-8B 上 DFly 平均 MAL 5.41 vs DSpark 5.32，但 MT-Bench 3.67 vs 3.77；Hy3-A21B 上 DFly 4.79 vs DFlash 3.69、MTP 3.00。
- Hy3 完整系统上 DFly 相对 AR 约 1.98–2.40×；D-cut 在 c48/56/64 下相对 DFly 再 +3.0%/+9.2%/+15.7%。

##### 代价与边界

私有生产流量；D-cut 未开源、confidence 校准缺失；DFly/D-cut 与系统一起变化；多 drafter 部署增加显存和调度成本。

##### 证据

DFly 的公开数据较完整；D-cut 的生产结果证据有限；系统、训练配方和 workload 混杂。

来源：[AngelSpec 精读](../papers/angelspec.md)

**SpecPilot**针对 部署瓶颈漂移 固定 tree/kernel/batch 策略 系统级 Cost model Agentic search W12 Two-level verification Shared node budget 用成本模型诊断当前部署瓶颈，再通过代理寻找和测试代码修改，把树验证、低精度预验证、权重读取和批处理预算组合到具体部署。 主优化：引擎级部署优化 · 升级：免训 · 未列入 A 级对照

SpecPilot：从一次验证的成本写起 · 2026

##### 起点与前作

同一投机方法在不同部署上的瓶颈不同（权重读取、验证行数、调度）；固定算法、固定树和固定 budget 无法随 batch、精度和模型架构自适应；只提升接受长度可能反而变慢。

##### 基础思路

把 step speedup 分解为 τ 与 cost；按权重读取、验证开销和未解释开销诊断；代理修改引擎（W12、树、TLV、共享节点预算、按请求长度等），通过结构记忆、隔离测试和回放迭代；最终仍由 exact target pass 提交。

##### 相对前作

从单点算法优化到 deployment-specific whole-engine search/controller。它不是统一的新 drafter。

##### 升级方式

免训 前作：[DFlash-2](speculative-algorithm-survey.html#paper-dflash) / [DSpark](speculative-algorithm-survey.html#paper-dspark)

训练部件：无新增训练；直接加载 stock drafter，搜索 tree / 权重 / 验证 / 批处理配置

成本依据：系统搜索与部署成本，不是模型重训

##### 报告效果

- H100 单请求 BF16 Qwen3.8-27B/DFlash2：stock 3.95× AR → 8.86×；RTX PRO 6000 同配置 4.46× → 10.87×。
- 未见请求的 sealed gain：2.13× H100 / 2.44× RTX PRO 6000 vs stock；H100 FP8 DSpark batching 1.94×；batch 中 24-node tree 反而慢 14.9%。

##### 代价与边界

依赖 deployment/engine；搜索成本高（164 h/530 GPU h/486 edits）；测试和迁移成本；性能收益来自多组件组合；生产尾延迟和采样尚未覆盖。

##### 证据

系统级实验 + sealed requests；无 OpenReview；exact pass 证据充分，复现范围有限。

来源：[SpecPilot 精读](../papers/specpilot.md)

Evidence & Open Questions

## 证据边界与待验证问题

本页是结构化索引与对比，不是对 20 篇精读的替代。数字只在条件明确时具有比较意义，证据状态也必须和结果一起读。

i

核对标准

每张 A 级表都来自同一论文、同一表中的同目标/同 benchmark 对照；表中保留解码模式、草稿预算、硬件/后端或任务集说明。跨论文同名模型、同名任务只做索引，不跨论文取平均。

!

证据状态不一致

有的工作有论文、代码与公开 checkpoint；有的是技术博客或受限实现；PaPaSpec 的图表目视 QA 仍标为待完成，SpecPilot 的迁移/发布状态也需要单独核对。系统级吞吐常是完整引擎结果，不能拆成单一算法收益。

#### 开放问题

- **统一评测：**同一 target、同一 tokenizer、同一 benchmark 定义、同一采样与相同草稿预算下，方法之间的对照仍然不足；论文中的“平均”很容易掩盖任务和负载差异。
- **接受长度 ≠ 吞吐：**τ 上升不一定带来 wall-clock 提升；草稿延迟、验证 tokens、tree/kernel 构造、CUDA Graph、batch/并发和输出长度都会改变最终收益。
- **近似验证的质量边界：**ASD 只约束局部 target-logit regret，AcceptMoE 改变 MoE 路由；任务分数不能替代分布等价、长尾质量和安全评测。
- **动态策略与批处理：**DSpark/LibraSpec 一类逐请求或负载感知策略，需要 verify 长度实际进入更小的执行 shape；否则可能只是在统计上“少验证”，没有运行时收益。
- **训练与升级成本：**P-EAGLE、DNeo、HyperDFlash 等方法的训练配方和基础设施仍是研究门槛；DeLS-Spec、TorchSpec 等低成本升级/解耦训练路线值得单独比较。
- **模型特定化：**HyperDFlash、DFly2 依赖特定 target 架构/稀疏缓存；它们的收益不能直接迁移到任意 dense target。

#### 来源

S

论文精读

每篇论文卡片底部链接到同目录 `papers/` 下的精读 Markdown；数值和边界说明以这些精读及其表格为准。

[README](../README.md) [papers/](../papers/)

R

两份上位 survey

演进时间线和分类技术线来自 evolution；合同、指标与机制成本来自 foundations-and-trends。

[Evolution](../surveys/evolution.md) [Foundations & trends](../surveys/foundations-and-trends.md)
