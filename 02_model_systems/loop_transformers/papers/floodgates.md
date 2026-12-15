---
tags:
  - paper
  - collection/loop-transformers
  - domain/model-systems
  - status/deep-review
  - topic/multi-token-prediction
  - method/looped-multi-token-drafting
document_type: paper
domain: loop_transformers
collection: Loop Transformers
review_status: deep-review
canonical: true
---

# Looped Models are Fast Multi-Token Predictors：浅循环如何并行草稿多个未来 token

> 来源：arXiv:2611.33896v1（2026-11-25）；精读修订：`rev-floodgates-initial-20261215` / `1.0.0`；canonical owner：`02_model_systems/loop_transformers/papers/floodgates.md`。领域入口见 [Loop Transformers README](../README.md)。

> [!info] 文档关系
> - 文档类型：Paper
> - 领域入口：[Loop Transformers README](../README.md)
> - 上位索引：[Paper index](../evidence/paper-index.md)
> - 相关主题：[循环 Transformer 与投机推理的关联](../topics/looped-models-and-speculative-decoding.md)
> - 证据资产：`../assets/papers/floodgates/`
> - 图表清单：[Figure inventory](../evidence/figure-inventory.md)

## 修订信息

- 当前文档版本：`1.1.0`
- 当前修订 ID：`rev-floodgates-elastic-clarification-20261215`
- 当前修订时间：`2026-12-15T21:30:00+08:00`

| 修订 ID | 文档版本 | 时间 | 修订者 | 类型 | 替代修订 | 变更摘要 | 原因 | 影响位置 | 依据 | 对结论影响 |
|---|---|---|---|---|---|---|---|---|---|---|
| `rev-floodgates-initial-20261215` | 1.0.0 | 2026-12-15T20:45:00+08:00 | DeepSeek Harness | initial | none | 新建 Floodgates 单篇精读、图表证据、术语与公式解释、代码/检查点核对 | 用户要求解读 loop transformers 首篇论文 | 全文与 25 张原论文图表 | arXiv v1 PDF/source、官方代码与 HF 元数据 | none |
| `rev-floodgates-elastic-clarification-20261215` | 1.1.0 | 2026-12-15T21:30:00+08:00 | DeepSeek Harness | clarification | `rev-floodgates-initial-20261215 / 1.0.0 / 5cc864fb0d3e6ab717324dab91be26b07a6445d6de445bf564c4bf672edb3682` | 展开 §4.4：区分初始 adapter pass、窗口扩展赋值与 E 次不带 φ 的 elastic pass；补充 K0、E/W 摊销与全量窗口语义 | 用户指出 k/W 与 adapter/elastic pass 的边界容易误解 | §4.4、§4.6、§0.1.2 符号表 | Eq. (4)-(6)、Algorithm 2、官方代码 hybrid/loopahead 路径 | none：不改变结论，只澄清方法语义 |

## 0. 资料、来源与配图索引

本文核对的是 arXiv `2611.33896v1`（2026-11-25）的 28 页 PDF，同时下载了同版本 LaTeX 源码归档来核对图表与算法文本。用户提供的 PDF 带有高亮和中文批注；为避免批注进入图表裁剪，本文用同版本 arXiv v1 的干净 PDF 渲染页面，正文、公式和图表内容一致。该 PDF 首页标题为 *Looped Models are Fast Multi-Token Predictors*，作者 Ayhan Suleymanzade、Sean McLeish、Sehoon Kim、Jinwoo Kim、Antoine Bosselut，机构为 EPFL、University of Maryland、KAIST。

- 论文：<https://arxiv.org/abs/2611.33896>，版本 `2611.33896v1`。
- 官方代码：<https://github.com/MisakiTaro0414/floodgates>，核对 commit `351b77a66f18b7e0bd1eee1c651e49345e34fe04`（2026-11-26）。仓库里既有论文主方法的 `Floodgates` 配置，也有后续扩展的 noise/flow/feedback/commit 等选项；论文主结果对应 `scripts/train_ouro.sh` 与 `scripts/train_raven.sh` 的默认配方。
- 检查点：<https://huggingface.co/MisakiTaro0414/floodgates>，包含七个模型的 `drafter.pt` 与 `args.json`。已核对 Ouro-1.4B 与 Recurrent-Llama-3.2 的 `args.json`：`k=12`、`rank=64`、`anchors=64`、`steps=32000`、`rounds_max=1`；Ouro-1.4B 为 `no_state=true`、`no_noise=true`、`shift=false`，Recurrent-Llama-3.2 为 `shift=true`。两个 `drafter.pt` 的文件大小分别为 278,007,057 与 154,191,253 字节。HF 仓库在当前访问时显示 likes=1、downloads=0，说明公开采用信号仍然很弱。
- 公开评审：未检索到 OpenReview forum 或公开评审；论文是 arXiv 预印本，没有可交叉核对的 reviewer 意见、rebuttal 或 decision。
- 原始图表：Figure 1–10 与 Table 1–15 共 25 个编号对象，全部从 arXiv v1 PDF 紧裁剪，保留完整 caption；逐项页码、bbox、QA 与使用位置见 [Figure inventory](../evidence/figure-inventory.md)。本文的 25 张图与清单一一对应。
- 阅读提示：论文中的 “one loop” 不是 “一层”，而是把共享层块完整执行一次；对 Ouro 是整栈 24 或 48 层的一次循环，对 Recurrent Llama/TinyLlama/Huginn 是 prelude、一次 core、coda 的一次转发。后文 4.6 节集中解释这类容易混淆的语义。

## 0.1 术语与符号解释

### 0.1.1 术语表

| 术语 | 本文含义 | 别名/易混项 | 证据来源 |
|---|---|---|---|
| looped language model / looped Transformer | 用同一组共享层块 $f_\theta$ 反复更新每个 token 隐状态的 Transformer | 循环 Transformer、recurrent-depth model；不等于复制 $R$ 组独立权重 | §2，Figure 1 |
| loop | 共享层块执行一次 | 一次循环；不是单层 | §2，Figure 2 |
| depth $R$ | 产生一个 token 需要执行的 loop 次数 | 模型深度；不是独立层数 | §2，Table 5 |
| deep prefix cache | 验证阶段已经算好的、前面 token 在最后一个 loop 的 key/value 缓存 $c_R^{<t}$ | 末循环缓存；不是首循环缓存 $c_1^{<t}$ | §2–§3，Figure 2 |
| all-depth training | 在预训练时对每个 loop 都加 next-token loss，而非只在最后 loop 加 | 早期深度监督；不是本文的 adapter 训练 | §2，Eq. (2) |
| slot | 草稿块里的一个位置：一个已接受 token 加 $k$ 个 mask token | 槽位；不是额外 token | §3，Eq. (4) |
| mask token | 可学习的向量 $m$，用来占据未来草稿位置 | 不是词表里的真实 token | §3，Eq. (4)；Appendix A.2 |
| low-rank adapter / LoRA | 只在草稿槽位上激活的低秩增量 $\phi$，基础模型权重和输出头冻结 | 不是重新训练目标模型 | §3，Eq. (5)；Appendix A.2 |
| elastic drafting | 在初始单循环草稿之后，再用预训练 loop 对窗口做 $E$ 次细化 | 弹性草稿；不是重新训练 | §3，Eq. (6) |
| self-speculative decoding | 用同一模型的不同计算量（浅循环）做草稿、用完整深度做验证 | 自投机解码；不是独立小模型草稿 | §1、§3 |
| lossless | 验证合同保持目标模型的输出分布/贪心输出不变 | 算法意义无损；不等于 bf16 下逐位一致 | §1、§3、Appendix B.3 |
| accepted tokens per step $\tau$ | 每次验证平均接受的草稿 token 数 | 接受长度；不是生成总长度 | Table 1 |
| draft length $k$ | 一次草稿的 mask 数量 | 草稿块长度；对 prelude-core-coda 模型实际草稿数为 $k+1$ | §3，Table 7 |
| elastic budget $E$ | 初始单循环草稿之后的额外细化 pass 数 | 不是总 pass 数；$E=0$ 仍有一次初始草稿 | §3，Figure 5 |
| adaptive verification budget $M^{\star}$ | 在一个 batch 内选择要验证的前 $M$ 个槽位，以最大化期望吞吐 | 不是固定草稿长度 $k$ | §3，Eq. (7) |
| KV cache | 每个 loop、每层的 key/value 缓存；循环模型默认要为每个 loop 存一份 | 循环模型的 per-loop cache；与本文只读取末循环缓存的 drafter 不同 | §3，Appendix B.8 |
| prelude/core/coda | 模型的前置层、被循环的中间 core、后置层 | 只用于 Recurrent Llama/TinyLlama/Huginn；Ouro 是整栈循环 | Table 5 |
| batch-invariant kernels | 让每个 token 的结果不依赖同批其他 token 的数值归约顺序 | DET=1；不是指 batch 维并行本身 | Appendix B.3；代码 `floodgates/engines/det_kernels.py` |

### 0.1.2 符号表

| 符号 | 含义 | 性质 | 作用域/索引 | 单位/取值 | 来源 | 易混点 |
|---|---|---|---|---|---|---|
| $V$ | 词表 | 作者定义 | 全局 | 集合 | §2 | 不是隐状态维度 |
| $x_t$ | 第 $t$ 个 token | 作者定义 | 序列位置 | $V$ 中元素 | §2 | $x_{<t}$ 是前缀 |
| $z_t^r$ | 第 $t$ 个 token 在第 $r$ 个 loop 的隐状态 | 作者定义 | token、loop | $\mathbb{R}^d$ | Eq. (1) | $r=0$ 是 embedding 之后的状态 |
| $f_\theta$ | 共享层块 | 作者定义 | 所有 loop | 函数 | Eq. (1) | 不是单个 decoder 层 |
| $f_{\theta,\phi}$ | 带 adapter $\phi$ 的共享层块前向 | 本文记号 | 初始草稿 | 函数 | Eq. (4) 的展开 | 不是论文原文的独立符号；用于与 elastic pass 的 $f_\theta$ 区分 |
| $c_r^{<t}$ | 前 $t$ 个 token 在第 $r$ 个 loop 的 key/value 上下文 | 作者定义 | loop、前缀位置 | 每层 K/V 张量 | Eq. (1) | $c_R^{<t}$ 是 deep prefix cache |
| $R$ | 每个 token 的 loop 次数 | 作者定义 | 模型/推理 | 正整数；Ouro 4，其他默认 32 | §2，Table 5 | 不是独立层数 |
| $g$ | 输出头 | 作者定义 | 每个 slot/token | $\mathbb{R}^d\to\Delta^{|V|-1}$ | §2 | 验证时保持冻结 |
| $\lambda_r$ | 第 $r$ 个 loop 的损失权重 | 作者定义 | 训练 | 非负标量 | Eq. (2) | 论文未给出具体值 |
| $\operatorname{CE}$ | 交叉熵 | 作者定义 | 训练/验证 | 标量 | §2 | $-\log p(v)$ |
| $k$ | 草稿 mask 数/草稿长度 | 作者定义 | 草稿 | 正整数；12 或 8 | §3，Table 7 | prelude-core-coda 模型会多出 1 个草稿 |
| $m$ | 可学习 mask 向量 | 作者定义 | 草稿槽位 | $\mathbb{R}^d$ | Eq. (4) | 不是词表中的 token |
| $\phi$ | LoRA adapter 参数 | 作者定义 | 草稿 | 低秩矩阵 | Eq. (5) | 验证时不使用 |
| $\theta$ | 基础模型参数 | 作者定义 | 验证/基础模型 | 冻结 | Eq. (5) | 包括共享层块 |
| $w_j$ | 第 $j$ 个草稿位置的损失权重 | 作者定义 | 训练 | 归一化后和为 1；$w_j\propto e^{-(j-1)/4}$ | Eq. (5) | 不是接受概率 |
| $E$ | elastic pass 数 | 作者定义 | 推理 | $E=0$ 表示不做额外细化 | Eq. (6) | 不是总草稿 pass 数 |
| $e$ | elastic pass 索引 | 作者/本文 | $1,\dots,E$ | 正整数 | Eq. (6) 展开 | 上标 $(e)$ 表示第 $e$ 次 pass |
| $K_0$ | 初始草稿数；Ouro 为 $k$，prelude-core-coda 为 $k+1$ | 本文记号 | 初始草稿/窗口扩展 | 正整数 | §3，Table 7 | 不是窗口 $W$；用于写扩展条件 $K_0<j\le W$ |
| $\mathbf{E}_{d_j}$ | token $d_j$ 的 embedding | 作者定义 | 草稿槽位输入 | $\mathbb{R}^d$ | Eq. (6) | 与 elastic pass 数 $E$ 不同；论文用粗体 $\mathbf{E}$ 表示 embedding |
| $W$ | elastic 窗口长度 | 作者定义 | 推理 | $W\ge k$ | Eq. (6) | 不是验证预算 |
| $\alpha_{b,j}$ | 第 $b$ 个序列第 $j$ 个槽位的草稿置信度 | 作者定义 | batch、槽位 | $[0,1]$ | §3 | 是 $q_j(d_j)$ |
| $\pi_{b,j}$ | 前 $j$ 个槽位都被接受的概率估计 | 作者定义 | batch、槽位 | $[0,1]$ | Eq. (7) | $\pi_{b,j}=\prod_{i=1}^j\alpha_{b,i}$ |
| $M$ | 一个 batch 内要验证的槽位数 | 作者定义 | 验证预算 | $B,2B,\dots,kB$ | Eq. (7) | 不是序列数 |
| $M^{\star}$ | 最大化期望吞吐的预算 | 作者定义 | 每步选择 | 同上 | Eq. (7) | 不是固定值 |
| $B$ | batch size/序列数 | 作者定义 | serving | 正整数 | §3，Eq. (7) | 不要与 $k$ 混淆 |
| $T(M)$ | 验证 $M$ 个槽位的实测时间 | 作者定义 | 初始化时 profile | 时间 | Eq. (7) | 不是理论 FLOPs |
| $S_M$ | 选中的 $M$ 个槽位集合 | 作者定义 | 每步 | 集合 | Eq. (7) | 按 $\pi_{b,j}$ 排序 |

