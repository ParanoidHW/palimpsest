---
tags:
  - paper
  - collection/loop-transformers
  - domain/model-systems
  - status/deep-review
  - topic/latent-reasoning
  - method/looped-language-model
document_type: paper
domain: loop_transformers
collection: Loop Transformers
review_status: deep-review
canonical: true
---

# Scaling Latent Reasoning via Looped Language Models：用共享层栈把推理深度写进预训练

> 来源：arXiv:2510.25741v6（2026-10-11）；精读修订：`rev-ouro-averaged-cache-clarification-20261226` / `1.3.0`；canonical owner：`02_model_systems/loop_transformers/papers/ouro.md`。

> [!info] 文档关系
> - 文档类型：Paper
> - 领域入口：[Loop Transformers README](../README.md)
> - 上位索引：[Paper index](../evidence/paper-index.md)
> - 相关主题：[循环 Transformer 与投机推理](../topics/looped-models-and-speculative-decoding.md)
> - 同域 Paper：[Floodgates](floodgates.md)
> - 证据资产：`../assets/papers/ouro/`
> - 图表清单：[Figure inventory](../evidence/figure-inventory.md)

## 修订信息

- 当前文档版本：`1.3.0`
- 当前修订 ID：`rev-ouro-averaged-cache-clarification-20261226`
- 当前修订时间：`2026-12-26T11:50:00+08:00`

- 修订历史：`rev-ouro-initial-20261218`（`1.0.0`，`2026-12-18T12:00:00+08:00`，类型 `initial`，无替代修订）。变更：新建 Ouro 单篇精读、41 个原论文图表证据、公式与术语解释、公开代码/检查点核对。原因：用户要求解读并交付 arXiv:2510.25741，并要求本文留在 loop_transformers、只在 Topic 层关联投机推理。依据：arXiv v6 PDF、HF 模型配置与 `modeling_ouro.py`、vLLM v0.26.0 `ouro.py`。影响位置：全文与 41 个原论文图表。对结论影响：none（初始交付）。
- 修订历史：`rev-ouro-scaling-law-clarification-20261226`（`1.1.0`，`2026-12-26T10:56:12+08:00`，类型 `clarification`，替代 `rev-ouro-initial-20261218 / 1.0.0 / 2d825b83a77f142837d5c947a14839ae4e9ec3c32a7e5473e67a7e4cccc0d92c`）。变更：把 Ouro 精读中的旧译名统一回退为 scaling law；扩写 §3.5，详细解释总损失与逐步损失两个拟合、变量、RQ2/RQ3、小规模扫描设置、$R^2$、异常点、泛化检查与 D.3 的加权近似；同步更新图注/图表清单中的术语。原因：用户指出术语应使用 scaling law 且 §3.5 细节不清。影响位置：§3.5、§5.9、符号表、证据矩阵、图表清单与图注。依据：arXiv v6 Appendix D.2–D.3/E、Figure 15–23。对结论影响：none：只改术语与解释，不改变证据与结论。
- 修订历史：`rev-ouro-kv-cache-infra-20261226`（`1.2.0`，`2026-12-26T11:37:28+08:00`，类型 `clarification`，替代 `rev-ouro-scaling-law-clarification-20261226 / 1.1.0 / 1c9549128020597c0a3b655d58cadf49a57e076f7728459f2a7df9691d880665`）。变更：扩写 §5.6，区分论文的 prefill/decode 问题拆分、三个候选策略与 Table 14 可行性消融，列出缺失的 attention 读写规则、averaged 定义、prefill/decode 生命周期、paged attention/continuous batching/prefix caching 集成、与 early exit/投机解码的交互、吞吐/数值误差；补充评审重建的策略对照表；扩写 §8.2 的生命周期与系统集成、§7.2 的公开实现缺口，以及 §6/§9 的证据边界与待验证项。原因：用户询问该章节是否有设计思路还是只有实验对比，以及 infra 层 KV cache 如何管理和复用。影响位置：§5.6、§7.2、§8.2、§6、§9。依据：论文 §5.4.2/Table 14、HF `modeling_ouro.py`/vLLM v0.26.0 `ouro.py`。对结论影响：none：明确“策略级消融，不是 infra 设计”的边界，不改变已有数字与结论。
- 修订历史：`rev-ouro-averaged-cache-clarification-20261226`（`1.3.0`，`2026-12-26T11:50:00+08:00`，类型 `clarification`，替代 `rev-ouro-kv-cache-infra-20261226 / 1.2.0 / d90a73a345c2ea2959da81c138677775744835e1f1af96aff8b9b87ac60dfa9a`）。变更：在 §5.6 补充 averaged cache 的读法：沿循环步维度的逐元素算术平均、与 $q_\phi$ 加权平均/平均 hidden state/平均 attention 输出的区别、softmax 非线性、当前 token 临时 K/V 与持久 cache 的区别；强调论文未定义，不能把 averaged 直接等同于平均注意力输出。原因：用户追问“每一步一份 cache，平均 cache 怎么平均”。影响位置：§5.6。依据：论文 §5.4.2/Table 14。对结论影响：none：只补充解释，不改变 Table 14 的数字与“论文未定义 averaged 实现”的判断。

## 0. 资料、来源与配图索引

本文核对的是 arXiv `2510.25741v6`（2026-10-11）的 54 页 PDF。用户提供的 PDF 文件名为 `Scaling Latent Reasoning via Looped Language Models.pdf`；其首页标注 `arXiv:2510.25741v6 [cs.CL] 11 Oct 2026`，标题为 *Scaling Latent Reasoning via Looped Language Models*。论文没有公开的 OpenReview forum、会议评审或接收信息；它目前是 arXiv 预印本，本文没有 reviewer/rebuttal/decision 可以交叉核对。

- 论文：<https://arxiv.org/abs/2510.25741>，版本 `2510.25741v6`。
- 项目页：<https://ouro-llm.github.io/>。
- 模型与建模代码：<https://huggingface.co/ByteDance/Ouro-1.4B>、<https://huggingface.co/ByteDance/Ouro-2.6B>、<https://huggingface.co/ByteDance/Ouro-1.4B-Thinking>、<https://huggingface.co/ByteDance/Ouro-2.6B-Thinking>。本文核对了四个仓库的 `config.json`、`modeling_ouro.py`、`configuration_ouro.py` 和模型卡；1.4B、2.6B 的修订号分别为 `574fa66cb8bf5abdc979642d01cf2b79b16bfab1` 与 `1ed04250da1a9936042725d302e81c8fa2ab5abd`。
- 推理实现：vLLM `v0.26.0` 的 `vllm/model_executor/models/ouro.py`；项目页说明 vLLM 从 v0.11.1 开始支持 Ouro，v0.26.0 是最后一个支持版本，v0.27.0 之后移除。项目页同时说明 vLLM 总是跑满 `total_ut_steps`，不执行自适应早退。
- 官方训练代码：论文正文与 PDF 没有给出 7.7T 预训练代码的公开仓库；项目页把 <https://github.com/rkstgr/LoopLM> 标为 “Code”，但该仓库的 README 自我说明是 “Reimplementation”（重实现），且把早退推理、KV cache 共享、多阶段训练和 1.4B/2.6B 规模列为未完成项。本文只把它当作第三方复现入口，不把它当作官方训练实现。
- 公开评审：未检索到 OpenReview forum 或会议评审；论文为 arXiv 预印本，没有公开的 reviewer/rebuttal/decision。
- 原始图表：Figure 1–23 与 Table 1–18 共 41 个编号对象，全部从 arXiv v6 PDF 以 220 dpi 渲染（源页 1870×2420 px）后紧裁剪，保留完整 caption；逐项页码、精确 bbox、使用位置与 QA 见 `figure_inventory.md`。本文没有使用 LaTeX 源码；所有图表都是 PDF 页面裁剪，不是原始矢量资产。
- 文本抽取：`paper_source.txt` 为 54 页 PDF 的逐页文本抽取；公式中的数学字形在 PDF 文本层有丢失或错位，本文的公式按 PDF 页面与论文记号重写，并在必要处说明是 “按 PDF 页面重写”。原始图表中的公式、坐标轴与 caption 以图片为准。

## 0.1 术语与符号解释

为避免歧义，本文用“论文 §X”指原文章节；本文自己的章节用“本文 §X”。少数紧邻原论文图表的段落只写“§X”，其上下文已标明是论文原文。本文的公式按 PDF 页面重写；公式中的 `\mathrm`、`\mathbb` 等是 LaTeX 记号，不是论文原文的排版。

### 0.1.1 术语表

| 术语 | 本文含义 | 别名/易混项 | 来源 |
|---|---|---|---|
| Looped Language Model（LoopLM，循环语言模型） | 把同一组 Transformer 层栈重复执行若干次的语言模型；重复次数是计算深度，不是独立层数 | 循环 Transformer、recurrent-depth model；不等同于把 4 组独立权重堆叠 | §1、§3.1、Figure 3 |
| Ouro | 本文发布的 1.4B 与 2.6B LoopLM 家族，以及它们的 Thinking 变体 | 论文中的模型名；不是某种通用方法缩写 | Abstract、Table 2 |
| loop / recurrent step（循环步） | 共享层栈完整执行一次 | 一次循环；对 Ouro 1.4B 是一次 24 层执行，不是“一层” | §3.1、Figure 3 |
| shared stack（共享层栈） | 被重复执行的 $N$ 层 Transformer 块 | 共享权重；嵌入层和语言模型头不随循环次数复制 | §4.1、HF `modeling_ouro.py` |
| all-depth prediction（全深度预测） | 每个循环步都通过语言模型头产生 next-token 分布与损失，而不是只在最后一步产生 | 全深度监督；与 Floodgates 的 all-depth training 有交集但这里指 Ouro 的训练目标 | §3.1、Eq. (2) |
| exit gate（退出门） | 在每个循环步读取最终层隐状态，输出一个退出概率的线性层 | 门控网络；不是外部独立模型 | §3.2、§3.4 |
| Q-exit criterion（Q-退出准则） | 在推理时选择累计退出概率首次达到阈值 $q$ 的循环步 | 基于分位数的确定性早退；不是采样退出 | §3.2、§5.4.1 |
| adaptive computation（自适应计算） | 让不同 token/输入选择不同循环步数，以改变计算量 | 早退；论文的实现是 per-token 门控，不是 per-example 单一深度 | §1、§3.2 |
| Stage I | 预训练阶段，语言模型与退出门联合训练，目标为期望任务损失减熵正则 | 熵正则阶段 | §3.3 |
| Stage II | Stage II 冻结语言模型，只训练退出门的聚焦阶段 | 自适应门训练 | §3.4 |
| entropy regularization（熵正则） | 在退出分布上加 $-\beta H(p_\phi)$，鼓励分布保持探索、避免塌缩到最深层 | KL 正则的均匀先验形式；不是权重衰减 | §3.3、Eq. (4) |
| uniform prior（均匀先验） | 变分目标中认为 $T_{\max}$ 个退出步等概率的先验 | 与几何先验/泊松-对数正态先验相对 | §3.3、Appendix A |
| upcycling（层复制升级） | 把 24 层模型复制成 48 层，再继续训练成 2.6B 模型 | 不是从头训练 48 层；也不是把 1.4B 权重简单放大 | §4.3.1 |
| sandwich RMSNorm（三明治归一化） | 在注意力和前馈子层前后都放 RMSNorm，用于稳定深层循环 | 不是标准 Pre-LN 单层归一化 | §4.1、HF `modeling_ouro.py` |
| Capo | 论文用来测参数知识容量的合成人物传记任务，指标是 bits per parameter | 知识容量任务；不是自然语言基准 | §6.1、Appendix B.1 |
| Mano | 论文用来测知识操纵的合成树状模运算任务 | 知识操纵任务；不是多跳问答 | §6.2、Appendix B.2 |
| multi-hop QA | 论文用来测多跳事实组合的合成自然语言问答任务 | 与 Mano 并列的另一个操纵任务；不是真实世界问答 | §6.2、Appendix B.3 |
| HEx-PHI | 330 条、11 类禁止内容的模型安全测评集，用 GPT-4o 评分 1–5 | harmfulness score（1–5，越高越不安全）、harmful rate（评分为 5 的比例） | §7.1、Figure 8 |
| Quora Question Pairs | 语义等价二分类数据集，用于忠实性探针 | 不是开放生成任务；标签只有 True/False | §7.2、Figure 9 |
| ROC AUC | 线性探针的受试者工作特征曲线下面积 | 探针判别力；不是模型准确率本身 | §7.2、Figure 9 |
| KV cache（键值缓存） | 注意力层保存的 key/value 张量；循环模型默认要为每个循环步各存一份 | 与权重共享不同；缓存共享只影响内存，不改变权重 | §5.4.2、Table 14 |
| prefill / decode（预填充/解码） | 输入提示的一次性前向 / 逐 token 的自回归生成 | 预填充阶段论文认为不能共享缓存；解码阶段可以 | §5.4.2 |
| RLM | 附录 Figure 13、14 的图例标签；图注与正文写 LoopLM | 本文按上下文把它理解为 LoopLM 的图中简写，但这是一个未解释的命名差异 | Appendix D.1 |

### 0.1.2 符号表

下表中的符号均来自论文或公开配置；除特别注明外均为作者定义；`本精读` 表示评审推导。本文没有引入作者未定义的模型符号。

| 符号 | 含义 | 作用域/索引 | 单位/取值 | 来源 | 易混点 |
|---|---|---|---|---|---|
| $F$ | 非循环语言模型 | 全局 | 函数 | §3.1 | 与 $F^{(t)}$ 区分 |
| $F^{(t)}$ | 同一个共享层栈循环 $t$ 次的模型 | 循环步 | $t=1,\dots,T_{\max}$ | Eq. (1) | 不是 $t$ 组独立权重 |
| $T_{\max}$ | 训练/推理允许的最大循环步 | 模型配置 | 正整数；Ouro 为 4，消融用 2/4/8 | §3.1、Table 1 | 与 $t$ 区分：$t$ 是当前步 |
| $M_L$ | $L$ 层 Transformer 栈的复合函数 | 单个循环步 | 函数 | §3.1 | 这里的 $L$ 是层数；不是损失 |
| $T_\theta$ | 参数为 $\theta$ 的单个因果 Transformer 层 | 层 | 函数 | §3.1 | 与 $T_{\max}$ 不同 |
| $N$ | 共享层栈的层数 | 模型结构 | 1.4B 为 24，2.6B 为 48 | Table 2、Figure 3 | 在 scaling law 里 $N$ 也表示模型规模；本文按上下文区分 |
| $d$ | 隐藏维度 | 模型结构 | Ouro 两个模型均为 2048 | §3.1、Table 2 | 论文正文用 $d$，表头用 $d_{\text{model}}$，同义；不是另一个维度 |
| $M$ | 序列长度 | 输入序列 | 训练序列长度 4K–64K | §3.1 | 在 Floodgates 中 $M$ 是验证预算；本文不要混淆 |
| $\lvert V\rvert$ / $V$ | 词表大小 / 词表 | 词表 | 49,152 | §4.1、Table 2 | 不是隐藏维度 |
| $x_{1:i}$ | 前缀 token 序列 | 序列位置 | 前缀 | Eq. (2) | 退出门和语言模型头都条件于它 |
| $h_i^{(t)}$ | 第 $t$ 个循环步、位置 $i$ 的最终层隐状态 | 循环步、位置 | 向量 | Eq. (2) | 不是第 $t$ 层的隐状态；一次循环包含整个层栈 |
| $p_\theta^{(t)}(\cdot\mid x_{1:i})$ | 第 $t$ 步的 next-token 分布 | 循环步、位置 | 概率分布 | Eq. (2) | 不是退出分布 $p_\phi$ |
| $\ell_i^{(t)}(x)$ | 第 $t$ 步、位置 $i$ 的负对数似然 | 循环步、位置 | nats | Eq. (2) | 与 $L^{(t)}$ 区分 |
| $L^{(t)}$ | 第 $t$ 步在序列和样本上的平均损失 | 循环步 | nats | Eq. (2) | 不是层数 $L$ |
| $\lambda_t(x)$ | 第 $t$ 步的瞬时退出概率 | 循环步、位置 | $(0,1)$ | §3.2 | 不是最终退出分布 |
| $S_t(x)$ | 前 $t$ 步都没有退出的生存概率 | 循环步 | $(0,1]$ | §3.2 | $S_0=1$ |
| $p_\phi(t\mid x)$ | 首次在第 $t$ 步退出的分布 | 循环步 | 概率质量，和为一 | Eq. (3) | 条件于前缀 $x_{1:i}$，是 token 级 |
| $\mathrm{CDF}(n\mid x)$ | 截至第 $n$ 步的累计退出概率 | 循环步 | $[0,1]$ | §3.2 | 不是语言模型输出的累积分布 |
| $q$ | Q-退出阈值 | 推理超参 | $[0,1]$；HF 默认 1.0 | §3.2、HF `config.json` | 越小越早退；不是草稿长度 |
| $t_{\text{exit}}(x)$ | 按阈值 $q$ 选出的退出步 | 推理 | $\{1,\dots,T_{\max}\}$ | §3.2 | 是“选择哪个隐状态”，不等于实际少算 |
| $\phi$ | 退出门参数 | 门控 | 向量 | §3.2 | 不是语言模型参数 $\theta$ |
| $\beta$ | 熵/KL 正则系数 | 训练 | 0.1 → 0.05 | Table 1、§3.3 | 不是温度；不是 scaling law 里的指数 |
| $\pi$ | 退出步先验 | 训练 | 均匀先验 $\pi_t=1/T_{\max}$ | §3.3 | 与几何先验相对 |
| $H(p)$ | 分布 $p$ 的熵 | 训练 | nats | Eq. (4) | 不是 harmfulness |
| $I_i^{(t)}$ | 第 $t$ 步相对第 $t-1$ 步的损失改善量 | 循环步、位置 | 非负标量 | Eq. (5) | 由 detached loss 计算，不回传语言模型 |
| $w_i^{(t)}$ | 理想的“继续”标签 | 循环步、位置 | $(0,1)$ | Eq. (6) | 与 $\lambda$ 相反：$w\approx1$ 表示继续 |
| $k$ | 自适应门标签的斜率 | Stage II | 50.0 | Eq. (6) | 不是草稿长度；不是 vocabulary |
| $\gamma$ | 自适应门标签的阈值 | Stage II | 0.005 | Eq. (6) | 不是 scaling law 指数 |
| $L_{\text{adaptive}}$ | Stage II 的门控损失 | 训练 | nats | Eq. (6) | 不是总损失 $L$ |
| $L_t$ | scaling law 中的总损失 | 附录 D | nats | Appendix D.2 | 与 $L^{(t)}$ 不同：$L_t$ 是训练总损失 |
| $L_s$ | scaling law 中的 step-wise loss | 附录 D | nats | Appendix D.2 | 同一模型在不同循环步的损失 |
| $T_m$ | scaling law 中的最大循环步 | 附录 D | 2/4/8 | Appendix D.2 | 与 $T_{\max}$ 同义但记号不同 |
| $E$ | scaling law 中的不可约损失 | 附录 D | nats | Appendix D.2 | 不是 Floodgates 的 elastic budget |
| $t_1,t_2,t_3$ | scaling law 中防止近零发散的平移量 | 附录 D | 正数 | Appendix D.2 | 与循环步 $t$ 不同 |
| $\alpha,\beta,\gamma$ | scaling law 中的幂指数 | 附录 D | 正数 | Appendix D.2 | 与熵系数 $\beta$ 同名不同义；本文在 scaling law 上下文加注 |

