---
tags:
  - paper
  - collection/loop-transformers
  - domain/model-systems
  - status/deep-review
  - topic/latent-reasoning
  - method/recurrent-depth-language-model
---

# Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach：用循环深度把测试时计算写进潜空间

> 来源：NeurIPS 2025 spotlight camera-ready（OpenReview `S3GhJooWIC`，52 页）及其对应 arXiv:2502.05171v2（2025-02-17）；精读修订：`rev-huginn-initial-20261226` / `1.0.0`；canonical owner：`02_model_systems/loop_transformers/papers/huginn.md`。

> [!info] 文档关系
> - 文档类型：Paper
> - 领域入口：[Loop Transformers README](../README.md)
> - 上位索引：[Paper index](../evidence/paper-index.md)
> - 相关主题：[循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)
> - 同域 Paper：[Ouro](ouro.md)、[Floodgates](floodgates.md)
> - 证据资产：`../assets/papers/huginn/`
> - 图表清单：[Figure inventory](../evidence/figure-inventory.md)

## 修订信息

- 当前文档版本：`1.0.0`
- 当前修订 ID：`rev-huginn-initial-20261226`
- 当前修订时间：`2026-12-26T14:40:00+08:00`

- 修订历史：`rev-huginn-initial-20261226`（`1.0.0`，`2026-12-26T14:40:00+08:00`，类型 `initial`，无替代修订）。变更：新建 Huginn 单篇精读、37 个原论文图表证据、公式与术语解释、公开代码/检查点核对。原因：用户要求参照 Ouro 交付件解读 arXiv:2502.05171。依据：NeurIPS 2025 camera-ready（`S3GhJooWIC`）PDF、arXiv:2502.05171v2、论文时代训练代码提交 `bfd495b`、当前仓库 `1ea7220`、HF `tomg-group-umd/huginn-0125` 修订 `bb6621b`。影响位置：全文与 37 个原论文图表。对结论影响：none（初始交付）。

## 0. 资料、版本与配图索引

本文以 **NeurIPS 2025 spotlight camera-ready** 为主源。它是用户所指 arXiv:2502.05171 工作被接收后的完整版本，标题、作者、模型和主结论一致，但比 arXiv v2 多出四张表（Table 5、9、10、11）及 Figure 11–13 等关键证据：循环次数采样分布的消融、GSM8K 上的自适应退出与 KV cache 组合、到 1024 次循环的稳定性、以及 vLLM 吞吐与 32B 同 token 预算基线。若只读 arXiv v2，会漏掉本文对“推理成本”和“稳定性”最直接的证据。因此本文的“论文 §X”指 camera-ready 的编号；引用 arXiv v2 时会单独标注。

- 论文：<https://arxiv.org/abs/2502.05171>，版本 `2502.05171v2`（2025-02-17，37 页）。
- 接收版本：NeurIPS 2025 spotlight，OpenReview <https://openreview.net/forum?id=S3GhJooWIC>，52 页；本文的 PDF 是该版本。其更早的 ICML 2025 ES-FoMo III workshop 版本记录为 <https://openreview.net/forum?id=D6o6Bwtq7h>。
- 项目页：<https://github.com/seal-rg/recurrent-pretraining>；模型：<https://huggingface.co/tomg-group-umd/huginn-0125>；数据：<https://huggingface.co/datasets/tomg-group-umd/huginn-dataset>。
- 训练代码：论文时代提交 `bfd495b8ccc77b5c63674717c168a4b62b3c3e2a`（2025-02-14）；当前 HEAD 为 `1ea7220ec7eb42d13e89db0663df254d0bcdc28e`（2025-12-29）。本文用论文时代提交核对训练/建模路径，用当前 HEAD 只核对后来新增的推理路径（尤其是 self-speculative decoding），不把后者的存在当作论文实验。
- HF 检查点：修订 `bb6621b65e90b6a4b9b29ef88dc83866d450470c`。`config.json` 给出 8 个真实层、2/4/2 的 prelude/core/coda、hidden 5280、55 个 head、head_dim 96、词表 65,536、平均循环 32、反传深度 8。HF 元数据报告 3,911,400,096 个 F32 参数，是因为上传文件带了两份 tied embedding；模型卡自己说明了这个上传问题，架构参数计数应为 3,509,051,040。
- 公开评审：OpenReview 的论文记录和“NeurIPS 2025 spotlight”状态可经 OpenReview 搜索 API 和 NeurIPS 虚拟会议页核对；但该 forum 的 notes/reviews 端点被 OpenReview 挑战页拦截（HTTP 403 ChallengeRequiredError），本文没有取得逐条 reviewer 评分、rebuttal 或 meta-review，因此不做 reviewer 观点与论文的逐条交叉核对。arXiv v2 与 camera-ready 的差异和检查范围见本文 §9。
- 原始图表：camera-ready 的 Figure 1–24 与 Table 1–13 共 37 个编号对象，全部从 PDF 以 220 dpi 渲染（源页 1870×2420 px）后紧裁剪，保留完整 caption；逐项页码、精确 bbox、使用位置与 QA 见 [Figure inventory](../evidence/figure-inventory.md)。本文没有使用 LaTeX 源码；所有图表都是 PDF 页面裁剪，不是原始矢量资产。
- 文本抽取：从 camera-ready 52 页 PDF 的文本层读取；公式中的数学字形在 PDF 文本层有丢失或错位，本文的公式按 PDF 页面与论文记号重写，并在必要处说明是“按 PDF 页面重写”。原始图表中的公式、坐标轴与 caption 以图片为准。
- 复现状态：没有独立重跑训练或推理。所有训练/推理数字来自论文；代码检查是静态阅读；吞吐数字来自论文附录 D.9，不是本次实测。

## 0.1 术语与符号解释

为避免歧义，本文用“论文 §X”指 camera-ready 的章节；本文自己的章节用“本文 §X”。本文的公式按 PDF 页面重写；公式中的 `\mathrm`、`\mathbb` 等是 LaTeX 记号，不是论文原文的排版。

### 0.1.1 术语表

| 术语 | 本文含义 | 别名/易混项 | 来源 |
|---|---|---|---|
| recurrent depth（循环深度） | 同一组可复用 Transformer 层被重复执行所增加的计算深度 | 深度循环；不是把 32 组独立权重堆叠 | §3.1、Figure 2 |
| prelude / core / coda | 前置层 P、被反复执行的中间核心 R、后置层 C；三者合起来 8 个真实层 | 不是三个独立模型 | §3.1、§3.2 |
| recurrent block（循环块） | 被重复执行的核心 R；Huginn 中为 4 层 | 不是整个 8 层栈；与 Ouro 的“整栈循环”不同 | §3.1、§3.2 |
| recurrent step / iteration（循环步） | 共享核心 R 完整执行一次 | 一次循环；对 Huginn 是 4 层核心的一次前向 | §3.1 |
| effective depth（有效深度） | 把循环展开后的等效层数，$l_P+r l_R+l_C$；r=32 时为 132 | 不是物理层数；不是推理步数 | §3.2 |
| materialized parameters（物化参数） | 把共享参数按展开次数“记一次账”得到的等效参数量；r=32 约 52.6B，r=64 约 103.2B | 不是 GPU 显存里真的有 52.6B 份权重 | Figure 1、§4.1 |
| random depth（随机深度） | 训练时对每个输入/批次采样循环次数 r，而不是固定一个 r | 不是推理时的自适应早退 | §3.3、Figure 2 右 |
| truncated backpropagation（截断反传） | 只对最后 k 次循环反传；Huginn 主实验 k=8 | 不是只计算最后 8 次；前 n 次仍在 no_grad 下执行 | §3.3 |
| log-normal Poisson（对数正态-泊松） | 先采样 log-normal 的率，再采样 Poisson 并加 1；用重尾覆盖长循环 | 不是普通几何分布；不是固定 32 步 | §3.3、Table 5 |
| locked-step sampling（锁步采样） | 一个 micro-batch 只采一个 r，并在分布式 worker 间同步 | 与“每条序列独立采 r”不同；代码用 `lockstep_n=True`、`lockstep_k=True` | §C.1、训练代码 |
| sandwich RMSNorm（三明治归一化） | 注意力和 MLP 子层的前后都放 RMSNorm | 不是标准 Pre-LN；论文称其为诱导循环的关键 | §3.2、Figure 8 |
| input injection（输入注入） | 每次循环都把输入嵌入 e 重新注入状态更新 | 不是只在 s0 注入一次 | §3.1、Figure 2 |
| path independence（路径独立性） | 不同初始状态 s0 的轨迹趋向相同的不动点/轨道 | 是经验观察，不是训练目标的硬约束 | §3.1、§6、Figure 21–24 |
| adaptive compute（自适应计算） | 每个 token 按收敛准则提前停止循环 | 本文的“退出”不是学习到的门控；是零样本 KL 阈值 | §5、§D.5 |
| KL exit（KL 退出） | 相邻两次循环的 next-token 分布 KL 低于 5e-4 时停止 | 不是按退出概率的 Q-exit；不是与标准模型对比的 COT | §5、§D.7 |
| continuous compute / continuous CoT（连续计算） | 新 token 不随机初始化 s0，而以上一个 token 的最终状态 warm-start | 是跨 token 的状态复用，不是生成更多文本 token | §5、§D.6 |
| KV-cache sharing（缓存共享） | 用固定槽位循环覆盖不同循环步的 K/V，减少缓存 | 论文说“between layers”，代码实现的是每个核心层跨循环复用一个槽位 | §5、§D.5、HF 代码 |
| cache compression s | `compress-sN` 中 N 个核心层缓存槽位；Huginn 每个 loop 有 4 个核心层，故 s=4 约等于保留 1 个 loop | 论文正文用“16 steps”，容易与 16 个 loop 混淆 | Table 8、Table 9、HF 代码 |
| merged model（合并模型） | 用权重 EMA 得到的模型；训练最后 75 个 checkpoint、β=0.9、dilation 7 | 不是 ensemble；不是新模型结构 | §4.4、Table 7、Table 9 |
| self-speculative decoding（自投机解码） | 用较少循环草稿、较多循环验证 | 论文只有设计；没有接受率/加速实验 | §5、当前代码 |
| vLLM | 论文为 Table 11 写的“minimal version”推理实现 | 仅用于吞吐测量；不是完整生产栈 | §D.9 |
| tokens/s（输出吞吐） | 单张 RTX 6000 Ada、vLLM V1、输入/输出 512、128 个 prompt 的 output tokens/s | 不是端到端请求延迟；不是 cache 命中率 | Table 11、§D.9 |

### 0.1.2 符号表

下表中的符号均来自论文或公开配置；除特别注明外均为作者定义；`本精读` 表示评审推导。本文没有引入作者未定义的模型符号。

