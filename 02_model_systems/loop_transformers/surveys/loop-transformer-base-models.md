---
tags:
  - survey
  - collection/loop-transformers
  - domain/model-systems
  - status/deep-review
  - topic/latent-reasoning
document_type: survey
domain: loop_transformers
collection: Loop Transformers
review_status: deep-review
canonical: true
---

# 三种基础循环 Transformer 的循环方式与训练方案对比

> [!info] 文档关系
> - 文档类型：Survey
> - 领域入口：[Loop Transformers README](../README.md)
> - 相关 Paper：[Ouro](../papers/ouro.md) · [Huginn](../papers/huginn.md) · [Retrofitted Recurrence](../papers/retrofitted-recurrence.md)
> - 相关 Survey：[大规模循环 Transformer 的三种范式](large-loop-models.md)
> - 证据索引：[Paper index](../evidence/paper-index.md) · [Figure inventory](../evidence/figure-inventory.md)
> - 相关主题：[循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)
> - 范围说明：本文只比较三篇基础模型论文；Floodgates 的多词元草稿机制不在本文范围。
>
> 阅读提示：本文的示意图使用 Mermaid 文本绘制，在 Obsidian 的阅读视图或实时预览中显示。

## 修订信息

- 当前文档版本：`1.4.0`
- 当前修订 ID：`rev-loop-base-models-survey-large-link-20261228`
- 当前修订时间：`2026-12-28T20:04:00+08:00`
- 修订类型：`link`
- 前序修订：`rev-loop-base-models-survey-horizontal-20261228` / `1.3.0`
- 依据：三篇 canonical Paper 的精读、公式、公开代码与配置核对。本文没有重新检索外部文献，也没有独立重跑训练或推理。

| 修订 ID | 文档版本 | 时间 | 类型 | 变更摘要 | 依据 | 对结论影响 |
|---|---|---|---|---|---|---|
| `rev-loop-base-models-survey-initial-20261228` | `1.0.0` | `2026-12-28T19:20:00+08:00` | `initial` | 新建三篇基础循环 Transformer 的跨论文对比：循环位置、每步监督、退出方式、计算与缓存、证据边界 | [Ouro](../papers/ouro.md)、[Huginn](../papers/huginn.md)、[Retrofitted Recurrence](../papers/retrofitted-recurrence.md) 及其公开代码核对 | 无（初始交付） |
| `rev-loop-base-models-survey-clarity-20261228` | `1.1.0` | `2026-12-28T19:25:00+08:00` | `clarification` | 补充“层手术、层步、浮点运算次数、批大小、循环课程”等术语；把系统描述改为直接中文说明 | 用户要求不使用黑话、AI 风格表述和不清楚的缩写 | 无：只改术语与表述，不改变比较结论 |
| `rev-loop-base-models-survey-diagrams-20261228` | `1.2.0` | `2026-12-28T19:31:00+08:00` | `visualization` | 把三张合并图拆成九张按模型分开的 Mermaid 图；为嵌入表、前置段、循环核心段、读出段、语言模型输出头、退出门、适配器和缓存增加颜色；增大字号和节点间距；补充颜色图例 | 用户要求放大示意图、避免挤在一起、按模块类型区分颜色 | 无：只改图形布局与颜色，不改变比较结论 |
| `rev-loop-base-models-survey-horizontal-20261228` | `1.3.0` | `2026-12-28T19:46:00+08:00` | `layout` | 把九张 Mermaid 图改为横向排布，缩小横向间距以避免纵向跨度过大 | 用户要求改用横向图 | 无：只改图形方向与间距，不改变比较结论 |
| `rev-loop-base-models-survey-large-link-20261228` | `1.4.0` | `2026-12-28T20:04:00+08:00` | `link` | 在文档关系中加入大规模模型 Survey 的入口 | 新增大规模循环 Transformer 对比 | 无：只加交叉链接，不改变比较结论 |

## 0. 范围与结论