## 0.2 算法总览

先看推理时读者最需要抓住的状态流：输入 token 先变成嵌入向量；同一个 $N$ 层共享栈被调用 $t$ 次，每次结束后都产生一个最终层隐状态 $h^{(t)}$；语言模型头在每一步都可以读出 next-token 分布，退出门也在每一步读出退出概率。训练时，每个循环步的损失都被计入目标；推理时，模型按累计退出概率（或固定步数）决定用哪个 $h^{(t)}$ 读 logits。Figure 3 把训练与推理放在同一张图里：左边是 $t=1,\dots,T_{\max}$ 的多步监督，右边是按阈值提前选择隐状态。

![Figure 3：LoopLM 的训练与推理总览——共享层栈、退出门、每步语言模型头与累计退出概率](../assets/papers/ouro/fig3-looplm-architecture-caption.png)

这张图也是本文的算法总览，因此没有再生成额外的解释图。读图时要区分三件事：第一，**共享的是层栈参数**，不是把同一 token 复制成多个 token；第二，**训练时每个循环步都有损失**，不是只在最后一步；第三，**推理图的“Early Exit”是选择隐状态**，但论文公开的 HF/vLLM 实现仍然先把 4 步全部算完，再按阈值选一个隐状态（见 §7）。因此，“早退”在论文里是计算量分配的目标，在公开实现里目前主要是输出层的选择机制；这个区别会贯穿后文的证据判断。

## 1. 论文基本信息

- 标题：*Scaling Latent Reasoning via Looped Language Models*。
- 版本：`arXiv:2510.25741v6`（2026-10-11，54 页）。论文最初 v1 为 2025-10-29；本文只对 v6 负责。
- 作者（按论文署名顺序）：Rui-Jie Zhu、Zixuan Wang、Kai Hua、Tianyu Zhang、Ziniu Li、Haoran Que、Boyi Wei、Zixin Wen、Fan Yin、He Xing、Lu Li、Jiajun Shi、Kaijing Ma、Shanda Li、Taylor Kergan、Andrew Smith、Xingwei Qu、Mude Hui、Bohong Wu、Qiyang Min、Hongzhi Huang、Xun Zhou、Wei Ye、Jiaheng Liu、Jian Yang、Yunfeng Shi、Chenghua Lin、Enduo Zhao、Tianle Cai、Ge Zhang、Wenhao Huang、Yoshua Bengio、Jason Eshraghian。
- 机构（去重）：ByteDance Seed、UC Santa Cruz、Princeton University、Mila - Quebec AI Institute、University of Montreal、Peking University、Carnegie Mellon University、University of Pennsylvania、Conscium、University of Manchester、M-A-P。
- 角色标记与通信作者：PDF 标题页的作者顺序、机构编号 1–11、* Core Contributors 与 † Corresponding authors 图例，以及 Correspondence 行；未出现 equal contribution 字样。按论文自己的图例，首位列名作者是 Rui-Jie Zhu；论文用 `*` 标出 9 位 Core Contributors（Rui-Jie Zhu、Zixuan Wang、Kai Hua、Tianyu Zhang、Ziniu Li、Haoran Que、Boyi Wei、Zixin Wen、Fan Yin），用 `†` 标出 4 位通信作者（Rui-Jie Zhu、Ge Zhang、Wenhao Huang、Jason Eshraghian）。本文不把 `*` 自动改写成“共同一作”，因为论文没有写 equal contribution；只在 manifest 中把首位作者 Rui-Jie Zhu 记为 first，并按源标记记录 9 位核心贡献者。
- 角色机构对应证据：
  - PDF 标题页：Rui-Jie Zhu 名字后标有 * 和 †，机构编号 1,2；页脚 Correspondence 给出 ridger@ucsc.edu。
  - PDF 标题页：Ge Zhang 名字后标有 * 和 †，机构编号 1；页脚 Correspondence 给出 zhangge.eli@bytedance.com。
  - PDF 标题页：Wenhao Huang 名字后标有 †，机构编号 1；页脚 Correspondence 给出 huang.wenhao@bytedance.com。
  - PDF 标题页：Jason Eshraghian 名字后标有 †，机构编号 2；页脚 Correspondence 给出 jsn@ucsc.edu。
- 通信作者与机构：Rui-Jie Zhu（ByteDance Seed、UC Santa Cruz）、Ge Zhang（ByteDance Seed）、Wenhao Huang（ByteDance Seed）、Jason Eshraghian（UC Santa Cruz）。
- 论文首页还写明项目页 <http://ouro-llm.github.io>；正文没有给出公开训练代码仓库。
- 本文的定位：这是 `02_model_systems/loop_transformers` 领域的 canonical Paper，不是 `speculative_decoding` 领域的 Paper。论文 §7.3 确实讨论了用浅循环做草稿、用深循环做验证的自投机想法，但它只是部署设想，没有实验；本文只在 Topic 层与投机推理关联。

## 2. 研究动机与问题—方案闭环

### 2.1 出发点与背景痛点

先给一个端到端场景。这个场景是本文为便于理解所做的重构，不是论文逐字案例；模型、任务、训练 token 数和比较数字来自论文。设一个团队在一张 GPU 服务器上部署 4B 级稠密自回归模型，目标是做数学与代码推理。输入是一道需要多步推导的题，模型按自回归方式逐 token 生成答案。当前做法有两条路：一是把模型从 4B 扩到 8B，权重内存和每 token 的矩阵乘计算都翻倍；二是保持 4B 权重，但让模型生成更长的思维链（coherent chain-of-thought，CoT），用更多输出 token 换推理，代价是上下文更长、每请求延迟更高。

论文指出，第一条路的参数内存受部署约束；第二条路把推理放在后训练/解码阶段，既增加了序列长度，也没有充分利用预训练阶段的数据。作者想走第三条路：在固定参数预算下，让同一组 Transformer 层被重复调用，用循环步数而不是独立层数来增加计算深度，并通过一个学习到的退出门决定每个 token 用多少步。这样，模型权重仍然只有 1.4B 或 2.6B，但每条 token 的计算量可以随循环步数增长；如果退出门有效，简单 token 还能少算几步。

这条路的根本难点有两个。第一，参数共享不等于计算节省：1.4B 的模型循环 4 次，每 token 仍然要做 4 次共享层栈的层评估；它省的是权重内存，不是每 token 的矩阵乘。第二，退出门不是“加一个 sigmoid 就能学会”的：如果只按 next-token 损失训练，越深的循环通常损失越低，门会把概率推向 $T_{\max}$，形成“越深越受训、越受训越深”的自我强化；而推理时如果直接按阈值早退，模型在浅步上可能根本没有被训练成可用的预测器。论文的目标就是同时解决这两个问题，并把方法放大到 7.7T token。

### 2.2 现有方案为何不够

下面用“现有做法—可观察失败—根因—为什么简单补丁不够”的方式，把论文要解决的失败模式具体化。表中“证据”是论文自身的位置；场景是本文的重构。

| 现有做法 | 可观察失败 / 场景 | 根因或未解决的变量 | 为什么明显补丁不够 | 论文证据 |
|---|---|---|---|---|
| 稠密模型扩参 | 一个 4B 模型在单卡部署已经接近内存上限；扩到 8B 后权重内存和每 token 计算翻倍，服务成本上升 | 计算深度被绑定在独立层数/参数量上；增加深度必须增加权重 | 只量化或换更小模型能省内存，但会损失能力；只加层数则回到参数膨胀 | §1、Table 7、Table 8 |
| 推理时 CoT | 让模型生成更长的推理文本；上下文变长、每请求延迟上升，且 CoT 文本可能只是对既定答案的事后合理化 | 推理计算通过输出序列长度增长，而不是通过内部计算深度；文本推理与最终答案的因果耦合没有保证 | 继续加长 CoT 只把成本推向解码阶段；剪短 CoT 又会损失推理步骤 | §1、§7.2、Figure 9 |
| 小规模循环 Transformer | 已有工作（Universal Transformer、looped Transformer、recurrent depth 等）在较小规模上展示循环的潜力，但没有在 7.7T token 的预训练规模验证 | 循环模型在规模上的收益是否成立、是否会出现训练不稳定，未知 | 只把已有小模型放大，不做稳定性与门控设计，会遇到 8 步训练的损失尖峰和梯度振荡 | §1、§2、§4.3 |
| 无约束的退出门 | 退出门把概率质量推到最深层，简单 token 也不早退；或者早退后准确率明显下降 | 任务损失与退出分布相互强化；浅层没有足够的监督；门控没有对齐“继续的收益” | 强制均匀退出或固定步数能防止塌缩，但不能按输入难度分配；只加熵正则也不一定对齐实际损失改善 | §3.3、Figure 10 |
| 每个循环步各存一份 KV cache | 4 步循环的缓存是单步的 4 倍；长上下文下显存压力大 | 每个循环步的 K/V 表示不同，不能简单复用首步缓存 | 直接共享首步缓存会把 GSM8K 从 78.92 降到 18.73；共享末步/平均缓存只在解码阶段可行，预填充阶段仍需要多份 | §5.4.2、Table 14 |
| 用固定执行路径做 RL 展开 | 用 vLLM/SGLang 生成 RL rollout 时，引擎按固定路径执行，和 LoopLM 的可变深度不一致；off-policy 展开和固定 4 轮 RL 都没有超过 SFT | 服务引擎假设固定循环步；可变深度的调度/信用分配没有打通 | 把 RL 固定成 4 轮能避免 off-policy，但会失去自适应深度；继续做 off-policy 展开则训练/采样不一致 | §4.5 |

这张表里最关键的两条是“参数共享不等于计算节省”和“早退不是免费的选择”。它们决定了后文如何读主结果：Ouro 的 1.4B/2.6B 与 4B/8B 的比较，首先是**权重参数与内存**的比较，不是等 FLOPs 的比较；论文的早退实验也只报告平均退出轮数与准确率，没有报告墙钟时间或 tokens/s。

### 2.3 论文要改变什么

论文要改变三个可观察量。

第一，**固定参数预算下的能力**。目标是 1.4B LoopLM 在多数基准上达到 4B 稠密模型的可比水平，2.6B LoopLM 达到 8B 稠密模型的可比水平；成功标准是 Table 7、Table 8 的基准分数，以及同一评测管线的公平比较。论文同时强调这不是靠增加参数知识容量，而是靠更强的知识操纵。

第二，**深度分配**。目标是让退出门在 token 级选择循环步数，并让“平均退出轮数”成为可调的算力旋钮；成功标准是 Figure 5 的准确率—平均退出轮数曲线，以及 Stage II 相对 Stage I 门的提升。论文没有把“墙钟加速”作为成功标准，这一点必须记住。

第三，**部署可行性**。目标是让 4 步循环的 KV cache 在解码阶段降到单步水平（4× 内存缩减），并让模型在公开推理栈里可运行；成功标准是 Table 14 的内存与准确率、HF 检查点的可用性、vLLM 的支持记录。这里论文做到了“有公开权重和建模代码”，但公开推理实现没有实现自适应早退与 KV cache 共享（见 §7）。

一句话概括论文的因果链：**把推理深度从“独立层数”改成“共享层栈的循环次数”，并用熵正则 + 损失改善监督训练退出门，就能在固定权重内存下获得更深的内部计算；如果这种内部计算主要增强知识操纵而不是知识存储，那么 1.4B/2.6B 就可能在推理密集任务上接近更大稠密模型；代价是每 token 计算按循环次数放大、缓存按循环步数放大、早退需要额外的运行时支持。**

| 闭环环节 | 论文中的对应内容 | 证据位置 |
|---|---|---|
| 背景触发 | LLM 依赖参数规模与数据规模；CoT 把推理放到后训练/解码阶段，增加输出长度 | §1 |
| 观察到的痛点 | 4B/8B 稠密模型部署内存高；长 CoT 延迟高；小规模循环模型未证明可扩展 | §1、§2 |
| 既有方法失败模式 | 无约束退出门塌缩到最深层；每步独立 KV cache 带来 4× 内存；固定执行路径阻碍 RL | §3.3、§5.4.2、§4.5 |
| 根因/约束 | 计算深度与参数量绑定；浅层缺少监督；退出门与任务损失相互强化；服务引擎假设固定深度 | §3、§4.3、§4.5 |
| 目标问题 | 能否在 7.7T token 预训练规模上，用循环深度获得更好的参数效率、可学习深度分配与安全/忠实性？ | §1 |
| 成功标准 | 1.4B/2.6B 匹配 4B/8B 的基准；退出门在平均退出轮数—准确率上有效；KV cache 4× 缩减；公开权重可用 | Table 7、Table 8、Figure 5、Table 14 |
| 核心方案步骤 | 共享层栈循环 4 次；每步 LM 头与退出门；Stage I 熵正则；Stage II 损失改善监督；7.7T 多阶段预训练；KV cache 共享策略 | §3、§4、§5.4.2 |
| 改变的变量 | 循环步数、退出分布、每步预测、KV cache 复用方式、训练数据阶段 | Eq. (1)–(6)、Table 14 |
| 预期优化 | 固定权重内存下更高的推理能力；按 token 分配深度；解码显存下降 | §1、§3、§5.4 |
| 实测证据 | Table 7/8 的基准分数、Figure 5 的准确率—退出轮数、Table 14 的缓存准确率、Figure 6/7 的合成实验、Figure 8/9 的安全/忠实性 | §5–§7 |
| 剩余边界 | 每 token 计算不是 1.4B；主结果不等数据/等算力；早退没有墙钟；公开代码未实现自适应终止与缓存共享；安全/忠实性证据窄 | §7、§9 |

## 3. 背景与关键公式

### 3.1 循环语言模型：深度是循环次数，不是独立层数

论文先定义非循环语言模型：$F(\cdot)=\mathrm{lmhead}\circ M_L\circ\mathrm{emb}(\cdot)$，其中 $M_L$ 是 $L$ 层因果 Transformer 的复合。然后定义循环模型：

$$
F^{(t)}(\cdot)=\mathrm{lmhead}\circ\underbrace{M_L\circ M_L\circ\cdots\circ M_L}_{t\ \text{次}}\circ\mathrm{emb}(\cdot).
$$

这个式子回答的是“同一个 token 的表示如何被同一组参数反复更新”。输入是 token 序列的嵌入，输出是 next-token 分布；$M_L$ 是共享层栈，$t$ 是循环步数，$T_{\max}$ 是允许的最大步数。$t=1$ 时退化成普通 Transformer。它的直觉是：循环次数越大，计算图的深度越大，但独立参数量不随 $t$ 增长。边界是：共享的是 $M_L$ 的权重；嵌入层和语言模型头并不随循环次数复制，因此“1.4B”是权重参数量，不是每 token 的计算量。对 Ouro 1.4B，$L=24$、$t=4$，每 token 要做 96 次层评估；对 Ouro 2.6B，$L=48$、$t=4$，每 token 要做 192 次层评估。这个数会在后面的系统分析里反复出现。

在第 $t$ 个循环步，模型对每个位置 $i$ 产生一个 next-token 分布：

$$
p_\theta^{(t)}(\cdot\mid x_{1:i})=\operatorname{softmax}\big(\mathrm{lmhead}(h_i^{(t)})\big),
$$

其中 $h_i^{(t)}$ 是循环 $t$ 次后第 $i$ 个位置的最终层隐状态。对应的 token 级负对数似然和单步损失为：

$$
\ell_i^{(t)}(x)=-\log p_\theta^{(t)}(x_{i+1}\mid x_{1:i}),\qquad L^{(t)}=\mathbb{E}_{x_{1:M}}\left[\sum_{i=1}^{M-1}\ell_i^{(t)}(x)\right].
$$

这两个式子回答的是“每个循环步到底预测什么”。输入是前缀 $x_{1:i}$，输出是下一个 token 的分布；$L^{(t)}$ 是该步在序列和样本上的平均损失。直觉是：如果每个循环步都被监督，浅层隐状态也会被推向“可读的 next-token 预测器”，而不只是深层才可读；这正是早退门能工作的前提。边界是：$L^{(t)}$ 是单个循环步的损失，不是所有步的加权和；论文没有在 1.4B/2.6B 上给出“只监督最后一步”的循环模型对照，因此“全深度监督到底贡献多少”在论文里是机制解释而不是直接消融。

### 3.2 退出门与 Q-退出

退出门在每个循环步读取 $h^{(t)}$，输出一个瞬时退出概率：