| 符号 | 含义 | 作用域/索引 | 单位/取值 | 来源 | 易混点 |
|---|---|---|---|---|---|
| $P,R,C$ | prelude、循环核心、coda 三个函数 | 模型阶段 | 函数 | §3.1 | 不是概率 |
| $l_P,l_R,l_C$ | 三个阶段各有多少真实层 | 架构 | 2/4/2 | §3.2 | 不是循环次数 |
| $h$ | 隐藏维度 | 模型结构 | 5280 | §3.2、HF config | 不是 head 数 |
| $n$ | 序列长度 | 输入 | token 数；训练 4096 | §3.1 | 不是 batch |
| $\lvert V\rvert$ / $V$ | 词表大小 / 词表 | 词表 | 65,536 | §3.2、HF config | 不是隐藏维度 |
| $r$ | 循环次数 | 训练/推理 | 正整数；训练均值 32，测试到 64/1024 | §3.1–§3.3 | 不是层数 |
| $\bar r$ | 目标平均循环次数 | 训练 | 32 | §3.3 | 与单个 $r$ 区分 |
| $k$ | 反传穿过的最后循环数 | 训练 | 8 | §3.3 | 与总循环数 $r$ 不同 |
| $\tau$ | log-normal 的辅助变量 | 采样 | 实数 | Eq. (1) | 不是时间 |
| $p$ | 代码中采样的总循环次数 | 训练 | 正整数，$p=r$ 的等价物 | 训练代码 | 不是概率；论文 $p$ 还表示输出概率 |
| $e$ | prelude 输出的输入嵌入 | 每次循环注入 | $\mathbb{R}^{n\times h}$ | §3.1 | 不是退出概率 |
| $s_i$ | 第 $i$ 次循环后的潜在状态 | 循环步 | $\mathbb{R}^{n\times h}$ | §3.1 | 不是第 $i$ 层的状态 |
| $s_0$ | 初始潜在状态 | 每个序列/每个 token | 高斯/截断正态采样 | §3.1、§C.1 | 与 $e$ 不同；不是零 |
| $s_r$ | 第 $r$ 次循环后的状态 | 输出前 | $\mathbb{R}^{n\times h}$ | §3.1 | coda 的输入 |
| $A$ | 核心块开头的 adapter | 每次循环 | $\mathbb{R}^{2h}\to\mathbb{R}^h$ | §3.2 | 不是注意力矩阵 |
| $\gamma$ | 嵌入缩放系数 | prelude 入口 | 论文写 $\sqrt{h}$，配置约 72.66 | §3.2、§C.1 | 不是学习率 |
| $\sigma$ | 采样方差参数 / 初始化标准差 | 训练/初始化 | 0.5（log-normal）；初始化 $\sigma_h^2=2/(5h)$ | Eq. (1)、§C.1 | 两种 $\sigma$ 不要混 |
| $L$ | 交叉熵损失 | 训练 | nats | §3.3 | 不是层数 |
| $m_\theta(x,r)$ | 参数 $\theta$、输入 $x$、循环 $r$ 次的模型输出 | 训练 | next-token 分布 | §3.3 | 不是召回率 |
| $x'$ | 左移一位的目标序列 | 训练 | token 序列 | §3.3 | 不是输入 |
| $H$ | 熵 | 分析/表 | nats | §0.1 | 本文没有用其做训练目标 |
| $s^*$ | 用 $r=128$ 近似的不动点 | 机制分析 | $\mathbb{R}^{n\times h}$ | §6、Figure 5 | 不是训练目标；128 超出均值 32 |
| $s_{\text{cache}}$ | cache compression 的槽位数 | 推理 | 4/8/16 | Table 8、Table 9 | 与状态 $s$ 同名不同义；论文正文用 s |

## 0.2 算法总览

先看推理时读者最需要抓住的状态流：输入 token 先经 prelude 变成嵌入 $e$；每个 token 的潜在状态从随机 $s_0$ 开始；同一个 4 层核心 $R$ 被调用 $r$ 次，每次把 $e$ 重新注入；最后 coda 对 $s_r$ 解码，产生 next-token 分布。训练时随机采样 $r$，只对最终 coda 的输出算交叉熵；推理时选择固定的 $r$，或按 token 的 KL 收敛准则提前停止。

![Figure 2：prelude–core–coda 的共享循环架构与训练时 log-normal Poisson 循环采样](../assets/papers/huginn/fig2-architecture-and-recurrence-distribution-caption.png)

这张图也是本文的算法总览。读图要区分四件事。第一，**“latent reasoning”仍然是每 token 内部的循环**：模型仍然逐个 token 输出，只是每个 token 在输出前多做了若干次层计算；它不是一次前向生成多个潜在 token，也不是把 CoT 文本压进隐藏状态。第二，**共享的是 4 层核心**，不是整个 8 层栈；prelude 和 coda 各只执行一次。第三，**训练时只在最终状态输出**，没有 Ouro 那种每个循环步的 LM head 和退出监督。第四，**“materialized parameters”是计算口径**：r=32 的 52.6B 不是显存里的 52.6B 权重，权重仍是 3.5B。这个区别会贯穿后文的参数效率、KV cache 与吞吐判断。

Figure 2 右侧的分布不是装饰：它给出训练时的 $r$ 分布，均值 33.0、中位数 29.0、众数 24.0。均值比目标 $\bar r+1$ 略大是 log-normal 与 Poisson 的组合效应；重尾让模型偶尔在很深的 $r$ 上训练，这是它能外推到 64 甚至 1024 次循环的必要条件，但论文没有用消融证明“重尾本身”对 1024 的稳定性是充分原因；Table 5 只在 132M/10B token 上比较了采样分布的平均验证 PPL。

## 1. 论文基本信息

- 标题：*Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach*。
- 版本：NeurIPS 2025 spotlight camera-ready（52 页）；对应 arXiv:2502.05171v2（2025-02-17，37 页）。arXiv v2 没有 Table 5、9、10、11，也没有 32B 同 token 预算基线和 vLLM 吞吐测量；本文以 camera-ready 为主源。
- 作者（按论文署名顺序）：Jonas Geiping、Sean McLeish、Neel Jain、John Kirchenbauer、Siddharth Singh、Brian R. Bartoldson、Bhavya Kailkhura、Abhinav Bhatele、Tom Goldstein。
- 机构（去重）：ELLIS Institute Tübingen、Max-Planck Institute for Intelligent Systems、Tübingen AI Center、University of Maryland, College Park、Lawrence Livermore National Laboratory。
- 角色标记：PDF 标题页在 Jonas Geiping 后标 `*`、机构 1，在 Tom Goldstein 后标 `†`、机构 2；页脚 `*jonas@tue.ellis.eu`、`†tomg@umd.edu`。论文没有 equal contribution 字样，也没有共同一作标记。本文把 Jonas Geiping 记为第一作者与通信作者，把 Tom Goldstein 记为通信作者；不把 `*` 推断为“共同一作”。
- 角色机构对应证据：
  - Jonas Geiping：PDF 标题页：Jonas Geiping 后标 `*`、机构 1；页脚 `*` 给出 jonas@tue.ellis.eu。其机构为 ELLIS Institute Tübingen、Max-Planck Institute for Intelligent Systems、Tübingen AI Center。
  - Tom Goldstein：PDF 标题页：Tom Goldstein 后标 `†`、机构 2；页脚 `†` 给出 tomg@umd.edu。其机构为 University of Maryland, College Park。
- 作者角色证据：PDF 标题页作者顺序与机构编号 1–3；Jonas Geiping 标 `*`、Tom Goldstein 标 `†`；未出现 equal contribution 字样。
- 项目与数据：训练代码与数据配方公开；3.5B 模型、800B token、4K 上下文、4096 张 AMD MI250X。模型名 `Huginn-0125`，`/hu: gIn/`，取自北欧神话中的渡鸦“thought”；论文在 §4.3 脚注中解释这个名字，并以“能展开翅膀”的双关说明测试时展开。
- 本文定位：这是 `02_model_systems/loop_transformers` 的 canonical Paper，不是 `speculative_decoding` 的 Paper。论文 §5 的 self-speculative decoding 只是设计，没有实验；跨域关系只放在 Topic 中维护。

## 2. 研究动机与问题—方案闭环

### 2.1 出发点与背景痛点

先给一个端到端场景。这个场景是本文为便于理解所做的重构，不是论文逐字案例；模型规模、任务、循环次数和比较数字来自论文。设一个学术团队只有 3.5B 的预训练预算和一张 80GB GPU，想做数学与代码推理。输入是一道多步题，模型按自回归方式逐 token 作答。当前有两条路。第一条是把模型从 3.5B 扩到 32B 甚至更大：知识容量和每 token 的矩阵乘都增加，但权重、优化器状态和跨卡通信也随之上升；在论文的 Frontier 训练场景里，3.5B 的权重共享让训练只需要数据并行，而 32B 的稠密模型会需要更多并行切分。第二条是让模型生成长 CoT：这需要长上下文、长 CoT 训练数据，且解码时每多一个 token 就多一次前向；在单请求延迟敏感的场景里，长输出会把成本推到解码阶段。

论文想走第三条路：**保持 3.5B 权重，把测试时计算花在同一个 token 的潜在状态上**。同一个 4 层核心被反复执行；r=1 时它接近一个 8 层模型，r=32 时它有 132 个有效层。用户不需要构造长 CoT 数据，也不需要让输出序列变长；代价是每个 token 要做 r 次核心前向，r 越大越慢。论文的目标是证明这条“循环深度”轴能在大规模上训练出来，并且在数学/代码等困难任务上随 r 提升；不是证明它比同算力的 32B 模型或同算力的 CoT 更强。

![Figure 1：Huginn 在测试时增加循环次数；左侧是 ARC/GSM8K/OpenBookQA 的准确率—循环曲线，右侧是不同任务在 r=1、4、32 的相对提升](../assets/papers/huginn/fig1-teaser-scaling-caption.png)

Figure 1 把主张压缩成两张图。左图从 r=1 到 r=32/64，ARC、GSM8K 和 OpenBookQA 都上升，但饱和点不同；右图把 r=1、r=4、r=32 放在同一“相对随机基线”上，表明 SciQ、BLiMP 这类知识/语言任务几乎立即解决，而 Mastermind、MMLU、GSM8k、HumanEval 需要更多计算。这个差异是论文最重要的现象：**循环深度不是对所有任务等收益，收益集中在需要多步内部计算的任务上**。这也意味着后面不能把“r 越大越好”写成通用规则；论文自己的 Figure 10、12、13 都显示任务依赖的饱和。

### 2.2 现有方案为何不够

下面用“现有做法—可观察失败—根因—为什么简单补丁不够”的方式，把论文要解决的失败模式具体化。表中“证据”是论文自身的位置；场景是本文的重构。

| 现有做法 | 可观察失败 / 场景 | 根因或未解决的变量 | 为什么明显补丁不够 | 论文证据 |
|---|---|---|---|---|
| 稠密模型扩参 | 3.5B 到 32B 会同时增加权重内存、优化器状态和跨卡通信；在单卡部署里权重先放不下 | 计算深度被绑定在独立层数/参数量上 | 只量化或换更小模型会损失能力；只加层数会回到参数膨胀；MoE 是另一条路，不在本文范围 | §1、§4.1、Table 1 |
| 长 CoT | 让模型写更长的推理文本；上下文变长、每请求延迟上升，且需要长 CoT  demonstrations | 推理计算通过输出 token 数增长，而不是内部深度；文本推理与最终答案的因果耦合不可保证 | 继续加长 CoT 只把成本推向解码；剪短 CoT 会损失推理步骤；而 Huginn 仍需为每个输出 token 多算 r 次 | §1、§2、Figure 12 |
| 小型循环/Universal Transformer | 已有工作在小规模证明循环、算法学习和深度外推；但没有 3.5B/800B 的规模验证 | 循环模型在规模上是否稳定、是否能从随机深度训练泛化到更深，未知 | 只把已有小模型放大，不做 norm/init/学习率设计，会遇到隐藏状态塌缩和“循环被忽略” | §1、§3.3、§C.3 |
| 固定深度基线 | 训练到 800B 固定深度模型需要与 3.5B 相同的参数和更多深层堆叠；论文的 180B 基线在难任务上明显弱于 32 次循环 | 基线只有 1 次核心前向；同样 token 数下没有可分配的深度 | 只加训练 token 不会让固定深度模型在难任务上获得测试时计算；但论文的对照又不是等 FLOPs | §4.3、Table 4 |
| 学习式早退/层跳过 | 标准 Transformer 的早退通常需要每层 exit head、专门的训练目标或额外 finetune；逐 token 退出还会破坏 KV cache | 早退决策与主任务未对齐；退出后缺少的 KV 状态需要补算 | 只加一个阈值不能解决训练—推理一致性；补算全部缺失状态会抵消早退收益 | §5、§D.5、Table 9 |
| 自投机解码 | 标准模型需要独立 draft model、Medusa head 或 layer-skip 适配 | 没有天然的不同深度 draft/verify 对 | 用外部 draft 模型要额外训练和显存；用层跳过不一定保持质量 | §5；论文没有实验 |
| 每个 loop 一份 KV cache | 32 个 loop 需要 32 份核心缓存；长上下文下显存压力大 | 每层每个 loop 的 K/V 都不同，不能简单只用一份 | 只保留一份会改变注意力分布；只做 offload/量化不能消除模型侧的重复存储 | §5、§D.5、Table 9 |