本文比较 Ouro、Huginn 与 Retrofitted Recurrence 三篇基础模型论文。Floodgates 讨论的是浅循环一次读出多个未来词元，属于多词元草稿方向，不作为本文的第四个基础模型。

三种方案的差别可以先用三句话概括：

1. **Ouro**：同一组完整层栈循环 4 次，每一步都接语言模型输出头，训练时每一步都计算损失；是否停止循环由训练出来的退出门决定。
2. **Huginn**：只循环中间的 4 层核心段，训练时随机抽取循环次数，只在最终读出段计算损失；是否停止循环由相邻两步输出分布的差异决定，不训练退出头。
3. **Retrofitted Recurrence**：把已有稠密模型删掉部分层，保留前置段、循环核心段和读出段，用预训练权重初始化后继续训练；推理时使用固定的循环次数，没有退出机制。

三篇都在用同一组权重换取更多的每词元计算。它们对“在哪里循环、每一步监督什么、什么时候停止”给出了不同答案，因此不能把三者当成同一种循环语言模型。

## 1. 统一术语与单位

| 名称 | 本文含义 | 补充说明 |
|---|---|---|
| 循环 Transformer | 同一组 Transformer 层被重复执行的计算结构 | 本文只讨论语言模型，不讨论视觉或其他模态 |
| 权重 / 唯一参数 | 实际存储的一份参数 | 循环不会把权重复制成多份 |
| 每词元层评估次数 | 一次前向中，一个词元实际经过的层数；重复执行的层按次数计入 | 用于判断每词元计算量 |
| 有效层数 | 前置段、循环核心段和读出段按循环次数展开后的总层数 | 不是独立的权重层数 |
| B / T / K | B 表示十亿参数，T 表示万亿词元，K 表示千 | 例如 1.4B 表示 14 亿参数，7.7T 表示 7.7 万亿词元 |
| 语言模型输出头（LM head） | 把隐状态映射为词表概率的线性层 | 每接一个输出头，就多一次词表矩阵运算 |
| 退出门 | 读入隐状态并输出“是否停止循环”概率的小网络 | Ouro 使用；Huginn 和改造式循环不使用 |
| 退出阈值 q | Ouro 推理时使用的累计退出概率阈值 | q 越小越早停止；q=1 时通常要到最后一步 |
| 熵正则项 | 鼓励退出分布保持分散的惩罚项 | 防止所有退出概率集中到最后一个循环步 |
| 输入特征 e | 前置段输出的、在每个循环步重新注入循环核心段的表示 | Huginn 和改造式循环使用；Ouro 不重复注入 |
| 随机初始状态 s0 | 第一次循环前从随机分布采样的状态 | Huginn 和改造式循环使用；Ouro 不使用 |
| 线性适配器 | 把当前状态和输入特征 e 拼接后压回原宽度的线性层 | Huginn 和改造式循环使用 |
| Ouro 的第一阶段 / 第二阶段 | 第一阶段联合训练语言模型和退出门；第二阶段冻结语言模型，只训练退出门 | 论文称 Stage I / Stage II |
| 键值缓存（KV cache） | 逐词生成时缓存历史词元的注意力键和值 | 大小随层数、循环展开层数和上下文长度增长 |
| 前缀填充（prefill） | 一次处理输入提示，建立第一轮缓存 | 与逐词生成相对 |
| 逐词生成（decode） | 每次生成一个词元，并读取历史缓存 | 与前缀填充相对 |
| 截断反传 | 只对最近若干循环步计算梯度，更早的循环只做前向 | 用于控制训练显存 |
| 前置段 / 循环核心段 / 读出段 | prelude / core / coda 的中文写法 | Huginn 和改造式循环使用；Ouro 不采用这种切分 |
| 层手术 | 从已有模型中选择并删除部分层，再组合成前置段、循环核心段和读出段的做法 | 改造式循环使用 |
| 层步 | 一层在某个循环步中的一次执行 | 循环模型按层步展开后会有多个缓存层 |
| 浮点运算次数 | 模型做训练或推理所需的浮点运算数量，用于估算计算量 | 这里不使用英文缩写 |
| 批大小 | 一次同时处理的输入条数 | 批大小越大，缓存和并行计算的压力越高 |
| 零样本 KL 退出 | 不训练退出头，直接比较相邻两步输出分布的 KL 散度 | Huginn 使用 |
| KL 散度 | 衡量两个概率分布差异的量；数值越小，两个分布越接近 | 这里比较相邻两次循环的下一个词元分布 |
| 有效参数 | 把循环核心段的参数按循环次数重复计入后的参数量 | 只用于估算计算量，不是权重内存 |
| 循环次数 r / num_steps | 训练或推理时循环核心段执行的次数 | 训练时 r 可以随机，推理时 num_steps 是设定值 |
| 循环课程 | 训练时把循环次数从较小值逐步提高到目标值的安排 | 改造式循环使用 |
| GiB | 二进制吉字节，1 GiB = 1024³ 字节 | 用于缓存大小的估算 |
| ARC / Arc-C | 艾伦人工智能研究所的推理挑战赛数据集，Arc-C 是其较难子集 | 用于衡量常识推理；本文只引用 Huginn 的循环稳定性结果和改造式循环的通用能力恢复结果 |

