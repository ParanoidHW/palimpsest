---
tags:
  - paper
  - collection/loop-transformers
  - domain/model-systems
  - status/deep-review
  - topic/latent-reasoning
  - method/retrofitted-recurrence
document_type: paper
domain: loop_transformers
collection: Loop Transformers
review_status: deep-review
canonical: true
---

# Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence：把预训练稠密模型改造成深度循环模型

> 来源：COLM 2026 camera-ready（2026-08-07，45 页）；arXiv:2511.07384v1（2025-11-10，40 页）是同一工作的早期版本。精读修订：`rev-retrofitted-recurrence-initial-20261228` / `1.0.0`；canonical owner：`02_model_systems/loop_transformers/papers/retrofitted-recurrence.md`。

> [!info] 文档关系
> - 文档类型：Paper
> - 领域入口：[Loop Transformers README](../README.md)
> - 上位索引：[Paper index](../evidence/paper-index.md)
> - 同域 Paper：[Huginn](huginn.md)、[Ouro](ouro.md)、[Floodgates](floodgates.md)
> - 证据资产：`../assets/papers/retrofitted-recurrence/`
> - 图表清单：[Figure inventory](../evidence/figure-inventory.md)


## 修订信息

- 当前文档版本：`1.0.0`
- 当前修订 ID：`rev-retrofitted-recurrence-initial-20261228`
- 当前修订时间：`2026-12-28T18:30:00+08:00`

- 修订历史：`rev-retrofitted-recurrence-initial-20261228`（`1.0.0`，`2026-12-28T18:30:00+08:00`，类型 `initial`，无替代修订）。变更：新建 Retrofitted Recurrence 单篇精读、46 个原论文图表证据、公式与术语解释、COLM camera-ready 与 arXiv v1 的版本差异、公开代码/HF 检查点核对。原因：用户要求参考 Ouro 的精读交付，解读并交付 arXiv:2511.07384。依据：COLM 2026 camera-ready（45 页，49 Figure、9 Table）、arXiv:2511.07384v1（40 页，43 Figure、9 Table）、公开代码 commit `e21042a6f4708b9f1ad2ca1f767948debe5a9289`、HF 集合与配置。影响位置：全文与 46 个正式图表。对结论影响：none（初始交付）。

## 0. 资料、来源与配图索引

**版本选择。** 用户给出的是 arXiv:2511.07384；该文已于 COLM 2026 发表，公开的 camera-ready 页脚写着 “Published as a conference paper at COLM 2026”。camera-ready 为 45 页、49 个 Figure 与 9 个 Table，比 arXiv v1 的 40 页、43 个 Figure、9 个 Table 多出 6 个 Figure，并新增了层形状、Encode-Think-Decode（ETD）、分布选择、激进课程和多数投票等实验。本文以 camera-ready 为主源，在涉及版本差异的地方标注 v1。两者的主要差异包括：Avi Schwarzschild 的机构在 v1 为 University of North Carolina、在 camera-ready 为 Carnegie Mellon University；camera-ready 新增 Figure 15/16/21/22/48/49；Figure 编号整体后移。本文引用的页、Figure/Table 编号均按 camera-ready。

- 论文：*Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence*，COLM 2026 camera-ready（2026-08-07，45 页）；arXiv:2511.07384v1（2025-11-10，40 页）。
- 会议与评审入口：COLM 2026 proceedings 页面 <https://proceedings.colm.cc/paper_files/paper/2026/hash/50ee6db59fca8643dc625829d4a0eab9-Abstract-Conference.html>；OpenReview forum 为 <https://openreview.net/forum?id=eC85h3y4pG>。本次访问 OpenReview 页面与 API 均被挑战页/403 拦截，未取得逐条评审、meta-review 或 decision；只能确认 forum 存在与公开标题、关键词、TL;DR。论文的会议状态来自 camera-ready 页脚和 COLM proceedings，而不是从开放评审内容推断。OpenReview 的访问尝试与公开元数据保存在过程工作区。
- 代码：<https://github.com/mcleish7/retrofitting-recurrence>，本次固定到 commit `e21042a6f4708b9f1ad2ca1f767948debe5a9289`（默认分支 `master`）。仓库包含模型转换、训练、评估、绘图脚本；公开的转换脚本以 Huginn-0125 的 `raven_modeling_minimal.py` 为基础，并明确要求 `transformers==4.51.0`（README 说明这是规避 KV-cache 兼容性变化）。HF 集合中的 `transformers_version` 为 `4.53.1`，这是保存配置时的版本，不是转换脚本承诺的版本；复现时要注意这一点。
- 模型：<https://huggingface.co/collections/tomg-group-umd/retrofitting-recurrence>，本次核对到 19 个 model repo（4 个检查点 × TinyLlama/OLMo/Llama 三个家族、2 个 TinyLlama 数据阶段变体、4 个 untrained、1 个 non-recurrent post-trained baseline）与 1 个 tokenized 数据集。配置、README 与建模文件取自 HF 原始文件；权重未下载，因此参数量来自 HF API 的 safetensors 元数据与配置文件，不是独立推理验证。
- 公开代码与 camera-ready 的覆盖：公开仓库的 `paper_plots/data` 覆盖了 v1 的主要图表（初始化、课程、TinyLlama/OLMo/Llama 的 GSM8K/MATH、数据课程、层选择、Muon 等）；camera-ready 新增的 Figure 15（五种层形状）、Figure 16（ETD）、Figure 21（激进课程）、Figure 22（Poisson-Lognormal vs Exponential）、Figure 48/49（多数投票）在仓库中没有对应的数据文件或脚本。本次检索了 `train.py`、`paper_plots/plot.py`、`paper_plots/data/*.jsonl` 与 `shells/*.sh`，未找到 majority/ETD/Poisson-Lognormal 的实现或数据。因此这些新图只能按论文证据阅读，不能按公开代码复现；这是 camera-ready 的复现边界。
- 原始图表：camera-ready 有 49 个 Figure 与 9 个 Table，共 58 个编号对象。本文嵌入其中 46 个（Figure 1–26、29、32–34、37、40–42、45、48、49 与 Table 1–9），并从 camera-ready PDF 以 220 dpi 渲染（源页 1870×2420 px）后紧裁剪、保留完整 caption；逐项页码、精确 bbox、使用位置与 QA 见 `figure_inventory.md`。另 12 个（Figure 27、28、30、31、35、36、38、39、43、44、46、47）是按模型/任务拆开的训练循环数分图，其最终数值已由 Table 3–5 完整给出，主图 Figure 24/25、32/33、40/41 也给出同一数据的汇总；本文在 `figure_inventory.md` 中逐项记录“重复、未单独裁剪/嵌入”的原因。
- 文本抽取：`paper_source.txt` 为 camera-ready PDF 的逐页文本抽取；公式中的数学字形在 PDF 文本层有错位或丢失，本文公式按 PDF 页面与论文记号重写。camera-ready 的 LaTeX 源文件未公开；arXiv v1 的 LaTeX 源只用来核对早期版本的表述，不作为 camera-ready 图表的裁剪依据。

## 0.1 术语与符号解释

为避免歧义，本文用“论文 §X”指原文章节；本文自己的章节用“本文 §X”。本文的公式按 PDF 页面重写；公式中的 `\mathrm`、`\mathbb` 等是 LaTeX 记号，不是论文原文的排版。

### 0.1.1 术语表

| 术语 | 本文含义 | 别名/易混项 | 来源 |
|---|---|---|---|
| depth-recurrent model（深度循环模型） | 把同一组 Transformer 层块重复执行若干次的模型；重复次数是计算深度，不是独立层数 | 循环 Transformer、looped model；不等同于把 $r$ 组独立权重堆叠 | §3、Figure 1 |
| retrofitting（改造/回填） | 把已有固定深度预训练模型通过层选择、adapter、继续预训练变成深度循环模型 | 不是从头训练；不是简单“加循环” | §1、§3 |
| prelude（前奏） | 在循环前只执行一次的前若干层，负责把 token 嵌入变成循环块的输入 | 与 recurrent block 区分；论文用 $P$ 表示 | §3、Figure 1 |
| recurrent block（循环块） | 被重复执行的中间层块；每次调用接收 $s_i$ 与 prelude 输出 $e$ 的拼接 | 论文用 $R$ 表示；不是整个模型 | §3、Figure 1 |
| coda（尾声） | 在循环结束后执行一次的后若干层，把循环状态映射到输出空间 | 论文用 $C$ 表示；与 prelude 对称 | §3、Figure 1 |
| adapter（线性注入层） | 把 $s_i$ 与 $e$ 拼接后的 $2h$ 维向量压回 $h$ 维的线性层 | 不是 LoRA；不是低秩 adapter；本文按论文称 adapter | §3、Figure 1 |
| input injection（输入注入） | 每个循环步都把 prelude 输出 $e$ 与当前状态 $s_i$ 拼接后再送入 recurrent block | 与没有输入注入的纯循环区分；Huginn 与本文都使用 | §3、Figure 1 |
| Poisson-Lognormal sampling（泊松-对数正态采样） | 训练时先抽一个对数正态的速率，再从 Poisson 抽循环次数；均值可变 | 不是固定的 4 步；不是 test-time 的固定 `num_steps` | §3、训练代码 |
| train recurrence（训练循环数） | 指 Poisson-Lognormal 分布的均值；论文写 “train recurrence = k” 时指这个均值，不是每个样本固定 $k$ 步 | 与 test recurrence 区分 | §4.1、§4.2 |
| test recurrence（推理循环数） | 推理时传给模型的 `num_steps`；可在 1–32 之间选择 | 本文也叫测试循环深度；不是学习到的早退 | §4、HF 模型卡 |
| truncated backpropagation（截断反传） | 只对最后至多 8 次 recurrent block 调用保留梯度；更早的循环步只做前向 | 不是完全 BPTT；不是 8 步训练深度 | §3、训练代码 |
| recurrence curriculum（循环课程） | 训练过程中把学习到的循环均值从 1 逐步升到目标值（如 4 或 32）的调度 | 不是“训练完再增加测试循环”；不是退出门 | §4.2、Figure 3 |
| healing（愈合期） | 层被删除后，先用接近原分布的数据恢复语言建模能力，再切到高质量/任务数据 | 作者假设；本文指出与额外 token 数混杂 | §4.4、Figure 7 |
| effective parameters（有效参数） | 推理时按循环次数把 recurrent block 的参数重复计入的数量，作为推理 FLOPs 的代理 | 不是唯一参数量；不含 embedding/adapter；论文也把它叫 effective params | Figure 26/29/34/37/42/45 |
| FLOPs | 本文用论文的近似公式 $(6N_1+2N_2)D$ 表示训练计算量；不是墙钟时间、吞吐或能耗 | 与“参数量”区分；与实测 tokens/s 区分 | §3、Figure 3/4/5 |
| ETD | Encode-Think-Decode，Koishekenov et al. (2025) 的 OLMo 改造方法；论文在 Appendix D.2 做对比 | 不是本文方法；本文重实现了 (7,4,5) 层划分 | §2、Appendix D.2 |
| majority voting（多数投票） | 对同一问题采样多个完整答案，按答案多数投票；论文把它作为静态深度模型的测试时计算基线 | 不是 verifier；不是 best-of-N 奖励选择 | Appendix D.4.5 |
| GSM8K / MATH | 数学推理基准；本文的 GSM8K 使用 1-shot CoT 提示、flexible extract，MATH 使用 Minerva 判分与 Math-Verify | 不是本文提出的任务；训练数据是 Nemotron-CC-Math-v1 | §4、评估脚本 |

### 0.1.2 符号表

下表中的符号均来自论文或公开代码；除特别注明外均为作者定义；`本精读` 表示评审推导。论文没有引入作者未定义的模型符号。

| 符号 | 含义 | 作用域/索引 | 单位/取值 | 来源 | 易混点 |
|---|---|---|---|---|---|
| $P$ | prelude 层集 | 模型 | 函数 | §3、Figure 1 | 不是概率 |
| $R$ | recurrent block 层集（含 adapter 的调用） | 模型 | 函数 | §3、Figure 1 | 不是 reward |
| $C$ | coda 层集 | 模型 | 函数 | §3、Figure 1 | 不是 cross-entropy |
| $h$ | 隐藏维度 | 模型 | 2048（三个 1B 模型） | §3、HF 配置 | 与 $2h$ 的拼接维度区分 |
| $r$ | 循环次数 | 单次前向/训练采样 | 正整数；训练时随机，推理时由 `num_steps` 给定 | §3 | 与训练均值 $k$ 区分 |
| $\mathbf{e}$ | prelude 输出 | 序列位置 | $n\times h$ | §3、Figure 1 | 不是 embedding 表 |
| $\mathbf{s}_i$ | 第 $i$ 次循环后的循环状态 | 循环步 | $n\times h$ | §3、Figure 1 | 不是第 $i$ 层隐状态 |
| $\sigma$ | 初始状态 $s_0$ 的标准差 | 初始化 | 由 `init_values` 给出 | §3、HF `initialize_state` | 不是 Poisson-Lognormal 的 $\sigma$ |
| $\bar r$ / $k$ | 训练时 Poisson-Lognormal 的均值 | 训练轮次 | 4/8/16/32 等 | §4、训练代码 | 本文写作 train recurrence；不是推理固定步数 |
| $D$ | 训练 token 数 | 训练成本 | token | §3 | 不是数据池大小 |
| $N_1$ | 有梯度的有效参数量 | 训练成本 | 参数 | §3、`param_counter.py` | 含 prelude + $k$ 次 rec block + coda；不含 embedding/adapter |
| $N_2$ | 只前向、不反传的有效参数量 | 训练成本 | 参数 | §3、`param_counter.py` | 只含额外的 rec block 次数 |
| $N_{\text{eff}}$ | 有效参数量（推理 FLOPs 代理） | 推理 | 参数 | Figure 26 等 | $N_{\text{pre}}+N_{\text{coda}}+rN_{\text{rec}}$；与训练成本区分 |
| $L_{\text{pre}},L_{\text{rec}},L_{\text{coda}}$ | 三个部分的层数 | 模型 | 层 | Table 9 | 三层数之和是总层数，不是 `n_layers` 字段 |
| $L_{\text{eval}}$ | 一次推理前向的层评估数 | 推理 | 层 | 本文推导 | $L_{\text{pre}}+L_{\text{coda}}+rL_{\text{rec}}$；用于 KV cache 估算 |
| $H_{\text{kv}}$ | KV 头数 | 注意力 | TinyLlama 4、Llama 8、OLMo 16 | HF 配置 | 不是注意力头数 |
| $d_{\text{head}}$ | 每个注意力头的维度 | 注意力 | 64（TinyLlama/Llama）或 128（OLMo） | HF 配置 | 不是隐藏维度 |
| $b_{\text{bytes}}$ | 每个数值的字节数 | 数据类型 | bf16 为 2；F32 为 4 | HF 元数据/计算假设 | 缓存 dtype 可能与权重 dtype 不同 |
| $S$ | 序列长度 | 推理 | token | 本文估算 | 不是 batch size |
| $f_{\text{linear}},f_{1-\sqrt{}}$ | 两种循环均值课程 | 训练轮次 | 函数 | §4.2、Figure 17 | 不是损失函数 |
| $T$ | 课程的 warmup 步数 | 训练轮次 | 步 | §4.2、Figure 17 | 不是温度 |

## 0.2 算法总览

先看读者最需要抓住的路径。对输入序列 $\mathbf{x}$，prelude 先把 token 嵌入变成 $\mathbf{e}=P(\mathbf{x})$；随后 recurrent block 被调用 $r$ 次，每一步把当前循环状态 $\mathbf{s}_{i-1}$ 与 $\mathbf{e}$ 拼接，经过一个 $2h\to h$ 的线性 adapter 后送入同一组层，得到 $\mathbf{s}_i=R(\mathbf{e},\mathbf{s}_{i-1})$；最后 coda 把 $\mathbf{s}_r$ 映射成输出分布 $\mathbf{p}=C(\mathbf{s}_r)$。训练时 $r$ 不是固定的：先从 Poisson-Lognormal 抽一个均值，再按均值抽出实际循环次数；梯度只回传到最近至多 8 次 recurrent block 调用。推理时用户用 `num_steps` 指定固定 $r$，然后用同一个模型在 1–32 步之间做深度缩放。Figure 1 把“从预训练模型取层、删中间层、组成 prelude/recurrent/coda、每个循环步注入 prelude 输出”这条路径画在一起，是本文的算法总览。

![Figure 1：把预训练层切成 prelude、recurrent block 与 coda，循环 core block 并注入 prelude 输出](../assets/papers/retrofitted-recurrence/fig1-retrofitting-overview-caption.png)

读这张图要区分三件事。第一，**被共享的是 recurrent block 的权重**，不是把同一 token 复制成多个 token；prelude 和 coda 各自只执行一次。第二，**每个循环步都把 prelude 输出 $\mathbf{e}$ 重新注入**；如果只把 $\mathbf{s}_{i-1}$ 送回同一个块，模型会退化成没有输入条件的纯循环，论文/Huginn 的输入注入设计就是为避免这一点。第三，**推理时的 `num_steps` 是固定的全局深度**，不是每个 token 学到的早退；论文在讨论里把“native adaptivity”列为未来工作。本文在 §7 会用 HF 代码核对：发布实现确实按 `num_steps` 跑完整循环，没有学习到的退出门。