这张表里最关键的三条是：**参数共享不等于每 token 计算节省**；**测试时计算不是免费的**；**“32B 计算等价”不是“32B 能力等价”**。本文后文会反复回到这三条：3.5B 是物理权重，r=32 的 52.6B 是展开后的等效计算；同 token 预算的 32B OLMo-2 在 Table 1 的 8 个指标上仍全部高于 Huginn r=32；r=32 的吞吐只有 201 tok/s，低于 32B 的 283 tok/s，也低于 7B 的 917 tok/s。

### 2.3 论文要改变什么

论文要改变三个可观察量。

第一，**固定参数预算下的能力**。目标是让 3.5B 模型在 r=32 时显著强于 r=1/4，并在 GSM8K CoT、HumanEval 等困难任务上使用更多测试时计算；成功标准是 Table 1、Table 4、Figure 10 的基准分数和训练曲线。论文同时承认，和 32B 同 token 预算模型比，3.5B 仍然在多数指标上落后；它证明的是“循环深度是一个独立的计算轴”，不是“3.5B 能替代 32B”。

第二，**计算分配的方式**。同一个模型可以在 r=4 和 r=32 之间切换，不需要改权重；进一步，零样本 KL 退出可以在每个 token 上选择不同步数，KV cache 共享可以用固定槽位覆盖不同循环步。论文的目标是让“用多少计算”变成一个运行时选择，而不是必须在训练时固定。成功标准是 Table 8/9/10：MT-Bench 不显著退化、GSM8K CoT 在 cache sharing 下不下降、ARC 在 1024 步仍稳定。

第三，**训练稳定性**。随机深度的朴素版本会在规模上出现隐藏状态在 token 维的塌缩，或者模型学会忽略循环状态；论文的最终配方依赖 sandwich RMSNorm、嵌入缩放、可学习 adapter 和较低学习率。成功标准是 Figure 8/9 的训练曲线与 Table 5 的采样分布消融。这里要注意证据强度：成功配方有三个大规模 run 的对照，但没有系统的“逐个因素”大规模消融。

### 2.4 问题—方案映射

| 观察到的失败 | 根因/被忽略的变量 | 论文的设计 | 改变的变量 | 预期优化 | 直接证据与边界 |
|---|---|---|---|---|---|
| 3.5B 模型在数学/代码上容量和深度不足 | 参数—深度绑定；长 CoT 又把成本推到输出长度 | 4 层核心循环 r 次；prelude/coda 保持共享 | 每 token 的层评估数从 8 增到 132（r=32） | 固定权重内存下增加计算深度 | Table 1、Table 4；不是等 FLOPs |
| 循环训练不稳定，隐藏状态在 token 维塌缩 | 循环放大了表示混合；无参数 norm、缺失嵌入缩放、过大学习率 | sandwich RMSNorm、嵌入缩放、可学习 adapter、lr 4e-5 | 初始化/归一化/优化器尺度 | 让迭代操作稳定、保留 token 区分度 | Figure 8/9 的失败—成功对比；缺逐因素大规模消融 |
| 固定深度模型不会“多算” | 只有 1 次核心前向；没有可用的深度轴 | 随机采 r；重尾 log-normal Poisson；截断反传 k=8 | 训练分布中的深度覆盖 | 让同一个权重覆盖 1–64/1024 步 | Table 5、Table 10；主模型只有一次大规模 run |
| 测试时不知道每个 token 该算多少 | 没有退出头；逐 token 退出会缺 KV | 零样本 KL 退出；用同一循环栈 | 每 token 的步数 | 简单 token 少算、难 token 多算 | Figure 4、Table 8/9；没有墙钟，batch=1 |
| 32 个 loop 的 KV cache 太大 | 每个 loop 都有独立 K/V | 固定槽位循环覆盖；cache compression | 持久缓存槽位数 | 降低 decode 缓存，不显著降准确率 | Table 9；没有显存/延迟实测 |
| 自投机需要 draft model | 没有天然浅/深模型对 | 少循环草稿、多循环验证 | 草稿/验证的循环数 | 降低生成成本 | 只有 §5 的设计；没有实验 |

## 3. 架构与训练目标

### 3.1 为什么是 prelude–core–coda

Huginn 不是“把整个模型循环”，而是把 8 个真实层拆成三组。prelude 2 层，core 4 层，coda 2 层；只有 core 被循环。论文给出的设计依据是既有研究对固定深度 Transformer 的观察：前几层和后几层与中间层功能不同，中间层更可互换；因此用少量层把 token 嵌入到潜在空间，再用一个可复用的中间块做迭代，最后用少量层解码。这样做的直接结果是：核心参数 1.5B 可以被反复使用，prelude/coda 只算一次；在 3.5B 总参数下，r=32 时“物化参数”约 52.6B，而 GPU 里只有 3.5B 份权重。

具体配置是：hidden 5280、55 个 head、head_dim 96、MLP 内维 17,920、RoPE base 50,000、词表 65,536、tied embedding、RMSNorm ε=10⁻⁶。8 个真实层的参数分布约为 1.5B 核心、1.5B 非核心、0.5B 嵌入；模型注册表给出的架构总数是 3,509,051,040。r=32 的等效层数是 $2+4\cdot32+2=132$；r=1024 时是 4100 个有效层。这个“132”是论文反复使用的尺度直觉，不是 132 个独立层，也不是 132 份权重。

这个架构与 Ouro 的关键差别是：**Ouro 循环整个共享层栈，Huginn 循环中间的 4 层 core**。Ouro 的推理是 4 步、每步都有 LM head 与退出门，训练目标是“每步都监督”；Huginn 的推理是 1–64/1024 步、只在最后一步解码，训练目标是“随机步数、最终输出”。两者都在固定权重下增加计算，但状态、监督和系统问题的位置不同，不能互相替代。

### 3.2 微观结构与路径独立

每个 Transformer 层使用 causal self-attention、RoPE、gated SiLU MLP 和 sandwich RMSNorm。论文把 sandwich 写成：

$$
\hat{x}_l=n_2\bigl(x_{l-1}+\mathrm{Attn}(n_1(x_{l-1}))\bigr),\qquad
x_l=n_4\bigl(\hat{x}_l+\mathrm{MLP}(n_3(\hat{x}_l))\bigr).
$$

这里输入是上一层状态 $x_{l-1}$；注意力和 MLP 前各有一个 norm，残差相加后又各有一个 norm。与标准 pre-norm 相比，它在每个子层之后额外做一次归一化，目的是限制循环反复放大状态范数。论文说小规模下 pre-norm、post-norm 等都能工作，但大规模下这种 sandwich 是“训练循环所必需”的；这是在 Figure 8 的两个失败 run 之后得到的经验，而不是先验证明。它同时解释了为什么论文把 norm 和初始化当成主要贡献之一：没有它们，随机深度循环在大规模上会塌缩。

核心块开头有一个 adapter：

$$
u_i=A([s_{i-1};e]),\qquad s_i=R(u_i).
$$

$s_{i-1}$ 是上一循环步的状态，$e$ 是 prelude 传来的输入嵌入，$A$ 把拼接后的 $2h$ 维压回 $h$ 维。论文说“加法注入”在小模型上一样好，但大规模上拼接更好；这句话来自小规模消融，主模型没有并列的加法/拼接结果，所以它应当被读作“作者经验”，不是“严格证明拼接更优”。输入注入是这套设计的关键：如果只在 $s_0$ 注入 $e$，核心函数就与输入数据无关，迭代只能收敛到边界条件决定的点；每一步都注入 $e$，核心才是一个依赖数据的算子。论文用梯度下降作类比：优化一个数据相关的函数时，每一步都需要看数据；这解释了为什么不是“先编码，再闭眼循环”。

$s_0$ 从均值为 0、方差为 $2/5$ 的截断正态采样（代码/配置为 like-init），而不是置零。随机初始化的作用是让模型在推理时也能从不同起点收敛到同一个数据相关的不动点，即 path independence。注意这是一个**经验性质**：论文用 Figure 21–24 的多条 s0 轨迹展示它们趋向同一轨道/不动点，但没有训练一个明确的“收敛损失”，也没有给出训练目标到路径独立性的理论保证。Figure 5 的 $s^*$ 是用 r=128 的迭代近似的不动点，不是训练时定义的目标；128 也超出了训练均值 32。

### 3.3 随机循环深度与截断反传

训练目标不是对单个 $r$ 做最小化，而是对输入分布和循环分布的期望：

