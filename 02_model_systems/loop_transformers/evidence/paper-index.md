# Loop Transformers Paper Index

> [!info] 文档关系
> - 文档类型：Evidence
> - 领域入口：[Loop Transformers README](../README.md)
> - 对应 Paper：[Ouro](../papers/ouro.md)、[Floodgates](../papers/floodgates.md)
> - 图表清单：[Figure inventory](figure-inventory.md)
> - 相关 Topic：[循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)

本索引记录 Loop Transformers 领域当前 canonical Paper 的选择依据、版本、覆盖状态与跨域关系。领域目前有两篇 Paper；后续新论文应先查 [Research Paper 与领域覆盖矩阵](../../../00_meta/research-paper-coverage-matrix.md)，再决定新建、增量更新或 `link-only`。

## 当前收录

| Paper | 状态 | 版本 | Canonical owner | 选择理由 |
|---|---|---|---|---|
| **Scaling Latent Reasoning via Looped Language Models**（Ouro） | 深度精读 | arXiv:2510.25741v6；HF 模型修订 `574fa66cb8bf5abdc979642d01cf2b79b16bfab1` / `1ed04250da1a9936042725d302e81c8fa2ab5abd`；vLLM v0.26.0 | [papers/ouro.md](../papers/ouro.md) | 本领域的基础论文；1.4B/2.6B 整栈循环 4 次、7.7T token 预训练、熵正则退出门、Stage II 损失改善监督、KV cache 共享与知识操纵证据；用户明确要求只在 Topic 层关联投机推理 |
| **Looped Models are Fast Multi-Token Predictors**（Floodgates） | 深度精读 | arXiv:2611.33896v1；官方代码 commit `351b77a66f18b7e0bd1eee1c651e49345e34fe04` | [papers/floodgates.md](../papers/floodgates.md) | 研究循环模型浅循环的多 token 读出头、all-depth training、deep prefix cache 与 self-speculative 解码的系统影响；有公开代码与七个 drafter 检查点 |

## 查重与边界

- 2026-12-18 查询覆盖矩阵时，矩阵中没有 *Scaling Latent Reasoning via Looped Language Models*、Ouro 或 arXiv:2510.25741 的 canonical 条目，因此按未覆盖处理，新建 Paper；canonical owner 为 `02_model_systems/loop_transformers/papers/ouro.md`。
- 2026-12-15 查询覆盖矩阵时，矩阵中没有 *Looped Models are Fast Multi-Token Predictors*、Floodgates 或 arXiv:2611.33896 的 canonical 条目，因此按未覆盖处理，新建 Paper 与领域。
- 已有相关 canonical 条目但未重复创建：
  - [Reasoning with Latent Thoughts](../../llm_foundations/papers/reasoning-with-latent-thoughts.md)：循环 Transformer 的推理/潜在思维方向，canonical owner 在 `llm_foundations`；本文只做交叉引用。
  - [DLoop](../../speculative_decoding/papers/dloop.md) 与 [D-Loop](../../speculative_decoding/papers/d-loop.md)：投机解码领域中的 looped/扩散草稿分支；本文只在 Topic 中链接，不把它们并入 `speculative_decoding` 的论文计数。
- Ouro 的 canonical owner 是 `02_model_systems/loop_transformers`：它研究的是循环语言模型的预训练、自适应深度、KV cache 与知识操纵，不是投机解码算法；§7.3 的浅循环草稿/深循环验证只是部署设想，没有实验。跨域关系由 [Topic](../topics/looped-models-and-speculative-decoding.md) 维护，不把 Ouro 登记为 `speculative_decoding` Paper。
- Floodgates 的方法外壳是 self-speculative decoding，但核心贡献是循环模型的浅循环多 token 读出与循环模型的 serving 形态；因此 Paper 的 canonical owner 也是 `02_model_systems/loop_transformers`，不是 `speculative_decoding`。跨域关系由 [Topic](../topics/looped-models-and-speculative-decoding.md) 维护。
- 公开评审：Ouro 与 Floodgates 都是 arXiv 预印本，未检索到 OpenReview forum；没有公开 reviewer/rebuttal/decision 可核对。Ouro 的 HF 权重/建模代码与 vLLM v0.26.0 已公开，但官方 7.7T 训练代码未公开；Floodgates 的代码与 HF 检查点已公开。本文只核验公开元数据、配置与代码，没有独立重跑 GPU 训练或推理。

## 证据入口

- [Ouro 精读](../papers/ouro.md)：完整机制、公式、7.7T 训练、自适应深度、KV cache、代码核对、证据边界与局限。
- [Floodgates 精读](../papers/floodgates.md)：完整机制、公式、实验、证据边界与局限。
- [Figure inventory](figure-inventory.md)：Ouro 的 Figure 1–23、Table 1–18（41 个）与 Floodgates 的 Figure 1–10、Table 1–15（25 个）的页码、完整 caption、crop bbox、使用位置与 QA。
- [循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)：跨领域概念关联与边界。
