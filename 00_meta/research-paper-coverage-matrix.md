# Research Paper 与领域覆盖矩阵

本矩阵是 literature survey、paper deep review 和 research synthesis 的**前置查重入口**。它回答两件事：

1. 哪些研究领域/子领域已经有正式 Survey 或 Paper；
2. 某篇论文是否已经完成 canonical 分析，应当复用、链接或增量更新，而不是重新生成一份。

> 快照日期：2026-12-28。当前共登记 11 个正式 paper domain、121 篇 canonical Paper。
>
> 2026-12-28 新增 `02_model_systems/loop_transformers` 的 Retrofitted Recurrence（COLM 2026 camera-ready；arXiv:2511.07384v1）Paper；作者/机构按 camera-ready 标题页核验，六标签、46 个已裁剪图表（另 12 个省略）、代码 commit `e21042a6f4708b9f1ad2ca1f767948debe5a9289` 与 HF 配置证据见该 Paper。
>
> 2026-12-28 新增 `02_model_systems/speculative_decoding` 的 FuseSpec（arXiv:2612.37709v1）Paper；冻结目标加行门控 LoRA，在一次前向中融合当前验证与下一轮候选草稿，作者/单位按标题页与脚注核验，六标签、8 张原图 QA、单请求 GB200/FP8 证据边界见该 Paper。
>

> 2026-12-26 新增 `02_model_systems/loop_transformers` 的 Huginn（arXiv:2502.05171v2；NeurIPS 2025 spotlight camera-ready）Paper；作者/机构按 camera-ready 标题页核验，六标签、37 个图表、论文时代代码与 HF 检查点证据见该 Paper。
>
> 2026-12-21 新增 `02_model_systems/speculative_decoding` 的 EDR（arXiv:2610.10411v1）Paper；作者/机构按 PDF 首页核验，六标签与官方代码 commit `0a31a87` 证据见该 Paper。
>
> 2026-12-18 新增 `02_model_systems/loop_transformers` 的 Ouro（arXiv:2510.25741v6）Paper；作者/机构按 PDF 首页核验，六标签与 HF/vLLM 代码证据见该 Paper。
>
> 2026-12-15 新增 `02_model_systems/loop_transformers` 领域与 Floodgates Paper；作者/机构按 PDF 首页核验，六标签与代码/检查点证据见该 Paper。
>
> 作者机构元数据：2026-12-18 的阶段审计覆盖 91 篇；2026-12-21 新增 EDR 已按 PDF 标题页核验，个人作者 2 人、共同单位 1 个，源文件未标通讯作者；2026-12-26 新增 Huginn 已按 camera-ready 标题页核验，个人作者 9 人、机构编号 1–3、Jonas Geiping 与 Tom Goldstein 共同通信；2026-12-28 新增 Retrofitted Recurrence 已按 camera-ready 标题页核验，个人作者 10 人、机构 8 个、通信作者 Sean McLeish（Avi Schwarzschild 的机构在 camera-ready 为 Carnegie Mellon University）；其余条目沿用原审计范围，不在本次更新中重新认证。
>
> Obsidian 元数据：2026-12-18 的阶段审计覆盖 91 篇；2026-12-21 新增 EDR 已加入统一 YAML Properties 与六标签；2026-12-26 新增 Huginn 已加入统一 YAML Properties 与六标签；2026-12-28 新增 Retrofitted Recurrence 已加入统一 YAML Properties 与六标签。当前矩阵登记的其余条目沿用原审计状态，不因本次新增重新认证。

## 使用规则

开始检索或派发单篇精读前：

1. 先在本矩阵按论文标题、简称、arXiv ID、模型名和常见别名查找。
2. 命中 canonical Paper 时，优先读取现有正文、修订信息、上位 Survey 和 evidence/figure inventory。
3. 证据版本一致且结论仍适用：采用 `link-only` 或直接复用，不重复精读、复制资产或创建第二个 slug。
4. 论文/source/code/checkpoint 有新版本，或现有文档缺关键字段：采用 `evidence-update` / `content-update`，在原 canonical Paper 追加修订。
5. 只有确认未覆盖，或现有内容明确只是短 note 且任务要求完整精读时，才创建新的 Paper。
6. 正式发布、迁移、合并或删除 Paper 后，同步更新本矩阵；domain 内容与 meta 变更分开提交。

### 状态标签