## 1. 论文基本信息

- 标题：*Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence*。
- 版本：COLM 2026 camera-ready（2026-08-07，45 页）；arXiv:2511.07384v1（2025-11-10，40 页）。本文以 camera-ready 为主源；arXiv v1 的图表编号与部分内容较旧。
- 作者（按 camera-ready 署名顺序）：Sean McLeish、Ang Li、John Kirchenbauer、Dayal Singh Kalra、Brian R. Bartoldson、Bhavya Kailkhura、Avi Schwarzschild、Jonas Geiping、Tom Goldstein、Micah Goldblum。
- 机构（camera-ready 去重）：University of Maryland、New York University、Lawrence Livermore National Laboratory、Carnegie Mellon University、ELLIS Institute Tübingen、Max Planck Institute for Intelligent Systems、Tübingen AI Center、Columbia University。arXiv v1 把 Avi Schwarzschild 列为 University of North Carolina；camera-ready 改为 Carnegie Mellon University，本文按 camera-ready 记录。
- 角色标记与通信作者：camera-ready 标题页在 Sean McLeish 名字后标 `*`，页脚写 “Correspondence to: smcleish@umd.edu”；没有 equal contribution 或 co-first 标记。按论文自己的标记，第一作者是 Sean McLeish，通信作者也是 Sean McLeish；本文不把其他作者推断为共同一作。Sean McLeish 的机构编号为 1（University of Maryland）。
- 会议状态：页脚写 “Published as a conference paper at COLM 2026”；COLM 2026 proceedings 页面有该文。OpenReview forum 是公开的，但评审端点被挑战页/403 拦截；本次没有取得 reviewer/meta-review/decision，不能把“已发表”写成“已核实全部评审意见已解决”。
- 代码与模型：官方代码 <https://github.com/mcleish7/retrofitting-recurrence>，本次固定到 commit `e21042a6f4708b9f1ad2ca1f767948debe5a9289`；HF 集合 <https://huggingface.co/collections/tomg-group-umd/retrofitting-recurrence>。论文首页把代码与模型都列为公开。
- 本文的定位：这是 `02_model_systems/loop_transformers` 领域的 canonical Paper，不是 `speculative_decoding` 的 Paper。它研究的是“把已有稠密模型改造成深度循环模型、并把训练/测试计算解耦”，不是草稿—验证式的投机解码；论文没有 self-speculative 实验，也没有 draft/verify 算法。它和 Huginn、Ouro、Floodgates 的关系是同一领域的“从头预训练 / 大规模整栈循环 / 改造预训练模型 / 浅循环多 token 读出”四条路线，详见 §10。


## 2. 研究动机与问题—方案闭环

### 2.1 出发点与背景痛点

先给一个端到端场景。这个场景是本文为便于理解所做的重构，不是论文逐字案例；模型、数据量、循环步数和比较口径来自论文。设一个团队已经有一个 1B 级固定深度语言模型（论文中的 TinyLlama-1.1B、Llama-3.2-1B 或 OLMo-2-1B），它在数学上还有明显提升空间，但不想把权重从 1B 扩到 4B/8B。一个自然做法是继续在数学语料上做预训练：输入是 50B token 的 Nemotron-CC-Math-v1，输出是同一模型；训练完成后在 GSM8K/MATH 上评测。论文的实验显示，这条“继续训练原模型”的曲线会在某个训练预算后趋于平台；如果想把推理能力再往上推，常见选择是增大模型、加长 CoT 或多次采样，但前者增加权重内存，后两者增加序列长度/解码 token 数。

论文想走的第三条路是：**不增加新的独立层权重，而是把已有模型的一部分层组成一个 recurrent block，反复执行它**。具体地，取模型早期层做 prelude，取中后期层做 recurrent block，取最后几层做 coda，删掉中间的若干层；每次循环把 prelude 输出 $e$ 与当前状态 $s_i$ 拼接后经过一个线性 adapter 再送入同一个 recurrent block。这样，模型的唯一参数量仍然接近 1B（甚至会因为删层而更少），但每个 token 的层评估次数可以随循环深度增长；如果训练时让模型见过不同循环深度，推理时就可以用更多循环步换准确率。

这里有两个必须先说清楚的难点。第一，**“参数少”不等于“计算少”**：循环 4 次意味着每个 token 要做 4 次 recurrent block 的层评估；如果只看唯一参数量，会误以为 1B 模型就是 1B 的计算。第二，**直接删除层会破坏语言建模能力**：把一个 22 层的 TinyLlama 删掉 6 个中间层，再训练成循环模型，最初会出现分布偏移；如果在数学数据上直接继续训练，非数学基准（Arc、HellaSwag、OpenBookQA）会下降。论文因此同时提出三个工程问题的解法：用预训练权重初始化（减少从头训练）、用循环课程降低训练 FLOPs、用“先愈合再任务数据”的数据课程恢复通用能力。

### 2.2 现有方案为何不够

| 现有做法 | 可观察失败 / 场景 | 根因或未解决的变量 | 为什么明显补丁不够 | 论文证据 |
|---|---|---|---|---|
| 从头训练深度循环模型 | Huginn 从零训练 3.5B、800B token；训练时循环很多次，前向很慢，成本高 | 循环深度同时进入训练成本；没有预训练知识可复用 | 只减少循环次数会降低测试时可扩展深度；只加大模型又回到参数膨胀 | §1、§2；Huginn 对比 |
| 固定 2–3 次循环的改造 | Bae et al. 用 2–3 次循环、低秩 adapter/蒸馏恢复原模型；继续增加循环反而掉点 | 改造后模型没有学会使用更深循环；测试时计算无法扩展 | 只加 adapter 不改变“模型没见过更深循环”的事实；固定循环不训练深度分布 | §2、Related Work |
| Encode-Think-Decode（ETD）式改造 | Koishekenov et al. 用 prelude/recurrent/coda，保留全部参数、固定循环、按角度选层；论文复现的 (7,4,5) 在 MATH 上按 FLOPs 低于非循环基线 | 选层策略与训练成本没有对齐；固定循环没有测试时扩展；无输入注入的纯循环可能丢失 prelude 条件 | 只换层选择或只加循环，不解决训练成本与深度分布；需要同时改层划分、训练课程和数据课程 | §2、Appendix D.2、Figure 16 |
| 继续预训练原稠密模型 | 同一数据、同一 token 预算下，非循环模型的 GSM8K/MATH 曲线在后期趋于平台；要再提升通常要加参数或加长 CoT | 深度绑定独立层数；推理计算只能通过更多输出 token 或更多模型副本获得 | 继续加 token 会边际递减；加 CoT 增加上下文/延迟；加样本增加解码成本 | Figure 4/5/6、Table 1 |
| 直接删层后继续训练 | 删掉中间层后通用基准下降；随机初始化在早期甚至接近随机水平 | 删层造成分布偏移；新 adapter 未训练；随机初始化没有预训练知识 | 只做 short continued training 不能恢复；需要先愈合、再任务数据、并训练模型适应循环 | Figure 2、Figure 7、Table 2 |
| 只按训练 token 数比较 | 循环模型在每个 token 上多花 FLOPs；如果只看 token 数，会误判“同数据量即同成本” | 训练成本应按 FLOPs/实际前向反传次数计，而不是只看 token 数 | 只报 token 数会隐藏循环带来的额外计算；只报 FLOPs 也可能忽略墙钟/内存 | §3、Figure 3/4/5 |

这张表里最关键的两条是“参数共享不等于计算节省”和“删层后需要愈合”。它们决定了后文如何读主结果：Retrofitted Recurrence 的 1B 模型首先比的是**唯一参数量/权重内存**；它的每 token 计算量会随循环次数增长，训练成本也随循环均值增长。论文的“efficiency”主张是“在相同训练 FLOPs 下，用更少唯一参数达到更高数学准确率”，不是“每 token 只算一次”。

### 2.3 论文要改变什么

论文要改变三个可观察量。

第一，**训练效率**。让从预训练权重初始化的循环模型，在每训练 FLOPs 的损失/准确率上优于随机初始化；让循环课程在不牺牲最终性能的情况下减少训练 FLOPs。成功标准是 Figure 2 的损失与 HellaSwag、Figure 3 的验证损失—FLOPs 曲线、Table 2 的全基准。

第二，**改造后的数学能力**。在相同训练 token（约 50B）和相同训练 FLOPs 口径下，让循环模型在 GSM8K/MATH 上超过非循环父模型；同时通过数据课程维持非数学基准。成功标准是 Figure 4/5/6、Table 1 与 Table 3–5。

第三，**测试时计算的可扩展性**。用更大的 `num_steps` 换取更高准确率，并把深度循环与静态深度模型的多数投票、ETD 对比。成功标准是 Figure 4/5 右图、Figure 26/29/34/37/42/45 的有效参数曲线、Figure 48/49 的多数投票对比、Figure 16 的 ETD 对比。论文没有把“墙钟加速”“KV cache 内存下降”“每 token 延迟”作为成功标准，这一点必须记住。

一句话概括因果链：**把未使用的中间层删掉，把保留的层分成 prelude/recurrent block/coda，用预训练权重初始化，再用循环课程训练模型在可变深度上工作，就能在固定唯一参数预算下把测试时计算变成可调深度；如果同时用 healing 数据课程恢复删层造成的分布偏移，循环模型可以在相同训练 FLOPs 下比继续训练稠密父模型取得更高的数学准确率；代价是每个 token 的计算、训练时的循环前向以及（按公开实现）每层步的 KV cache 都会随深度增长。**

| 闭环环节 | 论文中的对应内容 | 证据位置 |
|---|---|---|
| 背景触发 | 测试时计算缩放通常靠长 CoT/多采样；深度循环可从隐藏状态获得更多计算，但从头训练很贵 | §1、§2 |
| 观察到的痛点 | 1B 稠密模型继续预训练在数学上会趋于平台；删层后通用能力下降；随机初始化学习慢 | §1、Figure 2、Figure 4/5 |
| 既有方法失败模式 | 固定循环无法利用更多测试时计算；ETD 固定循环/选层按 FLOPs 不占优；无愈合的直接删层掉通用分 | §2、Appendix D.2、Figure 16 |
| 根因/约束 | 深度绑定独立层数；循环训练的前向成本；删层分布偏移；没有“深度分布”训练 | §3、§4 |
| 目标问题 | 能否用继续预训练把已有稠密模型改造成深度循环模型，并在数学上以更少唯一参数/训练 FLOPs 超过父模型？ | §1、§3 |
| 成功标准 | 预训练初始化优于随机；课程降低训练成本；相同训练 FLOPs 下数学更好；数据课程维持通用基准；测试时深度可扩展 | Figure 2/3/4/5/6/7、Table 1/2 |
| 核心方案步骤 | 层选择 + adapter/输入注入；Poisson-Lognormal 采样 + 截断反传；循环课程；Muon；healing 数据课程；推理 `num_steps` | §3、§4、Appendix D |
| 改变的变量 | 层划分 $(p,r,c)$、adapter、训练循环均值、训练 FLOPs、数据顺序、测试循环深度 | Figure 1、Table 9、Figure 17 |
| 预期优化 | 在更少唯一参数下提高数学准确率；训练 FLOPs 更省；测试时通过深度换准确率 | §4、§5 |
| 实测证据 | 1B 模型的 GSM8K/MATH、全基准表、ETD/多数投票/层形状消融、训练 FLOPs 曲线 | §4、Appendix D、Figure 15/16/48/49 |
| 剩余边界 | 1B/50B 规模；FLOPs 而非墙钟；测试时初始状态随机；无自适应早退；KV cache 内存未测； healing 与额外 token 混杂 | §6、§7、Appendix；本文 §8/§9 |

## 3. 背景与关键公式

### 3.1 循环模型的定义：prelude、recurrent block、coda

论文沿用 Huginn 的记号，把模型分成 $P$（prelude）、$R$（recurrent block）、$C$（coda）。$R$ 的第一件事是一个线性 adapter，把当前状态 $s_i$ 与 prelude 输出 $e$ 的拼接从 $2h$ 压回 $h$。给定输入序列 $\mathbf{x}\in V^n$ 和循环次数 $r$，模型输出分布为：

$$
\mathbf{e}=P(\mathbf{x}),\qquad
\mathbf{s}_0\sim\mathcal{N}\left(\mathbf{0},\sigma^2 I_n\right),\qquad
\mathbf{s}_i=R(\mathbf{e},\mathbf{s}_{i-1})\ \text{for}\ i\in\{1,\ldots,r\},\qquad
\mathbf{p}=C(\mathbf{s}_r).
$$

这个式子回答的是“同一组层如何被反复使用，输入条件如何进入循环”。输入是 token 序列；输出是 next-token 分布；$P$ 负责把嵌入变成循环输入，$R$ 是共享权重的循环块，$C$ 是只执行一次的读出层。用文字说，recurrent block 以线性 adapter 把 si 与 prelude 输出 e 的拼接从 2h 压到 h。直觉是：$r$ 越大，计算图越深，但唯一参数不随 $r$ 增长；$s_0$ 的随机性让模型在训练时见过不同的初始状态。边界是：这里的 $s_0$ 在每次前向都会重新采样（HF 的 `initialize_state` 仍然 `randn`；`test_time_noise=0` 只关闭循环内部的噪声注入，不关闭 $s_0$），所以推理也有随机性；论文没有报告基准分数对 $s_0$ 的方差。$P$、$R$、$C$ 的层索引不是任意选的：论文发现早期层做 prelude、后期层做 recurrent block 与 coda 最好（Figure 11），并且 coda 对性能很重要（Figure 15）。

### 3.2 训练时的循环采样与截断反传

训练时循环次数 $r$ 不是固定值。代码先取一个均值 $\bar r$（论文的 train recurrence），用对数正态分布抽一个速率，再用 Poisson 抽实际次数；论文和代码把它概括为 Poisson-Lognormal 采样。代码的实现是：

$$
\lambda\sim\mathrm{LogNormal}\left(\mu,\sigma^2\right),\quad
\mu=\log(\bar r)-\frac{\sigma^2}{2},\quad
r\sim\mathrm{Poisson}(\lambda),
$$

其中 $\sigma=0.5$，代码还在 Poisson 结果上加 1 并把它拆成“有梯度的最近 $k$ 次”和“只前向的 $n$ 次”。这个式子回答的是“训练时为什么既不是固定 4 步，也不是完全随机深度”。输入是目标均值 $\bar r$；输出是实际循环次数；$\bar r$ 越大，平均前向越深。直觉是：模型在每个训练步看到不同深度，因而在推理时可以用不同 `num_steps`；但梯度只回传到最近至多 8 次 recurrent block 调用（论文 §3 与代码 `mean_backprop_depth=8`），更早的循环只做前向。也就是说，循环模型只对最后至多 8 次循环反传；更早的循环只做前向。边界是：截断反传让训练内存不随 $r$ 线性增长，但也意味着模型没有通过完整 BPTT 学习长循环的信用分配；论文说 prelude 仍能通过 skip connection 获得梯度，但没有做“完全 BPTT vs 截断 8 步”的对照。

### 3.3 循环课程

论文把训练时的循环均值从 1 逐步升到目标值。两种调度为：

$$
f_{\text{linear}}(d,t)=\left\lceil d\,\frac{t}{T}\right\rceil,
\qquad
f_{1-\sqrt{}}(d,t)=\left\lceil d\left(1-\sqrt{1-\frac{t}{T}}\right)\right\rceil,
$$

其中 $d$ 是目标均值，$t$ 是当前步，$T$ 是 warmup 步数。这个式子回答的是“在训练早期少算、后期满算，能否在不损失最终性能的情况下减少总 FLOPs”。输入是目标深度与当前步；输出是当前步的循环均值。直觉是：$1-\sqrt{}$ 在早期上升更慢、后期更接近目标，因此同样 $d$ 下总循环次数更少（Figure 17 的图例给出 linear 50,523 vs 1-sqrt 34,202 的总循环次数）；代价是模型在早期看到的深度更低，需要确认最终性能不下降。边界是：论文的课程主要用验证损失比较；下游 GSM8K/MATH 的最终结果只在少数配置上给出；主实验用 75% warmup 的 1-sqrt，而 Figure 3 的课程消融用 linear 到均值 32，两者的目标深度/数据/时长不同，不能直接相加。

### 3.4 训练 FLOPs 的记账

论文对固定深度 Transformer 使用 $\mathrm{FLOPs}=6ND$，其中 $N$ 是非嵌入参数、$D$ 是 token 数。对循环模型，因为只对最近至多 8 次循环反传，论文把有效参数分成两部分：

$$
N_1=N_{\text{prelude}}+k\,N_{\text{rec}}+N_{\text{coda}},
\qquad
N_2=(r-k)\,N_{\text{rec}},
\qquad
\mathrm{FLOPs}=(6N_1+2N_2)D,
$$

