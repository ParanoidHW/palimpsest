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

# 大规模循环 Transformer 的三种范式：Inkling 2 Mini、GLM-5.4 与 MiMiMo

> [!info] 文档关系
> - 文档类型：Survey
> - 领域入口：[Loop Transformers README](../README.md)
> - 相关 Survey：[三种基础循环 Transformer 方案对比](loop-transformer-base-models.md)
> - 相关 Paper：[Ouro](../papers/ouro.md) · [Huginn](../papers/huginn.md) · [Retrofitted Recurrence](../papers/retrofitted-recurrence.md)
> - 证据索引：[Paper index](../evidence/paper-index.md)
> - 范围说明：大规模模型部分以官方模型卡、厂商技术文档和 arXiv 论文为来源；这三个模型目前还没有建立 canonical Paper。
>
> 阅读提示：本文的示意图使用 Mermaid 文本绘制，在 Obsidian 的阅读视图或实时预览中显示。

## 修订信息

- 当前文档版本：`1.0.0`
- 当前修订 ID：`rev-large-loop-models-survey-initial-20261228`
- 当前修订时间：`2026-12-28T20:04:00+08:00`
- 修订类型：`initial`
- 前序修订：无
- 依据：Inkling 2 Mini 的 Hugging Face 模型页、官方模型卡与 vLLM/SGLang 推理文档；GLM-5.4 的 Hugging Face 模型页与 Z.ai 官方文档；MiMiMo 的 arXiv:2612.13385v1 论文。本文没有独立重跑训练或推理。

| 修订 ID | 文档版本 | 时间 | 类型 | 变更摘要 | 依据 | 对结论影响 |
|---|---|---|---|---|---|---|
| `rev-large-loop-models-survey-initial-20261228` | `1.0.0` | `2026-12-28T20:04:00+08:00` | `initial` | 新建大规模循环 Transformer 的范式综述：Inkling 2 Mini、GLM-5.4、MiMiMo，并与三种基础模型对比 | 官方模型卡/文档、vLLM/SGLang 文档、arXiv:2612.13385v1 | 无（初始交付） |

## 0. 范围与结论

本文总结三份大规模循环 Transformer 的公开材料，并与已经整理的 Ouro、Huginn、Retrofitted Recurrence 对比。这里的“大规模”指参数和专家规模在数十亿到数千亿之间，而不是指循环次数更多；实际上，这三个大规模模型的循环次数都比 Huginn 和改造式循环少。

三份材料的范式可以先压成三句话：

1. **Inkling 2 Mini**：从预训练开始就带循环的原生循环模型。24 层分成前置段 6 层、循环核心 12 层、读出段 6 层；核心执行 3 遍。三遍都从前置段输出出发，后一遍通过门控消息读取前一遍，不直接把前一遍的隐藏状态当作下一遍的输入。
2. **GLM-5.4**：把已经训练好的 GLM-5 基座改造成循环模型。中间 28 层执行 2 遍，用每词元门控控制每遍写入残差流的幅度；第二遍复用第一遍选出的稀疏键值缓存，并保留自己的滑动窗口缓存。
3. **MiMiMo**：在一个 700B 混合专家模型的第二遍循环中，只共享专家，不共享注意力、路由器和归一化。它用 0.74% 的额外参数，达到与增加 38% 参数的深度扩增相当的效果。

把三者放在一起看，大规模阶段的共同变化是：**从稠密模型转向混合专家模型，从整组层栈循环转向中间大块循环，从很多遍循环转向 2–3 遍循环，并把权重共享和键值缓存当成模型设计的一部分**。小模型阶段最激进的“把循环拉到 32 遍甚至 1024 遍”和“训练一个退出门按词元停止”，并没有成为这三个大规模模型的默认方案。

## 1. 统一术语与颜色