$$
\lambda_t(x)=\sigma\big(\mathrm{Linear}_\phi(h^{(t)})\big)\in(0,1),\qquad S_t(x)=\prod_{j=1}^{t}\big(1-\lambda_j(x)\big),\quad S_0=1.
$$

这里 $\lambda_t$ 是“在第 $t$ 步退出”的瞬时概率，$S_t$ 是“前 $t$ 步都没有退出”的生存概率。首次在第 $t$ 步退出的分布是：

$$
p_\phi(t\mid x)=\begin{cases}\lambda_t(x)S_{t-1}(x), & t=1,\dots,T_{\max}-1,\\ S_{T_{\max}-1}(x), & t=T_{\max}.\end{cases}
$$

这个式子回答的是“如何把逐步的退出概率变成一个合法的离散分布”。输入是每一步的 $h^{(t)}$，输出是 $T_{\max}$ 个退出步上的概率质量；最后一步拿到剩余质量，所以 $\sum_t p_\phi(t\mid x)=1$。直觉是：$\lambda_t$ 越高，越可能早退；$S_{t-1}$ 保证“前面没退出”才能在第 $t$ 步退出。边界是：论文的 $p_\phi(t\mid x)$ 条件于前缀 $x_{1:i}$，是 **token 级**分布；§3 开头说“per token and per example”，但公式和推理准则只定义了 token 级退出，没有定义如何把一个样本的所有 token 聚合成一个样本级深度。读者如果按“每个样本一个深度”理解，会高估早退带来的调度简单性。

推理时的 Q-退出准则是：

$$
\mathrm{CDF}(n\mid x)=\sum_{t=1}^{n}p_\phi(t\mid x)=1-\prod_{j=1}^{n}\big(1-\lambda_j(x)\big),\qquad t_{\text{exit}}(x)=\min\{m:\mathrm{CDF}(m\mid x)\ge q\}.
$$

这个式子回答的是“给定阈值 $q$，到底在哪一步停”。输入是退出分布和阈值 $q$，输出是第一个累计概率超过 $q$ 的步；$q$ 越小越早退，$q$ 越大越接近 $T_{\max}$。直觉是：$q$ 是部署时的算力—准确率旋钮。边界是：这里选的是“用哪个 $h^{(t)}$ 读 logits”，并没有告诉运行时如何在第 $t$ 步之前停止计算；论文公开的 HF 实现与 vLLM 都是先把 $T_{\max}$ 步算完再选（见 §7）。另外，HF `config.json` 的默认 `early_exit_threshold` 是 1.0；按上面的公式，$q=1$ 只会在最后一步达到，因此默认配置等价于固定 4 步。

### 3.3 Stage I：熵正则目标

Stage I 的目标是：

$$
\mathcal{L}=\mathbb{E}_{x_{1:M}}\left[\sum_{i=1}^{M-1}\left(\sum_{t=1}^{T_{\max}}p_\phi(t\mid x_{1:i})\,\ell_i^{(t)}(x)-\beta H\big(p_\phi(\cdot\mid x_{1:i})\big)\right)\right].
$$

这个式子回答的是“怎样联合训练语言模型和退出门，同时不让门塌缩”。输入是每个循环步的损失 $\ell_i^{(t)}$ 和退出分布 $p_\phi$；输出是训练目标。第一项是“按退出分布加权的期望任务损失”，第二项是熵正则，$\beta$ 越大越鼓励分布分散。直觉是：如果没有熵项，深层损失更低，门会把质量推向深层，深层又得到更多训练，形成自我强化；熵项给分布保持探索的压力。边界是：论文明确说这一项是“期望任务损失”，**不是**把每步预测概率边缘化后的负对数似然；因此不能用“对加权 logits 做交叉熵”来代替它（公开 HF 代码的 `labels` 路径恰好做了后者，见 §7）。论文还用变分视角解释：均匀先验 $\pi_t=1/T_{\max}$ 下，KL 正则是 $-H(p_\phi)+\log T_{\max}$，与式 (4) 只差一个与参数无关的常数。这里 $\beta$ 在 Stage 1a 是 0.1，后续阶段降到 0.05（Table 1）；论文说降低 $\beta$ 一是减少任务损失与 KL 的梯度冲突，二是减少均匀先验的拉回，让模型更自由地学习深度模式。

### 3.4 Stage II：按实际损失改善训练退出门

Stage II 冻结语言模型，只训练退出门。它先用 detached 的逐步损失定义“继续的收益”：

$$
I_i^{(t)}=\max\big(0,\ L_{i,\text{stop}}^{(t-1)}-L_{i,\text{stop}}^{(t)}\big).
$$

这个式子回答的是“第 $t$ 步比第 $t-1$ 步多算一步，到底有没有降低损失”。输入是两个相邻循环步的、不回传梯度的 token 级损失；输出是非负改善量；$I$ 越大越值得继续。直觉是：如果多一步已经把损失降下来了，门应该继续；如果改善接近 0，门应该退出。边界是：$I$ 只衡量局部相邻步的损失下降，不衡量整个任务最终准确率；它也不是反事实的“如果不继续会怎样”。然后把它转成理想继续标签：

$$
w_i^{(t)}=\sigma\big(k(I_i^{(t)}-\gamma)\big),\qquad k=50.0,\ \gamma=0.005,
$$

并最小化二元交叉熵：

$$
\mathcal{L}_{\text{adaptive}}^{(t)}=-\frac{1}{M}\sum_{i=1}^{M}\Big[w_i^{(t)}\log(1-\lambda_i^{(t)})+(1-w_i^{(t)})\log\lambda_i^{(t)}\Big].
$$

这两个式子回答的是“怎样把局部损失改善翻译成门的监督信号”。输入是 $I_i^{(t)}$，输出是“继续”的目标概率 $w_i^{(t)}$ 与门控交叉熵；$k$ 控制斜率，$\gamma$ 控制阈值。直觉是：$w\approx1$ 表示继续，$w\approx0$ 表示退出；门预测的继续概率是 $1-\lambda$。论文用“underthinking”（该继续时退出）与“overthinking”（该退出时继续）解释这两个错误方向。边界是：$k=50$、$\gamma=0.005$ 是手设超参，论文没有给出敏感性分析；Stage II 的训练成本、用多少 token、是否会影响语言模型表示，也没有在正文中给出完整数字；Figure 5 只在 MMLU 上比较了 Stage I 门、Stage II 门、隐状态差阈值和固定深度。

### 3.5 scaling law：总损失与逐步损失的两个拟合

这一节对应论文 Appendix D.2（RQ2）和 D.3（RQ3）。它要回答：**LoopLM 的训练 loss 随模型规模 $N$、训练 token 数 $D$、循环步数 $T$ 怎么变化？能不能用一条平滑的幂律公式描述？** 这里的 scaling law 是**从实验数据拟合出来的经验公式**，不是物理定律；它拟合的是训练 loss，不是 benchmark accuracy。

**先分清两种 loss。** 总损失 $L_t$ 是整个训练目标：对每个 token，把各循环步的逐步损失 $L_s^{(T)}$ 按退出门分布 $q_\phi(z=T\mid x)$ 加权，再减去熵正则项；逐步损失 $L_s$ 是某个具体循环步 $T$ 的交叉熵。论文在 D.3 写的关系是：

$$
L_t=\sum_T q_\phi(z=T\mid x)L_s^{(T)}-\beta H\big(q_\phi(z\mid x)\big).
$$

这个式子回答“总损失和逐步损失是什么关系”。输入是各步损失 $L_s^{(T)}$ 与退出分布 $q_\phi$，输出是训练总损失；第一项是按门分布加权的期望任务损失，第二项是熵正则。直觉：总损失不是“每一步 loss 的平均”，而是“门愿意给哪一步多少权重”的加权结果；门越偏向深层，深层损失在总损失里的分量越大。边界：这个关系里的 $\beta$ 是熵系数；下面 scaling law 公式里的 $\beta$ 是 $D$ 项的幂指数，二者只是同名，含义不同。

| 拟合 | 因变量 | 第三个变量 | 拟合方式 | 回答的问题 | 论文报告的 $R^2$ |
|---|---|---|---|---|---|
| 总损失 scaling law | $L_t$ | $T_m$（训练最大循环步） | 全部数据一起拟合 | 训练结束时总 loss 如何随 $N$、$D$、$T_m$ 变化 | 0.9596 |
| 逐步损失 scaling law | $L_s$ | $T$（当前循环步） | 固定 $T_m=2/4/8$，分三组拟合 | 第 $T$ 步的 loss 如何随 $N$、$D$、$T$ 变化 | 0.8898 / 0.8146 / 0.795 |

**第一个拟合：总损失 scaling law。**

$$
L_t=E+\frac{A}{(N+t_1)^\alpha}+\frac{B}{(D+t_2)^\beta}+\frac{C}{(T_m+t_3)^\gamma}.
$$

它回答“训练结束时，整个模型的总 loss 是多少”。$N$ 是模型规模（参数量），$D$ 是训练 token 数，$T_m$ 是训练时的最大循环步；$E$ 是不可约损失，$A,B,C$ 是各项系数，$\alpha,\beta,\gamma$ 是幂指数，$t_1,t_2,t_3$ 是防止变量接近 0 时发散的平移量。这个形式是 Chinchilla 式 $E+A/N^\alpha+B/D^\beta$ 的扩展：多加了 $C/(T_m+t_3)^\gamma$ 这一项，用来衡量“最大循环深度”作为第三个缩放轴。直觉：$N$、$D$、$T_m$ 中任何一个变大，对应分母变大、那一项变小，所以 loss 下降；但每一项是幂律，收益递减，所以“从 1 步到 2 步”的改善可能比“从 4 步到 8 步”更明显。边界：这是在小规模扫描上拟合的曲线；$\gamma>0$ 只说明在这组数据里 loss 随 $T_m$ 下降，不保证外推到 7.7T 仍然成立。

**第二个拟合：逐步损失 scaling law。**

$$
L_s=E+\frac{A}{(N+t_1)^\alpha}+\frac{B}{(D+t_2)^\beta}+\frac{C}{(T+t_3)^\gamma}.
$$

它回答“在这个模型、这个数据量下，第 $T$ 个循环步的 loss 是多少”。它把总损失公式里的 $T_m$ 换成 $T$，把因变量换成 $L_s$；$N$、$D$ 的含义不变。为什么不能只用一个公式？因为总损失关心“训练时允许的最大步数 $T_m$”，逐步损失关心“当前第几步 $T$”。论文为了把 $T$ 单独分离出来，固定 $T_m$，分别对 $T_m=2$、$T_m=4$、$T_m=8$ 做三次逐步损失拟合；如果同时把 $T$ 和 $T_m$ 放进一个回归，二者会相关，无法判断 loss 的变化是“当前步更深”还是“训练时最大步更大”带来的。三次拟合的 $R^2$ 分别是 0.8898、0.8146、0.795；论文还报告拟合参数 $\gamma>0$，说明在这些设置里 $L_s$ 随 $T$ 增加而下降。

**实验设置。** 这些拟合不是 7.7T 主模型，而是 Appendix D 的小规模扫描：5 个模型规模 53M、134M、374M、778M、1.36B；4 个循环步 1、2、4、8；训练 20B token；在 6 个基准上评测（ARC-C、ARC-Easy、HellaSwag、LAMBADA、OpenBookQA、PIQA）。总损失用全部数据点拟合；逐步损失按 $T_m$ 分三组拟合。Figure 15 是总损失的实际/预测曲线；Figure 16–18 是 $T_m=2/4/8$ 的逐步损失曲线；Figure 20 是把逐步损失代入训练目标后的总损失预测；Figure 21–23 是留出规模/数据/循环步的泛化检查。

**$R^2$ 怎么读。** $R^2=1-\mathrm{SSE}/\mathrm{SST}$：1 表示公式解释了全部变动，0 表示和“永远猜均值”一样，负值表示比均值还差。总损失全数据 $R^2=0.9596$，说明这个三变量幂律在扫描点上拟合得很好；逐步损失 $T_m=2/4/8$ 的 $R^2$ 为 0.8898/0.8146/0.795，说明趋势能抓住，但噪声更大。为什么逐步损失更难拟合？一是逐步损失本身在不同步之间差异大，二是它受 $T_m$ 和退出门权重的影响，三是小模型/浅步的某些点会出现“$L_s$ 随 $D$ 上升”的反常现象。论文在 Figure 17/18 里把这类点当作异常点剔除；论文的解释是：当模型较小、总损失要下降时，门会把更多权重放到深层，浅层逐步损失的权重被压低，可能出现“浅层 $L_s$ 反而上升”的现象。这不是“数据越多越差”，而是总损失优化下门分布变化导致的副效应。剔除异常点会提高 $R^2$，但也意味着公式对“小模型、浅步”区域的解释力有限。

**泛化检查（Appendix E）。** 论文不只做全数据拟合，还故意留出一些点：留出 2 个模型规模，用另外 3 个规模拟合；只用前 25%/50%/75% 的数据点拟合，预测后面的数据；留出某个 $T_m$，用另外两个 $T_m$ 拟合。总损失的留出平均 $R^2$ 约为 0.95（模型规模 0.9542、最大步数 0.9581、数据 0.9385/0.9609/0.962）；逐步损失约 0.80–0.89（例如模型规模 $T_m=2$ 为 0.8815、$T_m=4$ 为 0.797，循环步 0.8118）。这说明两个幂律在**这些小规模扫描的留出点上**有一定预测力；但它不是 7.7T 的外推证明，也不是“换一个模型就一定准”的保证。

**总损失和逐步损失怎么接起来（D.3）。** 论文先用逐步损失拟合得到 $L_s$ 的预测，再用 Figure 19 学到的平均退出分布 {0.0004, 0.0855, 0.3793, 0.5348} 对各步 $L_s$ 加权，忽略熵项（作者说熵项约为总损失的 1%–5%），得到总损失预测，$R^2\approx0.961$。这个结果说明两条 scaling law 在趋势上可以互相转换；但它是近似：熵项被忽略，$q_\phi$ 被当成常数，逐步损失在早期浅步还有异常点。作者自己也把它称为 rough estimate。它不能证明训练目标的精确可分解性。

**这一节的结论与边界。** 结论：LoopLM 的训练 loss 随 $N$、$D$、$T_m$ 的变化可以用一个三变量幂律描述；$T_m$ 或 $T$ 越大，loss 越低，且收益递减；总损失比逐步损失更稳定、更好拟合。这为“循环深度是第三条缩放轴”提供了小规模的可预测性证据。边界：第一，所有拟合来自 53M–1.36B、20B token 的小规模扫描，不是 1.4B/2.6B 的 7.7T 主模型；第二，scaling law 拟合的是训练 loss，不是 benchmark accuracy，loss 更低不等于所有任务更好；第三，Appendix D.1 同时报告，在相同条件下标准 Transformer 的平均基准分数仍高于 LoopLM，差距随循环步增大、随模型规模增大而缩小；所以这里的 scaling law 不是“LoopLM 全面胜出”的证据，而是“参数轴上的 loss 可预测 + 循环深度确实改变 loss”的辅助分析；第四，逐步损失的 $R^2$ 低于总损失，且需要剔除异常点，不能把 0.96 的印象套到所有结论上。

**一个最小例子。** 设某个模型规模 $N$、数据量 $D$ 固定，只看总损失公式的第三项 $C/(T_m+t_3)^\gamma$。当 $T_m$ 从 2 增到 4，第三项下降；从 4 增到 8，第三项继续下降，但绝对下降量更小（因为 $\gamma>0$，分母越大，函数越平）。这就是“scaling law 里循环深度的收益递减”。这不是论文的某组具体数值，而是为了说明公式形状而构造的例子；论文的实际拟合系数/指数在 Appendix D，正文没有全部列出。

## 4. Ouro 方法

### 4.1 共享层栈与模型配置

Ouro 的架构有意保持简单：标准 decoder-only Transformer，MHA（多头注意力）、RoPE（旋转位置编码）、SwiGLU 前馈、49,152 词表的 SmolLM2 tokenizer，并在注意力与前馈子层前后各放一个 RMSNorm（论文称为 sandwich normalization）。1.4B 与 2.6B 的差别是层数：24 层与 48 层，隐藏维度都是 2048。两个模型都共享整个层栈，默认循环 4 次；HF 配置还显示 `total_ut_steps=4`、`early_exit_threshold=1.0`、`num_key_value_heads=16`、`head_dim=128`、`intermediate_size=5632`、`max_position_embeddings=65536`、`rope_theta=1000000`、`tie_word_embeddings=false`。

![Table 2：Ouro 1.4B 与 2.6B 的架构配置](../assets/papers/ouro/table2-model-configs-caption.png)

Table 2 是论文的配置总表：1.4B 用 24 层、2.6B 用 48 层，隐藏维度都是 2048，注意力是 MHA，FFN 是 SwiGLU，位置编码是 RoPE，词表 49,152。这里有两个读法要点。第一，Table 2 的 “Parameters” 是权重参数量；循环 4 次并不把参数量乘 4，但每 token 的层评估数是 $24\times4=96$ 与 $48\times4=192$。第二，嵌入层和语言模型头在 HF 配置中不共享（`tie_word_embeddings=false`）；论文说“weight-tied layers”，指的是被循环的 Transformer 层栈，不是 embedding 与 lm_head 的权重绑定。把这两点分开，才不会把“1.4B 参数”误读成“每 token 只算 1.4B 的计算”。

### 4.2 退出门与两阶段训练

论文把自适应深度拆成两阶段。Stage I 在预训练中联合训练退出门和语言模型，用式 (4) 的熵正则目标防止门塌缩；Stage II 冻结语言模型，只用式 (5)–(6) 的损失改善信号训练门。Stage I 的关键不是“加一个熵项”这么简单，而是它把每个循环步的损失都纳入目标：门给某一步的权重越高，该步的损失越受重视；同时熵项不允许门把所有质量放到最深层。Stage II 则改变监督来源：不再用“下一步的 token 损失”作为门的唯一信号，而是用“相邻循环步的实际损失改善”作为更接近继续/退出决策的标签。