其中 $k=\min(r,8)$。这个式子回答的是“循环模型到底花了多少训练计算”。输入是各部分的参数量与循环次数；输出是近似训练 FLOPs；$N_1$ 包含所有有梯度的参数（前向 + 反向），$N_2$ 是只前向的循环参数（只算前向的 2 倍）。训练 FLOPs 记为 $(6N_1+2N_2)D$（论文 §3）。直觉是：多循环一次、但不反传时，成本只增加 $2N_2$；因此“80% 前向、20% 反传”的循环模型比完全 6ND 更便宜，但仍比同参数的非循环模型贵。边界是：论文和 `param_counter.py` 都**不把 embedding、lm_head、adapter 与最终 layernorm 计入 $N_1/N_2$**；标准 6ND 也通常排除嵌入，但对“删层后保留大词表”的改造来说，这会高估参数减少的幅度（见 §5.4）。公式也忽略注意力随序列长度的二次项、优化器状态、通信与 kernel 效率；它是模型 FLOPs 的近似，不是墙钟时间。论文在正文把“训练 FLOPs”作为效率轴；本文在 §8 会指出这与“训练时间/能耗”不是同一件事。

有效参数是另一个轴：

$$
N_{\text{eff}}=N_{\text{prelude}}+N_{\text{coda}}+r\,N_{\text{rec}}.
$$

它把重复执行的 recurrent block 按 $r$ 次计入，作为推理 FLOPs 的代理；论文 Figure 26/29/34/37/42/45 用这个轴。它不等于唯一参数，也不包含 embedding/adapter；在 $r=32$ 时，TinyLlama (4,8,4) 的有效参数约 11.6B，而唯一 body 参数只有 0.705B。读图时必须区分“唯一参数”（权重内存）和“有效参数/FLOPs”（测试时计算）。

## 4. 方法

### 4.1 模型手术、层选择与 adapter

论文的“model surgery”不是从头设计一个新架构，而是从已有模型里取层。对一个 22 层的 TinyLlama，$(4,8,4)$ 表示 prelude 取层 0–3、recurrent block 取层 10–17、coda 取层 18–21，删掉层 4–9；对 16 层的 Llama-3.2-1B 与 OLMo-2-1B，$(4,6,4)$ 取 0–3、6–11、12–15，删掉层 4–5。论文的 Figure 11 比较了不同的层选择，Figure 12 与 ShortGPT 剪枝比较，Figure 13/15 比较不同 $(p,r,c)$ 形状；我们会在 §5.8 逐张解释。这里先给结论：作者的报告是“prelude 用早期层、recurrent block 与 coda 用后期层”最好；Figure 15 进一步显示 coda 不能省，$(1,14,1)$ 优于 $(1,15,0)$，而 $(4,8,4)$ 在 FLOPs—准确率上优于 $(0,16,0)$ 等形状。

一个容易忽略的细节是：**转成循环模型后新增的 adapter 是随机初始化的，不是从原模型复制的**。公开转换脚本只映射 embedding、lm_head、prelude、core_block、coda 的权重；`AutoModelForCausalLM.from_config` 创建的 adapter 与最终 layernorm 保留默认初始化。因此“从预训练权重初始化”并不等于“转换后立刻等价于父模型”：转换会删层、加一个新 adapter，初始损失会先变差，再通过继续训练恢复。这解释了 Figure 2 左图为什么 Llama 初始化曲线一开始并不占优；论文的 v1 caption 曾写 “Although starting higher”，camera-ready 的 caption 删掉了这句，但实验上的“新 adapter 需要训练”仍然存在。论文没有单独消融 adapter 的初始化（零初始化、单位初始化、随机初始化）或 adapter 的秩/形状；Figure 13 只比较线性 adapter 与加法 adapter，两者最终准确率接近。

### 4.2 优化器、数据与评估协议

优化器方面，论文在 Appendix D.4.1（Figure 23）比较 Muon 与 AdamW/AdamW*。结论是：在循环模型上 Muon 更稳定、损失更低，AdamW 在某个学习率下出现尖峰并变成 NaN；在非循环 TinyLlama 上差异较小。主 retrofit 实验使用 Muon（学习率 0.001），AdamW 学习率 5e-5；权重衰减 $10^{-4}$，梯度裁剪 1，microbatch 8。论文的默认全局 batch 是 1024（8 节点 × 4 张 MI300A）；§4.1 与 Appendix D.1 的初始化/层手术实验用 4096 的全局 batch（64 节点），§4.2 与 Appendix D.3 的课程实验用 512（1 节点）。这里有一个代码与正文的待核对点：公开的 `shells/llama.sh` 中，Figure 2（初始化）与 Figure 3（课程）的示例命令**没有**打开 `--muon.use_muon=true`，因此按默认会走 AdamW；主 retrofit 的 `shells/tinyllama.sh`、`shells/olmo.sh`、`shells/llama.sh` 都显式用了 Muon。论文只说“in subsequent experiments, we optimize all models with Muon”；如果公开示例命令就是论文的实际运行配置，那么初始化和课程消融与主 retrofit 使用了不同优化器。这个差异不影响“muon 在主 retrofit 上可用”的结论，但会影响“初始化/课程消融是否也在 Muon 下成立”的读法，建议作者补一张优化器 × 实验的对照表。

数据与评估方面：主 retrofit 用约 50B token 的 Nemotron-CC-Math-v1-4plus（论文写 approximately 50 billion；按 50k 步 × 全局 batch 1024 × 1024 上下文计算约 52.4B token）。数据课程用 FineWeb-Edu + Nemotron-Pretraining-SFT-v1-General + Nemotron-Pretraining-SFT-v1-Math 的均匀混合；单阶段为 26B，两阶段为 26B FineWeb-Edu + 26B 混合，合计 52B。作者还移除了 Nemotron-Pretraining-SFT 中由 RL 推理模型生成的行与 user–assistant 标签。评估上，GSM8K 使用 1-shot CoT（提示中加入 “Let's think step by step.”）与 flexible extract；MATH 使用 Minerva 判分与 Math-Verify；Arc-E/Arc-C/HellaSwag/Winogrande/MMLU/PIQA/OBQA 为零样本；`lm_eval` 的 `add_bos_token=True`、`dtype=float32`、数学任务 `max_length=1024`。这些口径与 Table 3–5 的 HF 父模型“step 0”行对应；注意父模型行的低 GSM8K 分数不是模型完全不会数学，而是零样本/无 CoT 提示的口径不同。

### 4.3 组件级设计动机与具体问题映射

下表是索引；表后的段落解释每个设计在什么场景下解决什么问题、代价是什么、证据支持到什么程度。

| 设计项 | 论文是否明确说明动机 | 目标问题 | 因果机制 | 代价/替代 | 证据状态 |
|---|---|---|---|---|---|
| 删中间层，保留 prelude/recurrent/coda | 是（§3、Figure 11/15） | 全层循环的每 token FLOPs 太高；希望保留预训练的低层/高层功能 | 早期层提供输入特征，后期层做细化，coda 负责读出；删中间层减少每步计算 | 删层造成分布偏移；需要愈合；$(6,10,6)$ 准确率更高但 FLOPs 更大 | 支持：Figure 11/12/15；主要为损失/准确率，无理论证明 |
| 输入注入 + 线性 adapter | 是（§3、Figure 1） | 纯循环会丢失 prelude 条件；每次循环需要看到输入 | 每个循环步把 $e$ 与 $s_i$ 拼接，adapter 压回 $h$；让循环块同时看到输入和当前状态 | adapter 随机初始化；增加 $2h^2$ 参数（约 8.4M）；没有 adapter 初始化消融 | 机制支持：Figure 15 的 $(1,14,1)$ vs $(1,15,0)$ 支持 coda；输入注入本身没有“去掉注入”的对照 |
| $s_0\sim\mathcal N(0,\sigma^2)$ | 是（§3） | 让模型见过不同初始状态，避免对单一初始化过拟合 | 每次前向随机初始状态；训练时是分布的一部分 | 推理也有随机性；论文没有报告方差 | 机制支持；评估方差未报告 |
| Poisson-Lognormal 循环采样 | 是（§3） | 训练时固定深度会让模型只适配该深度；需要覆盖测试时深度 | 训练时抽不同 $r$，模型学会在多个深度工作；均值是 train recurrence | 训练前向成本随均值增长；与 Exponential 的对比只在 Appendix Figure 22 | 支持：Figure 22（GSM8K 更好，MATH 差异小）；主结果用 Poisson-Lognormal |
| 截断反传（最多 8 步） | 是（§3） | 深循环的完整 BPTT 显存/时间太高 | 只回传最近 8 次；更早循环只前向；prelude 通过 skip connection 得梯度 | 没有完整 BPTT 对照；长循环信用分配受限 | 机制支持；代码/训练实现确认 `mean_backprop_depth=8` |
| 循环课程（linear / 1-sqrt） | 是（§4.2、Figure 3/17/20） | 训练早期就让模型跑满深度，前向成本高；希望用更少 FLOPs 达到同样损失 | 早期低深度、后期升到目标；1-sqrt 早期更慢，总循环次数更少 | 课程长度/形状需要调；主实验用 1-sqrt 75%，Figure 3 用 linear 32，设置不同 | 支持：Figure 3/17/20；下游任务只覆盖部分配置 |
| Muon 优化器 | 是（Appendix D.4.1） | AdamW 在循环模型上出现损失尖峰/NaN | Muon 的更新更稳定，降低循环训练的爆炸风险 | 学习率不同（5e-5 vs 0.001）；没有系统 sweep；初始化/课程消融可能用 AdamW | 支持：Figure 23；单一模型/学习率，归因受限 |
| Healing 数据课程 | 是（§4.4、Figure 7） | 删层后分布偏移，直接在任务数据上训练会掉通用能力 | 先用 FineWeb-Edu 恢复语言建模，再切到高质量混合数据 | 两阶段 52B vs 单阶段 26B，额外 token 混杂；没有 token-matched 对照 | 部分支持：Figure 7/Table 1；因果归因不干净 |
| 推理时用 `num_steps` 换深度 | 是（§4、Figure 4/5） | 测试时需要可调的算力旋钮 | 用更多循环步提高准确率；有效参数/FLOPs 随 $r$ 增长 | 没有自适应早退；推理随机 $s_0$；KV cache 随深度增长；墙钟未测 | 支持：Figure 4/5/26 等；仅到训练深度附近，增益递减 |

**prelude/recurrent/coda 与层选择。** 标准 Transformer 的深度是独立层数；删层会直接改变模型形状。论文把“深度”拆成三个角色：prelude 把 token 变成适合循环的输入，recurrent block 在共享权重下反复细化，coda 把循环状态映射回词汇分布。Figure 15 的 $(1,14,1)$ 与 $(1,15,0)$ 只差 coda 的一层，前者更好；$(4,8,4)$ 与 $(0,16,0)$ 都有 16 个唯一层，但前者把层分成 prelude/recurrent/coda，FLOPs—准确率明显更好。由此可以推断（**评审推断**，论文只给了实验现象）：coda 的作用是给循环状态一个专门的读出变换，缺少它时最终状态要直接驱动 LM head，可能更难对齐；prelude 则给每次循环提供输入条件。这个设计不是“层越多越好”：$(6,10,6)$ 保留全部 22 层，准确率更高，但每 token FLOPs 也更大（Figure 13）；$(4,8,4)$ 是效率折中，不是准确率最优。论文没有给出“为什么是 4/8/4 而不是其他划分”的理论；Figure 15 的 5 个形状是经验搜索的一部分。

**输入注入与 adapter。** 如果 recurrent block 只接收 $s_{i-1}$，多次循环后 prelude 的信息可能被稀释；把 $e$ 与 $s_i$ 拼接到每个循环步，让模型在每次迭代都重新看到输入。线性 adapter 把 $2h$ 压回 $h$，参数量约 $2h^2=8.4M$（$h=2048$），相对于 0.7B body 约 1.2%。代价是新增参数需要训练；转换脚本把 adapter 随机初始化，因此“预训练初始化”不是零成本复制。论文没有做“无 adapter/加法 adapter/线性 adapter”的完整初始化消融；Figure 13 的 “Add” 变体只说明加法 adapter 的最终准确率与线性 adapter 接近。

**$s_0$ 的随机性与推理。** 论文把 $s_0$ 定义为高斯分布，训练时每次前向采样；这能让模型对初始状态鲁棒。但 HF 的 `initialize_state` 在推理时也采样，`test_time_noise=0` 只是不做循环内噪声；这意味着同一输入在相同 `num_steps` 下也可能得到不同输出。论文的基准表没有报告多次运行的均值/方差，也没有固定 `s_0` 的选项；如果读者用 HF 模型复现，应该显式固定 `torch` 种子或多次采样后报告区间。这个随机性是“设计的一部分”，但“基准分数是否稳定”是一个没有回答的问题。

**采样与截断反传。** Poisson-Lognormal 让训练覆盖多个深度；截断反传把训练成本控制在最近 8 次循环。两者配合才能在 32 步均值下训练而不爆显存。代价是模型没有通过完整 BPTT 学习“早期循环如何影响最终输出”；论文只用 prelude 的 skip connection 论证梯度仍能到达输入侧，但没有做“完整 BPTT”或“不同截断深度”的对照。Figure 22 比较了 Poisson-Lognormal 与 Exponential：GSM8K 上 Poisson-Lognormal 更好，MATH 上差异很小；这说明分布选择有影响，但不是主结果的唯一关键。

**循环课程。** 训练早期如果一直用满均值 32，前向成本很高；课程让模型先在低深度学习、再逐步升到目标。Figure 17 显示 1-sqrt 的总循环次数比 linear 少（50,523 vs 34,202），Figure 20 显示两者在 FLOPs 轴上接近；Figure 21 进一步显示更激进的课程在随机初始化下也能更快降低损失。代价是课程长度/形状需要调；论文主实验用 75% 1-sqrt、目标均值 4，而 Figure 3 用 linear 到 32，二者不是一个设置。Figure 18/19 还说明“调度最大反传深度”与“调度循环均值”不是一回事：前者更省 FLOPs 但按步数更差。

**Muon。** 循环模型的前向/反传会多次经过同一组层，AdamW 在固定学习率下出现尖峰；Muon 的更新在论文的 TinyLlama 设置上更稳定。代价是不同优化器的学习率不同（AdamW $5\times10^{-5}$，Muon $10^{-3}$），因此“Muon 更好”不是严格的同学习率比较；论文没有给 AdamW 的学习率 sweep。主 retrofit 用 Muon；初始化/课程的示例命令可能仍用 AdamW（见 §4.2 的代码核对），这是读具体实验时要注意的。

**数据课程。** 删层后的循环模型先看 FineWeb-Edu 恢复语言建模，再看 FineWeb-Edu + Nemotron-SFT-General + Nemotron-SFT-Math 的混合；这个顺序与“先通用、后高质量/任务”的常见做法一致。Figure 7 显示两阶段循环模型在 Arc-C 上比单阶段高 5 个百分点，而非循环模型在两阶段间差异很小；作者据此认为 healing 有效。代价是两阶段模型多看了 26B token（52B vs 26B），所以“healing 的顺序”与“额外数据”混在一起；论文没有 token-matched 的单阶段 52B 对照。本文在 §5.5 会把这一点作为主要证据边界。

**测试时深度。** `num_steps` 让用户选择测试循环数；这是论文的“算力旋钮”。但它不是学习到的自适应早退：HF 模型没有退出门，`generate` 的固定 `num_steps` 是全局的；论文在讨论里把“native adaptivity”列为未来工作。代价是：更多循环增加推理 FLOPs 和（按公开实现的）KV cache；收益在训练深度附近最好，超过训练均值后通常递减；不同训练循环数的模型对测试深度的响应不同（Figure 4/5 右图）。

### 4.4 容易混淆的点

1. **唯一参数与有效参数不是一回事。** 1B 模型的唯一参数约 1B，但循环 32 次的有效参数是 11.6B；论文的“parameter efficient”指唯一参数/权重内存，不是每 token 计算。
2. **训练循环均值与推理 `num_steps` 不是一回事。** “train recurrence = 4”是 Poisson-Lognormal 的均值，实际每步循环次数随机；推理的 `num_steps` 是固定深度。把两者都叫“4”会误以为训练时每个样本都跑 4 步。
3. **删层后的模型不是父模型的等价函数。** 删了中间层、加了随机 adapter；初始损失会变差，需要继续训练。Figure 2 的“预训练初始化优于随机初始化”是在这个不等价的前提下说的。
4. **参数减少不等于每 token 计算减少。** 1B 唯一参数循环 4 次，每 token 约做 96 层评估（Llama 14 层 + 额外循环）或更多；训练/推理 FLOPs 仍随循环增长。
5. **“没有早退”不是“没有测试时计算”。** 训练时采样可变深度，推理时用固定 `num_steps` 也能做深度缩放；但 HF 没有学习到的 per-token 早退，别把 `generate` 里的自适应/连续计算代码当成论文已验证的功能。
6. **5% 是 5 个百分点，不是相对 5%。** Figure 7/Table 1 的 Arc-C 37.7 vs 32.7 = +5.0 个百分点；MMLU 44.8 vs 31.4 = +13.4 个百分点；GSM8K 51.2 vs 42.08 = +9.1 个百分点。论文的“5%”“over 12%”“10%”应按百分点读，或至少说明是绝对差。
7. **Table 2 的 “Random” 与 Figure 2 的 “Random” 不是同一个东西。** Table 2 的 Random 行全是机会水平、没有 test recurrence，它更像未训练的随机模型；Figure 2 的 Random 是训练了 120B token 的 Takase 初始化模型（对应 Table 2 的 Takase init 行）。论文没有在 Table 2 里把“未训练随机”标出来，读者很容易把两者混为一谈。
8. **camera-ready 与 v1 的图表编号不同。** 本文按 camera-ready；如果读者对照 arXiv v1，Figure 2/3/4... 的编号会错位，且 camera-ready 的 15/16/21/22/48/49 是新增的。引用时请注明版本。


