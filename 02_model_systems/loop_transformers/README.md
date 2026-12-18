# Loop Transformers

本目录保存循环 Transformer（looped Transformer / recurrent-depth language model）的架构、训练、推理与系统分析。这里的核心问题是：当同一组共享层块被重复执行 $R$ 次时，计算深度、参数量、上下文缓存和草稿读出如何解耦；这些性质又如何改变推理加速、服务的显存/带宽压力和评测口径。

## 阅读顺序

1. [Ouro 精读](papers/ouro.md)：先看“预训练阶段用共享层栈循环 4 次，能否在固定权重内存下获得更强的推理”，再看退出门、熵正则、Stage II 门训练、7.7T 多阶段数据、KV cache 共享与知识操纵证据。
2. [Floodgates 精读](papers/floodgates.md)：再看“浅循环如何一次草稿多个未来 token”，以及 all-depth training、deep prefix cache、elastic drafting、adaptive verification budget 和 batch serving 的证据。
3. [循环 Transformer 与投机推理](topics/looped-models-and-speculative-decoding.md)：理解 Ouro 的循环架构、Floodgates 的投机方法分别与投机解码领域的交叉线，以及为什么 Paper 留在本领域、只在 Topic 层与投机推理关联。
4. [Paper index](evidence/paper-index.md)：看当前收录、查重结果、与 `llm_foundations`/`speculative_decoding` 的边界。
5. [Figure inventory](evidence/figure-inventory.md)：核对 Ouro 的 Figure 1–23、Table 1–18（41 个）与 Floodgates 的 Figure 1–10、Table 1–15（25 个）的页码、caption、crop bbox 与 QA。

## 文档索引

- Papers：[Ouro](papers/ouro.md)，[Floodgates](papers/floodgates.md)
- Topics：[循环 Transformer 与投机推理](topics/looped-models-and-speculative-decoding.md)
- Evidence：[Paper index](evidence/paper-index.md)，[Figure inventory](evidence/figure-inventory.md)

## 相关领域

- [Speculative Decoding](../speculative_decoding/README.md)：通用 draft/verify 合同、独立 drafter、验证频率与 serving。
- [Reasoning with Latent Thoughts](../llm_foundations/papers/reasoning-with-latent-thoughts.md)：循环 Transformer 的推理/潜在思维与循环深度缩放。
- [Research Paper 与领域覆盖矩阵](../../00_meta/research-paper-coverage-matrix.md)：新增/复用 Paper 前的查重入口。

## Obsidian Properties

本领域当前的 Ouro 与 Floodgates Paper 使用统一 YAML Properties：

- 共同标签：`paper`、`collection/loop-transformers`、`domain/model-systems`、`status/deep-review`。
- Ouro 的研究问题与机制标签：`topic/latent-reasoning`、`method/looped-language-model`。
- Floodgates 的研究问题与机制标签：`topic/multi-token-prediction`、`method/looped-multi-token-drafting`。
- 独立属性：`document_type`、`domain`、`collection`、`review_status`、`canonical`，用于 Properties view 与程序化筛选。
- 搜索示例：`tag:#collection/loop-transformers` 查看本领域 Paper；`tag:#topic/latent-reasoning` 查看潜在推理分支；`tag:#topic/multi-token-prediction` 查看多 token 预测分支。

## 维护规则

- Ouro 与 Floodgates 的 canonical owner 留在本领域；与投机解码、LLM 基础模型方向的关系只通过 Topic 和 README 的跨域链接维护，不把 Ouro/Floodgates 复制或改归到 `speculative_decoding`。Ouro §7.3 的自投机设想只在 Topic 中关联，不把 Ouro 登记为投机解码 Paper。
- 新增论文前先查覆盖矩阵；已有 canonical 分析时优先 `link-only` 或增量更新，不重复创建 Paper、资产或 slug。
- 正式文档只引用 Git 跟踪的相对路径；过程工作区中的 PDF、源码归档、裁剪过程、QA 日志与检查点元数据不进入正式链接。
- 结论必须区分论文报告、代码/配置证据、独立复现与未验证项；跨论文结论进入 Survey 或 Topic，不把单篇实验数字写成领域事实。