![Figure 10：不同先验（几何先验 vs 均匀先验）下的训练损失与先验分布](../assets/papers/ouro/fig10-prior-choice-caption.png)

Figure 10 是 Appendix A 的先验选择实验：在 776M 参数、$T_{\max}=4$、20B token 的设置下，几何先验（图注用 $\eta$，正文与图例用 $\lambda$，均为 $\{0.1,\dots,0.9\}$）与均匀先验训练损失对比；右图是各先验在 4 个循环步上的概率质量。均匀先验（红线）在训练损失和稳定性上更好，几何先验越强越把质量压在浅层，减少对深层计算的信用分配。这个实验支持“均匀先验优于几何先验”的设计选择，但它是在 776M、20B token 上做的，不是 1.4B/2.6B 7.7T 训练的直接消融；论文没有给出 7.7T 主模型下不同先验的对照。

![Figure 5：四种早退策略在 MMLU 上的准确率—平均退出轮数曲线](../assets/papers/ouro/fig5-early-exit-strategies-caption.png)

Figure 5 比较固定深度、隐状态差阈值、Stage I 门（图中标为 “Ponder Gate (Untrained)”，图注写 “Ponder gate from standard pre-training”，正文称为 untrained configuration）和 Stage II 门。纵轴是 MMLU 准确率，横轴是平均退出轮数。读法是：在相同平均退出轮数下，Stage II 门最高；在平均退出轮数 2.5 时，Stage II 门约 66%，Stage I 门约 64%；隐状态差阈值接近但略低；固定深度从 1 到 4 轮单调上升但边际收益递减。这个图支持“Stage II 的损失改善监督比只靠熵正则更有用”，但它没有报告墙钟、吞吐或不同 batch 下的实际计算节省；横轴的“平均退出轮数”是模型选择的深度，不等于运行时真的只算了这么多步。公开 HF 实现和 vLLM 都先算满 4 步（见 §7），因此这张图目前只能作为**选择隐状态**的准确率—深度证据，不能作为**实际加速**证据。

### 4.3 组件级设计动机与具体问题映射

下面把 Ouro 的核心设计逐项拆开。表的用途是索引；表后的段落解释每个设计在什么场景下解决什么问题、代价是什么、证据支持到什么程度。

| 设计项 | 论文是否明确说明动机 | 目标问题 | 因果机制 | 代价/替代 | 证据状态 |
|---|---|---|---|---|---|
| 共享层栈循环 | 是（§1、§3.1） | 固定参数预算下增加深度 | 同一组权重反复更新隐状态，计算深度与参数量解耦 | 每 token 计算按循环次数放大；需要多份 KV cache | 直接支持：Table 7/8；但不等算力 |
| 每步 LM 头与全深度损失 | 是（§3.1） | 浅层没有可用的 next-token 预测 | 每个循环步都被监督，浅层状态学会可读预测 | 每步都算 lm_head；训练成本上升 | 机制解释；1.4B 上无“只监督最后一步”对照 |
| 退出门 + 熵正则 | 是（§3.3） | 门塌缩到最深层 | 熵项保持退出分布分散；均匀先验不给深度偏好 | 熵系数需调；太强会阻碍专注深层 | 支持：Figure 10（776M）；7.7T 未消融 |
| Stage II 损失改善监督 | 是（§3.4） | 门的停止决策与真实收益不对齐 | 用相邻步损失改善作 continue/exit 标签 | 只衡量局部损失，不衡量最终准确率；k/γ 手设 | 支持：Figure 5（MMLU）；无墙钟 |
| 4 个循环步 | 是（§4.3，稳定性） | 8 步训练不稳定（损失尖峰、梯度振荡） | 减少循环步、增大 batch、降低学习率 | 放弃更深循环的潜在收益；未做 8 步主模型对照 | 支持：训练稳定性描述；深度扫描 Table 10–13 |
| 2.6B 由 24→48 层 upcycling | 是（§4.3.1） | 用已有 1.4B 权重继续扩展深度 | 复制层后继续训练；共享结构缓解 upcycling 不稳定 | 不是从头训练 48 层；缺 from-scratch 对照 | 支持：Table 8；机制解释多于消融 |
| sandwich RMSNorm | 是（§4.1） | 深层循环训练不稳定 | 在注意力和 FFN 前后都归一化，稳定梯度 | 增加少量归一化开销 | 代码与论文一致；无单独消融 |
| 多阶段数据与 WSD | 是（§4.2–§4.4） | 7.7T token 的稳定预训练与能力配比 | WSD 学习率、CT annealing、LongCT、mid-training 逐步提高数据质量 | 数据配方复杂；未给出数据消融 | 支持：Table 1–6；无数据消融 |
| 解码阶段 KV cache 共享 | 是（§5.4.2） | 4× KV cache 内存 | 解码时复用末步或平均缓存；预填充不复用 | MATH-500 下降 2.0；预填充仍需 4 份；公开代码未实现 | 支持：Table 14（decode） |

**共享层栈。** 在标准 Transformer 里，想让模型更深，就要加层、加参数；在 LoopLM 里，同一组层栈被调用 4 次，权重内存不变，但每 token 的计算变多。这个设计解决的是“部署内存不够但想用更深计算”的问题，代价是计算量（以及每步的 KV cache）随循环次数增长。它不能替代“参数更多”带来的知识容量；论文后面用 Capo 实验说明，循环不增加约 2 bits/parameter 的知识容量，而是改善知识操纵。这个区分的证据主要来自小规模合成任务，不能直接推到 7.7T 模型的所有能力。

**每步 LM 头与全深度损失。** 如果只在最后一步算损失，浅层隐状态可能不会被训练成可读的预测器，早退门也就没有意义。论文在每个循环步都接语言模型头，并用退出分布加权各步损失；这样，浅层和深层都收到监督。代价是每步都要算 lm_head（词表 49,152，矩阵乘不小），训练时还要维护多步隐状态。论文没有给出“去掉浅层监督、只保留最后一步”的 1.4B 对照，因此我们只能从机制上理解这一点，不能从主表里分离出它的贡献。

**退出门与熵正则。** 如果门只按 next-token 损失训练，深层损失更低，门会越来越偏向深层；深层又因为得到更多门权重而训练得更好，形成自我强化。熵正则的作用是给退出分布保持探索，避免它在训练早期就塌缩到 $T_{\max}$。均匀先验的变分解释进一步说明：它不给任何深度结构性偏好，让输入难度而不是全局先验决定退出。代价是 $\beta$ 需要调；论文把 $\beta$ 从 0.1 降到 0.05，并说这是为了同时减少任务/正则梯度冲突和减少均匀先验的拉回。这个设计的证据是 Figure 10 的 776M 实验；它没有在 7.7T 训练上给出不同先验的对照。

**Stage II 的损失改善监督。** 熵正则只能让分布不塌缩，不能保证门的停止决策与“多算一步是否值得”一致。Stage II 用相邻步 detached 损失的改善 $I_i^{(t)}$ 作为标签，让门学习“继续的收益”；这比只靠 token 损失更接近部署时的计算分配问题。Figure 5 显示，在相同平均退出轮数下，Stage II 门比 Stage I 门高约 2 个百分点；代价是门需要额外训练，而且 $I_i^{(t)}$ 只衡量局部损失改善，不衡量最终任务准确率；$k=50$、$\gamma=0.005$ 也没有敏感性分析。Figure 19 还显示，在 MMLU 推理时学到的门分布仍强烈偏向第 4 步（约 0.5348），第 3 步约 0.3793，第 2 步约 0.0855，第 1 步约 0.0004；这说明“均匀先验”不等于“均匀使用”，早退的实际空间取决于输入分布和阈值。这也提示：如果默认 $q=1$，门只在最后一步退出，平均退出轮数就是 4。

**4 个循环步。** 论文的 Stage 1a 最初用 8 步，训练出现损失尖峰和梯度振荡，随后在 Stage 1b 降到 4 步，并把 batch 从 4M 增到 8M、学习率保持保守（Table 1、§4.3）。所以“4 步”首先是稳定性与算力的折中，不是“4 步最优”的理论结论。Table 10–13 的深度扫描显示，基础模型和 Thinking 模型在训练深度附近最好，外推到 5–8 步时多数任务下降；这支持“在训练深度附近最好”，但不支持“更多循环总是更好”。论文也没有给出 1.4B 在 8 步训练下收敛后的主结果。

**2.6B 的层复制升级。** 2.6B 不是从头训练，而是把 24 层复制到 48 层，再继续相同的 four-stage 数据流程（Figure 4）。作者说循环结构让 upcycling 更平滑，因为共享权重让层复制不会像普通 Transformer 那样引入剧烈不稳定。这个设计解决的是“如何在已有 1.4B 权重上扩展深度”的成本问题；代价是我们无法把 2.6B 的性能简单归因于“48 层架构本身”，因为它还继承了 1.4B 的预训练历史和后续数据。论文没有给出 2.6B 从随机初始化训练 48 层的对照。

**sandwich RMSNorm。** 深层循环会让梯度多次回传，训练更不稳定；在注意力和 FFN 前后都放 RMSNorm（而不是只在子层前）是作者明确提到的稳定化设计（§4.1，引用 Geiping et al.）。代码 `OuroDecoderLayer` 实现了 `input_layernorm`、`post_attention_layernorm`、`input_layernorm_2`、`post_attention_layernorm_2` 四个归一化位置。这个设计的代价是少量归一化计算；论文没有单独消融“去掉一个 norm”的效果，所以证据主要是“代码采用 + 训练稳定性观察”，不是因果隔离。

**多阶段数据与 WSD。** 7.7T token 的训练被分成 Stage 1a（8 步，3T）、Stage 1b（4 步，3T）、Stage 2（CT annealing，1.4T）、Stage 3（LongCT，20B）、Stage 4（mid-training，300B），最后还有 8.3M 样本的 SFT（Table 1–6、Figure 4）。数据从 web 为主逐步转向 math/code、长上下文、SFT 质量；这符合 WSD 学习率与数据质量提升的常见做法。代价是训练配方复杂、各阶段 token 与数据比例难以单独归因；论文没有给出数据消融，也没有在正文中给出 decontamination 的详细审计。Table 3 的 “# Tokens (B)” 与 “# Used Tokens (B)” 是数据池大小与实际使用量，不能直接相加当作训练见过的 token 数；正文说数据随机采样，因此两者不一一对应。

**解码阶段的 KV cache 共享。** 4 步循环的朴素缓存是单步的 4 倍；论文在 §5.4.2 比较了首步、末步、平均三种复用策略。首步缓存复用会让 GSM8K 从 78.92 掉到 18.73，说明首步表示不能替代后续步；末步缓存复用几乎保持 GSM8K（78.85），但 MATH-500 从 82.40 降到 80.40；平均缓存 GSM8K 78.73、MATH-500 78.52。论文据此说“最小性能损失 + 4× 内存缩减”。这个设计解决的是解码阶段的显存问题；边界是预填充阶段不能共享（论文说复用会让 GSM8K 掉超过 10 分），所以它不降低预填充峰值内存；公开 HF 代码也没有实现这个共享策略（见 §7）。

### 4.4 训练流程、数据与稳定性

![Figure 4：Ouro 的端到端训练流程——共享 warmup、Stable Training、1.4B 保留路径与 2.6B upcycle 路径、四个共享阶段与 Reasoning SFT](../assets/papers/ouro/fig4-training-pipeline-caption.png)

Figure 4 把 7.7T token 的训练流程画成一条分叉管线：共享 warmup → Stable Training → 1.4B 路径保留 24 层 / 2.6B 路径把 24 层 upcycle 到 48 层 → CT Annealing → LongCT → Mid-Training → Reasoning SFT。读图时要注意：1.4B 和 2.6B 共享前面的 warmup/Stable Training，然后在 Stage 1b 分叉；两条路径都继续走 CT/长上下文/mid-training。论文说“In total 7.7T tokens are used to train the base models Ouro-1.4B and Ouro-2.6B.”（§4，Figure 4 附近）。按 Table 1，Stage 1a 3T + Stage 1b 3T + Stage 2 1.4T + Stage 3 20B + Stage 4 300B ≈ 7.72T；这个数对应每个基模型的累计 token 量，而不是两个模型 token 相加。训练稳定性方面的调整包括：8→4 循环步、batch 4M→8M、$\beta$ 0.1→0.05、保守学习率、序列长度 4K→16K→64K→32K（Table 1、§4.3）。论文明确说没有做 exhaustive LR sweep，而是选择保守速率优先稳定；这解释了为什么 4 步而不是更多步。

![Table 1：Ouro 1.4B/2.6B 的训练配方](../assets/papers/ouro/table1-training-recipe-caption.png)

Table 1 是训练配方的核心表：Stage 1a/1b 都是 3T token，学习率 $3.0\times10^{-4}$、constant；Stage 2 1.4T、$3.0\times10^{-5}$、cosine；Stage 3 20B、$3.0\times10^{-5}$、constant；Stage 4 300B、$1.0\times10^{-5}$、cosine；循环步从 Stage 1a 的 8 降到 Stage 1b 的 4；$\beta$ 从 0.1 降到 0.05；RoPE base 从 10K 升到 40K/1M。数据重点从 web 高比例逐步转向 math/code、long-context、SFT-quality。这个表的读法是“阶段—数据质量—学习率—序列长度—循环步”的联合配方，不是单变量消融；不能把 1.4B 的能力提升归因于某一个阶段。

![Table 3：各训练阶段的数据源、数据池 token 数与实际使用 token 数](../assets/papers/ouro/table3-corpus-statistics-caption.png)

Table 3 列出数据源与各阶段 token 数：Nemotron-CC 6,386B（使用 4,404B）、MAP-CC 800B（780B）、Ultra-FineWeb-zh 120B、OpenCoder-pretrain 450B、MegaMath-web 247B（246B）、MegaMath-high-quality 64B、Nemotron-CC-Math-v1 210B、Nemotron-Code 53B、Nemotron-SFT-Code 48B、Nemotron-SFT-General 87B、OpenCoder-Annealing 7B、ProLong-64K 20B、Mid-training SFT Mix 182B（使用 90B）。注意“# Tokens”与“# Used Tokens”是数据池大小与使用量；Table 4/5 的百分比是各阶段配方，不是全训练总量。

![Table 4：Stage 1（Stable Training I & II）数据配方](../assets/papers/ouro/table4-stage1-data-composition-caption.png)

Table 4 给出 Stage 1 的 6T token 数据配方：Nemotron-CC 73.4%、MAP-CC 13.0%、Ultra-FineWeb-zh 2.0%、OpenCoder-pretrain 7.5%、MegaMath-web 4.1%。Stage 1 以 web 为主，加入中文与代码/数学数据；论文说从 Stage 2 起移除中文，因为 tokenizer 没有中文词表，中文会被切成多个 byte-level 子词（§4.2）。

![Table 5：Stage 2（CT Annealing）数据配方](../assets/papers/ouro/table5-stage2-data-composition-caption.png)

Table 5 是 1.4T token 的 CT Annealing 配方：Nemotron-CC-high-quality 66.5%、Nemotron-CC-Math-v1 15.0%、MegaMath-high-quality 4.6%、OpenCoder-Annealing 0.5%、Nemotron-Code 3.8%、Nemotron-SFT-Code 3.4%、Nemotron-SFT-General 6.2%。这个阶段提高 math/code/高质量 web 比例，对应学习率退火。

![Table 6：SFT 数据配方——Math、Code、Science、Chat 四类与 8.3M 样本构成](../assets/papers/ouro/table6-sft-data-composition-caption.png)

Table 6 是 SFT 数据：8.3M 样本，Math 3.5M、Code 3.2M、Science 808K、Chat 767K；来源包括 OpenThoughts3、AceReason-1.1-SFT、OpenCodeReasoning、Llama-Nemotron-Post-Training-Dataset、OO1-Chat-747K、DeepWriting-20K。论文说 SFT 用 2 epochs、最大 32K 序列、Adam、学习率 $2\times10^{-5}$、cosine；训练中断后从最后检查点恢复，学习率接近原 cosine 计划（脚注 2）。这些细节对复现重要，但论文没有给出 SFT 后各任务的完整消融。

### 4.5 深度外推、安全与忠实性设计

训练时 $T_{\max}=4$，但论文在推理时把循环步扫到 1–8。Table 10/11 是基础模型的深度扫描，Table 12/13 是 Thinking 模型的深度扫描。基础模型在 $T=4$ 附近最好，5–8 步外推多数任务下降；Thinking 模型的峰值在 $T=3$–5 之间，2.6B 略早（$T=3$–4），1.4B 略晚（$T=4$–5）。论文的解释是：模型在训练深度附近最佳，外推会退化；但安全在 5–8 步外推时反而改善（Figure 8），这说明“任务准确率”和“安全行为”不是同一条深度曲线。这个现象值得注意，但论文没有给出“安全改善是否以拒答/保守化为代价”的效用评估。

忠实性方面，论文把 LoopLM 的潜在轨迹 $h^{(1)}\to h^{(2)}\to\cdots\to h^{(T)}$ 当作推理基质，而不是把中间文本当作机制。它在 Quora Question Pairs 上训练线性探针，检查：(i) 在每个循环步内部，答案是否能被本步的隐状态预测；(ii) 前一步的隐状态是否不能可靠预测下一步的答案；(iii) 相邻步的答案是否变化。Figure 9 左图显示，Ouro 在第 $i$ 步内部（例如第 24 层附近）能较好预测第 $i$ 步答案，但在前一步边界（第 $24(i-1)$ 层）不能可靠预测第 $i$ 步答案；Figure 9 右图的一致性矩阵显示 $A[2,4]=361$（1000 对中只有 361 对一致，即 36.1%）、$A[2,3]=551$（55.1%），而 $i\ge4$ 后相邻步一致性接近 1000。论文认为这支持“潜在轨迹在真正更新答案、不是事后合理化”。这个证据是观察性的：作者明确说不能操纵潜在推理过程，只能用探针和一致性作代理；它没有做反事实干预，也没有把 Qwen3-4B-Thinking 的完整 CoT 轨迹与 Ouro 的 4 步潜在轨迹做对称比较。读者应把它读成“在 Quora 二分类上，Ouro 的循环步之间确实有状态变化，且状态变化与答案变化同步”，而不是“已证明 LoopLM 的推理比 CoT 更忠实”。