## 5. 实验与证据

### 5.1 实验设置与比较口径

主 retrofit 实验在三个 1B 级模型上做：TinyLlama-1.1B-intermediate-step-1431k-3T（22 层，Llama-2 词表）、Llama-3.2-1B（16 层，Llama-3 词表）与 OLMo-2-0425-1B（16 层，QK-norm/post-norm）。三者都用约 50B token 的 Nemotron-CC-Math-v1-4plus，训练 50k 步、全局 batch 1024、上下文 1024；TinyLlama 的 $(4,8,4)$ 删掉 6 层，Llama/OLMo 的 $(4,6,4)$ 删掉 2 层。每个模型训练 train recurrence = 4/8/16/32 四种版本，评测时再扫 test recurrence = 1/2/4/8/16/32。Table 3–5 报告最终 checkpoint 的所有组合；Figure 4/5/6 与 Figure 24/25/32/33/40/41 是曲线汇总。

比较口径有三个轴，不能混：

1. **训练 token 数**：同一条曲线的两端对应相同 token 数（论文 §4.3 明确说：For each recurrent model we visualize the accuracy using the test recurrence equal to the mean training recurrence；the end of each line corresponds to the exact same number of tokens seen）。循环模型每 token 多花 FLOPs，所以同样的 token 数下，循环模型的点会在 FLOPs 轴更靠右。
2. **训练 FLOPs**：Figure 4/5 左图用 $(6N_1+2N_2)D$ 计算；在这个口径下，循环模型的曲线可以落在非循环基线的高处。Figure 3 的课程消融也用 FLOPs。
3. **测试时 FLOPs/有效参数**：Figure 4/5 右图用 test recurrence；Figure 26/29/34/37/42/45 用 effective parameters（$N_{\text{pre}}+N_{\text{coda}}+rN_{\text{rec}}$）作为推理 FLOPs 的代理。测试时 FLOPs 随 `num_steps` 增长，和训练成本是两回事。

评估上，GSM8K 1-shot CoT + flexible extract，MATH Minerva + Math-Verify，其余零样本；lm_eval 使用 float32、add_bos_token、数学任务 max_length=1024。论文没有报告训练种子、重复次数或置信区间；Figure 的表/曲线是单次训练的结果，`lm_eval` 的 stderr（我们在绘图数据中看到 GSM8K 约 1.3–1.4、MATH 约 0.5–0.6、MMLU 约 0.4）不是训练方差。对 1–3 个点的差异，应谨慎；对 10 个点以上的差异，方向更可信。

### 5.2 预训练初始化 vs 随机初始化

![Figure 2：预训练 Llama 初始化与随机初始化的损失/准确率对比](../assets/papers/retrofitted-recurrence/fig2-pretrained-vs-random-init-caption.png)

Figure 2 是 $(2,4,2)$ Llama-3.2-1B 改造模型的 120B token 长跑。左图：Llama 初始化（蓝）与随机初始化（橙，Takase scalable init）的损失；右图：HellaSwag 零样本准确率随训练步、不同测试循环深度的变化。读法是：在相同的 120B token 预算下，预训练初始化在损失和 HellaSwag 上更快、更高；到 1000 步时 Llama 初始化已经能用循环提高准确率，随机初始化还接近随机。结论是：**从预训练 Llama 权重初始化在损失和基准准确率上显著优于随机初始化**。这不是“预训练模型不用训练”，而是“同样训练预算下，复用已有层比从随机权重学更快”。

![Table 2：随机初始化 vs Takase init vs Llama init 的全基准准确率](../assets/papers/retrofitted-recurrence/table2-random-init-benchmarks-caption.png)

Table 2 在 28,000 步给出全基准。这里有一个命名陷阱：第一行 `Random` 的七个数字全是机会水平（25/25/25/50/25/50/25），没有 `Test Recurrence` 列，也没有训练循环深度；按数值和结构，最合理的解释是它是**未训练**的随机参考。真正训练了 120B token 的随机初始化是 `Takase init` 行（例如 rec 32：Arc-E 56.1、Arc-C 29.5、HS 48.3、MMLU 25.0），而 `Llama init` 行在同样深度更高（60.4/35.0/55.6/25.3）。论文的 caption 说 “We evaluate our models trained for 120 billion tokens”，但没有明确说明 `Random` 行是未训练基线；同一词 `Random` 在 Figure 2 里指训练过的 Takase init 模型。这个命名不一致会让读者误以为“训练 120B 后随机初始化仍是机会水平”，或者把 Table 2 的 Random 行当成训练后的结果。更稳妥的读法：**Figure 2 的 Random 对应 Table 2 的 Takase init；Table 2 的 Random 行没有训练循环列、数值为机会水平，最可能是未训练参考，但论文没有显式标注。**

![Figure 8：120B token 长跑的对数线性外推与 950B 交点](../assets/papers/retrofitted-recurrence/fig8-long-run-extrapolation-caption.png)

Figure 8 把 Figure 2 的两条损失曲线在对数—对数空间外推，交点标在 `Step=227190.0, Loss=2.36, Toks=952,904,116,832`（约 953B token）。论文正文说“it would take at least approximately 950 billion tokens”，并提醒“this is more than likely an underestimate as the curves are not perfectly log-linear”。读法要区分两层：在 120B token 内，预训练初始化明显更好；**953B 是外推，不是测到的收敛点**。外推面积是当前预算的约 8 倍，且对数—对数线性假设在曲线仍有曲率时可能偏乐观；随机初始化模型在更久训练后可能缩小差距。论文的“至少 950B”是 hedged 的结论，不能当成“随机初始化永远追不上”的证明。

![Figure 9：额外 12B token cooldown 的损失曲线](../assets/papers/retrofitted-recurrence/fig9-long-run-cooldown-caption.png)

Figure 9 在 120B token 后继续做 12B token 的 learning-rate cooldown（总 132B），看初始化差距是否在退火后消失。曲线显示预训练初始化的损失仍低于随机初始化；cooldown 让两者都下降，但没有反转排序。这个实验补强了“120B 的差距不是学习率没退火造成的”这一解释；它仍然只看一个架构 $(2,4,2)$、一个数据分布 FineWeb-Edu、一个随机初始化方案。

![Figure 10：随机初始化下 embedding scale 的消融](../assets/papers/retrofitted-recurrence/fig10-embedding-scale-ablation-caption.png)

Figure 10 比较随机初始化时两种 `emb_scale`（本文/Huginn-0125 的 scale vs Geiping et al. 调整后的 scale）。两条损失曲线几乎重合，说明 embedding scale 不是随机初始化慢的主要原因。这个消融回应了“是不是随机初始化方案没调好”的质疑；它不等于调了所有随机初始化超参（学习率、warmup、初始化方差），因此“随机初始化不如预训练”仍是在论文选定配方下的结论。

### 5.3 循环课程

![Figure 3：调度循环均值：按步数与按 FLOPs 的验证损失](../assets/papers/retrofitted-recurrence/fig3-recurrence-curriculum-caption.png)

Figure 3 在 $(2,4,2)$ Llama 初始化上训练 mean recurrence 最高 32 的模型，比较线性课程（0 步/6250 步内从 1 升到 32）与不调度（始终 32）。左图横轴是训练步（数据），右图横轴是 FLOPs；不同线型是测试循环深度 2/4/16。读法是：在相同步数下，调度模型的验证损失略低（左侧小幅）；在相同 FLOPs 下，调度模型的验证损失明显更低（右侧大幅）。作者把这一结果概括为：**线性调度循环均值在步数与 FLOPs 两个口径上都降低了验证损失**；也就是说，使用循环课程在不牺牲最终性能的情况下降低训练计算成本。这里的“降低”是训练损失/验证损失，不是下游准确率；Figure 3 没有给出 GSM8K/MATH 的最终结果，且目标深度 32 与主实验的 4 不同。

![Figure 17：linear 与 1-sqrt 循环课程的均值轨迹](../assets/papers/retrofitted-recurrence/fig17-curriculum-schedules-caption.png)

Figure 17 把课程画成“台阶”：3125 步 warmup、6250 步总时长、目标均值 32；蓝色 linear 在前半段均匀上升，黄色 1-sqrt 在早期上升更慢、后期更快。图例给出总循环次数：linear 50,523，1-sqrt 34,202；1-sqrt 少约 32% 的循环调用。公式中的 $T$ 是 warmup 步数，$d$ 是目标均值。这个图回答“为什么选 1-sqrt”：在同样目标深度下，它更省前向；代价是早期模型看到的深度更低，需要验证最终性能不下降。

![Figure 18：更多课程长度与测试循环深度的验证损失](../assets/papers/retrofitted-recurrence/fig18-curriculum-length-ablation-caption.png)

Figure 18 是 Figure 3 的扩展：更多课程长度与更多测试循环深度。结论与 Figure 3 一致：调度在 FLOPs 轴上有效；不同长度/测试深度的曲线形状有差异，但方向一致。读完 Figure 3 与 Figure 18 应记住：课程的收益主要是“训练 FLOPs”，不是“测试时少算”；测试时的 `num_steps` 仍由用户选择。

![Figure 19：调度最大反传深度 vs 调度循环均值的验证损失](../assets/papers/retrofitted-recurrence/fig19-backprop-depth-schedule-caption.png)

Figure 19 比较“调度最大反传深度”（scheduling maximum backpropagation depth）与“调度循环均值”。前者改变的是梯度回传的 horizon，后者改变的是前向循环次数；论文的结论是：调度最大反传深度在 FLOPs 上有效，但按步数更差，因此不如调度均值。这个对比很重要：它把“省前向”和“省反传”分开，说明论文选择 Poisson-Lognormal 均值课程不是随意的。代价是两者都没有在最终下游任务上给出完整对照；Figure 19 是验证损失。

![Figure 20：1-sqrt 与 linear 课程在 FLOPs 轴上的对比](../assets/papers/retrofitted-recurrence/fig20-sqrt-vs-linear-curriculum-caption.png)

Figure 20 在 TinyLlama $(4,8,4)$ 上比较 100% linear、75% linear、75% 1-sqrt 三种课程（目标均值 4）在 GSM8K/MATH 上的 FLOPs—准确率。结论是三种课程在 FLOPs 轴上差别不大；论文选择 75% 1-sqrt 是因为它在 FLOPs 上有效，同时有 25% 的训练时间在最大均值上。Figure 19 的最终点（我们在绘图数据中核对过）大约是：100% linear GSM8K 39.5/MATH 26.9，75% linear 40.3/25.7，75% 1-sqrt 38.0/25.9；差异在评估噪声量级，不能据此说 1-sqrt 在所有任务上更好。这个图支持“课程形状不是主结果的唯一决定因素”，而不是“1-sqrt 严格优于 linear”。

![Figure 21：随机初始化下更激进课程的学习曲线](../assets/papers/retrofitted-recurrence/fig21-aggressive-curricula-caption.png)

Figure 21 把课程实验移到随机初始化 $(2,4,2)$、训练/测试 4 次循环：更激进（更大）或 1-sqrt 的课程在 FLOPs 上更快降低验证损失。这个结果支持“课程调度在随机初始化下也有效”，但它与主实验（预训练初始化、目标 4、50B math）不是同一设置；不能把 Figure 21 的结论直接当成主模型的证据。它更适合回答“如果要从头训练循环模型，课程是否仍然有用”：答案是，在 1B/小规模上看起来有用。

![Figure 22：Poisson-Lognormal 与 Exponential 循环分布的对比](../assets/papers/retrofitted-recurrence/fig22-distribution-choice-caption.png)

Figure 22 在 25B token、train/test recurrence 4 的 OLMo 上比较 Poisson-Lognormal 与 Exponential 循环分布。GSM8K 上 Poisson-Lognormal 更好；MATH 上两者差异很小。论文使用 Poisson-Lognormal 主要是延续 Huginn 的配方；这个消融说明分布选择有影响，但不是所有任务都敏感。由于没有多 seed/置信区间，且只在一个模型/25B token 上比较，这个结果应读作“Poisson-Lognormal 不差”，而不是“Poisson-Lognormal 被证明最优”。

### 5.4 三个模型家族的 retrofit 结果

![Figure 4：TinyLlama 在 GSM8K 上的训练 FLOPs 与推理循环深度曲线](../assets/papers/retrofitted-recurrence/fig4-tinyllama-gsm8k-retrofit-caption.png)

Figure 4 是 TinyLlama $(4,8,4)$ 在 GSM8K 上的主图。左图横轴是训练 FLOPs，曲线是 train recurrence 4（橙）与 16（蓝），绿线是非循环基线；右图横轴是测试循环数，绿线是非循环基线。左图显示：在相同训练 FLOPs 下，循环模型的曲线可以高于非循环基线；右图显示：循环模型在测试循环数 ≥2 时超过非循环基线，但 train rec 4 的模型在 4 步后基本饱和，train rec 16 的模型在 16 步附近更高。注意左图的两条循环曲线结束在不同的 FLOPs（train rec 16 更靠右），因为 16 次循环每 token 更贵；右图的准确率不是在同一个训练预算下比较，而是在同一最终模型上改变测试深度。论文的主张是：**在相同训练 FLOP 预算下，参数更少的循环模型在数学任务上超过非循环父模型**；Figure 4 左图是这句话的直接证据，Table 3/Figure 6 的最终柱状图则是“同 token、更多 FLOPs”的口径，二者不能混读。

![Figure 5：OLMo 在 MATH 上的训练 FLOPs 与推理循环深度曲线](../assets/papers/retrofitted-recurrence/fig5-olmo-math-retrofit-caption.png)

Figure 5 是 OLMo $(4,6,4)$ 在 MATH 上的主图。左图：循环模型（train rec 4/16）在训练 FLOPs 轴上高于非循环绿线；右图：train rec 4 在测试循环 4 后饱和，train rec 16 在 8–32 步接近 0.29，非循环基线约 0.25。MATH 的曲线比 GSM8K 更平缓，循环的增益也更小；论文在正文说“OLMo 在 MATH 上仍能随测试循环提升”，但 Figure 5 右图的提升幅度只有几个百分点。这个图支持“循环是 TEST-TIME 的可调轴”，不支持“更多循环总能带来大幅收益”。

![Figure 6：三个模型家族的最终 GSM8K/MATH 柱状对比](../assets/papers/retrofitted-recurrence/fig6-final-checkpoint-bars-caption.png)

Figure 6 汇总三个家族的最终 checkpoint（test recurrence 32）：TinyLlama 非循环 GSM8K 26.6、MATH 24.0；train rec 32 为 45.0/27.1；Llama 非循环 37.1/27.4，train rec 32 为 49.4/31.5；OLMo 非循环 35.3/25.1，train rec 32 为 51.6/29.3。柱状图支持“循环模型在 GSM8K/MATH 上高于非循环”，但要注意：柱子都用 test recurrence 32，循环模型每 token 的计算/有效参数远高于非循环；而且 TinyLlama 的 MATH 在 train rec 16（29.0）高于 train rec 32（27.1），不是单调。论文没有在柱状图上画误差条；Table 3–5 给出每个 train/test 组合的完整数值，读具体差异应回到表格。

![Table 3：TinyLlama 全训练循环数/推理循环数的最终准确率](../assets/papers/retrofitted-recurrence/table3-tinyllama-all-evals-caption.png)

Table 3 是 TinyLlama 的完整表。可读出的关键规律是：(a) 测试循环 1 时，train rec 4 的 GSM8K 17.6、train rec 32 的 5.6，说明模型在低测试深度下不适配；高 train rec 的模型更依赖高测试深度。(b) 随测试循环增加，GSM8K/MATH 通常上升，但在训练均值附近饱和；train rec 4 在测试 4 后 GSM8K 37.9，train rec 16 在测试 32 为 43.7，train rec 32 在测试 32 为 45.0。(c) 通用基准（Arc-E/Arc-C/HellaSwag/MMLU）在不同 train/test 组合上变化较小，说明数学数据的继续训练对这些基准的影响有限。表的最后两行是 HF 父模型（55.7/31.0/59.1/58.9/25.4/73.0/35.0/1.6/2.3）与非循环基线（57.5/34.9/45.3/55.8/33.4/68.8/32.8/26.6/24.0）；HF 行的低 GSM8K/MATH 主要是零样本/无 CoT 口径，不是模型不会数学。

![Table 4：OLMo 全训练循环数/推理循环数的最终准确率](../assets/papers/retrofitted-recurrence/table4-olmo-all-evals-caption.png)