## 0.2 算法总览

论文的算法总览由原论文 Figure 2 与 Algorithm 1/2 共同组成：Figure 2 给出推理时的 Drafting 与 Verification 两个阶段，Algorithm 1 给出离线 adapter 训练，Algorithm 2 给出一个解码步。训练阶段固定基础模型 $\theta$ 和输出头 $g$，只训练 LoRA adapter $\phi$ 与 mask 向量 $m$；训练数据是目标模型自己生成的 greedy continuation。推理阶段先用一次共享层块转发让 $k$ 个 mask 槽位并行给出草稿，再用完整 $R$ 个 loop 一次验证这些草稿，接受从第一个位置开始的最长连续前缀，并把接受 token 的末循环 key/value 写入 deep prefix cache。

![Figure 2：Floodgates 的单循环并行草稿与一次验证](../assets/papers/floodgates/fig2-floodgates-overview-caption.png)

Figure 2 把推理过程分成左侧的 Drafting 和右侧的 Verification：浅循环读取深前缀缓存并并行产出草稿，验证器一次前向接受连续前缀。左图中紫色块是已经验证过的前缀在末循环的缓存，浅紫色虚线块是当前草稿槽位；右图中验证器把草稿一次读入，并在第一个不一致处替换为自己的预测。这个过程没有改变目标模型的权重，也没有把草稿 token 写进验证缓存；只有验证后被接受的 token 才会进入下一步的 prefix cache。

Algorithm 1 的训练循环是：采样一条目标模型生成的序列和一个 token 位置 $t$，用完整 $R$ 个 loop 对前缀 $x_{<t}$ 做一次前向得到 deep prefix cache $c_R^{<t}$；把 $z_t^0$ 和 $k$ 个 mask 向量组成槽位，用一次共享层块转发得到 $k$ 个草稿分布；对 $j=1,\dots,k$ 计算未来位置 $x_{t+j}$ 的交叉熵，只对 $\phi$ 和 $m$ 反传。Algorithm 2 的解码循环是：用一次共享层块得到 $k$ 个草稿，按需做 $E$ 次 elastic pass，用完整模型验证最多 $W+1$ 个位置，接受连续前缀，返回接受 token 和第一个被拒绝位置上的修正 token。

Figure 2 也标出了两种计算路径：Looped model 每个 token 需要 $R$ 次 loop；Floodgates 在 $E=0$ 时草稿路径只需要 1 次 loop，总路径是 $1+R$ 次 loop；如果启用 $E$ 次 elastic pass，草稿阶段变成 $1+E$ 次，总路径是 $1+E+R$ 次。这里的“1 + R”是时间轴上的示意：草稿阶段与验证阶段串行发生，草稿阶段本身可以包含一次初始转发和 $E$ 次 elastic 细化。Figure 2 没有画出训练循环，因此本文用 Algorithm 1 的文字摘要补足训练/推理边界；原图与原文算法一起已经足够构成读者可用的算法总览，没有另外生成解释图。

## 1. 论文基本信息

- 完整作者列表：Ayhan Suleymanzade、Sean McLeish、Sehoon Kim、Jinwoo Kim、Antoine Bosselut。
- 第一作者：Ayhan Suleymanzade，EPFL。依据：PDF 首页作者顺序第一位、机构上标 1 对应 EPFL；没有共同一作标记。
- 通讯作者：Ayhan Suleymanzade，EPFL。依据：PDF 首页脚注 `Correspondence to: ayhan.suleymanzade@epfl.ch`。
- 其余作者机构：Sean McLeish 同时标记 EPFL 与 University of Maryland；Sehoon Kim、Jinwoo Kim 标记 KAIST；Antoine Bosselut 标记 EPFL。去重后的机构列表为 EPFL、University of Maryland、KAIST。
- 作者与机构核验说明：PDF 首页作者、上标机构编号和通讯作者脚注；无共同一作标记。未根据邮箱域名、作者顺序或外部履历推断身份。
- 研究领域：循环 Transformer、语言模型推理加速、多 token 预测、自投机解码。
- 研究问题：一个只执行一次共享层块的浅循环，能否在读取深前缀缓存的条件下，一次并行预测多个未来 token，并把这种草稿能力转化为无损推理加速？
- 研究目标：在七个循环模型、五个数学/代码/推理 benchmark、不同 batch size 与 greedy/sampling 两种解码方式下，比较 Floodgates 与现有 lossless 解码方法；同时用受控实验分离 all-depth supervision、全参数共享、deep prefix cache 与 elastic drafting 的贡献。
- 关键约束：基础模型权重和输出头冻结；只训练低秩 adapter 和 mask 向量；草稿必须经过目标模型验证；训练数据来自目标模型自己的 greedy 生成；所有推理实验在单张 A100-80GB、bfloat16 下完成。

论文是 arXiv 预印本，没有公开的 OpenReview 评审或会议接收信息；官方代码与七个 drafter 检查点已经公开。代码仓库的 README 在 GSM8K、batch size 1、greedy 下给出的七个加速数字与 Table 1 的对应单元格一致：Ouro 1.4B 5.04×、Ouro 2.6B 5.56×、Ouro 1.4B Thinking 3.70×、Ouro 2.6B Thinking 3.90×、Recurrent Llama 3.2 5.04×、Recurrent TinyLlama 6.73×、Huginn 3.5B 4.48×。这说明表格与公开代码/检查点的命名和配置至少在一等程度上是对齐的。

## 2. 研究动机与问题—方案闭环

### 2.1 出发点与背景痛点

下面用一个论文评测设置里的端到端片段说明问题；场景组合由本文为便于理解而重构，模型、任务、batch size、硬件和比较数字均来自论文。设一个服务系统在单张 A100-80GB 上运行 Ouro 1.4B，batch size 为 1，任务为 GSM8K，采用 greedy 解码。Ouro 的共享栈有 24 层，每个 token 默认执行 $R=4$ 次循环，也就是 96 次层评估。普通自回归解码一次只产生一个 token，因此每生成一个 token 都要把 24 层栈完整跑 4 遍。这个串行依赖就是论文要处理的瓶颈：下一个 token 必须等前面 token 的循环全部完成。

已有的循环模型自投机方法看到了一个可利用的性质：同一组共享层块在不同 loop 深度上都能读出 next-token 预测，所以可以用浅循环做草稿、用深循环做验证。但在论文描述的设定里，浅循环的读出头只被训练成预测“紧接着的下一个 token”，它没有学过“一次读出多个未来位置”。于是这类方法要么每个 loop 只草拟一个 token（LoopSpec、WaveFront），要么在模型本身有很多 loop 时靠很多次浅循环来凑出一个长草稿（DAS/DAS-Wave）。在 4-loop 的 Ouro 上，后者的代价更明显：Table 1 中 DAS-Wave 在 Ouro 1.4B 的 GSM8K 上只有 0.44×，比 plain decoding 还慢。与此同时，如果为了并行而把不同 loop 深度的 token 放进同一个 batch，服务系统还要为这些深度分别维护前缀缓存；论文在 §3 的 Concurrent serving 中把这一点作为高并发内存带宽压力的来源。

论文要改变的行为是：让一个浅循环在一次共享层块转发中，从 $k$ 个 mask 槽位并行读出 $k$ 个未来 token 的草稿；让这个浅循环读取验证阶段已经算好的 deep prefix cache，而不是自己再跑 $R$ 次循环；最后仍然用完整目标模型一次验证这些草稿。这样，草稿的成本接近“一个 loop”，但草稿的内容可以来自完整的共享参数和完整的深前缀表示。

### 2.2 现有方案为何不够

| 现有方案/做法 | 可观察的失败 | 具体场景或例子 | 例子来源 | 根因/被忽略变量 | 为什么简单修补仍不够 | 证据 |
|---|---|---|---|---|---|---|
| 未训练的浅循环自投机（LoopSpec、WaveFront） | 每个 loop 只能草拟一个未来 token，接受长度有限 | 在 Ouro 1.4B、GSM8K、greedy 下，LoopSpec 为 2.77×、WaveFront 为 2.34×，而一次浅循环读出多个草稿的 Floodgates 为 5.04× | paper-provided | 浅循环的输出头只学过 next-token，没有学过未来多个位置 | 多跑几个 loop 会增加草稿成本；把草稿做长也不能让一个 loop 同时给出多个位置 | Table 1，§1 |
| 独立小 drafter（EAGLE、DFlash）或非循环模型的早期层（LayerSkip） | 草稿器只使用目标模型的一部分参数，容量不足，接受长度上不去 | 在 Ouro 1.4B 上，278M 参数的 5 层 DFlash drafter 达到 4.32×/4.05×，而 61M adapter 的 Floodgates 达到 5.48×/5.54×（GSM8K/MATH-500） | paper-provided | 草稿器没有用目标模型的全部共享参数，需要从数据中学表示 | 把 drafter 做大能补容量，但训练参数和每步计算量都会上升；把更多目标层拿来做 drafter 又会增加草稿成本 | Table 3，Figure 3，§4.2 |
| 依赖多 loop 的深草稿（DAS/DAS-Wave） | 在 4-loop 模型上草稿成本过高，甚至慢于 plain decoding | Ouro 1.4B、GSM8K 上 DAS-Wave 为 0.44×；Table 1 中 DAS 也不是最快 | paper-provided | 浅循环没有被训练成多 token 草稿器，只能用更多浅循环/窗口细化来换接受长度 | 把 $E$ 或窗口 $W$ 继续加大只会增加草稿成本；对本身只有 4 个 loop 的模型没有足够的深循环可借 | Table 1，§4.3 |
| 深度流水线（depth pipelining） | 高并发时要为不同 loop 深度维护多份前缀缓存，内存带宽成为瓶颈 | 一个请求里同时有处于不同 loop 深度的 token，服务系统要存储并读取 $r\in B$ 的 $c_r^{<t}$ | paper-provided | 为了在 token 的循环尚未结束时启动下一个 token，把不同深度的 token 混在同一批 | 把流水线关掉会损失并行度；把缓存换成单缓存又要求模型能承受这种近似（Appendix B.8 的 KV-sharing 只有在部分模型上保持准确率） | §1，§3，Appendix B.8 |