| 名称 | 本文含义 |
|---|---|
| B / T / M | B 表示十亿参数，T 表示万亿词元，M 表示百万。例如 26.4B 是 264 亿参数，1M 上下文是约 100 万词元。 |
| 层应用 / 层执行 | 一层在一个词元上执行一次；循环模型按循环次数展开后会有多次层应用。 |
| HySparse2 | 小米 MiMo 系列使用的混合注意力与混合专家架构；本文只沿用论文和官方材料的名称。 |
| 混合专家（MoE） | 每层有一组“专家”网络，每个词元只被路由到其中一部分，因此总参数大、每次前向使用的参数少。 |
| 总参数 / 激活参数 | 总参数是实际保存的全部参数；激活参数是一次前向中被路由到的专家和公共层参数。 |
| 键值缓存（KV cache） | 逐词生成时缓存历史词元的注意力键和值，避免每个新词元都重算全部历史。 |
| 键值桥接 / 复用 | 交叉解码器读取自解码器已经算出的键值，而不是重新计算。 |
| 稀疏注意力索引 | 稀疏注意力先选出一小部分历史位置，再只对这些位置计算注意力；索引复用表示第二遍直接使用第一遍选出的位置。 |
| 智能体任务轨迹 | 模型在多个工具调用和中间步骤中完成一次任务的记录。 |
| 监督微调（SFT） | 用标注数据继续训练模型，让它学会特定任务或对话格式。 |
| 强化学习（RL） | 用奖励信号继续训练模型；本文只在说明 Inkling 2 Mini 的后训练时使用这个词。 |
| 前置段 / 循环核心 / 读出段 | prelude / core / coda 的中文写法。前置段把输入变成中间表示，循环核心被重复执行，读出段把结果变回预测。 |
| 消息传递 | 后一遍循环不直接读取前一遍的完整隐藏状态，而是通过一个学出来的门控，把前一遍的部分信息合并到当前遍的输入里。 |
| 专家共享循环 | 循环的两遍使用同一组专家，但注意力、路由器和归一化各自保留一份权重。 |
| 深度扩增（depth upcycling） | 把一段层复制一份，并给复制份独立的权重；它增加深度，但不共享权重。 |
| 等参数对比 | 两个模型的参数数量相同，只比较循环带来的变化。 |
| 一次尝试（rollout） | 模型对一道任务的一次完整作答；MiMiMo 用它统计通过率和生成的词元数。 |
| DSpark 草稿头 | Inkling 2 Mini 自带的一个 3 层草稿模型，用于草稿—验证式解码；它不是循环核心的一部分。 |

颜色按模块类型区分：

| 颜色 | 代表的模块或步骤 |
|---|---|
| 蓝色 | Embedding Table（嵌入表） |
| 绿色 | 前置段、GLM-5 前部未循环层 |
| 橙色 | 循环核心段 |
| 紫色 | 读出段、GLM-5 后部未循环层 |
| 红色 | 语言模型输出头 |
| 黄色 | 门控、消息门、更新门 |
| 灰色 | 输入、输出、键值缓存、稀疏注意力索引 |
| 粉色 | 共享专家（MiMiMo） |

## 2. 三种范式

### 2.1 Inkling 2 Mini：从预训练开始的原生循环

Inkling 2 Mini 是 26.4B 总参数、约 3.4B 激活参数的多模态混合专家模型，支持 100 万词元的上下文，三次循环合计约 5.4B 激活参数。它有 24 层，分成四个 6 层块：前置段是层 0–5，循环核心是层 6–17，读出段是层 18–23。核心执行 3 遍，因此每个词元经历 48 次层应用，而不是 24 次。[^1]

它的循环不是“把上一遍的隐藏状态直接传给下一遍”。三遍循环都从前置段的输出出发；第二遍和第三遍只通过消息读取前一遍的信息。每条消息由前一遍的两个 6 层块产生，经过一个可学习的门控后，合并到当前遍的注意力输入或前馈输入中。每个核心子层有四类输入（查询、键、值、前馈），所以第二遍和第三遍各自要读取 48 条消息。[^2]

**图 1 Inkling 2 Mini 的结构**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  classDef embedding fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a;
  classDef prelude fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d;
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef coda fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#581c87;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef cache fill:#e2e8f0,stroke:#475569,stroke-width:2px,color:#1e293b;
  I1["输入：文本 / 图像"]:::data --> I2["Embedding Table<br/>与视觉编码器"]:::embedding
  I2 --> I3["前置段 Prelude<br/>层 0–5"]:::prelude
  I3 --> I4["循环核心<br/>层 6–17，第 1 遍"]:::recurrent
  I3 --> I5["循环核心<br/>层 6–17，第 2 遍"]:::recurrent
  I3 --> I6["循环核心<br/>层 6–17，第 3 遍"]:::recurrent
  I4 -->|"门控消息"| I5
  I5 -->|"门控消息"| I6
  I6 --> I7["读出段 Coda<br/>层 18–23"]:::coda
  I7 --> I8["语言模型输出头"]:::lmhead
  I8 --> I9["输出"]:::data
  I4 -.-> I10["循环核心每遍独立缓存<br/>全模型共 48 份"]:::cache
  I5 -.-> I10
  I6 -.-> I10