## 2. 模型结构与循环位置

下面三张图分别画三个模型，避免把三套结构挤在同一张图里。每张图都是整理图，不是论文原图；图中只画模块和主要连线，不画注意力、归一化等细节。颜色按模块类型区分：

| 颜色 | 代表的模块或步骤 |
|---|---|
| 蓝色 | Embedding Table（嵌入表） |
| 绿色 | 前置段（Prelude）、预训练初始化、通用数据恢复 |
| 橙色 | 循环核心段（Recurrent core）或共享层栈 |
| 紫色 | 读出段（Coda） |
| 红色 | 语言模型输出头（LM head）、最终损失 |
| 黄色 | 退出门（Exit gate）、退出判断、退出门训练 |
| 青色 | 线性适配器（Adapter） |
| 灰色 | 输入、输出、输入特征 e、随机初始状态、训练步骤、随机抽取、冻结步骤、键值缓存 |

**图 1 Ouro：整组层栈循环 4 次**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef embedding fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a;
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef exitgate fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12;
  classDef cache fill:#e2e8f0,stroke:#475569,stroke-width:2px,color:#1e293b;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  O1["输入词元"]:::data --> O2["Embedding Table<br/>嵌入表"]:::embedding
  O2 --> O3["共享 Transformer 层栈<br/>循环核心（24 / 48 层）"]:::recurrent
  O3 --> O4["语言模型输出头<br/>每一步都有"]:::lmhead
  O3 --> O5["退出门<br/>每一步都有"]:::exitgate
  O4 --> O6["下一个词元预测"]:::data
  O5 --> O7["继续 / 停止"]:::data
  O3 -.->|"同一组权重循环 4 次"| O3
  O3 -.-> O8["键值缓存<br/>每循环步一份"]:::cache
```

图中把语言模型输出头和退出门画成从循环核心分出的读出分支；实际每一步都会产生一份。Ouro 没有独立的前置段和读出段，整个 24/48 层栈都参与循环。

**图 2 Huginn：只循环中间 4 层**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef embedding fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a;
  classDef prelude fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d;
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef coda fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#581c87;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef adapter fill:#ccfbf1,stroke:#0f766e,stroke-width:2px,color:#134e4a;
  classDef cache fill:#e2e8f0,stroke:#475569,stroke-width:2px,color:#1e293b;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  H1["输入词元"]:::data --> H2["Embedding Table<br/>嵌入表"]:::embedding
  H2 --> H3["前置段（Prelude）<br/>2 层"]:::prelude
  H3 --> H4["输入特征 e"]:::data
  H4 --> H5["线性适配器（Adapter）"]:::adapter
  H6["随机初始状态 s0"]:::data --> H5
  H5 --> H7["循环核心段（Recurrent core）<br/>4 层"]:::recurrent
  H7 --> H8["读出段（Coda）<br/>2 层"]:::coda
  H8 --> H9["语言模型输出头（LM head）"]:::lmhead
  H9 --> H10["输出"]:::data
  H7 -.->|"循环 r 次；每次重新注入 e"| H5
  H7 -.-> H11["键值缓存<br/>按循环展开"]:::cache
```