这些失败有一个共同的根因：浅循环的“预测头”与“上下文深度”没有被拆开。标准循环模型在预训练时让每个 loop 都预测下一个 token，因此浅层隐状态可能已经带有未来 token 的信息，但输出头没有学过一次读出多个位置；同时，浅循环默认只读取同深度的前缀缓存 $c_1^{<t}$，没有读取最后 loop 的 $c_R^{<t}$。所以，单纯增加 loop 次数、把 drafter 做大、或把流水线开得更深，都只能在原有约束里换一个折中，不能同时解决“多 token”“全参数”“深上下文”这三个要求。论文的方案把这三个要求拆成三个可训练/可复用的部分：mask 槽位负责多位置读出，LoRA adapter 负责把读出头适配到未来位置，deep prefix cache 负责把全深上下文交给浅循环。

### 2.3 论文要改变什么

目标问题可以写成：在不改变验证器（基础模型 $\theta$ 和输出头 $g$）的前提下，用一个只执行一次共享层块的草稿器，一次给出多个未来 token 的草稿，并且让这些草稿的接受率尽量高、草稿成本尽量低。成功标准有三层：算法上保持 speculative decoding 的验证合同；系统上在 batch size 1 和 high-throughput serving 两种场景都降低每 token 的墙钟时间；工程上只训练少量 adapter，不需要重新训练基础模型。

论文把解决方案分成四步：

1. 在已接受 token 后面放 $k$ 个可学习 mask 槽位，让共享层块一次并行处理这些槽位，输出头在槽位上给出 $k$ 个未来位置的分布。这一步改变的是“一个 loop 一次能读出多少位置”。
2. 让槽位读取验证阶段得到的 deep prefix cache $c_R^{<t}$，而不是同深度的 $c_1^{<t}$。这一步改变的是“浅循环能看到多深的上下文”。
3. 只训练 LoRA adapter $\phi$ 和 mask 向量 $m$，基础模型与输出头冻结。这一步改变的是“草稿器如何在不改变验证器的条件下学会多 token 读出”。
4. 在深 verifier 上再加 $E$ 次预训练 loop 的 elastic pass；在 batch serving 中用验证预算 $M^{\star}$ 选择要验证的槽位。这两步改变的是“草稿成本和接受率、吞吐之间的折中”。

因果链可以概括为：全深度预训练让浅层隐状态带有未来 token 的信息；mask 槽位 + adapter 把这些信息读成多个草稿；deep prefix cache 让浅循环使用目标模型的完整深上下文；验证器保持不变，因此接受规则仍然是无损的；接受长度提高、草稿成本低，墙钟加速随之提高；高并发下不需要把不同 loop 深度的 token 放进同一批，配合自适应验证预算和单缓存共享，吞吐继续扩展。论文的测量对应关系是：Table 1/2 测整体加速和接受长度；Table 3、Figure 3、Figure 8 测全参数共享与 early-depth supervision；Figure 4、Table 4 测 deep prefix cache；Figure 5/6、Table 8、Figure 9 测 elastic drafting；Figure 7、Table 13、Table 14、Figure 10 测 serving；Table 15 测设计消融。

这个闭环的边界也很清楚：论文没有在循环基础模型上做“去掉 all-depth training 后重新预训练”的对照，因此 all-depth supervision 的因果证据主要来自非循环模型（LayerSkip）的代理实验和受控 cache 比较；论文的“lossless”是验证合同意义上的无损，不是 bf16 单请求下的逐位一致；论文的吞吐数字来自作者自己的 PyTorch/Triton 引擎，LoopSpec/WaveFront 用官方实现，DAS/DAS-Wave 由作者重实现，比较的公平性需要按 Appendix A.4 的设置来读。

## 3. 背景与关键公式

### 3.1 循环模型：深度是循环次数，不是独立层数

论文把循环语言模型写成：

$$
z_t^r = f_\theta\!\left(z_t^{r-1};\,c_r^{<t}\right),\qquad r=1,\dots,R,
$$

其中 $z_t^0$ 来自 token embedding，$c_r^{<t}$ 是前 $t$ 个 token 在第 $r$ 个 loop 的 key/value 上下文，$f_\theta$ 是共享层块，$R$ 是产生一个 token 所需的 loop 次数。这个公式回答的是“同一个 token 的隐状态如何被同一组参数反复更新”。输入是上一轮隐状态和该轮的前缀缓存，输出是下一轮隐状态；$R$ 越大，计算深度越深，但独立参数量不随 $R$ 增长。这里最容易被误读的是“一层”和“一个 loop”：$f_\theta$ 本身可以包含很多层（Ouro 1.4B 是 24 层），一次 loop 是把这 24 层完整执行一次。

循环模型的预训练损失通常同时覆盖多个 loop：

$$
\mathcal{L}_{\text{loop}}(\theta)=\mathbb{E}_x\!\left[\sum_t\sum_{r=1}^{R}\lambda_r\,\operatorname{CE}\!\left(g(z_t^r),x_{t+1}\right)\right].
$$

这个公式回答的是“预训练时哪些 loop 参与 next-token 监督”。输入是序列 $x$、隐状态 $z_t^r$ 和目标 $x_{t+1}$；输出是加权交叉熵。$\lambda_r$ 控制第 $r$ 个 loop 的权重；论文指出这类训练会让每个 loop 都学会预测紧接着的下一个 token，但没有任何一个 loop 被训练成一次输出多个未来 token。这一区分是全文的起点：Figure 8 的线性探测会支持“浅层隐状态含有未来信息”，但“含有信息”和“已经学会读出多个位置”是两件事。

### 3.2 投机解码：草稿块和验证块

投机解码用草稿模型 $q$ 提出 $k$ 个 token，再由目标模型 $p$ 一次验证。贪心解码下，验证器计算：

$$
y_j=\operatorname{arg\,max} p_j,\qquad p_j:=p\!\left(\cdot\mid x_{\le t},d_{<j}\right),\qquad j=1,\dots,k+1,
$$

并从第一个不一致 $d_j\ne y_j$ 处停止接受，由目标模型用自己的 $y_j$ 替代。这个公式回答的是“目标模型怎样一次检查整个草稿块”。输入是前缀和草稿 $d_{<j}$，输出是每一步的目标预测 $y_j$；接受长度是从第一个位置开始的连续匹配长度。采样解码下，草稿 $d_j$ 从 $q_j$ 采样，以 $\min\{1,p_j(d_j)/q_j(d_j)\}$ 接受，第一次拒绝时从 $\max\{0,p_j-q_j\}$ 的归一化分布采样替代 token，从而保持目标分布不变。

这个背景解释了为什么草案器的两个指标会相互拉扯：草稿越长，潜在接受的 token 越多，但连续前缀全部通过的概率越低；草稿越便宜，单步节省越大，但草稿器能用的参数和上下文越少。Floodgates 试图同时改善这两端：用一次共享层块得到 $k$ 个槽位（草稿便宜），用全参数和 deep prefix cache 提高每个位置的接受率（草稿更准）。

## 4. Floodgates 方法

### 4.1 单循环、mask 槽位与 deep prefix cache

设 $x_t$ 是最近一个已接受 token，$m\in\mathbb{R}^d$ 是可学习 mask 向量。把 $k$ 个 $m$ 接在 $x_t$ 后面，形成 $k+1$ 个槽位，用共享层块一次并行处理：

$$
(\hat z_t,\hat z_{t+1},\dots,\hat z_{t+k})=f_\theta\!\left((z_t^0,m,\dots,m);\,c_R^{<t}\right),\qquad q_j=g(\hat z_{t+j}),\quad j=1,\dots,k.
$$

这个公式回答的是“一个 loop 怎样同时给出多个未来位置的分布”。输入是已接受 token 的初始状态、$k$ 个 mask 向量和 deep prefix cache；输出是 $k$ 个槽位隐状态及各自的 $q_j$。槽位之间可以互相关注（槽位内双向注意力），但它们只读取前缀的 $c_R^{<t}$，不读取同深度的 $c_1^{<t}$。每个槽位本身只过一遍共享层块，但共享层块的全部参数都参与计算；前缀 token 的“全深度”信息已经以 $c_R^{<t}$ 的形式存在，所以草稿器不用对槽位再跑 $R$ 次循环。这就是“一遍”的准确语义：一遍是指槽位自己的计算，不是指模型没有深上下文。

这里有两个实现细节。第一，Ouro 模型把整个层栈循环 $R$ 次，$k$ 个 mask 槽位各自预测自己的位置，所以 $k$ 个 mask 得到 $k$ 个草稿。第二，Recurrent Llama、Recurrent TinyLlama、Huginn 是 prelude/core/coda 结构，槽位输入对齐到“下一个 token”，最后一个已接受 token 的槽位也会产出一个草稿，所以 $k$ 个 mask 实际得到 $k+1$ 个草稿。论文 Table 7 的 “Drafts per pass” 因此对前四个 Ouro 模型是 12，对后三个模型是 13。

### 4.2 训练目标：只训练 adapter 和 mask

草稿器用目标模型自己的 greedy continuation 训练。对一个采样位置 $t$，把槽位放在 $x_t$ 之后，对 $j=1,\dots,k$ 计算：

$$
\mathcal{L}(\phi,m)=\mathbb{E}_{x,t}\!\left[\sum_{j=1}^{k}w_j\,\operatorname{CE}\!\left(g(\hat z_{t+j}),x_{t+j}\right)\right],
$$

其中 $x\sim\mathcal{D}$ 是目标模型自己生成的序列，$t$ 是从 continuation 中采样的位置，$w_j\propto e^{-(j-1)/4}$ 归一化后和为 1。这个公式回答的是“adapter 应该优先学会哪些草稿位置”。输入是槽位输出 $g(\hat z_{t+j})$ 和真实未来 token $x_{t+j}$；输出是加权交叉熵。权重随位置指数衰减，是因为验证只能接受从第一个位置开始的连续前缀：第 $j$ 个草稿只有在前面 $j-1$ 个都被接受时才有价值。论文把 $w_j$ 设计成指数衰减，训练时只对 $\phi$ 和 $m$ 反传，$\theta$ 与 $g$ 冻结。这个选择对应一个明确的工程目标：让草稿器优先把靠前的位置做准，而不是平均用力去追求一个可能永远轮不到的长尾位置。

