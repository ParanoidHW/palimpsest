# Loop Transformers Paper Index

> [!info] 文档关系
> - 文档类型：Evidence
> - 领域入口：[Loop Transformers README](../README.md)
> - 对应 Paper：[Floodgates](../papers/floodgates.md)
> - 图表清单：[Figure inventory](figure-inventory.md)
> - 相关 Topic：[循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)

本索引记录 Loop Transformers 领域当前 canonical Paper 的选择依据、版本、覆盖状态与跨域关系。领域目前只有一篇 Paper；后续新论文应先查 [Research Paper 与领域覆盖矩阵](../../../00_meta/research-paper-coverage-matrix.md)，再决定新建、增量更新或 `link-only`。

## 当前收录

| Paper | 状态 | 版本 | Canonical owner | 选择理由 |
|---|---|---|---|---|
| **Looped Models are Fast Multi-Token Predictors**（Floodgates） | 深度精读 | arXiv:2611.33896v1；官方代码 commit `351b77a66f18b7e0bd1eee1c651e49345e34fe04` | [papers/floodgates.md](../papers/floodgates.md) | 新领域 `loop_transformers` 的第一篇核心论文；研究循环模型浅循环的多 token 读出头、all-depth training、deep prefix cache 与 self-speculative 解码的系统影响；有公开代码与七个 drafter 检查点 |

## 查重与边界

- 2026-12-15 查询覆盖矩阵时，矩阵中没有 *Looped Models are Fast Multi-Token Predictors*、Floodgates 或 arXiv:2611.33896 的 canonical 条目，因此按未覆盖处理，新建 Paper 与领域。
- 已有相关 canonical 条目但未重复创建：
  - [Reasoning with Latent Thoughts](../../llm_foundations/papers/reasoning-with-latent-thoughts.md)：循环 Transformer 的推理/潜在思维方向，canonical owner 在 `llm_foundations`；本文只做交叉引用。
  - [DLoop](../../speculative_decoding/papers/dloop.md) 与 [D-Loop](../../speculative_decoding/papers/d-loop.md)：投机解码领域中的 looped/扩散草稿分支；本文只在 Topic 中链接，不把它们并入 `speculative_decoding` 的论文计数。
- Floodgates 的方法外壳是 self-speculative decoding，但核心贡献是循环模型的浅循环多 token 读出与循环模型的 serving 形态；因此 Paper 的 canonical owner 是 `02_model_systems/loop_transformers`，不是 `speculative_decoding`。跨域关系由 [Topic](../topics/looped-models-and-speculative-decoding.md) 维护。
- 公开评审：未检索到 OpenReview forum；论文为 arXiv 预印本，没有公开 reviewer/rebuttal/decision 可核对。代码与 HF 检查点已公开，但本文只核验了 commit、`args.json`、文件大小与 README 数字，没有独立重跑 GPU 实验。

## 证据入口

- [Floodgates 精读](../papers/floodgates.md)：完整机制、公式、实验、证据边界与局限。
- [Figure inventory](figure-inventory.md)：Figure 1–10 与 Table 1–15 的页码、完整 caption、crop bbox、使用位置与 QA。
- [循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)：跨领域概念关联与边界。