```

图 1 只画循环结构，不画每个 6 层块内部的注意力和前馈细节。每个核心层都是混合专家层，每个词元从 128 个专家中选择 8 个；每个核心层、每一遍都保留自己的键值缓存和卷积状态缓存，全模型合计 48 份键值缓存。[^3]

Inkling 2 Mini 还带一个 3 层的 DSpark 草稿头。它读取四个层访问的隐藏状态：前置段一次、第二遍和第三遍各一次、最终输出一次，用于草稿—验证式解码。这个草稿头不改变循环次数，也不属于循环核心。[^4]

它的研究版检查点 `TML-d24-varloop-research` 可以在启动时选择循环遍数，以及是否让三遍共享一份键值缓存；正式发布的 Inkling 2 Mini 是固定 3 遍。共享缓存时，后一遍会覆盖前一遍写入的键值，卷积状态缓存仍然按遍保留。[^5]

### 2.2 GLM-5.4：把预训练基座改造成循环模型

GLM-5.4 是约 750B 参数（Hugging Face 模型页标注为 754B）的混合专家模型，支持 100 万词元的上下文。官方把它定位为智能水平可与 2T–3T 参数模型相比的旗舰模型；这是厂商自述，本文没有独立验证。它没有从头训练循环模型，而是把已经训练好的 GLM-5 基座中的 28 层拿出来，执行两遍。官方文档明确说，同样的预训练计算预算下，从头训练的循环模型仍然落后于不共享权重的模型；因此他们选择在预训练基座上继续训练。[^6]

**图 2 GLM-5.4 的结构**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  classDef embedding fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a;
  classDef prelude fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d;
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef coda fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#581c87;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef cache fill:#e2e8f0,stroke:#475569,stroke-width:2px,color:#1e293b;
  G1["输入：文本 / 图像 / 视频"]:::data --> G2["Embedding Table"]:::embedding
  G2 --> G3["GLM-5 前部层<br/>（不循环）"]:::prelude
  G3 --> G4["中间 28 层<br/>第 1 遍"]:::recurrent
  G4 -->|"每词元门控更新"| G5["中间 28 层<br/>第 2 遍"]:::recurrent
  G5 --> G6["GLM-5 后部层<br/>（不循环）"]:::coda
  G6 --> G7["语言模型输出头"]:::lmhead
  G7 --> G8["输出"]:::data
  G4 -.-> G9["混合键值缓存<br/>全局共享 + 第二遍滑动窗口"]:::cache
  G5 -.-> G9
  G4 -.-> G10["稀疏注意力索引<br/>第二遍复用第一遍"]:::cache
  G5 -.-> G10
```

GLM-5.4 的第一遍先把全局上下文建起来，写入残差流时门控较小；第二遍在这个状态上继续细化，门控放大。这个门控是每个词元、每一遍各自学习的，它控制“这一遍写多少”，不控制“循环几遍”。官方文档说，模型仍可能陷入过长的“马拉松式思考”；按词元动态决定循环次数，是后续工作，不是 GLM-5.4 已经发布的功能。[^7]

键值缓存方面，第二遍不保存一份完整的上下文缓存。它复用第一遍选出的稀疏键值，同时保留第二遍自己的滑动窗口；第二遍还可以直接复用第一遍的稀疏注意力索引，避免重新计算索引。[^8]

在证据上，GLM-5.4 的官方材料报告了一个 30B 等参数对比：循环版本在总训练计算量只增加约 10% 的条件下取得更好的结果；在 GPQA-Diamond 和 MMLU-Pro 等任务上，平均输出长度下降 10%–14%。这些数字来自厂商文档，本文没有独立复现。[^9]

### 2.3 MiMiMo：只共享专家的整块循环

