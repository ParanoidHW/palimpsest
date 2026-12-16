# 训练与评测数据集

[领域入口](../README.md) · [交互目录](speculative-dataset-catalog.html)

**阅读规则：**训练集与评测集分别列出。数据量优先采用 HF 当前修订的 split 或文件计数；公开材料没有给出的总量、长度、生成模型或 harness 字段统一标为 待补/需核验 ，不把推断写成数据卡事实。各卡片展开后列出 HF 仓库、对应读取日期与修订 SHA；仓库版本与论文实验版本须分别核对。

## 训练数据集（18）

训练集用于学习草稿模型的下一个 token 分布；数据版本、切分方式和处理链需要与训练配置一起记录。

### 综合指令

#### open-perfectblend

通用指令、数学、代码、聊天和工具交互的混合训练语料。

1,420,909 条 · 多轮对话 · train split

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/mlabonne/open-perfectblend)
[镜像数据集页](https://hf-mirror.com/datasets/mlabonne/open-perfectblend)

**特点**

- **最终规模：**1,420,909 条。
- **切分：**仅有 `train` split。
- **字段：**`conversations`（多轮消息，含 `from` 与 `value`）和 `source`。
- **数据体积：**约 2.95 GB；压缩下载约 1.48 GB。
- **长度：**数据卡未给出 token 或字符长度范围，需下载后统计。
- **领域汇总（按来源归类）：**
  - 数学：595,035（MetaMathQA 395,000 + Orca Math 200,035）
  - 代码：111,272（Evol-CodeAlpaca）
  - 聊天：265,227（UltraChat 207,865 + LMSYS 57,362）
  - 工具/Agent 交互：288,579（UltraInteract）
  - 通用指令：61,492（AutoIF）
  - 偏好数据：244,767（UltraFeedback 187,405 + LMSYS 57,362）
- 上述领域统计来自去重前来源，且领域有重叠；不能直接相加为最终规模。

**生成来源**

- Open-PerfectBlend 是公开发布的混合指令训练集；规模以 HF 当前 `train` 文件的实际计数为准。
- **来源明细（去重前）：**
  - MetaMathQA：395,000
  - UltraInteract_sft：288,579
  - UltraChat 200k：207,865
  - Orca Math Word Problems：200,035
  - UltraFeedback Binarized：187,405
  - Evol-CodeAlpaca：111,272
  - AutoIF-instruct：61,492
  - LMSYS Arena Human Preference：57,362
- 原始混合条目合计 1,509,010 条；去重移除约 88.1k 条后形成当前训练集。
- 数据卡说明各来源使用 Apache 2.0 或 MIT 许可证。

**生成模型**

- 不是单一生成模型产生的数据集。
- 数据卡未提供统一的生成模型；来源数据可能各自有不同生成或筛选过程。
- 用于投机训练时，target checkpoint、标签生成模型和 hidden states 提取配置需另行记录。

**Harness / 处理链**

- 公开数据卡未提供统一的训练 harness。
- 当前可确认的处理是混合、去重并统一为对话字段。
- 分词、截断/拼接、train/validation 切分，以及接入投机训练所需的 target 标签或 hidden states 提取方式：待按实验配置补充 。

**HF 修订与核验**

[mlabonne/open-perfectblend · SHA af60f3c](https://huggingface.co/datasets/mlabonne/open-perfectblend/tree/af60f3c)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[D²SD](../papers/d2sd.md)、[DSpark](../papers/dspark.md)、[DPara](../papers/dpara.md)：作为草稿训练提示来源，并由目标模型重生成回答。

#### Nemotron-Post-Training-Dataset-v2

英语及五种其他语言的数学、代码和通用后训练数据。

九个 split 共 6,341,414 条（公开元数据） · Parquet · 需授权访问数据

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/nvidia/Nemotron-Post-Training-Dataset-v2)[公开 API 元数据](https://hf-mirror.com/api/datasets/nvidia/Nemotron-Post-Training-Dataset-v2)

**特点**

- **规模：**九个 split 共 6,341,414 条（按公开元数据逐项相加）；英语四类 1,397,187 条，多语言五类 4,944,227 条。
- **英语：**`stem` 355,000、`chat` 627,720、`math` 239,467、`code` 175,000。
- **多语言：**日语 975,202、德语 1,015,314、意大利语 1,016,503、西班牙语 935,704、法语 1,001,504。
- **格式：**Parquet；公开元数据列下载体积约 44.4 GB、展开体积约 98.4 GB。
- **序列长度：**公开元数据未给出逐条 token 长度分布。

**生成来源**

- 公开说明称该发布包含 SFT 与 RL 数据，扩展到西班牙语、法语、德语、意大利语和日语，面向数学、代码、通用推理和指令遵循。
- 公开文件按主题/语言分 split；各来源比例、去重和质量筛选方法未从可访问元数据核实。

**生成模型**

未核实
公开元数据仅有 `generator` 字段定义，没有给出该字段的取值或统一生成模型。

**Harness / 处理链**

- 公开字段：`uuid`、`license`、`generator`、`version`、`category`、`reasoning`、`messages`（`role`/`content`）。
- 仓库 SHA `5c89e01`；下载数据与原始 README 需先通过 Hugging Face 的访问授权，本次只核验公开 API 元数据。
- 投机训练另需按目标模型重新生成回答，并记录 target checkpoint、采样、截断和 hidden-state 提取；公开元数据没有提供这一处理链。

**HF 修订与核验**

[nvidia/Nemotron-Post-Training-Dataset-v2 · SHA 5c89e01](https://huggingface.co/datasets/nvidia/Nemotron-Post-Training-Dataset-v2/tree/5c89e01)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[DFlash](../papers/dflash.md)、[JetSpec](../papers/jetspec.md)；采用关系不改变 HF 仓库的 6,341,414 条 split 计数。

#### Step-3.5-Flash-SFT

多语言聊天、推理、代码和工具代理任务的监督训练语料。

官方规模档位：100 万至 1000 万条 · 原始 JSON + 分词器专用编译分片

**获取地址**

[官方数据集页](https://huggingface.co/datasets/stepfun-ai/Step-3.5-Flash-SFT)[官方推荐训练框架](https://github.com/stepfun-ai/SteptronOss)

**特点**

- **场景：**面向聊天模型的多语言监督微调，数据卡标注对话、推理、代码和工具代理任务。
- **规模：**公开元数据仅给出 100 万至 1000 万条的规模档位；精确样本数及逐条 token 长度尚未核实。仓库列出 100 个原始 JSON 分片，另有不同分词器的编译产物；二者不可合计为训练样本数。
- **字段：**每条样本的 `conversations` 保存有序消息；消息包含角色、正文、逐轮损失标记，可选助手推理内容。

**生成来源**

- StepFun 官方发布的通用领域监督训练语料；`json/` 是原始数据，`tokenizers/` 提供 Step-3.5-Flash 和 Qwen3 的分词器快照，`compiled/` 是按分词器制作的训练分片。
- 数据卡未披露各子领域的样本占比、采样比例和全部原始来源；不能据任务标签推算具体构成。

**生成模型**

- 数据卡没有给出统一的回答生成模型，也没有逐子集生成模型映射。
- 数据集名称中的 Step-3.5-Flash 是训练适配目标，不能据此推定所有回答均由该模型生成。

**Harness / 处理链**

- 官方推荐 StepTronOSS：选定分词器的对话模板后按顺序打包，参考流程仅对最后一轮用户之后且损失标记为 1 的助手 token 计算损失。
- 复现官方配方时使用顺序采样，不打乱样本；分词器快照与对应编译分片必须配套，编译环境要求 `transformers<5.0`。
- 这些编译分片只适配 StepTronOSS；用于投机草稿训练需从原始对话重新建立目标模型对齐、回答与隐藏状态提取链。
- 官方数据卡要求同时遵守 Apache-2.0 与 CC-BY-NC-2.0，不能二选一。数据集版本 SHA：`c994154`。

**HF 修订与核验**

[stepfun-ai/Step-3.5-Flash-SFT · SHA c994154](https://huggingface.co/datasets/stepfun-ai/Step-3.5-Flash-SFT/tree/c994154)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用。

#### Qwen3-4B-Instruct-100K

面向 Qwen3-4B 的局部草稿头训练数据。

方案标记约 100K 条 · canonical HF 仓库未确认

**获取地址**

DeLS-Spec 分析中的训练来源；[HF 名称相近的备份仓库](https://huggingface.co/datasets/TY233/qwen3-4b-instruct-100k-backup)

**特点**

- **方案名称：**DeLS-Spec 将该来源称为约 **100,000** 条 Qwen3-4B 指令样本；这是论文配方中的数量标记。
- **HF 数量：**尚未找到可确认的 canonical HF 仓库和样本计数；名称中的 100K 不能作为 HF 当前版本的核验数量。
- **HF 边界：**检索到的是名称相近的第三方备份仓库，未确认与论文原始文件、筛选条件和版本一致。
- **长度：**论文与可访问 HF 元数据未锁定 token 长度分布，应按实际 prompt/answer 统计。

**生成来源**

- 属于目标模型指令数据，而不是通用 benchmark；论文可能对回答做过筛选或重生成。
- 不能把“100K”理解为 HF 当前备份仓库已核验的样本数。

**生成模型**

- 响应生成模型、采样温度和质量过滤未核实。
- 应以 DeLS-Spec 的实验配置或作者发布的原始文件为准。

**Harness / 处理链**

- 使用前锁定论文指定文件和 checksum；若只能使用第三方备份，必须单独标为复现替代版本。
- 按 Qwen3-4B 对话模板序列化，记录 truncation、loss mask、target logits/hidden states 生成方式。
- 不能与 Qwen3-8B-ShareGPT 合并为一个训练分布。

**HF 修订与核验**

未找到可确认与论文训练集一致的 HF 仓库。

**采用关系**

[DeLS-Spec](../papers/dels-spec.md) 的 Qwen3-4B 设置。

#### Magpie

合成指令和回答。

多个 HF 发布系列 · 示例版本 1,000,000 条

**获取地址**

[Magpie HF 组织页](https://huggingface.co/Magpie-Align)
[示例数据集版本](https://huggingface.co/datasets/Magpie-Align/Llama-3-Magpie-Pro-1M-v0.1)

**特点**

- **不是单一仓库：**HF 有多个 Magpie 发布系列；论文使用的子集必须按名称、模型、版本和筛选条件锁定。
- **示例版本：**Llama-3-Magpie-Pro-1M-v0.1 含 1,000,000 条训练样本，字段包括 input/output、对话、任务类别、难度、质量评分及长度元数据；不能将示例规模套用到所有 Magpie 版本。
- **场景：**合成指令、回答和质量/难度标注，适合通用指令监督训练。

**生成来源**

- Magpie 通过自生成流程从指令模型生成用户指令，再生成助手回答，并进行质量筛选与去重。
- Multi-Token Self-Distillation 使用 Magpie 时，应区分原始指令数据和论文另外生成的 target 标签。

**生成模型**

- 不同 Magpie 数据集以 Llama、Qwen 等不同模型生成；示例 Pro 版本字段含 `model`，但不能据此代表全部 Magpie。
- 训练复现必须记录生成模型、温度、top-p 和质量过滤阈值。

**Harness / 处理链**

- 锁定具体 HF dataset repo/revision，按 input/output 或 conversations 构造对话模板。
- 使用长度、难度、质量字段做采样时，保存过滤条件和最终样本数。
- 修订示例 SHA `243fd9d`；“Magpie”卡片不再用一个未指明版本代替整个项目。

**HF 修订与核验**

HF 有多个 Magpie 发布版本，论文所用子集尚未锁定。

**采用关系**

[Multi-Token Self-Distillation](../../ICML/2026/papers/multi-token-self-distillation.md) 用于训练。

#### Dolly 15K

开放式指令与回答。

train 15,011 条 · instruction / context / response

**获取地址**

[HF 数据集页](https://huggingface.co/datasets/databricks/databricks-dolly-15k)

**特点**

- **规模：**HF `train` split 为 15,011 条人工编写样本，只有 train 语义，没有官方 validation/test split。
- **任务：**开放问答、信息抽取、摘要、分类、创意写作等指令场景；context 字段可为空。
- **字段：**训练前确认 `instruction`、`context`、`response` 与 `category` 的实际类型和空值处理。

**生成来源**

- Databricks 员工依据任务类别编写和整理，不是从用户生产日志直接采样。
- SelfJudge 使用其中的训练提示时，论文的切分/重采样口径优先于 HF 仓库整体。

**生成模型**

- 无统一生成模型；回答主要是人工撰写。
- 不能把 Dolly 的人工回答与其它模型合成指令集混作同一生成来源。

**Harness / 处理链**

- 修订 SHA `bdd27f4`；将 instruction/context/response 按目标模型模板序列化。
- 固定空 context、类别均衡、最大长度和 loss mask；如与其它来源混合，记录采样比例与去重。
- HF 许可证为 CC-BY-SA-3.0，投机训练发布模型/数据处理结果前需保留署名与相同方式共享要求。

**HF 修订与核验**

[databricks/databricks-dolly-15k · SHA bdd27f4](https://huggingface.co/datasets/databricks/databricks-dolly-15k/tree/bdd27f4)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[SelfJudge](../../ICML/2026/papers/selfjudge.md) 用于验证器训练。

### 智能体轨迹

#### TMax-SFT-16.5K

终端 Agent 在任务环境中的交互轨迹，用于监督训练。

卡片规模约 16,500 条；API 未给 split 行数 · 约 2,000 个环境 · Parquet

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/allenai/TMax-SFT-16.5K)
[镜像数据集页](https://hf-mirror.com/datasets/allenai/TMax-SFT-16.5K)
[TMax 代码](https://github.com/hamishivi/tmax)

**特点**

- **规模：**数据集卡以 16.5K 命名，表示约 16,500 条轨迹；公开 API 没有返回可机器核验的 split 行数，因此这里将其标为卡片规模而非精确计数。
- **环境：**约 2,000 个终端/软件环境；环境数不等于轨迹数。
- **格式：**单一 Parquet 训练文件，另附 `tasks.zip`。
- **任务形态：**终端 Agent 轨迹；token 长度范围未在数据卡中给出。

**生成来源**

- 由 TMax 项目生成的环境与任务组成。
- 数据卡称轨迹来自 Qwen 3.6 27B。
- 许可证说明还指出数据包含 Gemini 3.1 Pro 生成的输出；两者在链路中的具体分工需结合论文和代码确认。

**生成模型**

- 主要轨迹模型：Qwen 3.6 27B。
- 数据卡另提到 Gemini 3.1 Pro 输出，但未说明其对应的具体子集或步骤。

**Harness / 处理链**

- 官方配套 TMax 代码与约 2K 环境定义。
- 训练前仍需核对轨迹字段、终端交互格式、截断/拼接规则和 hidden states 提取方式。

**HF 修订与核验**

[allenai/TMax-SFT-16.5K · SHA 848e218](https://huggingface.co/datasets/allenai/TMax-SFT-16.5K/tree/848e218)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用。

#### Nemotron-SFT-Agentic-v2

工具调用、客户服务与搜索任务的 Agent 训练轨迹。

数据卡总量字段 991,900 条；分类合计存在差异 · JSONL · 对话与工具元数据

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/nvidia/Nemotron-SFT-Agentic-v2)
[镜像数据集页](https://hf-mirror.com/datasets/nvidia/Nemotron-SFT-Agentic-v2)

**特点**

- **总量：**991,900 条（数据卡 quantification 表）。
- **tool_calling：**707,052 条。
- **customer_service：**278,880 条，覆盖 838 个领域。
- **search：**5,968 条；多数轨迹约需 10–30 次搜索调用。
- **体积：**约 20 GB；JSONL，对话、工具规格和元数据。
- 数据卡叙述中另写 tool-calling 约 1.2M，和 quantification 表不一致；训练配置应以实际文件计数为准。

**生成来源**

- 合成的单轮与多轮工具调用轨迹。
- 工具调用由 User、Agent、Tool environment 三个角色模拟。
- 工具来源包括 UltraTool、ToolEyes、AutoTools、API-Bank、Glaive function calling，以及部分 Toucan 轨迹。
- 轨迹经过 LLM judge 打分和过滤。

**生成模型**

- 工具调用模拟与评测：DeepSeek-V3.2、GLM-4.6。
- 搜索子集使用带网页搜索工具的模型，具体模型未公开。
- 客户服务子集的具体生成模型未公开。

**Harness / 处理链**

- 三角色模拟：用户提出目标，Agent 规划并调用工具，工具环境返回结果。
- 训练时需保留工具定义、调用参数、工具结果与消息顺序。
- 许可证字段同时列出 CC BY 4.0、Apache 2.0、MIT，使用前需按来源核对。

**HF 修订与核验**

[nvidia/Nemotron-SFT-Agentic-v2 · SHA 7c80483](https://huggingface.co/datasets/nvidia/Nemotron-SFT-Agentic-v2/tree/7c80483)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用。

#### Nemotron-SFT-Agentic-v4

工具调用与基于工具返回文档的知识任务训练。

634,664 条对话 · tool_calling / knowledge_agent

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/nvidia/Nemotron-SFT-Agentic-v4)
[镜像数据集页](https://hf-mirror.com/datasets/nvidia/Nemotron-SFT-Agentic-v4)

**特点**

- **总量：**634,664 条对话记录。
- **tool_calling：**549,707 条。
- **knowledge_agent：**84,957 条。
- **体积：**18.88 GB。
- **字段：**`messages`、`tools`、`uuid`、`parallel_tool_calls`、`used_in`。

**生成来源**

- 合成的单轮与多轮工具调用轨迹。
- `tool_calling` 覆盖工具选择、参数生成和工具结果使用。
- `knowledge_agent` 在工具返回的文档/策略文本上完成任务；独立文档语料和后端不随数据集发布。
- 数据采集与标注方式为人工、合成和自动化混合。

**生成模型**

- 数据卡明确写明生成模型：Qwen3.5-397B-A17B、GLM-5.2。
- 模型与子集的对应关系未进一步拆分。

**Harness / 处理链**

- 保留消息顺序、工具定义以及工具调用与结果的关联。
- 若训练不需要推理轨迹，可从 assistant 消息中移除 `reasoning_content`，保留回答和工具调用。
- 许可证为 OpenMDW-1.1；人物设定还涉及 CC-BY-4.0 的 Nemotron-Personas-USA。

**HF 修订与核验**

[nvidia/Nemotron-SFT-Agentic-v4 · SHA a4593a2](https://huggingface.co/datasets/nvidia/Nemotron-SFT-Agentic-v4/tree/a4593a2)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用。

### 强化学习混合

#### Nemotron-RL-Super-Training-Blends

数学、代码、Agent 工具等任务的分阶段 RL 训练混合。

六阶段共 479,303 条 · RLVR / SWE / RLHF · JSONL

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/nvidia/Nemotron-RL-Super-Training-Blends)[NVIDIA 数据卡](https://huggingface.co/datasets/nvidia/Nemotron-RL-Super-Training-Blends/blob/main/README.md)[占位符回填脚本](https://huggingface.co/datasets/nvidia/Nemotron-RL-Super-Training-Blends/blob/main/fill_placeholders.py)

**特点**

- **规模：**六阶段合计 479,303 条；数据卡列文件体积合计约 26.3 GB。
- **RLVR：**`rlvr1` 138,712、`rlvr2` 156,278、`rlvr3` 107,037。
- **SWE：**`swe1` 50,661、`swe2` 1,444；**RLHF：**`rlhf` 25,171。
- **格式：**六个 JSONL 文件；数据卡未公布逐条输入或输出 token 长度分布。

**生成来源**

- 数据卡明确称这是 Nemotron-3-Super-120B-A12B 的六阶段 RL 训练混合；各阶段给出来源及采样比例，另有未公开训练数据。
- RLVR 混合数学、Agent 工具、代码、指令遵循、安全和奖励模型等来源；SWE 由 R2E-Gym 与 SWE-Gym 混合；RLHF 由 Agent 对话、身份遵循与 GenRM 数据混合。
- DAPO-Math-17k 和 Skywork-OR1-RL-Data 使用指向原数据的占位符；竞争编程来源排除 `tacos` 与 `apps` 子集。

**生成模型**

- 本数据集是训练混合，不是单一生成模型的输出；各来源的生成或标注方式不同。
- 数据卡只将收集与标注概括为人工/合成混合，不能据此指定统一的回答生成模型。

**Harness / 处理链**

- NeMo Gym 兼容的文本 RL 数据；按阶段使用对应混合比例，并依技术报告所述按通过率从高到低排序。
- 使用前运行 `fill_placeholders.py` 回填两种占位符，并分别检查来源许可证。
- 数据卡 SHA `79c4deb`；它记录的是 Nemotron 3 Super 的 RL 混合，不能直接等同于另一篇 Nemotron 3.5 论文的最终 MTP rollout 数据或两数据集间的采样比例。

**HF 修订与核验**

[nvidia/Nemotron-RL-Super-Training-Blends · SHA 79c4deb](https://huggingface.co/datasets/nvidia/Nemotron-RL-Super-Training-Blends/tree/79c4deb)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用。

### 代码指令

#### CodeAlpaca 20K

代码生成、编辑和优化的英文指令与回答，适合补充代码训练场景。

原版约 20,000 条 · instruction / input / output · JSON

**获取地址**

[原项目与生成脚本](https://github.com/sahil280114/codealpaca)[Hugging Face 数据文件](https://huggingface.co/datasets/sahil2801/CodeAlpaca-20k)

**特点**

- **规模：**原项目公布约 20,000 条英文代码指令；Hugging Face 发布文件为约 8.1 MB 的 JSON，只有训练数据，没有官方评测切分。
- **字段：**`instruction`（任务）、`input`（可选上下文）、`output`（回答）；原项目称约 40% 样本有非空输入。
- **长度：**未公布逐条 token 长度分布；原项目微调配置中的最大长度 512 是训练截断参数，不是数据集长度范围。

**生成来源**

- Code Alpaca 项目沿用 Stanford Alpaca 的 Self-Instruct 生成方法，将种子任务和提示改为代码生成、编辑与优化。
- 它是原版约 20K 数据；**不是**经指令演化扩增的 Evol-CodeAlpaca，也不能用后者约 111K 的规模替代。
- 该数据集可与其他代码指令数据混合使用；用于草稿模型时需另行记录样本筛选、回答重生成和目标模型标签配置。

**生成模型**

- 原项目明确写明 `output` 由 `text-davinci-003` 生成。
- 代码任务生成流程继承 Self-Instruct；不能把原始回答直接当作目标模型的输出分布。

**Harness / 处理链**

- 原项目提供生成脚本和基于 Hugging Face Transformers、DeepSpeed 的普通监督微调脚本；它们不是投机草稿模型训练程序。
- 投机训练需按目标模型的对话模板构造提示，决定是否重生成回答，再提取目标 token 或隐藏状态，并记录训练与评测切分。
- 原项目仓库标注 Apache-2.0；Hugging Face 数据页标注 CC-BY-4.0，使用前分别核对代码与数据授权。数据页版本 SHA：`152bb5e`。

**HF 修订与核验**

[sahil2801/CodeAlpaca-20k · SHA 152bb5e](https://huggingface.co/datasets/sahil2801/CodeAlpaca-20k/tree/152bb5e)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[DFlash](../papers/dflash.md)、[JetSpec](../papers/jetspec.md)；采用关系与 HF 仓库规模分开记录。

#### OpenCodeInstruct

代码任务指令与回答。

HF train 5,000,000 条 · 字段含 input / output / unit tests

**获取地址**

[数据集页](https://huggingface.co/datasets/nvidia/OpenCodeInstruct)

**特点**

HF `train` 配置含 5,000,000 条；字段包括 `input`、`output`、`domain`、`unit_tests` 和 `tests_execution_status`。这是 HF 当前修订的仓库计数。

**生成来源**

公开代码指令语料。

**生成模型**

不同子集来源可能不同，不能假设单一生成模型。

**Harness / 处理链**

训练前核对语言、许可、样本切分与目标回答重生成设置。

**HF 修订与核验**

[nvidia/OpenCodeInstruct · SHA 8f3ba5b](https://huggingface.co/datasets/nvidia/OpenCodeInstruct/tree/8f3ba5b)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[P-EAGLE](../papers/p-eagle.md) 用于并行草稿训练。

#### Evol-CodeAlpaca

由代码任务扩写而成的英文指令与回答，覆盖代码编写、解释和调试。

HF 标注 100K–1M；精确行数未公布 · 中位序列长度 471 · instruction / output

**获取地址**

[HF 数据集页](https://huggingface.co/datasets/theblackcat102/evol-codealpaca-v1)

**特点**

- **HF 规模档位：**`100K<n<1M`（卡片标注）；卡片没有给出精确条数，不能把档位写成精确总量。
- **样本长度：**数据卡报告中位序列长度为 **471**；这是数据卡的 sequence length 统计，不能直接当作特定 tokenizer 下的 token 数。
- **切分与格式：**该修订包含 `train.jsonl`；每行有 `instruction` 和 `output` 两个字段。
- **语言：**数据卡标注英语；2023-08-26 更新说明称过滤为纯英文指令，并移除回答中“由 OpenAI 训练”之类表述。
- **版本：**HF 修订 `c752423`。仓库当前 API 未返回 split 行数，因此准确样本总数仍未公开核实。

**生成来源**

- 以 `HuggingFaceH4/CodeAlpaca_20K` 为基础，采用与 WizardCoder 相似的 Evol-Instruct 方法，用 10 种策略扩展指令并生成回答。
- 数据卡称新增一种语言转换策略，可将已有指令转换成中文；当前该仓库卡片同时标注英语，中文版本另行发布为 `theblackcat102/evol-code-zh`，不要把两个仓库合并计数。
- 数据卡提示该数据与 OpenHermes-2.5 存在重复问题，训练混合时应进行去重。

**生成模型**

- 数据卡注明使用 `gpt-4-0314` 与 `gpt-4-0613` 扩写并作答，主要由 `gpt-4-0314` 生成。
- 许可证为 Apache-2.0。

**Harness / 处理链**

- 面向代码生成、解释、调试、修复和改写等指令跟随训练；回答包含代码和自然语言说明。
- 卡片与数据样例未定义统一的代码执行测试字段；若用于代码能力训练，不应假设每条都有可运行测试或通过标签。
- 用于草稿模型时，另外记录目标模型是否重生成回答、序列化模板、截断长度和 hidden states 提取配置。

**HF 修订与核验**

[theblackcat102/evol-codealpaca-v1 · SHA c752423](https://huggingface.co/datasets/theblackcat102/evol-codealpaca-v1/tree/c752423)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[HyperDFlash](../papers/hyperdflash.md) 第二阶段包含该数据；也是 Open-PerfectBlend 的来源之一。

### 对话指令

#### UltraChat

多轮对话指令训练。

200k 配置约 207,865 条 · 多配置发布 · 对话消息

**获取地址**

[原引用地址](https://huggingface.co/datasets/stingning/ultrachat)
[HF 当前仓库](https://huggingface.co/datasets/openbmb/UltraChat)

**特点**

- **内容：**多轮用户—助手对话，覆盖通用问答、写作、推理、代码等指令场景。
- **HF 数量：**HF 发布包含不同配置/筛选版本；常见的 `200k` 配置约 207,865 条对话，不能把该配置数量当作整个 UltraChat 仓库所有配置的总量。
- **字段与长度：**以有序对话消息为核心；具体字段随配置和修订变化，训练前应锁定配置。HF 卡未提供统一的逐条 token 分布，需按 tokenizer 和对话模板重新统计。

**生成来源**

- UltraChat 是公开的合成对话语料，Open-PerfectBlend 也将 UltraChat 200k 作为混合来源。
- 数据集级别的来源是多任务指令提示与生成回答，不是单一自然对话日志。

**生成模型**

- 不同发布版本或子集可能使用不同生成模型；HF 数据卡未提供一个可用于所有样本的统一模型映射。
- P-EAGLE 使用的具体筛选和重生成链需以论文配置为准。

**Harness / 处理链**

- 先固定 HF 仓库、配置和对话模板，再将消息序列化为训练 token。
- 投机训练需决定是否用 target 重新生成回答、保留 system/user 消息、截断长对话以及如何构造 hidden-state 标签。
- 原引用仓库 `stingning/ultrachat` 在 HF API 中指向 `openbmb/UltraChat`；页面已保留两者关系，避免把迁移误写成新数据集。

**HF 修订与核验**

[openbmb/UltraChat · SHA f220fe7](https://huggingface.co/datasets/openbmb/UltraChat/tree/f220fe7)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[P-EAGLE](../papers/p-eagle.md) 直接用于训练；也是 Open-PerfectBlend 的混合来源之一。

#### EagleChat

对话和指令训练来源。

HyperDFlash 公开阶段约 300K 条（方案近似量） · HF API 未提供精确行数

**获取地址**

[HF 同名仓库](https://huggingface.co/datasets/zhaode/EagleChat)
[Eagle 论文线索](https://arxiv.org/abs/2401.04639)

**特点**

- **HF 边界：**HF 同名仓库存在，但公开 API 未返回可核验的 dataset_info 样本统计；不能用仓库名推导样本数。
- **内容：**对话/指令样本，适合转成多轮监督序列；具体消息字段与分片需按该修订下载确认。
- **论文采用量：**HyperDFlash 将公开阶段描述为约 **300,000** 条 instruction/dialogue/code examples，主要来自 EagleChat；这是方案训练配方的近似量，不是 HF 仓库的精确行数。
- **长度：**HF 卡和公开 API 未给出统一 token 长度分布，应按下载文件和目标 tokenizer 统计。

**生成来源**

- 属于公开对话指令来源；论文使用时可能经过筛选、重混合或目标模型重生成。
- 不能把 EagleChat 与 UltraChat、Open-PerfectBlend 的混合条目合并计数。

**生成模型**

- 当前 HF 数据卡未给出可核验的统一生成模型及子集映射。
- 使用时应记录实际读取的文件、过滤条件和回答是否由 target 重生成。

**Harness / 处理链**

- 先锁定 HF 仓库修订 `41bf3e5`，再统计消息字段、样本量和长度分布。
- 训练前明确 system/user/assistant 角色映射、截断与拼接规则，避免把工具结果或 reasoning 内容误当监督答案。
- 与 HyperDFlash 论文中的阶段配方分开保存，不能仅凭同名仓库宣称已完成版本核验。

**HF 修订与核验**

找到 zhaode/EagleChat，但尚不能确认与论文使用的子集一致。

**采用关系**

[HyperDFlash](../papers/hyperdflash.md) 第一阶段公开数据主要来源。

#### Qwen3-8B-ShareGPT

面向 Qwen3-8B 的 ShareGPT 风格对话训练。

方案标记约 5K 条 · canonical HF 仓库未确认

**获取地址**

DeLS-Spec 分析中的训练来源；[HF 名称相近的公开仓库](https://huggingface.co/datasets/inference-optimization/Qwen3-8b-sharegpt-5k)

**特点**

- **方案名称：**DeLS-Spec 将该来源称为约 **5,000** 条 ShareGPT 风格对话；数量来自方案配置名称。
- **HF 数量：**尚未找到可确认的 canonical HF 仓库和样本计数；检索到的 5K 第三方仓库不能代表论文原始版本。
- **HF 边界：**当前可检索到的是名称相近的 5K 版本，不能把它当作论文所称完整训练集或直接采用版本。
- **长度与字段：**论文使用的消息字段、对话轮数和 token 分布未公开到可复现程度，需按原始文件统计。

**生成来源**

- ShareGPT 风格的用户—助手多轮对话，来源与筛选规则由论文/作者数据包决定。
- 与 Qwen3-4B-Instruct-100K 分开记录；模型规模不同意味着模板和目标分布也可能不同。

**生成模型**

- 回答生成模型、过滤和是否由 Domino/DeLS-Spec 作者重新生成未核实。
- HF 名称相近仓库只证明存在可下载替代物，不证明论文采用。

**Harness / 处理链**

- 复现时固定原始数据包、消息角色映射、Qwen3-8B 模板、最大长度、packing 和 loss mask。
- 为草稿头生成 target logits/hidden states 时，锁定目标 checkpoint、精度、batch 和缓存策略。
- 若采用 5K 替代仓库，应在实验名称中标注替代版本，不得写成论文原始数据。

**HF 修订与核验**

找到名称相近的第三方仓库，但无法确认论文使用的版本。

**采用关系**

[DeLS-Spec](../papers/dels-spec.md) 的 Qwen3-8B 设置。

### 数学推理

#### GSM8K 训练集

小学数学文字题的分步解答训练。

训练切分约 7.5K 题 · 与测试集隔离

**获取地址**

[HF 数据集页](https://huggingface.co/datasets/openai/gsm8k)

**特点**

- **规模：**HF `main` 配置 train 7,473 题、test 1,319 题；另有 `socratic` 配置，题数相同但解答呈现不同。
- **字段：**`question` 与 `answer`；答案包含分步算式和最终结果。
- **场景：**小学数学文字题，通常需要 2–8 步基础算术；适合训练分步推理回答，但不是专门的草稿 token 数据集。

**生成来源**

- 人工编写并整理的数学文字题与解答，HF 标记为原始来源数据。
- 同名 train/test 是官方切分；训练投机模型时不得把 test 题重混入训练。

**生成模型**

- 题目与标准解答没有统一生成模型。
- 如果用 target 模型重生成推理，应把重生成模型、提示模板和采样参数作为新的处理版本记录，不能把它归因于 HF 原始数据。

**Harness / 处理链**

- 选择 `main` 或 `socratic` 配置，按 question/answer 构造对话或纯文本样本。
- 训练前锁定答案清洗、步骤截断、最大长度、训练/验证切分；评测时固定最终答案抽取和数学等价判断。
- HF 修订 SHA `740312a`；train 规模 7,473 题。

**HF 修订与核验**

[openai/gsm8k · SHA 740312a](https://huggingface.co/datasets/openai/gsm8k/tree/740312a)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[P-EAGLE](../papers/p-eagle.md)、[SelfJudge](../../ICML/2026/papers/selfjudge.md) 使用训练切分。

#### MetaMathQA

数学问题和推理回答。

HF 卡标注约 395,000 条 · query / response / type 字段

**获取地址**

[HF 数据集页](https://huggingface.co/datasets/meta-math/MetaMathQA)

**特点**

- **内容：**数学问题、推理过程和最终回答，面向数学指令微调。
- **HF 数量：**HF 数据卡将 MetaMathQA 标为约 395,000 条数学指令样本；该数量是数据集发布规模，不能用 Open-PerfectBlend 去重前来源量替代。
- **字段：**`query`、`response`、`type`、`original_question` 等；不同修订可能有字段增删，需按 SHA 锁定。HF 卡未给出统一 token 分布，应在目标 tokenizer 下统计。

**生成来源**

- 通过数学问题改写/扩展构造指令与推理回答，常用于数学能力监督微调。
- Open-PerfectBlend 将它与 Orca Math、Evol-CodeAlpaca、UltraChat 等混合，直接使用和混合来源需分开统计。

**生成模型**

- MetaMathQA 不应标成单一“人工题库”；其回答包含模型辅助生成/重述成分。
- 具体生成模型和版本需以 HF 数据卡/论文对应修订为准，当前页面不把它简化成一个统一模型。

**Harness / 处理链**

- 修订 SHA `aa4f34d`；固定字段映射、数学答案清洗、去重和最大长度。
- 用于投机训练时，决定是否让 target 重新生成答案，以及是否只在 assistant reasoning/answer token 上计算损失。
- 记录与 Open-PerfectBlend 混合前后的去重规则，避免重复样本造成草稿头过拟合。

**HF 修订与核验**

[meta-math/MetaMathQA · SHA aa4f34d](https://huggingface.co/datasets/meta-math/MetaMathQA/tree/aa4f34d)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[Multi-Token Self-Distillation](../../ICML/2026/papers/multi-token-self-distillation.md) 直接使用；也是 Open-PerfectBlend 的混合来源之一。

## 评测数据集（23）

评测集应在同一 target、drafter、推理框架和采样协议下运行，重点观察 accepted length 是否转化为端到端收益。MMLU、MMLU-Pro、MATH-500、GPQA-Diamond 和 LongBench v2 以答案准确率衡量能力；HumanEval、HumanEval+ 和 LiveCodeBench 以执行测试的通过率衡量代码能力。对照普通解码与投机解码时，应同时记录能力分数、接受长度、目标模型调用次数和端到端时延；单独的答案分数不能说明加速效果。

SPEED-Bench 的数量和任务结构来自其 Hugging Face 数据卡（通过 `hf-mirror.com` 读取）；SPEED-Bench 当前 HF API 为七个配置（含 v1.1 的 throughput_100k）；“当前公开配置合计”按 HF API 配置相加，不能替代对具体实验 split 的记录。AgentX 的规模、轨迹字段、重放图构造和 warmup 规则来自其 Methodology 页面；原始 provider 模型未公开，且 AgentX 不评价合成 token 的答案质量。AgentX 本身不测接受率/长度：它用 SPEED-Bench coding 类别的 golden acceptance length 固定引擎，再比较 serving / 硬件吞吐；要测接受率或接受长度，应使用 SPEED-Bench 的真实语义输入。

### 数学推理

#### GSM8K

小学数学文字题的最终答案评测。

测试切分约 1.3K 题 · 与训练切分隔离

**获取地址**

[数据集页](https://huggingface.co/datasets/openai/gsm8k)

**特点**

小学数学文字题；HF main 配置 test 1,319 题，train 7,473 题；socratic 配置有相同题数，评测需明确配置。

**生成来源**

人工编写的题目与解答。

**生成模型**

无统一生成模型。

**Harness / 处理链**

固定答案抽取规则；与训练切分隔离。

**HF 修订与核验**

[openai/gsm8k · SHA 740312a](https://huggingface.co/datasets/openai/gsm8k/tree/740312a)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[D²SD](../papers/d2sd.md)、[DFlash](../papers/dflash.md)、[DeLS-Spec](../papers/dels-spec.md)、[DSpark](../papers/dspark.md)、[HyperDFlash](../papers/hyperdflash.md)、[JetSpec](../papers/jetspec.md)、[P-EAGLE](../papers/p-eagle.md)、[DPara](../papers/dpara.md)、[DLoop](../papers/dloop.md)、[D-Loop](../papers/d-loop.md)、[AcceptMoE](../papers/acceptmoe.md)、[LibraSpec](../papers/libraspec.md)、[Approximate Speculative Decoding](../papers/approximate-speculative-decoding.md)、[OnlineSPEC](../../ICML/2026/papers/onlinespec.md)、[SelfJudge](../../ICML/2026/papers/selfjudge.md)。

#### MATH

竞赛数学题的完整评测集合。

test 5,000 题 · 7 个领域 · 难度 1–5 · MATH-500 为子集

**获取地址**

[项目页](https://github.com/hendrycks/math)

**特点**

HF 常用 MATH `test` split 为 5,000 道题，来自 7 个竞赛数学领域并按难度 1–5 标注；它是完整 MATH 测试集，MATH-500 是其常用 500 题子集。

**生成来源**

竞赛数学题。

**生成模型**

无统一生成模型。

**Harness / 处理链**

固定题目版本与答案等价判断。

**HF 修订与核验**

HF 有多个 MATH 发布版本，论文所用完整测试集尚未锁定。

**采用关系**

[D²SD](../papers/d2sd.md)、[OnlineSPEC](../../ICML/2026/papers/onlinespec.md)；当前分析写为 MATH，未与 MATH-500 合并。

#### AIME25

2025 年 AIME I/II 共 30 道竞赛数学题，每题答案为 0–999 整数。

30 题 · I/II 各 15 题 · 固定年份与答案抽取

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/TIGER-Lab/AIME25)
[AIME 题目来源](https://artofproblemsolving.com/wiki/index.php/2025_AIME_I)

**特点**

- **规模：**2025 年 AIME I/II 各 15 题，共 **30** 题；每题答案是 0–999 的整数。
- **字段：**通常包含题面、年份/场次和标准整数答案；使用 HF 时应锁定具体 split 与修订。
- **长度：**题面为竞赛数学长文本，token 长度随提示模板和 tokenizer 变化，应按实际 harness 统计。

**生成来源**

竞赛试题。

**生成模型**

无统一生成模型。

**Harness / 处理链**

固定年份、答案抽取和采样次数。

**HF 修订与核验**

[TIGER-Lab/AIME25 · SHA c5581bc](https://huggingface.co/datasets/TIGER-Lab/AIME25/tree/c5581bc)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[D²SD](../papers/d2sd.md)、[DFlash](../papers/dflash.md)、[DeLS-Spec](../papers/dels-spec.md)、[DSpark](../papers/dspark.md)、[HyperDFlash](../papers/hyperdflash.md)、[JetSpec](../papers/jetspec.md)、[DLoop](../papers/dloop.md)、[DRelay](../papers/drelay.md)。

#### MATH-500

MATH 竞赛数学题的 500 题子集，按最终答案评估推理结果。

来源指向 OpenAI PRM800K MATH splits · HF 卡标注 500 题固定子集；仓库 API 没有标准 split 行数，但 500 是卡片明确的数据集规模。

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/HuggingFaceH4/MATH-500)[MATH 官方代码](https://github.com/hendrycks/math)[原始切分说明](https://github.com/openai/prm800k/tree/main?tab=readme-ov-file#math-splits)

**特点**

- **规模：**HF 数据卡确认这是从 MATH benchmark 取出的 500 题子集；该仓库 API 未公开标准 split 计数，因此 500 是固定子集规模，不应误称为 HF 的 test split 统计。
- **内容：**竞赛数学题，涉及代数、计数与概率、几何、数论、预备微积分等主题；原始 MATH 数据还按难度等级组织。
- **数据来源：**HF 数据卡将源文件指向 OpenAI PRM800K 项目的 MATH splits；不同论文引用的 MATH-500 可能因抽样版本或提示设置不同，需核对实验定义。
- **答案：**输入为题面，目标是推导并给出最终答案；评测需区分最终答案正确性与推理过程长度。
- **适用：**常用于数学推理模型比较，也适合检查投机解码是否改变长推理回答的质量和时延。

**生成来源**

- 来源是人工整理的竞赛数学题与标准解答，不是对话轨迹或由单一模型合成的答案集合。
- 500 题子集来自 MATH benchmark；应将 HF 子集修订和论文所称的 MATH-500 对齐后再比较分数。

**生成模型**

- 题库没有统一的生成模型；被测模型、推理模式及采样次数由具体实验指定。
- 如果使用模型裁判或答案校验器，需单独记录其名称、版本和判分规则。

**Harness / 处理链**

- 常见流程是抽取最终答案、规范化表达式并判断数学等价；只做字符串 exact-match 可能把等价写法误判为错误。
- 固定题目修订、提示模板、boxed 答案解析、符号/数值容差、temperature 和最大生成长度。
- 报告投机效果时分开给出准确率、生成 token 数、接受长度与端到端时延。

**HF 修订与核验**

[HuggingFaceH4/MATH-500 · SHA 6e4ed1a](https://huggingface.co/datasets/HuggingFaceH4/MATH-500/tree/6e4ed1a)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[DFlash](../papers/dflash.md)、[DeLS-Spec](../papers/dels-spec.md)、[DSpark](../papers/dspark.md)、[HyperDFlash](../papers/hyperdflash.md)、[JetSpec](../papers/jetspec.md)、[DLoop](../papers/dloop.md)、[AcceptMoE](../papers/acceptmoe.md)、[LibraSpec](../papers/libraspec.md)、[Approximate Speculative Decoding](../papers/approximate-speculative-decoding.md)。

### 代码生成

#### MBPP

基础 Python 编程题的代码通过率评测。

执行测试 · 固定环境和超时

**获取地址**

[数据集页](https://huggingface.co/datasets/google-research-datasets/mbpp)

**特点**

HF full 配置 test 500 题；sanitized 配置 test 257 题。两种配置不能混报，以执行测试的通过率评估。

**生成来源**

编程题与测试。

**生成模型**

无统一生成模型。

**Harness / 处理链**

隔离执行代码，固定环境和超时。

**HF 修订与核验**

[google-research-datasets/mbpp · SHA 4bb6404](https://huggingface.co/datasets/google-research-datasets/mbpp/tree/4bb6404)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[D²SD](../papers/d2sd.md)、[DFlash](../papers/dflash.md)、[DeLS-Spec](../papers/dels-spec.md)、[DSpark](../papers/dspark.md)、[HyperDFlash](../papers/hyperdflash.md)、[JetSpec](../papers/jetspec.md)、[DLoop](../papers/dloop.md)、[AcceptMoE](../papers/acceptmoe.md)、[OnlineSPEC](../../ICML/2026/papers/onlinespec.md)。

#### HumanEval

根据函数说明和签名生成可执行 Python 代码。

164 道函数补全题 · 执行测试 · pass@k

**获取地址**

[OpenAI 官方代码](https://github.com/openai/human-eval)[Hugging Face 数据集页](https://huggingface.co/datasets/openai/openai_humaneval)[论文](https://arxiv.org/abs/2107.03374)

**特点**

- **规模与 split：**HF 仓库只有 test split，共 164 道 Python 函数补全题。
- **字段：**`task_id`、`prompt`、`canonical_solution`、`test` 和 `entry_point`。评测输入主要是函数说明、签名和代码前缀；测试程序与参考实现用于判分，不应作为模型提示泄漏。
- **任务：**补全符合题意且能通过隐藏单元测试的 Python 函数。
- **指标：**pass@1、pass@k；统计值受温度、每题采样数与 pass@k 估计方法影响。
- **安全边界：**必须在隔离环境执行模型代码；字符串相似度不能替代运行测试。

**生成来源**

- OpenAI 研究人员编写函数说明和参考实现，并配套单元测试。
- 这是程序合成评测题，不是对话训练轨迹；HF 当前只发布评测 test split。

**生成模型**

- 数据集没有统一的生成模型；被测模型由实验配置指定。
- Python 运行时和依赖版本会影响测试结果，需固定并记录。

**Harness / 处理链**

- 按每题生成一个或多个候选程序，在沙箱中运行隐藏测试，再计算 pass@k。
- 固定 HF 修订、prompt 后缀处理、Python 版本、超时、内存限制、随机种子、temperature、top-p 和采样数 n。
- 报告投机解码结果时同时给代码通过率、生成 token 数、接受长度和端到端时延。

**HF 修订与核验**

[openai/openai_humaneval · SHA 7dce605](https://huggingface.co/datasets/openai/openai_humaneval/tree/7dce605)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[D²SD](../papers/d2sd.md)、[DFlash](../papers/dflash.md)、[DeLS-Spec](../papers/dels-spec.md)、[DSpark](../papers/dspark.md)、[HyperDFlash](../papers/hyperdflash.md)、[JetSpec](../papers/jetspec.md)、[P-EAGLE](../papers/p-eagle.md)、[DPara](../papers/dpara.md)、[DLoop](../papers/dloop.md)、[DRelay](../papers/drelay.md)、[AcceptMoE](../papers/acceptmoe.md)、[LibraSpec](../papers/libraspec.md)、[Approximate Speculative Decoding](../papers/approximate-speculative-decoding.md)。

#### HumanEval+

用更多测试用例复核 HumanEval 的代码生成结果。

沿用 164 道题 · EvalPlus 增强测试

**获取地址**

[EvalPlus 官方代码](https://github.com/evalplus/evalplus)[Hugging Face 数据集页](https://huggingface.co/datasets/evalplus/humanevalplus)[论文](https://arxiv.org/abs/2305.01210)

**特点**

- **规模与 split：**HF test split 共 164 题，与原 HumanEval 的题目一一对应；该仓库当前数据文件约 10.96 MB，下载文件约 2.90 MB。
- **字段：**`task_id`、`prompt`、`canonical_solution`、`entry_point` 和 `test`。每题仍需生成 Python 函数，但判分采用扩展后的测试集。
- **增强测试：**EvalPlus 通过测试生成与变异扩展每题测试用例，以增加边界输入覆盖，发现仅通过原始少量测试的错误实现；不得将 HumanEval 原版通过率与 HumanEval+ 分数混作同一设置。
- **指标：**pass@1/pass@k；严格度提高可能降低分数，但不能据此认为模型生成能力变差。

**生成来源**

- 复用 HumanEval 的 164 道题和参考程序，并为测试用例做自动扩展与检查。
- 不是新增一套独立题目，也不是训练数据集。

**生成模型**

- 题目没有新的统一生成模型。
- 测试扩展来自 EvalPlus 测试生成流程；复现时锁定 EvalPlus 代码、数据仓库修订和测试集合。

**Harness / 处理链**

- 使用 EvalPlus harness 在沙箱中执行生成代码，并运行增强测试。
- 固定 HumanEval+ 仓库修订、Python 与依赖、资源限制、temperature、top-p、采样数 n 和 pass@k 算法。
- 与 HumanEval 并列报告时明确标注原始测试与增强测试，避免把测例数量差异当作投机解码效应。

**HF 修订与核验**

[evalplus/humanevalplus · SHA d32357c](https://huggingface.co/datasets/evalplus/humanevalplus/tree/d32357c)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用；与 HumanEval 原版分开。

#### LiveCodeBench

按发布日期抽取竞赛编程题，评估生成代码能否通过隐藏测试。

HF 当前代码生成快照 400 题 · 题目带发布日期与难度

**获取地址**

[项目主页](https://livecodebench.github.io/)[官方代码](https://github.com/LiveCodeBench/LiveCodeBench)[Hugging Face 代码生成数据集](https://huggingface.co/datasets/livecodebench/code_generation)[论文](https://arxiv.org/abs/2403.07974)

**特点**

- **范围：**LiveCodeBench 是持续更新的基准，不能把一个固定总量当成永久规模。HF 代码生成数据卡在当前修订说明收录 400 道题；此数字只代表该发布快照，不等于整个项目的所有任务或最新题量。
- **来源：**编程竞赛网站的公开题目，HF 数据卡当前快照列出 LeetCode、AtCoder 和 Codeforces；每题包含题面、输入输出样例和隐藏测试，平均隐藏测试超过 59 个。
- **防污染设计：**题目标注发布日期和难度，可以按时间窗口筛选较新的题目，降低训练语料污染风险；复现必须锁定截止日期或题目范围。
- **评测范围：**LiveCodeBench 项目涵盖代码生成、自我修复、测试输出预测和代码执行等能力；这里链接的是代码生成场景，不能把单一 HF 子集代表整个基准。
- **指标：**按官方 harness 执行候选代码并计算通过率/pass@k，具体汇总随任务类别与版本而异。

**生成来源**

- 来源为公开竞赛编程题及其测试用例；题目由竞赛平台或命题者提供，不是统一模型生成的对话轨迹。
- HF 数据卡的 400 题属于其当前代码生成快照；官方仓库会持续更新，应注明题目时间范围和数据修订。

**生成模型**

- 题目数据没有统一生成模型；生成答案的是被测模型。
- 测试程序、运行环境和时间限制会直接影响代码是否判为通过，需随模型结果一起锁定。

**Harness / 处理链**

- 用官方评测代码装载指定日期窗口的题目，在受限环境运行生成程序并核对隐藏测试。
- 固定 HF/API 或官方仓库修订、任务类别、发布日期范围、编程语言、依赖、超时、温度、每题采样数与答案提取规则。
- 投机解码对比应在相同题目快照、target、采样协议和执行器下进行，并同时记录代码通过率、接受长度与端到端时延。

**HF 修订与核验**

[livecodebench/code_generation · SHA bb83f1c](https://huggingface.co/datasets/livecodebench/code_generation/tree/bb83f1c)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[D²SD](../papers/d2sd.md)、[DFlash](../papers/dflash.md)、[DeLS-Spec](../papers/dels-spec.md)、[DSpark](../papers/dspark.md)、[HyperDFlash](../papers/hyperdflash.md)、[JetSpec](../papers/jetspec.md)、[DLoop](../papers/dloop.md)、[D-Loop](../papers/d-loop.md) 用于评测；[SelfJudge](../../ICML/2026/papers/selfjudge.md) 使用其训练切分。

### 对话与指令

#### MT-Bench

多轮对话中的写作、推理和代码任务。

80 题 · 每题 2 轮 · 共 160 个 user turns

**获取地址**

[评测代码](https://github.com/lm-sys/FastChat/tree/main/fastchat/llm_judge)

**特点**

MT-Bench 包含 80 个多轮问题，每题 2 轮，共 160 个 user turns，覆盖写作、推理、数学、代码和角色扮演；通常由评判模型打分。

**生成来源**

人工设计的对话提示。

**生成模型**

评分模型由配置指定。

**Harness / 处理链**

固定评判模型、模板和评分规则。

**HF 修订与核验**

[HuggingFaceH4/mt_bench_prompts · SHA e3a795c](https://huggingface.co/datasets/HuggingFaceH4/mt_bench_prompts/tree/e3a795c)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[D²SD](../papers/d2sd.md)、[DFlash](../papers/dflash.md)、[DeLS-Spec](../papers/dels-spec.md)、[DSpark](../papers/dspark.md)、[HyperDFlash](../papers/hyperdflash.md)、[JetSpec](../papers/jetspec.md)、[P-EAGLE](../papers/p-eagle.md)、[AngelSpec](../papers/angelspec.md)、[DLoop](../papers/dloop.md)、[D-Loop](../papers/d-loop.md)、[LibraSpec](../papers/libraspec.md)、[Approximate Speculative Decoding](../papers/approximate-speculative-decoding.md)。

#### Alpaca 评测

通用指令跟随任务。

常用 805 条指令 · 评判模型计算 win-rate

**获取地址**

[AlpacaEval 官方代码](https://github.com/tatsu-lab/alpaca_eval)
[Hugging Face 数据集页](https://huggingface.co/datasets/tatsu-lab/alpaca_eval)

**特点**

- **规模：**常用 AlpacaEval 评测集包含 **805** 条用户指令；AlpacaEval 2 使用同一指令集并改进长度控制基线。
- **内容：**通用问答、写作、推理和代码等单轮指令；不是训练集。
- **长度：**指令长度和参考回答长度随版本变化，应按 HF 修订统计。

**生成来源**

人工整理的通用指令与参考回答。

**生成模型**

被测模型生成候选回答；评判模型由 AlpacaEval 配置指定。

**Harness / 处理链**

固定 805 条指令、版本、长度控制器、评判模型、pairwise preference 和 win-rate 计算。

**HF 修订与核验**

具体指令集与评测切分依采用论文，未定位唯一 HF 仓库。

**采用关系**

[D²SD](../papers/d2sd.md)、[DeLS-Spec](../papers/dels-spec.md)、[DSpark](../papers/dspark.md)、[DLoop](../papers/dloop.md)、[D-Loop](../papers/d-loop.md)；各论文的 Alpaca 评测版本需分别核对。

#### Arena-Hard-v2

高难度对话提示评测。

公开版本通常约 500 prompts · v2 修订需锁定

**获取地址**

[项目页](https://github.com/lmarena/arena-hard-auto)

**特点**

公开 Arena-Hard 评测通常为 500 个高难度用户提示；v2 版本需以 HF/官方仓库的实际修订和 prompt 数锁定，不能把不同 Arena-Hard 发布合并。

**生成来源**

对话提示。

**生成模型**

评判模型由配置指定。

**Harness / 处理链**

记录版本和采样协议。

**HF 修订与核验**

HF 有第三方发布版本，尚未与论文评测版本对齐。

**采用关系**

[DSpark](../papers/dspark.md)。

#### Alpaca-Finance

金融领域单轮指令任务。

论文未给 HF canonical 行数 · 与 AlpacaEval 805 条分开

**获取地址**

[OnlineSPEC 使用说明](../../ICML/2026/papers/onlinespec.md)

**特点**

- **范围：**金融领域单轮指令评测，与通用 AlpacaEval 分开。
- **数量：**OnlineSPEC 分析未给出可核验的 HF canonical split 行数；不能从名称推导总量，复现时应锁定论文随附 prompt 文件和版本。
- **内容：**金融问答、分析和决策类提示，具体类别与长度需按采用论文的 prompt 文件统计。

**生成来源**

金融领域指令提示。

**生成模型**

被测模型生成回答；评分模型/规则依 OnlineSPEC 配置。

**Harness / 处理链**

固定 prompt 文件、评判规则、采样参数和答案长度；不要将其与 AlpacaEval 805 条通用指令合并。

**HF 修订与核验**

HF 有相近的金融 Alpaca 数据，但论文所用版本未对齐。

**采用关系**

[OnlineSPEC](../../ICML/2026/papers/onlinespec.md)。

#### IFEval

检查回答是否满足可验证的指令约束。

541 条指令 · 25 类约束 · 可执行检查器

**获取地址**

[数据集页](https://huggingface.co/datasets/google/IFEval)

**特点**

Google IFEval 包含 541 条可验证指令，覆盖 25 类指令约束；每条指令配有一个或多个可执行检查器，按 instruction-level 和 prompt-level accuracy 评分。

**生成来源**

指令提示。

**生成模型**

无统一生成模型。

**Harness / 处理链**

固定规则实现和评分口径。

**HF 修订与核验**

[google/IFEval · SHA 966cd89](https://huggingface.co/datasets/google/IFEval/tree/966cd89)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[Multi-Token Self-Distillation](../../ICML/2026/papers/multi-token-self-distillation.md)；相关单模型生成研究。

### 知识问答

#### GPQA

研究生水平的专家问答。

全量 448 题 · Diamond 子集 198 题

**获取地址**

[项目页](https://github.com/idavidrein/gpqa)

**特点**

HF GPQA 发布包含 448 道研究生级科学选择题，覆盖 biology、physics、chemistry；Diamond 是其中 198 题高难子集，评测时必须明确使用的 subset。

**生成来源**

专家编写并验证。

**生成模型**

无统一生成模型。

**Harness / 处理链**

固定子集与答案抽取。

**HF 修订与核验**

[Idavidrein/gpqa · SHA 83022ce](https://huggingface.co/datasets/Idavidrein/gpqa/tree/83022ce)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[DFlash](../papers/dflash.md) 报告 GPQA 推理结果；当前分析没有确认 Diamond 子集。

#### CEval

中文多学科四选一考试题。

52 个学科 · test 1,342 题 · validation 1,346 题

**获取地址**

[项目页](https://cevalbenchmark.com/)
[Hugging Face 数据集页](https://huggingface.co/datasets/ceval/ceval-exam)

**特点**

- **规模：**覆盖 52 个学科；官方 test 1,342 题、validation 1,346 题，另有 dev 过渡集。
- **题型：**中文四选一考试题，按学科分别提供；HF 配置和 split 必须与官方版本对应。
- **长度：**题干和四个选项的 token 长度取决于序列化模板，应在目标 tokenizer 下统计。

**生成来源**

考试类题目。

**生成模型**

无统一生成模型。

**Harness / 处理链**

固定版本和答案规则。

**HF 修订与核验**

[ceval/ceval-exam · SHA 617524a](https://huggingface.co/datasets/ceval/ceval-exam/tree/617524a)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[TorchSpec](../papers/torchspec.md) 的 Kimi 草稿质量评估。

#### MMLU

跨学科知识与推理的选择题评测。

57 个学科 · 15,858 道评测题 · 四选一

**获取地址**

[官方代码与数据](https://github.com/hendrycks/test)[Hugging Face 数据集页](https://huggingface.co/datasets/cais/mmlu)[论文](https://arxiv.org/abs/2009.03300)

**特点**

- **规模：**57 个学科。HF `all` 配置有 test 14,042、validation 1,531、dev 285 道题；合计 15,858 道四选一评测题。另有约 99.8K 条 `auxiliary_train`，不应混入评测总数。
- **字段：**`question`、`subject`、四项 `choices` 与标注答案；HF 也提供按学科拆分的配置。
- **内容：**数学、计算机、自然科学、人文、社会科学、法律、医学等学科考试题。
- **输入长度：**以短题目和四个选项为主；具体 token 分布取决于题目序列化、提示模板和 tokenizer，应按评测配置统计。
- **适用：**检查投机解码前后知识题准确率是否保持。它测答案能力，不直接衡量解码速度。

**生成来源**

- 由考试题、课程题与人工整理题组成；HF 仓库保留题目所属学科和固定选项答案。
- 不是为投机解码专门生成的轨迹，也没有统一的对话上下文。

**生成模型**

- 题库本身没有统一生成模型；被测模型由实验配置指定。
- 部分历史或课程题可能出现在模型预训练语料中，比较时应把污染风险视为基准集限制。

**Harness / 处理链**

- 按选择题答案计算准确率。必须明确使用 test 还是 dev/validation；训练和提示调参不应使用 test 标签。
- 固定题目配置、选项顺序、提示模板、答案抽取规则和是否采用思维链。
- 若关注投机解码收益，同时记录质量分数、接受长度、目标模型调用次数与端到端时延。

**HF 修订与核验**

[cais/mmlu · SHA c30699e](https://huggingface.co/datasets/cais/mmlu/tree/c30699e)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[Approximate Speculative Decoding](../papers/approximate-speculative-decoding.md)、[OnlineSPEC](../../ICML/2026/papers/onlinespec.md)、[SelfJudge](../../ICML/2026/papers/selfjudge.md)。

#### MMLU-Pro

更难的跨学科选择题，侧重多步推理与抗模式匹配。

14 个学科 · test 12,032 题 · 十选一 · HF 有版本修订记录

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro)[官方代码](https://github.com/TIGER-AI-Lab/MMLU-Pro)[论文](https://arxiv.org/abs/2406.01574)

**特点**

- **规模：**HF test 12,032 题、validation 70 题，覆盖 14 个学科；HF test 每题包含选项列表、标准答案及答案索引。
- **题型差异：**原始 MMLU 每题四选一；MMLU-Pro 扩为十选一，并加入更多需要推理的题目和干扰项，降低随机猜测与提示格式对分数的影响。
- **难度与内容：**覆盖生物、商业、化学、计算机、经济、工程、健康、历史、法律、数学、哲学、物理、心理学及其他学科；论文报告其比 MMLU 更强调推理。
- **输入长度：**题干与十项选择构成主要输入；具体长度应以 HF 当前修订、序列化方式和提示模板统计。
- **适用：**与 MMLU 并列报告，可观察草稿模型改变是否影响较难、多步的选择题推理。

**生成来源**

- 以 MMLU 为基础，经筛选、重构和扩充干扰项形成；作者说明使用人工与模型辅助的整理、检查流程。
- HF 数据卡当前记录 answer、answer_index、category、source 及可选的 `cot_content` 字段；评测题与模型生成的草稿训练轨迹应分开。

**生成模型**

- 题库不是由某一个生成模型统一生成的对话数据。
- 被测模型及是否要求展示推理由实验协议决定；HF 数据卡和论文版本需与结果表中的版本对应。

**Harness / 处理链**

- 以十选一准确率为主。固定官方脚本版本、题目修订、选项顺序、答案解析、提示模板和生成长度。
- HF 于 2026-01-18 修正过部分 STEM 选项的前导空格；报告结果时应记录修订 SHA，避免预处理格式差异。
- 投机解码比较还应同时报告质量、接受长度与端到端时延。

**HF 修订与核验**

[TIGER-Lab/MMLU-Pro · SHA b189ec7](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro/tree/b189ec7)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用。

#### GPQA-Diamond

研究生水平的生物、物理和化学专家问题。

Diamond 子集 198 题 · HF 仓库受访问限制

**获取地址**

[Hugging Face 数据集页（访问受限）](https://huggingface.co/datasets/Idavidrein/gpqa)[官方代码](https://github.com/idavidrein/gpqa)[论文](https://arxiv.org/abs/2311.12022)

**特点**

- **规模：**GPQA 全集 448 道选择题；Diamond 是其中经过更严格筛选的 198 题子集。HF 仓库标记为 gated/auto，API 不公开样本级 split 统计，故 Diamond 数量依据原论文及官方资料，而非 HF API 的计数。
- **领域：**生物学、物理学和化学等研究生阶段科学问题；问题由领域专家编写。
- **难点：**原论文以非专家检索作答的低成功率说明题目难度；Diamond 子集进一步筛选专家间一致性较高、题目质量较好的样本。
- **题型：**四选一，包含题干、选项及标准答案；输入 token 长度会随选项打乱、提示模板和解析格式变化，应在实际 harness 中统计。
- **适用：**检验投机解码下高难科学知识题的最终回答是否保持正确；它不直接测加速。

**生成来源**

- 专家编写并经过专家作答/验证，不是模型生成的推理轨迹。
- HF 仓库受访问门控保护，本次只能核验仓库存在及修订标识，不能直接读取其 gated 文件或确认其中子集映射；不要把全量 GPQA 与 Diamond 混称。

**生成模型**

- 题库没有统一生成模型；被测模型由论文实验指定。
- 多选项随机打乱或选项标签变换可能改变结果，必须报告具体评测协议。

**Harness / 处理链**

- 使用四选一准确率；固定 GPQA 子集、仓库授权版本、选项顺序/打乱种子、提示模板、答案抽取和外部工具使用情况。
- 若论文只写 GPQA 而未写 Diamond，不应自动把其结果映射到 GPQA-Diamond。
- 投机解码评估还应并报答案准确率、接受长度和端到端时延。

**HF 修订与核验**

[Idavidrein/gpqa · SHA 83022ce](https://huggingface.co/datasets/Idavidrein/gpqa/tree/83022ce)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用 Diamond 子集；DFlash 报告的 GPQA 结果见 GPQA 卡片。

### 多模态理解

#### MMStar

图文理解能力评测。

多模态 · TorchSpec 采用

**获取地址**

[数据集页](https://huggingface.co/datasets/Lin-Chen/MMStar)

**特点**

HF val 配置 1,500 条，字段包含 image、question、answer 与 category。

**生成来源**

图文问题。

**生成模型**

无统一生成模型。

**Harness / 处理链**

固定图像处理和答案规则。

**HF 修订与核验**

[Lin-Chen/MMStar · SHA bc98d66](https://huggingface.co/datasets/Lin-Chen/MMStar/tree/bc98d66)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

[TorchSpec](../papers/torchspec.md) 的多模态草稿质量评估。

### 文本摘要

#### CNN 摘要任务

新闻文章摘要。

train 287,113 / val 13,368 / test 11,490 · 文章—摘要对

**获取地址**

具体切分见采用论文。

**特点**

CNN/DailyMail 常用 HF 配置包含 train 287,113、validation 13,368、test 11,490 篇文章—摘要对；使用评测时应锁定版本与 \`3.0.0\` 配置。

**生成来源**

新闻文章。

**生成模型**

无统一生成模型。

**Harness / 处理链**

核对 CNN/DailyMail 切分及指标。

**HF 修订与核验**

HF 有 CNN/DailyMail 数据；论文所用配置与切分尚未确认。

**采用关系**

[Multi-Token Self-Distillation](../../ICML/2026/papers/multi-token-self-distillation.md)；具体数据版本待核对。

### 综合评测

#### SPEED-Bench

投机解码的多领域质量、不同输入长度和吞吐评测。

定性集 880 条 · 当前 HF API 列出 1K–100K 输入长度桶 · AgentX 只使用 qualitative/coding

**获取地址**

[Hugging Face 数据集页](https://huggingface.co/datasets/nvidia/SPEED-Bench)[镜像数据集页](https://hf-mirror.com/datasets/nvidia/SPEED-Bench)[AIPerf 测量框架](https://github.com/ai-dynamo/aiperf)[论文与 Appendix A](https://arxiv.org/abs/2604.09557)

**特点**

- **定性 split：**880 条；11 个语义类别，每类 80 条。
- **吞吐 split：**1K、2K、8K、16K、32K 各 1,536 条；v1.1 新增 100K 桶 384 条（low / mixed / high entropy 各 128 条）；每个长度桶都按三个 entropy 类别组织数据。
- **定性集输入长度：**论文 Appendix A 的宏平均 ISL 为 406 tokens（SpecBench 为 169）；SPEED-Bench 各类别均值/中位数见论文 Table 3。
- **与 SpecBench 的差异：**SPEED-Bench 定性集 880 条 vs 480 条；平均每类 80 条 vs 多数类别 10 条；167 个多轮 prompt、最多 5 轮 vs 80 个多轮 prompt、最多 2 轮；支持子类别、难度、长 ISL 和大 batch 固定长度吞吐评测。
- **v1.1 更新：**新增 100K 吞吐桶；在 16K、32K、100K 的 low-entropy 类别加入 InfiniteBench code-debugging 任务；并修正 RepoBench、HLE、OPUS-100 等采样问题。
- **合计：**按 2026-12-16 HF API 的七个配置相加为 **8,944** 条（880 + 5 × 1,536 + 384）。HF 数据卡“Dataset Quantification”另写 throughput 1,538 条，与配置计数不一致；以配置明细为准。
- 1K–100K 表示当前 HF API 可见的输入长度桶，不等于输出长度范围；实验必须记录实际启用的 split。

**生成来源**

- 论文 Appendix A Table 2 写为 24 个来源；Hugging Face v1.1 数据卡写为 18 个公开来源。两者可能对应论文统计口径与发布版本口径，不能直接视为同一数字。
- 定性集覆盖 Coding、Math、Humanities、STEM、Writing、Summarization、Roleplay、RAG、Multilingual、Reasoning、QA。
- 论文 Appendix A 还列出 Long Code Arena、RepoBench、BAMBOO、Project Gutenberg、AdaLEval、Humanity's Last Exam、MCIF 等构造方式。
- 部分样本只保留占位文本，完整数据由测量框架从源数据获取。

**生成模型**

- 不是单一生成模型生成的数据集。
- 公开卡片和论文均未给出统一的轨迹生成模型。
- 实际 target/drafter checkpoint 由实验配置指定。

**Harness / 处理链**

- **测量框架：**原 NVIDIA Model-Optimizer 的 `specdec_bench` 在 2026-12-09 已标记 deprecated；SPEED-Bench 当前使用 [AIPerf](https://github.com/ai-dynamo/aiperf) 测量。
- AIPerf 接入生产级推理引擎，统一测量接受率和端到端吞吐。
- 固定输入长度、并发/批大小、采样参数、精度、硬件、padding/graph 设置。
- 记录 draft、verify、数据传输和总时延。
- 论文 Appendix H 用吞吐 split 的真实语义输入测量 step latency，再结合不同熵域的 AL 估算域特定 speedup；随机 token 可能造成 MoE expert imbalance，不能替代真实语义输入。

**与 AgentX 的关系**

- **AgentX 只使用 Qualitative split 的 coding 类别**的 golden acceptance length（mean AL），不采用 qualitative 的其他 10 个类别，也不采用 throughput 的 1K / 2K / 8K / 16K / 32K / 100K 长度桶。
- AgentX 的 golden 配置按 model、speculator、draft length 和 thinking mode 索引；它不使用全部 SPEED-Bench 子集，也不把各域 AL 求平均。
- 选择 coding 的原因是 AgentX 的请求量主要来自 agentic coding；用其他 domain 或吞吐长度桶校准会偏离其负载。AgentX 的 full / 256K 是自身的 trace context cap，不是 SPEED-Bench 的长度桶。
- 测接受率/长度应直接使用 SPEED-Bench 的真实语义输入；AgentX 只用 coding 的 AL 固定 engine，再比较同模型、同接受长度假设下的 serving / 硬件吞吐。
- 当前 HF 卡没有名为 quantitative 的独立 config；math / STEM 等数值类位于 qualitative 的其他 category 中，AgentX 同样不采用。
- [AgentX Methodology](https://inferencex.semianalysis.com/infx/agentx/methodology)

**HF 修订与核验**

[nvidia/SPEED-Bench · SHA 9a5e0b3](https://huggingface.co/datasets/nvidia/SPEED-Bench/tree/9a5e0b3efca111030a2c0fbaa05180d33f06d0d4)；2026-12-16 经 hf-mirror API 核对。v1.1（2026-09-17 发布，card lastModified 2026-12-09）含 7 个配置；许可为 NVIDIA Evaluation Dataset License（other）。

**采用关系**

用于评估投机解码质量、接受长度和吞吐；AgentX 只采用 Qualitative split 的 coding 类别作为 golden acceptance length，再比较 serving / 硬件吞吐。与具体草稿模型配方分开记录。

### 智能体负载

#### AgentX

固定接受长度下回放真实 Agent 会话的请求时序、前缀复用和并发分支，比较 serving / 硬件吞吐。

v1.0：393 sessions · 方法页：135,282 requests · 接受长度固定自 SPEED-Bench Qualitative·coding

**获取地址**

[AgentX 页面](https://inferencex.semianalysis.com/infx/agentx)[Methodology](https://inferencex.semianalysis.com/infx/agentx/methodology)[Quickstart](https://inferencex.semianalysis.com/infx/agentx/quickstart)[v1.0 全量数据](https://huggingface.co/datasets/semianalysisai/cc-traces-weka-062126)[v1.0 256K 数据](https://huggingface.co/datasets/semianalysisai/cc-traces-weka-062126-256k)[AgentX harness](https://github.com/SemiAnalysisAI/agentx-harness)

**特点**

- **v1.0：**393 个 session；2026-06-21 构建。full 版本覆盖最长约 1M 上下文，256K 变体保留 68,266 个 request。
- **请求计数：**InferenceX 方法页写 135,282 个 request；HF 数据卡报告 98,827 个 total_model_requests（56,798 main turns + 42,029 subagent inner requests）。两者口径不同，引用时需注明来源。
- **长度：**全量数据中位输入 142,016 token、中位输出 444 token；256K 变体中位输入 88,768 token、中位输出 376 token。
- **Agent 分支：**175 个 session 含 subagent，共 1,697 个 group；group 中位持续时间 2.27 分钟，p95 为 18.5 分钟。
- **入选规则：**至少 20 个 request；Claude Code 2.1.139 或更新；最多 10 个并发 subagent；重建输入超过 990K token 的 request 会被移除。HF 数据卡限定 trace v7，排除图像行、classifier calls 和 dynamic-workflow bug session。

**生成来源**

- 参与者自愿开启 HTTP proxy，记录 request 到达/完成时间、输入/输出 token 数、conversation ID 和 subagent ID。
- 公开数据不含原始 prompt、源代码、工具参数或工具结果。
- 每个 session 的输入被表示为 64-token block 的链式 hash；相同 block ID 表示前缀复用。
- AIPerf 将 hash block 替换为确定性的 coding / tool-use 合成 token，保留长度和前缀结构。
- 这些合成请求不是由 SPEED-Bench 生成；SPEED-Bench 只提供接受长度参考，AgentX 的合成 token 不用于评估回答质量。

**生成模型**

- 原始客户端为 Claude Code；methodology 未公开 provider 侧的具体基础模型。
- AgentX 用确定性合成 token 替代原始内容；合成内容不用于回答质量评估，也不代表 provider 模型输出。

**投机评测口径**

- **AgentX 不测接受率/长度：**合成 token 的 draft acceptance 与自然模型输出不一致，不能用来测真实接受率或接受长度。
- **接受长度来源：**只取 SPEED-Bench **Qualitative split 的 coding 类别**的 golden acceptance length（mean AL），按 model / speculative method / draft length / thinking mode 组合索引；不采用其他 qualitative 类别（包括 math / STEM 等数值类），也不采用 throughput 的 1K–100K 长度桶。
- **为什么只用 coding：**AgentX 的 token 量主要来自 agentic coding；用 roleplay、math、STEM 等其他类别或吞吐长度桶校准会偏离其负载。
- **固定与比较：**serving engine 通过 forced-acceptance 控制固定该次实验使用的接受长度；AgentX 比较的是同模型、同接受长度假设下不同 serving / 硬件的端到端吞吐、TTFT 和交互性。
- **不要混淆长度：**AgentX 的 full / 256K 是它自己的 trace context cap；SPEED-Bench 的 1K–100K 是 throughput split，不是 AgentX 的上下文变体。
- **结论：**测接受率/接受长度用 SPEED-Bench 的真实语义输入；测固定接受长度后的 Agent 负载吞吐用 AgentX。

**Harness / 处理链**

- AgentX 将 trace 转成 AIPerf 可消费的 WEKA replay DAG：主 Agent 是线性链，subagent 是分支链，在依赖点 join。
- 闭环回放：依赖完成后客户端提交下一条可执行 request；并发数是活跃 client 数，不等同于固定 HTTP batch。一个 client 可 fan out 多个 subagent，服务端 in-flight request 可高于 client 并发。
- 更快的配置在同一小时内会推进更多 session 请求，低并发下具体请求 mix 可能略有不同；结果应同时报告吞吐、TTFT 和交互性。
- 固定 seed 在 session 时长 25%–75% 区间选起点；使用 `max_tokens=1` primer 和每条 replay lane 额外 10 个 warmup request，之后只统计 1 小时窗口。
- DRAM offload 规则：无标准化 DRAM 配置的服务器上限 3TB；GB200 / GB300 NVL72 与 TPUv7 使用实际安装容量，每个配置只能访问与 GPU 配额成比例的主机内存。
- Quickstart 使用 `agentx-harness==1.0.14` 与 `agentx profile`；数据集加载名为 `semianalysis_cc_traces_weka_062126`。

**HF 修订与核验**

[full · SHA 23f152f6](https://huggingface.co/datasets/semianalysisai/cc-traces-weka-062126/tree/23f152f6f0f9399a85901b89a6458def0ef16729)；[256k · SHA 8fecd2fc](https://huggingface.co/datasets/semianalysisai/cc-traces-weka-062126-256k/tree/8fecd2fc56694469f758f0afbbb6335ad3043740)；2026-12-16 经 hf-mirror API 核对。Apache-2.0，JSONL（traces.jsonl）。HF 数据卡统计 full 98,827 / 256k 68,266 total_model_requests。

**采用关系**

用于固定模型与固定 SPEED-Bench 接受长度下的 Agent 回放 serving / 硬件吞吐比较；不是接受率/长度测量集，也不是能力分数数据集。

### 长上下文

#### LongBench v2

长文档与多文档中的信息定位、整合和推理。

503 道四选一题 · 六类任务 · 上下文约 8K–2M 词，非 token

**获取地址**

[Hugging Face 数据集页（当前维护仓库）](https://huggingface.co/datasets/zai-org/LongBench-v2)[原发布仓库](https://huggingface.co/datasets/THUDM/LongBench-v2)[LongBench 官方代码](https://github.com/THUDM/LongBench)[论文](https://arxiv.org/abs/2412.15204)

**特点**

- **规模与题型：**503 道四选一问题，HF 数据卡将输入统一为题目、A–D 选项、标准答案和长上下文。
- **长度口径：**HF 数据卡报告上下文约 8K 至 2M **词**，多数低于 128K 词；这不是 token 数，不能直接写成模型 token 长度。实际 token 数随 tokenizer、上下文文本和包装提示而变，应对使用版本重新统计。
- **六类任务：**单文档问答、多文档问答、长上下文学习、长对话历史理解、代码仓库理解、长结构化数据理解。
- **难度与覆盖：**约 100 位不同专业背景的高学历参与者协助构建，并经自动和人工复核；数据卡报告人在 15 分钟限制下的准确率为 53.7%。这说明题目难，但不能替代目标模型的实际质量评测。
- **适用：**检查投机解码面对长上下文 prefill、长 KV cache 和长距离信息整合时的质量与速度；不能把它当作专门的解码吞吐基准。

**生成来源**

- 题目与上下文来自真实长文档、多文档材料、对话记录、代码仓库及结构化数据，由近百位参与者构造并经过自动与人工检查。
- HF 当前维护页面为 `zai-org/LongBench-v2`，旧地址 `THUDM/LongBench-v2` 会重定向/迁移；对照论文时需要核验具体版本和字段，不应只依旧路径推定当前仓库 owner。

**生成模型**

- 数据集不是统一模型生成的回答轨迹；评测模型由实验配置指定。
- 题目有固定 A–D 选项与答案。若提示中重排选项，需同步重映射标准答案并记录随机种子。

**Harness / 处理链**

- 按选择题答案计算准确率；仓库提供数据下载，完整自动评测需使用 LongBench 官方代码。
- 固定仓库修订、上下文裁剪/拼接方式、tokenizer、模型上下文窗口、选项排列、提示模板和答案抽取规则。
- 长上下文比较应报告实际 prompt token 数分布、prefill 与 decode 时延、KV cache 占用、接受长度及答案准确率。

**HF 修订与核验**

[zai-org/LongBench-v2 · SHA 2b48e49](https://huggingface.co/datasets/zai-org/LongBench-v2/tree/2b48e49)；2026-11-10 读取 HF API。该仓库存在不等于论文采用了相同修订或切分。

**采用关系**

当前投机推理论文分析未确认直接采用。
