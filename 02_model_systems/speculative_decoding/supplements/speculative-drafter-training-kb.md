Speculative Decoding · Draft Model Training

# 投机草稿模型训练 全栈知识库

草稿模型在相同前缀下以更低成本逼近 **target 的条件分布**。 训练它，需要打通一条从数据生产、特征运输到训推兑现的闭环。

5份核心文档 3类训练角色 2条特征路线 4个训练硬约束

Start Here

### 核心要点

数据、特征、对齐与评价四件事需要同时成立；任一环节断裂，训练收益都难以落地。

01

#### Regen 先于训练

用 target 重新生成 answer，形成与目标分布一致的 QA。这一步本身就要消耗 target 推理，0day 时尤其昂贵。

02

#### Hidden states 是监督信号

草稿模型需要 target 的中间特征。离线 dump 到 SSD/NVMe，或在线由 producer 提取并传输给 trainer。

03

#### 对齐才能兑现

前向 modeling、采样与温度、chat template、权重转换四层对齐；缺一层，接受率都可能在部署时塌陷。

04

#### 接受长度只是中间量

接受率、接受长度、是否含 bonus、框架字段、端到端 TPOT 与吞吐必须一起报告。

The Mainline

### 一条主线：从 QA 到可部署 ckpt

把一次草稿模型训练看成一条“生产—运输—消费”链，更容易看清每类角色的职责，以及每个环节交付的到底是什么。

Data **Target Regen** target 重新生成 answer Artifact **Regen QA** input_ids / loss_mask Feature **特征供给** hidden states · 离线 / 在线 Train **Drafter 训练** 让 q 逼近 target 的条件分布 Convert **Ckpt Convert** 层名 / 权重名 / layout 对齐 Serve **验证与部署** draft-verify · 端到端收益

实际工程里，特征提取、传输与训练可以重叠；但契约上的先后顺序不变：**没有 response，就没有可提取的 feature。**

> 训练要跑通一条从数据生产、特征运输到训练消费的流水线，loss 只是其中一环。 本页主线

Five Takeaways

### 五个判断

1.  **草稿模型的目标**：在相同前缀下用更低成本逼近 target 的条件分布。
2.  **特征比 token 更接近训练心脏**：草稿模型学习的是 target 的中间表示与输出分布，文本本身只是载体。
3.  **训练好 ≠ 部署好**：接受率能否兑现，取决于验证协议与训推一致性。
4.  **训练 validation 会虚高**：静态、off-policy 的验证轨迹不等于 on-policy 的逐步 draft-verify。
5.  **系统工程决定上限**：regen、0day、特征存储与数据量，都会成为算法之外的硬约束。

Reading Map

### 页面结构

四部分沿同一主线展开：沙盘定位、训练链路、评价口径与风险清单。