核心段执行 r 次，每次把输入特征 e 和当前状态一起送入适配器；读出段只执行一次。

**图 3 Retrofitted Recurrence：改造已有模型**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef embedding fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a;
  classDef prelude fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d;
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef coda fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#581c87;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef adapter fill:#ccfbf1,stroke:#0f766e,stroke-width:2px,color:#134e4a;
  classDef cache fill:#e2e8f0,stroke:#475569,stroke-width:2px,color:#1e293b;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  R1["已有稠密模型"]:::data --> R2["层手术：删除中间层"]:::data
  R2 --> R3["Embedding Table<br/>嵌入表"]:::embedding
  R3 --> R4["前置段（Prelude）"]:::prelude
  R4 --> R5["输入特征 e"]:::data
  R5 --> R6["线性适配器（Adapter）"]:::adapter
  R7["随机初始状态 s0"]:::data --> R6
  R6 --> R8["循环核心段（Recurrent core）"]:::recurrent
  R8 --> R9["读出段（Coda）"]:::coda
  R9 --> R10["语言模型输出头（LM head）"]:::lmhead
  R10 --> R11["输出"]:::data
  R8 -.->|"循环 num_steps 次；每次重新注入 e"| R6
  R8 -.-> R12["键值缓存<br/>按层步展开"]:::cache
```

前置段、循环核心段和读出段来自已有模型，中间层被删除；核心段执行 num_steps 次，每次重新注入 e；读出段只执行一次。

三张图合起来看，只有 Ouro 在每个循环步后面接语言模型输出头和退出门；Huginn 和改造式循环只在最终读出段之后使用输出头。Ouro 没有独立的前置段和读出段；它只在一开始把词元送进层栈。Huginn 和改造式循环在每个循环步都重新注入前置段输出的输入特征 e，因此即使循环很多次，输入条件也不会被完全丢掉。

| 项目 | Ouro | Huginn | Retrofitted Recurrence |
|---|---|---|---|
| 论文版本 | arXiv:2510.25741v6 | NeurIPS 2025 spotlight camera-ready；对应 arXiv:2502.05171v2 | COLM 2026 camera-ready；对应 arXiv:2511.07384v1 |
| 模型规模 | 1.4B / 2.6B | 3.5B | 1B 级模型；TinyLlama 的唯一参数约 0.705B（不含嵌入层和输出头） |
| 循环对象 | 完整的 24 / 48 层栈 | 8 层中的中间 4 层核心段 | 从已有模型选出的循环核心段 |
| 真实层数 | 1.4B 为 24 层；2.6B 为 48 层（由 24 层复制后继续训练） | 前置段 2 层、核心段 4 层、读出段 2 层，共 8 层 | TinyLlama 为 4/8/4；Llama 与 OLMo 为 4/6/4；中间层被删除 |
| 循环次数 | 训练 4 步；推理时论文扫描 1–8 步 | 训练时随机，均值 32；推理可到 64、128、1024 步 | 训练时随机，均值可为 4、8、16、32；推理 `num_steps` 可到 32 |
| 有效层数或层评估次数 | 每词元 96 / 192 层评估 | r=32 时 132 个有效层；r=1024 时 4100 个有效层 | TinyLlama 在 r=4/32 时为 40/264 层评估；Llama 为 32/200 |
| 输入注入 | 只在入口注入 | 每个循环步重新注入输入特征 e | 每个循环步重新注入输入特征 e |
| 初始状态 | 由嵌入层给出，没有额外的随机初始状态 | 随机采样初始状态 | 随机采样初始状态 |
| 每步输出 | 每一步都有输出头 | 只有最终读出段之后有输出头 | 只有最终读出段之后有输出头 |

## 3. 训练流程与监督方式

下面三张图分别画三个模型的训练流程，颜色约定同第 2 节。每张图都是整理图，不是论文原图。

**图 4 Ouro 训练**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef exitgate fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  OT1["同一输入执行 4 个循环步"]:::recurrent
  OT1 --> OT2["每一步计算下一个词元损失"]:::lmhead
  OT1 --> OT3["每一步计算退出概率"]:::exitgate
  OT2 --> OT4["按退出概率加权各步损失<br/>再加熵正则项"]:::lmhead
  OT3 --> OT4
  OT4 --> OT5["联合训练语言模型和退出门"]:::data
  OT5 --> OT6["冻结语言模型"]:::data
  OT6 --> OT7["用相邻步的损失下降<br/>训练退出门"]:::exitgate
```