训练数据来自目标模型自己的 greedy 生成，而不是外部通用语料。论文给出的理由是验证器检查的是目标模型对这些草稿的预测；用目标模型自己的输出分布训练，草稿器学到的偏差和验证器一致。代码中的 `datagen/` 也确实用目标模型生成 continuation，`train.py` 读取这些序列的 `output_ids` 作为训练目标。Appendix A.2 给出五类数据：7,473 个 GSM8K 训练题、7,500 个 MATH 训练题、3,000 个 CodeSearchNet 函数签名/文档、4,000 个 FineWeb-Edu 的 256-token 前缀；推理模型用 7,473 个 GSM8K 和 2,032 个 MATH 的 chat 格式数据。代码仓库的 `datagen/README.md` 写的是 3,474 个代码提示（MBPP 与 CodeSearchNet），与论文的 3,000 个 CodeSearchNet 有差异，可能把 MBPP 也计入了代码域；这会影响精确复现，但不改变主结论。

### 4.3 组件级设计动机与具体问题映射

| 设计项 | 论文是否明确说明 | 针对的具体失败 | 因果机制 | 代价/替代方案 | 验证证据与判断 |
|---|---|---|---|---|---|
| 一次性并行 mask 槽位 | author-stated（§3） | 浅循环一次只能读出一个 next-token，草稿块无法并行 | 把 $k$ 个未来位置编码成 $k$ 个槽位，让共享层块一次前向同时输出 $k$ 个分布 | 需要训练 mask 向量和 adapter；槽位间注意力可能引入额外计算 | Table 1/2/3、Figure 2、Algorithm 1；直接支持 |
| LoRA 只作用于槽位，基础模型冻结 | author-stated（§3） | 训练整个模型会改变验证器，破坏 lossless；训练独立 drafter 又丢全参数 | 只给草稿路径加低秩增量，验证路径继续用原始 $\theta$ 和 $g$ | 需要为每个目标模型训练 adapter；adapter 参数量随模型增大 | Table 7（31M–121M 参数）、代码 `floodgates/drafters/drafter.py`；直接支持 |
| 读取 deep prefix cache $c_R^{<t}$ | author-stated（§1、§3） | 浅循环默认只读同深度缓存 $c_1^{<t}$，缺少全深上下文 | 验证阶段已经把前缀在末循环的 K/V 算好，草稿槽位直接 attend 它 | 依赖循环模型保存末循环缓存；如果模型不能/不愿存 per-loop cache，需要与单缓存共享结合（Appendix B.8） | Figure 4、Table 4；直接支持，但 Ouro 在未训练时出现反向趋势，说明 adapter 训练与缓存读取是耦合的 |
| all-depth training 作为基础模型性质 | author-stated（§1、§2） | 只在最后 loop 监督，浅层状态不一定带有未来 token 信息 | 每个 loop 都做 next-token 监督，压迫浅层隐状态提前编码未来 token | 需要基础模型本来就这样训练；论文没有在循环模型上重训一个“去掉 all-depth”的对照 | Figure 8（非循环 LayerSkip 代理）、Table 3、Figure 3；间接/部分受控 |
| 指数衰减的前缀权重 $w_j$ | author-stated（§3） | 草稿只能接受连续前缀，靠后位置的收益被前面位置支配 | 让 loss 更重视靠前位置，提高连续前缀的通过率 | 可能牺牲长尾位置的准确率；论文没有单独扫不同 decay | Table 15（噪声/rank/k 的消融，但未直接扫 decay）；理由合理，直接证据有限 |
| 自生成 greedy 训练数据 | author-stated（§3、Appendix A.2） | 验证器检查的是目标模型自己的预测，外部数据分布不匹配 | 用目标模型自己的 continuation 训练 adapter，使草稿分布贴近验证器 | 数据生成有成本；采样场景的接受率可能低于 greedy（Table 1 采样结果） | Table 1/2、Appendix B.3、代码 `datagen/`；直接支持 greedy，采样是外推 |
| elastic drafting | author-stated（§3） | 深 verifier 上单循环太浅，长草稿接受率低；再训练一个更长草稿器又增加成本 | 用预训练 loop 对草稿窗口做 $E$ 次细化，不增加训练参数 | $E$ 与 $W$ 增加草稿成本；需要按 verifier 深度选择 $E$ | Figure 5/6、Table 8、Figure 9；直接支持，最佳 $E$ 随深度变化 |
| 自适应验证预算 $M^{\star}$ | author-stated（§3） | 大 batch 下验证所有 $kB$ 个槽位会浪费算力在低置信度的后续位置 | 按 $\pi_{b,j}$ 选 top-$M$ 个槽位，使期望 token/实测时间最大 | 需要初始化时 profile $T(M)$；每步有一次选择开销 | Table 13、Figure 7、Appendix B.7；直接支持，固定块在大 batch 下落后 |
| 避免 depth pipelining | author-stated（§1、§3） | 流水线把不同 loop 深度的 token 放进同一批，需存/读 $B$ 套前缀缓存 | 先草稿一个块再一次验证，同一序列的槽位只读一次 $c_R^{<t}$ | 失去“下一 token 的 loop 与当前 token 的验证重叠”的部分并行；但草稿块本身提供并行度 | §3、Appendix B.8；机制合理，吞吐证据来自 Figure 7/Table 13 |

这些设计不是彼此独立的。最容易被误读的是“LoRA adapter 让验证器无损”和“all-depth training 让浅循环会多 token 预测”：前者说的是验证路径不变，后者说的是基础模型的浅层隐状态带有信息；真正把信息读成多个草稿的是 adapter 训练和 mask 槽位。论文的因果链是“基础模型提供全参数和深上下文 → adapter 训练把浅层信息读成多位置草稿 → 验证器保持目标模型 → 无损加速”，不是“只要循环次数多就会自动多 token 预测”。

### 4.4 弹性细化

当模型默认 loop 数很多（例如 32）时，一个浅循环可能太浅，长草稿的接受率会下降。论文让预训练 loop 本身对窗口 $W\ge k$ 做 $E$ 次额外转发，而不使用 adapter。这里最容易误解的是把“训练用 $k$、草稿用 $W$”理解成 adapter 从 $k$ 外推到 $W$；实际上，$k$ 仍是训练和初始单次草稿的块大小，$W$ 是推理时展开的细化窗口，只有初始那一次 pass 使用 adapter $\phi$，之后的 $E$ 次 pass 只使用基座共享层块 $f_\theta$。

先把三个计算分开写。初始适配器 pass 是 Eq. (4) 的那一次，记作上标 $(0)$；这里用 $f_{\theta,\phi}$ 表示“$\theta$ 冻结、$\phi$ 在草稿槽位上激活”，只是本文为了和后面的 $f_\theta$ 区分而加的记号：

$$
(\hat z_t^{(0)},\hat z_{t+1}^{(0)},\dots,\hat z_{t+k}^{(0)})
=f_{\theta,\phi}\!\left((z_t^0,m,\dots,m);\,c_R^{<t}\right),
\qquad q_j^{(0)}=g(\hat z_{t+j}^{(0)}),
\quad j=1,\dots,k.
$$

这一步的输入是 $k+1$ 个槽位（1 个已接受 token + $k$ 个 mask），输出是 $k$ 个草稿分布。对 Ouro，$k$ 个 mask 得到 $k$ 个草稿；对 prelude-core-coda 模型，槽位对齐到“下一个 token”，最后一个已接受 token 的槽位也产出草稿，所以初始草稿是 $k+1$ 个（论文 Table 7 的 `Drafts per pass` 是 13）。为简洁，下面用 $K_0$ 表示初始草稿数：Ouro 的 $K_0=k$，prelude-core-coda 的 $K_0=k+1$。训练损失覆盖的是这 $K_0$ 个初始草稿位置（Eq. (5) 在 Ouro 上写 $k$ 个位置；prelude-core-coda 的 shift 模型多出 slot 0 的那个草稿）；adapter 没有被训练成在 $W>K_0$ 上直接读出。

接着是窗口扩展。它不是一次新的前向，而是对窗口内尚未训练的 $K_0+1,\dots,W$ 位置做赋值：

$$
d_j^{(0)}\leftarrow d_{K_0}^{(0)},\qquad
\hat z_{t+j}^{(0)}\leftarrow z_{t+j}^0,\qquad
K_0<j\le W.
$$

前 $K_0$ 个位置保留 Eq. (4) 的隐状态和草稿 token；第 $K_0+1,\dots,W$ 个位置用重复的最后一个已训练草稿 token 填满，隐状态用这个重复 token 的 embedding $z_{t+j}^0$ 初始化。这里没有新的 adapter 计算，也没有为目标位置单独跑一次前向；“后 $W-K_0$ 个位置在推理时扩展”指的只是窗口长度和这些初始值在推理时确定，而不是为每个新位置各跑一次模型。

然后才是 $E$ 次 elastic pass。记第 $e$ 次 pass 的输出上标为 $(e)$，输入是上一次的特征和草稿 token：

$$
(\hat z_t^{(e)},\dots,\hat z_{t+W}^{(e)})
=f_\theta\!\left((\hat z_{t+j}^{(e-1)},\mathbf{E}_{d_j^{(e-1)}})_{j=0}^{W};\,c_R^{<t}\right),
\qquad
d_j^{(e)}=\operatorname{arg\,max} g(\hat z_{t+j}^{(e)}),
\quad e=1,\dots,E.
$$

这里 $\mathbf{E}_{d_j}$ 是 token $d_j$ 的 embedding，不是 elastic pass 数 $E$；$d_0^{(e)}=x_t$ 是锚点。每次 pass 都把整个窗口 $j=0,\dots,W$（锚点 + $W$ 个草稿位置）一次性送入共享层块，并行更新所有位置，再统一读出新的 $d_j$。这一步不带 $\phi$；前 $K_0$ 个位置从 adapter 的初值出发，后面 $W-K_0$ 个位置从重复 token 的 embedding 出发，但它们在每次 pass 里都被一起计算。$E$ 次 pass 结束后，验证器用完整目标模型一次验证 $W+1$ 个位置（Eq. (3) 把 $k$ 换成 $W$），接受连续前缀。

因此，对“实现上是否是适配器跑 $k$ 个、$E$ 个 pass 跑全量 $W$ 个”的准确回答是：适配器只在初始那一次 pass 上跑 $k+1$ 个槽位（读出 $K_0$ 个草稿）；$E$ 次 elastic pass 每次跑全量 $W+1$ 个位置（锚点 + $W$ 个草稿），不再使用适配器。不是“adapter 跑 $k$ 个位置、后续每 pass 只算新增的 $W-k$ 个位置”。下面的整理表不是原论文的 Table，只是把各阶段的计算摊开：

| 阶段 | 输入窗口 | 是否用 adapter | 前向次数/loop 数 |
|---|---|---|---|
| 初始适配器草稿 | $k+1$ 个槽位 | 是（$\phi$ 激活） | 1 次共享层块前向 |
| 窗口扩展 | $K_0+1,\dots,W$ | 否（赋值） | 0 次前向 |
| Elastic pass | $W+1$ 个位置 | 否（只用 $f_\theta$） | $E$ 次前向，每次 1 个 loop |
| 验证 | $W+1$ 个位置 | 否 | 1 次目标模型前向，$R$ 个 loop |

成本要按这张表读。表里的“1 个 loop”指一次共享层块前向；对 Ouro 是整栈一次，对 prelude-core-coda 还包含 prelude/coda 的一次转发（代码 `LOOPS_PER_PASS` 默认 1，Huginn 为 2）。论文的 $E/W$ 是把 $E$ 次 elastic pass 的总 loop 计算按 $W$ 个位置摊薄后的“每位置有效 loop 成本”，不是每个位置只跑了 $E/W$ 次 loop；每个位置在每次 pass 里都被计算。初始草稿那 1 次 pass 覆盖 $k+1$ 个槽位，验证那 1 次 pass 覆盖 $W+1$ 个位置并跑 $R$ 个 loop；两者都不包含在 $E/W$ 里。对 4-loop 的 Ouro，一个 loop 是 1/4 个解码步，再做 $E>0$ 的细化通常不划算，所以论文选 $E=0$；对 32-loop 模型，一个 loop 是 1/32 个解码步，$E=24$ 才可能划算。Table 8 显示 32-loop 模型上 $E=24$ 在 12/14 个 greedy 任务和 12/14 个 sampling 任务上更快，例外包括 Huginn 的 GSM8K/MATH-500；Figure 9 显示 $E=0$ 的接受率在第 12 位后快速下降，$E=24$ 把 50% 接受率延伸到 23–32 位，而位置 24 仍有 44–86% 接受率（DAS-Wave 为 20–67%）。$E$ 不是越大越好，它随 verifier 深度 $R$、窗口 $W$ 和任务难度变化；论文在 100 道 held-out 题上选 $E$。