Table 4 是 OLMo 的完整表。OLMo 的 train rec 32 在 test rec 32 的 GSM8K 51.6/MATH 29.3，显著高于非循环的 35.3/25.1；但 train rec 4 的 GSM8K 40.6，说明“训练时循环更多”并不总是更好。MATH 的增益相对小（25.1→29.3），GSM8K 的增益大。Table 4 也包含 HF OLMo 的零样本行；其 MMLU 24.6/GSM8K 3.6 等与训练后的非循环基线差异大，主要是评估协议不同。

![Table 5：Llama 全训练循环数/推理循环数的最终准确率](../assets/papers/retrofitted-recurrence/table5-llama-all-evals-caption.png)

Table 5 是 Llama 的完整表。train rec 32/test 32 的 GSM8K 49.4/MATH 31.5 vs 非循环 37.1/27.4；train rec 4/test 32 的 GSM8K 40.0/MATH 28.9。Llama 的 MATH 随训练循环增加更单调（train rec 4→32: 28.9→31.5），但与 OLMo 一样，测试循环 1 时高 train rec 模型几乎不能用（train rec 32 GSM8K 6.4）。这些表是论文“test recurrence 是测试时旋钮、train recurrence 是训练时预算旋钮”的直接数据；两个旋钮不是独立的：训练时见过的深度决定测试时哪种深度可用。

![Figure 24：TinyLlama GSM8K 全训练循环数/推理循环数的 FLOPs 曲线](../assets/papers/retrofitted-recurrence/fig24-tinyllama-gsm8k-all-caption.png)

![Figure 25：TinyLlama MATH 全训练循环数/推理循环数的 FLOPs 曲线](../assets/papers/retrofitted-recurrence/fig25-tinyllama-math-all-caption.png)

Figure 24/25 是 TinyLlama 的全量训练循环数图（包含 train rec 4/8/16/32）。左图的 FLOPs 轴显示：train rec 32 的曲线需要更多训练 FLOPs，最终 GSM8K 也更高；train rec 4 的曲线更靠左，最终 GSM8K 低一些。右图显示：train rec 4 在测试 4 步饱和，train rec 32 在测试 8–32 步更高。这两张图与 Table 3 一致，是“训练预算—测试深度”二维折中的可视化。它们也说明论文的主图 Figure 4 只选了 train rec 4/16，少看了 train rec 8/32 的中间情况；完整表在 Table 3。

![Figure 26：TinyLlama GSM8K 在有效参数（推理 FLOPs）轴上的对比](../assets/papers/retrofitted-recurrence/fig26-tinyllama-gsm8k-effective-params-caption.png)

![Figure 29：TinyLlama MATH 在有效参数（推理 FLOPs）轴上的对比](../assets/papers/retrofitted-recurrence/fig29-tinyllama-math-effective-params-caption.png)

Figure 26/29 把测试时准确率换成 effective parameters 轴（推理 FLOPs 的代理）。横轴是 $N_{\text{pre}}+N_{\text{coda}}+rN_{\text{rec}}$；非循环模型是一个点（约 0.97B），循环模型是多个点（test rec 1/2/4/8/16/32）。读法是：在同样的有效参数（测试时 FLOPs）下，循环模型在约 1.7B 以上可以高于非循环点；在 0.7–1.0B 附近，循环模型的低测试深度可能低于非循环。论文说“competitive on a per-FLOP basis”，不是“在所有 FLOPs 上都占优”。Figure 26 的 GSM8K 中，test rec 4 的循环模型在约 1.76B 有效参数达到约 0.38，非循环在 0.97B 约 0.27；Figure 29 的 MATH 中，循环点在约 1.7B 达到约 0.26，非循环约 0.24。这里的“有效参数”不含 embedding/adapter；在真实推理内存/延迟里，KV cache 和 batch 也会影响这个轴（见 §8.2）。

![Figure 32：OLMo GSM8K 全训练循环数/推理循环数的 FLOPs 曲线](../assets/papers/retrofitted-recurrence/fig32-olmo-gsm8k-all-caption.png)

![Figure 33：OLMo MATH 全训练循环数/推理循环数的 FLOPs 曲线](../assets/papers/retrofitted-recurrence/fig33-olmo-math-all-caption.png)

Figure 32/33 是 OLMo 的全量曲线。OLMo 的 GSM8K 在 train rec 32 最高，MATH 在 train rec 32/test 32 约 29.3；train rec 4 的曲线在测试 4 后饱和。与 TinyLlama 类似，高 train rec 的模型在低测试深度表现差（Table 4 的 test rec 1 行），说明“测试时能少算”和“测试时能多算”是一个训练分布匹配问题。OLMo 的 GSM8K/MATH 绝对分数高于 TinyLlama，论文把这归因于“更强的预训练权重”；这个比较同时改变了模型家族、分词器、预训练数据与层形状，不能单独归因于“权重更强”。

![Figure 34：OLMo GSM8K 在有效参数（推理 FLOPs）轴上的对比](../assets/papers/retrofitted-recurrence/fig34-olmo-gsm8k-effective-params-caption.png)

![Figure 37：OLMo MATH 在有效参数（推理 FLOPs）轴上的对比](../assets/papers/retrofitted-recurrence/fig37-olmo-math-effective-params-caption.png)

Figure 34/37 是 OLMo 的有效参数轴。OLMo 的 embedding 更大（411M）、隐含维度/头数不同，有效参数轴的数值与 TinyLlama 不可直接相加；但图内比较的是同一模型家族的循环 vs 非循环。与 TinyLlama 一样，循环点在足够的测试深度下高于非循环单点；在低测试深度/低有效参数下可能低于非循环。

![Figure 40：Llama GSM8K 全训练循环数/推理循环数的 FLOPs 曲线](../assets/papers/retrofitted-recurrence/fig40-llama-gsm8k-all-caption.png)

![Figure 41：Llama MATH 全训练循环数/推理循环数的 FLOPs 曲线](../assets/papers/retrofitted-recurrence/fig41-llama-math-all-caption.png)

Figure 40/41 是 Llama 的全量曲线。Llama 的 train rec 32 在 GSM8K 49.4、MATH 31.5；train rec 4 在 GSM8K 40.0、MATH 28.9。MATH 的曲线随测试深度上升得更明显，GSM8K 在 train rec 4 上 4 步后饱和。Llama-3.2-1B 的预训练是被剪枝+蒸馏的 Llama-3.1-8B/70B（论文 §3 说 9T token 的 logit distillation），TinyLlama 是从随机初始化 3T token 的 next-token 训练；这两个“1B”模型的预训练历史和分词器都不同，论文在 §2 也强调它们是不同模型。跨家族的“Llama 比 TinyLlama 好”不应读成“架构更强”，因为数据/蒸馏/词表都不同。

![Figure 42：Llama GSM8K 在有效参数（推理 FLOPs）轴上的对比](../assets/papers/retrofitted-recurrence/fig42-llama-gsm8k-effective-params-caption.png)

![Figure 45：Llama MATH 在有效参数（推理 FLOPs）轴上的对比](../assets/papers/retrofitted-recurrence/fig45-llama-math-effective-params-caption.png)

Figure 42/45 是 Llama 的有效参数轴。结论与前两个家族一致：循环模型在足够测试深度下是有效参数轴上的竞争者；在低深度/低有效参数下不一定优于非循环。读这些图时要记住：effective parameters 是推理 FLOPs 的代理，不含 KV cache、batch、kernel 效率；它不能证明“服务更快”或“显存更省”。

### 5.5 数据课程与 Huginn 比较

![Figure 7：数据课程（单阶段 vs 两阶段）在 Arc-C 上的效果](../assets/papers/retrofitted-recurrence/fig7-data-curriculum-arc-caption.png)

Figure 7 是数据课程的关键图。单阶段：26B token 的 FineWeb-Edu/Nemotron-SFT-General/Nemotron-SFT-Math 均匀混合；两阶段：先 26B FineWeb-Edu（healing），再同样的 26B 混合，总计 52B。左图显示：非循环模型的单阶段/两阶段曲线接近；循环模型的两阶段在 Arc-C 上高于单阶段约 5 个百分点（Figure 7 的 37.7 vs 32.7）。右图显示：两阶段循环模型能通过增加测试循环把 Arc-C 从 31.6（test 1）提高到 37.7（test 32）。作者把这归因于 healing 阶段恢复了删层后的语言建模能力。结论是：**两阶段训练在 Arc-C 上提高 5 个百分点，作者把这归因于 26B token 的 healing 阶段**；Figure 7 与 Table 1 的表显示，这个提升是以数学任务的小幅下降为代价的（单阶段 GSM8K 52.0/MATH 14.5 vs 两阶段 51.2/14.2）。

![Table 1：数据课程主表：单阶段/两阶段在 9 个基准上的准确率](../assets/papers/retrofitted-recurrence/table1-data-curriculum-main-caption.png)

Table 1 是数据课程主表（test 1 与 test 32 两行）。两阶段循环模型在非数学基准上更高（Arc-E 65.2 vs 52.7、Arc-C 37.7 vs 32.7、HS 60.4 vs 58.2、WG 60.5 vs 61.1 略低、MMLU 44.8 vs 39.4、PIQA 73.6 vs 71.4、OBQA 40.0 vs 38.6），数学略低（GSM8K 51.2 vs 52.0、MATH 14.2 vs 14.5）。非循环基线两阶段 vs 单阶段：Arc-C 36.5 vs 35.2、MMLU 44.4 vs 45.1、GSM8K 45.2 vs 46.2、MATH 12.8 vs 14.4；差异不大，但数学在单阶段更高。论文说“the non-recurrent model sees a small increase in accuracy over single phase training”在 Arc-C 上成立，但 MATH 是下降的；读表时要按任务看，不能把“non-recurrent 单/两阶段差不多”当成所有列都相同。

一个**关键混杂**是：两阶段模型合计 52B token，单阶段只有 26B；两阶段的提升可能来自 healing 的顺序，也可能来自额外 26B FineWeb-Edu。论文没有给“单阶段 52B（例如多训练 26B 混合数据）”或“两阶段但总 token 相同（例如各 13B）”的对照；因此“healing 的因果效应”没有被单独识别。Table 1 的另一半——两阶段模型合计 52B token，而单阶段只有 26B；healing 的因果归因与额外 token 混杂——是本文对这项证据的主要保留。**两阶段模型合计 52B token，而单阶段只有 26B；healing 的因果归因与额外 token 混杂**，这不是说 healing 一定无效，而是说现有实验不能把“顺序/分布”从“多看了数据”里分离出来。非循环模型在两阶段也看到 52B，但其通用基准变化很小，这**倾向于**说明额外 token 不是唯一原因；然而非循环模型没有删层，不能作为循环模型 healing 的完美对照。更干净的设计是：在循环模型上比较 26B+26B 两阶段、52B 单阶段、以及交换阶段顺序，并报告相同总 token 下的差异。

![Table 6：数据课程全表（含 Huginn-0125 对比）](../assets/papers/retrofitted-recurrence/table6-data-mix-full-caption.png)

Table 6 是全表，包含 test recurrence 1/2/4/8/16/32 与 Huginn-0125 的已发布分数。TinyLlama 两阶段循环模型在 test 32 的 MMLU 44.8、GSM8K 51.2、MATH 14.2；Huginn 3.5B 的 test 32 为 MMLU 31.4、GSM8K 42.08、MATH 12.58。论文正文说“MMLU score over 12% higher and GSM8K performance 10% higher”；按表格是 +13.4 个百分点（相对 42.7%）与 +9.1 个百分点（相对 21.7%）。这些是**百分点**，不是相对百分比；作者用“%”容易误读。更重要的是，Huginn 行不是在同一评测协议下重跑：表注说 “our context restricted and without chat template evaluations would more than likely decrease performance of Huginn-0125, hence we do not reevaluate the model under our conditions and instead state the best accuracies released”。因此这个比较是“我们的协议下的小模型 vs 对方已发布的最好分数”，不是受控对比；与 Huginn 的比较使用其已发布最好分数，评测协议与上下文不同。它只能说明“这个 0.7B body 的改造模型在这个数据/评测设置下看起来有竞争力”，不能说明“同算力/同数据下超过 Huginn”。Table 6 的 Huginn 行有 3.5B 参数、超过本文 $(4,8,4)$ 的 4 倍；论文的“competitive with much larger”是描述性结论，不是因果结论。

### 5.6 与多数投票的测试时计算比较

![Figure 48：深度循环 vs 静态深度多数投票的 GSM8K 推理 FLOPs 对比](../assets/papers/retrofitted-recurrence/fig48-majority-voting-comparison-caption.png)

Figure 48 是 camera-ready 新增的关键基线：静态深度（非循环）模型用 majority voting 花测试时计算（1/2/4/8/16 个完整答案，温度 0.2），循环模型不加多数投票、只增加 `num_steps`；横轴是 inference FLOPs。左 TinyLlama：静态非循环（粉）约 0.16–0.22；循环模型（不同训练循环数）在低 FLOPs 时有些低于静态，在高 FLOPs 时升到约 0.3–0.33。右 Llama：静态约 0.30–0.36；循环模型在低 FLOPs 时也可低到 0.1–0.2，在高 FLOPs 时到 0.4–0.48。结论是：**多数投票被用作静态深度基线的测试时计算扩展；作者称循环模型以更少测试时计算取得更高准确率**。更准确的读法是：在**高推理 FLOPs 区间**，深度循环的曲线可以超过静态多数投票；在**低 FLOPs 区间**，并非所有循环配置都占优（有些起点低于静态）。论文正文的 “higher accuracy with less test time compute consistently” 比图显示的范围更强；Figure 48 的曲线存在交叉，不能概括为全区间一致。该比较也没有报告墙钟、显存或 batch；它只比较 FLOPs 与 GSM8K 准确率。

![Figure 49：深度循环与静态深度在多数投票下的 GSM8K 对比](../assets/papers/retrofitted-recurrence/fig49-majority-voting-both-caption.png)

Figure 49 让循环模型与静态模型都叠加多数投票（循环模型固定 test recurrence 4）。两条曲线都随投票数增加；循环模型（蓝）在相同 inference FLOPs 下高于静态非循环（橙）。这说明两种测试时计算轴可以叠加，且循环模型在 GSM8K 上仍占优。注意：这里的静态模型与循环模型不是同一父模型——静态是非循环继续预训练，循环是删层/加 adapter 后的循环模型；所以这仍然是“不同模型 + 不同测试时计算策略”的比较，而不是在同一个模型上只改变推理策略。论文把它作为“depth recurrence 是多数投票的竞争性替代”的证据；这个证据是初步的、单任务的（只 GSM8K），但比 v1 没有多数投票要好。

### 5.7 与 Encode-Think-Decode（ETD）的比较

![Figure 16：与 Encode-Think-Decode (ETD) 的 FLOPs—准确率对比](../assets/papers/retrofitted-recurrence/fig16-etd-comparison-caption.png)

Figure 16 是 camera-ready 新增的 ETD 对比。作者在 OLMo 上训练 25B token、4 次循环，比较：(4,6,4) 75% 1-sqrt（本文）、(6,4,6) 75% 1-sqrt（ETD 选层思路的偏移形状）、ETD Baseline（7,4,5）、ETD w/ 75% 1-sqrt、非循环 OLMo。左图 GSM8K：所有循环方法最终约 0.41，作者说彼此在 2 个标准差内；右图 MATH：本文 (4,6,4) 与 (6,4,6) 竞争/高于非循环，ETD 方法按 FLOPs 低于非循环（caption/text 的归纳）。结论是：**ETD 的按训练 FLOPs 比较低于非循环基线，作者认为应用本文优化可以缩小差距**。但这条证据有几个限制：
1. ETD baseline 是作者**重实现**的 (7,4,5) 层划分，不是 Koishekenov et al. 的官方代码；数据/训练配方也不同，不能把差异全部归因于“ETD 的 angular-distance 选层”。
2. (4,6,4)=14 个唯一层，(6,4,6)/(7,4,5)=16 个唯一层；比较同时改变了唯一层数、prelude/coda 形状和选层，不是只换选层的受控消融。
3. 只有一个 OLMo 1B、25B token、train/test recurrence 4 的设置；没有多 seed、没有置信区间，右侧 MATH 的几条曲线很接近；“ETD 的选层策略脆弱”是比实验更强的结论。相对独立的模型/单次 25B token 设置，ETD 对比把形状与选层混在一起（Figure 16）；更准确的结论是“在这个 OLMo 设置下，本文的形状+训练配方在 MATH 的 FLOPs 轴上更好”。
4. 作者在正文说 ETD “underperform the baseline in terms of FLOPs, even with the aid of our training-efficiency optimizations”；caption 的 “underperform” 也比正文更绝对。右图的视觉曲线有交叉/接近，不能支持“ETD 全面低于基线”的强读法。

### 5.8 层手术、层形状与参数计数

![Figure 11：从 Llama-1B 选层的训练损失消融](../assets/papers/retrofitted-recurrence/fig11-layer-selection-caption.png)