**图 5 Huginn 训练**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  HT1["随机抽取循环次数 r"]:::data
  HT1 --> HT2["更早的循环只做前向"]:::recurrent
  HT2 --> HT3["最后最多 8 个循环步计算梯度"]:::recurrent
  HT3 --> HT4["只在最终读出段<br/>计算下一个词元损失"]:::lmhead
```

**图 6 Retrofitted Recurrence 训练**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef prelude fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d;
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  RT1["从已有模型删层<br/>加入适配器"]:::data
  RT1 --> RT2["用预训练权重初始化"]:::prelude
  RT2 --> RT3["按循环课程<br/>逐步提高循环次数"]:::recurrent
  RT2 -.->|"可选：通用能力恢复"| RT4["先用通用数据训练"]:::prelude
  RT4 --> RT3
  RT3 --> RT5["随机抽取循环次数"]:::recurrent
  RT5 --> RT6["最后最多 8 步<br/>计算梯度"]:::recurrent
  RT6 --> RT7["只在最终读出段<br/>计算下一个词元损失"]:::lmhead
```

图 4–6 中，Ouro 的“熵正则项”用来鼓励退出分布保持分散，避免训练早期把所有概率都压到最后一个循环步。Ouro 的第二阶段冻结语言模型，只训练退出门；它的监督信号是相邻循环步的损失下降量，而不是任务准确率。Huginn 和改造式循环没有每一步的输出头，也没有退出监督；它们只要求最终读出段的输出匹配下一个词元。Huginn 论文写逐条样本抽取循环次数；公开训练代码按小批次同步抽取。

| 对比项 | Ouro | Huginn | Retrofitted Recurrence |
|---|---|---|---|
| 每步输出头 | 每一步都有 | 无，只有最终读出段 | 无，只有最终读出段 |
| 损失位置 | 每一步 | 最终输出 | 最终输出 |
| 循环次数 | 固定 4 步；早期 8 步训练不稳定，后来降到 4 步 | 随机抽取，均值 32 | 随机抽取，均值 4/8/16/32；另有循环课程 |
| 梯度范围 | 4 个循环步都参与训练；未见截断反传的说明 | 最后最多 8 步 | 最后最多 8 步 |
| 退出监督 | 有：第一阶段联合训练，第二阶段单独训练退出门 | 无 | 无 |
| 数据课程 | 多阶段数据配方：网页、数学与代码、长上下文、指令数据 | 没有数据阶段课程 | 循环次数课程；另有“先通用数据、后任务数据”的恢复实验 |