| 标签 | 含义 | 默认动作 |
|---|---|---|
| `深度精读` | versioned canonical Paper，通常含证据、局限与父级 Survey | 复用或增量更新 |
| `Paper note` | canonical Paper 已存在，但未见统一修订元数据或内容较短 | 先读取；必要时原位补全 |
| `待修链路` | Paper 已分析，但父级 Survey/Index 反链不完整 | 不重复分析；优先修链 |
| `未覆盖` | 本矩阵没有命中 | 才进入新建评审流程 |

## 领域覆盖总览

| Domain / 子领域 | 已分析 Paper | 主要覆盖 | 当前汇总入口 | 维护判断 |
|---|---:|---|---|---|
| `01_ai_infra/parallelism` | 6 | DP/TP/EP/PP/SP/CP/CFGP、状态切分、通信开销与定制切分 | [Parallel partitioning taxonomy](../01_ai_infra/parallelism/surveys/parallel-partitioning-taxonomy.md) | 首版方法体系、选型、定制切分与六篇基础 Paper 已落盘；跨域系统案例采用 `link-only` |
| `01_ai_infra/kernel/custom_attn` | 21 | LLM/VLM 与视频 diffusion 的 mask、selector、layout、kernel、量化、并行 | [Video generation sparse attention](../01_ai_infra/kernel/custom_attn/surveys/video-generation-sparse-attention.md) | 已形成跨算法—系统专题精读簇 |
| `02_model_systems/ICML/2026` | 12 | diffusion/latent LM、speculative decoding、MoE/压缩、3D/多模态 | [ICML 2026 selected papers](../02_model_systems/ICML/2026/surveys/icml-2026-selected-papers.md) | 会议批次已覆盖 |
| `02_model_systems/diffusion` | 1 | language diffusion 与 AR/diffusion/self-speculative 统一 | [Language diffusion serving](../02_model_systems/diffusion/surveys/language-diffusion-serving.md) | 单篇锚点，可继续扩展 |
| `02_model_systems/embodied_ai` | 13 | VLA、导航、操作策略、world model、3D/4D perception、数据合成 | [Embodied AI evolution](../02_model_systems/embodied_ai/surveys/embodied-ai-evolution-infra.md) | 核心谱系已覆盖 |
| `02_model_systems/llm_foundations` | 13 | frontier LLM 架构、规模、Infra、looped reasoning 与 linear-attention system adoption | [2026 H1 model scale](../02_model_systems/llm_foundations/surveys/2026h1-model-scale.md) · [Linear Attention Transformer evolution](../02_model_systems/llm_foundations/surveys/linear-attention-transformer-evolution.md) | 新增 Looped Transformer 推理/潜在思维 canonical Paper；Linear Transformer、RetNet、Mamba、Mamba-2/SSD、GLA、DeltaNet、Gated DeltaNet、Kimi Linear、Mamba-3、Gated DeltaNet-2 已完成独立验收；Kimi K3 复用；taxonomy 独立计入 benchmark lane |
| `02_model_systems/loop_transformers` | 4 | 循环 Transformer 的整栈循环、潜在推理、随机深度、截断反传、自适应深度、KV cache、预训练模型改造/循环课程、浅循环多 token 读出、大规模 MoE 原生/改造循环、self-speculative 解码与 serving | [三模型方案对比](../02_model_systems/loop_transformers/surveys/loop-transformer-base-models.md) · [大规模三模型范式](../02_model_systems/loop_transformers/surveys/large-loop-models.md) · [Loop Transformers](../02_model_systems/loop_transformers/README.md) | 新建领域；Huginn、Ouro、Floodgates 与 Retrofitted Recurrence 已落盘；跨域关系由 Topic 维护，不并入 speculative_decoding；已新增基础模型与大规模模型的跨论文对比 |
| `02_model_systems/multimodal_generation` | 22 | image/video/audio diffusion、AR/flow、MoT、world model、VAE、cache、稀疏 attention、serving | [Diffusion evolution](../02_model_systems/multimodal_generation/surveys/diffusion-evolution.md) | 新增 MAGI-2 Preview 的 114B/6B Multi-Head LatentMoE 与训练系统解读 |
| `02_model_systems/multimodal_understanding` | 3 | 多模态统一嵌入、检索、离散视觉表征、视觉推理效率与思维链压缩 | [Paper Index](../02_model_systems/multimodal_understanding/evidence/paper-index.md) | DME、MCPO 与 dNaViT 已建立 canonical Paper、正式资产及双向索引 |
| `02_model_systems/speculative_decoding` | 22 | diffusion draft、tree/parallel drafting、解耦 local correction、验证频率、块内条件化、候选修复、并行草稿特征编码、稀疏目标缓存与索引复用、训练目标、目标前向融合与 serving | [Evolution](../02_model_systems/speculative_decoding/surveys/evolution.md) | 新增 FuseSpec，覆盖行门控 LoRA 目标自草拟、融合验证/下一轮草稿、少量候选前缀与单请求吞吐边界 |
| `03_agentic_workflows/kernel_agents` | 4 | LLM 自动 kernel 生成、Ascend/NPU、test-time scaling | [Paper index](../03_agentic_workflows/kernel_agents/evidence/paper-index.md) | 当前为 Paper note，适合按需补全 |