Figure 11 在 Llama-1B 上比较不同的 $(2,4,2)$ 层选择，训练 120B token（FineWeb-Edu），用训练损失衡量。被选中的 `[0,1],[10,11,12,13],[14,15]`（青）最低；均匀间隔 `[0,1],[2,5,8,11],[14,15]`（黄）、`[0,1],[4,7,10,13],[14,15]`（蓝）、`[0,1],[2,3,4,5],[14,15]`（橙）更高；`2,4,2 Takase` 随机初始化（紫）最高。结论是：**选层实验把早期层用于 prelude、后期层用于 recurrent block 与 coda**。这个搜索只有 5 个选项、一个模型、一个损失；它不能证明“早期/后期”是唯一最优，但足以说明选层不是无关紧要。注意图中的 `2,4,2 Takase` 是随机初始化的同形状模型，不是另一种选层；把它和选层曲线放在一起会混淆“初始化”与“层选择”。

![Figure 12：与 ShortGPT 剪枝选层的损失对比](../assets/papers/retrofitted-recurrence/fig12-shortgpt-comparison-caption.png)

Figure 12 比较 ShortGPT 的剪枝选层与本文选层：两条循环曲线（`4,8,4 last 8 layers` 与 `4,8,4 ShortGPT layers`）在 25B token 的训练损失上很接近，本文选层略低；非循环的 ShortGPT depth 8/16 曲线更低/不同，循环 (4,8,4) 更好。论文的结论是“our layer selection better in terms of loss”，图上差异不大；ShortGPT 的 non-recurrent depth 8/16 也经过了训练，不是直接取原模型。这个实验支持“本文选层在 Small/25B 设置下不差于 ShortGPT”，不足以支持“ShortGPT 选层差很多”。

![Figure 13：(2,4,2)/(4,8,4)/(6,10,6) 与 adapter 变体的准确率消融](../assets/papers/retrofitted-recurrence/fig13-layer-config-ablation-caption.png)

Figure 13 比较 TinyLlama 的 $(2,4,2)$、$(4,8,4)$、$(6,10,6)$（保留全部 22 层）、`4,8,4 Add` 与非循环。$(6,10,6)$（粉）在多数任务上最高；$(4,8,4)$（蓝/绿）次之；$(2,4,2)$（橙）低于 $(4,8,4)$；非循环（棕）在 GSM8K/MATH 上的柱状位置需要看 Table 3–5，但在此图的 Arc-E/Arc-C/HS/WG/MMLU/PIQA/OBQA/SIQA 上，循环模型通常高于非循环。论文的结论是“increasing the number of layers in the recurrent block allows higher accuracy, consistently beating the fixed depth model；但更大 recurrent block 显著增加 FLOPs”。因此 $(4,8,4)$ 不是准确率最优，而是“准确率/FLOPs”的折中；$(6,10,6)$ 更好但更贵。`Add` adapter 与线性 adapter 的准确率接近，论文说训练损失更高但评估准确率差不多。

![Figure 14：(4,8,4) 与 (7,8,7) 扩展 prelude/coda 的 FLOPs—准确率对比](../assets/papers/retrofitted-recurrence/fig14-prelude-coda-extension-caption.png)

Figure 14 比较 $(4,8,4)$ 与 $(7,8,7)$（保留更多 prelude/coda 层）在 25% linear 课程、train rec 16 下的 GSM8K/MATH FLOPs—准确率。两条曲线非常接近；$(7,8,7)$ 在部分区间略高，但额外 6 层带来的收益很小。论文据此说“extending prelude and coda leads to minimal performance improvements”；这支持“不要把全部层都拿来当 prelude/coda”，也支持 $(4,8,4)$ 的性价比。

![Figure 15：五种 (prelude, recurrent, coda) 形状的 FLOPs—准确率对比](../assets/papers/retrofitted-recurrence/fig15-layer-shape-ablation-caption.png)

Figure 15 是 camera-ready 的关键补充：比较 $(0,16,0)$、$(1,15,0)$、$(4,8,0)$、$(1,14,1)$、$(4,8,4)$ 五种形状，25B token、4 次循环。结论是：$(4,8,4)$（粉）在 GSM8K/MATH 的 FLOPs—准确率上最高；$(4,8,0)$（无 coda）最低；$(1,14,1)$ 优于 $(1,15,0)$（同样 16 层但多一个 coda、少一个 recurrent 层）；$(0,16,0)$ 全层循环低于 $(4,8,4)$。**五种 (prelude, recurrent, coda) 形状的消融中 (4,8,4) 在 FLOPs—准确率上最优**，且 coda 的存在本身重要。这个实验比 Figure 13 更干净地隔离了“层分布”：$(1,14,1)$ vs $(1,15,0)$ 只换一层 coda，$(4,8,4)$ vs $(1,14,1)$ 比较不同分布但同样 16 层。限制是它只有 25B token、4 次循环、一个模型；而且正文写“same experimental setup as Figure 4 of our current submission”，这是一个残留的投稿期引用（published Figure 4 是 50B 的 TinyLlama GSM8K 图，不是同一个设置）；读图时应以 caption 的 25B/4 循环为准。

![Table 7：非循环模型的精确参数量](../assets/papers/retrofitted-recurrence/table7-nonrecurrent-param-counts-caption.png)

![Table 8：深度循环模型的精确参数量](../assets/papers/retrofitted-recurrence/table8-recurrent-param-counts-caption.png)

![Table 9：从预训练模型选取的层索引](../assets/papers/retrofitted-recurrence/table9-layer-mapping-caption.png)

Tables 7–9 是参数计数与层索引。Table 7 给非循环模型的 embeddings 与 body；Table 8 给循环模型的 embeddings、body、prelude、recurrent block、coda；Table 9 给每个形状具体取哪些层。几个读法要点：
- Table 8 的 `Body` 不含 adapter 与最终 layernorm。按 HF 参数量核对，$(4,8,4)$ TinyLlama 的 body 704,708,608 + embeddings 131,072,000 = 835,780,608；再加 adapter 8,388,608 与 ln_f 2,048，得到 HF 的 844,171,264。$(4,6,4)$ Llama 的 body 851,501,056 + embeddings 525,336,576 = 1,376,837,632；加 adapter/ln_f 后 1,385,228,288。OLMo 同理。论文正文说 TinyLlama 剩 “approximately 700 million … 72.7% of the parameters in the parent”；72.7% 是对 **body** 704.7/969.0 而言；按总参数（含 embeddings）是 835.8/1,100.0 = 76.0%，按 HF 总参数（含 adapter/ln_f）是 844.2/1,100.0 = 76.7%。三个口径不要混。
- TinyLlama 的 HF `config.json` 写 `n_layers=8`，但 `n_layers_in_prelude=4`、`n_layers_in_recurrent_block=8`、`n_layers_in_coda=4`，三者之和是 16；`effective_expected_depth` 也是按 16 层算的（rec 4 为 40）。公开转换脚本 `convert_llama.py` 设置的 `n_layers` 是 16。实际建模代码用三个分项建层，参数数量也匹配 16 层；因此 `n_layers=8` 是元数据错误，不影响前向，但会误导按 `n_layers` 估算层数/缓存的人。本文在代码核对中把它记为一个配置不一致，而不是把 HF 的 8 层当成事实。
- Table 9 的层索引是 0-based；$(4,8,4)$ TinyLlama 用 prelude [0,1,2,3]、rec [10..17]、coda [18..21]，删掉 [4..9]；$(6,10,6)$ 保留全部 22 层；Llama/OLMo 的 $(4,6,4)$ 用 [0..3]、[6..11]、[12..15]，删掉 [4,5]。这些索引与 Figure 1 的示意图对应。

### 5.9 优化器

![Figure 23：Muon 与 AdamW/AdamW* 的训练损失对比](../assets/papers/retrofitted-recurrence/fig23-muon-vs-adamw-caption.png)

Figure 23（Appendix D.4.1）比较 Muon 与 AdamW/AdamW* 在 TinyLlama $(4,8,4)$ 上的训练。左图：循环模型，AdamW 的曲线在某个点出现尖峰并变成 NaN，Muon 稳定且损失最低；右图：非循环 TinyLlama，Muon/AdamW 差异很小。**Muon 在循环模型上比 AdamW 更低损失、更稳定**是作者的主要结论。限制：(a) 学习率不同（AdamW $5\times10^{-5}$，Muon $10^{-3}$），没有做 AdamW 的学习率 sweep；“AdamW NaN”可能是固定学习率太高，不一定是 AdamW 本身不可用；(b) 只有一个模型/一个数据/25k 步；(c) 初始化和课程的示例命令可能仍用 AdamW（§4.2）；(d) 主 retrofit 用 Muon，但非循环基线也用 Muon，所以“循环 vs 非循环”的对比没有把优化器作为变量。Muon 是一个有用的工程配方，不是本文的核心科学贡献；论文把它放在附录是合适的。

### 5.10 附录中的其余曲线

camera-ready 还有 12 个按模型/任务拆开的训练循环数分图（Figure 27、28、30、31、35、36、38、39、43、44、46、47）。它们分别对应 TinyLlama/OLMo/Llama 的 GSM8K/MATH，按 train recurrence = 4/8、16/32 分成两两一组的子图。它们的最终数值已在 Table 3–5 中完整给出，汇总曲线也在 Figure 24/25、32/33、40/41 中；本文在 `figure_inventory.md` 中记录这些对象为“重复、未单独裁剪/嵌入”，而不是静默省略。读这些分图的价值是看“训练过程中何时出现增益”：例如 TinyLlama 的 train rec 4 在 GSM8K 约 10k–20k 步后开始上升，train rec 32 在 8 步测试时要更久；但这些是 training dynamics 的细节，不改变 Table 3–5 的最终排序。若读者要复现每个 train/test 组合的曲线，公开仓库的 `paper_plots/data` 覆盖了 v1 的这些图，但 camera-ready 的 15/16/21/22/48/49 没有对应数据（见 §7.4）。


## 6. 技术声明证据矩阵

下表把论文的主要技术声明逐条对应到证据。这里“直接”指有匹配设置的比较/消融；“间接”指趋势、可视化或小规模支持；“无直接证据”指只有机制陈述或作者假设。

| 技术声明 | 论文证据 | 证据类型 | 结论强度 | 主要缺口 |
|---|---|---|---|---|
| 从预训练权重初始化比随机初始化更高效 | Figure 2/8/9/10、Table 2 | 同架构（2,4,2）、同数据、同 token 的对比 | 在 120B FineWeb-Edu、单架构上支持 | 只有 (2,4,2)/均值 32；953B 是外推；随机初始化未做全面超参 sweep；Table 2 的 Random/Takase 标签有歧义 |
| 循环课程在不牺牲最终性能下降低训练成本 | Figure 3/17/18/19/20/21 | 验证损失 vs 步数/FLOPs；多种课程 | 在验证损失/FTinyLlama 设置上支持 | 主实验用 1-sqrt/目标 4，消融用 linear/目标 32；没有统一的最终下游对照；Figure 21 用随机初始化 |
| 相同训练 FLOPs 下循环模型数学更好 | Figure 4/5 左、Figure 6、Table 3–5 | 训练 FLOPs 曲线；同 token 最终表 | 在 1B/50B 数学任务上支持 | FLOPs 是理论近似（不含 embedding/adapter/注意力）；无墙钟/吞吐；单 seed |
| 两阶段数据课程（healing）恢复通用能力 | Figure 7、Table 1/6 | 单/两阶段对比 | 方向上支持；因果归因不足 | 两阶段 52B vs 单阶段 26B，额外 token 混杂；没有 token-matched/顺序交换对照 |
| 测试时增加循环可提升准确率 | Figure 4/5 右、Figure 24/25/32/33/40/41、Table 3–5 | 同模型不同 `num_steps` | 在训练均值附近支持；超过训练深度后收益递减 | 不是自适应早退；有 $s_0$ 随机性；无墙钟/KV cache 测量；不同 train rec 的响应不同 |
| 推理按 FLOPs 有竞争力 | Figure 26/29/34/37/42/45 | 有效参数轴 | 在部分 FLOPs 区间支持 | 有效参数不含 embedding/adapter；与多数投票/ETD 的比较是不同模型；无内存/延迟 |
| 多数投票是竞争性测试时计算替代 | Figure 48/49 | GSM8K 上的多数投票 vs 深度循环 | 在高 FLOPs 区间支持；不是全区间一致 | 只在 GSM8K、温度 0.2、单 seed；没有 CoT/best-of-N verifier；无墙钟 |
| 本文方法优于 ETD | Figure 16、Appendix D.2 | 重实现 ETD 的 OLMo 对比 | 在该 OLMo/25B 设置上初步支持 | ETD 是重实现；唯一层数/形状不同；单模型/单 seed；曲线接近；“ETD 选层脆弱”过强 |
| (4,8,4) 是好的层划分 | Figure 11/12/13/14/15、Table 9 | 选层/形状/层数消融 | 支持 (4,8,4) 的 FLOPs—准确率折中；coda 重要 | 搜索空间小；$(6,10,6)$ 准确率更高但更贵；Figure 15 只有 25B/4 次循环；无理论 |
| Muon 比 AdamW 更适合循环模型 | Figure 23 | 同模型/同数据、不同优化器 | 在该 TinyLlama/学习率设置上支持 | 学习率不同且未 sweep；初始化和课程命令可能仍用 AdamW；单 seed |
| 删层后的循环模型保留/提升通用基准 | Table 1/3/4/5、Figure 7 | 零样本基准 | 在数据课程后的两阶段模型上支持 | 数据课程/额外 token 混杂；绝对分数受训练数据污染风险；与 HF 父模型评估协议不同 |
| 与 Huginn 相比有竞争力 | Table 6 | 对外发布分数 | 描述性；不是受控比较 | 评测协议/上下文/chat template 不同；Huginn 3.5B vs 0.74B body；论文自己声明不重跑 |
| 增加循环不增加推理内存 | §1 声称 | 机制陈述 | 不成立/未被论文测量 | HF 每层步 KV cache 随循环增长；论文评估不用生成缓存；没有内存表/吞吐 |

## 7. 公开代码、检查点与实现核对

### 7.1 检查点与配置

本次用 HF API 读取了集合 19 个 model repo 的元数据，并下载了 5 个代表性 `config.json`、`README.md` 以及 Llama $4,6,4$ 的 `raven_config_minimal.py`/`raven_modeling_minimal.py`。核对结果如下。

| 模型 | HF 修订（前 12 位） | 参数量（safetensors） | 配置要点 |
|---|---|---:|---|
| Recurrent-Llama-3.2-train-recurrence-4 | `c466903f9ab3` | 1,385,228,288 | `mean_recurrence=4`、`effective_expected_depth=32`、`n_layers=14`、prelude 4/recurrent 6/coda 4、n_embd 2048、32 heads、8 KV heads、head_dim 64、F32 |
| Recurrent-Llama-3.2-train-recurrence-8/16/32 | `45f95e3b8820` / `157b949fdb89` / `a5f6f126e9d9` | 1,385,228,288 | `mean_recurrence=8/16/32`；`effective_expected_depth=56/104/200`；其余同上 |
| Recurrent-TinyLlama-3T-train-recurrence-4 | `80ae03166c4a` | 844,171,264 | `mean_recurrence=4`、`effective_expected_depth=40`、`n_layers=8`（元数据错误，分项为 4+8+4=16）、prelude 4/recurrent 8/coda 4、32 heads、4 KV heads、head_dim 64、F32 |
| Recurrent-TinyLlama-3T-train-recurrence-8/16/32 | `e0f417091c82` / `f305026af708` / `2579b6a0e983` | 844,171,264 | `mean_recurrence=8/16/32`；`effective_expected_depth=72/136/264`；`n_layers=8` 同样是元数据错误 |
| Recurrent-OLMo-2-0425-train-recurrence-4 | `da998d44df4b` | 1,359,071,232 | `mean_recurrence=4`、`effective_expected_depth=32`、`n_layers=14`、prelude 4/recurrent 6/coda 4、16 heads、16 KV heads、head_dim 128、F32 |
| Recurrent-OLMo-2-0425-train-recurrence-8/16/32 | `275fda2d696a` / `bdfef4da163a` / `e1208e9af61d` | 1,359,071,232 | `mean_recurrence=8/16/32`；`effective_expected_depth=56/104/200`；其余同上 |
| Recurrent-Llama-3.2-untrained / TinyLlama-3T-untrained / OLMo-2-0425-untrained | `69c62cd60382` / `ea609c7ec280` / `d0fc2a5270ee` | 1,385,228,288 / 844,171,264 / 1,359,071,232 | 转换后的 untrained 模型；`mean_recurrence=32`、`effective_expected_depth=200/264/200` |
| Recurrent-Llama-3.2-2-4-2-untrained | `76340a027754` | 1,020,299,264 | (2,4,2) 的 untrained 版本；`effective_expected_depth=132`（2+4×32+2） |
| Llama-3.2-non-recurrent-posttrained | `004e96ace360` | 1,498,482,688 | 非循环继续预训练基线；不是循环模型 |

配置的共同点：`injection_type=linear`、`init_strategy=takase`、`sampling_scheme=poisson-lognormal-filling`、`mean_backprop_depth=8`、`state_init=like-init`、`test_time_noise=0`、`tie_embeddings=false`、`torch_dtype=float32`。权重是 F32 safetensors：Llama 的 `safetensors.totalFileSize` 为 5.54 GB（1.385B × 4），TinyLlama/OLMo 同理；论文训练用 bf16。发布 checkpoint 的 F32 是“研究用途”的精度选择，但它会显著增加加载内存，且和论文的 bf16 训练/效率讨论不是同一个口径。`config.torch_dtype=float32`、模型卡也用 `torch_dtype=torch.float32` 加载；如果要在 bf16 下服务，需要显式转换。