与 train-short/infer-long 的关系也可以说清楚：训练长度 $k$ 与推理窗口 $W$ 确实解耦，但解耦方式不是让 adapter 在 $W$ 上外推，而是让 adapter 只负责前 $K_0$ 个槽位的 warm start，后面由基座 loop 做 refinement。论文把它和 Jacobi/DAS-Wave 区分开：后者从重复 token 或未初始化状态开始细化，Floodgates 从训练好的 k-block 开始，因此需要更少的 pass。官方代码里对应的是 `hybrid:J,k,gamma` 的 `loopahead` 路径：`scripts/bench_greedy.sh` 的注释写明每个 pass 在 `WINDOW`（默认 32）个草稿位置上运行 `LOOPS_PER_PASS` 次 loop，`J` 对应论文的 $E$；`floodgates/engines/raven_engine.py` 的 `_draft_wave` 用训练好的 drafter 块播种窗口、hybrid 关闭窗口增长，每一轮都计算全部 `gamma+1` 个位置，细化阶段的 `_stack` 不传入 drafter 的 LoRA。`scripts/train_ouro.sh` 用 `--rounds-max 1 --no-state --no-noise`，也说明 adapter 只训练初始单次草稿，elastic pass 不参与训练。

### 4.5 并发服务：自适应验证预算

batch size 为 1 时解码受内存带宽约束，验证 $k$ 个草稿和验证 1 个 token 的墙钟时间接近，所以“多验证”几乎免费。batch 变大后验证转向计算受限，验证所有 $kB$ 个槽位会把算力浪费在低置信度的靠后位置。论文对第 $b$ 个序列第 $j$ 个槽位定义草稿置信度 $\alpha_{b,j}=q_j(d_j)$，并用前缀乘积 $\pi_{b,j}=\prod_{i=1}^j\alpha_{b,i}$ 估计前 $j$ 个槽位都被接受的概率。给定总验证预算 $M$，选择 $\pi_{b,j}$ 最大的 $M$ 个槽位集合 $S_M$，使期望吞吐最大：

$$
M^{\star}=\operatorname{arg\,max}_{M\in\{B,2B,\dots,kB\}}\frac{B+\sum_{(b,j)\in S_M}\pi_{b,j}}{T(M)}.
$$

这个公式回答的是“一个 batch 里应该验证多少个槽位”。输入是 $B$、每个槽位的接受概率估计 $\pi_{b,j}$ 和初始化时 profile 出来的验证时间 $T(M)$；输出是最优预算 $M^{\star}$。因为 $\pi_{b,j}$ 随 $j$ 递减，选出来的槽位在每条序列里是一个前缀；剩下的草稿直接丢弃，不需要再跑 loop。代码 `floodgates/engines/engine_batch.py` 用“每验证 bucket 的期望 token / 实测 cycle time”实现这个策略，`bench_serving.sh` 默认设置 `DET=1` 和 1,319 个 GSM8K 题。Table 13 的 “Fixed block” 对照正是“验证每条序列全部 $k$ 个草稿”，它在小 batch 与 $M^{\star}$ 接近，但在最大 batch 上吞吐低 19%（Ouro 1.4B）和 54%（Recurrent Llama 3.2），说明自适应预算的收益主要来自大 batch 下省掉低置信度的验证。

### 4.6 容易混淆的点

- “一次 loop”不是“一层”：一次 loop 是共享层块完整执行一次；Ouro 1.4B 的一次 loop 是 24 层，Recurrent Llama 的一次草稿 pass 是 prelude 4 层 + core 6 层 + coda 4 层。Figure 3 的 “7% relative depth” 就是 14/200，不是 1/200。
- “草稿只有一遍”不等于“看不到深上下文”：槽位自己只运行一次共享层块，但它们 attend 到前缀在末循环的 $c_R^{<t}$；前缀 token 已经在验证阶段完成了 $R$ 次循环。深上下文是缓存里已有的，不是槽位自己算出来的。
- “LoRA 让验证器无损”不是说草稿器和验证器参数相同：草稿路径有额外的低秩增量 $\phi$，验证路径没有；验证器权重 $\theta$ 和输出头 $g$ 冻结，所以接受规则检查的仍然是目标模型。
- “all-depth training 让浅循环会多 token 预测”是把基础模型的性质和 adapter 训练混在一起：基础模型每个 loop 只被监督预测紧接着的下一个 token；多位置读出是 adapter 在 mask 槽位上训练的，deep prefix cache 的读取也是 adapter 训练出来的。
- “$E=0$”不是“没有 pass”：$E=0$ 仍然有一次初始的单循环草稿；$E$ 是初始草稿之后的额外 elastic pass 数。$E>0$ 的每次 pass 并行更新窗口内所有位置，不是逐个 token 串行细化。
- “训练 $k$、推理 $W$”不是 adapter 的 train-short/infer-long：adapter 只负责初始 $k+1$ 槽位的草稿；$W$ 窗口的扩展位置用最后一个已训练草稿重复初始化，随后由不带 $\phi$ 的基座 loop 在每次 elastic pass 中全量计算。
- “batch-invariant kernels”不是“batch 维并行”：它指每个 token 的数值归约顺序不依赖同批其他 token，从而让 plain decoding 和 speculative decoding 的 greedy 输出逐位一致；它不改变算法本身。
- “lossless”要分两层：算法上，验证合同保持目标模型分布；数值上，单请求 bf16 并行验证会因归约顺序产生至多 7 题差异（Table 10），batched serving 用 `DET=1` 才能逐位一致（Appendix B.3）。论文的 Table 1 把 Floodgates 称为 lossless，是在算法合同意义上说的。

## 5. 实验与证据

### 5.1 实验设置与比较口径

论文在七个循环模型上实验：Ouro 1.4B、Ouro 2.6B 及两个 Thinking 变体，整个层栈循环 4 次；Recurrent Llama 3.2、Recurrent TinyLlama、Huginn 3.5B，只循环中间 core 块 32 次。五个 benchmark 是 GSM8K、MATH-500、HumanEval+、MBPP+、BBH；主表用前 100 道 GSM8K/MATH-500、全部 HumanEval+/MBPP+、BBH 的 540 道题。所有推理在单张 A100-80GB、bfloat16 下完成；主表测墙钟加速，不是理论 FLOPs；每个单元格同时报告加速倍数和平均接受 token 数 $\tau$。比较对象包括训练-free 的 LoopSpec、WaveFront、DAS、DAS-Wave、Jacobi、Prompt Lookup，以及有训练的独立 drafter（EAGLE、DFlash）和非循环模型的分层草稿（LayerSkip）。LoopSpec/WaveFront 用官方实现；DAS/DAS-Wave 没有公开代码，由作者按原论文在同一个 PyTorch/Triton 引擎中重实现；plain decoding 在作者引擎里比 SGLang 在 Ouro 1.4B 上快 32%，因此加速是相对一个较强的内部 baseline 测的（Appendix A.3–A.4）。

![Table 5：七个循环模型的层块、loop 数和每 token 层评估数](../assets/papers/floodgates/table5-model-configs-caption.png)

Table 5 说明七个模型的 loop 结构：Ouro 循环整个 24/48 层栈 4 次，Recurrent Llama/TinyLlama/Huginn 只循环中间 core 块 32 次。这个结构差异直接决定“一个草稿 pass 的成本”：Ouro 的一次草稿 pass 是 24 层（25% 的 96 层评估），Recurrent Llama 的一次草稿 pass 是 14 层（7% 的 200 层评估）。后文的“浅循环”不能统一按 1/R 来理解，必须按每个模型的层块结构来读。

![Table 6：五个 benchmark 的题数、few-shot、最大生成长度和停止串](../assets/papers/floodgates/table6-benchmark-protocol-caption.png)

Table 6 给出五个 benchmark 的题数、few-shot、最大生成长度和停止串，主结果的比较分母由这张表限定。这里有两个重要口径：GSM8K/MATH-500 用前 100 道题，不是完整测试集；BBH 是 20 道/task 共 540 道，Recurrent TinyLlama 因 2,048-token 上下文限制不跑 BBH。因此 Table 1 的加速数字不能直接等价于“完整测试集上的平均加速”。

![Table 7：每个 drafter 的训练序列数、mask 数、rank、可训练参数、步数、E 和训练时间](../assets/papers/floodgates/table7-training-details-caption.png)

Table 7 给出每个 drafter 的训练序列数、mask 数、rank、可训练参数、步数、$E$ 和训练时间：31M–121M 参数，4–15 小时单 GPU。Ouro 模型用 $k=12$、rank 64、$E=0$；32-loop 模型用 $k=12$、rank 64、$E=24$，其中两个 Thinking 模型用 $k=8$。这组数字说明 Floodgates 不是“训练-free”方法：它需要为每个目标模型训练一个 31M–121M 参数的 adapter，训练完成后再用于推理。与训练-free 的 LoopSpec/WaveFront/DAS 比较时，必须把这份训练成本算进去；论文在 §4.2 用独立 drafter 对照部分回答了“同样训练一个 drafter 时谁更好”的问题，但没有把训练时间摊到推理 token 上。

### 5.2 主结果：batch=1 的加速与接受长度

![Figure 1：七个模型上 Floodgates 与最强 prior lossless 方法的平均加速](../assets/papers/floodgates/fig1-speedup-overview-caption.png)

Figure 1 先给出最强口径的总览：七个模型上 Floodgates 的平均加速都高于最强 prior method，7.5× 是 Recurrent TinyLlama 在其可运行 benchmark 上的平均，而不是单任务最大。Figure 1 的横轴是相对 plain decoding 的加速，纵轴是七个模型；空心圆是每个模型上最快的 prior lossless 方法，实心圆是 Floodgates。这里要区分“模型内平均”和“单任务最大”：摘要/Figure 1 的 7.5× 来自 Recurrent TinyLlama 在四个可运行 benchmark（BBH 因上下文限制未跑）上的平均，而 Table 1 中同一模型 HumanEval+ 的单任务最大是 8.20×。引用“up to 7.5×”时不能把它当成所有任务的上界；引用“8.20×”时也要说明它是单任务、greedy、batch=1 的数字。

![Table 1：七个模型、五个 benchmark、greedy/sampling 的完整主结果](../assets/papers/floodgates/table1-main-results-caption.png)

Table 1 给出五个 base 模型、五个 benchmark、greedy/sampling 的主结果；Table 2 再补两个 thinking 模型；greedy 下 Floodgates 在每个模型和任务上都是最快 lossless 方法，sampling 下是 24 个设置中的 16 个。Ouro 1.4B 的 greedy 加速为 3.01–5.04×，Ouro 2.6B 为 3.39–6.04×，32-loop 模型为 4.48–8.20×；对应的 $\tau$ 在 4-loop 模型上是 4.6–9.0，在 32-loop 模型上是 19–29。sampling 下，Ouro 1.4B 为 2.75–4.49×，Ouro 2.6B 为 3.23–4.90×，Huginn 为 3.16–4.70×；Recurrent TinyLlama 和 Recurrent Llama 3.2 的部分任务由 LoopSpec 更快（论文在 §4.1 明确列出）。这个结果支持“greedy 下全面最快”，但不支持“sampling 下所有模型所有任务都最快”；论文的 “16 of 24 settings” 是对 sampling 的诚实限定。