Ouro 的 2.6B 模型不是从随机初始化直接训练 48 层，而是把 1.4B 的 24 层复制到 48 层后继续训练。Huginn 和改造式循环都使用随机初始状态；Ouro 没有这个随机初始状态。这个差别会影响推理的随机性：Huginn 和改造式循环在相同输入、相同循环次数下也可能得到不同输出，Ouro 的前向结果则是确定的。

## 4. 推理流程与停止条件

下面三张图分别画三个模型的推理流程，颜色约定同第 2 节。每张图都是整理图，不是论文原图；图中画的是论文定义的规则，公开代码是否真的按这个规则提前停止，见第 5 节。

**图 7 Ouro 推理**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef exitgate fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  O1["输入提示"]:::data --> O2["每一步都有<br/>下一个词元预测和退出概率"]:::lmhead
  O2 --> O3{"累计退出概率达到阈值 q？"}:::exitgate
  O3 -->|"否"| O4["继续执行同一组层栈"]:::recurrent
  O4 --> O2
  O3 -->|"是"| O5["用该步隐状态<br/>预测下一个词元"]:::lmhead
```

**图 8 Huginn 推理**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef exitgate fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  H1["输入提示"]:::data --> H2["循环核心段执行 r 次"]:::recurrent
  H2 --> H3["比较相邻两次循环的<br/>下一个词元分布"]:::lmhead
  H3 --> H4{"KL 散度小于阈值？"}:::exitgate
  H4 -->|"否"| H2
  H4 -->|"是"| H5["停止当前词元的循环"]:::exitgate
```

**图 9 Retrofitted Recurrence 推理**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef coda fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#581c87;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  R1["输入提示"]:::data --> R2["设定固定 num_steps"]:::data
  R2 --> R3["循环核心段执行<br/>num_steps 次"]:::recurrent
  R3 --> R4["读出段（Coda）"]:::coda
  R4 --> R5["语言模型输出头（LM head）"]:::lmhead
  R5 --> R6["输出"]:::data