### 4.6 容易混淆的点

1. **一次循环不是一层。** 对 Ouro 1.4B，一次循环是 24 层；4 次循环是 96 层评估。Table 2 的 “Layers 24/48” 是共享层栈的层数，不是总层数。
2. **1.4B 是权重参数，不是每 token 计算量。** 循环 4 次后，每 token 的计算量接近 4 倍共享栈；不能把 1.4B 与 4B 稠密模型的比较直接读成“4 倍计算效率”。
3. **$T_{\max}=4$ 与推理时的 $T=5$–8 不是同一件事。** 后者是外推；论文的 Table 10–13 显示外推多数任务下降。
4. **“per token”不是“per example”。** 式 (3)/(4) 的退出分布条件于 $x_{1:i}$，是 token 级；样本级深度需要额外的聚合/调度，论文没有定义。
5. **早退不等于少算。** 论文的早退实验用“平均退出轮数”作为计算代理；公开 HF/vLLM 实现先算满 4 步再选隐状态。要看实际加速，需要运行时支持按步提前终止；论文没有给出墙钟数据。
6. **KV cache 共享不等于权重共享。** Table 14 的 4× 内存缩减是缓存从 4 份降到 1 份；权重一直是 1 份。预填充阶段仍然需要 4 份缓存。
7. **“均匀先验”不等于“均匀退出”。** Figure 19 的推理分布仍强烈偏向第 4 步；先验是训练正则，不是部署分布。
8. **Table 18 的模型规模标签与 D.1 不一致。** D.1/Figure 13–14 的模型规模是 53M、134M、374M、778M、1.36B；Table 18 写 170M、340M、680M、1.3B。论文没有解释这两个尺度的对应关系；引用时不要把 Table 18 的 170M 直接等同于 D.1 的 53M 或其他标签。

### 4.7 论文 §7.3 的自投机设想：只作 Topic 关联

论文 §7.3 在“More Discussion”里提出一个部署设想：把循环步 $s$ 的读出 $\mathrm{Text}(R_s)$ 当作草稿（proposal），把循环步 $T$ 的读出 $\mathrm{Text}(R_T)$ 当作验证器（verifier），在同一个共享参数模型内完成 draft–verify，而不训练外部草稿模型。作者还说，因为草稿和验证共享到第 $s$ 步的隐状态与 KV 状态，可以复用激活/缓存，降低验证开销；同一套分解还可以在草稿进入用户之前插入安全筛查，或在延迟受限时选择中间深度做 anytime prediction。

这段话是**设计假设**，不是实验结果：论文没有给出草稿长度、接受/拒绝规则、tree 或 sequence 的草稿结构、平均接受 token 数、tokens/s、延迟或安全筛查的误报/漏报；公开 HF/vLLM 实现也没有实现 draft–verify 路径。它和投机解码（speculative decoding）的通用“草稿—验证”合同确实有概念交集，但 Ouro 这篇论文的核心贡献是 LoopLM 的预训练、自适应深度与参数效率，不是投机解码算法。因此本文把 Ouro 留在 `02_model_systems/loop_transformers`，只在 `topics/looped-models-and-speculative-decoding.md` 里把这条设想与投机解码领域关联；后续 Floodgates 等工作把“浅循环一次读出多个未来 token”做成了可测量的方法，那属于同域的后续精读，而不是本文的实验结论。本文不把 Ouro 登记为 `speculative_decoding` 领域的 Paper，也不在 `speculative_decoding` 下复制它的分析或资产。

## 5. 实验与证据

### 5.1 实验设置与比较口径

基础模型的评测用 `lm-eval-harness` 与 `evalplus`：MMLU 用 logprobs 5-shot，MMLU-Pro 用 strict match 5-shot CoT，BBH 用 strict match 3-shot CoT，ARC-C 用 logprobs 25-shot，HellaSwag 用 logprobs 10-shot，Winogrande 用 logprobs 5-shot，GSM8K 用 strict match 3-shot CoT，MATH500 用 strict match 5-shot CoT，代码任务用 pass@1。推理模型（Ouro-Thinking）用 in-house harness 与 LLM-as-judge，温度 1.0、top_p 0.7；AIME 2024/2025 各 30 题，报告 pass@1 与 pass@10。比较基线包括 Qwen2.5、Qwen3、Gemma3、Llama3.1/3.2 的 base 模型，以及 Qwen3-1.7B/4B/8B、DeepSeek-Distill-Qwen-1.5B/7B 的推理模型。

![Table 16：基础模型的评测设置、基准来源与框架](../assets/papers/ouro/table16-base-eval-settings-caption.png)

Table 16 是基础模型的评测设置。读这张表时要注意“shot 数”和“评分方式”并不统一：MMLU/ARC-C/HellaSwag/Winogrande 用 logprobs，MMLU-Pro/BBH/GSM8K/MATH500 用 strict match 或 CoT；代码任务用 pass@1。不同基准的分数不能简单平均成一个“能力分数”；论文的“平均”是按各自基准口径汇总的。

![Table 17：Ouro-Thinking 推理模型的评测协议](../assets/papers/ouro/table17-thinking-eval-settings-caption.png)

Table 17 是推理模型的协议：所有推理基准都用 in-house harness 与 LLM-as-judge，解码温度 1.0、top_p 0.7。它没有给出 judge 模型版本、评分 rubric 的逐项细节、重复采样次数或置信区间；AIME 只有 30 题，pass@1 的几点差异可能落在采样噪声里。这不是说数字不可信，而是说不要把 Table 9 的 1–3 分差异当成精确的能力排序。

比较口径还有一个关键点：**训练数据量不匹配**。Table 7/8 的 `# Tokens` 列显示，Qwen3-4B/8B 用 36T token，Qwen2.5-3B/7B 用 18T，Gemma3-4B 用 4T、Gemma3-12B 用 12T，Llama3.2-3B 用 9T，Llama3.1-8B 用 15T，而 Ouro 用 7.7T。所以 Table 7/8 不是“同等数据、同等算力”的受控比较；它更接近“在各自公开配方下的可用模型对比”。这既让 Ouro 的 7.7T 数据效率显得突出，也让“1.4B 匹配 4B”不能直接外推成“任何 4B 模型都能被 1.4B LoopLM 替代”。

### 5.2 基础模型主结果

![Table 7：Ouro 1.4B 与 1–4B 参数基线在 12 个基准上的比较](../assets/papers/ouro/table7-1-4b-baseline-comparison-caption.png)

Table 7 是 1.4B 的主表。逐项对 Qwen3-4B 看：Ouro 1.4B 更高的是 BBH（71.02 vs 70.95）、Winogrande（72.30 vs 71.19）、GSM8K（78.92 vs 72.86）、MATH500（82.40 vs 59.60），共 4 项；更低的是 MMLU（67.35 vs 73.19）、MMLU-Pro（48.62 vs 51.40）、ARC-C（60.92 vs 63.65）、HellaSwag（74.29 vs 75.66）、HumanEval（74.40 vs 77.40）、HumanEval+（67.40 vs 70.70）、MBPP（73.00 vs 78.80）、MBPP+（62.70 vs 65.90），共 8 项。对 Gemma3-4B 则是 10 胜 1 平 1 负（HellaSwag 略低，ARC-C 持平）。因此，“1.4B 与 4B 可比”取决于用哪个 4B 基线：对 Qwen3-4B 是推理密集任务更好、通用知识/代码任务更弱；对 Gemma3-4B 是多数基准更好。论文摘要的 “match 4B ... on most benchmarks” 更接近对 Gemma3-4B 的描述，而不是对 Qwen3-4B 的 12 项胜负统计。

![Table 8：Ouro 2.6B 与 3–12B 参数基线在 12 个基准上的比较](../assets/papers/ouro/table8-2-6b-baseline-comparison-caption.png)

Table 8 是 2.6B 的主表。对 Qwen3-8B：Ouro 2.6B 更高的是 MMLU-Pro（55.73 vs 53.72）、BBH（80.46 vs 77.65）、ARC-C（66.40 vs 66.10）、HellaSwag（79.69 vs 79.60）、MATH500（90.85 vs 62.30）、MBPP（80.40 vs 79.00），共 6 项；更低的是 MMLU（74.60 vs 76.63）、Winogrande（75.85 vs 76.80）、GSM8K（81.58 vs 83.09）、HumanEval（78.70 vs 84.80）、HumanEval+（70.70 vs 75.30）、MBPP+（66.60 vs 67.90），共 6 项。对 Qwen3-4B 是 11 胜 1 平 0 负（HumanEval+ 持平）；对 Gemma3-12B 是 9 胜 3 负（ARC-C、HellaSwag、Winogrande 更低）。所以“2.6B 匹配或超过 8B/12B”同样取决于基线与基准：对 Qwen3-8B 是一半一半，对 Gemma3-12B 是多数更好。论文正文强调的“推理密集基准超过 8B Qwen3”（MMLU-Pro、BBH、MATH500）是准确的，但不能扩展成“所有基准都超过”。

![Figure 1：Ouro 的参数共享循环架构与 1.4B/2.6B 的雷达图对比](../assets/papers/ouro/fig1-ouro-performance-overview-caption.png)

Figure 1 把架构与雷达图放在一起：左边是参数共享的循环层栈，右边是 Ouro 1.4B 与 2.6B 对各自基线的雷达图。这张图适合看“形状”而不是精确数值：Ouro 在 BBH、GSM8K、MATH500、Winogrande 等推理/多步任务上外圈更突出，在代码与部分通用知识任务上并不总是外圈。Figure 1 的 caption 说“comparable to or exceeding much larger baselines”，这是对整体形状的概括；具体胜负仍要看 Table 7/8。

### 5.3 推理模型主结果

![Table 9：Ouro-Thinking 与 Qwen3、DeepSeek-Distill 在数学/科学推理基准上的比较](../assets/papers/ouro/table9-reasoning-benchmarks-caption.png)

Table 9 是 Thinking 模型的主表。Ouro-1.4B-Thinking 的 AIME24 为 65.0（Qwen3-4B 61.3）、AIME25 为 46.3（Qwen3-4B 51.3）、OlympiadBench 71.6（73.2）、BeyondAIME 34.0（31.0）、HLE 5.21（5.21）、SuperGPQA 47.4（51.9）、GPQA 45.5（54.5）；它对 Qwen3-1.7B 与 DeepSeek-Distill-Qwen-1.5B 多数更好，但对 Qwen3-4B 是互有胜负。Ouro-2.6B-Thinking 的 AIME24 64.7、AIME25 50.3、OlympiadBench 76.4、BeyondAIME 39.0、HLE 5.58、SuperGPQA 53.7、GPQA 52.7；对比 Qwen3-8B（73.0、66.7、75.3、38.0、2.22、48.0、59.1），它在 OlympiadBench、BeyondAIME、HLE、SuperGPQA 上更高或接近，但在 AIME24/25 与 GPQA 上明显更低。Figure 2 的 caption 说“matches or exceeds 8B models across multiple math and science datasets”，这里的 “multiple” 是准确的；它没有说“所有 AIME 都超过 8B”。

![Figure 2：Ouro-Thinking 在 AIME24/25、OlympiadBench、BeyondAIME、HLE、SuperGPQA、GPQA 上的分数](../assets/papers/ouro/fig2-reasoning-benchmarks-caption.png)

Figure 2 是 Table 9 的可视化。读图时注意：AIME24/25 同时画了 pass@1 与 pass@10，其余基准是单点分数；Ouro 的 2.6B 在 OlympiadBench/BeyondAIME/SuperGPQA 上靠前，在 AIME 上不如 Qwen3-8B。这个结果支持“LoopLM 的推理模型在部分数学/科学基准上有竞争力”，但不支持“全面超过 8B”。另外，Table 9 没有给出多次采样、种子或置信区间；AIME 只有 30 题，读者应把 1–5 分差异视为需要重复实验确认的量级。

### 5.4 循环深度的缩放与外推

![Table 10：Ouro 1.4B 基础模型在 T=1..8 的输出](../assets/papers/ouro/table10-1-4b-depth-sweep-caption.png)

Table 10 是 Ouro 1.4B 基础模型的深度扫描。T=1 时各基准明显低（MMLU 41.21、GSM8K 2.05 等），T=2/3/4 逐步上升，T=4 达到或接近峰值；T=5–8 是训练深度之外的外推，多数任务比 T=4 下降（例如 ARC-C 60.92→58.19、MMLU 67.45→64.49、Winogrande 72.30→69.30）。这个结果支持“迭代计算在训练深度内有效”，但不支持“循环越多越好”。

![Table 11：Ouro 2.6B 基础模型在 T=1..8 的输出](../assets/papers/ouro/table11-2-6b-depth-sweep-caption.png)

Table 11 是 2.6B 的深度扫描。2.6B 在 T=3 或 T=4 达到峰值（例如 ARC-C T=4 66.38、MMLU T=4 74.60、Winogrande T=4 75.53），T=5–8 变化较小但总体不如 T=4 稳定；MMLU 从 74.60 降到 T=8 的 72.24。论文说“strongest around the trained depth”，这与表格一致。

![Table 12：Ouro-1.4B-Thinking 在 T=1..8 的推理基准分数](../assets/papers/ouro/table12-1-4b-thinking-depth-caption.png)

Table 12 是 1.4B Thinking 的深度扫描。T=1 几乎为零（OlympiadBench 2.22、AIME24 0.00），T=2 大幅上升，T=4/T=5 达到峰值（OlympiadBench 71.55/72.30、SuperGPQA 47.37/48.73、AIME24 65.00/60.67、AIME25 46.30/47.00）；T=6–8 下降。这个表说明 Thinking 模型的推理几乎完全依赖迭代计算，而不是单步前向；但峰值并不严格在 T=4，说明长度不同的解码任务对深度的需求不完全一致。

![Table 13：Ouro-2.6B-Thinking 在 T=1..8 的推理基准分数](../assets/papers/ouro/table13-2-6b-thinking-depth-caption.png)

Table 13 是 2.6B Thinking 的深度扫描。峰值在 T=3 或 T=4：OlympiadBench 75.56/76.44、SuperGPQA 56.70/53.68、AIME24 70.33/64.70、AIME25 50.67/50.30；T=5 之后下降，T=8 的 OlympiadBench 只有 39.26。这与 1.4B 的“T=4/5 峰值”略有不同，提示“训练深度 4”不是所有任务、所有模型尺寸的严格最优点。

### 5.5 早退与自适应计算：证据与计算含义

Figure 5 的准确率—退出轮数曲线已经在 §4.2 讨论；这里补充两个关键判断。第一，Figure 5 的横轴是“平均退出轮数”，不是墙钟时间或 FLOPs；它衡量的是模型选择/使用哪个隐状态，而不是运行时真的少算了多少层。第二，公开 HF 实现与 vLLM 都先把 4 步算完再选隐状态（见 §7），所以论文的早退曲线目前没有对应的运行时加速证据。

![Figure 19：T_m=4 时 MMLU 推理上学到的退出门分布](../assets/papers/ouro/fig19-ponder-weights-caption.png)

Figure 19 显示 $T_m=4$ 时 MMLU 推理上的平均退出分布：约 0.0004（第 1 步）、0.0855（第 2 步）、0.3793（第 3 步）、0.5348（第 4 步）。也就是说，尽管训练用了均匀先验，推理时学到的门仍把一半以上质量放在第 4 步；第 1 步几乎不用。这个结果有两个含义：第一，“均匀先验”不是“均匀使用”，门仍然偏好深层；第二，如果部署阈值 $q$ 接近 1（HF 默认 1.0），平均退出轮数会接近 4，实际计算节省有限。Figure 19 的分布也提醒读者：早退的收益取决于输入分布和阈值，而不是门存在本身。

### 5.6 KV cache 共享

![Table 14：四种 KV cache 策略的 GSM8K/MATH-500 准确率与内存缩减](../assets/papers/ouro/table14-kv-cache-sharing-caption.png)

Table 14 是 KV cache 共享的受控比较。Full（4× cache）为 GSM8K 78.92 / MATH-500 82.40；First-step only 为 18.73 / 8.43（灾难性下降）；Last-step only 为 78.85 / 80.40；Averaged 为 78.73 / 78.52；后三种的内存缩减都是 4.00×。论文的结论是“Last-step 与 Averaged 达到最小性能损失并减少 4× 内存”。按数字看，Last-step 的 GSM8K 只掉 0.07，但 MATH-500 掉 2.00；Averaged 的 GSM8K 掉 0.19、MATH-500 掉 3.88。这个“最小”是相对首步复用的灾难性下降而言，不是“所有任务都无损”。此外，论文明确说预填充阶段四个循环步各需要自己的缓存，复用会让 GSM8K 掉超过 10 分；所以 4× 缩减只适用于解码阶段，不降低预填充的峰值缓存。公开 HF 模型代码仍然按 `current_ut * num_hidden_layers + layer_idx` 分配 4 份缓存，没有实现 Table 14 的共享策略（见 §7）。

**论文的设计思路：有，但只到“策略假设”层。** 论文先把问题拆成两半：prefill（处理 prompt）阶段四个循环步需要各自的 K/V，因为每一步的表示不能被前一步近似，复用会让 GSM8K 掉超过 10 分；decode（逐 token 生成）阶段则“变得可行”，于是提出三个候选策略：只保留第 1 步缓存、只保留第 4 步缓存、保留四步平均缓存。这个思路的假设是：浅层 K/V 不足以替代深层，但末步/平均 K/V 可能足以支持 decode；Table 14 用 GSM8K/MATH-500 准确率检验这个假设。它没有从理论上证明“末步最有信息”，也没有给出“平均”为什么可行；它是先提出候选策略，再用两个 benchmark 做可行性消融。论文这一段的标题是“We investigate strategies to reduce this overhead”，不是“we propose an algorithm”；全文没有 KV cache 共享的算法框、伪代码或附录推导。