$$
\mathcal{L}(\theta)=\mathbb{E}_{x\in X}\mathbb{E}_{r\sim\Lambda}\,
L\bigl(m_\theta(x,r),x'\bigr).
$$

其中 $m_\theta(x,r)$ 是循环 $r$ 次后的模型输出，$x'$ 是左移一位的 next-token 目标，$\Lambda$ 是循环次数分布。这个式子的意思是：同一组权重要在训练中见到不同深度的自己，最终输出要能匹配 next-token；它不包含“每个循环步都要预测”的监督。论文选择 log-normal Poisson：

$$
\tau\sim\mathcal{N}\!\left(\log(\bar r)-\tfrac12\sigma^2,\ \sigma\right),\qquad
r\sim\mathcal{P}(e^\tau)+1,
$$

其中 $\bar r$ 是目标平均循环数，$\sigma=0.5$。Figure 2 右侧画出的均值 33.0、中位数 29.0、众数 24.0 与这个分布对应。直观上，大多数样本在 24–33 附近，但重尾会在少量样本上使用很大 $r$；这为测试时外推到 64、128、1024 提供了训练分布的支撑。论文只在 132M/10B token 的小模型上比较了采样分布（Table 5：log-normal Poisson 12.97，Irwin-Hall 12.99，Schwarzschild-Bansal 13.16，Exponential 13.26，Gamma/Geometric/Uniform 13.31–13.33）；差距很小，且只看了 PPL，因此“重尾是 1024 稳定性唯一原因”并没有被证明。

训练时只对最后 $k=8$ 次循环反传（§3.3）。前 $r-k$ 次仍在 `no_grad` 下执行，所以它们会影响前向状态，但不会进入反向计算。这样做把激活显存和反向计算从“随 $r$ 增长”变成“常数（与 $k$ 有关）”，因此可以用重尾分布而不被偶发的大 $r$ 拖垮。代价是深层循环的梯度只来自最后 8 步；论文没有报告全反传的对照，也没有报告 $k=1/4/8/16$ 的大规模消融。它把小规模“$k$ 固定”与“$k$ 均匀采样”一样好的结论作为设计依据，但在主模型尺度上，$k$ 是否足够、是否会限制长程信用分配，仍是未验证的。

**代码与论文的差异在这里需要单独说明。** 论文 §3.3 先说“给每条输入序列采样一个随机 $r$”，但 §C.1 的 Locked-Step Sampling 又明确说：为了同步并行 worker，**每个 micro-batch 只采一个 $r$，并同步**；作者说在小规模验证过这样能提高利用率且不影响收敛速度，但没有给出该验证的数值图。论文时代的训练代码（`recpre/model_dynamic.py` 的 `randomized_iteration_sampler`、`launch_configs/frontier_nebel_512_nodes.yaml` 的 `lockstep_n: True`/`lockstep_k: True`）确实按一个 micro-batch 采样，并把 `poisson-lognormal-filling` 作为主方案：先采 $p$，再令 $n=\max(p-s,0)$、$k=\min(s,p)$，其中 $s=8$。这意味着：(a) 全局 16M token 的 batch 实际上共享同一个 $r$，而不是每条 4K 序列独立；(b) 当 $p<8$ 时，实际反传的是 $p$ 步而不是固定 8 步；(c) 论文正文的“每条序列”与实现的“每 micro-batch”不是同一件事。这个差异不否定方法，但会降低训练分布的方差、改变“每个输入都能分到不同计算”的直觉，也说明论文对 Locked-Step 的小规模验证缺少公开细节。

![Figure 8：两个失败 run 与最终成功 run 的前 10000 步；中间列是 token 维隐藏状态相关，右侧是不同循环深度的验证 PPL](../assets/papers/huginn/fig8-failed-runs-caption.png)

![Figure 9：主 run 在 800B token 上的预训练 loss 与 1/4/8/16/32/64 次循环的验证 PPL](../assets/papers/huginn/fig9-training-and-ppl-caption.png)

Figure 8/9 是论文“为什么需要这个配方”的直接证据。坏 run 1 使用无参数 RMSNorm、无嵌入缩放、加性 adapter、lr 4e-4：训练 loss 停滞，中间图的隐藏状态在 token 维相关度升到 1，右侧验证 PPL 不随循环改善——这可以被读成“状态在序列维被抹平，循环没有可用的信息”。坏 run 2 引入嵌入缩放、pre-norm、可学习 adapter 后，token 相关度先冲到 1 再恢复，但右侧 PPL 在 1 与 32 次循环上几乎一样，说明模型学会了“忽略传入状态”，停在只靠当前嵌入的局部最优。主 run 回到 sandwich、把峰值学习率降到 4e-5 后，loss 与各深度 PPL 一起下降。这三条 run 是**设计动机**的证据，但不是“每个因素独立作用”的证明；论文没有给出 2×2×2 的消融，也没有报告多个随机种子的误差。

![Table 5：132M 参数、10B token 上不同循环次数采样分布的验证 PPL](../assets/papers/huginn/table5-recurrence-sampling-ablation-caption.png)

Table 5 把采样分布的选择压到一个小规模 PPL 表。它的价值是证明“不是随便选一个均匀分布也能达到同样平均 PPL”，但它的局限也很明显：只有一个模型规模、一个 token 预算、一个 PPL 指标；log-normal Poisson 与 Irwin-Hall 只差 0.02 PPL。它不足以支持“在 3.5B/800B 上一定最优”，只能支持“在作者的预算和实现里，它是最稳定的选择之一”。

### 3.4 大规模训练配方与稳定性

主模型 3.5B 在 800B token 上训练，论文实际调度到 795B；训练 47,000 步，global batch 16M token。硬件是 4096 张 AMD MI250X，每张卡只能放一个样本（micro-batch 1，序列 4096），使用数据并行、ZeRO-1 优化器分片、每个循环步的梯度检查点；没有张量并行。这样做的原因是权重共享后，模型每 token 的 FLOPs 很高但参数总量很小，跨卡通信主要来自梯度，而不是权重/张量切分；论文说在 Frontier 上达到 52–64 TFLOP/s/GPU（41%–51% AFU），1–1.2M token/s，单节点训练峰值 108.75 TFLOP/s（87% AFU）。这套系统贡献不是“更快”，而是让“3.5B 权重、32 次循环”的训练在 AMD 集群上可行：它绕开了标准 32B 稠密模型会遇到的参数/张量并行规划，但也因此锁定了 batch 1/卡、16M 全局 batch 的配置。

![Figure 7：预训练数据来源分布——generic-text、code、scientific-text 等 11 类数据的占比](../assets/papers/huginn/fig7-data-mixture-caption.png)

![Table 12：预训练数据 Part 1（标准来源）](../assets/papers/huginn/table12-datasets-standard-caption.png)

![Table 13：预训练数据 Part 2（指令数据）](../assets/papers/huginn/table13-datasets-instruction-caption.png)

Figure 7 与 Table 12/13 给出数据配方。总量中 generic-text 28.71%、code 25.36%、scientific-text 18.73%、synthetic-text 8.14%、longform-text 7.50%、math 6.14%，其余为 instruction/Q&A/写作/推理数据（合计约 5.4%）。作者说这不是为 benchmark 最优设计的混合，而是为了诱发推理行为，且受算力限制没有做数据配比消融；这很关键：后面 Table 1 的“3.5B 匹配 7B”不能归因于架构，数据混合、tokenizer、指令数据和训练 token 数都同时不同。tokenizer 是 65,536 BPE，直接在指令数据上训练，并修改了 pre-tokenization regex 以支持代码/LaTeX；这提升了目标域效率，但也意味着“和通用模型的 tokenizer 不同”是一个未消融变量。4K 上下文、文档打包、丢弃缺少上下文的文档结尾、保留长数学文档等细节都写在 §C.1；这些不是核心贡献，但会影响复现和 benchmark 口径。

### 3.5 训练目标的“只读最终状态”意味着什么

论文只在最后 coda 输出上计算 next-token loss；没有对每个循环步加 LM head，也没有每个循环步的损失。这是一个重要的设计选择，但论文没有把它当作独立消融来辩护。它的好处是：训练图更简单，只需要一次最终输出；不需要 Ouro 那种深度的退出监督；随机深度已经通过 $m_\theta(x,r)$ 覆盖了不同 $r$。它的风险是：浅层循环没有直接监督，模型可能学到一个只在最后几步有效的迭代；测试时如果提前停在第 8 步，浅层输出没有被显式训练成可用。论文的零样本 KL 退出之所以“能工作”，依赖一个未写进训练目标的性质：相邻循环的 next-token 分布会收敛。Figure 4/11 的直方图正是对这个性质的观察；但论文没有对比“所有深度都有 LM head”的版本，因此不能判断“只读最终状态”是否是最优设计，只能判断它在这个规模上足以训出一个可用的迭代器。

与 Ouro 对比，这一点更清楚：Ouro 在每个循环步都用同一个 LM head 产生分布，并用门控/熵正则/Stage II 训练退出；Huginn 让最终 coda 读 $s_r$，把“能不能停”留到零样本 KL 上。Ouro 的退出是**训练出来的策略**，Huginn 的退出是**事后观察到的收敛**。两者都报告“早退不显著降准确率”，但证据强度不同：Ouro 有专门的 Stage II 和准确率—退出轮数曲线，Huginn 只有 KL 阈值下的 MT-Bench/GSM8K 表。后文 §4.6 会把这一点展开。

## 4. 实验：循环深度到底买到了什么

### 4.1 评测协议与主结果

评测口径先说清楚：标准基准用 `lm-eval`，代码基准用 `bigcode-bench`；论文主体以零样本为主，GSM8K CoT 采用 chat template + 8-way few-shot，MMLU 在附录用 5-shot；所有评测在 bfloat16 下进行，temperature 0。每个 token 的初始状态按训练时的标准差采高斯向量；论文没有报告评测 seed、多次采样或置信区间，除了 Table 8 的 MT-Bench 标准误。这个缺口会影响后面“0.5 点差异”的可解释性。

Table 1 是主结果。Huginn 只有 3.5B 参数，r=32 时在 ARC-E 69.91、ARC-C 38.23、HellaSwag 65.21、MMLU 31.38、OBQA 38.80、PiQA 76.22、SciQ 93.50、WinoGrande 59.43。它的 r=4→32 提升很大：ARC-E 49.07→69.91、HellaSwag 43.46→65.21、MMLU 23.39→31.38、OBQA 28.20→38.80、SciQ 80.00→93.50；这些是同一个模型在不同测试时计算下的结果，不是新训练了多个模型。就“固定 3.5B 权重，r 越大越好”这一点，Table 1 是最直接的证据。

![Table 1：零样本基准；包含 Huginn r=4/8/16/32 与同 0.8T token 预算的 OLMo-2-32B-0.8T](../assets/papers/huginn/table1-zero-shot-benchmarks-caption.png)

但 Table 1 也给出了这篇论文最重要的反面证据：**同 0.8T token 预算的 OLMo-2-32B 在 8 个指标上全部高于 Huginn r=32**（79.46/54.69/79.85/59.49/48.00/81.07/92.70/75.69）。因此，“3.5B 达到 32B 计算等价”不能被读成“3.5B 达到 32B 性能”。论文的文字也很克制：它只说“FLOPs 接近 32B”“FLOPs 预算等价于 50B 固定深度”，并承认 32B 同 token 基线和 7B OLMo-2 仍然更强；它没有声称在相等 FLOPs 下胜出。这个区分是后文所有工程判断的前提。

与更早的 Pythia/Amber 比，Huginn r=32 在多数指标上更好；与 OLMo-7B（2.5T token）比，它在 ARC-E、MMLU、SciQ 上更好，在 ARC-C、HellaSwag、OBQA、PiQA、WinoGrande 上更差；与 OLMo-2-1124-7B（4T token）比，它在 8 个指标上全部更低。所以“大致可比第一代 OLMo-7B”是一个依赖于选哪些指标的说法，不应泛化成“达到 7B 平均”。Table 7 又把 Qwen2.5/Qwen3/Llama-3.2 等开放模型放在一起：Huginn r=32 对 Qwen3-4B-Instruct（36T token）在 8 个指标上全部更低；这既可能是 token 预算/数据差异，也可能是架构/学习目标差异，论文没有做控制。

![Table 7：与 Qwen/Llama/Ministral 等开放权重的比较，包含 Huginn 与 merged 模型](../assets/papers/huginn/table7-open-weight-comparison-caption.png)

Table 7 里还列了 merged（权重 EMA）模型。Huginn merged r=32 的 GSM8K CoT 37.45/46.85，高于 r=32 的 34.80/42.08；但 ARC-E、ARC-C、HellaSwag 等知识/常识指标反而下降（68.22/32.85/49.39）。这说明 EMA 主要改善生成式推理/数学，不是全面变好；论文也没有把 merged 作为主模型。Table 9 的“baseline 46.63”与 Table 7 的 merged 46.85 接近，说明 Table 9 用的是 merged。这一点在比较 Table 8/9 与 Table 1/4 时容易混淆，必须记住。

### 4.2 数学与代码

Table 2 的数学结果有一个排版/口径问题需要先指出：caption 写“We report flexible and strict match for GSM8K and GSM8K CoT”，但表格里的数值对实际上是 strict/flexible；例如 r=32 带模板的 CoT 为 34.87/42.84，Figure 10 的 strict 曲线在 34 附近、flexible 曲线在 42 附近。也就是说，**caption 的顺序与数值/图形不一致**。本文按 strict/flexible 读，读者引用时也应按这个顺序，而不是按 caption。

![Table 2：数学基准；GSM8K 与 GSM8K CoT 报 strict/flexible 对（caption 写 flexible/strict，顺序相反）](../assets/papers/huginn/table2-math-benchmarks-caption.png)

不带模板时，Huginn r=32 的 GSM8K 为 28.05/28.20，CoT 为 32.60/34.57；带 chat template + system prompt 时，GSM8K 变为 24.87/38.13，CoT 变为 34.87/42.84。模板提高 flexible、降低 strict，说明同一模型对 prompt/答案格式非常敏感；论文把“w/ templ.”与“w/o templ.”作为两个设置，不能把它们当成同一评测。Minerva MATH 12.58、MathQA 26.60，与 OLMo-2-7B 的 19.08/37.59 仍有距离。数学结论应写成：**在 3.5B 且 0.8T token 的预算下，r=32 的 GSM8K CoT 已从 r=4/1 的近零提升到 42.84 flexible，但仍低于更强的 7B/32B 模型**，而不是“数学全面超过开源模型”。

![Table 3：代码基准；MBPP 24.80、HumanEval 23.17（r=32）](../assets/papers/huginn/table3-code-benchmarks-caption.png)

代码结果 MBPP 24.80、HumanEval 23.17，高于 Amber/Pythia/OLMo-1B/7B 的通用模型，但低于 StarCoder2-3B/7B（43.00/31.09 与 43.80/31.70）。论文的解释是“没有为代码专门训练数万亿 token”；这个解释合理，但不能替代与同 token 预算的代码模型比较。Table 3 也没有题目级置信区间；24.8 与 25.6 这种差距不应被过度解释。

### 4.3 循环深度与训练 token 的交互

![Figure 3：GSM8K CoT、HellaSwag、HumanEval 随训练 token 数和测试时循环数的变化](../assets/papers/huginn/fig3-benchmarks-during-training-caption.png)

Figure 3 展示的是训练 token 与测试时循环的二维关系。r=1 的曲线在 0.8T 时几乎不随训练 token 上升；r=8/16/32/64 在困难任务上显著上升。这支持作者的“改进被编码在循环块里”的判断：如果改进主要来自 prelude/coda，r=1 也应该随训练提升；但没有。作者进一步说“r=1 在早期 180B 与 800B 之间停止改进”，这和 Table 4 的 r=1 结果一致。要注意，Figure 3 的 r=64 在 800B 处并不总是最高（HellaSwag 约 64、GSM8K strict 从 700B 的 36 回落到 31），这可能是噪声或过拟合；论文没有给多次 seed，也没有解释为什么 r=64 在 800B 回落。它只能支持“r 增加通常有帮助”，不能支持“r=64 总是优于 r=32”。

![Figure 10：左图测试时循环 scaling（HellaSwag 较早饱和、GSM8K CoT/HumanEval 更晚）；右图 ARC-C 的 few-shot 数量改变饱和点](../assets/papers/huginn/fig10-recurrence-scaling-and-context-caption.png)

Figure 10 左图是全文最干净的“任务依赖饱和”证据：HellaSwag 在 r=8 左右接近饱和，GSM8K CoT strict/flexible 到 r=32 仍在上升，HumanEval 到 r=32 仍在上升。Figure 10 右图把 ARC-C 的 0/1/5/25/50-shot 放在一起：0-shot 约 8–12 次饱和，1-shot 约 20 次，25–50-shot 约 32 次。作者的解读是“更多上下文让模型用更多循环去提取信息”；另一个可能的解释是“更多 few-shot 改变了 prompt 长度/任务难度”，但两者的趋势都指向“循环深度不是固定最优”。这也是为什么论文的主模型训练均值是 32，而不是固定 8 或 64。

![Figure 12：r=1/4/32 在一系列基准上的准确率；容易任务在 r=1 就接近解，困难任务需要 r=32](../assets/papers/huginn/fig12-accuracy-saturation-caption.png)

![Figure 13：400 个随机 query 的逐循环准确率热图；黄色正确、蓝色错误、白色未评估](../assets/papers/huginn/fig13-query-accuracy-trajectories-caption.png)

Figure 12 和 13 把“任务依赖”从均值推进到 query 级。Figure 12 显示 SciQ、BLiMP 等任务在 r=1 已接近上限，HumanEval、MMLU、GSM8K 等在 r=32 才显著提升；Figure 13 显示有些 query 从一开始就正确，有些在某个循环后才变正确，也有 query 即使到 64 也错误（知识缺失，计算补不出来）。作者说“探索行为是数据依赖的，BBH 早期几乎混乱，SciQ 较平滑”，这符合热图观感，但没有给出统计量。这两张图是机制/定性证据，不是主结果；它们说明“均匀地给所有 token/token 位置相同深度”不是最优，但没有量化自适应能省多少平均计算。

### 4.4 固定深度基线与“循环是不是原因”

![Table 4：同一设置下 1 次核心前向的非循环基线，与 32 次循环的模型；0.18T 与 0.8T](../assets/papers/huginn/table4-fixed-depth-baseline-caption.png)

Table 4 是机制对照，而不是等算力对照。它把同一个架构、同一数据、同一训练设置下的非循环 baseline（1 次核心前向）与循环模型放在一起。0.18T token 时，r=32 的 ARC-E 53.62、HellaSwag 48.80、GSM8K CoT 9.02/10.24 都高于 baseline 的 46.42、37.34、1.82/2.20；r=1 的 0.18T 模型反而低于 baseline（34.01、29.19、0.00/0.15）。这有两个含义。第一，r=32 的收益不是“参数量更大”（同参数）；第二，r=1 的路径不是一个训练良好的固定深度模型，它只是随机深度训练后的一个浅层切片，不能用来代表“同架构固定深度”的基线。Table 4 的“r=1”行因此不能当作“非循环架构”的公平对照；真正的非循环基线是 0.18T 的 Fixed-Depth。

Table 4 的另一个问题是 token 预算：baseline 只训练 180B，循环模型训练到 800B。作者写“same training setup and data”，不是“same token/FLOPs”；在 0.18T 内比较是等 token，但 0.8T 行与 baseline 不是等 token。Table 4 因此能回答“在相同 180B token 上，循环是否比 1 次前向好”，不能回答“在相同训练 FLOPs 上，循环是否比一个更深/更大的固定模型好”。论文在 Limitations 中也明确说还需要“training fixed-depth transformers with the same FLOP count in pretraining, or training verbal CoT models targeting the same FLOP count at test time”。这是一条必须保留的边界：**Table 4 支持“循环是收益来源之一”，不支持“循环是高 FLOPs 预算下的最优用法”**。

### 4.5 读上下文：open-book 与“记住 vs 推理”

![Table 6：OpenBookQA 的 closed/open 设置；Huginn 38.2→49.2，OLMo-2 46.2→53.4](../assets/papers/huginn/table6-open-vs-closed-qa-caption.png)

Table 6 用 OpenBookQA 的 closed/open 设置做诊断：在 open-book 里给一个相关事实，Huginn 从 38.2 升到 49.2（+11.0），OLMo-2-1124-7B 从 46.2 到 53.4（+7.2）。作者的解释是“3.5B 记住了更少事实，但更能利用上下文推理”。这个解释与 Table 4 的“r=1 不随 token 改善”一致，也与 Figure 10 右图的 few-shot 趋势一致。但它是间接证据：open-book 的提升也可能来自“提示里直接包含答案线索”、任务格式变化、或模型对上下文的复制；论文没有做知识容量（bits/parameter）或反事实干预。它更适合作为“Huginn 的记忆—推理权衡”的一个假设，而不是证据链的终点。

### 4.6 推理成本：自适应退出、cache 共享与吞吐

![Figure 4：MMLU 四个类别的零样本 per-token KL 退出步数分布；红色是默认、绿色是连续计算](../assets/papers/huginn/fig4-adaptive-exit-histograms-caption.png)

![Figure 11：Figure 4 的额外 MMLU 类别](../assets/papers/huginn/fig11-additional-adaptive-exit-categories-caption.png)

Figure 4/11 是零样本自适应退出的分布。退出准则是：相邻两次循环的 next-token 分布 KL 小于 $5\times10^{-4}$ 就停止当前 token 的循环；图里显示不同类别平均步数不同（高中数学约 12.7，moral scenarios 约 16.2；continuous compute 降到约 11.9/16.0）。这说明模型在浅层就已经对一部分 token 收敛，也说明“连续计算”（用上一 token 的最终状态 warm-start）能把分布左移。它没有回答两个工程问题：退出后平均 token 生成时间是多少？与固定 32 步相比，吞吐提升多少？论文没有给 tokens/s 或延迟，也没有给每个 token 的实际退出步数均值/分布（只有图）。它也没有给“连续计算”对生成质量的系统评测，只有分布。

![Table 8：MT-Bench 1-turn 的 cache compression、baseline 和 KL 退出；作者称差异不显著](../assets/papers/huginn/table8-mtbench-inference-variants-caption.png)

Table 8 是 MT-Bench 1-turn 的准确性证据。cache compression s=4 为 5.856、baseline 64 为 5.693、s=16 为 5.687、baseline 32 为 5.662、s=8 为 5.631、KL 退出为 5.562。作者说所有差异“not stat. significant”；但论文没有给检验方法、p 值或效应量，标准误约 0.39，5.856 与 5.662 的差 0.194 在噪声范围内。这个表支持“这些零样本变体没有显著伤害 MT-Bench 1-turn”，不支持“cache 共享一定无损”或“KL 退出更优”；s=4 甚至略高，但不应被当作“cache 共享提升质量”。

![Table 9：merged 模型在 GSM8K 8-way CoT 上的自适应退出与 KV cache 组合](../assets/papers/huginn/table9-adaptive-exit-and-cache-caption.png)

Table 9 是比 Table 8 更强的证据，因为它在 GSM8K 8-way CoT 上测了多种退出准则和 cache 策略。baseline 46.63%；cache sharing 的 s=16 为 47.16%、s=4 为 47.08%、s=8（带 continuous compute）为 46.40%；KL 退出（threshold 5e-4，`latest-m4`）为 44.81%。作者据此说“模型对零样本效率改进 surprisingly robust，甚至 cache sharing 略有利”。这里要区分：**cache sharing 的准确率没有下降（47.08/47.16 vs 46.63），KL 退出下降 1.82 点**。1.82 点是否可接受取决于应用；论文没有给置信区间或题目级差异。cache sharing 的“略有利”更像是噪声，不应写成稳定增益。

Table 9 还暴露了术语问题：正文说“maximum KV-cache budget of 16 steps”，但代码/表里的 `compress-s16` 是 16 个核心层缓存槽位；Huginn 每个 loop 有 4 个核心层，所以 s=16 实际是保留 4 个 loop，s=4 是保留 1 个 loop。若按“16 个 loop”理解，会高估缓存节省。这个差异会在 §7 的代码核对中详细展开。

![Table 11：vLLM 输出吞吐；r=32 为 201 tok/s，32B OLMo-2 为 283 tok/s，7B 为 917 tok/s](../assets/papers/huginn/table11-inference-throughput-caption.png)

Table 11 是全文最容易被忽略、但对 infra 最重要的表。它把吞吐与准确率放在同一张表：Huginn r=4 1327 tok/s、r=8 726、r=16 380、r=32 201；OLMo-2-7B 917、OLMo-2-32B 283、OLMo-1B 5575、Pythia-2.8B 502。也就是说，r=32 的 3.5B 模型比 32B 模型还慢，尽管它的权重只有 3.5B；比 7B 模型慢约 4.6 倍。原因不神秘：每 token 的等效 FLOPs 随 r 增长，r=32 的有效层数是 132；权重内存小，不等于计算便宜。作者在 §D.9 明确说这是“minimal version”的 vLLM 实现、没有为性能优化，且 Huginn 的 head 形状是按 AMD MI250X 调的、在 NVIDIA 上不是最优；这会让绝对吞吐偏低，但不会改变“r 越大越慢”的定性结论。

这把“参数效率”和“推理效率”分开了：Huginn 的卖点是 **7GB 级权重**（3.5B bf16）而不是高吞吐；在 r=4 它比 7B 快，在 r=32 它比 32B 慢。论文的摘要说“naturally reduces compute costs via zero-shot per-token adaptive compute, KV-cache sharing and speculative decoding”，但 Table 11 测的是完整 r=32 路径，不是自适应/cache 路径；Table 9 只测准确率，不测 tokens/s。因此，**“成本降低”目前有内存/平均步数的机制证据，没有端到端延迟证据**。这一点与 Ouro 的 KV cache 讨论类似：模型侧可行性不等于服务侧收益。

### 4.7 任意深度稳定性

![Table 10：ARC 在 32–1024 次循环（132–4100 个有效层）上的 normalized accuracy](../assets/papers/huginn/table10-arc-depth-stability-caption.png)

Table 10 是论文对“任意深度”的最强证据：在 1024 次循环（4100 个有效层）时，ARC normalized accuracy 仍在 37.0–37.9 之间，没有随深度崩塌。这个结果比“r=64 比 r=32 好”更重要，因为它说明模型学到的迭代没有在测试时分布外立刻发散；它也解释了为什么作者敢把“unroll to arbitrary depth”写进摘要。但证据边界是：只有 ARC 一个数据集、只有 accuracy、没有 timing/memory；论文说“performance typically saturates around 64–72”，但 Table 10 没有 72 的点，也没有其他任务的 1024 曲线。把 37.0–37.9 读成“学到一个稳定的算法”是作者的解释；更严格的说法是“ARC 在这个深度范围内没有崩，且没有超出噪声的下降”。这已经足够支持“可展开”，但还不足以支持“任意深度都保持同样质量/成本”。

### 4.8 潜在轨迹：机制观察，不是因果证明

![Figure 5：一个 unsafe 问题中每个 token 的潜在状态到 r=128 稳态的距离热图](../assets/papers/huginn/fig5-latent-convergence-caption.png)

![Figure 6：token “3” 的轨道与 token “wrong” 的滑杆；PCA 前 6 维](../assets/papers/huginn/fig6-latent-token-trajectories-caption.png)

Figure 5 展示 token 级收敛速度：同一句子里，关键 token（例如 “school”“really”“wrong”）的潜在状态需要更多循环才接近 $s^*$，而一些功能词很快收敛；有 token 的轨迹不单调，甚至绕圈。Figure 6 进一步展示 “3” 的轨道和 “wrong” 的单向漂移（作者叫 slider）。这些图支持一个直观机制：模型把“这一步需要继续算”编码在状态轨迹的几何形态里；但它们是少数样本的 PCA 可视化，没有对轨迹做统计检验，也没有干预（例如只改变某个 token 的轨迹或循环次数，观察答案是否变化）。因此它们适合作为“模型在做什么”的假设生成，不足以证明“orbit 是算术能力的原因”。

![Figure 14：三个问题的潜在空间主方向；深色是起始、亮色是结束](../assets/papers/huginn/fig14-latent-main-directions-caption.png)

![Figure 15：数学问题中各 token 的轨迹；token “3” 呈现轨道](../assets/papers/huginn/fig15-math-trajectories-caption.png)

![Figure 16：trivia 问题中各 token 的轨迹；简单 token 收敛到固定点](../assets/papers/huginn/fig16-trivia-trajectories-caption.png)

![Figure 17：unsafe 问题中各 token 的轨迹；“school”“really”“wrong”等的异常运动](../assets/papers/huginn/fig17-unsafe-trajectories-caption.png)

![Figure 18：trivia 序列的潜在收敛热图](../assets/papers/huginn/fig18-trivia-convergence-caption.png)

![Figure 19：system prompt 片段的潜在收敛热图](../assets/papers/huginn/fig19-system-prompt-convergence-caption.png)

![Figure 20：unsafe 问题片段的潜在收敛热图](../assets/papers/huginn/fig20-unsafe-convergence-caption.png)

![Figure 21：少数 token 的多条 s0 轨迹；路径独立性](../assets/papers/huginn/fig21-path-independence-tokens-caption.png)

![Figure 22：数学问题前 40 个 PCA 方向的多轨迹路径独立性](../assets/papers/huginn/fig22-path-independence-math-pca-caption.png)

![Figure 23：trivia 问题前 40 个 PCA 方向的多轨迹路径独立性](../assets/papers/huginn/fig23-path-independence-trivia-pca-caption.png)

![Figure 24：unsafe 问题前 40 个 PCA 方向的多轨迹路径独立性](../assets/papers/huginn/fig24-path-independence-unsafe-pca-caption.png)

Figure 14–24 是附录的扩展。Figure 14 把整个序列的 token 轨迹投到 3D PCA，Figure 15–17 是单 token 轨迹，Figure 18–20 是距离热图，Figure 21–24 是多条 s0 的路径独立。作者的解释是：模型在潜空间里出现固定点、轨道、滑杆，且不同初始化会收敛到相似轨迹；这说明模型在训练目标之外“自发”形成了迭代算法。这个解释的证据是视觉观察，不是训练目标/因果分析。特别是 Figure 21–24 的“路径独立”是几条采样轨迹的重叠；论文没有给不同 s0 到最终状态的数值距离、方差或 failure rate。它仍值得作为后续机制研究的线索，但不能替代定量机制验证。

## 5. 组件级设计动机：哪些是作者说的，哪些是重构的

### 5.1 设计动机矩阵

| 设计 | 论文给出的动机 | 具体失败/目标 | 机制 | 证据与边界 | 结论 |
|---|---|---|---|---|---|
| prelude–core–coda，2/4/2 | 作者引用固定深度 Transformer 的层功能差异：首尾层与中间层不同、中间层更可互换 | 需要一个可重复使用、又不需要重新学习输入/输出接口的中间块 | 少量 prelude 把 token 变到潜在空间，4 层 core 反复迭代，coda 解码 | §3.1–§3.2；没有 2/4/2 与 1/4/1、3/4/3 的大规模消融 | 作者有依据，但不是本论文证明的最优拆分 |
| 核心只循环 4 层（而非整栈） | 未单独说明；由 8 真实层、核心 1.5B、总计算预算推断 | 让权重共享的“可复用块”足够小，同时保持表达力 | 4 层 core 的参数 1.5B 被反复使用，prelude/coda 只算一次 | 架构配置与参数计数；没有 core 层数 2/4/8 的消融 | 设计合理，但“为什么是 4”未被回答 |
| 每次循环注入 e（而非只用 s0） | 作者用梯度下降作类比：每一步都要看数据；否则迭代与数据无关 | 防止核心退化成只依赖初始条件、无法学习数据相关迭代 | $u_i=A([s_{i-1};e])$；数据在每个循环步都参与状态更新 | §3.1–§3.2；没有“只注入一次”的大规模对照 | 有明确机制，属于 author-stated |
| adapter 用拼接而非加法 | 作者说小模型加法也可以，大规模拼接最好 | 保留输入嵌入特征，避免状态与嵌入的简单相加丢失信息 | $A$ 从 $2h$ 压到 $h$；每个循环步都重新融合 | §3.2；“works best at scale”没有并列数字 | 经验性选择，证据弱于叙述 |
| 随机 s0（截断正态） | 作者引用 path independence：不同初始化收敛到同一数据相关稳态 | 训练/推理从随机起点出发，仍能收敛到可用状态 | $s_0\sim\mathcal{N}(0,\sigma^2I)$，截断正态；推理也采样 | §3.1、§C.1、Figure 21–24；轨迹是定性可视化，没有数值收敛率 | 机制可信，定量证据有限 |
| sandwich RMSNorm | 作者说小规模多种 norm 都行，大规模 sandwich 是“required” | 循环会放大状态、导致 token 维塌缩或循环被忽略 | 注意力/MLP 前后都归一化，限制每步状态尺度 | Figure 8 的两个失败 run 与主 run；没有 2×2×2 因素隔离 | 有直接失败—修复证据，但只有一个成功 run |
| 随机循环深度 + log-normal Poisson | 作者要让同一权重覆盖多个深度，重尾覆盖长循环 | 固定 r 训练会让推理时换深度失效；均匀分布缺少长尾 | 训练时采样 r，模型只在最终输出受监督；重尾覆盖 64/1024 | §3.3、Figure 2、Table 5；Table 5 只有 132M/10B PPL，主模型无多 seed | 主方向有证据，重尾最优性未证明 |
| 截断反传 k=8 | 作者要让激活/反向计算不随重尾 $r$ 增长 | 重尾会出现很大 $r$，全反传在显存/时间上不可控 | 前 $r-k$ 步在 no_grad 下执行，只反传最后 k 步；prelude 仍每步收到梯度 | §3.3；没有全反传或 k=1/4/8/16 的大规模对照 | 工程上必要，学习效果未被隔离 |
| 只在最终 coda 读出 | 论文没有单独辩护；由“最终状态才生成 next-token”自然得到 | 避免每个循环步都加 LM head 和退出监督 | 每个 r 只算一次最终 CE；没有 per-step loss | §3.3；没有 all-depth head 的对照 | 简化训练，但“浅层是否可用”没有直接训练 |
| cache sharing（固定槽位覆盖） | 作者说标准 Transformer 要从头训练这种能力，而循环模型“天然支持” | 每个 loop 一份 K/V，32/64 loop 下缓存过大 | 固定 slot，按循环覆盖；不显著改变准确率 | §5、Table 8/9；没有显存/带宽实测，代码是 per-layer 跨 loop | 可行性证据，不是 infra 设计 |
| 零样本 KL 退出 | 作者说标准模型的早退需要 exit head/专门训练，而该模型可以零样本 | 每 token 的计算量固定 32 步，简单 token 浪费 | 相邻步 next-token 分布的 KL < 5e-4 就停 | Figure 4/11、Table 8/9；没有训练 gate，没有墙钟，batch=1 | 有趣现象，生产可用性未证明 |
| continuous compute（warm-start） | 作者说可利用上一 token 的最终状态，减少收敛步数 | 每个 token 都从随机 s0 开始，跨 token 的潜在信息被浪费 | 新 token 的 $s_0$ 用上一 token 的 $s_r$ 代替随机采样 | §D.6、Figure 4；只有步数分布，没有系统质量/延迟 | 机制合理，证据仍窄 |
| self-speculative decoding | 作者说循环模型可以少循环草稿、多循环验证，不需要外部 draft | 标准投机需要额外 draft model/head；循环模型天然有不同深度 | draft 用较少 r，verify 用更多 r；草稿状态可复用 | §5；论文没有实验；当前代码后来才有 `generate_speculative` | 设计假设，不是已验证方法 |
| 权重 EMA（merged） | 作者用 EMA 模拟 cooldown，改善 GSM8K | 主 run 用常数学习率，没有 cooldown | 最后 75 个 checkpoint、β=0.9、dilation 7 | §4.4、Table 7/9；改善数学，但知识指标下降 | 有用但不全面，不能当主模型 |

### 5.2 三个真正支撑论文的设计

第一，**把“深度”从参数数量里拆出来**。普通 Transformer 要增加深度就增加层数，层数增加会同时增加参数、权存和通信。Huginn 把一个 4 层 core 反复用，r=32 时权重仍是 3.5B，但每 token 的有效层数变成 132（论文 §3.1–§3.2）。这个设计的直接收益不是“更快”，而是“在固定权重内存下可以花更多计算”。在单卡/有限 GPU 的场景，这个性质有价值：权重 7GB 级，而 32B 模型权重 64GB 级；你可以用 3.5B 的显存占用，换来 52.6B 的物化计算。它的代价是每 token 的 FLOPs 大幅上升，Table 11 的 201 tok/s 就是代价。

第二，**把数据注入和初始状态分开**。$s_0$ 只负责启动一个迭代，$e$ 每个循环步都参与更新；这样核心不是“在闭眼循环”，而是一个依赖输入的数据算子。这个设计能解释为什么模型在训练时随机 r、测试时可以在不同 r 上使用：只要核心学到的是一个数据相关的迭代，换 r 就是换迭代次数，而不是换函数。这个机制也解释了作者为什么强调 path independence：随机 s0 不应改变最终答案；Figure 21–24 的多条轨迹是这种主张的可视化证据。

第三，**把稳定性当作一等设计问题**。Figure 8 的两个失败 run 说明，循环不是“把 depth 加大就行”：无参数 norm/无嵌入缩放/加性 adapter/高学习率会塌缩；换成 pre-norm + 嵌入缩放后虽然恢复，但模型学会忽略状态；只有回到 sandwich + 低学习率，才出现“r 越大 PPL 越低”。这是论文最有价值的工程经验之一。但它的证据是三条 run，不是受控消融；论文没有报告多个随机种子的方差，也没有把每个因素单独拆开。读者应把它当作“这个配方在这套设置下可行”，而不是“sandwich 是循环训练的唯一或最优解”。

### 5.3 作者没有解释、但影响结论的设计

有几个选择在论文中没有得到理由。第一，**为什么核心是 4 层**。8 个真实层、2/4/2 的拆分在 §3.2 给出，但没有 2/4/8 层的对照；因此“4 层是最佳”是未验证的。第二，**为什么平均 32 次循环**。Figure 2 给出 32 的分布，但没有 8/16/32/64 的训练成本—收益曲线；主模型只训练了一个 32 均值的版本。第三，**为什么只在最终 coda 读出**。这简化了训练，但没有 per-step head 的对照；因此“只读最终状态是否损失浅层能力”没有被隔离。第四，**为什么先 prelude 2 层、coda 2 层**。作者引用层功能差异，但没有在同等参数/计算下比较 1/4/1 与 2/4/2。第五，**为什么用 token 级 KL 作为退出准则**。Figure 4 显示它有效，但没有与训练过的 exit head 或 entropy 准则在同一模型上比较（Table 9 有 entropy/minP/argmax，但那些也是零样本，不是训练 gate）。这五个“未解释”会进入 §8 的待验证清单。

## 6. 技术主张—证据矩阵

| 技术主张 | 证据类型 | 论文证据 | 评审结论 |
|---|---|---|---|
| 3.5B 模型可以在 800B token 上稳定训练循环深度 | 直接但单次 | §4.1、Figure 8/9、Table 5 | 有一个成功 run；训练代码/数据公开；但没有多 seed、没有不同规模的 scaling law |
| 增加 r 提升推理/数学/代码 | 直接（同一模型，多 r） | Table 1、Figure 10、Figure 3 | 对若干任务成立；没有 seed/CI；r=64 并非总优于 r=32；任务依赖 |
| 收益来自循环，而不是 prelude/coda | 间接/部分 | Table 4（r=1 vs r=32；r=1 不随 token 改善） | 支持“循环块是主要收益来源”；但 baseline 只有 180B、r=1 不是公平固定深度对照 |
| 同参数下循环优于 1 次前向 | 直接但非等 FLOPs | Table 4 at 0.18T | 等 token、同参数、同数据；循环多 31 次前向。是机制证据，不是效率证据 |
| 3.5B 达到 32B/50B 的“计算等价” | 一部分/被反证 | §4.1 文字、Table 1 的 32B 行、Table 11 | **不成立**作为能力等价：同 0.8T 的 32B 在 8 项上更高；r=32 吞吐更低。成立的是“每 token FLOPs 等价” |
| 同条件 50B 固定深度模型（未训练） | 无 | §4.1、§8 文字 | 没有 50B 固定深度实测；不能判断质量/成本交叉点 |
| 更多上下文使循环更有用 | 间接 | Figure 10 右、Table 6 | 趋势支持；few-shot 同时改变任务难度/格式，不能单独归因于“利用上下文” |
| 零样本 per-token 自适应退出 | 部分 | Figure 4/11、Table 8/9 | 准确率/步数分布有；没有训练 gate 的对照，没有墙钟，batch=1 |
| KV cache 共享几乎无损 | 部分 | Table 8/9 | 在 MTBench 1-turn 和 GSM8K CoT 上准确率接近；没有内存/延迟实测，没有多数据集/多 batch |
| R=4/8/16/32 的 cache compression | 部分 | Table 9 | 只测 merged 模型；没有内存数字；s 的语义在正文/代码间不一致 |
| continuous compute 减少步数 | 间接 | Figure 4/11 | 步数分布左移；没有质量/延迟的系统结论 |
| self-speculative decoding | 无 | §5 设计 | 没有 draft 长度、接受率、加速、质量；不能算已验证贡献 |
| 1024 次循环稳定 | 直接但只 ARC | Table 10 | ARC 没有崩塌；其他任务/显存/时间未知；不能推断所有任务 |
| 模型学到 path independence | 定性 | Figure 21–24 | 少数轨迹的视觉重叠；没有距离/失败率/多 seed |
| 模型自发学到 orbit/slider | 定性 | Figure 5/6/14–24 | 有趣的机制观察；没有因果干预或统计检验 |
| norm/init 是规模训练的关键 | 直接但少量 run | Figure 8/9 | 两个失败 run + 一个成功 run，支持“这个配方”；不能区分每个因素 |
| 3.5B 权重内存小、推理吞吐高 | 部分/反证 | Table 11 | 权重小；r=4 快，r=32 比 7B/32B 慢；不是“高吞吐推理架构” |
| 训练数据/代码/检查点可复现 | 直接 | 公开仓库、数据、HF | 代码和数据公开；训练规模大，未独立重跑；HF 权重有重复 embedding 的上传问题 |

## 7. 代码、检查点与论文的对照

### 7.1 模型与参数

论文时代仓库的 `recpre/model_registry.py` 中 `nebel-raven-3.5b` 定义：`n_layers_in_prelude=2`、`n_layers_in_recurrent_block=4`、`n_layers_in_coda=2`、`n_embd=5280`、`n_heads=55`、`n_kv_heads=55`、`head_dim=96`、`intermediate_size=17920`、`vocab_size=65536`、`tie_embeddings=True`、`mean_recurrence=32`、`mean_backprop_depth=8`、`injection_type="linear"`、`block_class_name="SandwichBlock"`。注册表注释给出总参数 3,509,051,040、循环块 1,581m、32 次循环的物化参数 52,535m；HF 配置与之一致。`RecurrentGPT`（`recpre/model_dynamic.py`）把 prelude、adapter、core、coda 放成四个模块；`forward` 只在 coda 后算 loss；`iterate_forward` 先跑 `num_steps_no_grad`，再跑 `num_steps_with_grad`；`randomized_iteration_sampler` 用 `poisson-lognormal-filling`。这些都是论文方法的代码对应。

HF 的 `config.json` 是同一个架构的推理配置；`model.safetensors` 元数据报告 3,911,400,096 个 F32 参数，原因是上传带了两份 tied embedding。模型卡在 “Note” 中明确说明这是上传问题，不应把它当成 3.9B 架构。本文的“3.5B”沿用论文/注册表；引用 HF 元数据时应注明 3.911B 是检查点文件计数，不是架构参数。

### 7.2 训练采样：论文的“每条序列”与代码的“每个 micro-batch”

论文 §3.3 写“给每条输入序列采样 r”，§C.1 又写“每个 micro-batch 一个 r，并在 worker 间同步”；代码的 `lockstep_n`/`lockstep_k` 在主 run 的 YAML 中为 `True`，sampler 用固定 seed、按 step 生成一个 `n`/`k`，再通过 `poisson-lognormal-filling` 得到 `p`、`n`、`k`。这不是“每条 4K 序列独立采 r”，而是一个 micro-batch（4096 个 token）共享一个深度；在 4096 GPU 的数据并行下，如果 `lockstep_*` 仍为 True，则跨 rank 也同步。论文对这个近似的解释是“提高利用率、且小规模验证不影响收敛”，但没有给该验证的数值。这个差异会影响训练分布的方差，也影响“每个输入可以有不同的计算预算”的直觉；它是复现时必须先确认的一点。

此外，代码的 `k` 并不是恒等于 8：`p` 是采样的总循环数，`n=max(p-8,0)`，`k=min(8,p)`；当 `p<8` 时全部步骤都反传。论文正文写“fix k=8”，代码是“最多 8”。这个差别在平均 PPL 上可能很小，但在解释“固定 8 步反传”时不应忽略。代码还把 prelude 的梯度保留在每个循环步（因为 `e` 每次注入），这与论文 §3.3 的文字一致。

### 7.3 推理缓存：代码里是“每核心层跨 loop 复用”，不是“层与层共享”

`recpre/raven_modeling_minimal.py` 的 `HuginnDynamicCache` 把缓存存成“按 `step_idx`（层/循环出现的序号）再按 token 位置”的字典；`step_idx` 是 `block_idx` 沿 prelude/core/coda 的展开计数，不是“第几个 loop”。`compress-sN` 对 `step_idx > 1` 做 `(step_idx - 2) % N + 2`，把核心层的后续循环映射到前 N 个槽位；`latest-m4` 在 token 提前退出时，从同一 `m4` 位置里找“该 token 最近的可用 step”。因此：

- 共享的单位是**每个核心层在所有循环中的 K/V**，不是把某一层的缓存拿去给另一层用；论文正文“sharing the cache between layers”应理解为“跨展开层/循环步复用”，不能按字面理解成 cross-layer attention。
- `s=4` 在 Huginn 中不是“保留 4 个 loop”，而是“保留 4 个核心层槽位”；因为每个 loop 有 4 个核心层，它等价于保留 1 个 loop 的 4 层缓存。论文 §5 说“budget of 16 steps”时，代码里 `s=16` 实际是 16 个核心层槽位（4 个 loop）。这个语义差异会直接影响对“缓存节省了多少”的判断。
- 全量缓存的有效层数是 132（2+4×32+2）；按 HF 配置，每个 token 每层 K/V 为 $2\times55\times96\times2=21{,}120$ 字节。4K 上下文的全量缓存约 10.6 GiB（仅 K/V，不含框架/激活/权重）；`s=4`（8 层）约 0.64 GiB、`s=8`（12 层）约 0.97 GiB、`s=16`（20 层）约 1.61 GiB。这些是本文按 HF 配置做的估算，不是论文实测；它们说明“32 个 loop”带来的缓存压力有多真实，也说明 Table 9 的准确率结果有多重要。
- 训练/推理的最坏情况不是只有 decode：如果 prefill 也要用全量缓存，峰值是 132 层的缓存；`compress-s` 可以在 prefill 阶段就覆盖，但论文没有把 prefill 峰值单独报出来。Table 9 也没有给“实际分配了多少字节”。
- `HuginnDynamicCache` 是非分页字典；没有 paged attention 的 block table、没有 continuous batching、没有 prefix caching 或请求间隔离。代码的 per-token adaptive 路径甚至有 `assert input_ids.shape[0] == 1`（“currently the cache doesn't support batching with adaptive compute”）。所以 Table 9 的 adaptive/cache 结果是单请求/科学实验口径，不是服务端口径。

### 7.4 吞吐与自定义实现

Table 11 的 `tok/sec` 来自 §D.9：在单张 NVIDIA RTX 6000 Ada 上用 vLLM V1、128 个 prompt、输入 512、输出 512 的随机数据，测“output tokens/s”；论文称是“minimal version”的实现，没有为性能优化。它把 32B OLMo-2 的吞吐按每 GPU 报告，说明 32B 使用了多卡。这个测量不是完全公平：Huginn 的 head_dim 96 是按 AMD MI250X 调的形状，在 NVIDIA 上可能不最优；Pythia-2.8B 也因未触发 flash attention 而异常慢。但即便把实现因素考虑进去，r=32 的 201 tok/s 与 r=4 的 1327 tok/s 之间的 6.6× 差距，以及 r=32 比 7B 的 917 tok/s 慢 4.6×，都直接来自每 token 的层评估数。论文的“compute cost reduction”只能从“每 token 少算（adaptive）”或“缓存更小（cache sharing）”推出，不能从“权重更小”推出。

### 7.5 当前代码新增的 self-speculative 路径

当前 HEAD（`1ea7220`）的 `raven_modeling_minimal.py` 增加了 `generate_speculative`：`draft_steps`、`lookahead_for_draft`、`verification_threshold`、批量接受/回滚、`clear_last_k_entries` 等。它不在论文时代提交里，也没有对应的论文实验；不能用来证明 §5 的设计“已验证”。它的存在只说明：**在设计层面，循环模型确实可以复用浅层状态做 draft、用深层状态做 verify；但工程上还需要接受率、草稿长度、验证预算、缓存回滚和 batch 调度的数据**。本文把它作为 Topic 中的“待验证方向”，不作为主结论。

### 7.6 OpenReview 与检查点边界

OpenReview 的论文记录（`S3GhJooWIC`，NeurIPS 2025 spotlight）可查；但 review/meta-review 端点被挑战页拦截，本文没有取得逐条评审。因此本文不能声称“reviewer 已经验证了某个假设”或“rebuttal 已经修复了某个问题”。能确认的是：论文被 NeurIPS 2025 接收为 spotlight；这比“未经评审的 preprint”多了一层筛选，但接收不等于每个技术细节都被验证。HF 检查点没有独立跑推理；Table 11 的吞吐也没有在本机复现。

## 8. 局限、工程边界与待验证项

### 8.1 证据边界

1. **只有一个主模型尺度**。3.5B 是一个点，不是 scaling law。论文没有在 0.8T 上训练 1B/7B/32B 的循环模型，也没有给“模型规模 × 循环深度”的二维曲线；因此不能把“3.5B 的经验”外推到“所有规模的循环模型都这样”。
2. **主模型只有一次成功 run**。Figure 8 的两个失败 run 提供了稳定性证据，但没有多 seed 的方差；Table 1 的 0.5 点差异、Table 8 的不显著差异都没有置信区间。唯一的标准误是 MT-Bench。
3. **Table 4 不是等 FLOPs**。baseline 只有 180B token、1 次前向；循环模型 180B token、32 次前向，或 800B token、32 次前向。论文在 Limitations 中明确承认还缺“同 FLOPs 的固定深度 Transformer”和“同 FLOPs 的 verbal CoT”对照。这是最重要的证据边界：**它支持循环深度的可行性，不支持在相同计算预算下循环优于其他 scaling 方式**。
4. **“32B/50B 计算等价”不是质量等价**。同 token 预算的 32B OLMo-2 在 Table 1 的 8 项上全部更高；r=32 的吞吐还更低。3.5B 的优势是权重内存，不是每 token 成本。
5. **自适应退出/缓存不是端到端成本证据**。Table 8/9 只有准确率；没有平均步数、tokens/s、显存占用、batch 大小、TTFT/延迟。Table 11 测的是完整 r=32，不是 adaptive/cache 路径。自适应路径在公开代码中只支持 batch 1。
6. **self-speculative 没有实验**。论文只给设计；当前代码后来加了实现，但没有接受率、加速、质量或 batch 结果。
7. **机制证据是定性的**。Figure 5/6/14–24 是少数样本的 PCA/距离可视化；没有对 orbit/slider 做因果干预，也没有把轨迹与准确率做统计关联。Figure 21–24 的“path independence”没有数值收敛率或 seed 方差。
8. **安全/忠实性未系统评估**。论文的“unsafe question”只是轨迹示例，不是 HEx-PHI 之类的安全基准；没有 refusal rate 或 harmfulness 分数。它的结论“模型在思考后拒绝回答”是作者描述，不是可复核的安全结论。
9. **数据/评测不匹配**。Huginn 800B token、代码/数学倾斜；OLMo-2/Qwen3 训练 4T/36T token，数据配比不同；Huginn 的 tokenizer 也在指令数据上训练。Table 1/7 的差异不能只归因于架构。
10. **没有数据混合/ tokenizer 的消融**。作者明确说受算力限制没有做；tokenizer 在 instruction split 上训练，可能影响 benchmark 格式/数学符号。
11. **没有 full BPTT、core 层数、平均 r 的消融**。这限制了对“为什么 4 层、为什么 32、为什么 k=8”的因果解释。
12. **图表/排版层面的可复核性**。Table 2 caption 的 flexible/strict 顺序与数值相反；正文“16 steps”与代码 `s=16` 的槽位语义不一致；“800B”与“795B”并存；Figure 18–20 的 x 轴标签与 caption 在原排版中轻微重叠；HF 权重有重复 embedding。这些不影响主结论，但引用时必须用数字/代码而不是单句文字。

### 8.2 如果要做成服务系统，还缺什么

- **缓存布局与分页**：当前是每层/每 slot 的字典，不是 paged attention 的 block table。需要决定 per-loop 是 4 套 block 还是共享 block；`latest-m4` 在连续 batching 下如何为每个请求维护“最近可用 step”；prefix caching 如何处理“缓存被覆盖”后的失效；不同请求的 `s`、`r`、`L` 不同时如何隔离。
- **调度**：per-token 退出导致每个请求的循环步数不同，batch 内会出现“同一层不同 token 处在不同循环步”。需要把循环步作为调度维度（或按 step 分组），并处理 early exit 后的 KV 缺失。论文的 `batch=1` 只是科学实验；continuous batching 需要新的 cache/metadata 设计。
- **prefill**：如果 prefill 也要完整 132 层缓存，峰值显存会非常高；`compress-s` 可以降低，但会改变 prefill 的注意力。需要测量首 token 延迟、峰值显存与质量。
- **解码吞吐**：Table 11 只测 full r=32；需要测 adaptive、cache sharing、speculative 各自在真实 batch 下的 tokens/s、TTFT、尾延迟；还要和 32B/7B 在同精度、同 batch、同 GPU 上比。
- **数值/精度**：论文用 bf16；Table 9 的 cache/adaptive 都是 bf16。循环 32 次、cache 覆盖 32 次可能放大数值误差；没有误差分布、溢出/NaN 统计。
- **训练/推理一致性**：训练时每步都注入 e、只最终输出；推理时若提前停在第 8 步，浅层状态没有被显式训练成“可解码”。需要一个浅层可解码性的测量，否则 adaptive 的精度损失随时可能超出 Table 9 的两个数据集。
- **与 RL/CoT 后训练结合**：论文只有预训练+指令混合，没有 RL；没有“把 CoT 内化到循环”的实验。Ouro 有 Stage II/RL 的讨论；Huginn 没有。
- **部署硬件**：训练在 MI250X，吞吐在 RTX 6000 Ada；head_dim 96 在 NVIDIA 上不是最优。需要按目标硬件调 shape/kernel；否则 Table 11 只能当 ballpark。

### 8.3 值得做的后续实验

1. 在同 token/同 FLOPs 下训练固定深度 3.5B/7B/32B baseline，比较 r=32 与固定深度；这是论文自己指出的缺口。
2. 在同测试时 FLOPs 下比较 Huginn r=32 与 verbal CoT（相同模型或同规模），把“latent vs verbal”从概念对比变成成本对比。
3. 给 r=8/16/32/64 的训练各跑 3 个 seed，报告均值/方差；检查 r=64 在 800B 的回落是否稳定。
4. 做 core 层数 2/4/8、prelude/coda 1/2、k=1/4/8/16、平均 r 16/32/64 的受控消融；这比再加一个 benchmark 更能解释为什么是当前配置。
5. 在 GSM8K/MATH/HumanEval 上测 adaptive/cache 的 tokens/s、平均步数、显存峰值；把 Table 9 的准确率与 Table 11 的吞吐接起来。
6. 把 adaptive 路径改成 batch>1/continuous batching；测 prefix caching 与 cache overwrite 的正确性。
7. 对 orbit/slider 做干预：对某 token 的轨迹做扰动、或把某层的循环步裁剪，看答案是否按预期变化；把“机制观察”变成因果证据。
8. 在安全基准（如 HEx-PHI）上测 refusing/unsafe；不要只用一条 unsafe 示例。

## 9. 版本差异、来源与结论

### 9.1 arXiv v2 与 camera-ready 的差异

- arXiv v2（2025-02-17，37 页）有 25 个 Figure、8 个 Table，共 33 个编号对象；camera-ready（NeurIPS 2025，52 页）有 24 个 Figure、13 个 Table，共 37 个对象。它不是简单“加了 4 个对象”，而是重排了主文/附录，并把 32B 基线、vLLM 吞吐、GSM8K adaptive/cache、1024 稳定性等补进来。
- camera-ready 的 Table 1/2/3 增加了 OLMo-2-32B-0.8T；Table 11 给 tok/s；Table 9 给 GSM8K 上的 adaptive/cache；Table 10 给 1024 深度；Table 5 给小规模采样分布消融；Table 8 与 v2 的 MT-Bench 表对应；Table 12/13 对应 v2 的数据表。
- camera-ready 的 Table 2 caption 仍写“flexible and strict”，数值对是 strict/flexible；v2 也有这个顺序问题。说明这是排版/写作层面的遗留，不是 v2 到 camera-ready 的修复。
- camera-ready 的摘要新增“naturally reduces compute costs via zero-shot per-token adaptive compute, KV-cache sharing and speculative decoding”；这正好对应 Table 9/11 的新证据，但 speculative decoding 仍无实验。
- 本文使用 camera-ready 作为主源；引用“本文 §X”时用 camera-ready 的编号。若读者只有 arXiv v2，请以 v2 的 Figure/Table 编号为准；v2 的 Figure 5/6/7/8/9/10/11/12 等与 camera-ready 的编号并不一一对应。

### 9.2 本次核对的范围

- 阅读：camera-ready 的正文、附录 A–F、Table 1–13、Figure 1–24；arXiv v2 用于差异核对。
- 代码：论文时代 commit `bfd495b` 的 `model_dynamic.py`、`model_registry.py`、`raven_modeling_minimal.py`、`train.py`、`launch_configs`；当前 HEAD `1ea7220` 只核对后来新增的 `generate_speculative` 与 cache/adaptive 路径。
- 配置：HF `config.json`、`README.md`、模型元数据；HF 修订 `bb6621b`。
- 未做：GPU 训练/推理复现、权重下载、OpenReview 逐条评审、vLLM 吞吐复测。
- 图表：37/37 个 camera-ready 编号对象，逐图原分辨率 QA；见 [Figure inventory](../evidence/figure-inventory.md)。
- 本报告在冻结前运行结构、发布与 promotion-plan 校验；正文只报告结论，不把校验器输出当成叙事质量证明。

### 9.3 结论

Huginn 的核心贡献可以一句话概括：**把“每 token 的计算深度”从“参数数量”里拆出来，用 3.5B 权重和 32 次循环核心，在 800B token 上训练出一个可在测试时用 1–64/1024 步的潜空间迭代器。** 它的主要证据是：Table 1 的 r=4→32 提升、Figure 10 的任务依赖饱和、Table 4 的 180B 同 token 对照、Table 9/8 的自适应/cache 准确率、Table 10 的 1024 步稳定、以及 Figure 5/6/14–24 的轨迹观察。它的主要边界是：只有 3.5B/一次主 run；Table 4 不是等 FLOPs；同 0.8T 的 32B 在 Table 1 的 8 项上更高；r=32 的吞吐比 7B/32B 低；adaptive/cache 没有端到端延迟/显存；self-speculative 没有实验；机制证据是定性的。

因此，这篇论文适合被读成“**循环深度作为第三条 scaling 轴的开创性可行性研究**”，而不是“3.5B 打败 32B 的结论论文”。它的工程价值在于：权重内存小、测试时计算可调、缓存可压缩、任意深度稳定；它的工程代价在于：每 token FLOPs 高、吞吐低、adaptive/cache 还停留在单请求/科学实验、距离 paged attention/continuous batching/prefix caching 的生产级设计还有明显距离。它和 Ouro、Floodgates 的关系也应这样理解：Huginn 先证明“深度循环可以大规模训练”，Ouro 再把它做成带退出门/全深度监督的 7.7T 模型，Floodgates 再把浅循环用作多 token 草稿；三者共享“权重共享换深度”的思路，但监督、服务形态和证据边界不同。

### 9.4 主要来源

- 论文：NeurIPS 2025 camera-ready（OpenReview `S3GhJooWIC`，52 页）；arXiv:2502.05171v2。
- 代码：<https://github.com/seal-rg/recurrent-pretraining>，论文时代 commit `bfd495b8ccc77b5c63674717c168a4b62b3c3e2a`（2025-02-14），当前 HEAD `1ea7220ec7eb42d13e89db0663df254d0bcdc28e`（2025-12-29）。
- 模型：<https://huggingface.co/tomg-group-umd/huginn-0125>，修订 `bb6621b65e90b6a4b9b29ef88dc83866d450470c`；HF 参数计数 3,911,400,096 是重复 tied embedding 后的文件计数。
- 数据：<https://huggingface.co/datasets/tomg-group-umd/huginn-dataset>。
- 公开评审：OpenReview `S3GhJooWIC`（NeurIPS 2025 spotlight）；review 端点被挑战页拦截，未取得逐条评审；ICML 2025 ES-FoMo III workshop 版本为 `D6o6Bwtq7h`。本文不做 reviewer 观点的逐条归因。
- 相关 canonical：Ouro（`../papers/ouro.md`）、Floodgates（`../papers/floodgates.md`）、Topic（`../topics/looped-models-and-speculative-decoding.md`）、Figure inventory（`../evidence/figure-inventory.md`）。
