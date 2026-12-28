# Loop Transformers

本目录保存循环 Transformer 的架构、训练、推理与系统分析。这里的核心问题是：同一组共享层块被重复执行多次时，计算深度、参数量、上下文缓存和草稿读出如何分开变化；这些性质又如何改变推理加速、服务的显存/带宽压力和评测方式。

## 阅读顺序

1. [三种基础循环 Transformer 方案对比](surveys/loop-transformer-base-models.md)：先看 Ouro、Huginn 与 Retrofitted Recurrence 在循环位置、每步监督、退出方式、计算与缓存、证据与比较方式上的区别。
2. [大规模循环 Transformer 的三种范式](surveys/large-loop-models.md)：再看 Inkling 2 Mini、GLM-5.4 与 MiMiMo 如何把循环推到 26B–754B 参数，以及它们和三种基础模型的差异。
3. [Huginn 精读](papers/huginn.md)：看 35 亿参数、8000 亿词元、4 层核心段循环 32 次如何把测试时计算写进隐藏状态；以及随机循环次数、截断反传、零样本分布差异退出（KL 散度）、键值缓存共享、1024 次循环的稳定性与 vLLM 生成速度。
4. [Ouro 精读](papers/ouro.md)：看预训练阶段用共享层栈循环 4 次，能否在固定权重内存下获得更强的推理；以及退出门、熵正则、第二阶段门训练、7.7 万亿词元多阶段数据与键值缓存共享。
5. [Retrofitted Recurrence 精读](papers/retrofitted-recurrence.md)：看如何用继续预训练把已有 10 亿参数稠密模型改造成循环模型；包括前置段/循环核心段/读出段层手术、泊松—对数正态采样与截断反传、循环课程、通用能力恢复（healing）数据课程、与编码—思考—解码（ETD）和多次采样投票的比较、层形状对比实验，以及键值缓存和浮点运算次数的边界。
6. [Floodgates 精读](papers/floodgates.md)：最后看浅循环如何一次生成多个候选未来词元，以及全深度训练、深层前缀缓存、按需调整草稿长度、可调验证预算和批量服务的证据。
7. [循环 Transformer 与投机推理](topics/looped-models-and-speculative-decoding.md)：理解 Huginn 的浅循环草稿/深循环验证（仅设计）、Ouro 的 §7.3 设想与 Floodgates 的投机方法分别如何与投机解码领域交叉，以及为什么这些论文都留在本领域、只在主题页与投机推理关联。
8. [Paper index](evidence/paper-index.md)：看当前收录、查重结果，以及与 LLM 基础模型、投机解码两个领域的边界。
9. [Figure inventory](evidence/figure-inventory.md)：核对 Huginn 的 37 个、Ouro 的 41 个、Floodgates 的 25 个与 Retrofitted 的 46 个已裁剪（另 12 个省略）原论文图表的页码、完整图注、裁剪范围和逐图检查记录。

## 文档索引

- Surveys：[三种基础循环 Transformer 方案对比](surveys/loop-transformer-base-models.md)，[大规模循环 Transformer 的三种范式](surveys/large-loop-models.md)
- Papers：[Huginn](papers/huginn.md)，[Ouro](papers/ouro.md)，[Retrofitted Recurrence](papers/retrofitted-recurrence.md)，[Floodgates](papers/floodgates.md)
- Topics：[循环 Transformer 与投机推理](topics/looped-models-and-speculative-decoding.md)
- Evidence：[Paper index](evidence/paper-index.md)，[Figure inventory](evidence/figure-inventory.md)

## 相关领域

- [Speculative Decoding](../speculative_decoding/README.md)：通用的草稿—验证规则、独立草稿模型、验证频率与服务部署。
- [Reasoning with Latent Thoughts](../llm_foundations/papers/reasoning-with-latent-thoughts.md)：循环 Transformer 的推理/潜在思维与循环深度缩放。
- [Research Paper 与领域覆盖矩阵](../../00_meta/research-paper-coverage-matrix.md)：新增/复用 Paper 前的查重入口。

## Obsidian Properties

本领域当前的 Huginn、Ouro、Retrofitted Recurrence 与 Floodgates Paper 使用统一 YAML Properties：

- 共同标签：`paper`、`collection/loop-transformers`、`domain/model-systems`、`status/deep-review`。
- Huginn 的研究问题与机制标签：`topic/latent-reasoning`、`method/recurrent-depth-language-model`。
- Ouro 的研究问题与机制标签：`topic/latent-reasoning`、`method/looped-language-model`。
- Retrofitted Recurrence 的研究问题与机制标签：`topic/latent-reasoning`、`method/retrofitted-recurrence`。
- Floodgates 的研究问题与机制标签：`topic/multi-token-prediction`、`method/looped-multi-token-drafting`。
- 独立属性：`document_type`、`domain`、`collection`、`review_status`、`canonical`，用于 Properties view 与程序化筛选。
- 搜索示例：`tag:#collection/loop-transformers` 查看本领域论文；`tag:#topic/latent-reasoning` 查看潜在推理分支；`tag:#topic/multi-token-prediction` 查看多词元预测分支；`tag:#method/recurrent-depth-language-model` 查看 Huginn 这一支；`tag:#method/retrofitted-recurrence` 查看 Retrofitted 这一支。

## 维护规则

- Huginn、Ouro、Retrofitted Recurrence 与 Floodgates 的 canonical owner 都留在本领域；与投机解码、LLM 基础模型方向的关系只通过 Topic 和 README 的跨域链接维护，不把四篇 Paper 复制或改归到 `speculative_decoding`。Huginn §5 的 self-speculative 设计、Ouro §7.3 的自投机设想与 Floodgates 的 self-speculative 方法只在 Topic 中关联；Retrofitted Recurrence 没有自投机章节，不新增 Topic 关联，也不登记为投机解码 Paper。
- 新增论文前先查覆盖矩阵；已有 canonical 分析时优先 `link-only` 或增量更新，不重复创建 Paper、资产或 slug。
- 三篇基础模型的跨论文比较由 [三种基础循环 Transformer 方案对比](surveys/loop-transformer-base-models.md) 维护；三篇大规模模型的比较由 [大规模循环 Transformer 的三种范式](surveys/large-loop-models.md) 维护；单篇机制、公式与实验数字仍以对应 Paper 或官方材料为准。
- 正式文档只引用 Git 跟踪的相对路径；过程工作区中的 PDF、源码归档、裁剪过程、QA 日志与检查点元数据不进入正式链接。
- 结论必须区分论文报告、代码/配置证据、独立复现与未验证项；跨论文结论进入 Survey 或 Topic，不把单篇实验数字写成领域事实。