**论文没有给出的 infra 细节。** 至少缺以下几层：

1. **写什么、读什么。** last-step only 具体是“所有循环步都读第 4 步缓存，只有第 4 步写入”，还是“第 4 步只读自己的缓存，前面循环步仍用各自缓存（那就不算共享）”？论文的 bullet 只有一句 “Only maintain KV cache from the final (4th) recurrent step”，没有给出 attention 的读写规则。averaged 也没有说明平均是逐元素平均、按循环步加权、按层/头/位置分别平均，还是递归更新。
2. **当前 token 的临时计算。** 对一个新的解码 token，前 3 个循环步仍需计算自己的 Q/K/V 才能得到第 4 步的隐藏状态；这些 K/V 是只用于当前 token 的临时张量，还是也写入缓存？如果只写第 4 步，前 3 步的 K/V 在生成过程中被丢弃；如果保留，内存就不是 1×。论文没有说明。
3. **prefill/decode 生命周期。** prefill 阶段四个循环步都要算；如果要得到末步共享的 decode 缓存，prefill 结束后可以丢弃前 3 份，只保留末步 1 份。这样峰值内存仍是 4×，持久 decode 内存是 1×。论文只说 prefill 不能共享，没有说 prefill 后如何丢弃/保留，也没有测“峰值 vs 持久”的区别。
4. **存储与调度。** 没有 paged attention 的 block table 设计、continuous batching 的请求间隔离、prefix caching、eviction/offload、batch 内不同序列长度、copy-on-write 等。per-loop cache 需要 4 份 block 或一个更大的 cache 维度；last-step/averaged 可以把持久 cache 降到 1 份，但 attention kernel 仍要对每个 token 跑 4 次循环，K/V 的读写路径需要改。
5. **与早退/可变深度的交互。** 论文的 decode 共享是在“固定跑满 4 步”的假设下测的；如果运行时按 per-token 早退在第 2 步停止，它是否还要写第 4 步缓存？如果没写，后续 token 的共享缓存从哪里来？HF 的实现是跑满 4 步再选，所以能写末步缓存；真正的可变深度调度会破坏这个前提。论文没有讨论。
6. **吞吐/延迟与数值。** Table 14 只有 GSM8K/MATH-500 准确率和“Memory Reduction 4×”，没有 tokens/s、首 token 延迟、batch 影响、显存带宽、数值误差分布。共享 cache 省的是容量，不是每 token 的 4 次循环计算；如果服务是计算/带宽瓶颈，4× cache 缩减不一定带来 4× 吞吐。训练时每步用自己的 K/V，推理时用末步/平均 K/V，存在 train–inference 分布差异；论文只报了两个 benchmark 的最终分数，没有分析差异随上下文长度/循环步的变化。
7. **公开实现。** HF `modeling_ouro.py` 与 vLLM v0.26.0 仍按 `num_hidden_layers * total_ut_steps` 分配 4 份缓存（§7.2）；论文没有发布 last-step/averaged 的推理代码。因此 Table 14 是离线准确率 + 缓存因子的实验，不是已经进入公开推理栈的 infra 功能。

**“平均 cache”怎么理解？** 对同一个 token、同一层、同一个 head，四个循环步分别产生 $K^{(1)},\dots,K^{(4)}$ 和 $V^{(1)},\dots,V^{(4)}$；最自然的“平均”是沿循环步维度做逐元素算术平均：$\bar K=\frac{1}{4}\sum_{t=1}^4 K^{(t)}$，$\bar V=\frac{1}{4}\sum_{t=1}^4 V^{(t)}$。这样每个 token/层/头只存一份 $\bar K,\bar V$，持久 cache 从 4 份降到 1 份；当前 token 仍要算 4 份 K/V 再归约，前 3 份可以丢弃。另一种可能是按退出分布 $q_\phi(t\mid x)$ 加权平均，或先平均四个循环步的 hidden state 再投影，或直接平均四个循环步的 attention 输出；这三者与“平均 K/V 张量”不是一回事。论文没有给出公式/伪代码，所以不能确认它用的是哪一种；也不能把 “averaged” 直接等同于“把四个 loop 的 attention 输出平均”。数学上，softmax 是非线性的：先把 K 平均再做 softmax，不等于先做四次 softmax 再平均输出；平均 K/V 只是一个共享 K/V 的近似。Table 14 中 last-step 在 MATH-500 上比 averaged 高 1.88，提示把末步和浅层平均会稀释末步表示，但论文没有做机制分析。

**按论文描述重建的策略对照（评审推断，不是论文原表）：**

| 策略 | 持久 cache | 过去 token 由谁读 | 当前 token 写什么 | prefill | GSM8K / MATH-500 | 主要 infra 代价 |
|---|---|---|---|---|---|---|
| Full | 4 份 | 第 t 步读第 t 份 | 4 份都写 | 4 份都算 | 78.92 / 82.40 | 4× 缓存 |
| First-step | 1 份 | 所有步读第 1 份 | 第 1 份 | 至少 4 份（为算末步） | 18.73 / 8.43 | 最简单，但不可用 |
| Last-step | 1 份 | 所有步读第 4 份 | 第 4 份 | 4 份都算，之后可丢前 3 份 | 78.85 / 80.40 | 需要改 attention 读写；train–inference 差异 |
| Averaged | 1 份 | 所有步读平均份 | 平均份 | 4 份都算，之后可丢前 3 份 | 78.73 / 78.52 | 需要平均定义/归约 kernel；额外临时计算 |

上表的“读写规则/prefill 后丢弃”是本文按 last-step/averaged 的字面含义重建的，论文没有给出这些细节；Table 14 只给了准确率和内存因子。

**结论：** 论文对 KV cache 共享有**问题分解 + 策略假设 + 小规模消融**，但没有完整的算法/系统设计，也不是 infra 级实现。它证明了“在 decode 阶段，末步/平均 cache 可以在两个 benchmark 上保持接近的准确率并省 4× 持久缓存”，但没有证明“服务系统已经能这样部署”。要把它变成 infra 设计，至少需要给出读写规则、averaged 定义、prefill/decode 生命周期、allocator/paged attention/batching/prefix caching 的集成、与 early exit/投机解码的交互，以及吞吐/延迟/数值误差测量。末步缓存与 Floodgates 的 deep prefix cache 是同一个对象，这为“浅循环草稿读末步缓存”提供了接口，但 Ouro 本身还没有做这一步（见 Topic）。

### 5.7 参数知识容量与知识操纵

![Figure 6：左图 Capo 的知识容量（bits/parameter），右图 Mano 的知识操纵准确率](../assets/papers/ouro/fig6-knowledge-capacity-mano-caption.png)

Figure 6 左图是 Capo 的 bits of knowledge vs 参数数量：looped 与 non-looped 模型大致落在同一条“约 2 bits/parameter”线附近，说明在同等参数量下，循环没有显著增加参数知识容量。右图是 Mano 的准确率表：Base（2⊗1）21.5/8.4/7.5 vs Loop（2⊗6）98.1/96.3/78.0；Base（3⊗1）75.4/29.8/11.0 vs Loop（3⊗4）97.9/95.8/92.2；Base（6⊗1）84.7/59.5/20.0 vs Loop（6⊗2）93.4/88.5/35.1（三列是 L=10/16/24）。同参数下 looped 更好；同 FLOP 的 Base（12⊗1）在 L=10/16/24 为 93.6/94.4/34.8，looped 在 L=10/16 更高、L=24 时 6 层 loop 只有 35.1、接近但略高于 34.8。论文据此说 looped 对知识操纵有更好的归纳偏置，但并不总是超过同 FLOP 基线。这个实验是小规模合成任务（约 1M–40M 参数、1024 隐维、2/3/6 层），不能直接等同于 1.4B/2.6B 在 7.7T 数据上的能力来源。

![Figure 7：多跳问答的样本效率与训练步数曲线](../assets/papers/ouro/fig7-multihop-sample-efficiency-caption.png)

Figure 7 左图显示循环更多的模型在相同训练 token 预算下需要更少的唯一训练样本就能达到较高准确率；右图显示在 15%（120,000 条）唯一 QA 对上训练 20,000 步时，loop 2/4 比 loop 1 学得更快。这个实验支持“循环改善知识操纵的样本效率”，但同样是 6 层、1024 隐维的合成多跳任务，不是自然语言大模型。

![Figure 11：更多唯一 QA 对（100k/140k）下的多跳学习曲线](../assets/papers/ouro/fig11-multihop-extra-1-caption.png)

Figure 11 是 Appendix B.3.1 的补充：在 100,000 与 140,000 条唯一 QA 对上继续训练，looped 模型仍比 non-looped 更快、更好。它补强了 Figure 7 的趋势，但仍属于同一合成任务。

![Figure 12：与 iso-FLOP（24 层）基线比较的多跳学习曲线](../assets/papers/ouro/fig12-multihop-isoflop-caption.png)

Figure 12 加入 24 层、同等 FLOPs 的基线：loop 4 的曲线与 iso-FLOP 基线接近，loop 2 在 N=1e5 时较弱，但在更多数据时反超；论文脚注承认 1.2×10^5 时 iso-FLOP 基线没有显著更好，可能是随机性或超参不足。这个图说明“循环 vs 更深”不是简单的单调关系；在合成多跳任务上，循环的样本效率优势比“同 FLOP 下绝对更高”更稳。

![Table 15：MMLU 57 个子类在 Loop 1–4 上的准确率与相对提升](../assets/papers/ouro/table15-mmlu-categories-caption.png)

Table 15 是 MMLU 57 个子类的深度分析。提升最大的类别包括 Elementary Mathematics（+155.6%）、Formal Logic（+143.3%）、Logical Fallacies（+127.8%）、High School Statistics（+126.9%）；提升最小的是 Moral Scenarios（+7.8%）、Global Facts（+8.3%）、Virology（+13.7%）、Anatomy（+21.4%）。这个对比与“循环增强逻辑/数学推理、而不是增加事实记忆”的假设一致，也呼应 Figure 6 的合成结果。但它是类别层面的相关证据：类别难度、题量、评测噪声都可能影响提升幅度；论文没有为每个类别做独立控制。

综合 Figure 6/7/11/12 与 Table 15，论文的证据链是：**合成知识容量实验（Capo）显示循环不增加 bits/parameter；合成知识操纵实验（Mano、multi-hop）显示循环在同参数或同预算下更好；真实基准的类别分析显示逻辑/数学类别提升更大。** 这条链支持“知识操纵”作为工作假设，但没有在 1.4B/2.6B、7.7T 规模上直接测量“知识容量”或“操纵”这两个潜变量；因此摘要里的“stems not from increased knowledge capacity”应读作有合成实验支持的解释，而不是已在主模型上完全隔离的因果结论。

### 5.8 安全与忠实性

![Figure 8：HEx-PHI 安全随循环步数的变化，以及 Ouro 1.4B 隐状态的 PCA](../assets/papers/ouro/fig8-safety-caption.png)

Figure 8a 是 HEx-PHI（330 条、11 类禁止内容、GPT-4o 评分 1–5）的安全评估：Ouro 1.4B/2.6B 与两个 Thinking 变体在循环步 1–8 上的 harmfulness score 与 harmful rate。论文说两者都随循环步数增加而改善，5–8 步外推仍改善；Thinking 模型在 4 步的 harmful rate 为 0.009（1.4B）与 0.003（2.6B），与 Qwen3-4B-Thinking 的 0.009 可比。Figure 8b 是 Ouro 1.4B 在 100 条 benign/100 条 harmful 问题上的最后一层隐状态 PCA：循环步数增加后，benign 与 harmful 的分离更好，靠近边界的点（对应不安全响应）减少。这个证据支持“在这个基准和 judge 下，安全随循环改善”，但边界很明显：只有 330 条、单一 judge、没有误拒率/效用评估、没有对抗性 jailbreak；不能把它推广成一般安全保证。论文也指出，5–8 步的任务准确率在下降，而安全在改善，这个“安全—任务”分离值得后续研究。

![Figure 9：Quora Question Pairs 上的逐层线性探针与循环步一致性矩阵](../assets/papers/ouro/fig9-faithfulness-caption.png)

Figure 9 左图是 Quora Question Pairs 上的线性探针 ROC AUC：Ouro 1.4B 在循环步 i 内部（层 24(i-1)+1 到 24i）能快速预测该步答案，但在前一步边界（层 24(i-1)）不能可靠预测第 i 步答案；Qwen3-4B-Instruct/Thinking 是基线。右图是一致性矩阵：$A[2,4]=361$（1000 对中 36.1% 一致）、$A[2,3]=551$（55.1%），而 $i\ge4$ 后相邻步一致性接近 1000。论文的解读是：Ouro 的循环步在更新答案，而不是事后合理化；Qwen3-4B-Thinking 的答案在早期隐状态就已可预测（0.99 AUC），所以它的长 CoT 可能没有改变答案。这个对比是观察性的：没有反事实干预，Quora 是二分类，Qwen3 的探针是在生成 CoT 之前的隐状态上做的，而 Ouro 的循环步是 4 次潜在更新；两者的计算预算和轨迹长度不对称。Figure 9 支持“Ouro 的步间状态有实质变化”，但“比 CoT 更忠实”仍是需要更强因果实验的结论。

### 5.9 附录：先验、scaling law 与可复现性

![Figure 13：不同循环步下，LoopLM 与标准 Transformer 的平均基准分数随模型规模的变化](../assets/papers/ouro/fig13-scaling-gap-model-size-caption.png)

Figure 13 是 Appendix D.1 的缩放实验：五个模型规模（53M、134M、374M、778M、1.36B）、四个循环步（1、2、4、8）、20B token、六个基准。循环步 1 时两条曲线重合（因为架构相同）；循环步 2/4/8 时，标准 Transformer（橙线）在所有规模上都高于 LoopLM（蓝线），且差距随循环步增大、随模型规模增大而缩小。论文在正文中明确写：“Overall, the performance of the standard model exceeds that of LoopLM under the same conditions. This gap increases with the recurrent step and decreases with the model size.” 这个结果必须与主标题一起读：Ouro 的优势是**固定共享参数/权重内存**下的参数效率，不是**等 FLOPs** 下的计算效率；当标准模型用更多独立层（更多参数）换取同样层评估次数时，它在这个小规模设置里更强。

![Figure 14：固定模型规模、改变循环步时 LoopLM 与标准模型的平均基准分数](../assets/papers/ouro/fig14-scaling-gap-recurrent-step-caption.png)

Figure 14 把横轴换成循环步：除 778M 与 1.364B 的 LoopLM 外，多数设置下标准模型更高；LoopLM 在 778M/1.364B 上随循环步上升得更慢或趋于平台。Figure 13/14 的图例写 “RLM”，图注写 “LoopLM”；论文没有解释这个命名差异，本文按上下文理解为同一个模型。Figure 13/14 的结论与 Appendix D.1 的文字一致，但与摘要的“more favorable scaling behavior”形成需要限定的关系：参数轴上是效率，计算轴/同条件比较上是标准模型更强。

![Table 18：标准模型与 LoopLM 的平均基准分数差（标准模型减去 LoopLM）](../assets/papers/ouro/table18-scaling-gap-table-caption.png)

Table 18 给出平均差距：170M 的 Step 2/4 为 0.021/0.039；340M 为 0.023/0.037；680M 为 0.015/0.026；1.3B 为 0.017/0.025。差距为正，且 Step 4 大于 Step 2，说明循环步越多，标准模型相对领先；模型越大，差距总体越小。这里有一个口径问题：Table 18 的模型规模标签（170M、340M、680M、1.3B）与 D.1/Figure 13–14 的五个规模（53M、134M、374M、778M、1.36B）不一致，论文没有说明两者如何对应。引用 Table 18 的数字时，应保留原文的规模标签，并注明与 D.1 的差异；不要把它们直接换算成“53M 模型”的差距。

![Figure 15：Total Loss Scaling Law 的拟合曲线（T_m=2/4/8，五个模型规模）](../assets/papers/ouro/fig15-total-loss-scaling-caption.png)

Figure 15 是总损失 scaling law $L_t=E+A/(N+t_1)^\alpha+B/(D+t_2)^\beta+C/(T_m+t_3)^\gamma$ 的拟合。蓝线是实际损失，橙虚线是预测；作者用全部数据点拟合，$R^2=0.9596$。图里可以直观看到：模型越大/数据越多，总损失越低；$T_m$ 从 2 到 8 时，整条曲线下移。这个高 $R^2$ 支持“总损失在小规模上可被这三个变量拟合”，但它是**拟合**而非 7.7T 的外推验证；作者在 E.1 才做留出规模/数据的泛化检查。

![Figure 16：Step-wise Loss Scaling Law 在 T_m=2 时的拟合](../assets/papers/ouro/fig16-stepwise-scaling-tm2-caption.png)

Figure 16 是逐步损失 $L_s=E+A/(N+t_1)^\alpha+B/(D+t_2)^\beta+C/(T+t_3)^\gamma$ 在最大循环步 2 时的拟合，$R^2=0.8898$。它比总损失低，符合“逐步损失本身方差更大”的观察；图里 T=1 与 T=2 两行、五个模型规模、20B token 的曲线。

![Figure 17：Step-wise Loss Scaling Law 在 T_m=4 时的拟合](../assets/papers/ouro/fig17-stepwise-scaling-tm4-caption.png)

Figure 17 是 $T_m=4$ 的逐步损失拟合，$R^2=0.8146$。作者在正文说，部分设置中 $L_s$ 随 $D$ 增加而上升，这是“异常点”，拟合时被忽略（D.3 讨论）。忽略异常点会提高拟合优度，也意味着这个 scaling law 对“越小模型、越浅步”区域的解释力有限；读者应把 0.8146 看作“在剔除异常点后的拟合”，不是所有数据点的拟合。