## Paper 明细

### Parallelism（6）

| Paper | 状态 | Canonical |
|---|---|---|
| Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism（arXiv:1909.08053） | 深度精读 | [megatron-lm](../01_ai_infra/parallelism/papers/megatron-lm.md) |
| GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism（arXiv:1811.06965） | 深度精读；代码快照受限 | [gpipe](../01_ai_infra/parallelism/papers/gpipe.md) |
| ZeRO: Memory Optimizations Toward Training Trillion Parameter Models（arXiv:1910.02054） | 深度精读；现代代码快照受限 | [zero](../01_ai_infra/parallelism/papers/zero.md) |
| GShard: Scaling Giant Models with Conditional Computation and Automatic Sharding（arXiv:2006.16668） | 深度精读；OpenReview 受限 | [gshard](../01_ai_infra/parallelism/papers/gshard.md) |
| DeepSpeed Ulysses: System Optimizations for Enabling Training of Extreme Long Sequence Transformer Models（arXiv:2309.14509） | 深度精读；复合收益归因受限 | [deepspeed-ulysses](../01_ai_infra/parallelism/papers/deepspeed-ulysses.md) |
| Ring Attention with Blockwise Transformers for Near-Infinite Context（arXiv:2310.01889） | 深度精读；OpenReview 受限 | [ring-attention](../01_ai_infra/parallelism/papers/ring-attention.md) |

### Custom attention（21）

| Paper | 状态 | Canonical |
|---|---|---|
| FlexAttention for Efficient High-Resolution Vision-Language Models | 深度精读 | [flexattention-vlm](../01_ai_infra/kernel/custom_attn/papers/flexattention-vlm.md) |
| FrameDiT / FrameDiT editing | 深度精读 | [framedit](../01_ai_infra/kernel/custom_attn/papers/framedit.md) |
| HASTE | 深度精读 | [haste](../01_ai_infra/kernel/custom_attn/papers/haste.md) |
| LVSA | 深度精读 | [lvsa](../01_ai_infra/kernel/custom_attn/papers/lvsa.md) |
| MInference 1.0 | 深度精读 | [minference](../01_ai_infra/kernel/custom_attn/papers/minference.md) |
| Token Sparse Attention | 深度精读 | [token-sparse-attention](../01_ai_infra/kernel/custom_attn/papers/token-sparse-attention.md) |
| VMoBA | 深度精读 | [vmoba](../01_ai_infra/kernel/custom_attn/papers/vmoba.md) |
| Accelerating Text-to-Video Generation with Calibrated Sparse Attention（CalibAtt；arXiv:2603.05503） | 深度精读 | [calibatt](../01_ai_infra/kernel/custom_attn/papers/calibatt.md) |
| Fast Video Generation with Sliding Tile Attention（STA；arXiv:2502.04507） | 深度精读 | [sliding-tile-attention](../01_ai_infra/kernel/custom_attn/papers/sliding-tile-attention.md) |
| XAttention: Block Sparse Attention with Antidiagonal Scoring（arXiv:2503.16428） | 深度精读 | [xattention](../01_ai_infra/kernel/custom_attn/papers/xattention.md) |
| VSA: Faster Video Diffusion with Trainable Sparse Attention（arXiv:2505.13389） | 深度精读 | [vsa](../01_ai_infra/kernel/custom_attn/papers/vsa.md) |
| DSV: Exploiting Dynamic Sparsity to Accelerate Large-Scale Video DiT Training（arXiv:2502.07590） | 深度精读 | [dsv](../01_ai_infra/kernel/custom_attn/papers/dsv.md) |
| FPSAttention（arXiv:2506.04648） | 深度精读 | [fpsattention](../01_ai_infra/kernel/custom_attn/papers/fpsattention.md) |
| SpargeAttn / SpargeAttention（arXiv:2502.18137） | 深度精读 | [spargeattn](../01_ai_infra/kernel/custom_attn/papers/spargeattn.md) |
| Training-free and Adaptive Sparse Attention for Efficient Long Video Generation（AdaSpa；arXiv:2502.21079） | 深度精读 | [adaspa](../01_ai_infra/kernel/custom_attn/papers/adaspa.md) |
| PAROAttention: Pattern-Aware ReOrdering for Efficient Sparse and Quantized Attention（arXiv:2506.16054；OpenReview UPELg2oUo3） | 深度精读 | [paroattention](../01_ai_infra/kernel/custom_attn/papers/paroattention.md) |
| VMonarch / Video Monarch Attention（arXiv:2601.22275） | 深度精读 | [vmonarch](../01_ai_infra/kernel/custom_attn/papers/vmonarch.md) |
| VORTA: Efficient Video Diffusion via Routing Sparse Attention（arXiv:2505.18809） | 深度精读 | [vorta](../01_ai_infra/kernel/custom_attn/papers/vorta.md) |
| RainFusion: Adaptive Video Generation Acceleration via Multi-Dimensional Visual Redundancy（arXiv:2505.21036） | 深度精读 | [rainfusion](../01_ai_infra/kernel/custom_attn/papers/rainfusion.md) |
| RainFusion2.0: Temporal-Spatial Awareness and Hardware-Efficient Block-wise Sparse Attention（arXiv:2512.24086；extends RainFusion） | 深度精读 | [rainfusion-2](../01_ai_infra/kernel/custom_attn/papers/rainfusion-2.md) |
| Why Low-Precision Transformer Training Fails: An Analysis on Flash Attention（arXiv:2510.04212v4） | 深度精读；accepted-with-limitations；ICLR 2026；生产 fused kernel 泛化待验证 | [low-precision-flash-attention](../01_ai_infra/kernel/custom_attn/papers/low-precision-flash-attention.md) |