![Table 2：两个 thinking 模型在 GSM8K/MATH-500 上的结果](../assets/papers/floodgates/table2-reasoning-results-caption.png)

Table 2 补充两个 thinking 模型：在 GSM8K 和 MATH-500 上，Floodgates 在 greedy 与 sampling 下都领先 LoopSpec 等基线。Ouro 1.4B Thinking 的 greedy 为 3.70×/3.68×，sampling 为 3.46×/3.23×；Ouro 2.6B Thinking 的 greedy 为 3.90×/3.72×，sampling 为 3.71×/3.41×。thinking 模型的生成链更长、最大 batch size 更小（Table 13 中 Ouro 1.4B Thinking 的最大 batch 只有 12），所以这里的加速数字和 serving 数字要分开看。

![Table 9：greedy 加速的 95% bootstrap 区间](../assets/papers/floodgates/table9-confidence-intervals-caption.png)

Table 9 给出 greedy 加速的 95% bootstrap 区间：重采样题目的变化不超过 8%，说明主结果不是少数题目的偶然。重采样是在题目层做 2,000 次 bootstrap；训练-free 基线区间在加速的 5% 内，Floodgates 在 8% 内。这个检查只覆盖 greedy、batch=1、Table 1 的题目，不覆盖 sampling 或 serving；它支持主结果的稳定性，但没有解决训练成本、基线的重实现公平性、或 Ouro 2.6B 的 Table 13 “Best” 列数值不一致。

### 5.3 机制证据一：全参数共享与 all-depth supervision

![Table 3：Floodgates 与独立小 drafter 的对比](../assets/papers/floodgates/table3-separate-drafter-caption.png)

Table 3 把 Floodgates 与独立小 drafter 放在同一训练数据和目标函数下比较：61M adapter 的 Floodgates 在 GSM8K/MATH-500 上达到 5.48×/5.54×，高于 278M 的 DFlash 5-layer drafter 的 4.32×/4.05×。同一张表里，1 层与 4 层 EAGLE-style drafter 只有 2.55–4.09×；Floodgates 的 25% 深度（24/96 层）反而比 1% 深度的独立 drafter 更快。论文的解释是：独立 drafter 只用了 56M–278M 参数且必须从表示学起，Floodgates 的 61M adapter 则调用了目标模型全部共享参数，并且有 deep prefix cache。这个对比是“训练参数 + 深度 + 参数共享”三者同时变化，不能单独归因于“参数共享”；它支持的是“全参数 + 深上下文 + adapter 的组合优于同训练预算下的独立 drafter”。

![Figure 3：循环参数共享、early-exit supervision 与非循环模型层数的对比](../assets/papers/floodgates/fig3-nonlooped-layers-caption.png)

Figure 3 进一步把循环参数共享与 early-exit supervision 分开看：LayerSkip 的 early-exit 监督提升了非循环模型的浅层草稿效果，但仍低于一个循环的 Floodgates。在 Llama 3.2 1B 上，1/4/8/16 层草稿器只有 1.6–3.5×；LayerSkip 把 1 层从 1.9× 提到 1.9×、4 层从 2.5–3.0× 提到 3.5–4.0×（GSM8K/MATH-500）；即使这样，非循环 drafter 的上限也只有 3.5–4.3×，而 Recurrent Llama 3.2 的一个循环达到 4.9×/5.8×，只跑 7% 的层评估。这个结果支持“early-depth supervision 有用”，也支持“循环参数共享 + deep prefix cache 还有额外收益”；但它不是循环基础模型上的 all-depth training 消融，因为 Recurrent Llama 3.2 本来就是用随机 loop 数训练的，论文没有构造一个去掉 all-depth training 的循环模型。

![Figure 8：线性 reader 在每层、每个未来位置上的预测准确率](../assets/papers/floodgates/fig8-linear-readers-caption.png)

Figure 8 用线性 reader 探测每层隐状态对 t+1/t+2/t+3 的预测能力：LayerSkip 的 early-exit 监督让浅层在三个未来位置上都更可预测。具体来说，LayerSkip Llama 3.2 1B 在每个中间层预测下一个 token 的准确率比 Llama 3.2 1B 高最多 22 点，在 t+2/t+3 上仍有优势，只有 HumanEval+ 的 t+3 两者相差在 1 点内。这个实验是支持“early-depth supervision 让浅层状态携带未来信息”的最直接机制证据；它是非循环模型上的代理实验，不是循环模型的直接测量。论文把它和 Table 3/Figure 3 放在一起，形成“全参数共享 + 浅层监督”两条机制证据，但两条机制在循环模型上并没有被完全正交地分离。

### 5.4 机制证据二：deep prefix cache

![Figure 4：未训练单循环读取不同 loop 深度的前缀缓存时，与完整模型的一致率](../assets/papers/floodgates/fig4-cache-depth-caption.png)

Figure 4 比较 untrained 单循环读取不同 loop 深度的前缀缓存：32-loop 模型从首循环缓存到末循环缓存一致率上升，但 Ouro 1.4B 从 88% 降到 33%，说明 Ouro 的首循环不能直接读末循环缓存。具体数字是：Recurrent Llama 3.2 和 Recurrent TinyLlama 从 86–88% 升到 93–94%，Huginn 3.5B 从 41% 升到 70%；Ouro 1.4B 则从 88% 降到 33%。这个反例很重要：deep prefix cache 不是无条件更好，Ouro 的首循环没有学过读末循环缓存，必须先经过 adapter 训练。

![Table 4：训练后两种缓存读取方式的对比](../assets/papers/floodgates/table4-cache-condition-caption.png)

Table 4 在训练后重新比较两种缓存：Ouro 1.4B 和 Recurrent Llama 3.2 都在读取末循环缓存时获得更高加速，说明 adapter 训练可以改变首循环对深缓存的可用性。Ouro 1.4B 的 GSM8K 从首循环缓存的 4.42× 提高到末循环缓存的 5.04×（+11% 以上），Recurrent Llama 3.2 的 GSM8K 从 4.35× 提高到 4.93×，BBH 从 3.39× 提高到 4.47×。Table 4 的两个 drafter 只改变读取的缓存，训练设置相同，所以它比 Figure 4 更接近“deep prefix cache 的受控效应”；但“缓存深度”和“adapter 训练”的交互仍然存在：Figure 4 的未训练 Ouro 是反向的，训练后翻转。这支持“deep prefix cache + adapter 训练两者都必要”，而不是“deep cache 单独就更好”。

### 5.5 机制证据三：elastic drafting

![Figure 5：不同 verifier 深度下，elastic pass 数对加速的影响](../assets/papers/floodgates/fig5-elastic-passes-caption.png)

Figure 5 显示 elastic pass 只在深 verifier 上划算：Recurrent Llama 3.2 在 4 到 16 loops 时 $E=0$ 最快，在 32/64 loops 时最佳 $E$ 移到 16–24。横轴是 $E$（0 到 48），纵轴是加速；四个子图分别是 4、8、16、32、64 loops。4 和 8 loops 时 $E>0$ 会让加速下降；32 和 64 loops 时曲线先升后降，最佳点在 16–24。论文的解释是：每个 elastic pass 的成本是一个 loop；当 verifier 只有 4 个 loop 时，一个 loop 是 1/4 步，细化不划算；当 verifier 有 32 个 loop 时，一个 loop 是 1/32 步，细化可以显著提高接受长度。

![Figure 6：verifier 深度从 4 到 64 时与各基线的对比](../assets/papers/floodgates/fig6-verifier-depth-caption.png)

Figure 6 在 4 到 64 个 loop 的 verifier 深度上比较不同方法：Floodgates 在每个深度都最快，单 pass 与 elastic 的选择随深度变化。Recurrent Llama 3.2 上，4/8/16 loops 时单 pass 为 3.4/3.6/4.4×，32/64 loops 时 elastic 为 5.2/7.4×；Huginn 3.5B 上，4/8/16 loops 时 2.7/4.1/4.0×，32/64 loops 时 4.6/6.9×。训练-free 基线在浅 verifier 上只有 0.9–1.5×，要到 32 loops 以上才有竞争力。这个结果支持“elastic 让一个训练在 32 loops 的 drafter 适配不同 verifier 深度”，但也说明：如果模型默认只有 4 loops，$E>0$ 反而会拖慢；论文在 4-loop Ouro 上选 $E=0$。

![Table 8：所有模型和任务上 E=0 与 E=24 的对比](../assets/papers/floodgates/table8-elastic-choice-caption.png)

Table 8 在所有模型和任务上比较 E=0 与 E=24：4-loop Ouro 上 E=0 全胜，32-loop 模型上 E=24 在 12/14 个 greedy 任务更快。例外是 Huginn 的 GSM8K/MATH-500（E=0 快 0.4% 和 8%）和 sampling 下 Recurrent Llama 的 GSM8K、Huginn 的 GSM8K；这些例外在论文正文中有列出。这张表是“$E$ 必须按 verifier 深度选”的直接证据；它也说明论文的 $E=24$ 不是对每个模型/任务都最优，Table 7 的 $E$ 值是 held-out 题上选出来的。

![Figure 9：按草稿位置的接受率与 elastic budget](../assets/papers/floodgates/fig9-acceptance-position-caption.png)

Figure 9 按草稿位置给出接受率：$E=0$ 在前几个位置高、12 位后快速下降；$E=24$ 把 50% 接受率延伸到 23–32 位。Recurrent Llama 3.2 上，$E=0$ 的首位接受率是 88–94%，但第 12 位后快速下降；$E=24$ 在位置 24 仍有 44–86% 接受率，DAS-Wave 只有 20–67%。最后一个面板固定 $E$ 为 4/8/16/24，显示 50% 接受率边界从 $E=4$ 的第 7 位推到 $E=24$ 的第 23 位。这个图解释了 elastic 的机制：它不是提高单个位置的准确率，而是把高接受率延伸到更靠后的位置。

### 5.6 系统证据：batch serving 与缓存

![Figure 7：连续 batching 下的系统吞吐与每请求吞吐](../assets/papers/floodgates/fig7-serving-throughput-caption.png)

Figure 7 把 batch size 从 1 推到显存上限：Ouro 模型上 Floodgates 在每个 batch size 的系统吞吐最高，Recurrent Llama 3.2 上领先到 batch 64，两个最大 batch 由 DAS 略高。四个子图分别是 Ouro 1.4B（GSM8K，最大 batch 80）、Ouro 2.6B（GSM8K，最大 batch 40）、Recurrent Llama 3.2（GSM8K，最大 batch 128）、Ouro 1.4B Thinking（MATH-500，最大 batch 12）。横轴是每请求吞吐，纵轴是系统吞吐，每个点是一个 batch size；越往上/左表示系统吞吐越高、每请求吞吐越低。Figure 7 的结论要按这个口径读：Ouro 1.4B/2.6B 在每个 batch size 都是最高；Recurrent Llama 3.2 在最大两个 batch 上 DAS 更高；Ouro 1.4B Thinking 的最大 batch 只有 12，但 Floodgates 仍达到 3.2× plain 和 1.9× DAS。

![Table 13：Figure 7 的原始系统吞吐数值](../assets/papers/floodgates/table13-serving-table-caption.png)