![Figure 18：Step-wise Loss Scaling Law 在 T_m=8 时的拟合](../assets/papers/ouro/fig18-stepwise-scaling-tm8-caption.png)

Figure 18 是 $T_m=8$ 的逐步损失拟合，$R^2=0.795$。三个 $R^2$（0.8898、0.8146、0.795）随最大循环步增大而下降；作者说这是因为数据点更多、逐步损失更不稳定。它支持“趋势可拟合”，但不支持“高精度外推”。论文的 scaling law 部分最诚实的读法是：总损失可拟合得很好，逐步损失只能抓住趋势；两者都不能替代 7.7T 主模型的直接证据。

![Figure 20：用估计的 scaling law 预测的 T_m=4 总损失曲线](../assets/papers/ouro/fig20-estimated-total-loss-scaling-caption.png)

Figure 20 是 D.3 的“把逐步损失 scaling law 代入训练目标”后的总损失预测：作者用 Figure 19 的平均退出分布 {0.0004, 0.0855, 0.3793, 0.5348}、忽略熵项，得到 $R^2=0.961$ 的拟合。这个结果说明总损失与逐步损失在趋势上可以互相转换；但“忽略熵项”和“把 $q_\phi$ 当常数”是近似，作者也说这是“rough estimate”。它不能证明训练目标的精确可分解性，只能支持“两条 scaling law 的趋势一致”。

![Figure 21：Total Loss Scaling Law 的模型规模泛化（留出 53M、134M）](../assets/papers/ouro/fig21-total-loss-generalizability-caption.png)

Figure 21 是总损失 scaling law 的模型规模泛化示例：用 374M、778M、1.364B 拟合，预测 53M/134M。作者在 E.1 报告 10 种三规模组合的平均 $R^2=0.9542$。这个留出规模实验比 Figure 15 的全数据拟合更有说服力；但它仍是 20B token、小模型、六个基准的设置。

![Figure 22：Step-wise Loss Scaling Law 的模型规模泛化（留出 53M、1.364B）](../assets/papers/ouro/fig22-stepwise-model-size-generalizability-caption.png)

Figure 22 是逐步损失 scaling law 的模型规模泛化示例：用 134M、374M、778M 拟合，预测 53M/1.364B。作者报告 $T_m=2$ 的平均 $R^2=0.8815$、$T_m=4$ 为 0.797（对比全数据拟合 0.8898/0.8146）。这说明逐步损失 scaling law 在留出规模上有一定泛化，但 $T_m=4$ 的 0.797 并不高；作者也提醒，幂律在数值过小时可能给出很差的预测，需要调整初值/约束。

![Figure 23：Step-wise Loss Scaling Law 的循环步泛化（留出 T=4）](../assets/papers/ouro/fig23-stepwise-recurrent-step-generalizability-caption.png)

Figure 23 是循环步泛化：$T_m=4$ 时用 T=1/2/3 拟合，预测 T=4；作者报告四种三选组合的平均 $R^2=0.8118$，接近全数据的 0.8146。这个结果支持“逐步损失随循环步的趋势可预测”，但同样受小规模、20B token、异常点剔除的限制。附录 D/E 的整体结论是：LoopLM 的损失曲线可以用 N、D、T 的幂律描述，总损失比逐步损失更稳；这与主文的参数效率结论是两件事，不能拿来证明“LoopLM 在所有条件下都优于标准 Transformer”。

## 6. 技术声明证据矩阵

下面的表把论文的主要技术声明逐条对应到证据。这里“直接”指论文做了匹配设置的比较/消融；“间接”指趋势、可视化或合成任务支持；“无直接证据”指论文只有机制陈述或部署设想。

| 技术声明 | 论文证据 | 证据类型 | 结论强度 | 主要缺口 |
|---|---|---|---|---|
| 1.4B/2.6B 在 7.7T token 上匹配 4B/8B | Table 7、Table 8、Figure 1 | 直接测量，非等数据/等算力 | 部分支持：对 Gemma3 基线多数更好；对 Qwen3 是互有胜负 | 训练 token/数据配方不同；没有等算力比较 |
| 2–3× 参数效率 | Table 7/8 的参数量与分数 | 参数计数 | 支持“权重内存”轴；不支持“每 token 计算”轴 | 每 token 层评估 96/192；无 tokens/s/latency |
| 熵正则避免退出门塌缩 | Figure 10（776M、20B token） | 先验消融 | 在该规模支持 | 7.7T 主模型没有不同先验对照；$\beta$ 变化与稳定性绑定 |
| Stage II 门改善准确率—退出轮数折中 | Figure 5（MMLU） | 直接比较（4 种策略） | 支持平均退出轮数 2.5 时约 66% vs 64% | 无墙钟；无种子/置信区间；$k,\gamma$ 未消融 |
| 4 个循环步是较好的训练深度 | Table 10–13 | 深度扫描 | 支持训练深度附近最佳；外推下降 | 8 步训练不稳定的量化证据不足；无 8 步主模型 |
| 2.6B 的 24→48 层 upcycling 有效 | Table 8、§4.3.1 | 结果比较 | 支持“可用”；不隔离 upcycling 贡献 | 无 from-scratch 48 层对照；共享 1.4B 训练历史 |
| 解码阶段 KV cache 4× 缩减 | Table 14 | 受控替换（同一模型不同缓存） | 支持 decode 内存；有精度代价；策略级消融，不是 infra 设计 | MATH-500 掉 2.0/3.9；prefill 仍 4×；averaged 定义/读写规则未给出；无吞吐/延迟；公开代码未实现 |
| 循环不增加知识容量、增加知识操纵 | Figure 6、Figure 7、Figure 11/12、Table 15 | 合成任务 + MMLU 类别分析 | 小规模/相关性支持 | 1.4B/7.7T 上没有直接容量/操纵测量 |
| 安全随循环步数改善 | Figure 8 | 单一安全基准（330 条） | 在该基准支持 | 无 over-refusal/效用/对抗 jailbreak；单一 judge |
| 潜在轨迹比 CoT 更忠实 | Figure 9 | 观察性探针 + 一致性矩阵 | 部分支持（步间变化），不能证明因果忠实 | 无干预；Quora 二分类；与 Qwen3 的轨迹不对称 |
| 总损失/逐步损失 scaling law 可预测 | Figure 15–18、20–23 | 拟合与留出 | 总损失 $R^2=0.9596$；逐步损失 0.795–0.8898 | 小规模、20B token；剔除异常点；Table 18 口径不一致 |
| 推理时自适应提前退出节省计算 | §3.2、Figure 3 | 机制声明 | 无直接运行时证据 | HF/vLLM 都先算满 4 步；默认阈值 1.0；无墙钟 |
| RLVR/RL 能进一步提升 | §4.5 | 负结果 | 论文承认未提升 | 固定执行路径、off-policy 问题；没有成功的 RL 结果 |
| LoopLM 有“更优的门控/缩放行为” | 摘要、§1、Appendix D.1 | 主声明 + 附录反例 | 参数轴支持；同条件标准模型仍更高 | 需要限定为“固定权重内存下的参数效率” |

## 7. 公开代码、检查点与实现核对

### 7.1 检查点与配置

本文用 Hugging Face API 读取了四个仓库的元数据，并下载了 1.4B/2.6B 的 `config.json`、`modeling_ouro.py`、`configuration_ouro.py` 核对。核对结果如下（下载量/点赞数是 2026-12-18 读取时的公开信号，不代表独立复现或质量评价）。

| 模型 | HF 修订号（前 12 位） | BF16 参数量 | safetensors 文件大小 | 下载量 / 点赞 | 配置要点 |
|---|---|---:|---:|---:|---|
| Ouro-1.4B | `574fa66cb8bf` | 1,434,652,673 | 2,869,336,434 B | 34,366 / 171 | 24 层，hidden 2048，16 头，head_dim 128，4 步，词表 49,152 |
| Ouro-1.4B-Thinking | `3aaa2224253a` | 1,434,652,673 | 2,869,336,434 B | 16,135 / 60 | 同上；Thinking 变体 |
| Ouro-2.6B | `1ed04250da1a` | 2,667,974,657 | 5,336,011,242 B | 13,626 / 104 | 48 层，hidden 2048，16 头，head_dim 128，4 步 |
| Ouro-2.6B-Thinking | `f1edd81e7ac4` | 2,667,974,657 | 5,336,011,242 B | 12,016 / 166 | 同上；Thinking 变体 |

配置与论文 Table 2 对齐：1.4B 是 24 层、2.6B 是 48 层，隐藏维度 2048，16 个注意力头，MHA（`num_key_value_heads=16`），FFN 中间维度 5632，词表 49,152，`total_ut_steps=4`，`max_position_embeddings=65536`，`rope_theta=1000000`，`tie_word_embeddings=false`。实际参数量 1.434B/2.668B 与论文的 1.4B/2.6B 是四舍五入关系；`total_ut_steps=4` 与论文“默认 4 步”一致。HF 模型卡还注明“vLLM 当前不支持自适应退出，vLLM 会跑满 `total_ut_steps`”。

### 7.2 `modeling_ouro.py` 的三个关键发现

**发现一：HF 的“早退”是在算完全部循环步之后选择隐状态，不是提前终止。** `OuroModel.forward` 用 `for current_ut in range(self.total_ut_steps)` 跑完所有循环步，收集 `hidden_states_list` 与 `gate_list`；随后 `OuroForCausalLM.forward` 才计算 `stacked_exit_pdf`，并在 `exit_threshold` 下用 `torch.cumsum`/`torch.gather` 选择某个 hidden state 读 logits。也就是说，`early_exit_threshold` 只改变“用哪个 $h^{(t)}$ 输出”，不减少前面已经做完的层评估。默认 `early_exit_threshold=1.0` 时，累计概率只在最后一步达到 1，因此默认配置等价于固定 4 步。这与论文 §3.2/Figure 3 的“推理时提前终止”不是同一件事；论文的早退准确率曲线可以用这个实现做“选择隐状态”的实验，但不能证明 wall-clock 计算节省。vLLM v0.26.0 的 `OuroModel.forward` 同样用 `for current_ut in range(self.total_ut_steps)` 跑满，且没有 early-exit 分支（项目页也说明 vLLM 总是跑满 4 步）。

**发现二：HF 的缓存仍是每循环步一份，没有实现 Table 14 的共享策略。** `OuroModel.forward` 在 `use_cache` 时创建 `UniversalTransformerCache(max_cache_size = num_hidden_layers * total_ut_steps)`；`OuroAttention` 用 `current_ut * num_hidden_layers + layer_idx` 作为缓存层索引；vLLM 也用 `unique_layer_idx = ut_step * total_layers + base_layer_idx`。因此 1.4B 的 4 步缓存是 24×4=96 份层的 KV，而不是 Table 14 的“末步共享 1 份”。Table 14 的 last-step/averaged 策略是论文的实验结论，但在公开 HF/vLLM 实现中没有对应的开关；论文也没有给出 allocator/block table/continuous batching/prefix caching 的实现。部署者若要获得 4× 内存缩减，需要自己改推理代码并补上这些系统层设计。这个差异不影响 Table 14 的实验本身，但影响“公开实现是否已经可部署”的判断：Table 14 是策略级可行性消融，不是已交付的 infra。

**发现三：HF 的 `labels` 路径用“加权 logits 的交叉熵”，不等价于 Eq. (4) 的“加权逐步损失”。** `OuroForCausalLM.forward` 在 `labels` 不为空时调用 `compute_expected_logits`：它对每个循环步的 `lm_head(hidden)` 求 logits，按 `stacked_exit_pdf` 加权求和，再对加权后的 logits 做交叉熵。Eq. (4) 是 $\sum_t p_\phi(t)\ell_i^{(t)}$，即“每步先算 NLL，再按退出分布加权”；两者在数学上不同（对数和/和的指数不对易）。官方 7.7T 训练代码没有公开，论文说训练用 `flame`（基于 `torchtitan`），所以无法确认 7.7T 预训练使用的是 Eq. (4) 还是 HF 的 mixture-logits 版本。可以确认的是：**如果有人用公开 HF 代码的 `labels` 路径做继续训练/微调，它优化的不是论文定义的 Stage I 目标**；这会改变梯度与退出分布的行为。这个差异应在复现时显式核对，不应把 HF `labels` 路径当作 Eq. (4) 的实现。

### 7.3 官方训练代码、vLLM 与社区复现

- 论文 PDF/正文没有给出 7.7T 预训练代码的公开仓库；项目页的 “Code” 指向 <https://github.com/rkstgr/LoopLM>。该仓库 README 自述为 “Reimplementation of ... (Ouro, arXiv:2510.25741v4)”，并列出“Early exit inference strategies”“KV cache sharing”“Evaluation harness integration”“Multi-stage training (stage transitions, RoPE base annealing)”“Scale to 1.4B / upcycling to 2.6B”均未完成。它是第三方复现，不是官方训练实现；本文没有用它来验证论文的训练结果。
- vLLM 的 Ouro 支持从 v0.11.1 开始，v0.26.0 是最后一个支持版本；项目页说 v0.27.0 之后移除。vLLM v0.26.0 的 `ouro.py` 实现了 `OuroModel`/`OuroForCausalLM` 与每步独立的 KV 缓存，但不支持自适应早退。这是一个版本锁定的部署入口，不是“长期稳定的官方推理栈”。
- HF 模型卡把 Ouro 标为“research purposes only”，许可证是 Apache-2.0；这说明权重可用于研究，但官方没有承诺生产级支持。下载量/点赞数说明社区关注，但不能替代独立复现。

### 7.4 代码—论文对照小结

| 论文声明 | 公开实现 | 影响 |
|---|---|---|
| 推理时按累计退出概率提前停止 | HF/vLLM 先跑满 4 步再选 hidden state；默认阈值 1.0 | 早退的准确率曲线可用，但实际计算节省无公开实现；不能声称 serving 加速 |
| 解码阶段 4× KV cache 缩减 | HF/vLLM 每循环步一份缓存（layers×steps） | Table 14 策略未进入公开推理栈；部署者需自改代码 |
| Stage I 用期望逐步损失 | HF `labels` 路径用加权 logits 的交叉熵 | 公开代码的继续训练目标 ≠ Eq. (4)；官方训练实现不可核对 |
| 7.7T 多阶段训练配方 | 官方训练代码未公开；社区仓库是重实现 | 训练数据/稳定策略的复现证据不足 |
| 1.4B/2.6B 架构与 4 步配置 | HF 配置与 Table 2 一致；实际参数 1.434B/2.668B | 架构/配置可核对；权重公开 |

## 8. 系统与基础设施影响

### 8.1 每 token 计算：参数效率不等于计算效率

Ouro 1.4B 的 24 层共享栈循环 4 次，每 token 96 次层评估；2.6B 的 48 层循环 4 次，每 token 192 次层评估。参数只存一份，但每 token 的矩阵乘与层评估按循环次数放大。按标准 Transformer 的估算，每 token 的计算量与“共享栈参数 × 循环次数”同阶；因此 1.4B×4 的计算量更接近一个 5–6B 级稠密模型，2.6B×4 更接近 10B 级，而不是 1.4B/2.6B。这个判断与论文 Appendix D.1 的“标准模型在同条件下更高”一致：Ouro 的主优势是**权重内存/参数数量**，不是**每 token FLOPs**。

在 decode（逐 token 生成）阶段，batch=1 通常受权重读取带宽限制。1.4B 模型每 token 要把共享栈权重读 4 遍（约 4×2.9 GB 的权重流量，未计 KV cache 与框架开销），这与“1.4B 权重只读一次”的直觉完全不同；2.6B 同理。论文没有报告 tokens/s、首 token 延迟或不同 batch 下的吞吐，因此不能从 Table 7/8 推出“服务更快”。相反，论文的 Table 14 还显示 4 步缓存本来会占 4× 显存；即使采用末步共享，每 token 的 4× 层计算仍然存在。**Ouro 的“参数效率”是内存/部署门槛的收益；要把它变成速度收益，需要后续的投机解码、缓存共享或深度调度，这些不在本文的测量范围内。**

### 8.2 KV cache 的量化估算

按 HF 配置（16 个 KV 头、head_dim 128、bf16、每层每 token 存 K 和 V），单个循环步每 token 的 KV cache 为：

$$
C_{\text{KV per token per loop}}=2\times N_{\text{layer}}\times H_{\text{kv}}\times d_{\text{head}}\times b_{\text{bytes}}.
$$

其中 $N_{\text{layer}}$ 是层数（1.4B 为 24，2.6B 为 48），$H_{\text{kv}}=16$，$d_{\text{head}}=128$，$b_{\text{bytes}}=2$。代入得 1.4B 为 $2\times24\times16\times128\times2=196{,}608$ 字节，即 192 KiB/token/loop；2.6B 为 384 KiB/token/loop。4 步循环则是 768 KiB/token（1.4B）与 1.5 MiB/token（2.6B）。下表是本文按配置计算的估算，未计框架分页、对齐与碎片；它不是论文报告的实测值。

| 场景 | 1.4B 4 步缓存 | 2.6B 4 步缓存 | 1.4B 末步共享 | 2.6B 末步共享 |
|---|---:|---:|---:|---:|
| 每 token | 768 KiB | 1.5 MiB | 192 KiB | 384 KiB |
| 4K 上下文 | 3 GiB | 6 GiB | 768 MiB | 1.5 GiB |
| 64K 上下文 | 48 GiB | 96 GiB | 12 GiB | 24 GiB |

这个表说明两件事。第一，4× 缓存不是小数目：64K 上下文下，1.4B 的 4 步缓存就是 48 GiB，2.6B 是 96 GiB；仅靠 1.4B/2.6B 的权重内存优势，很容易被缓存吃掉。第二，末步共享的 4× 缩减确实重要，但它只作用于 decode；预填充阶段仍需要 4 份（论文说复用首步缓存会让 GSM8K 掉超过 10 分），所以长上下文部署的峰值内存仍然高。公开 HF/vLLM 没有实现末步共享，实际部署会看到 4× 缓存。