### 7.2 `raven_modeling_minimal.py` 的关键发现

**发现一：`test_time_noise=0` 只关闭循环内噪声，不关闭初始状态 $s_0$ 的随机性。** 文件中的 `initialize_state` 是 `torch.randn_like(input_embeds)` 再做截断正态，标准差来自 `init_values["std"]`；`_maybe_inject_noise` 才受 `test_time_noise` 控制。因此每次推理（包括 `model(input_ids, num_steps=32)`）都会重新采一个 $s_0$；`test_time_noise=0` 只保证循环内部不再加噪声。论文的公式本身把 $s_0$ 定义为高斯随机变量，所以这不是实现违背论文；但论文没有报告基准对 $s_0$ 的重复方差，也没有给“固定 $s_0$”的开关。复现时应固定 torch 种子或多次采样报告区间；论文表中的单次数字可能带有初始化噪声。

**发现二：默认 KV cache 是 per-layer-step 的，内存随循环深度增长。** `HuginnDynamicCache` 以 `(step_idx, seq_position)` 为键保存每个层步的 K/V；`step_idx` 是 prelude/recurrent/coda 的全局层步索引，循环 $r$ 次就会产生 $L_{\text{pre}}+rL_{\text{rec}}+L_{\text{coda}}$ 组缓存。`HuginnStaticCache` 还按 `[step, batch, heads, seq, head_dim]` 预分配。论文的 §1 声称“increasing compute does not increase memory consumption or context size during inference”，这与公开实现直接冲突：序列长度不变，但 KV cache 的层步数随 $r$ 增长。论文的评估用的是整段前向（不生成/不读 cache），因此表格看不出这个增长；一旦用于逐 token 生成，必须决定是 per-step cache、共享 cache、还是重算。本文在 §8.2 给出量化估算。这个问题和 Huginn/Ouro 的 cache 讨论是同一类：循环深度不是免费的，缓存/内存是它的系统代价；本文没有实现或评估 cache 共享（Ouro 有 Table 14 的 last-step/averaged 策略，Huginn 有 cache 策略，Retrofitted 这篇没有）。

**发现三：静态 cache 的最大步数公式硬编码为 4 层 recurrent block。** `prepare_inputs_for_generation` 和 `_prep_generate_args` 在静态 cache 分支写 `max_num_steps=4 + num_steps * 4`；这个 4 来自 Huginn 的 4 层 recurrent block，而本文的 TinyLlama 是 8 层、Llama/OLMo 是 6 层。正确的最大层步应是 `4 + num_steps * n_layers_in_recurrent_block` 或直接使用分项；当前公式在 `num_steps` 较大时会小于实际需要的步数。默认的动态 `HuginnDynamicCache` 不受这个公式影响（它按需增长）；但如果用户用 `cache_implementation="static"` 或自定义生成路径，静态 cache 可能不够。代码还把静态 cache 的 dtype 硬编码为 `torch.bfloat16`，而 HF 权重是 F32；两者混用时需要额外检查 dtype 转换。这是实现层的一个具体 bug/适配缺口，论文没有讨论。

**发现四：HF 代码继承了 Huginn 的自适应/连续计算入口，但 Retrofitted 模型没有学习到的退出门。** `RavenForCausalLM.generate` 在参数含 `criterion`/`exit_threshold` 时走 `generate_with_adaptive_compute`，在 `continuous_compute` 时走自定义路径；这些函数来自 Huginn 的建模文件。Retrofitted 模型的论文方法没有 exit gate，`num_steps` 是全局固定的；HF 模型卡也只说“用 `num_steps` 执行对应计算量”。这些继承的入口不是论文证据，不能据此认为“Retrofitted 支持自适应早退”；论文在讨论里把 “native adaptivity” 列为未来工作。**论文把测试时自适应深度列为未来工作**（论文 §5 Discussion）；当前公开模型能做的是固定 `num_steps` 的深度缩放。

**发现五：adapter 是随机初始化的，转换不是等价复制。** `RavenPreTrainedModel._init_weights` 基本只打印 “Random Initialization not implemented.”；`convert_llama.py` 的 `weight_mapping` 只复制 embedding、lm_head、prelude、core_block、coda 的权重，adapter 与 ln_f 不在映射里。`get_llama_huginn` 先用 `AutoModelForCausalLM.from_config` 建模型，再 `load_state_dict`，因此 adapter 是默认初始化。Figure 2 的损失曲线“先变差再恢复”与这个事实一致。论文没有做 adapter 初始化（零/单位/随机）或 adapter 大小的消融；Reader 应把“预训练初始化”理解为“复制了保留层，同时新增一个小 adapter 需要训练”，而不是“转换后与父模型等价”。

**发现六：TinyLlama 的 `n_layers` 元数据错误。** `config.json` 写 `n_layers=8`，但 `n_layers_in_prelude=4`、`n_layers_in_recurrent_block=8`、`n_layers_in_coda=4` 之和为 16；`effective_expected_depth` 也是按 16 层计算。`RavenModel` 的构造使用三个分项，不使用 `n_layers`；实际参数数量与 16 层匹配。公开转换脚本 `convert_llama.py` 的 `update_dict` 设置 `n_layers=16`。因此这是元数据/保存配置的不一致，不影响前向，但会让按 `n_layers` 估算层数、缓存或参数的人得到错误结论。Llama/OLMo 的 `n_layers=14` 与分项一致；TinyLlama 是唯一不一致的家族。

**发现七：HF 权重是 F32，而论文训练/评估用 bf16。** 模型卡的加载示例是 `torch_dtype=torch.float32`；safetensors 的 dtype 统计全部是 F32。论文的 §3/附录说训练用 bfloat16 mixed precision；发布 checkpoint 的 F32 会改变加载内存与推理带宽。如果要做 infr 估算，应把“论文的 bf16 训练”和“HF 发布的 F32 权重”分开；HF 模型卡也提醒是 research purposes only、不是 instruction model。

### 7.3 训练代码、FLOPS 记账与优化器

- `param_counter.py` 的 `count_params` 把 embedding/lm_head 单独计数，把 prelude/core_block/coda 分别计数，adapter/最终 norm 归入 `total_not_emb_or_lm_head` 的“其它”，但 `count_params_with_rec` 的 $N_1/N_2$ **只用 prelude/core_block/coda**，因此 adapter 与 ln_f 没有进入训练 FLOPs。论文的 §3 也明确说“exclude embedding and unembedding”；adapter 的 8.4M 参数与每循环一次 $2h^2$ 的计算没有被计入，虽然相对 0.7B body 约 1.2%，但会让“循环成本”略微低估。`count_params_with_rec` 的 `num_grad_rec=8` 与训练代码的 `mean_backprop_depth=8` 对应；当 `r<8` 时，`sheduler_n_k_handler` 会把 backprop depth 设成 `r`，所以所有循环都有梯度；这与“至多 8 步”一致。
- `train.py` 的 `num_steps_sampler` 用 `data_step` 派生的固定种子（514229+step、317811+step）抽样，因此同一 `data_step` 的循环次数可复现；但模型前向的 `s_0` 仍由全局 RNG 采，和数据步种子不是同一套。若做严格复现，需要固定模型初始化/前向的 RNG，并在报告中区分“采样步可复现”与“前向随机性”。
- `mean_recurrence_schedule` 用 scheduler 的 `get_last_lr()` 取均值并 `ceil`；`warmup_type` 支持 linear/1-sqrt；主实验的命令在 `shells/tinyllama.sh`（Figure 4/5/7/8）里用 `warmup=0.75`、`max_mean_rec=4`、`1-sqrt`、Muon；`shells/olmo.sh` 同样用 Muon；`shells/llama.sh` 的 Figure 2/3 命令没有 `--muon.use_muon=true`，按默认走 `use_muon=False`（AdamW），而 Figure 7 的 Llama retrofit 命令有 Muon。论文正文说“in subsequent experiments, we optimize all models with Muon”；如果 shell 示例对应论文运行，初始化和课程消融用的是 AdamW，主 retrofit 用的是 Muon。这不是说论文结论错了，而是“初始化/课程消融是否在 Muon 下成立”没有被正文/表格明确。建议作者在附录加一张 optimizer × experiment 的表。
- 数据路径：`tinyllama_1_1b_packed_nemotron_cc_math_v1_4plus_wrapped_packing` 用于 50B 数学；`fineweb_nemotron_sft_general_math_even_mix` 用于数据课程；`tinyllama_1_1b_packed_350b_sample_wrapped_packing` 用于 26B FineWeb-Edu healing 阶段。`mix_datasets.py` 做均匀混合；`utils/download_ds.py` 需要 Nvidia 数据集的许可。论文的 Table 3–5 中 HF 父模型行是零样本/无 CoT 口径，与本表训练后的非循环基线不同，不应把 HF 行当成“训练前的同口径基线”。
- `shells/eval.sh` 用 `lm_eval --model hf`、`mean_recurrence=${MEAN_RECURRENCE}`、`add_bos_token=True`、`dtype=float32`、数学任务 `max_length=1024`、`num_fewshot=1`；`eval_yamls/gsm8k-cot-sean.yaml` 在 GSM8K 提示中加 “Let's think step by step.”；`multi_recurence_eval.py` 对 1/2/4/8/16/32/64 循环算验证损失。GPU 训练/推理的独立复现需要 AMD MI300A（论文用 4/64 节点）或等价硬件；本文没有重跑。

### 7.4 代码—论文对照小结

| 论文声明 | 公开实现 | 影响 |
|---|---|---|
| 从预训练权重初始化 | 转换脚本复制保留层，adapter/ln_f 新初始化；HF 权重 F32 | 初始损失先变差；不是等价复制；F32 权重增加内存 |
| 训练只反传最近至多 8 次 | `mean_backprop_depth=8`、`num_grad_rec=8`；主实验多用 Muon | 训练内存可控；没有完整 BPTT 对照 |
| 训练时 Poisson-Lognormal 均值 = train recurrence | `num_steps_sampler` 以 data_step 派生种子；`mean_recurrence_schedule` 支持 linear/1-sqrt | 采样可复现；前向 $s_0$ 随机 |
| 50B token 数学训练 | shell 的 batch/size 与 50k 步一致；约 52.4B token | 论文的 approximately 50B 是取整 |
| 数据课程单/两阶段 | shell 的 26B+26B 路径；单阶段 26B | 两阶段多 26B token；healing 因果混杂 |
| 推理用 `num_steps` 做深度缩放 | 默认动态 cache 按层步存；静态 cache 最大步数硬编码 4 层块；`test_time_noise=0` 仍随机 $s_0$ | 内存随深度增长；静态 cache 对 6/8 层块不适配 |
| 没有自适应早退 | 论文把 native adaptivity 列为未来工作；HF 继承 Huginn 自适应入口但 Retrofitted 无 exit gate | 不能把继承代码当成已实现的自适应 |
| camera-ready 的 15/16/21/22/48/49 | 公开仓库/`paper_plots/data` 未找到对应数据/脚本 | 这些新图只能按论文阅读；v1 图表可复现 |
| 多阶段/层形状/数据课程 | 转换脚本的 `n_layers` 设置与 HF TinyLlama 的 8 不一致 | 元数据错误；实际前向按分项 16 层 |

## 8. 系统与基础设施影响

### 8.1 参数效率 vs 计算效率

Retrofitted Recurrence 的“1B”是唯一参数/权重内存，不是每 token 计算。TinyLlama $(4,8,4)$ 的唯一 body 是 0.705B，但它一次循环只做 4 次 recurrent block（8 层 × 4）加上 prelude/coda（8 层），测试 32 步时是 264 层级评估；Llama $(4,6,4)$ 在 test 32 时是 200 层级评估。也就是说，测试时计算量可以比非循环 1B 模型大 10 倍以上；论文的“参数效率”只在“权重内存/唯一参数”这个轴上成立，不能直接读成“同算力更强”。这与 Huginn/Ouro 的结论一致：循环模型的优势是固定权重内存下的参数效率；要变成速度/成本优势，需要额外的缓存/调度/投机等系统工作。

训练成本也一样。Figure 4 的 TinyLlama 曲线：非循环 50k 步约 3.05e20 FLOPs；循环 train rec 4（75% 1-sqrt）约 3.78e20 FLOPs，train rec 16 约 8.48e20，train rec 32 约 1.22e21（我们在 `paper_plots/data` 中核对过这些值）。所以“循环模型在相同训练 FLOPs 下更好”与“循环模型在相同 token 下用了更多 FLOPs”是同时成立的；读者必须看横轴。论文的摘要/正文把“better performance at a given compute budget”说清楚了，但 Table 1/Figure 6 的最终柱状图是同 token 的，不能当成同 FLOPs 的结论。

### 8.2 KV cache 与推理内存

论文 §1 的原话是：“Depth-recurrence has the advantage that increasing compute does not increase memory consumption or context size during inference.” 这句话的前半句在“不缓存、每次重算”或“共享缓存”时可能成立；但在公开 HF 实现的默认 per-layer-step KV cache 下不成立。**论文声称增加循环计算不增加推理内存或上下文；HF 实现按层步存 KV cache，与此冲突**：序列长度/上下文不变，但 KV cache 的层步数随 $r$ 增长。论文的评估用整段前向（不生成），所以表格/曲线没有暴露这个问题；服务部署要单独看。

按 HF 配置（bf16、每层每 token 存 K/V、GQA）估算：

$$
C_{\text{KV}}=2\,L_{\text{eval}}\,H_{\text{kv}}\,d_{\text{head}}\,b_{\text{bytes}}\,S,
\qquad
L_{\text{eval}}=L_{\text{pre}}+L_{\text{coda}}+rL_{\text{rec}}.
$$

其中 $S$ 是序列长度，$b_{\text{bytes}}=2$（bf16）。下表是本文按 HF 配置算的**估算**，不是论文实测；未计分页/对齐/框架开销，也未计 batch。若 cache 用 F32（与 HF 权重同为 F32），数值翻倍。

| 模型 | KV 头 | $d_{\text{head}}$ | 每层步每 token | $L_{\text{eval}}$ ($r=4$/$32$) | 1K 上下文 $r=4$/$32$ | 32K 上下文 $r=32$ |
|---|---:|---:|---:|---:|---:|---:|
| TinyLlama $(4,8,4)$ | 4 | 64 | 1 KiB | 40 / 264 | 40 MiB / 264 MiB | 8.25 GiB |
| Llama $(4,6,4)$ | 8 | 64 | 2 KiB | 32 / 200 | 64 MiB / 400 MiB | 12.5 GiB |
| OLMo $(4,6,4)$ | 16 | 128 | 8 KiB | 32 / 200 | 256 MiB / 1.6 GiB | 50 GiB |

读法：TinyLlama 在 test 32 的 1K 上下文 cache 约 264 MiB/序列，32K 约 8.25 GiB/序列；Llama 1K/32K 约 400 MiB/12.5 GiB；OLMo 1K/32K 约 1.6 GiB/50 GiB。这个表没有计入 batch；batch 8/32 会线性放大。论文的 `num_steps` 越大，cache 越大；如果服务方想用共享 cache/只保留末步/丢弃重算，需要自己改模型代码（Huginn/Ouro 有相关策略，Retrofitted 没有给出）。论文没有讨论 prefill/decode 的生命周期，也没有测峰值/持久内存；因此“增加循环不增加内存”是一个没有被论文自己的实现支持的系统声明。

这个表也解释了为什么“参数少”不等于“部署便宜”：在长上下文/高循环深度下，KV cache 可能远大于 1B 权重（F32 的 1.385B 约 5.5GB；OLMo 32K/test32 cache 估算 50 GiB/序列，batch 1 就已经超过权重）。如果做 serving，必须把“循环深度 × 序列长度 × 层步”的缓存预算算进去；论文的图表没有给这个预算。

### 8.3 测试时深度的运行时缺口

论文的测试时深度是**全局的** `num_steps`，不是 per-token 退出。运行时要做“每个 token 在不同深度退出”需要：
1. 每个 token 的退出判据/门（Retrofitted 没有；论文把 native adaptivity 列为未来工作）；
2. 深度感知的调度（哪些 token 还要继续、哪些已完成）；
3. 已退出 token 的 KV cache/位置/依赖处理；
4. 不同深度下的数值一致性。

论文的训练用 Poisson-Lognormal 让模型见过不同深度，但这只是“训练分布”，不是“推理时的自适应策略”。HF 的 `generate` 继承 Huginn 的自适应/连续计算代码，但 Retrofitted 没有 exit gate；不要把继承的代码当成论文已验证的功能。若服务端想用可变深度，需要额外实现调度；这与 Ouro 的“早退门/可变深度”问题是同一类，但 Retrofitted 没有做到 Ouro 的门控层。论文把测试时自适应深度列为未来工作（论文 §5 Discussion）；当前公开模型能做的是固定 `num_steps` 的深度缩放。