### ICML 2026 selected papers（12）

> Obsidian Properties 首批试验：本组 `12/12` canonical Paper 于 2026-07-30 先行加入统一 YAML 属性、共同层级标签及逐篇 `topic/*`、`method/*` 标签；该 schema 已于 2026-07-31 推广至覆盖矩阵全部 Paper。本题单身份仍不等于正式 ICML 2026 接收状态。

| Paper | 状态 | Canonical |
|---|---|---|
| DODO | 深度精读 | [dodo](../02_model_systems/ICML/2026/papers/dodo.md) |
| Dual-Latent Memory Routing | 深度精读 | [dual-latent-memory-routing](../02_model_systems/ICML/2026/papers/dual-latent-memory-routing.md) |
| ECHO | 深度精读；交付刷新（代码/公开评审受限） | [echo](../02_model_systems/ICML/2026/papers/echo.md) |
| Flex-Forcing | 深度精读 | [flex-forcing](../02_model_systems/ICML/2026/papers/flex-forcing.md) |
| Multimodal Latent Language Modeling | 深度精读 | [latentlm](../02_model_systems/ICML/2026/papers/latentlm.md) |
| LiME | 深度精读 | [lime](../02_model_systems/ICML/2026/papers/lime.md) |
| Multi-Token Prediction via Self-Distillation | 深度精读 | [multi-token-self-distillation](../02_model_systems/ICML/2026/papers/multi-token-self-distillation.md) |
| OmniFit | 深度精读 | [omnifit-layer-compression](../02_model_systems/ICML/2026/papers/omnifit-layer-compression.md) |
| OnlineSPEC | 深度精读 | [onlinespec](../02_model_systems/ICML/2026/papers/onlinespec.md) |
| SelfJudge | 深度精读 | [selfjudge](../02_model_systems/ICML/2026/papers/selfjudge.md) |
| SplAttN | 深度精读 | [splattn](../02_model_systems/ICML/2026/papers/splattn.md) |
| XDLM | 深度精读 | [xdlm](../02_model_systems/ICML/2026/papers/xdlm.md) |

### Language diffusion（1）

| Paper | 状态 | Canonical |
|---|---|---|
| Nemotron-Labs-Diffusion | 深度精读 | [nemotron-labs-diffusion](../02_model_systems/diffusion/papers/nemotron-labs-diffusion.md) |

### Embodied AI（13）