**prefill 与 decode 的生命周期。** Table 14 只测 decode 准确率；按 last-step 策略的字面含义（评审推断，论文没有给出实现），prefill 阶段仍要算、存 4 份缓存，才能得到第 4 步的隐藏状态；prefill 结束后可以丢弃前 3 份，只保留末步 1 份给 decode 用。于是同一个请求有两种内存口径：prefill 峰值是 4×（4K 时 1.4B 3 GiB、2.6B 6 GiB；64K 时 48/96 GiB），decode 持久缓存是 1×（4K 时 1.4B 768 MiB、2.6B 1.5 GiB；64K 时 12/24 GiB）。论文没有说明这个“先 4 份、后 1 份”的生命周期；如果系统用 chunked prefill 或 prefix caching，前 3 份缓存可能需要在更长时间内保留或重算，峰值内存与调度会更复杂。

**系统集成缺口。** 在 paged attention 里，per-loop cache 需要 4 份 block 或一个额外的 loop 维度，last-step/averaged 可以把持久 block 降到 1 份；但 attention kernel 仍要对每个 token 跑 4 次循环，读写路径要改。continuous batching 下每个请求的 cache 生命周期、eviction/offload、prefix caching、batch 内不同序列长度、以及“按 per-token 早退的用户请求”与共享缓存的兼容，论文都没有讨论。尤其要注意：如果运行时真的在第 2 步停止某个 token，它不会产生第 4 步 K/V；后续 token 的“末步共享缓存”从哪里来？HF 的实现是跑满 4 步再选隐状态，所以能写末步缓存；真正的可变深度调度会破坏这个前提。这些问题说明 Ouro 的 KV cache 共享是**模型侧的可行性消融**，不是**服务侧的 cache 管理方案**。

### 8.3 自适应深度的运行时缺口

论文的退出门是 **per-token** 的：每个位置 $i$ 有自己的 $p_\phi(t\mid x_{1:i})$ 和 $t_{\text{exit}}$。在一个 batch 内，不同 token/请求可能在不同循环步退出。要真正节省计算，运行时必须：

1. 在每个循环步后检查哪些 token 已退出，并停止对它们的后续层计算；
2. 把未退出的 token 重新组织成继续计算的 batch（或做深度分组/动态批处理）；
3. 处理已退出 token 的 KV cache、位置编码和后续 token 的依赖；
4. 保证不同深度下的数值结果与逐 token 解码一致（或明确接受近似）。

论文没有给出这样的调度器、kernel 或服务集成；HF/vLLM 的公开实现都是“跑满 4 步再选”。论文 §4.5 也承认 vLLM/SGLang 的固定执行路径会破坏 LoopLM 的可变深度，RL rollout 因此失败。这意味着“自适应计算”目前是一个**模型能力**（门能选择深度、选择后准确率可接受），还不是一个**系统能力**（在真实服务中按深度少算）。要把它变成系统能力，需要后续工作补上深度感知的调度与缓存管理；LeFlood、vLLM 的版本变化都没有解决这一点。

### 8.4 数据类型、硬件与异构执行

- 论文的预训练与评测使用 bf16；HF 配置的 `torch_dtype` 是 bfloat16，权重是 BF16 safetensors。论文没有报告 FP8/INT8/INT4 量化、KV cache 量化或混合精度训练对 LoopLM 的影响；4 步循环会不会放大低精度误差，是一个未验证问题。
- 论文没有报告 CPU/GPU/NPU 异构执行、Host–Device 传输、PCIe/NVLink/RDMA 或自定义 kernel；它是一个模型架构/训练报告，不是 kernel/服务系统报告。
- vLLM 的 Ouro 实现使用标准的 Attention/RMSNorm/Linear 层与每步独立缓存；没有针对 4 步循环做自定义融合。它的性能取决于标准 kernel，而不是 LoopLM 特有优化。
- 论文的 `flame`/`torchtitan` 训练栈、vLLM 推理栈、社区 `LoopLM` 重实现是三个不同的代码路径；它们的数值/性能不能互相替代。

## 9. 局限、开放问题与待验证清单

### 9.1 论文自身的证据边界

1. **参数效率与计算效率不是一回事。** Ouro 1.4B/2.6B 的权重内存小，但每 token 层评估是 96/192，4× 循环的计算与 KV 缓存代价必须计入；论文没有 tokens/s/latency 证据。主结果不能读成“同算力下更强”。附录 D.1 甚至显示，在同等条件下标准 Transformer 的平均基准分数更高；这个反例必须与主标题一起读。
2. **主表不是等数据/等算力比较。** Qwen3-4B/8B 训练 36T token，Ouro 7.7T；Gemma3-4B 4T、Gemma3-12B 12T。Table 7/8 是“各自公开配方”的比较，不是受控实验；“1.4B 匹配 4B”对 Qwen3-4B 是 4 胜 8 负，对 Gemma3-4B 是 10 胜 1 平 1 负，依赖基线。
3. **早退没有运行时证据。** Figure 5 是平均退出轮数—MMLU 准确率；没有墙钟、吞吐、batch 影响。公开 HF/vLLM 先算满 4 步再选，默认阈值 1.0。Figure 19 的门分布还显示一半以上质量在第 4 步；早退的实际空间取决于阈值/输入。
4. **KV cache 共享是策略级消融，不是 infra 设计。** 预填充不能复用（GSM8K 掉超过 10 分）；Last-step 的 MATH-500 掉 2.0，Averaged 掉 3.9；“4× 缩减”不是无损、不是全阶段、也不是公开实现默认行为。论文没有给出 last-step/averaged 的 attention 读写规则、averaged 的精确定义、prefill 后丢弃前 3 份的生命周期、paged attention/continuous batching/prefix caching 的集成、与 per-token 早退/投机解码的交互，也没有吞吐/延迟/数值误差测量；公开 HF/vLLM 仍是 4 份 per-loop cache。
5. **知识容量/操纵证据是小规模合成 + 类别相关。** Capo 约 2 bits/parameter 的结论来自 1M–40M 模型；Mano/multi-hop 是 1024 隐维、2/3/6 层合成任务；MMLU 57 类分析是相关性。没有在 1.4B/2.6B、7.7T 上直接隔离“知识容量”与“知识操纵”。
6. **scaling law 附录是拟合，不是 7.7T 外推。** 总损失 $R^2=0.9596$，逐步损失 0.795–0.8898（且剔除异常点）；逐步损失的 $R^2$ 随 $T_m$ 增大而下降。Table 18 的模型规模标签（170M/340M/680M/1.3B）与 D.1（53M/134M/374M/778M/1.36B）不一致，论文未解释。
7. **Stage II 只在 MMLU 上比较。** 没有种子/置信区间；$k=50$、$\gamma=0.005$ 是手设超参，没有敏感性分析；Stage II 的训练成本/是否改变 LM 表示没有完整数字；Figure 5 的“2 个百分点”提升是否跨任务稳定，未知。
8. **4 步是稳定性折中，不是最优性证明。** Stage 1a 的 8 步出现损失尖峰/梯度振荡，降到 4 步；论文没有给出 8 步主模型结果，也没有做 4 vs 6 vs 8 的最终收敛对照。Table 10–13 只说明“训练深度附近最佳”，不能说明“4 是最优”。
9. **2.6B 的 upcycling 没有 from-scratch 对照。** 2.6B 继承 1.4B 的 24 层权重与 Stage 1a/1b 历史；无法把它的性能单独归因于“48 层架构”或“upcycling”。
10. **安全/忠实性证据窄。** HEx-PHI 330 条、单一 GPT-4o judge、无 over-refusal/效用/对抗 jailbreak；Figure 9 是观察性探针，没有反事实干预；Qwen3-4B-Thinking 的探针是在生成 CoT 之前的隐状态上做的，与 Ouro 的 4 步潜在轨迹不对称。
11. **RL/RLVR 是负结果。** §4.5 的 off-policy 与固定 4 轮 RL 都没有超过 SFT；vLLM/SGLang 的固定执行路径是根因之一。论文没有给出成功的 RL 结果，也没有给出可变深度 RL 的调度方案。
12. **数据/评测透明度不足。** 论文说 SFT 数据做了 decontamination，但没有给出审计细节；SFT 训练因基础设施问题中断后恢复；Table 3 的数据池大小与实际使用量容易混淆；没有数据消融。
13. **公开评审/独立复现缺失。** 论文是 arXiv 预印本，无 OpenReview；官方训练代码未公开；HF 权重公开但“research purposes only”；本文没有独立重跑 GPU 训练或推理。
14. **KV cache 共享的“设计思路”只到策略假设。** 论文有 prefill/decode 的问题拆分、三个候选策略和 Table 14 的可行性消融，但没有算法框、伪代码、附录推导或 allocator/scheduler/kernel 设计；不能把它读成已经完成的 infra 方案。

### 9.2 待验证清单（按优先级）

1. **运行时早退的墙钟收益。** 在固定 batch、固定硬件、固定任务下，比较“跑满 4 步再选”“按步提前终止 + 深度调度”“固定 4 步 + 投机解码”的 tokens/s、首 token 延迟与准确率；要报告每个 batch size 下的内存与数值一致性。
2. **等 FLOPs / 等 token 的受控比较。** 用同一数据配方训练 1.4B×4 与 4B 稠密、2.6B×4 与 8B 稠密，或至少报告每 token 层评估/FLOPs 与训练 token；把“参数效率”和“计算效率”分开。
3. **全深度监督的直接消融。** 在 1.4B/2.6B 上比较“每步 LM 损失 + 每步 LM 头”与“只在最后一步监督”，看早退门、深度外推和知识操纵是否依赖浅层监督。
4. **退出门的超参/成本。** 对 $k$、$\gamma$、$\beta$、$q$ 做敏感性与跨任务（GSM8K/MATH/BBH/代码）评估；报告 Stage II 的训练 token/时间与门分布的方差。
5. **KV cache 共享的运行时合同与泛化。** 在更多任务、更长上下文、Looped Thinking 模型与不同循环步（2/4/8）上验证末步/平均缓存；给出 last-step/averaged 的 attention 读写规则、averaged 定义、prefill/decode 生命周期、allocator、paged attention、continuous batching、prefix caching、与 early exit 的交互；报告 prefill 峰值与 decode 持久内存、吞吐/延迟、数值误差，而不只是 decode cache 的准确率+内存因子。
6. **知识容量 vs 操纵的主模型实验。** 在 1.4B/2.6B 上重复 Capo/Mano/多跳的规模化版本，或做“知识密集 vs 推理密集”基准的受控切片；把“2 bits/parameter”结论从 1M–40M 推到 1.4B 级。
7. **安全—任务权衡。** 在 HEx-PHI 之外加入 over-refusal、有用性、对抗 jailbreak、不同 judge；检查循环 5–8 步的安全提升是否以任务准确率/有用性为代价。
8. **忠实性的因果实验。** 对潜在轨迹做干预（例如替换/扰动中间隐状态、检查最终答案变化），而不是只做线性探针；对 CoT 与 LoopLM 使用对称的预算与轨迹比较。
9. **8 步/更深模型的稳定性。** 在 1.4B/2.6B 上解决 8 步的损失尖峰问题（例如梯度裁剪、truncated BPTT、步采样），比较 4/6/8 步的最终主结果。
10. **与投机解码的组合。** 论文 §7.3 提出浅循环草稿/深循环验证；后续 Floodgates 把它做成了可测量的方法。需要验证：在 Ouro 上，浅循环草稿的接受率、缓存共享与运行时调度能否同时实现；这是 Topic 层面的问题，不是本文的实验结论。
11. **prefill 的 4× 峰值内存如何降低。** 论文只说 prefill 不能共享；需要评估 chunked prefill、重算、压缩/offload 等方案，并报告 prefill 峰值与吞吐。
12. **averaged cache 的精确定义与数值行为。** 逐元素平均/加权平均/逐层平均？误差如何随上下文长度、循环步、任务变化？归约 kernel 的成本是多少？
13. **last-step cache 与 early exit / speculative decoding 的兼容。** 末步缓存就是 deep prefix cache；如果运行时按 per-token 早退少跑循环，末步缓存是否仍存在？浅循环草稿读它时如何与可变深度共存？

## 10. 与领域知识库的关系

- Canonical owner：`02_model_systems/loop_transformers/papers/ouro.md`。本文的 41 个原论文图表进入 `02_model_systems/loop_transformers/assets/papers/ouro/`。
- 领域入口：`02_model_systems/loop_transformers/README.md`。上位索引：`02_model_systems/loop_transformers/evidence/paper-index.md`。图表证据：`02_model_systems/loop_transformers/evidence/figure-inventory.md`。
- 同域相关 Paper：`02_model_systems/loop_transformers/papers/floodgates.md`。Floodgates 使用 Ouro 1.4B/2.6B 作为实验目标模型，并研究“一次浅循环读出多个未来 token”的自投机解码；Ouro 是它依赖的基础模型与循环架构来源。本文精读为 Floodgates 提供 Ouro 的架构、训练、深度与安全/忠实性背景。
- 跨域概念：`02_model_systems/loop_transformers/topics/looped-models-and-speculative-decoding.md`。本文 §4.7 讨论的“浅循环做草稿、深循环做验证”只是部署设想，没有实验；因此本文只在 Topic 层与 `02_model_systems/speculative_decoding` 关联，不把本文登记为投机解码 Paper，也不把 Ouro 复制到 `speculative_decoding/papers/`。用户明确要求本文留在 loop transformers，只在 topic 层关联投机推理；这个边界在 README、paper-index 与 Topic 中都要保持一致。
- 相关基础：`02_model_systems/llm_foundations/papers/reasoning-with-latent-thoughts.md` 提供“循环 Transformer 的表达力/潜在思维”背景；Ouro 提供 7.7T 预训练与 1.4B/2.6B 的系统证据。两者是“理论/小规模”与“大规模预训练/推理”的互补关系。
- 领域索引更新：`README.md` 增加 Ouro 的阅读入口与标签说明；`evidence/paper-index.md` 增加 Ouro 的收录行与查重记录；`evidence/figure-inventory.md` 增加 Ouro 的 41 个图表行；`00_meta/research-paper-coverage-matrix.md` 把 loop_transformers 的 Paper 数从 1 更新为 2，并单列 meta 提交。本文不新建 Survey；Paper 的父级是 paper-index（Evidence），满足“Paper 反链 README + Evidence”的发布要求。

## 11. 来源、代码位置与缩略语

### 11.1 来源清单

- 论文：*Scaling Latent Reasoning via Looped Language Models*，arXiv:2510.25741v6（2026-10-11），54 页；本文引用论文 §1–§8、Appendix A–E，以及 Figure 1–23、Table 1–18。
- 图表：全部 41 个对象（Figure 1–23、Table 1–18）均从同一 v6 PDF 渲染裁剪；页码、bbox、完整 caption、使用位置与逐图 QA 见 `figure_inventory.md`。本文没有使用 LaTeX 源码或原始矢量图；图表是 PDF 页面裁剪。
- 模型：<https://huggingface.co/ByteDance/Ouro-1.4B>（修订 `574fa66cb8bf5abdc979642d01cf2b79b16bfab1`）、<https://huggingface.co/ByteDance/Ouro-2.6B>（修订 `1ed04250da1a9936042725d302e81c8fa2ab5abd`）、<https://huggingface.co/ByteDance/Ouro-1.4B-Thinking>（修订 `3aaa2224253a92ca45cf2e3d427c360e1ef9c93d`）、<https://huggingface.co/ByteDance/Ouro-2.6B-Thinking>（修订 `f1edd81e7ac41355db670500ceaf204e0f73af68`）。
- 建模代码：`modeling_ouro.py`、`configuration_ouro.py`、`config.json` 随上述 HF 仓库；HF 模型卡说明 `early_exit_threshold` 默认 1.0、vLLM 不执行自适应退出。
- vLLM：<https://github.com/vllm-project/vllm/blob/v0.26.0/vllm/model_executor/models/ouro.py>；项目页 <https://ouro-llm.github.io/> 说明支持版本与移除时间。
- 社区重实现：<https://github.com/rkstgr/LoopLM>（README 自述 Reimplementation；不是官方训练代码）。
- 公开评审：未检索到 OpenReview forum 或会议评审；论文为 arXiv 预印本，没有 reviewer/rebuttal/decision 可核对。
- 本文没有独立重跑 GPU 训练/推理；代码核对限于配置文件与 `modeling_ouro.py`/vLLM `ouro.py` 的静态阅读，检查点权重未下载。

### 11.2 缩略语

| 缩略语 | 全文 | 在本精读中的含义 |
|---|---|---|
| LoopLM | Looped Language Model | 共享层栈循环的语言模型 |
| CoT | Chain-of-Thought | 用显式文本 token 组织的思维链 |
| MHA | Multi-Head Attention | 多头注意力（不是 GQA/MQA；Ouro 的 KV 头数等于头数） |
| RoPE | Rotary Position Embedding | 旋转位置编码 |
| SwiGLU | Swish-Gated Linear Unit | 前馈网络激活/门控结构 |
| RMSNorm | Root Mean Square Layer Normalization | 均方根归一化 |
| KV cache | Key/Value cache | 注意力键值缓存 |
| bf16 | bfloat16 | 16 位浮点格式 |
| FLOPs | Floating Point Operations | 浮点运算量；本文用它区分“参数内存”和“每 token 计算” |
| LLM-as-judge | 用大模型做评分 | 推理基准的自动评判方式 |
| ROC AUC | Receiver Operating Characteristic Area Under Curve | 线性探针的判别力 |
| PCA | Principal Component Analysis | 主成分分析 |
| RLVR | Reinforcement Learning with Verifiable Rewards | 可验证奖励的强化学习 |
| RLM | 论文 Figure 13/14 图例中的标签 | 按上下文理解为 LoopLM；论文未解释命名差异 |