Table 13 给出 Figure 7 的原始吞吐数值：Ouro 1.4B 在最大 batch 80 达到 5,805 tok/s，Ouro 2.6B 在最大 batch 40 达到 2,827 tok/s；Recurrent Llama 3.2 在 batch 128 上 DAS 2,767 略高于 Floodgates 2,609。表中还给出 “Fixed block” 对照：它验证每条序列全部 $k$ 个草稿，在小 batch 与自适应预算接近，在最大 batch 上吞吐分别低 19%（Ouro 1.4B）和 54%（Recurrent Llama 3.2）。这里有两个数值口径需要单独标注：第一，Ouro 2.6B 的 “Best” 列写 2.82×，但同表 2,827/1,051≈2.69×、正文写 2.7×，三者不一致；按原始吞吐，2.69× 更可信，论文的结论（仍远高于 DAS 1.55×）不受影响。第二，Recurrent Llama 3.2 的最大 batch 上 DAS 确实略高，不能用 “Floodgates 在所有 serving 场景都最快” 概括。

![Table 14：per-loop cache 与 single shared cache 的准确率对比](../assets/papers/floodgates/table14-single-cache-accuracy-caption.png)

Table 14 比较 per-loop cache 与 single shared cache：Huginn 3.5B 和 Recurrent TinyLlama 的准确率变化不超过 2 点，Recurrent Llama 3.2 的 GSM8K/MATH-500 会低 3–5 点。具体地，Recurrent Llama 3.2 的 GSM8K 47.0→44.0、MATH-500 44.0→39.0、HumanEval+ 11.6→9.8、BBH 34.3→35.2；Huginn 3.5B 的 GSM8K 29.0→27.0、MATH-500 25.0→23.0；Recurrent TinyLlama 基本不变。单缓存共享（Prairie et al., 2026）不是 Floodgates 的一部分，而是它“不与 depth pipelining 绑定”所带来的可组合性：LoopSpec/WaveFront 让下一个 token 在前一个 token 还没跑完时启动，因此必须为每个 loop 存缓存，不能直接用单缓存；Floodgates 把所有验证放在一次前向里，因而可以和单缓存共享组合。这个组合在 Huginn 上保持准确率，但在 Recurrent Llama 3.2 上会改变 3–5 点，不能当作普适无损优化。

![Figure 10：Huginn 3.5B 在 single shared cache 下的系统吞吐](../assets/papers/floodgates/fig10-single-cache-throughput-caption.png)

Figure 10 显示在 Huginn 3.5B 上配合 single shared cache 后，Floodgates 在五个任务的每个 batch size 上系统吞吐最高，最大 batch 从 16 扩到 320。论文报告最大 batch 在 GSM8K 从 16（per-loop cache）扩到 320（single cache），吞吐从 380 tok/s 提到 481 tok/s；在最大 batch 上相对最强基线为 1.08–1.33×。这个数字说明“循环模型的缓存压力”可以通过模型侧的 KV-sharing 和调度侧的块草稿一起缓解；但它是 Appendix B.8 的扩展实验，不是主表结论，且只在 Huginn 3.5B 的五个任务上测。

### 5.7 准确性与“无损”边界

![Table 10：greedy 下 plain decoding 与 Floodgates 的准确率](../assets/papers/floodgates/table10-accuracy-caption.png)

Table 10 报告 greedy 准确率：Floodgates 与 plain decoding 的差异最多 7 题、最多 3 个百分点，论文归因于 bf16 下并行验证的舍入顺序。具体数字：Ouro 1.4B 的 GSM8K 75.0→74.0、MATH-500 76.0→73.0；Ouro 2.6B 的 MATH-500 57.0→59.0；Recurrent Llama 3.2 的 GSM8K 47.0→45.0、MATH-500 44.0→41.0；Ouro 1.4B Thinking 的 GSM8K 87.0→85.0。论文在 Appendix B.3 说，单请求实验里并行验证与逐 token 验证的浮点归约顺序不同，所以 bfloat16 下可能差至多 7 题；在 batched serving 实验里，作者用 batch-invariant kernels（`DET=1`）让不同 batch 组合下的 greedy 输出逐位一致。因此，“lossless”应分成两层：算法上，验证合同保持目标模型分布；数值上，单请求 bf16 不是逐位一致，只有在特定 batch-invariant 实现下才是。这个区别对复现很重要：如果复现者用普通 bf16 kernel，可能看到与 Table 1 类似的准确率小差异；如果要求逐位一致，需要检查内核的归约顺序，而不是只看接受规则。

![Table 11：parallel sampler 的准确率损失](../assets/papers/floodgates/table11-parallel-sampler-accuracy-caption.png)

Table 11 说明不验证的 parallel sampler 会改变准确率：Huginn 3.5B 上 greedy 最多降 9 点、sampling 最多降 13 点，因此它不是 lossless 对照。具体地，Huginn 3.5B 的 greedy GSM8K 27.0→23.0、MATH-500 25.0→16.0；sampling GSM8K 19.0→6.0、MBPP+ 22.0→10.3。论文用这个对照说明 Floodgates 的“验证”不是可选项：不验证的并行采样可能更快，但不能保持目标模型输出。

![Table 12：parallel sampler 与 Floodgates 的加速对比](../assets/papers/floodgates/table12-parallel-sampler-speed-caption.png)

Table 12 显示 parallel sampler 在 greedy 下只在 14 个设置中的 3 个快于 Floodgates，但代价是输出不再保持目标模型。Recurrent Llama 3.2 和 Huginn 3.5B 的 GSM8K、Huginn 的 MBPP+ 上 parallel sampler 更快；其余 11 个 greedy 设置 Floodgates 更快。这个对照支持“Floodgates 在 lossless 方法里最快”，但不能被解读为“Floodgates 在任何加速方法里最快”；如果把准确率损失也算进目标函数，comparison 会不同。

### 5.8 设计消融

![Table 15：Ouro 1.4B 上的设计消融](../assets/papers/floodgates/table15-design-ablations-caption.png)

Table 15 在 Ouro 1.4B 上逐项改默认配置：$k=16$ 和 Markov head 提高接受长度，默认配置与最快配置相差不到 2%。默认配置（64 个采样位置、$k=12$、rank 64）在 GSM8K/MATH-500 上为 7.69/6.46，吞吐 475 tok/s；$k=16$ 把 GSM8K 提到 8.26，吞吐 477；Markov head 把 GSM8K/MATH-500 提到 8.00/6.98，吞吐 482。把 rank 降到 32、用噪声代替 mask、减少采样位置到 16 都会降低接受长度和吞吐。这里有一个值得注意的点：Markov head 只增加一个小的矩阵-向量积，却把 throughput 从 475 提到 482；论文没有把它放进主表，而是作为设计消融，说明主表的方法仍有一个可选的精度/吞吐折中。Table 15 的默认配置与最快配置差不到 2%，所以主表用默认配置不会掩盖一个大的设计空间；但“k=16 更快”也说明 $k$ 不是必须固定为 12，而是与任务和 batch 有关。

## 6. 技术声明证据矩阵

| 技术声明 | 论文证据 | 证据类型 | 判断与边界 |
|---|---|---|---|
| 单循环 + LoRA + mask 槽位可以一次草拟多个未来 token | Table 1/2、Figure 2、Algorithm 1、代码 `floodgates/drafters/drafter.py` | 直接（主结果） | 支持；$k$、训练数据和模型结构会影响接受长度，不是任意模型都自动成立 |
| 浅循环可以从 deep prefix cache 获得全深上下文 | Figure 4、Table 4、代码 `ctx_loop` 默认末循环 | 直接（受控替换缓存） | 支持；Ouro 未训练时反向，训练后翻转，说明 adapter 训练与缓存读取耦合 |
| all-depth training 让浅层状态携带未来由 token 信息 | Figure 8（非循环 LayerSkip 代理）、Table 3、Figure 3 | 间接/部分受控 | 支持方向；没有在循环基础模型上做去掉 all-depth training 的重训练，因果证据不是直接的 |
| 全参数共享比独立小 drafter 更有效 | Table 3、Figure 3 | 直接但多因素变化 | 支持“组合更有效”；参数共享、参数量、深度、输入特征同时变化，不能单独归因于参数共享 |
| elastic drafting 在深 verifier 上提升加速 | Figure 5/6、Table 8、Figure 9 | 直接（$E$ 扫描、held-out 选择） | 支持；$E$ 必须按 verifier 深度和任务选择，4-loop 模型上 $E>0$ 反而慢 |
| 自适应验证预算 $M^{\star}$ 提高大 batch 吞吐 | Table 13、Figure 7、Appendix B.7、代码 `engine_batch.py` | 直接（固定块对照） | 支持；最大 batch 上比固定块高 19%/54%，但每步有一次策略开销 |
| 在 batch serving 中保持吞吐优势 | Figure 7、Table 13 | 直接 | 部分支持；Ouro 模型每个 batch size 最高，Recurrent Llama 3.2 在最大两个 batch 上 DAS 更高 |
| 解码是 lossless 的 | Table 10、Appendix B.3、代码 `DET=1` | 直接但在数值精度上有条件 | 算法合同上支持；单请求 bf16 至多 7 题差异，batched `DET=1` 才能逐位一致 |
| 单缓存共享可以扩大 batch 而不显著损失准确率 | Table 14、Figure 10、代码 `raven_engine_batch.py` 的 `SHARE=1` | 直接（仅 Huginn 等部分模型） | 部分支持；Huginn/TinyLlama 变化 ≤2 点，Recurrent Llama 3.2 的 GSM8K/MATH-500 低 3–5 点 |
| 方法训练成本可接受 | Table 7、HF `args.json` | 直接（论文报告） | 31M–121M 参数、4–15 小时单 GPU；这是作者报告，未在本文独立重跑；与 training-free 基线比较时要把成本算进去 |
| 代码/检查点可复现 | GitHub commit `351b77a`、HF 七个 drafter | 元数据核验 | 代码、配置和权重可获取；本文只核验了 commit、`args.json`、文件大小，没有加载权重重跑 GPU 实验；代码数据说明与论文在代码域样本数上有差异 |

## 7. 相关工作与领域定位

论文把相关工作分成三组。第一组是投机解码与 drafter 容量：独立小网络（EAGLE、DFlash 等）或提前退出层（LayerSkip、Kangaroo 等）只使用目标模型的一部分参数，草稿便宜但容量有限；Floodgates 把 drafter 做成目标模型共享层块的一次浅循环，既减少计算又不丢参数。第二组是多 token 预测与 mask-token 草稿：Medusa/Hydra 之类加辅助输出头，PaSS/Speculative Streaming 之类用 mask/placeholder 槽位；在 dense 模型上 mask 槽位要过全部层，草稿成本可能接近验证，Floodgates 在循环模型上只过一次共享层块，所以 mask 槽位变得便宜。第三组是循环语言模型及其解码：LoopSpec/WaveFront 用浅循环做 next-token 草稿并做深度流水线；DAS/DAS-Wave 让浅循环读 deep prefix cache，但依赖很多 loop 来换接受率；parallel sampler 不验证，因而非 lossless。Floodgates 与 DAS-Wave 共享“deep prefix cache + 用模型自己的 loop 做 elastic 细化”，但 Floodgates 从一个训练过的多 token 草稿开始，所以一次循环就能给出多个 token，而 elastic pass 只在单循环太便宜/太浅时才用。

与 `speculative_decoding` 领域的关系需要单独说清楚。Floodgates 在方法分类上确实是 self-speculative decoding：它有 draft、verify、accept，和投机解码的合同相同；但它的核心贡献不是“又一个 drafter 结构”，而是“循环模型的浅循环如何被训练成多 token 草稿器，以及 all-depth training/deep prefix cache 如何让这件事成立”。因此本文把它放在 `loop_transformers` 领域，作为循环模型推理性质的一篇论文，而不是放进 `speculative_decoding` 的论文清单。两者之间的联系由本领域的 Topic [循环 Transformer 与投机推理的关联](../topics/looped-models-and-speculative-decoding.md) 维护；该 Topic 链接到 `speculative_decoding` 的通用背景和已有的 DLoop/D-Loop 论文，但不复制它们的精读，也不把 Floodgates 归到那个领域。

