# Loop Transformers Paper Index

> [!info] 文档关系
> - 文档类型：Evidence
> - 领域入口：[Loop Transformers README](../README.md)
> - 对应 Paper：[Huginn](../papers/huginn.md)、[Ouro](../papers/ouro.md)、[Retrofitted Recurrence](../papers/retrofitted-recurrence.md)、[Floodgates](../papers/floodgates.md)
> - 跨论文综述：[三种基础循环 Transformer 方案对比](../surveys/loop-transformer-base-models.md) · [大规模循环 Transformer 的三种范式](../surveys/large-loop-models.md)
> - 图表清单：[Figure inventory](figure-inventory.md)
> - 相关 Topic：[循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)

本索引记录 Loop Transformers 领域当前 canonical Paper 的选择依据、版本、覆盖状态与跨域关系。领域目前有四篇 Paper；后续新论文应先查 [Research Paper 与领域覆盖矩阵](../../../00_meta/research-paper-coverage-matrix.md)，再决定新建、增量更新或 `link-only`。

## 当前收录

| Paper | 状态 | 版本 | Canonical owner | 选择理由 |
|---|---|---|---|---|
| **Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach**（Huginn） | 深度精读 | NeurIPS 2025 spotlight camera-ready（OpenReview `S3GhJooWIC`，52 页）；arXiv:2502.05171v2；论文时代代码 `bfd495b`，HF 修订 `bb6621b` | [papers/huginn.md](../papers/huginn.md) | 本领域的基础性大规模工作：3.5B 参数、800B token，4 层 core 循环 32 次；随机深度训练、截断反传、P/D 缓存共享、零样本 KL 退出、1024 步稳定性与 vLLM 吞吐；用户要求按 arXiv:2502.05171 解读 |
| **Scaling Latent Reasoning via Looped Language Models**（Ouro） | 深度精读 | arXiv:2510.25741v6；HF 模型修订 `574fa66cb8bf5abdc979642d01cf2b79b16bfab1` / `1ed04250da1a9936042725d302e81c8fa2ab5abd`；vLLM v0.26.0 | [papers/ouro.md](../papers/ouro.md) | 1.4B/2.6B 整栈循环 4 次、7.7T token 预训练、熵正则退出门、Stage II 损失改善监督、KV cache 共享与知识操纵证据；用户明确要求只在 Topic 层关联投机推理 |
| **Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence**（Retrofitted Recurrence） | 深度精读 | COLM 2026 camera-ready（2026-08-07，45 页）；arXiv:2511.07384v1（2025-11-10，40 页）；代码 commit `e21042a6f4708b9f1ad2ca1f767948debe5a9289`；HF 集合 | [papers/retrofitted-recurrence.md](../papers/retrofitted-recurrence.md) | 把 1B 预训练稠密模型通过层手术与继续预训练改造成 prelude/recurrent/coda 深度循环模型；循环课程、healing 数据课程、ETD/多数投票/层形状消融；46 个已裁剪图表；不新增投机解码注册 |
| **Looped Models are Fast Multi-Token Predictors**（Floodgates） | 深度精读 | arXiv:2611.33896v1；官方代码 commit `351b77a66f18b7e0bd1eee1c651e49345e34fe04` | [papers/floodgates.md](../papers/floodgates.md) | 研究循环模型浅循环的多 token 读出头、all-depth training、deep prefix cache 与 self-speculative 解码的系统影响；有公开代码与七个 drafter 检查点 |

## 跨论文综述

- [三种基础循环 Transformer 方案对比](../surveys/loop-transformer-base-models.md)：比较 Ouro、Huginn 与 Retrofitted Recurrence 的循环位置、每步监督、退出方式、计算与缓存、证据与比较方式。综述只比较三篇基础模型，不把 Floodgates 的多词元草稿支线算入。
- [大规模循环 Transformer 的三种范式](../surveys/large-loop-models.md)：比较 Inkling 2 Mini、GLM-5.4 与 MiMiMo 的原生循环、改造循环和专家共享循环，并把这三种范式与上述三篇基础模型对照。

## 查重与边界