| Paper | 状态 | Canonical |
|---|---|---|
| ACT | 深度精读 | [act](../02_model_systems/embodied_ai/papers/act.md) |
| Cosmos World Foundation Model | 深度精读 | [cosmos-world-foundation-model](../02_model_systems/embodied_ai/papers/cosmos-world-foundation-model.md) |
| Diffusion Policy | 深度精读 | [diffusion-policy](../02_model_systems/embodied_ai/papers/diffusion-policy.md) |
| EmbodiedScan | 深度精读 | [embodiedscan](../02_model_systems/embodied_ai/papers/embodiedscan.md) |
| Genie | 深度精读 | [genie](../02_model_systems/embodied_ai/papers/genie.md) |
| MotuBrain | 深度精读 | [motubrain](../02_model_systems/embodied_ai/papers/motubrain.md) |
| NaVILA | 深度精读 | [navila](../02_model_systems/embodied_ai/papers/navila.md) |
| OpenVLA | 深度精读 | [openvla](../02_model_systems/embodied_ai/papers/openvla.md) |
| RT-2 | 深度精读 | [rt-2](../02_model_systems/embodied_ai/papers/rt-2.md) |
| VGGT | 深度精读 | [vggt](../02_model_systems/embodied_ai/papers/vggt.md) |
| VLFM | 深度精读 | [vlfm](../02_model_systems/embodied_ai/papers/vlfm.md) |
| WAM4D | 深度精读 | [wam4d](../02_model_systems/embodied_ai/papers/wam4d.md) |
| Xiaomi-Robotics-U0 | 深度精读 | [xiaomi-robotics-u0](../02_model_systems/embodied_ai/papers/xiaomi-robotics-u0.md) |

### LLM foundations（13）

| Paper | 状态 | Canonical |
|---|---|---|
| DeepSeek-V4 | 深度精读 | [deepseek-v4](../02_model_systems/llm_foundations/papers/deepseek-v4.md) |
| Kimi K3 | 深度精读；待修链路 | [kimi-k3](../02_model_systems/llm_foundations/papers/kimi-k3.md) |
| Mamba: Linear-Time Sequence Modeling with Selective State Spaces | 深度精读；accepted-with-limitations；COLM 2024 | [mamba](../02_model_systems/llm_foundations/papers/mamba.md) |
| Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention（arXiv:2006.16236） | 深度精读；accepted-with-limitations；ICML 2020 | [linear-transformer](../02_model_systems/llm_foundations/papers/linear-transformer.md) |
| Retentive Network: A Successor to Transformer for Large Language Models（arXiv:2307.08621） | 深度精读；accepted-with-limitations；technical report | [retnet](../02_model_systems/llm_foundations/papers/retnet.md) |
| Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality（Mamba-2 / SSD；arXiv:2405.21060） | 深度精读；accepted-with-limitations；ICML 2024 | [mamba-2-structured-state-space-duality](../02_model_systems/llm_foundations/papers/mamba-2-structured-state-space-duality.md) |
| Gated Linear Attention Transformers with Hardware-Efficient Training（GLA；arXiv:2312.06635） | 深度精读；accepted-with-limitations；ICML 2024 | [gated-linear-attention](../02_model_systems/llm_foundations/papers/gated-linear-attention.md) |
| Parallelizing Linear Transformers with the Delta Rule over Sequence Length（DeltaNet；arXiv:2406.06484） | 深度精读；accepted-with-limitations；NeurIPS 2024 | [deltanet](../02_model_systems/llm_foundations/papers/deltanet.md) |
| Gated Delta Networks: Improving Mamba2 with Delta Rule（Gated DeltaNet；arXiv:2412.06464） | 深度精读；accepted-with-limitations；ICLR 2025；OpenReview 正文不可得 | [gated-deltanet](../02_model_systems/llm_foundations/papers/gated-deltanet.md) |
| Kimi Linear: An Expressive, Efficient Attention Architecture（KDA；arXiv:2510.26692v2） | 深度精读；accepted-with-limitations；technical report；Kimi Team 机构署名 | [kimi-linear](../02_model_systems/llm_foundations/papers/kimi-linear.md) |
| Mamba-3: Improved Sequence Modeling using State Space Principles（arXiv:2603.15569） | 深度精读；accepted-with-limitations；selective SSM | [mamba-3](../02_model_systems/llm_foundations/papers/mamba-3.md) |
| Gated DeltaNet-2（arXiv:2605.22791） | 深度精读；accepted-with-limitations；channel-wise erase/write | [gated-deltanet-2](../02_model_systems/llm_foundations/papers/gated-deltanet-2.md) |
| Reasoning with Latent Thoughts: On the Power of Looped Transformers（arXiv:2502.17416v1） | 深度精读；accepted-with-limitations；ICLR 2025；OpenReview 403、无官方代码 | [reasoning-with-latent-thoughts](../02_model_systems/llm_foundations/papers/reasoning-with-latent-thoughts.md) |

### Loop transformers（4）