MiMiMo 是 arXiv:2612.13385v1 的研究模型，基于小米的 HySparse2 架构。它的基座是 700B 参数的混合专家模型，每个词元约激活 24B 参数，共 47 层：前 24 层是自解码器，后 23 层是交叉解码器。循环发生在自解码器的第 2–23 层，共 22 层；这 22 层执行两遍，因此每个词元的层执行次数从 47 次增加到 69 次。[^10]

**图 3 MiMiMo 的结构**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '18px'}, 'flowchart': {'useMaxWidth': false, 'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 10}}}%%
flowchart LR
  classDef data fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#334155;
  classDef embedding fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a;
  classDef prelude fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d;
  classDef recurrent fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12;
  classDef coda fill:#f3e8ff,stroke:#9333ea,stroke-width:2px,color:#581c87;
  classDef lmhead fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;
  classDef expert fill:#fce7f3,stroke:#be185d,stroke-width:2px,color:#831843;
  classDef cache fill:#e2e8f0,stroke:#475569,stroke-width:2px,color:#1e293b;
  M1["输入词元"]:::data --> M2["Embedding Table"]:::embedding
  M2 --> M3["Self-decoder 0–1<br/>前置段"]:::prelude
  M3 --> M4["Self-decoder 2–23<br/>第 1 遍"]:::recurrent
  M4 --> M5["Self-decoder 2–23<br/>第 2 遍<br/>独立注意力 / 路由 / 归一化"]:::recurrent
  M5 --> M6["Cross-decoder 24–46<br/>读出段"]:::coda
  M6 --> M7["语言模型输出头"]:::lmhead
  M7 --> M8["输出"]:::data
  M4 -.->|"两遍共用"| M9["共享专家<br/>约占被循环层参数 98%"]:::expert
  M5 -.->|"两遍共用"| M9
  M4 -.-> M10["键值缓存<br/>按层步"]:::cache
  M5 -.-> M10
```

图 3 中，第 2 遍读取第 1 遍的输出，属于“整块循环”；两遍的核心区别是共享什么：专家权重共用，注意力、路由器和归一化各自保留一份。论文把要循环的 22 层看作一个整体，而不是在每一层内部原地重复；它报告整块循环比逐层循环泛化更好。[^11]

论文比较了三种循环和一种不共享权重的深度扩增：

- 逐层循环：每一层原地执行两次，共享这一层的全部权重，不增加参数。
- 整块循环：22 层整体执行两次，两遍共享全部权重，不增加参数。
- 专家共享循环：22 层整体执行两次，两遍只共享专家，其余权重各自一份，参数增加 0.74%。
- 深度扩增：复制这 22 层，复制份拥有独立权重，参数增加 38%。

在 700B 模型上，专家共享循环的验证损失和留出损失最低，三个智能体任务上的通过率与深度扩增相当，但只用了后者约五十分之一的额外参数。[^12]

MiMiMo 的 700B 实验是“先有预训练基座，再加第二遍并做监督微调”，不是从头训练一个 700B 循环模型。论文用 87B 词元的智能体任务轨迹做监督微调，数据来源有 158 个，平均每条轨迹约 8.4 万词元，部分数据被重复训练到 8 次。它报告了三个结果：[^13]

- 参数效率：额外参数只有 0.74%，在三个智能体任务上与增加 38% 参数的深度扩增相当。
- 自正则化（self-regularizing）：在重复数据上，循环模型的训练损失比不循环模型高，但验证损失低 0.072（约 11%）；重复次数越多，这个优势越明显。
- 词元效率：通过率高 8.5–20.9 个百分点，同时每次尝试生成的词元少 11%–36%；在 DeepSWE 上通过率为 44.0%，不循环模型为 23.0%。

论文还把同样的循环方法放到一个 12 层、24B 参数的小模型上，做了继续预训练和从头训练。结果显示，在训练更重、重复数据更多的条件下，不共享权重的深度会增加过拟合，而循环模型超过深度扩增。作者据此认为，起到正则化作用的是“共享”，不是“深度本身”。[^14]

### 2.4 三种范式的对照

| 范式 | 代表 | 循环位置 | 循环次数 | 共享什么 | 训练路线 |
|---|---|---|---|---|---|
| 原生循环 | Inkling 2 Mini | 24 层中的中间 12 层 | 3 遍 | 循环核心的全部权重 | 从预训练开始就带循环 |
| 改造循环 | GLM-5.4 | GLM-5 基座中的中间 28 层 | 2 遍 | 28 层循环块的全部权重 | 在 GLM-5 基座上继续训练 |
| 专家共享循环 | MiMiMo | 自解码器第 2–23 层，共 22 层 | 2 遍 | 只共享专家 | 在 700B 基座上加入第二遍并做监督微调 |

## 3. 训练路线与证据

| 模型 | 规模与类型 | 训练路线 | 关键数据或实验 | 证据类型 |
|---|---|---|---|---|
| Inkling 2 Mini | 26.4B 总参数、约 3.4B 激活参数的多模态 MoE | 从预训练开始带循环 | 专家从 384 个剪到 128 个后继续训练 1T 词元；完整预训练词元数未公开；后有监督微调和约 2.2T 词元的强化学习 | 官方模型卡、vLLM/SGLang 推理文档 |
| GLM-5.4 | 754B MoE，激活参数量未公开 | 从 GLM-5 基座继续训练 | 1B、4B、30B、750B 逐级验证；30B 等参数对比中训练计算量约多 10% | 官方文档、Hugging Face 模型页 |
| MiMiMo | 700B MoE，约 24B 激活参数 | 在 700B 基座上加入第二遍并做监督微调 | 87B 词元、158 个来源的智能体轨迹；三个智能体基准；另有 12 层、24B 的继续预训练和从头训练对照 | arXiv:2612.13385v1 |
| Ouro | 1.4B / 2.6B 稠密模型 | 从头预训练 | 7.7T 词元；每步输出头、退出门、两阶段门训练 | 单篇精读与论文 |
| Huginn | 3.5B 稠密模型 | 从头预训练 | 约 800B 词元；随机循环次数、最后最多 8 步反传、最终输出损失 | 单篇精读与论文 |
| Retrofitted Recurrence | 1B 级稠密模型 | 在现有 1B 模型上改造成循环模型 | 约 50B 数学词元；循环课程、通用能力恢复、同训练计算量对照 | 单篇精读与论文 |

## 4. 与三种小模型的对比

### 4.1 循环结构

| 模型 | 规模与类型 | 循环块 | 循环次数 | 共享什么 | 每次循环如何拿到输入或状态 |
|---|---|---|---|---|---|
| Ouro | 1.4B / 2.6B 稠密 | 完整 24 / 48 层栈 | 4 遍 | 整组层栈 | 只在入口送入嵌入；每一步都有语言模型输出头和退出门 |
| Huginn | 3.5B 稠密 | 8 层中的中间 4 层 | 随机，均值 32；推理可到 1024 | 循环核心 | 每个循环步重新注入前置段的输入特征 |
| Retrofitted Recurrence | 1B 级稠密 | 4/8/4 或 4/6/4 中的循环块 | 训练均值 4/8/16/32；推理 1–32 | 循环块 | 每个循环步重新注入输入特征 |
| Inkling 2 Mini | 26.4B MoE | 24 层中的中间 12 层 | 3 遍 | 循环核心 | 三遍都从前置段输出出发；后一遍读取前一遍的门控消息 |
| GLM-5.4 | 754B MoE | GLM-5 中的中间 28 层 | 2 遍 | 中间 28 层 | 第一遍状态进入第二遍；每词元门控控制写入幅度 |
| MiMiMo | 700B MoE | 自解码器第 2–23 层，共 22 层 | 2 遍 | 只共享专家 | 第二遍读取第一遍的输出 |

### 4.2 训练、自适应、缓存与证据

| 模型 | 训练路线 | 监督与自适应 | 键值缓存 | 主要证据 |
|---|---|---|---|---|
| Ouro | 从头预训练 | 每步输出头；学习到的按词元退出门 | 逐词生成阶段可把 4 份持久缓存降到 1 份；前缀填充仍需 4 份 | 论文、代码核对 |
| Huginn | 从头预训练 | 最终输出；零样本 KL 退出 | 固定槽位复用循环核心缓存；只有准确率实验 | 论文、代码核对 |
| Retrofitted Recurrence | 现有 1B 模型改造 | 最终输出；固定 `num_steps` | 没有共享；按层步保存 | 论文、代码核对 |
| Inkling 2 Mini | 从预训练开始带循环 | 最终输出；固定 3 遍；研究版可改遍数 | 每遍独立；共 48 份；研究版可选共享 | 模型卡、vLLM/SGLang 文档 |
| GLM-5.4 | 从 GLM-5 基座继续训练 | 最终输出；固定 2 遍；自适应深度是后续工作 | 第一遍稀疏键值全局共享 + 第二遍滑动窗口；稀疏索引复用 | 官方文档 |
| MiMiMo | 700B 基座加第二遍并做监督微调 | 最终输出；固定 2 遍 | 论文架构中有键值桥接/复用；循环缓存的独立服务数据未给 | arXiv 论文 |

## 5. 范式变化

把六个模型放在一起，可以看到六条变化。以下是本文的跨论文归纳，不是其中某一篇作者的单独结论。

1. **循环次数从“很多遍”收缩到“2–3 遍”。** Ouro 用 4 遍，Huginn 的均值是 32，改造式循环可到 32；三个大规模模型分别用 3、2、2 遍。大规模模型的重点不是把循环拉到极限，而是在很大的中间块上做少量循环。
2. **从稠密模型转向混合专家模型。** 三个大规模模型都是混合专家模型；小模型都是稠密模型。大规模模型的循环收益不能直接照搬到稠密模型，因为混合专家的路由和专家共享会改变参数与计算的比例。
3. **共享的单位从“整块权重”扩展到“只共享专家”。** Inkling 2 Mini 和 GLM-5.4 共享循环块的全部权重；MiMiMo 只共享专家，把注意力、路由器和归一化留给两遍各自一份。因为专家占循环层参数的绝大部分，这样做可以用很小的额外参数获得“两遍不同处理、专家仍共享”的效果。
4. **循环位置集中到中间大块。** Ouro 循环整组层栈，Huginn 循环 4 层，改造式循环循环 4–8 层；三个大规模模型分别循环 12、22、28 层。大规模模型都不循环整个模型，而是保留前置段和读出段。
5. **自适应深度没有成为大规模模型的默认功能。** Ouro 有训练出来的退出门，Huginn 有零样本 KL 退出；三个大规模模型都是固定 2–3 遍。GLM-5.4 的门控只控制每一遍更新多少，不控制循环几遍；官方把按词元动态决定循环次数列为后续工作。Inkling 2 Mini 的研究版可以改遍数，但正式发布版固定 3 遍。
6. **训练路线从“从头训练”转向“改造已训练模型”。** Ouro 和 Huginn 从头训练；Retrofitted Recurrence 改造 1B 稠密模型；GLM-5.4 改造 GLM-5 基座；MiMiMo 在 700B 基座上加入第二遍并做监督微调。Inkling 2 Mini 是从预训练开始就带循环的例外。GLM-5.4 的官方文档直接指出：在同样的预训练计算预算下，从头训练的循环模型仍然落后于不共享权重的模型。

## 6. 证据边界

1. **Inkling 2 Mini 和 GLM-5.4 以厂商材料为主。** 它们没有公开的同行评审论文；本文依据的是官方模型卡、官方技术文档和推理框架文档。官方给出的 30B 等参数对比、输出长度下降、与更大模型可比的结论，都需要独立复现后才能当作定论。
2. **GLM-5.4 的激活参数量没有公开。** 官方只说约 750B 规模，Hugging Face 模型页标注 754B 参数；每词元实际激活多少参数，公开材料没有给出。
3. **MiMiMo 是 700B 上的监督微调研究，不是从头训练的 700B 循环模型。** 它的受控对比很强，但主实验的起点是一个已经训练好的 700B 基座；12 层、24B 的继续预训练和从头训练只提供小规模补充证据。论文没有给出独立复现、服务延迟或完整训练成本。
4. **任务不同。** 小模型主要看数学、代码和通用语言基准；Inkling 2 Mini 看多模态和长上下文，GLM-5.4 看长链推理和 100 万词元上下文，MiMiMo 看智能体任务。不能把不同任务的分数直接横向比较。
5. **参数效率仍然只是权重内存效率。** 三个大规模模型都在减少“需要保存的权重”，但每个词元仍要经过 2–3 遍很大的中间块。循环次数少，不代表每词元计算少；GLM-5.4 和 Inkling 2 Mini 仍然需要额外的键值缓存和推理优化。
6. **自适应深度仍是开放问题。** 小模型已经展示了学习式退出和零样本退出的可能，但三个大规模模型的生产配置都是固定深度。按词元动态决定循环次数，目前更像研究问题，不是大规模模型的默认能力。

## 7. 来源

- Inkling 2 Mini：[Hugging Face 模型页](https://huggingface.co/thinkingmachines/Inkling-2-Mini)、[Thinking Machines 模型卡](https://thinkingmachines.ai/model-card/inkling-2-mini/)、[vLLM 的循环模型支持说明](https://vllm-project.github.io/2026/11/20/inkling2-mini)、[SGLang 的 Inkling 2 Mini 说明](https://docs.sglang.io/cookbook/autoregressive/ThinkingMachines/Inkling-2-Mini)。
- GLM-5.4：[Hugging Face 模型页](https://huggingface.co/zai-org/GLM-5.4)、[Z.ai 官方文档](https://docs.z.ai/guides/llm/glm-5.4)、[Z.ai 官方博客](https://z.ai/blog/glm-5.4)。
- MiMiMo：[arXiv:2612.13385v1](https://arxiv.org/abs/2612.13385)，*Scaling Looped Language Models: Regularization and Efficiency in Depth*。
- 小模型对照：[三种基础循环 Transformer 方案对比](loop-transformer-base-models.md)、[Ouro 精读](../papers/ouro.md)、[Huginn 精读](../papers/huginn.md)、[Retrofitted Recurrence 精读](../papers/retrofitted-recurrence.md)。

第三方整理只用于交叉核对，不替代官方材料：

- [Sebastian Raschka 的 Inkling 2 Mini 架构整理](https://sebastianraschka.com/llm-architecture-gallery/models/inkling-2-mini/)：汇总了 26.4B 总参数、3.4B 激活参数、三次循环 5.4B、48 次层应用、专家剪枝、1T 词元继续训练和 2.2T 词元强化学习等信息。
- [Lambda 的循环 Transformer 对比](https://lambda.com/blog/looped-transformers-more-depth-per-parameter)：把 Inkling 2 Mini 归为从预训练开始带循环，把 GLM-5.4 归为在 GLM-5 基座上继续训练，并给出了训练计算量和权重内存的对比视角。

[^1]: Inkling 2 Mini 的层数、激活参数和三次循环的 5.4B 激活参数，见官方模型卡与 vLLM 说明；vLLM 说明取整为 26B 总参数、3.5B 激活参数，第三方架构整理给出 26.4B 总参数、3.4B 激活参数、5.4B 三次循环合计。本文采用后一组较细的数字。
[^2]: 三遍都从前置段输出出发、后一遍读取前一遍消息、每个核心子层四类输入，见 vLLM 的 Inkling 2 Mini 说明与 Thinking Machines 的模型卡。
[^3]: 每个核心层从 128 个专家中选择 8 个、每遍独立缓存、全模型 48 份缓存，见 vLLM 说明。
[^4]: DSpark 草稿头读取四个层访问，见 vLLM 说明。
[^5]: 可变循环检查点、启动时选择遍数和共享缓存，见 vLLM 的 variable-loop 说明与 SGLang 文档。
[^6]: GLM-5.4 的 28 层、两遍、GLM-5 基座改造和“从头训练的循环模型在同样预训练计算下落后”的表述，见 Z.ai 官方文档。
[^7]: 每词元门控、第一遍保守写入、第二遍放大写入、动态循环次数列为后续工作，见 Z.ai 官方文档。
[^8]: 混合键值缓存和稀疏注意力索引复用，见 Z.ai 官方文档。
[^9]: 30B 等参数对比和输出长度下降 10%–14%，见 Z.ai 官方文档。
[^10]: MiMiMo 的 700B、24B 激活、47 层、22 层循环块、69 次层执行，见 arXiv:2612.13385v1 §2 与 Figure 2。
[^11]: 整块循环优于逐层循环、只共享专家的对比，见 arXiv:2612.13385v1 §2–§3。
[^12]: 0.74% 额外参数、38% 深度扩增、三个智能体任务，见 arXiv:2612.13385v1 §1 与 §3。
[^13]: 87B 词元、158 个来源、8.4 万词元平均长度、重复训练、参数/正则/词元效率数字，见 arXiv:2612.13385v1 §2、§4、§5。
[^14]: 12 层、24B 的继续预训练和从头训练对照，见 arXiv:2612.13385v1 §2 与 Appendix C。