```

| 项目 | Ouro | Huginn | Retrofitted Recurrence |
|---|---|---|---|
| 停止方式 | 学习到的退出门，配合阈值 q | 零样本 KL 阈值 | 固定 `num_steps` |
| 自适应粒度 | 每个词元 | 每个词元 | 无；整个请求使用同一个循环次数 |
| 公开实现 | 论文定义了累计退出概率；公开的 Hugging Face 与 vLLM 实现先把 4 步跑满，再选择隐状态；默认阈值 1.0 等价于固定 4 步 | 公开的自适应路径要求批大小为 1；论文没有给平均步数、显存或实际耗时 | 没有退出逻辑；推理时固定深度 |
| 每词元计算 | 96 / 192 层评估 | 8 + 4r 层；r=32 时为 132 层 | TinyLlama 在 r=4/32 时为 40/264 层；Llama 为 32/200 |
| 推理随机性 | 前向确定 | 初始状态随机 | 初始状态随机 |

三篇对“自适应”的支持程度不同：

- Ouro 的退出是训练目标的一部分，但公开实现没有把提前停止变成实际节省，论文也没有报告实际耗时。
- Huginn 的退出没有经过训练，只是利用相邻循环步的输出分布趋于接近这一现象；它也没有报告实际的吞吐量提升。
- 改造式循环没有退出机制，`num_steps` 由调用方设定，不能按词元自动缩短。

因此，只有 Ouro 的退出机制是“训练出来的策略”；Huginn 的退出是“事后判断”；改造式循环则是“固定深度”。

## 5. 计算量与键值缓存

| 项目 | Ouro | Huginn | Retrofitted Recurrence |
|---|---|---|---|
| 权重内存 | 1.4B / 2.6B | 3.5B | 1B 级 |
| 每词元计算 | 4 次完整层栈 | r 次循环核心段，加上前置段和读出段 | `num_steps` 次循环核心段，加上前置段和读出段 |
| 训练数据 | 7.7T 词元 | 约 800B 词元 | 约 50B 数学语料；通用能力恢复实验为 26B + 26B |
| 键值缓存 | 原始为 4 份；论文的逐词生成实验比较了“只留最后一步”和“四步平均”，可把持久缓存降到 1 份；前缀填充阶段仍需 4 份 | 每个核心层在每个循环步各有一份；用固定槽位覆盖；论文只报告准确率，没有报告显存或延迟 | 每个层步各有一份；没有共享；按配置估算，OLMo 在 3.2 万词元上下文、32 步时约 50 GiB/序列 |
| 公开实现 | 公开的 Hugging Face 与 vLLM 实现仍按循环步保存 4 份缓存，没有实现论文的缓存共享或提前停止 | 有缓存共享的准确率实验，但没有把缓存分成可调度的块、没有把不同请求合在一起连续处理、也没有请求之间的隔离；自适应路径的批大小为 1 | 没有缓存共享；论文声称增加循环不增加推理内存，但公开实现按层步保存缓存，与该声明不一致 |

这里有两个容易误读的地方：

1. **参数效率指权重内存，不是每词元计算。** 1.4B 的 Ouro 循环 4 次后每词元做 96 层评估；3.5B 的 Huginn 在 r=32 时有 132 个有效层；1B 的改造式循环在 32 步时，TinyLlama 有 264 层评估、Llama 有 200 层评估。权重只存一份，但计算、激活和缓存都随循环次数增长。
2. **Ouro 的 4 倍缓存缩减只覆盖逐词生成阶段的持久缓存。** 前缀填充阶段仍要算、存 4 份，峰值内存不会按同样比例下降；论文没有把峰值和持久缓存的区别单独测量。

## 6. 证据强度与比较方式

| 对比点 | Ouro | Huginn | Retrofitted Recurrence |
|---|---|---|---|
| 主要对照 | 与 4B、8B、12B 级稠密模型比较；数据量、训练配方和计算量不同 | 固定深度对照模型的训练词元数更少；主表不是等计算量比较；另有同 0.8T 词元的 32B OLMo-2 对照 | 与继续训练的稠密父模型比较训练计算量；另与编码—思考—解码（ETD）方法和多次采样投票比较 |
| 最强证据 | 7.7T 词元预训练的主结果、准确率与平均退出步数曲线、缓存策略的准确率表 | 1024 次循环时 ARC 仍保持稳定；r 增大时多个任务有收益 | 在相同训练计算量下，数学基准优于继续训练的稠密父模型；覆盖三个 1B 级模型家族 |
| 主要限制 | 不是等数据、等计算量比较；公开实现没有实现提前停止和缓存共享；没有实际耗时 | 不是等计算量比较；r=32 时生成速度只有 201 词元/秒，低于 32B OLMo-2 的 283 词元/秒；同样词元数下 32B 模型更强 | 单次实验，没有多种子方差；通用能力恢复实验多用了 26B 词元；缓存声明与公开实现冲突 |

Ouro 的胜负统计需要单独说明：1.4B 对 Qwen3-4B 在 12 项基准中是 4 胜 8 负，对 Gemma3-4B 是 10 胜 1 平 1 负；2.6B 对 Qwen3-8B 是 6 胜 6 负，对 Gemma3-12B 是 9 胜 3 负。因此，“1.4B 接近 4B”或“2.6B 接近 8B”只对部分对照模型和部分任务成立，不能读成所有基准都接近或超过。

Huginn 的比较方式也要单独说明：它的主表不是等计算量比较；同 0.8T 词元训练的 OLMo-2-32B 在 8 个指标上全部高于 Huginn r=32。Huginn 的 r=32 生成速度为 201 词元/秒，32B OLMo-2 为 283 词元/秒，7B 模型为 917 词元/秒。循环深度买到了更多内部计算，但没有在每词元计算上占优。

改造式循环是三者中唯一给出同训练计算量对照的（论文用浮点运算次数估算训练计算量）：它在 1B 级模型和约 50B 词元的设置下，数学基准优于继续训练的稠密父模型。不过，它的通用能力恢复实验把两阶段模型的 52B 词元与单阶段模型的 26B 词元相比，Arc-C 提高约 5 个百分点，这个提升不能只归因于数据顺序；论文没有给出相同总词元数的对照。它的结论也只覆盖 1B 级、约 50B 词元的规模。

## 7. 三条路线的关系与取舍

从方法来源看，Huginn 和改造式循环是一对。改造式循环沿用了 Huginn 的前置段、循环核心段、读出段、随机循环次数和最后最多 8 步反传，再加三件事：对已有模型做层手术、用预训练权重初始化、用循环课程和恢复数据降低改造成本。它没有提出新的循环对象，主要解决“已有稠密模型怎么改造”的问题。

Ouro 是另一条路线。它循环完整层栈，每一步都接输出头并计算损失，再训练退出门。它比 Huginn 多了每步监督和退出监督，代价是每步都要过语言模型输出头，训练和实现都更复杂；它只训练 4 步，超过 4 步的外推在多数任务上会下降。

可以按以下条件选择：

- 需要在固定权重内存下获得更强的推理结果，并且希望按词元分配循环深度：Ouro 的方案最完整；但部署端必须真正支持提前停止，否则退出门只相当于“选哪一步的隐状态”。
- 需要把测试时计算放进中间核心段的反复执行，并希望展开到很深的循环：Huginn 的方案更直接；但要接受高循环次数带来的计算、缓存和延迟。
- 已经有一个训练好的稠密模型，想用较少的训练计算把它改造成循环模型：改造式循环的成本最低；它没有自适应退出，缓存也最不成熟。
- 如果目标是完整的推理服务：三篇都还缺少“准确率、平均步数、显存、首词延迟、批处理吞吐”同时报告的部署证据。Ouro 和 Huginn 有模型侧的缓存或退出实验，改造式循环没有做缓存共享。

## 8. 共同结论与边界

1. 三篇都证明了“同一组权重可以反复执行”，但没有证明循环模型在相同计算量下优于稠密模型。Ouro 和 Huginn 的主结果都不是等计算量比较；改造式循环只有 1B 级、约 50B 词元的同计算量证据。
2. 三篇都报告了参数效率，但参数效率是权重内存效率。每词元计算、训练计算、键值缓存和激活都会随循环次数增加。
3. 只有 Ouro 的退出是训练出来的；Huginn 的退出是零样本判断；改造式循环没有退出。三者的“自适应”能力不能混为一谈。
4. 公开代码与论文声明之间仍有差距：Ouro 的提前停止和缓存共享没有在公开实现中实现；Huginn 的自适应路径批大小为 1，缓存共享没有端到端耗时；改造式循环的缓存随层步增长。
5. 这三篇的草稿—验证式投机解码内容没有作为本文的比较对象。Ouro 和 Huginn 只有设计设想，改造式循环没有相关章节；相关内容由领域主题页单独维护。

## 9. 证据入口

- [Ouro 精读](../papers/ouro.md)：共享层栈、每步输出头、退出门的两个训练阶段、7.7T 词元训练、缓存共享和公开代码核对。
- [Huginn 精读](../papers/huginn.md)：前置段/循环核心段/读出段、随机循环次数、截断反传、零样本 KL 退出、缓存共享、1024 步稳定性和实际生成速度。
- [Retrofitted Recurrence 精读](../papers/retrofitted-recurrence.md)：层手术、预训练初始化、循环课程、通用能力恢复、同训练计算量对照、编码—思考—解码与多次采样投票比较。
- [Paper index](../evidence/paper-index.md)：三篇 Paper 的版本、选择理由、代码与评审核对状态。
- [Figure inventory](../evidence/figure-inventory.md)：三篇 Paper 原论文图表的页码、完整图注、裁剪范围和逐图检查记录。
- [循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)：草稿—验证设想与投机解码领域的边界。