| Paper | 状态 | Canonical |
|---|---|---|
| Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach（Huginn；arXiv:2502.05171v2；NeurIPS 2025 spotlight） | 深度精读；3.5B/800B；随机深度、截断反传、零样本 KL 退出、KV cache 共享与 1024 步稳定性；camera-ready 52 页 37 图；论文时代代码/HF 静态核对，未独立重跑 GPU；self-speculative 只在 Topic 层关联 | [huginn](../02_model_systems/loop_transformers/papers/huginn.md) |
| Looped Models are Fast Multi-Token Predictors（Floodgates；arXiv:2611.33896v1） | 深度精读；v1.1.0 已澄清 k/W 语义；官方代码与七个检查点已核验，未独立重跑 GPU | [floodgates](../02_model_systems/loop_transformers/papers/floodgates.md) |
| Scaling Latent Reasoning via Looped Language Models（Ouro；arXiv:2510.25741v6） | 深度精读；1.4B/2.6B、7.7T token 预训练、自适应深度、KV cache 与知识操纵；HF/vLLM 静态核对，未独立重跑 GPU；用户要求只在 Topic 层关联投机推理 | [ouro](../02_model_systems/loop_transformers/papers/ouro.md) |
| Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence（Retrofitted Recurrence；COLM 2026 camera-ready；arXiv:2511.07384v1） | 深度精读；1B 模型、25–50B token、层手术/循环课程/healing/ETD/多数投票；46 个已裁剪图表（12 个省略）；代码 commit `e21042a6f4708b9f1ad2ca1f767948debe5a9289` 与 HF 配置静态核对，未独立重跑 GPU；不新增 speculation 注册 | [retrofitted-recurrence](../02_model_systems/loop_transformers/papers/retrofitted-recurrence.md) |

### Multimodal generation（22）

| Paper                                                                                                                     | 状态                   | Canonical                                                                                |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------- |
| BAGEL                                                                                                                     | 深度精读；近半年 Survey 已复用  | [bagel](../02_model_systems/multimodal_generation/papers/bagel.md)                       |
| Causal-rCM                                                                                                                | 深度精读                 | [causal-rcm](../02_model_systems/multimodal_generation/papers/causal-rcm.md)             |
| Cosmos 3                                                                                                                  | 深度精读；近半年 Survey 已复用  | [cosmos-3](../02_model_systems/multimodal_generation/papers/cosmos-3.md)                 |
| DC-AE                                                                                                                     | 深度精读                 | [dcae](../02_model_systems/multimodal_generation/papers/dcae.md)                         |
| DiT                                                                                                                       | 深度精读                 | [dit](../02_model_systems/multimodal_generation/papers/dit.md)                           |
| FEB-Cache                                                                                                                 | 深度精读                 | [feb-cache](../02_model_systems/multimodal_generation/papers/feb-cache.md)               |
| Helios                                                                                                                    | 深度精读                 | [helios](../02_model_systems/multimodal_generation/papers/helios.md)                     |
| HunyuanVideo 1.5                                                                                                          | 深度精读                 | [hunyuanvideo-1-5](../02_model_systems/multimodal_generation/papers/hunyuanvideo-1-5.md) |
| LDM                                                                                                                       | 深度精读                 | [ldm](../02_model_systems/multimodal_generation/papers/ldm.md)                           |
| MAGI-1                                                                                                                    | 深度精读                 | [magi-1](../02_model_systems/multimodal_generation/papers/magi-1.md)                     |
| MAGI-2 Preview: Scaling Video Generation Models Efficiently（Sand.ai 技术报告，2026-08-05）                              | 深度精读；官方网页 WAF、训练证据受限 | [magi-2-preview](../02_model_systems/multimodal_generation/papers/magi-2-preview.md)     |
| PixelDiT                                                                                                                  | 深度精读                 | [pixeldit](../02_model_systems/multimodal_generation/papers/pixeldit.md)                 |
| Qwen-Image-2.0                                                                                                            | 深度精读                 | [qwen-image-2-0](../02_model_systems/multimodal_generation/papers/qwen-image-2-0.md)     |
| SANA-Video 2.0                                                                                                            | 深度精读                 | [sana-video-2](../02_model_systems/multimodal_generation/papers/sana-video-2.md)         |
| Sparse VideoGen                                                                                                           | 深度精读                 | [sparse-videogen](../02_model_systems/multimodal_generation/papers/sparse-videogen.md)   |
| Sparse VideoGen2: Accelerate Video Generation with Sparse Attention via Semantic-Aware Permutation（SVG2；arXiv:2505.18875） | 深度精读                 | [sparse-videogen2](../02_model_systems/multimodal_generation/papers/sparse-videogen2.md) |
| Training-Free Efficient Video Generation via Dynamic Token Carving（Jenga；TokenCarve；arXiv:2505.16864）                     | 深度精读；单一 canonical 条目 | [jenga](../02_model_systems/multimodal_generation/papers/jenga.md)                       |
| SwiftFusion                                                                                                               | 深度精读                 | [swiftfusion](../02_model_systems/multimodal_generation/papers/swiftfusion.md)           |
| Transfusion                                                                                                               | 深度精读                 | [transfusion](../02_model_systems/multimodal_generation/papers/transfusion.md)           |
| Vega                                                                                                                      | 深度精读                 | [vega](../02_model_systems/multimodal_generation/papers/vega.md)                         |
| LongLive-2.0: An NVFP4 Parallel Infrastructure for Long Video Generation（arXiv:2605.18739） | 深度精读；NVFP4/Balanced SP | [longlive-2-0](../02_model_systems/multimodal_generation/papers/longlive-2-0.md) |
| EchoWM: Open and Enterable Omnimodal World Models（arXiv:2608.23189v1；别名：Echo-WM、EchoWM-Flash） | 深度精读；相对 6-DoF 相机意图、联合音视频、4 步因果 rollout 与有界缓存 | [echowm](../02_model_systems/multimodal_generation/papers/echowm.md) |