- 2026-12-28 查询覆盖矩阵时，矩阵中没有 *Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence*、Retrofitted Recurrence 或 arXiv:2511.07384 的 canonical 条目，因此按未覆盖处理，新建 Paper；canonical owner 为 `02_model_systems/loop_transformers/papers/retrofitted-recurrence.md`。论文已在 COLM 2026 发表；本文以 camera-ready（45 页、49 Figure、9 Table）为主源，arXiv v1（40 页、43 Figure、9 Table）只用于版本差异说明。OpenReview forum 存在但评审端点被挑战页/403 拦截，未取得 reviewer/meta-review/decision；代码提交 `e21042a6f4708b9f1ad2ca1f767948debe5a9289`、HF 集合与配置已静态核对，未独立重跑 GPU。
- 2026-12-26 查询覆盖矩阵时，矩阵中没有 *Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach*、Huginn 或 arXiv:2502.05171 的 canonical 条目，因此按未覆盖处理，新建 Paper；canonical owner 为 `02_model_systems/loop_transformers/papers/huginn.md`。Huginn 是 NeurIPS 2025 spotlight，不是 arXiv v2 的未评审版本；本文以 camera-ready 为主源，arXiv v2 只用于版本差异。
- 2026-12-18 查询覆盖矩阵时，矩阵中没有 *Scaling Latent Reasoning via Looped Language Models*、Ouro 或 arXiv:2510.25741 的 canonical 条目，因此按未覆盖处理，新建 Paper；canonical owner 为 `02_model_systems/loop_transformers/papers/ouro.md`。
- 2026-12-15 查询覆盖矩阵时，矩阵中没有 *Looped Models are Fast Multi-Token Predictors*、Floodgates 或 arXiv:2611.33896 的 canonical 条目，因此按未覆盖处理，新建 Paper 与领域。
- 已有相关 canonical 条目但未重复创建：
  - [Reasoning with Latent Thoughts](../../llm_foundations/papers/reasoning-with-latent-thoughts.md)：循环 Transformer 的推理/潜在思维方向，canonical owner 在 `llm_foundations`；本文只做交叉引用。
  - [DLoop](../../speculative_decoding/papers/dloop.md) 与 [D-Loop](../../speculative_decoding/papers/d-loop.md)：投机解码领域中的 looped/扩散草稿分支；本文只在 Topic 中链接，不把它们并入 `speculative_decoding` 的论文计数。
- Huginn 的 canonical owner 是 `02_model_systems/loop_transformers`：它研究循环深度语言模型的预训练、测试时计算、缓存与稳定性，不是投机解码算法；§5 的 self-speculative decoding 只是设计、没有实验。跨域关系由 [Topic](../topics/looped-models-and-speculative-decoding.md) 维护，不把 Huginn 登记为 `speculative_decoding` Paper。
- Ouro 的 canonical owner 是 `02_model_systems/loop_transformers`：它研究的是循环语言模型的预训练、自适应深度、KV cache 与知识操纵，不是投机解码算法；§7.3 的浅循环草稿/深循环验证只是部署设想，没有实验。跨域关系由 [Topic](../topics/looped-models-and-speculative-decoding.md) 维护，不把 Ouro 登记为 `speculative_decoding` Paper。
- Floodgates 的方法外壳是 self-speculative decoding，但核心贡献是循环模型的浅循环多 token 读出与循环模型的 serving 形态；因此 Paper 的 canonical owner 也是 `02_model_systems/loop_transformers`，不是 `speculative_decoding`。跨域关系由 [Topic](../topics/looped-models-and-speculative-decoding.md) 维护。
- Retrofitted Recurrence 的 canonical owner 是 `02_model_systems/loop_transformers`：它研究的是“用继续预训练把已有稠密模型改造成深度循环模型”的训练效率、层形状、数据课程与测试时深度，不是草稿—验证式投机解码；论文没有 self-speculative 章节，因此不登记为 `speculative_decoding` Paper，也不新增 Topic 关联。
- 公开评审：Huginn 的 NeurIPS 2025 spotlight 状态可由 OpenReview 记录与 NeurIPS 虚拟会议页核对；但 review/meta-review 端点被挑战页拦截，未取得逐条评审。Ouro 与 Floodgates 都是 arXiv 预印本，未检索到 OpenReview forum；没有公开 reviewer/rebuttal/decision 可核对。Retrofitted Recurrence 已在 COLM 2026 发表；OpenReview forum 存在，但评审端点被挑战页/403 拦截，未取得 reviewer/meta-review/decision；会议状态来自 camera-ready 页脚与 COLM proceedings。Huginn 的论文时代训练代码与 HF 权重公开，当前仓库比论文新增了 `generate_speculative`；Ouro 的 7.7T 官方训练代码未公开；Floodgates 代码与检查点公开；Retrofitted 的公开代码覆盖 v1 主要图，camera-ready 新增的 15/16/21/22/48/49 没有对应数据/脚本。本文只核验公开元数据、配置与代码，没有独立重跑 GPU 训练或推理。

## 证据入口

- [Huginn 精读](../papers/huginn.md)：完整机制、随机深度、截断反传、预训练/数据、主结果、自适应退出、缓存、吞吐、稳定性、代码核对与证据边界。
- [Ouro 精读](../papers/ouro.md)：完整机制、公式、7.7T 训练、自适应深度、KV cache、代码核对、证据边界与局限。
- [Floodgates 精读](../papers/floodgates.md)：完整机制、公式、实验、证据边界与局限。
- [Retrofitted Recurrence 精读](../papers/retrofitted-recurrence.md)：完整机制、公式、层手术/循环课程/healing/ETD/多数投票、代码核对、证据边界与局限；46 个已裁剪图表与 12 个省略说明。
- [Figure inventory](figure-inventory.md)：Ouro 的 41 个、Floodgates 的 25 个与 Huginn 的 37 个原论文图表的页码、完整 caption、crop bbox、使用位置与 QA。
- [循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)：跨领域概念关联与边界。