### 8.4 数据类型、硬件与异构执行

- 论文训练用 bfloat16 mixed precision、Flash Attention、`compile`（README 提醒 per-node inductor cache），AMD MI300A，DDP；1B 模型不需要 TP/PP。训练 GPU 规模：默认 8 节点 × 4 MI300A（全局 batch 1024），初始化为 64 节点（4096），课程为 1 节点（512）。这些是论文/README 的配置，不是通用集群结论。
- 发布权重 F32，模型卡要求 `torch_dtype=float32`；KV cache 的 dtype 在动态 cache 跟随权重，静态 cache 硬编码 bf16。F32 权重/缓存的带宽和显存与论文 bf16 训练不同。
- 论文没有报告 FP8/INT8/INT4、KV cache 量化、TensorRT-LLM/vLLM/SGLang 的集成、paged attention、continuous batching、prefix caching 或 CPU/NPU 异构执行。Retrofitted 的公开实现是 HF 研究代码，不是生产服务栈；它的“效率”是训练 FLOPs 的模型级证据，不是 serving 吞吐。
- 与 Ouro/Huginn 的对照：Ouro 有 KV cache 共享的准确性/内存消融（Table 14），Huginn 有 P/D cache 共享与吞吐；Retrofitted 没有这些。它把“深度循环的测试时计算”与“多数投票/ETD”比较，但没有把“KV cache 的内存”作为变量；这是它与两篇同域 Paper 的主要系统差距。

## 9. 局限、开放问题与待验证清单

### 9.1 论文自身的证据边界

1. **规模**：所有主结果在 1B 级模型、25–50B token；没有 7B/13B/1T 的验证。论文自己说“more experimentation is required to verify that our method generalizes to much larger model and data scales”。1B 的层划分/课程/学习率能否外推到更大模型未知。
2. **FLOPs 而非墙钟**：训练效率用 $(6N_1+2N_2)D$ 近似，不含 embedding/adapter/注意力二次项、通信、优化器状态；没有 tokens/s、step time、能耗。循环模型的前向是顺序的，实际墙钟可能比 FLOPs 比例更差；论文的 Figure 3 提到 48 小时/1e20 FLOPs，但没有和基线做墙钟对比。
3. **healing 的因果归因**：两阶段 52B vs 单阶段 26B，额外 26B token 与顺序/分布混杂；没有 token-matched、顺序交换或 52B 单阶段对照。非循环对照的通用基准变化小，倾向于支持“顺序/分布有效”，但不是干净的循环模型对照。
4. **训练数据污染风险**：训练语料是 Nemotron-CC-Math-v1-4plus（数学）与 Nemotron-SFT；论文没有报告 GSM8K/MATH 的去污染审计。循环/非循环使用同一数据，相对比较受影响较小；但绝对分数、与 Huginn 的跨模型比较可能受污染/协议差异影响。论文也没有报告与 GSM8K/MATH 的 n-gram 重叠。
5. **单次训练/无置信区间**：没有训练 seed、重复次数；表/图是单次结果。`lm_eval` 的 stderr 是评测抽样误差，不是训练方差；Figure 6 的 1–3 点差异、Figure 16 的 ETD 差异、Figure 48 的曲线交叉都需要多 seed 才能确认。
6. **多数投票比较的边界**：只在 GSM8K、温度 0.2、单模型家族；没有 CoT/best-of-N+verifier/不同温度/多任务的对照；x 轴是 inference FLOPs，不是墙钟/显存。正文说“higher accuracy with less test time compute consistently”，但 Figure 48 在低 FLOPs 区间有交叉；更准确的表述是“在高 FLOPs 区间有竞争力/可超过”。
7. **ETD 比较的边界**：ETD 是作者重实现（7,4,5），不是官方代码；比较同时改变唯一层数（4,6,4=14 vs 6,4,6/7,4,5=16）、形状和选层；只有一个 OLMo/25B/4 次循环；曲线接近、无多 seed；“ETD 选层脆弱”是比证据更强的结论。更准确的表述是“本文形状+训练配方在该设置下 FLOPs 效率更好”。
8. **层划分不是准确率最优**：$(6,10,6)$ 在 Figure 13 的多数任务上高于 $(4,8,4)$，代价是更多 FLOPs；$(4,8,4)$ 是效率折中。论文的层搜索只覆盖少数形状；没有“为什么是 4/8/4”的理论。Figure 15 的 5 形状只有 25B/4 次循环；coda 的重要性是经验观察，机制解释是本文推断。
9. **测试时自适应深度没有实现**：论文把 native adaptivity 列为未来工作；当前 `num_steps` 是全局固定深度。训练时的 Poisson-Lognormal 只是让模型见过不同深度，不是推理时的门控/早退；HF 继承的自适应入口没有 Retrofitted 的 exit gate。
10. **KV cache/内存未测**：论文声称增加循环不增加推理内存，但 HF 默认 per-layer-step cache 随深度增长；论文没有 cache 共享/量化/分页/调度的实验。长上下文/高循环的部署内存可能远超权重；这是与 Ouro/Huginn 的主要系统差距。
11. **推理随机性**：$s_0$ 每次前向重新采样，`test_time_noise=0` 不关闭它；论文没有报告重复方差或固定 $s_0$ 的结果。评估表的单次数字可能带有初始化噪声。
12. **优化器/超参**：Muon 与 AdamW 的学习率不同、没有 sweep；初始化和课程的示例命令可能用 AdamW，主 retrofit 用 Muon；正文没有明确每项实验的优化器。这个不一致不影响“Muon 在主 retrofit 可用”，但影响消融的归因。
13. **代码与 camera-ready 的覆盖**：公开仓库覆盖 v1 的主要图，但 camera-ready 新增的 15/16/21/22/48/49 没有对应数据/脚本；无法用公开代码复现这些新图。HF TinyLlama 的 `n_layers=8` 元数据错误；adapter/ln_f 不在 Table 8；HF 权重 F32 vs 论文 bf16；`transformers==4.51.0` vs 配置 4.53.1。
14. **与 Huginn 的比较不是受控**：Table 6 用 Huginn 已发布最好分数，不同上下文/chat template；Huginn 3.5B vs 本文 0.74B body。论文的“competitive”是描述性；不能当成同算力/同数据的结论。
15. **指标单位**：论文的“5%”“over 12%”“10%”是百分点/近似，容易读成相对百分比；Table 1 的 Arc-C 5.0 点、MMLU 13.4 点、GSM8K 9.1 点。读者应保留绝对值。
16. **与 v1 的差异**：camera-ready 增加了 ETD/多数投票/层形状等 6 个图，作者机构 Avi Schwarzschild 从 UNC 改为 CMU；引用/对照时注意版本。camera-ready 仍有残留的 “Figure 4 of our current submission” 句子（Appendix D.1.1），该 5 形状实验是 25B token，不是 published Figure 4 的 50B 设置；这是编辑层面的不一致。

### 9.2 待验证清单（按优先级）

1. **token-matched 的 healing 对照**：在循环模型上比较 26B 单阶段 vs 26B+26B 两阶段、52B 单阶段、交换阶段顺序、以及相同总 token 下不同数据比例；报告 GSM8K/MATH/通用基准。只有这样才能把“顺序/分布”与“多看了 26B token”分开。
2. **墙钟/吞吐/内存**：在固定硬件、固定 batch、固定 `num_steps` 下比较 dense 继续预训练 vs retrofit 的 tokens/s、首 token 延迟、训练 step time、KV cache 峰值/持久内存；报告 bf16/F32、batch 1/8/32、上下文 1K/4K/32K。特别是 Figure 48/49 的 FLOPs 结论要用墙钟验证。
3. **KV cache 共享/生命周期**：在 Retrofitted 模型上实现 last-step/averaged/共享 cache（可参考 Ouro Table 14 与 Huginn），报告 prefill 峰值 vs decode 持久内存、准确率、吞吐；决定 per-layer-step cache 是否必须、是否能在不重训的情况下压缩。
4. **测试时自适应深度**：给 Retrofitted 模型加一个学习到的 exit gate（或用 Ouro 的 Stage II 式 loss-improvement 监督），比较固定 `num_steps` 与 per-token 早退的准确率—平均深度/墙钟；检查早退是否破坏“末步 cache”之类的前提。
5. **多 seed/置信区间**：对 Figure 6 的关键差异（TinyLlama training rec 4/8/16/32、OLMo/Llama）、ETD、多数投票、数据课程重复 3–5 个训练 seed；报告均值/方差。特别是 Figure 16 的 ETD 曲线接近、Figure 48 的低 FLOPs 交叉。
6. **去污染/数据审计**：报告 Nemotron-CC-Math-v1-4plus、Nemotron-SFT 与 GSM8K/MATH 的去污染（n-gram、题目匹配、近重复）；报告训练数据中是否包含 GSM8K/MATH 风格题目。绝对分数与 Huginn 对比需要这个审计。
7. **优化器/学习率对照**：在相同学习率 sweep（AdamW 多个 lr）下比较 Muon vs AdamW；明确初始化和课程实验用哪个优化器；报告每个实验的 optimizer/lr/batch。
8. **层形状搜索的更大设置**：在 50B/更大模型上重复 Figure 15 的 5 形状与 $(6,10,6)$；报告与 $(4,8,4)$ 的准确率/FLOPs/内存；做 coda 的机制分析（去掉 coda 后 LM head 的表示是否更难对齐）。
9. **与 ETD 的官方实现对比**：用 Koishekenov et al. 的官方代码/层划分，在相同数据、相同 token、相同优化器下比较；做“只换选层、保持形状/层数”的受控消融，才能把“ETD 选层”与“本文形状”分开。
10. **与 CoT/best-of-N verifier 的对照**：Figure 48/49 只比 majority voting；要在同一模型/预算下比较 CoT、best-of-N+verifier、以及 depth recurrence，报告墙钟/内存/准确率；这才是“latent depth vs verbal reasoning”的完整测试时计算比较。
11. **更大模型/数据规模**：7B、13B、更多 token；检查课程/层划分/初始化收益是否随规模变化；论文自己把这一点列为未来工作。
12. **HF 实现修复/验证**：修复 TinyLlama `n_layers` 元数据、静态 cache 的 `max_num_steps`/dtype、adapter/ln_f 的 FLOPs 记账；公开 camera-ready 的 15/16/21/22/48/49 数据/脚本；补 `test_time_noise` 与 `s_0` 固定的开关/方差报告。

## 10. 与领域知识库的关系

- Canonical owner：`02_model_systems/loop_transformers/papers/retrofitted-recurrence.md`。本文的 46 个原论文图表进入 `02_model_systems/loop_transformers/assets/papers/retrofitted-recurrence/`。
- 领域入口：`02_model_systems/loop_transformers/README.md`。上位索引：`02_model_systems/loop_transformers/evidence/paper-index.md`。图表证据：`02_model_systems/loop_transformers/evidence/figure-inventory.md`。
- 同域相关 Paper：
  - `02_model_systems/loop_transformers/papers/huginn.md`：Huginn 从零训练 3.5B/800B 的深度循环模型，是本文架构（prelude/recurrent/coda、输入注入、Poisson-Lognormal）的直接来源；本文的贡献是把这套架构用于“改造已有稠密模型”，而不是从头预训练。
  - `02_model_systems/loop_transformers/papers/ouro.md`：Ouro 的 1.4B/2.6B 整栈循环 4 次、退出门、熵正则、KV cache 共享；本文的 1B 改造模型不学 exit gate，但同样面对“唯一参数 vs 有效参数/缓存”的问题；两者可以对照“整栈循环”与“中间块循环”。
  - `02_model_systems/loop_transformers/papers/floodgates.md`：Floodgates 研究浅循环一次读出多个未来 token 的 self-speculative 解码；本文没有投机解码实验，但“深度循环的测试时计算”是 Floodgates 的邻居问题。本文不把自己登记为 speculative_decoding Paper，也不复制资产。
  - 跨域理论：`02_model_systems/llm_foundations/papers/reasoning-with-latent-thoughts.md` 提供循环 Transformer 的表达力/潜在思维背景；本文提供 1B 规模的改造/训练证据。两者是“理论/小规模”与“工程改造/中等规模”的互补。
- 术语/主题：本文的 `topic/latent-reasoning` 与 Huginn/Ouro 相同；`method/retrofitted-recurrence` 是新的机制标签，强调“改造已有预训练模型”而不是“从头预训练/整栈循环”。README 的 Obsidian Properties 需要加入该 Paper 与标签。
- 本文没有新建 Survey；Paper 的父级是 paper-index（Evidence），满足“Paper 反链 README + Evidence”的发布要求。领域 README 的阅读顺序把本文放在 Huginn、Ouro 之后、Floodgates 之前：先看从头预训练（Huginn）、大规模整栈循环（Ouro），再看“如何用更少训练成本改造已有模型”（本文），最后看浅循环自投机（Floodgates）。
- 本文没有 `speculative_decoding` 注册：它没有 draft/verify 算法、没有接受率/加速实验；与投机解码的关系只在“测试时计算的替代轴”层面，不应把本文复制到 `speculative_decoding/`。这与 Ouro 的 §7.3 自投机设想不同：Retrofitted 这篇没有自投机章节，连 Topic 关联也不需要新增；现有 Topic 的 Huginn/Ouro/Floodgates 讨论保持原样。
- 领域索引更新：`README.md` 增加 Retrofitted 的阅读入口与 Properties；`evidence/paper-index.md` 增加收录行、查重记录与边界；`evidence/figure-inventory.md` 增加本文 46 个已裁剪对象与 12 个重复对象说明；`00_meta/research-paper-coverage-matrix.md` 把 loop_transformers 的 Paper 数从 3 更新为 4，并新加本文行；meta 提交与 domain 提交分开。

## 11. 来源、代码位置与缩略语

### 11.1 来源清单

- 论文：*Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence*，COLM 2026 camera-ready（2026-08-07，45 页）；arXiv:2511.07384v1（2025-11-10，40 页）。本文引用 COLM camera-ready 的 §1–§5、Appendix B–E，Figure 1–49、Table 1–9；arXiv v1 只用于版本差异说明。
- 图表：46 个对象从 COLM camera-ready PDF 渲染裁剪；页码、bbox、完整 caption、使用位置与逐图 QA 见 `figure_inventory.md`。camera-ready 没有公开 LaTeX 源；图表是 PDF 页面裁剪，不是原始矢量资产。
- 代码：<https://github.com/mcleish7/retrofitting-recurrence>，commit `e21042a6f4708b9f1ad2ca1f767948debe5a9289`；归档 SHA-256 `594b199afa280e1f8cb09f61d77dfafd18699599dea172a0bf1ad0b2ae323495`；README 说明转换脚本要求 `transformers==4.51.0`。本次核对了 `train.py`、`param_counter.py`、`multi_recurence_eval.py`、`shells/*.sh`、`paper_plots/plot.py`、`paper_plots/data/*.jsonl` 与 `convert_pretrained_model/*`，没有重跑 GPU 训练/推理。
- 模型：<https://huggingface.co/collections/tomg-group-umd/retrofitting-recurrence>；本次读取 19 个 model repo 的元数据与 5 个 `config.json`/README；未下载权重。HF 修订号见 §7.1。
- 评审：OpenReview forum <https://openreview.net/forum?id=eC85h3y4pG>；访问被挑战页/403 拦截，未取得逐条评审/meta-review/decision。COLM 2026 状态由 camera-ready 页脚与 proceedings 页面确认；不代表本文已核对全部评审意见。
- 本文没有独立重跑 AMD MI300A 训练或 HF 推理；所有性能/内存数字来自论文、公开配置/代码与本文的计算；KV cache 表是按配置推导的估算，不是实测。

### 11.2 缩略语

| 缩略语 | 全文 | 在本精读中的含义 |
|---|---|---|
| COLM | Conference on Language Modeling | 本文发表的会议（2026） |
| ETD | Encode-Think-Decode | Koishekenov et al. (2025) 的 OLMo 改造方法 |
| GQA | Grouped-Query Attention | 分组查询注意力；HF 配置中 KV 头数小于注意力头数 |
| KV cache | Key/Value cache | 注意力的键值缓存；本文默认按层步存 |
| F32 | 32 位浮点 | HF 发布权重的 dtype；与论文 bf16 训练区分 |
| bf16 | bfloat16 | 16 位脑浮点；论文训练使用 |
| FLOPs | Floating Point Operations | 浮点运算量；本文用它区分参数内存与计算 |
| BPTT | Backpropagation Through Time | 循环模型的跨时间反传；本文截断到最近 8 次循环 |
| Po-LN | Poisson-Lognormal | 训练循环次数的分布；均值是 train recurrence |
| GSM8K / MATH | 数学推理基准 | 本文的数学评测任务；训练数据是 Nemotron-CC-Math-v1 |
| MMLU | Massive Multitask Language Understanding | 通用知识基准 |
| AC/Arc | ARC（AI2 Reasoning Challenge） | Arc-E/Arc-C 两个子集 |
| HF | Hugging Face | 模型/代码托管与 `transformers` 生态 |
| DDP | Distributed Data Parallel | 论文训练使用的数据并行 |
| MI300A | AMD Instinct MI300A | 论文训练使用的加速器 |