### Multimodal understanding（3）

| Paper | 状态 | Canonical |
|---|---|---|
| Douyin Multimodal Embedding Model Technical Report（DME；arXiv:2608.02148v3） | 深度精读；证据定位与跨条件重建 | [douyin-multimodal-embedding](../02_model_systems/multimodal_understanding/papers/douyin-multimodal-embedding.md) |
| MCPO: Modality-Contrastive Preference Optimization for Multimodal Chain-of-Thought Compression（MCPO；arXiv:2609.04947v1；别名：Modality-Contrastive Preference Optimization） | 深度精读；版本锁定 v1；官方代码与完整时延环境未披露 | [mcpo](../02_model_systems/multimodal_understanding/papers/mcpo.md) |
| dNaViT: Discrete Codes are General-Purpose Visual Representations（arXiv:2611.12426v1；别名：Discrete Native-resolution Vision Transformer） | 精读已起草；review/publisher 验证待完成 | [dnavit](../02_model_systems/multimodal_understanding/papers/dnavit.md) |

### Speculative decoding（22）

| Paper | 状态 | Canonical |
|---|---|---|
| D²SD | 深度精读 | [d2sd](../02_model_systems/speculative_decoding/papers/d2sd.md) |
| DFlash | 深度精读 | [dflash](../02_model_systems/speculative_decoding/papers/dflash.md) |
| DeLS-Spec / arXiv:2607.07409 | 深度精读；首轮协同与下标映射已澄清 | [dels-spec](../02_model_systems/speculative_decoding/papers/dels-spec.md) |
| DSpark | 深度精读 | [dspark](../02_model_systems/speculative_decoding/papers/dspark.md) |
| HyperDFlash | 深度精读 | [hyperdflash](../02_model_systems/speculative_decoding/papers/hyperdflash.md) |
| JetSpec | 深度精读 | [jetspec](../02_model_systems/speculative_decoding/papers/jetspec.md) |
| P-EAGLE | 深度精读 | [p-eagle](../02_model_systems/speculative_decoding/papers/p-eagle.md) |
| AngelSpec / arXiv:2607.25852 | 深度精读 | [angelspec](../02_model_systems/speculative_decoding/papers/angelspec.md) |
| TorchSpec / PyTorch Blog 2026-03-19 | 深度精读；技术博客与代码系统 | [torchspec](../02_model_systems/speculative_decoding/papers/torchspec.md) |
| AcceptMoE: Commitment-Weighted Self-Sizing Verifier Expert Sets for Efficient MoE Speculative Decoding（arXiv:2608.02989） | 深度精读；约束路由与 offload cache 剪枝 | [acceptmoe](../02_model_systems/speculative_decoding/papers/acceptmoe.md) |
| LibraSpec: Dynamic Diffusion-Based Speculative Decoding via Marginal-Gain-Driven Optimization（arXiv:2608.08721） | 深度精读；边际收益驱动的扩散式动态 speculative length | [libraspec](../02_model_systems/speculative_decoding/papers/libraspec.md) |
| Approximate Speculative Decoding（arXiv:2608.03447v3） | 深度精读；局部 regret、block cap、请求级账本与连续后缀复用；含代码与数值口径审计 | [approximate-speculative-decoding](../02_model_systems/speculative_decoding/papers/approximate-speculative-decoding.md) |
| When Parallel Drafter Meets Parallel Speculative Decoding（DPara；arXiv:2609.27396v1） | 深度精读；已补普通 SD→SSD→DPara 前置链；多锚点 M-DFlash、结果无关预计算、无预测诱发回退；源码/代码未取得 | [dpara](../02_model_systems/speculative_decoding/papers/dpara.md) |
| DLoop: Looped Speculative Decoding（arXiv:2610.07659v1） | 深度精读；多 drafting stage 合并一次 lossless verification | [dloop](../02_model_systems/speculative_decoding/papers/dloop.md) |
| D-Loop: Looped Diffusion Drafting for Speculative Decoding（arXiv:2610.06011v1） | 深度精读；共享 backbone 的 prefix-conditioned suffix regeneration | [d-loop](../02_model_systems/speculative_decoding/papers/d-loop.md) |
| DRelay: Global Draft Context for Prefix-Aware Parallel Speculative Decoding Repair（arXiv:2610.01439v1） | 深度精读；global candidate read 与 prefix-aware repair | [drelay](../02_model_systems/speculative_decoding/papers/drelay.md) |
| SpecPilot: Autonomous Algorithm Discovery and Systems Optimization for Speculative Decoding（arXiv:2611.02501v1；简称 SpecPilot） | 深度精读；叙事修订 v1.1.0，review validator 通过；按部署代理优化、W12、树验证、两级验证与 batch 调度；官方代码 commit 已核验，GPU 基准未独立运行。旧版 manifest 尚未恢复，迁移问题 SPEC-PILOT-MANIFEST-001 未解，canonical publication blocked | [specpilot](../02_model_systems/speculative_decoding/papers/specpilot.md) |
| DNeo: Your Parallel Draft Model Needs Better Target Feature Encoding（arXiv:2611.21925v1；MoFA） | 深度精读；解释全连接、逐坐标受限投影与 MoFA 的区别；Table 5 报告训练 TPF，DNeo 内 MoFA/受限投影数值相差约 0.36%（原文称 0.3% 以内）；官方代码未核验；拒绝记忆消融口径有 +0.182/+0.189 TPF 差异 | [dneo](../02_model_systems/speculative_decoding/papers/dneo.md) |
| DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity（arXiv:2611.34776v1） | 深度精读；目标稀疏 KV 与索引共享、长上下文接受长度/吞吐、消融及官方代码固定 commit | [dfly2](../02_model_systems/speculative_decoding/papers/dfly2.md) |
| Parallel-Parallel Speculative Decoding（PaPaSpec，arXiv:2611.37439v1） | 精读已建立；发布受阻，18 项原图目视 QA 待完成 | [papaspec](../02_model_systems/speculative_decoding/papers/papaspec.md) |
| Training Parallel Speculative Draft Models by Directly Minimizing Expected Decoding Rounds（EDR，arXiv:2610.10411v1） | 深度精读；跨轮占用与 TD 梯度；实验仅直接比较 E2E-TV，增益较小 | [edr](../02_model_systems/speculative_decoding/papers/edr.md) |
| FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding（arXiv:2612.37709v1） | 深度精读；冻结目标加行门控 LoRA；单请求/GB200/FP8 主证据，非贪心验证规则与代码仍受限 | [fusespec](../02_model_systems/speculative_decoding/papers/fusespec.md) |

### Kernel agents（4）

| Paper | 状态 | Canonical |
|---|---|---|
| AscendCraft | Paper note | [ascend-craft](../03_agentic_workflows/kernel_agents/papers/ascend-craft.md) |
| AscendKernelGen | Paper note | [ascend-kernel-gen](../03_agentic_workflows/kernel_agents/papers/ascend-kernel-gen.md) |
| s1: Simple test-time scaling | Paper note | [s1-test-time-scaling](../03_agentic_workflows/kernel_agents/papers/s1-test-time-scaling.md) |
| Towards Automated Kernel Generation | Paper note | [towards-automated-kernel-generation](../03_agentic_workflows/kernel_agents/papers/towards-automated-kernel-generation.md) |

## 维护审计

更新本文件时至少检查：

- `rg --files | rg '(^|/)papers/[^/]+\.md$' | rg -v '^(_artifacts|99_references)/'` 的结果与明细表一一对应；
- domain 汇总计数等于明细行数；
- 每条 canonical 链接可解析；
- 新 Paper 的状态、父级 Survey/Index 和资产 owner 已确认；
- rename/合并后旧 slug 不再残留；
- 本文件只登记正式知识，不登记 `_artifacts` 内的临时 review package。