[01](speculative-drafter-training-kb.md#part1)

#### 投机沙盘

业务诉求 → 算法层 → 工程层 → 软件栈。先建立全局坐标，再决定本文聚焦哪一支。

进入 Part 01 → [02](speculative-drafter-training-kb.md#part2)

#### 训练体系

regen、特征、三角色、两条供给路线。重点理解 producer 只做 prefill，以及为什么需要 convert。

进入 Part 02 → [03](speculative-drafter-training-kb.md#part3)

#### 评价体系

接受率、接受长度、bonus、框架字段、评测集与吞吐。把“看起来更好”换算成可比较的量。

进入 Part 03 → [04](speculative-drafter-training-kb.md#part4)

#### 核心注意事项

训推一致性、validation 虚高、regen 选择、数据量。算法之外，四个最容易“翻车”的地方。

进入 Part 04 → i 阅读范围

本页聚焦 **token-level 草稿模型** 的训练闭环；step-level（含 action-level）只作为全局沙盘中的分支列出，本页不展开其训练细节与接受条件设计。

D 数据集子页

训练与评测数据集作为独立子页：按类型、类别和数据集逐层展开，包含 HF 修订、处理链与采用关系。[打开数据集目录](speculative-dataset-catalog.html)

N DeepSpec-NPU 子页

在线特征提取、DeepSeek-V4.1 DSpark 结构差异、EP 专家并行与训推对齐作为独立子页：保留实现细节与 7 张工程示意图，不挤占主页面主线。[打开工程适配子页](speculative-deepspec-npu.html)

01

Part 01 · The Map

## 投机沙盘

先回答两个问题：为什么需要投机？草稿模型训练在整个技术栈里处于什么位置？ 这一部分先不展开 loss，先把业务诉求、算法谱系、工程特性和软件栈摆到同一张地图上。

业务诉求 算法层 工程特性 软件栈

1.1

### 顶层诉求：低并发下的算力缺口

投机用更便宜的草稿计算，换取 target 的一次并行验证。 它瞄准的是低并发 decode 中 target 算力利用率不足的那部分空间。

LLM Inference

#### LLM 推理部署

核心诉求是**低并发、降低等效 TPOT、提升吞吐**。decode 阶段逐步生成，单步需要读取模型权重与 KV cache，低并发时往往受显存带宽约束；草稿模型一次提出多个 token，让 target 在一次前向中完成验证，从而提高 compute utilization。

Embodied

#### 具身场景

同样强调**低时延、低并发**。这类场景对交互时延更敏感，可用 batch 往往不大；只要 draft 成本可控，用一次 verify 换取多个输出 token 的收益会更直接。

↯ 收益来源

低并发 decode 通常是 memory-bound，算力没有打满。草稿模型 propose 多个候选 token，target 在一次 verify 里并行判断并接受与自身一致的前缀，从而把 target decode 阶段的算力利用率打高，降低整体 token TPOT。

<figure id="fig1-1" class="figure">
← 左右滑动查看完整示意图 →
<figcaption>图 1-1 常规 LLM 推理与投机推理的相对耗时对照。左侧每次 target decode 只提交 1 个 token；右侧草稿一次提出 5 个候选，target 一次 verify 平均接受 3 个。图中 draft 块较短、verify 块较长，但投机路线在两次 verify 后结束；右侧的“节省的时延”区间即示意中的收益（色块宽度为示意，非实测）。 据《投机推理处理流程》Excalidraw 重绘</figcaption>
</figure>

Intuition · 等效 TPOT \\ \mathrm{TPOT}\_{\mathrm{eq}} \approx \frac{T\_{\mathrm{draft}} + T\_{\mathrm{verify}} + T\_{\mathrm{other}}}{E\[C\]} \\ $E$\[C\]\\ 是每轮平均提交的 token 数；如果一轮恰好额外提交一个 target token，则 $E$\[C\] = 1 + E\[A\]\\。这是理解收益的直觉式，真实系统还要扣除调度、pack/tree、KV 与传输开销。

注意：接受长度增加不等于 TPOT 同比下降。草稿模型越复杂、verify 窗口越长，draft / verify / 调度成本都可能同步上升；收益要回到真实系统里测。这一点在 [3.5 吞吐收益](speculative-drafter-training-kb.md#part3-throughput) 会展开。

1.2

### 全景沙盘：四层视角

沙盘可以理解为四层：顶层业务诉求、算法层、工程特性层、软件栈底座。草稿模型训练只是其中一条纵向路径，但它会同时牵动四层。

<figure id="fig1-2" class="figure">
← 左右滑动查看完整示意图 →
<figcaption>图 1-2 投机技术沙盘。上层是业务场景与诉求，中层是算法分支与工程特性，底层是算子、训练框架与推理框架。token-level 中补充了 Loop Transformer；step-level 整体标注为 unexplored，本页不展开。 据《投机技术沙盘》Excalidraw 重绘，并补充框架示例名称</figcaption>
</figure>

| 层级 | 回答的问题 | 本页落点 |
|----|----|----|
| **业务场景与诉求** | 为什么要投机？ | LLM 推理与具身场景；低并发、降等效 TPOT、提吞吐 |
| **算法层** | 投什么、接受机制是什么？ | token-level / step-level；draft-verify 的无损合同 |
| **工程特性** | 工程上需要持续解决什么？ | target regen、特征提取与传输、训推一致性、验证调度动态化 |
| **软件栈底座** | 依赖什么？ | Mooncake（TCP / RDMA）、算子、训练框架、推理框架 |

i 组织方式

这张图采用系统依赖视角，不按论文时间线组织。上层选择决定下层需要什么能力：例如训练侧需要 hidden states，于是衍生出特征提取、传输与 producer / trainer 分工。

1.3

### 算法层：token-level 与 step-level

沙盘把算法分为两支：token-level 投机是当前业界主流，也是本页训练闭环的对象；step-level 面向 agentic 超长序列与多轮场景，整体仍属探索性方向，本文不展开。

Token-level · 主流

#### 逐 token 提出，逐 token 验证

草稿模型围绕 token 级候选做文章。沙盘中列出的代表方向：

- **块并行 / Blockwise Parallel Decoding**：一次提议多个位置，减少串行 draft。
- **lossless SD**：draft-verify 的合同，最终分布仍等于 target。
- **树形验证**：多分支候选共享前缀；沙盘举例 Medusa / Hydra / EAGLE。
- **Block Diffusion**：用块扩散思路解决草稿串行问题。
- **Loop Transformer**：循环 / 复用 Transformer block，增加有效深度，作为草稿模型骨架的一种架构选项。

训练侧重点在于：用 target 的 hidden states 提高 q 与 p 的重合，并在真实序列上连续通过前缀。

Step-level · 未展开（unexplored）

#### 以轨迹、语义或动作为接受单位

面向 agentic 超长序列、多轮轨迹推理等场景。沙盘中列出（本页不展开）：

- **多轮轨迹 reasoning**：在长轨迹上复用草稿 / 验证。
- **Semantic**：以语义等价或任务进展作为接受依据。
- **Router / Controller 调度**：决定何时草拟、何时直接调用 target。
- **action-level 投机**：动作级候选，属于 step-level 的延伸方向。

若接受条件变成“语义相近”或“动作等价”，就不能直接沿用 token-level 的 lossless 结论；正确性合同需要单独定义。

! 合同边界

token-level 投机的底线是 **lossless**：最终提交的 token 边缘分布仍等于 target 的分布。用 reward model、embedding similarity 或 LLM judge 接受“语义相近”的结果，可以有价值，但应归类为有损 / 近似加速，不能借用 lossless 标签。

→ 算法调研子页

20 篇 canonical paper 按“因果、树与特征—并行流水线—验证预算—训练系统”整理，并标注每个方法相对前作的免训 / 轻量训练 / 重训升级方式；每篇保留基础思路，并单独展示同模型同 benchmark 的条件化对照。[打开算法调研](speculative-algorithm-survey.html)

1.4

### 协议补丁：无损 draft-verify 的成立条件

《投机推理全栈视角》特别指出：draft-verify 协议依赖无损的采样策略，包括 greedy 和 rejection sampling，这里需要补充。下面把这份合同补齐。

Greedy

#### Greedy：接受最长一致前缀

draft 以 argmax 方式提出候选，target 同样按 argmax 验证。target 接受与自身 argmax 一致的最长前缀，并在首个不一致位置用 target token 修正。它等价于“q 为 delta 分布”的退化情形，最终输出仍是 target 的 greedy 输出。

Sampling

#### Rejection sampling：拒绝后补残差

draft 从 q 采样候选 x，target 计算 p 并以 a(x) 决定接受；拒绝时从残差分布 r 采样 correction。这样接受分支贡献 min(p,q)，拒绝分支补足 p−q 的正部，最终边缘分布恢复为 p。

Sampling · acceptance & correction \\ a(x) = \min\$l$eft(1, \frac{p(x)}{q(x)}\right), \qquad r(x) = \frac{\[p(x)-q(x)\]\_+}{\sum_y \[p(y)-q(y)\]\_+}. \\ 接受分支贡献 \$m$in(p,q)\\，拒绝分支补足 $p$-q\\ 的正部。temperature、top-k / top-p 与 logit transform 必须在 draft、verify、correction 中一致处理；不能先截断分布再套原公式。 接受分支

以概率 a(x) 接受候选 x，直接提交；此时该位置的概率质量来自 min(p, q)。

拒绝分支

以概率 1 − a(x) 拒绝，从 residual distribution r 采样 correction token；补足 p 比 q 多出来的那部分概率质量。

Greedy 退化

q 与 p 都取 argmax，检查最长一致前缀；首个不一致位置用 target token 修正。不需要显式采样，但仍是同一个合同的特例。

! 什么不属于 lossless

用 reward model、embedding similarity 或 LLM judge 接受“语义相近”的 reasoning step；让小模型生成 CoT、只在低置信时调用大模型；为追求 final-answer accuracy / latency 而改变 target 的 token path 或采样分布。这些方法可能有效，但正确性合同已经不同。

→ 对训练的含义

草稿模型的 $q$\\ 必须在**实际 decoding 配置**下逼近 $p$\\。这也是 Part 04 反复强调采样策略、temperature 与 chat template 对齐的原因：合同约束的是概率分布，“看起来通顺”不能作为接受依据。

1.5

### 工程特性与软件栈：地图往下的依赖

算法层之下，工程特性决定这套流程能否长期稳定运行；再往下，是传输、算子和训推框架。它们看起来离模型很远，实际上决定了训练能不能规模化。

01 · Data

#### Target QA Regen

让草稿学习 target 的 token 分布，需要 target 重新生成 QA。它是训练的前置步骤，也是最容易被低估的离线成本。

[见 2.1 训练三阶段 →](speculative-drafter-training-kb.md#part2-stages)

02 · Feature

#### 特征提取与传输管线

producer 从 target 提取 hidden states；离线落盘或在线传输；trainer 作为 consumer 消费特征。核心难点在暂存、调度与传输；“找到提取点位”相对简单。

[见 2.2 在线方案角色 →](speculative-drafter-training-kb.md#part2-roles)

03 · Parity

#### 训推一致性

训练与推理的 modeling、采样、template、权重转换必须对齐。否则训练曲线再漂亮，部署时接受率也可能极低。

[见 4.1 训推一致性 →](speculative-drafter-training-kb.md#part4-parity)

04 · Schedule

#### 验证与调度动态化

固定窗口、ZoS / 动态 verify 等策略会改变每轮验证的实际节点数与调度开销。调度优化必须和接受率、草稿成本一起看。

[见 3.5 吞吐收益 →](speculative-drafter-training-kb.md#part3-throughput)

#### Mooncake 特征传输

复用 PD 分离的 KV transfer 思路，把 hidden states 作为数据面传输；consumer 可按 handle 通过 TCP 或 RDMA 单边读取。

#### 算子 / Kernel

block diffusion attention、tree attention 等会随草稿结构变化。同一数学逻辑用不同融合算子，也可能带来细微的接受率差异。

#### 训练与推理框架

训练侧要产出可推理的 ckpt，推理侧要能加载、验证与调度；两者对同一模型结构的表达差异，需要 convert 工具弥合。

> 从软件栈往上看，草稿模型训练依赖一组可复用的传输、算子与框架能力，远远超出一个孤立训练脚本的范围。 Part 01 小结

下一部分：把地图变成可运行的系统 [Part 02 · 训练体系 →](speculative-drafter-training-kb.md#part2)

02

Part 02 · Build

## 训练体系

把训练拆成三个阶段、两条特征供给路线（在线 / 离线），以及围绕它们的角色分工： target 重新生成 QA，producer 从 target 中提取特征，trainer 消费特征训练 drafter，最后把 ckpt 转换成推理引擎可加载的格式。

Target Regen Producer / Trainer / Serving 离线 vs 在线 Ckpt Convert

2.1

### 训练三阶段：regen → 特征 → 训练 → convert

从工程交付物看，草稿模型训练可以拆成三步。每一步都有自己的输入、输出和成本；把它们分开看，才能判断问题出在数据、特征还是权重转换。

Stage 01

#### Target Regen

输入训练集的 question，由 target 重新生成 answer，组合成新的 QA 数据集。原因是草稿模型要学习 target 的 token 分布，而原始语料的分布可能来自人类或其它模型。

交付物 · regen dataset

Stage 02

#### 特征提取 + 训练

草稿模型需要 target 的 hidden states：attention 的输出、FFN / MoE 的输出，或 block 的输出。方案分为离线与在线两类，trainer 消费特征并训练 drafter。

交付物 · drafter ckpt

Stage 03

#### Ckpt Convert

训练框架与推理框架对同一结构的层名、权重名和排布存在差异。数学上等价，不代表表达上可以直接互认；推理前必须完成转换与 layout 对齐。

交付物 · inference-ready ckpt

#### 为什么第一步必须是 target regen？

草稿模型的目标是在 draft-verify 合同下逼近 target 的条件分布。 普通语料库可能来自人类原始文本，其 token 分布与 target 并不一致。 因此需要用 target 重新生成 answer，形成 regen dataset。这一步的交付物是数据，但它显然依赖 target 本身的开销。

待补充 · Open Question

基于 regen 与 origin 的训练精度差异，目前还没有被完整量化。0day 适配时，冷启动阶段仅 regen 就要花很长时间，而且是离线的；这个成本需要在方案设计时单独评估。

#### 特征从哪里来？

现在的代表性草稿模型（例如 EAGLE、DFlash、DSpark）都需要 target 模型的 hidden states。 它可能取自 attention 的输出、FFN / MoE 的输出，或某个 block 的输出。层选择与组合方式直接影响草稿模型能看到多少 target 信息。

#### 为什么需要 ckpt convert？

训练框架和推理框架在表达 draft 时存在差异：层名称、权重名称、个别权重的排布方式都可能不同。 同一个模型结构在两个 modeling 中数学计算上一致，但表达上略有区别；推理使用 draft 前必须对齐和转换。 因此需要一个 convert 工具，把训练产出的权重映射到推理引擎所需的格式与 layout。权重排布的坑（例如 SwiGLU 一半 swish、一半 glu 的顺序）会在 [4.1 训推一致性](speculative-drafter-training-kb.md#part4-parity) 展开。

→ 阶段可以重叠

线上训练时，特征提取、传输与训练可以重叠；regen 也可以独立于训练提前完成。但从数据依赖看，顺序不能倒置：**先有 response，才能提取该 response 对应的 target 特征。**

2.2

### 在线特征方案的三类角色：Trainer、Producer 与 Serving Framework

这里的三类角色对应在线特征方案：Producer 与 Mooncake 在训练期保持可用，Trainer 按 handle 取数。 离线方案（2.3）沿用同一组角色，但特征改为落盘与读取，Producer 不必随训练常驻。

PRODUCER

#### 特征生产

内部是 LLM serving，用于从 target 中提取 draft 训练所需的特征。只需要做 **prefill**：QA 数据已经存在，不需要再次生成 answer，要的是 answer 的特征。

TRAINER

#### 训练消费

读取 regen QA，按 handle 获取 hidden states，训练 drafter。每个 trainer DP rank 会向 producer 发送 regen QA 请求，并消费生产者返回的特征。

SERVING FRAMEWORK

#### 部署与验证

加载 target 与转换后的 draft，执行 draft-verify、batch 调度与线上验证。它需要不同的运行模式，不能直接当作 producer 使用。

! 四个容易忽略的事实

**1.** Producer 只做 prefill；不需要再次生成 answer。  
**2.** 训练出来的 ckpt 不能直接部署到 producer：一不能热更新草稿模型权重，二 producer 为传输特征而复用了 PD 分离里的 KVCacheTransfer 类，实际承载的是 hidden states，KV cache 不在其中。  
**3.** 在线方案下，训练时实际存在三个不同角色的集群，每个角色都占机时，且难以复用。  
**4.** Producer 和 serving 必须是同一个 target 模型。

<figure id="fig2-1" class="figure">
← 左右滑动查看完整示意图 →
<figcaption>图 2-1 在线特征方案中的三类角色与 Mooncake。Trainer 向 Producer 发起 regen QA 请求；Producer 仅做 prefill、提取 hidden states 并向 Mooncake 注册；Trainer 按 handle 取数。训练完成后，ckpt 经 convert 进入 Serving Framework。 据《投机模型训练角色分工》Excalidraw 重绘并整理</figcaption>
</figure>

#### 在线链路的执行顺序

1.  **请求。**每个 trainer DP rank 会把 regen 的 QA 请求发送给 producer。
2.  **提取。**Producer 对完整 QA 做一次 prefill，提取目标层级的 hidden states。
3.  **注册。**Producer 将特征注册到 Mooncake，并把对应的 handle 返回给 consumer。
4.  **取数。**Trainer 基于 handle，通过 TCP 或单边通信从 Mooncake master 获取数据。

◎ 为什么复用 KVCacheTransfer？

Serving 框架接入特征提取本身并不复杂，只要找准点位即可；难点在于如何把特征传给训练侧：如何暂存在内存里、如何发送给 trainer。 性能上可以把“暂存”和“传输”放在一起看。vLLM 等在 PD 分离场景中已经把 prefill 侧生成的 KV cache 暂存并传给 decode，这条链路可以复用，只是把数据从 KVCache 换成 hidden states。 Mooncake 方案由此诞生：`HiddenStatesTransfer + HiddenStatesBackend`。

N DeepSpec-NPU 落地实现

vLLM-Ascend 的隐藏状态缓存布局、store-only Mooncake 连接器、控制面 / 数据面分离与预取背压，见子页 [02 · 在线特征提取](speculative-deepspec-npu.html#report-online)。

2.3

### 离线特征方案：简单、吃存储、不灵活

离线方案把特征提取放在训练之前，并把 hidden states 落盘到 SSD / NVMe。Producer 的直接输入是 regen QA 数据集，不依赖 Trainer 请求；训练器只读取 dump 后的特征文件，不需要特殊 infra 和在线传输；代价是存储与灵活性。 它与在线方案沿用同一组角色，差异集中在特征存储与读取方式；两图采用同一版式，可直接对照。

<figure id="fig2-2" class="figure">
← 左右滑动查看完整示意图 →
<figcaption>图 2-2 离线特征方案。与图 2-1 采用同一版式：Producer 直接读取 regen QA 数据集，prefill 后将指定层的 hidden states dump 到 SSD / NVMe；Trainer 从文件异步读取特征训练 drafter（虚线箭头）。此方案不依赖 Mooncake，Producer 链路也不经过 Trainer。 据《投机模型训练角色分工》Excalidraw 重绘</figcaption>
</figure>

Advantage

#### 简单与解耦

训练期可以释放 target 的加速卡，结果可复放；没有在线传输与内存暂存的复杂度。Producer 只需要负责 prefill。

Cost

#### 存储与刚性

落盘保存的是 token 的多层特征，token 本身并不单独落盘；如果草稿模型需要吃其他层的特征，就必须重新 dump。因此离线方案通常只适合较小的训练数据集。

Storage · 离线特征量级 \\ \mathrm{Space} \approx L \times B \times S \times H \times \operatorname{sizeof}(\mathrm{Dtype}) \\ $L$\\：所需的特征层数；$B$\\：训练总样本数；$S$\\：序列长度；$H$\\：hidden size；\$m$athrm{Dtype}\\：hidden states 的数据类型。层数、样本数、序列长度的任一项增长，都会直接放大存储需求。

| 维度 | 离线特征提取 | 在线特征提取 |
|----|----|----|
| **特征存放** | SSD / NVMe 上的离线文件 | Producer 暂存 → Mooncake 注册；Trainer 按 handle 取数 |
| **训练依赖** | 只依赖特征文件，训练阶段可以释放 target | 需要 Producer 与 Mooncake 随训练可用 |
| **Infra 复杂度** | 低：无特殊传输链路 | 高：producer、consumer、注册、取数、背压与调度 |
| **存储成本** | 高：全量 hidden states 落盘 | 避免全量物化，但引入网络与内存占用 |
| **灵活性** | 低：换层 / 换 schema 需要重新 dump | 高：提取层与消费节奏可调整 |
| **适用规模** | 较小训练数据集 | 大数据集、长序列与持续迭代 |

\+ 一个中间形态 · Hybrid

工程上也存在“第一个 epoch 在线生成、后续复用缓存”的 Hybrid 变体：兼顾首次生成与后续复用，但需要明确 cache 失效规则，且首轮仍占用 target 资源。

N DeepSpec-NPU 量化算例

按 DSv4.1-Flash 四层特征、每有效 token 40 KiB 估算，全量缓存约 54.2 TiB；在线与离线的机时、带宽和内存对比见子页 [01 · 离线缓存的量级](speculative-deepspec-npu.html#report-cost)。

2.4

### 数据契约：Response 与 Feature 是两种数据产品

训练数据在进入模型前有两个形态：response 与 feature。它们经常被混为一谈，但生命周期、依赖和校验方式完全不同。

| 数据产品 | 内容 | 何时产生 | 必须对齐的依赖 |
|----|----|----|----|
| **Response** | assistant token 序列，通常表现为 `input_ids` + `loss_mask` 或可直接渲染的对话 | 在 regen 阶段由 target 采样，或由上游数据管线给出 | target checkpoint、tokenizer、chat template、decoding config |
| **Hidden states** | target 对完整序列的中间表示（attention / FFN / MoE / block 输出等） | 在特征阶段，对完整 QA 做一次 prefill | target checkpoint、tokenizer、template、提取层 schema、dtype |

prompt / conversation → target regen → response + loss_mask → feature prefill → drafter training ! 三个关键澄清

**1. Response 生成与特征提取是两个阶段。**标准数据准备入口只负责整理、分词、生成监督 mask；它不会把只有 prompt 的数据自动变成 target 的 on-policy response。  
**2. 在线特征提取 ≠ 在线生成 response。**从 prompt-only 开始，response 仍然要先独立生成；之后对完整序列做 prefill，设置 `max_new_tokens=0`，只做特征捕获。  
**3. Feature 必须版本化。**它必须与 target checkpoint、tokenizer、chat template、提取层配置相互对齐；否则“来自同一个 target”的 hidden states 可能实际对应另一条上下文。

#### Feature schema 至少记录什么

target hash tokenizer / template hash 提取层号 dtype shape 序列长度 / 截断位置 padding feature 年龄 / lease i 数据量的位置

数据量、域覆盖与 regen 选择属于 Part 04 的“硬约束”。离线方案的数据体量会同时放大存储与预处理成本；在线方案虽然不物化全量文件，但会把这部分压力转移到 target prefill、内存暂存与网络传输。

下一部分：把接受率换算成可比较的数 [Part 03 · 评价体系 →](speculative-drafter-training-kb.md#part3)

03

Part 03 · Measure

## 评价体系

接受率需要与验证口径一起定义。一次验证事件里，提出了多少草稿、连续接受了多少、是否包含 target 额外提交的 token， 以及 serving 框架的字段定义，都会改变你看到的数。先统一口径，再谈比较。

接受率 / 接受长度 Bonus 口径 条件接受率 Serving 字段 端到端收益

3.1

### 从验证事件换算指标

先把“一轮里发生了什么”数清楚。一次验证提出 5 个候选 token：前 3 个通过、第 4 个被拒绝；若 target 在拒绝位置再提交一个校正 token，这轮共提交 4 个 token。

位置 1✓接受 位置 2✓接受 位置 3✓接受 位置 4✗拒绝 位置 5—未到达 target+1校正 / bonus 草稿被接受 草稿被拒绝 首个拒绝后不再验证 target 额外提交

在这个例子里，草稿接受率是 **3/5 = 60%**，草稿接受长度是 **3**，含 target 校正 / bonus 的提交长度是 **4**。 报告“接受长度”时，应注明统计的是**被接受的草稿数**，还是**包含目标模型额外提交量的总数**。

| 指标 | 计算 | 含义 / 单位 |
|----|----|----|
| **草稿接受率** | $A$ / P\\ | 被接受的草稿占全部提议的比例 |
| **平均草稿接受长度** | $A$ / V\\ | 草稿 token / 验证轮 |
| **平均提交长度** | \\1 + A / V\\（每轮恰好额外提交 1 个 target token 时） | 输出 token / 验证轮；包含 bonus |

同一批请求内，记验证轮数为 $V$\\，提出的草稿 token 总数为 $P$\\，被接受的草稿 token 总数为 $A$\\。 将各请求的计数相加后再求比值。当每轮固定提出 $k$\\ 个候选时，$P$ = kV\\，所以含额外 token 的平均提交长度精确等于 \\1 + k(A/P)\\；窗口可变时，用实际的 $P$/V\\ 代替 $k$\\。若停止条件截断了输出，则按实际提交数统计额外 token。

Position · conditional acceptance \\ a_j = \Pr(\text{accept token } j \mid \text{accept tokens } 1,\dots,j-1), \qquad E\[L\] = \sum\_{k=1}^{\gamma} \Pr(L \ge k) = \sum\_{k=1}^{\gamma}\prod\_{j=1}^{k} a_j. \\ 即使每个位置的条件接受概率都等于 \$a$lpha\\，期望长度按 \$s$um\_{k=1}^{\gamma}\alpha^k\\ 计算；\$g$amma\alpha\\ 会高估它。$A$/P\\ 以整窗全部提议为分母；$a$_j\\ 的分母只含走到位置 $j$\\ 的验证轮。 ! 最常见的口径错误

把“草稿接受长度”与“包含 bonus 的提交长度”混在一起报；或者用 $A$/P\\ 直接当“每轮接受多少个”。前者会让纵轴凭空多 1，后者忽略了“首个拒绝后停止”的截断效应。

#### 不要只看均值

均值会掩盖首拒绝位置的分布。比较两个草稿模型时，建议同时报告：平均长度、中位数、低分位、各位置的条件接受率与首拒绝位置。 更直观的主图是 survival curve $P$(L \ge k)\\ 随位置 $k$\\ 的衰减，以及首拒绝位置的直方图。

3.2

### 不同草稿结构怎样计数

“一轮”的预算取决于草稿结构。线性链、树、递归多 token 预测和迭代式块扩散，不能套用同一个分子分母。


| 草稿结构 | 一轮提议的预算 | 验证后计入的长度 |
| --- | --- | --- |
| 线性链或并行块 DFlash、DSpark | 记录实际提出的位置数，并注明配置的 block size 是否含锚点 | 从起点连续通过的草稿 token 数 |
| 树式候选 SpecInfer、Sequoia、SpecPilot | 分列最大路径深度 $D$ 和送验节点预算 $N$；使用候选格时另报其深度 | 目标模型最终提交的路径上被接受的草稿数 $L$，期望为 $\sum_{d=1}^{D} \Pr(L \ge d)$ |
| 递归多 token 预测 / 多轮草拟 Nemotron MTP、D-Loop 等 | 分列递归预测步数、每轮窗口和草拟轮数 | 沿用论文对 AL 或 tokens per step 的原始定义，注明“一步”的边界和额外 token |
| 迭代式块扩散 | 分列候选位置数与去噪迭代次数 | 目标模型验证后连续通过的位置数 |


i 比较原则

两个模型只有在“提议预算”和“长度口径”都对齐时才可比较。树模型即使平均长度更高，也可能因为节点预算更大、verify 成本更高而整体更慢。

3.3

### Serving 框架的字段口径

训练里定义的 $A$/P\\、$A$/V\\，不等于在 serving 框架里能直接读到的字段。不同工具对分子、分母和 bonus 的处理并不相同。

| 工具 | 接受率 | 长度与边界 |
|----|----|----|
| **vLLM** | `draft_acceptance_rate = accepted drafts / proposed drafts`；分子只数草稿 | `mean_acceptance_length = 1 + num_accepted_draft_tokens / num_spec_steps`，包含 bonus；另有 verified draft 计数，可分别追踪提出、送验和接受 |
| **SGLang** | `spec_accept_rate = spec_num_correct_drafts / spec_num_proposed_drafts`；该版本按 `verify_ct × (num_draft_tokens − 1)` 计算提议数 | `spec_accept_length = completion_tokens / spec_verify_ct`，包含 bonus；若 completion 含这些验证轮以外的输出，读数会与 vLLM 有差异。按 cap 或 block 统计的长度也应单列 |
| **EvalScope Perf** | 通用压测报告提供完成 token 数、输出吞吐、首 token 延迟、每输出 token 耗时及 token 间隔 | 计算接受长度还需从服务端响应元数据或 Prometheus 获取同批请求的验证轮数、提议数和接受数 |

✓ 复现记录

复现实验时应记录部署版本，以及**是否将目标模型额外提交的 token（bonus）计入**。表内口径沿用原文档于 2026-11-19 核对的源码版本；不同版本可能变化，不能假设字段含义长期稳定。

! 跨框架比较

vLLM 与 SGLang 的长度字段都按验证轮数归一，但 completion 的定义、cap / block 的统计方式可能不同。判断部署收益，还要在相同负载下比较端到端吞吐与延迟。

3.4

### 评测集与验证层级

评测集要覆盖真实业务分布；验证要分层，否则会把算法层的 acceptance 误当成系统层的 throughput。训练进程里的“验证集接受长度”尤其不能直接当作部署结论。

Dataset 01

#### 业务内评测

来自真实业务 prompt，按 chat / code / math / RAG / tool-call / long-context 等桶组织；覆盖 thinking / non-thinking、不同 response 位置。用来检查训练分布与线上分布的差距。

Dataset 02

#### 公共评测与 Shift 集

可用的公共评测包括 SpeedBench、AgentX 等；Spec-Bench 可作为跨任务对照。另设 shift set：未参与训练的业务 prompt、长上下文、代码、数学、工具调用、RAG、JSON 与 thinking 场景。

↗ 数据集目录

训练集与评测集的完整清单、HF 修订、处理链与采用关系见 [训练与评测数据集](speculative-dataset-catalog.html)。

#### 三层验证集构造

#### ① Target-trajectory set

从真实 prompt 分布出发，用冻结 target 按线上配置生成 response，并从生成轨迹抽取 prefix。

#### ② Draft-rollout set

从上述 prefix 出发，让每个候选 draft 自己生成 \$g$amma\\ 个 token，再由 target 离线验证。

#### ③ Shift set

用尚未参与训练的真实业务 prompt 与长上下文、代码、数学、工具调用等场景构成，检验分布偏移。

Target prefix 与 draft-induced prefix 要分开标记，不能混称为 on-policy；训练、calibration 和 shift 三套数据必须分开。

<figure id="fig3-1" class="figure">
← 左右滑动查看完整示意图 →
<figcaption>图 3-1 从纯离线筛选到真实 serving 实测的三层验证。Phase A 负责低成本淘汰明显不合格的 checkpoint；Phase B 用固定配置与置信区间做更稳的比较；Phase C 只让 Pareto 候选进入真实框架测试。 据《投机草稿模型接受率验证与监测》整理绘制</figcaption>
</figure>

#### 评测报告建议保留的字段

| 字段 | 释义 | 用途 |
|----|----|----|
| **$A$R_1, \dots, AR\_{\gamma}\\** | 第 $j$\\ 个位置的条件接受率：在已经通过前 $j$-1\\ 个位置的验证轮中，第 $j$\\ 个候选被接受的比例。 | 定位薄弱位置，判断长度损失出在哪一位。 |
| **$P$(L \ge k)\\** | 一轮中至少连续接受 $k$\\ 个草稿 token 的概率，也称 survival probability。 | 用生存曲线观察长度衰减，补足均值看不到的信息。 |
| **EAL / accepted drafts** | Expected Accepted Length；每轮平均被接受的草稿 token 数。 | 衡量草稿实际贡献的长度。 |
| **提交长度** | 每轮实际提交的输出 token 数，需注明是否包含 target 额外提交的校正 / bonus token。 | 对齐不同框架与不同报告的计数口径。 |
| **first rejection histogram** | 首个被拒绝位置的分布：位置 \\1,\dots,\gamma\\ 或整窗通过各自的比例。 | 判断拒绝集中在开头还是尾部。 |
| **mean / median / p90** | 每轮接受长度的均值、中位数与 90 分位。 | 在均值之外检查尾部与分布偏态。 |
| **TV overlap（sampling）** | Total Variation overlap，常用 \\1-\mathrm{TV}(p,q)=\sum_v \min(p(v),q(v))\\ 表示。它对应 rejection sampling 下的单位置接受上界，greedy 下不适用。 | 衡量 target 与 draft 分布在采样协议下的重合度。 |
| **confidence calibration** | 草稿置信度与实际接受率的一致性；可用分桶接受率、ECE（Expected Calibration Error）、Brier score 等指标刻画。 | 作为动态 verify / 提前停止策略的输入。 |

! 不要把训练曲线当结论

Teacher-forcing 的 token agreement 不能代表连续 accepted prefix；只看训练 batch 的 acceptance，也不能自动外推到真实业务任务。阶段 A / B 的价值是筛模型，最终仍需要阶段 C 的真实 serving 实测。

3.5

### 吞吐收益：从接受长度到端到端

接受长度只是中间指标。真正要比较的是相同负载下的端到端收益：每输出 token 消耗多少次 target 调用、每轮花多少时间、以及这些成本能否被平均提交长度摊薄。

Cost model · 简化 \\ \begin{aligned} T\_{\mathrm{round}} &= T\_{\mathrm{draft}}(\gamma, B) + T\_{\mathrm{pack/tree}}(\gamma, B) + T\_{\mathrm{verify}}(N_v, B) + T\_{\mathrm{accept}} + T\_{\mathrm{KV}} + T\_{\mathrm{sched}}, \\ \mathrm{Speedup} &\approx \frac{E\[C\] \times T\_{\mathrm{AR\text{-}target}}}{T\_{\mathrm{round}}}. \end{aligned} \\ $E$\[C\]\\ 为平均提交长度；$B$\\ 为 batch / load；$N$_v\\ 为目标实际验证节点数。这是理想化的成本模型，用来提醒：draft、pack、verify、accept、KV 与调度中任何一项膨胀，都可能吃掉接受长度带来的收益。

#### 算法层

$A$R_k\\、survival curve、EAL、TV overlap。回答“草稿模型本身是否更接近 target”。

#### 系统层

target calls / output token、TPOT、吞吐、P99、draft / verify latency。回答“省下来的调用是否真的变成收益”。

#### Serving 层

vLLM / SGLang 字段、cap / block 统计、batch 与负载。回答“框架里读到的数是否与算法层一致”。

! 窗口长度的收益递减

当各位置条件接受概率近似为 \$a$lpha\\ 时，期望提交长度按 \$a$lpha^k\\ 衰减并趋于饱和；窗口越长，draft 与 verify 的成本也可能越高。更长窗口是否更优，要在真实负载下测；按接受长度排出的曲线不能替代实测。

因此，报告吞吐收益时至少同时给出：相同负载下的 tokens/s、TPOT / TTFT、P99、每输出 token 的 target 调用次数，以及 draft、verify、pack / tree、KV 与调度的耗时分解。接受长度高、端到端却没变快，在工程上并不罕见。

下一部分：训练体系里最容易翻车的地方 [Part 04 · 核心注意事项 →](speculative-drafter-training-kb.md#part4)

04

Part 04 · Guard

## 训练体系中的注意事项

根据实践经验，从头搭建训练框架时最需要注意的四件事： **训推一致性、训练 validation 虚高、regen 与否、数据量是否足够**。 它们分别对应“算得对不对”“量得准不准”“数据从哪来”“数据够不够”四个底层问题。

训推一致性 Validation 虚高 Regen 与否 数据量

4.1

### 训推一致性：先保证算的是同一个模型

首当其冲是训推一致性。它关系到训练出来的模型能否在推理时把接受率 / 接受长度真实兑现到框架中。 有可能训练曲线很好看、各位置接受概率都比较高，但一放到实际部署框架，接受率就极低。训推一致性大概率是这种情况的元凶。

01 · Modeling

#### 前向 modeling：数学逻辑 + kernel 精度

训练和推理的前向 modeling 必须对齐：相同输入下，各自的最终输出精度要一致。它又可以细分为**数学逻辑一致**与**具体 kernel 精度一致**。数学上保证一致非常重要，也经常被忽略；不同 kernel（例如同一计算是否使用融合算子）会细微影响接受率，实践中观察到个别融合算子开关带来约 0.2 的接受长度差别。

02 · Sampling

#### 采样策略与 temperature

regen、训练特征提取、verify、draft 等所有涉及采样策略和温度的地方，理论上最好对齐。特征提取本身不存在采样（draft 用的是 hidden states），但计算 loss 时 L1、tau loss 等涉及 softmax 的地方其实隐含温度，常被忽略，且影响程度尚未明确。注意：regen 阶段使用的温度对最终效果的影响是另一回事，需要单独消融和讨论。

03 · Template

#### Chat template 对齐

包括模型本身的 chat template、部署框架的 template 和 harness 的 template。Template 会作为前缀影响 hidden states；template 对不齐，即使模型权重相同，训推输入也不同，最终会导致接受率异常。

04 · Weights

#### 权重转换对齐

同一个数学计算逻辑，训推各自的 modeling 表达方式不同：层命名、权重命名、个别权重排布都存在差异。训练完成后必须调整权重名称与排布，推理才能用上正确的权重。典型例子：SwiGLU 激活下，`up_proj` 输出维度翻倍，需要明确输出维度的前 50% 对应 swish、后 50% 对应 glu，还是反过来。

! 精度标准：方向与 scale 必须同时检查

暂时没有看到业界明确“什么标准最好”或“什么标准能保证完全转化接受率”。经验上有两个指标：  
**余弦相似度**：衡量两个 tensor 在高维空间的方向一致性，暂定需达到 0.999。注意 \$c$os(A,B) = \cos(A,2B) = \cos(xA,yB)\\（$x$\\、$y$\\ 为任意正常数），因此它只能保证抛开 scale 后两个 tensor 方向接近。  
**绝对 / 相对误差**：衡量数量级差异，暂定以双千分之 x 计算——相对误差超过 x‰ 的元素数量不超过 x‰；bf16 暂定 x = 5，其他暂定 x = 1。方向和 scale 两者必须同时符合，才算一致。

| 检查项 | 衡量什么 | 暂定门槛 | 容易忽略的地方 |
|----|----|----|----|
| **余弦相似度** | 方向一致性 | \$g$e 0.999\\ | 对 scale 不敏感；两个 tensor 相差一个倍数时仍可能通过 |
| **绝对 / 相对误差** | 元素数量级差异 | 相对误差超过 $x$\\‰ 的元素数量不超过 $x$\\‰；bf16 取 $x$=5\\，其他取 $x$=1\\ | 必须与方向检查同时通过；平均误差会掩盖长尾 |
| **前向逐层对齐** | 中途是否已经偏离 | 记录 cosine、最大相对误差、首个显著偏差位置 | 不要只看最终 loss / logits；中途层可能已经不同 |
| **权重 round-trip** | convert 是否正确 | 同一输入、convert 前后输出一致 | 层名 / 权重名 / 排布；SwiGLU 等一半一半的拼接顺序 |

✓ 诊断顺序

先用同一输入比较 target 与 draft 的 hidden states / logits，再检查 tokenizer 与 chat template 的首个差异位置，再核对采样 / 温度配置，最后查权重转换、kernel、batch、TP / EP 与通信归约。把问题归因给“模型不行”之前，先确认训练与推理计算的是同一个模型、同一套输入。

N DeepSpec-NPU 对齐案例

DSv4.1 的真实调用链比对、`forward-parity` 记录方式和权重转换双门禁，见子页 [05 · 训推对齐与权重转换](speculative-deepspec-npu.html#report-parity)。

4.2

### Training validation 虚高

第二个最大的问题是：训练 validation 时接受率和接受长度会虚高。 例如训练时在验证集上达到约 5 的接受长度（设为 \$t$au\_{\mathrm{validate}}\\），实际用 vLLM 验证只有 3.5（\$t$au\_{\mathrm{deploy}}\\）。

Validation

#### Off-policy：静态轨迹

训练时的验证集一般从完整数据集中按比例随机采样出一个 batch。这些验证样本已经是采集后的静态轨迹，是 off-policy 的；模型看到的前缀不一定是它自己会走到的前缀。

Serving

#### On-policy：当场采样

实际推理部署时，vLLM 是逐步 draft-verify 推进的：草稿模型自己生成、target 接受或拒绝、再继续。它是当场采样的轨迹，是 on-policy 的。

GAP 包含多个维度、多个因素： **数据域差异**、**off-policy / on-policy 的区别**、以及耦合进来的**训推不对齐**。 因素 1 和 2 相对好处理，可以把 validation 数据条目喂给实际 vLLM 推理，确认接受长度（记为 \$t$au'\_{\mathrm{deploy}}\\）。

\$t$au'\_{\mathrm{deploy}} \approx \tau\_{\mathrm{validate}}\\

可以说 on-policy / off-policy 没显著影响；\$t$au'\_{\mathrm{deploy}} - \tau\_{\mathrm{deploy}}\\ 之间是数据域 GAP。

\$t$au'\_{\mathrm{deploy}} \ll \tau\_{\mathrm{validate}}\\

可以认为 on-/off-policy 造成了这部分 GAP。

前提

上述两个因素能区分的前提是**训推已经对齐**；否则仍需要优先解决训推对齐问题，不能把 GAP 归因于数据或 on/off-policy。

<figure id="fig4-1" class="figure">
← 左右滑动查看完整示意图 →
<figcaption>图 4-1 训练 validation、同一数据经真实 vLLM、真实部署三个接受长度读数的关系。前提是训推已经对齐；具体归因方式见正文。 据《投机推理全栈视角》整理绘制</figcaption>
</figure>

! 虚高带来的真正麻烦

Validation 的相对关系难以判断哪个方案、哪个模型实际效果最好；训练期间往往需要另设一个集群做部署验证。 而且该验证集群和特征提取无法共用硬件：特征提取的 producer 服务只需要返回 hidden states，验证集群则需要以某种方式间断地加载和拉起不同步数的草稿模型 ckpt；两者运行模式和与训练侧的交互都不同。

→ 缓解方式

在训练期同时保留 sampled-prefix / draft-rollout 验证，并把 target-trajectory、draft-rollout 与 shift 三类数据分开；不要只用 teacher-forcing 的 token agreement 或验证集均值来选 checkpoint。最终仍需少量真实 serving 实测，详见 [3.4 评测集与验证层级](speculative-drafter-training-kb.md#part3-eval)。

4.3

### Regen 与否：一个还没有标准答案的成本—分布问题

regen 在前面已经说过：草稿模型需要对齐 target 特征。如果采用 origin QA，大概率无法以相同训练预算获得同等效果。但它还有几个现实问题。

Question 01

#### 必须是同一版本权重吗？

理论上必须用目标模型对应版本的权重来做 producer 和推理部署，但实际用同一模型的不同版本权重生成数据有多大影响，暂未衡量。

Question 02

#### 0day 的快速适配

如果必须要 target regen 的 QA，0day 模型如何快速实现一个新的草稿模型？0day 模型推理性能不太好，而草稿模型需要 regen + producer 一直在，这两者的前置开销无法忽略，甚至难以承受。

Question 03

#### 能用其他模型的轨迹吗？

是否可以用其他模型 / 权重产生的轨迹来训练？一种直觉是：能力相近的大模型之间，token 分布可能有一定相关性；但 origin QA 与 target regen QA 并不完全等价，需要比较 target 版本、数据源与温度等变量。

| 数据来源 | 与 target 分布的关系 | 成本 | 当前判断 |
|----|----|----|----|
| **Origin QA** | 可能不一致：人类原始语料 | 低 | 同预算下大概率难以获得同等效果 待验证 |
| **Target regen QA** | 与 target 的 token 分布对齐 | 高：需要 target 推理 | 目前更符合 draft-verify 合同 需要 |
| **其他模型轨迹** | 可能部分相似，但不能假设等价 | 中 | 是否能替代 target regen，开放问题 待验证 |

i 别把两件事混在一起

“regen 的温度”和“regen 与否”是两个独立变量。regen 温度会改变数据分布，也会影响最终效果；应当单独消融，不能用一次混合实验同时回答“数据来源”和“温度”两个问题。

4.4

### 数据量是否足够

这其实不是投机草稿模型独有的问题，所有 LLM 训练也需要考虑数据量。 根据 Chinchilla 的实验，一个 xB 的模型，至少需要 20x 的 token 来进行预训练；因此投机模型所需的数据量也应当尽可能多考虑数据量的影响。

Rule of Thumb

#### 参数量的 20 倍 token

Chinchilla 的 20x 是预训练的经验起点；它不能证明数据已经足够，草稿模型专用 scaling law 也仍是开放问题。对草稿模型来说，这至少意味着不要把数据量当作算法之后的附属变量。

Arithmetic

#### token 数 ≠ 样本数

两者通过序列长度换算：$N$\_{\mathrm{tok}} = N\_{\mathrm{sample}} \times L\_{\mathrm{seq}}\\。一组常见的示意口径是：\\200\mathrm{B} = 50\mathrm{M} \times 4\mathrm{k}\\。看“有多少条数据”时，必须同时看长度。

i 数据量会放大特征成本

数据量上升会同时抬高特征生产、特征传输与评测的成本；不同特征路线只是把成本放在存储、内存或网络上。数据量问题因此同时是存储 / 带宽 / 机时问题。

! 数量之外：数据域

“更多数据”不等于“更接近 target 分布”。数据域覆盖同样是评测与训练中的独立因素；在比较数据量收益时，需要控制域、长度、与 target 的对齐程度，避免把域差异误读成规模效应。

4.5

### 落地检查清单

把前面四部分压缩成一份可执行的清单。每一项都对应一个会改变最终收益的“隐形开关”。

PHASE 01

#### 锁定基准与协议

- 固定 target 版本、tokenizer、chat template、regen 温度、采样配置、block size / \$g$amma\\。
- 固定特征提取层、dtype、shape schema 与评测指标口径（是否含 bonus）。
- 先做训练框架与推理框架的 modeling 对照实验，再进入训练。

PHASE 02

#### 打通数据与特征链路

- 确认 response 已经产生，再进入 feature 提取；不要把 prompt-only 数据直接丢给 producer。
- 选择离线 / 在线（或 Hybrid）方案，评估存储量、target 机时和传输/调度成本。
- Producer 与 Serving 使用同一 target 模型；单独准备验证集群，不复用 producer 硬件。

PHASE 03

#### 验证训推一致

- 同输入逐层比较 hidden states / logits；检查 cosine 与相对误差，确认方向与 scale 同时通过。
- 对齐 tokenizer / template 的首个 token，核对采样、温度与 loss 中的 softmax 温度。
- 权重 convert 做 round-trip 测试；检查 SwiGLU 等排布与融合算子开关的接受率敏感性。

PHASE 04

#### 建立评测与部署闭环

- 同时看接受率、平均 / 中位 / 低分位接受长度、条件位置接受率与首拒绝分布。
- 训练期使用 sampled-prefix / rollout 验证；最终用真实 serving 在相同负载下比较吞吐、TPOT、P99。
- 记录部署版本、bonus 口径与 cap / block 统计，避免跨框架读数错位。

#### 常见坑

- 把 teacher-forcing 的 token agreement 当作连续接受长度。
- 报接受长度却不说明是否含 bonus；直接跨框架比较长度字段。
- 用同一模型的不同版本权重生成 regen / feature，却不做版本校验。
- 把 producer 当成 serving，或试图热更新 producer 里的草稿模型。
- 改了特征层或序列长度，却继续使用旧的离线 dump。
- 只看平均接受长度，不测端到端成本；窗口越拉越长，收益反而变差。
- 把数据量当唯一变量，忽略数据域与 regen 温度的独立影响。

4.6

### 演进方向：0day、RL 协训、在线自举与 Speculative Actions

前面四部分默认 target 已相对稳定、训练与推理链路已经打通。把视角放到模型发布、RL 后训练、在线服务自举和 agent 执行，投机还有四条值得继续推进的方向；这里只列机会、关键约束与先验证的问题，不把它们写成已验证结论。

#### 0day 模型的投机草稿模型训练支持

新 target 刚发布时，regen 数据、特征缓存和草稿 checkpoint 都尚未就绪。可以把“target 发布 → 小规模 regen / 特征采样 → 草稿 warmup → convert → 验收”做成标准冷启动路径，并研究少量样本、在线特征、其他来源轨迹能否降低成本。

**先验证：** 少量数据能换到多少接受长度；regen、特征与训练各占多少 target 机时；新旧 target 版本怎样隔离。见 [4.3 的开放问题](speculative-drafter-training-kb.md#part4-regen)。

#### RL + 投机协训

RL 后训练中 target policy 持续更新，固定 drafter 会逐渐失配。可探索把 drafter 更新放进 rollout loop：在线蒸馏、从当前 policy 刷新或构造 drafter；target 仍作为 verifier，draft loss 通常要与 target backbone 隔离，不能以主模型质量为代价。

**先验证：** 同 GPU-hours 下，在线协训是否优于 RL 结束后的最终 target 离线蒸馏；hidden-state 跨版本 replay、版本一致性与最终主模型质量。见 [RL drafter 协训 Topic](../topics/rl-drafter-cotraining.md)。

#### Speculative Actions

把 draft–verify 从 token 级移到动作 / 工具调用级：快速模型预测后续动作，在环境中并行执行，预测匹配后再提交。早期论文在游戏、电商与网页搜索等环境报告最高 55% 的下一动作预测准确率、最高 20% 的延迟下降。

**先验证：** 下一动作预测准确率、并行分支的回滚与执行开销、权限与外部副作用；动作级合同不能直接沿用 token-level 的 lossless 结论。见 [Speculative Actions](https://arxiv.org/abs/2510.04371) 与 [1.3 动作级](speculative-drafter-training-kb.md#part1-algorithm)。

#### 在线部署自举：真实流量训练与热更新

在线服务期间从真实请求抽样，捕获 target 特征 / 监督，训练草稿模型；验收后把新草稿权重热更新回 serving，形成“流量 → 特征 → 训练 → 验收 → 热更新 → 更多流量”的 bootstrap 回路。目标是跟上线上的请求分布，而不是把训练任务塞进请求关键路径。可以复用 serving 的请求入口、tokenizer / chat template、target forward hook、权重转换和监控；但训练与特征捕获必须走独立资源池与异步消费者。OnlineSpec 已用 target verification feedback 研究在线 draft 更新，但生产 serving 内的资源隔离、热更新与 SLA 仍是系统级开放问题。

**先验证：** 按请求采样与数据治理、特征捕获的显存 / 带宽开销、训练与 target KV 的资源隔离、热更新 / 回滚、p99 SLA。见下方折叠的在线接入差异与 DeepSpec-NPU 的在线特征链路。

<details id="online-bootstrap-details">
<summary>例：DFlash/DSpark 与 DFly2 的在线接入差异</summary>

| 维度 | DFlash / DSpark | DFly2 |
|---|---|---|
| 草稿需要的 target 侧状态 | 指定中间层 target hidden states；draft 还要维护自己的 KV。DeepSpec-NPU 的 DSv4.1 四层合计约 40 KiB/token。 | target 的 sparse KV 与 top-k index；draft 直接读 target KV 作为 context，不另建长上下文 draft KV。 |
| 与 serving 基建的关系 | DeepSpec 在线特征链路当前用类似 KV-cache 的 block 容器和 Mooncake 传 hidden states；hidden states 不是 KV cache，在 serving 中共用块池会争 target KV 的容量、带宽和调度。 | 更贴近 serving 的 KV 复用，额外 draft KV 与 hidden-state 搬运更少；但依赖稀疏 target 的 DSA 结构和索引布局，稠密 target 不适用。 |
| 在线训练判断 | 通用性更广；可复用 serving 的 target forward hook，但需要独立的 feature pool、异步捕获 / 导出和按请求采样 / 背压。不能把 hidden 直接塞进 KV 池后再宣称与 serving 兼容。 | 从额外 KV 与 serving cache 复用的角度看更容易兼容；但训练时需冻结 target indexer 重算 top-k，仍需 target KV / index、标签、版本和资源隔离。仅复用 target KV 不能解决在线训练与 SLA。 |

按 40 KiB/token 估算，单个 1M 上下文全量 hidden states 即约 40 GiB，尚未计入 target KV cache 与 draft KV；在线捕获只能按请求采样、异步落盘 / 传输，并设置硬配额。

**已有先例：** [OnlineSpec（When Drafts Evolve）](../../ICML/2026/papers/onlinespec.md) 已把 target verification feedback 变成在线 draft 更新（Online-LR、Opt-Hydra、Ens-EAGLE / EAGLE-3；并以 OSD 等为对照），用 dynamic regret → accepted length → acceleration 的理论链解释速度收益；代码已开源。它证明了“验证反馈可以持续更新 draft”，但这篇是 ICLR 2026 Lifelong Agent workshop 论文（不是 ICML 2026 录用），实验是 streaming evaluation，训练与推理仍由 pipeline 脚本串联，未覆盖真实 serving 并发 / p95 SLA、硬件与显存预算或热更新。它也不涉及 DFlash / DSpark 的 target 中间层 hidden-state 捕获；在线 serving 的基建、资源隔离和热更新仍是开放问题。

**相关证据：** [角色分工](投机模型训练角色分工.md)（hidden-state / KVCacheTransfer 冲突）、[TorchSpec](../papers/torchspec.md)（producer-consumer 与 hidden-state 流）、[DFly2](../papers/dfly2.md)（target KV 共享与稀疏目标限制）、[DeepSpec-NPU 在线特征](speculative-deepspec-npu.html#report-online)、[OnlineSpec](../../ICML/2026/papers/onlinespec.md)（在线 feedback 更新先例；仍非生产 serving）。

</details>

! 四条方向的共同前提

它们都不是 token-level lossless 的免费扩展：0day 要先算清 target 资源账本；RL 协训要把 policy 版本、hidden-state 漂移和主模型质量一起验收；在线自举要把状态、资源和版本边界写进服务契约——hidden states 与 KV cache 分池，训练 / 捕获与请求隔离，target / draft 可灰度、可回滚；Speculative Actions 要把环境状态、回滚、权限和外部副作用写进动作级合同。

回到术语与公式，或回看来源 [附录 · 术语表 / 公式速查 / 来源 →](speculative-drafter-training-kb.md#appendix-glossary)

A

Appendix · Reference

## 术语、公式与来源

这里放便于查用的内容：术语、常用公式、来源文档，以及本页六张图的绘制说明。

Glossary Formulas Sources Figure Notes

A.1

### 术语表

| 术语 | 在本文中的含义 |
|----|----|
| **Target** | 负责最终输出与验证的大模型，拥有目标条件分布 $p$\\。 |
| **Drafter / 草稿模型** | 低成本提出候选 token 的模型，拥有提议分布 $q$\\；训练目标是让 $q$\\ 逼近 $p$\\。 |
| **Regen** | 用 target 重新生成 answer，形成与目标分布更一致的 QA 数据集。 |
| **Hidden states** | target 的中间表示，可取自 attention 输出、FFN / MoE 输出或 block 输出。 |
| **Producer** | 作为特征生产者的 LLM serving；只做 prefill，从完整 QA 中提取 hidden states。 |
| **Trainer** | 训练侧消费 regen QA 与特征、训练 drafter 的角色。 |
| **离线特征提取** | 训练前把 hidden states dump 到 SSD / NVMe，训练器直接读文件。 |
| **在线特征提取** | 训练期间由 producer 生成特征，经 Mooncake / TCP / RDMA 传给 trainer。 |
| **Lossless** | 最终提交 token 的边缘分布仍等于 target 的分布；greedy 与 acceptance-rejection 是标准实现。 |
| **Acceptance rate** | 被接受草稿数 / 全部提议草稿数，即 $A$/P\\。 |
| **Accepted length** | 每个验证轮被接受的草稿 token 数，即 $A$/V\\；是否含 bonus 需单独注明。 |
| **Commit length** | 每轮实际提交的输出 token 数；含 target 额外提交时约为 \\1 + A/V\\。 |
| **Bonus token** | target 在验证后额外提交的 token；不同框架是否计入长度字段不同。 |
| **On-policy / Off-policy** | 前缀是否由当前草稿模型在场生成；训练 validation 常是静态、off-policy，部署是逐步、on-policy。 |
| **Mooncake** | 特征传输 / 数据面组件；online 方案中由 producer 注册特征、按 handle 供 trainer 取数。 |
| **PD 分离** | Prefill 与 Decode 分离部署；hidden states 传输复用了其 KVCache transfer 思路。 |
| **TPOT** | Time Per Output Token；低并发下投机主要降低等效 TPOT，影响不限于单设备算力峰值。 |
| **KVCacheTransfer** | PD 分离场景中搬运 KV cache 的类；在 producer 中被复用，但承载的是 hidden states。 |
| **0day** | 新 target 模型刚发布、regen 数据、特征缓存和草稿模型尚未准备好的冷启动阶段；0day 支持的目标是尽快产出可用 drafter。 |
| **RL 协训** | target 做 RL 后训练期间，用当前 policy 的 rollout 或表示同步更新、蒸馏或刷新 drafter；不等于把 draft loss 反向传给 target。 |
| **在线自举** | 在 serving 运行期间从真实流量 / 请求捕获 target 特征或 KV，训练 / 刷新 drafter 并热更新权重，形成持续迭代；关键是状态、资源和版本边界，不等于把训练放进请求关键路径。 |
| **Speculative Actions** | 动作级投机：预测后续动作或工具调用并并行执行，预测匹配后提交；需要单独定义环境状态、回滚、权限与副作用合同。 |

A.2

### 公式速查

From verification events \\ \text{acceptance rate} = \frac{A}{P}, \qquad \text{accepted length} = \frac{A}{V}, \qquad \text{commit length} \approx 1 + \frac{A}{V} \\ 固定窗口 $k$\\ 时，$P$ = kV\\，提交长度 \\1 + k(A/P)\\；窗口可变时用实际 $P$/V\\。bonus 是否计入必须显式说明。 Expected accepted length \\ E\[L\] = \sum\_{k=1}^{\gamma} \Pr(L \ge k) = \sum\_{k=1}^{\gamma}\prod\_{j=1}^{k} a_j \\ $a$_j\\ 是第 $j$\\ 个位置的条件接受率；若各位置都等于 \$a$lpha\\，则 $E$\[L\] = \alpha + \alpha^2 + \dots + \alpha^{\gamma}\\。 Lossless rejection sampling \\ a(x) = \min\$l$eft(1, \frac{p(x)}{q(x)}\right), \qquad r(x) = \frac{\[p(x)-q(x)\]\_+}{\sum_y \[p(y)-q(y)\]\_+} \\ 拒绝后从 residual distribution 采样 correction；temperature / top-k / top-p 与 logit transform 必须前后一致。

离线特征存储量级见 [2.3 离线特征方案](speculative-drafter-training-kb.md#part2-offline)，此处不重复列出。

A.3

### 来源与重绘说明

本页以《投机推理全栈视角》为主脉络，细节补充自同目录与相邻目录的 Markdown。 所有 Excalidraw 示意图均由压缩绘图数据解码后重绘为 SVG；训练与评测数据集独立为子页，主页面保留摘要与入口。

#### 主要来源

- [投机推理全栈视角.md](投机推理全栈视角.md)主脉络：Part 1–4 的结构、核心问题与结论。
- [投机技术沙盘.md](投机技术沙盘.md)图 1-2 的来源；业务 / 算法 / 工程 / 软件栈四层结构。
- [投机推理处理流程.md](投机推理处理流程.md)图 1-1 的来源；常规 decode 与 draft-verify 时间线。
- [投机模型训练角色分工.md](投机模型训练角色分工.md)图 2-1 / 2-2 的来源；离线与在线特征提取方案的角色分工、热更新限制，以及 hidden states 复用 KVCacheTransfer 容器的冲突。
- [speculative-acceptance-metrics.md](speculative-acceptance-metrics.md)Part 3 指标、结构计数、vLLM / SGLang / EvalScope 字段口径。

#### 补充参考

- [topics/draft-acceptance-validation.md](../topics/draft-acceptance-validation.md)图 3-1；sampled-prefix、survival curve、三层验证方案。
- [topics/speculator-training-data-lifecycle.md](../topics/speculator-training-data-lifecycle.md)response 与 feature 的生命周期、online / offline / hybrid 的边界。
- [surveys/foundations-and-trends.md](../surveys/foundations-and-trends.md)lossless 合同、采样接受 / 纠正规则与简化成本模型。
- [topics/speculative-drafter-stack.md](../topics/speculative-drafter-stack.md)训推一致性的分层检查与实验决策思路。
- [topics/投机草稿模型技术栈与思考.md](../topics/投机草稿模型技术栈与思考.md)训练 / 评测框架的盘点；Part 3 公共评测名称（SpeedBench / AgentX）与数据口径的补充。
- [topics/rl-drafter-cotraining.md](../topics/rl-drafter-cotraining.md)4.6 RL 协训的三种组织方式、hidden-state 漂移与稳定化检查。
- [papers/torchspec.md](../papers/torchspec.md)4.6 在线自举的系统账本：target / drafter producer-consumer、hidden-state 流与 train with decode。
- [papers/dfly2.md](../papers/dfly2.md)4.6 DFly2 的 target sparse KV 共享；训练重算 indexer 与稀疏目标限制。
- [surveys/evolution.md](../surveys/evolution.md)4.6 在线自举的研究背景：OSD / OnlineSPEC 等 query 分布适应与 reject feedback。
- [ICML/2026/papers/onlinespec.md](../../ICML/2026/papers/onlinespec.md)4.6 在线自举的先例：target verification feedback → online draft 更新；ICLR 2026 workshop，未覆盖生产 serving 的 SLA 与热更新。
- [Speculative Actions（arXiv:2510.04371）](https://arxiv.org/abs/2510.04371)4.6 动作级投机的方向参考；不等同于本页 token-level 的训练闭环。

#### 图注重绘

| 图 | 内容 | 来源 | 处理 |
|----|----|----|----|
| **图 1-1** | 常规 decode 与投机推理的相对耗时时间线 | 投机推理处理流程.md（Excalidraw） | 重绘为 SVG，按相对耗时缩放并标出节省的时延 |
| **图 1-2** | 投机技术沙盘四层结构 | 投机技术沙盘.md（Excalidraw） | 重绘为 SVG，补充 Loop Transformer、step-level unexplored 标注与框架示例 |
| **图 2-1** | 在线特征方案的三类角色与 Mooncake | 投机模型训练角色分工.md（Excalidraw） | 按角色与特征链路重绘，与图 2-2 采用同一版式 |
| **图 2-2** | 离线特征方案的三类角色与 SSD / NVMe | 投机模型训练角色分工.md（Excalidraw） | 重绘为与图 2-1 相同的版式；标明 Producer 直接读取 Regen QA 数据集，Trainer 异步读取特征文件 |
| **图 3-1** | 三层验证阶梯 | topics/draft-acceptance-validation.md | 根据文档内容新绘 |
| **图 4-1** | 三个接受长度读数的关系 | 投机推理全栈视角.md | 根据文档内容新绘，归因逻辑见正文 |

i 口径提醒

图 4-1 中的 5.0 / 3.5 来自《投机推理全栈视角》的示例；\$t$au'\_{\mathrm{deploy}}\\ 需要实际 vLLM 实测。Part 3 的 serving 字段口径沿用原文档于 2026-11-19 核对的版本；复现时请记录部署版本与 bonus 口径。

回到开头 [返回知识库顶部 ↑](speculative-drafter-training-kb.md#top)