与 `llm_foundations` 中已有的 [Reasoning with Latent Thoughts](../../llm_foundations/papers/reasoning-with-latent-thoughts.md) 的关系是“同一类架构的不同问题”：那篇论文讨论循环深度、参数共享和潜在推理的理论/合成任务；Floodgates 讨论循环模型在推理阶段的浅循环读出、多 token 草稿和系统吞吐。两篇论文的 canonical owner 不同，本文只做交叉引用，不复制那篇的公式或图表。

## 8. 系统与基础设施影响

Floodgates 的系统影响集中在三处：草稿成本、循环模型的 KV 缓存、以及训练/推理的精度与内核。

**草稿成本。** 对 Ouro 1.4B，一次草稿 pass 是 24 层（25% 的解码步），不是 1/4 的“循环次数”意义上的抽象成本；对 Recurrent Llama 3.2，一次草稿 pass 是 14 层（7% 的解码步）。这个成本决定了 $E$ 的选择：当 $R=4$ 时，一次 loop 很贵，$E=0$ 最快；当 $R=32$ 时，一次 loop 便宜，$E=24$ 才划算。Table 15 还显示，$k=16$ 或 Markov head 可以在小改动下提高吞吐，但边际收益在 2% 以内；这说明系统优化需要和推理超参一起看，不能只盯着 $E$。

**KV 缓存。** 循环模型默认要为每个 loop、每层保存一份 key/value 缓存。Floodgates 的草稿只读取末循环的 $c_R^{<t}$，不需要读首循环缓存；但验证阶段仍然要在 $R$ 个 loop 上写缓存。因此“Floodgates 只读一个缓存”不等于“循环模型只需要一个缓存”。Appendix B.8 的单缓存共享（Prairie et al., 2026）是把所有验证 loop 都复用末循环缓存，它在 Huginn 3.5B/Recurrent TinyLlama 上保持准确率，在 Recurrent Llama 3.2 上改变 3–5 点；Floodgates 与它的组合能把 Huginn 的最大 batch 从 16 扩到 320。对 serving 系统来说，真正的内存收益来自“模型侧 per-loop cache 的压缩/共享”和“调度侧不把不同 loop 深度的 token 混批”两件事，Floodgates 主要贡献后者；前者是循环模型本身的系统问题，论文引用外部工作并做了组合实验。

**精度与内核。** 基础模型在 bfloat16 下运行，adapter 在训练时用 float32；训练时 frozen model 在 bf16、adapter 在 fp32。单请求的并行验证会改变浮点归约顺序，导致与逐 token 解码最多 7 题差异；batched serving 的 `DET=1` 路径用 M-invariant GEMM、绝对位置分块的 cache attention、固定配置的 split-KV 来让每个 token 的结果不依赖同批其他 token，从而让 plain 与 speculative 输出逐位一致。这个实现选择对系统吞吐有成本（更严格的归约顺序、更多内核约束），但它把“lossless”从算法声明变成了可验证的数值合同。代码中的 `fused_gemm.py`、`decode_attn.py`、`det_kernels.py` 是这条实现路径的具体位置；论文的 Table 10 与 Appendix B.3 是这条路径的证据。

**训练成本与部署形态。** Table 7 的 31M–121M 参数、4–15 小时单 GPU 说明 Floodgates 是一个“每目标模型训练一个 adapter”的方案，不是训练-free 的推理技巧。HF 上的七个 `drafter.pt` 是公开的，Ouro-1.4B 的 `args.json` 与 `Recurrent-Llama-3.2` 的 `args.json` 显示主结果的配置是 $k=12$、rank 64、anchors 64、steps 32000、rounds_max 1；这与论文 Table 7 对齐。代码仓库还包含 noise/flow/feedback/commit/gumbel 等扩展选项，但这些不是论文主结果；复现主结果要用 `scripts/train_ouro.sh`/`scripts/train_raven.sh` 的默认配方。HF 仓库在本文访问时的 likes=1、downloads=0 说明公开采用信号还很弱，短期没有社区复现证据可以引用。

## 9. 局限、开放问题与待验证清单

1. **all-depth training 的因果证据不是循环模型上的直接消融。** 论文用 LayerSkip（非循环）作为 early-depth supervision 的代理，用 Table 3/Figure 3 比较循环与非循环，但没有在循环基础模型上去掉 all-depth training 后重新预训练。因此“all-depth training 是浅循环多 token 预测的原因”是机制上合理、由代理实验支持，但不是完全隔离的因果结论。一个直接的后续实验是：在同一循环模型上对比 all-depth vs final-loop-only 预训练，再做同样的 adapter 训练和 Table 3 对比。
2. **lossless 的数值边界。** 单请求 bf16 下并行验证会改变归约顺序，Table 10 显示至多 7 题差异；论文在 batched serving 用 `DET=1` 做到逐位一致，但这不是所有部署路径的默认。复现者需要区分“算法合同无损”“bf16 单请求近似”“batch-invariant 内核逐位一致”三件事；如果服务系统用普通 bf16 kernel，不能把 Table 1 的加速当作逐位无损的证明。
3. **训练成本与比较口径。** Floodgates 需要为每个目标模型训练 31M–121M 参数的 adapter（4–15 小时单 GPU），主表却主要和 training-free 的 LoopSpec/WaveFront/DAS/DAS-Wave 比较；Table 3 只部分回答了“同样训练一个 drafter 时谁更好”。如果把训练时间、数据生成时间和 adapter 存储摊到推理 token 上，Floodgates 的净收益会缩小，尤其是在短请求或低流量服务里。论文没有给出训练成本摊销后的 break-even 分析。
4. **基线的重实现公平性。** LoopSpec/WaveFront 用官方实现，DAS/DAS-Wave 没有公开代码，由作者按原论文在同一个引擎中重实现；作者为 DAS/DAS-Wave 选了在他们测试中最好的设置。这个设置减少了“基线实现太弱”的风险，但重实现本身仍可能引入差异。独立复现需要用原作者代码或第三方实现复核 Table 1 中 DAS/DAS-Wave 的数字。
5. **sampling 不是主训练分布。** adapter 用目标模型的 greedy continuation 训练，但 Table 1/2 也报告 sampling；sampling 下 Floodgates 在 24 个设置中赢 16 个，Recurrent TinyLlama 和 Recurrent Llama 3.2 的部分任务由 LoopSpec 更快。论文没有训练 on-policy sampling 数据的 adapter，也没有分析 temperature/top-p 偏移对接受率的影响；这是 sampling 部署的一个开放问题。
6. **单缓存共享的准确率代价。** Appendix B.8 的单缓存共享在 Huginn/Recurrent TinyLlama 上保持准确率，但在 Recurrent Llama 3.2 的 GSM8K/MATH-500 上低 3–5 点；这说明“扩大 batch”与“保持准确率”之间仍然有模型相关的折中。Floodgates 不能自动消除这个折中，只能与 KV-sharing 组合。
7. **数值口径不一致。** Table 13 的 Ouro 2.6B “Best” 列写 2.82×，但同表 2,827/1,051≈2.69×、正文写 2.7×；这是论文内部的数值不一致，按原始吞吐应以 2.69× 为准。它不改变“Floodgates 在该设置远高于 DAS 1.55×”的结论，但引用时应避免直接抄 2.82×。
8. **代码/论文数据细节有差异。** 论文 Appendix A.2 写 3,000 个 CodeSearchNet 提示；代码 `datagen/README.md` 写 3,474 个代码提示（MBPP 与 CodeSearchNet）。这可能是代码域把 MBPP 也计入，也可能是版本差异；精确复现需要核对数据清单。
9. **未独立运行 GPU 实验。** 本文核对了 arXiv PDF/source、GitHub commit、HF `args.json` 和文件大小，但没有下载并加载七个权重做前向，也没有重跑 A100 上的墙钟数字。所有加速/吞吐数字都是论文报告值；代码/权重可获取，但“独立复现”仍是待验证项。
10. **公开评审与社区信号。** 论文是 arXiv 预印本，没有找到公开 OpenReview 评审；HF 仓库 likes=1、downloads=0。公开评审和社区复现证据尚未形成，论文的结论应视为作者报告，而不是经过独立同行评审确认的结论。

## 10. 与领域知识库的关系

本文的 canonical owner 是 `02_model_systems/loop_transformers/papers/floodgates.md`。它属于新建的 `loop_transformers` 领域，而不是 `speculative_decoding` 领域；原因在 §7 已经说明：Floodgates 的方法外壳是 self-speculative decoding，但它的贡献是循环模型的浅循环读出、all-depth training/deep prefix cache 的利用和循环模型的 serving 形态。`speculative_decoding` 领域保留通用 draft/verify 合同、EAGLE/DFlash/LoopSpec 等已有 canonical Paper；Floodgates 与该领域的关系由本领域的 Topic [循环 Transformer 与投机推理的关联](../topics/looped-models-and-speculative-decoding.md) 维护。`llm_foundations` 中的 [Reasoning with Latent Thoughts](../../llm_foundations/papers/reasoning-with-latent-thoughts.md) 继续作为循环 Transformer 推理/理论方向的 canonical Paper，本文不重复它的分析。

对后续 loop transformers 调研而言，这篇论文给出的可复用判断是：循环模型的“计算深度”是 $R$ 次共享层块执行，而不是独立层数；浅循环的读出能力可以被 adapter 训练成多 token 草稿器；deep prefix cache 是循环模型独有的一种“免费的全深上下文”；但“浅循环多 token 预测”并不是只靠预训练自动出现的性质，它需要 mask 槽位、adapter 训练、正确的前缀缓存和验证预算的配合。下一步值得追踪的是：all-depth training 与多 token 读出的直接消融、sampling 分布下的 on-policy adapter 训练、更深 verifier 的 elastic 预算自适应、以及循环模型 KV 缓存共享的系统实现。

## 11. 来源、代码位置与缩略语

- 论文 PDF/source：arXiv:2611.33896v1，28 页；LaTeX 源码归档中的 `main.tex` 与 `figures/` 用于核对算法和图表。
- 官方代码：<https://github.com/MisakiTaro0414/floodgates>，commit `351b77a66f18b7e0bd1eee1c651e49345e34fe04`。
  - 训练/解码：`train.py`、`train_raven.py`、`floodgates/drafters/drafter.py`、`floodgates/drafters/drafter_raven.py`。
  - 推理引擎：`floodgates/engines/engine.py`、`engine_batch.py`、`det_kernels.py`、`fused_gemm.py`、`decode_attn.py`。
  - 训练配方：`scripts/train_ouro.sh`、`scripts/train_raven.sh`、`scripts/gen_data.sh`、`datagen/README.md`。
  - 线性探测/接受率：`evaluation/probe_future.py`、`benchmarks/bench_engine.py`、`benchmarks/bench_engine_batch.py`、`benchmarks/bench_raven_engine_batch.py`。
- 检查点：<https://huggingface.co/MisakiTaro0414/floodgates>，七个模型目录，每个含 `drafter.pt` 与 `args.json`。
- 缩略语：LLM=大型语言模型；LoRA=低秩适配；KV=key/value；CE=交叉熵；GD=gradient descent；A100= NVIDIA A100 GPU；bf16=bfloat16；fp32=float32；M*=自适应验证预算；E=elastic pass 数；k=草稿 mask 数；R=每个 token 的 loop 次数；W=elastic 窗口。
