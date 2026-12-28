# 循环 Transformer 与投机推理

> [!info] 文档关系
> - 文档类型：Topic
> - 领域入口：[Loop Transformers README](../README.md)
> - 相关 Paper：[Huginn](../papers/huginn.md)、[Ouro](../papers/ouro.md)、[Floodgates](../papers/floodgates.md)
> - 跨域入口：[Speculative Decoding](../../speculative_decoding/README.md)
> - 相关基础：[Reasoning with Latent Thoughts](../../llm_foundations/papers/reasoning-with-latent-thoughts.md)
> - 同域索引：[Paper index](../evidence/paper-index.md)
> - 跨域 Topic：[模型自投机：提案成本、接受长度与收益条件](../../speculative_decoding/topics/self-speculation.md)

## 这个 Topic 回答什么

循环 Transformer 把同一组层块重复执行 $R$ 次，用循环次数而不是独立层数来调节计算深度。投机推理（speculative decoding）则用“草稿—验证”合同加速自回归生成：一个便宜的草稿器先提出多个未来 token，目标模型一次前向验证并接受连续前缀。两者相交的地方是 **self-speculative decoding**：同一个循环模型的不同循环深度可以分别充当草稿器和验证器，浅循环草稿成本低，深循环保持目标模型质量，草稿与验证共享同一组参数。

本 Topic 只维护这条交叉线的概念、边界和 canonical 链接，不复制单篇论文的实验分析。Huginn 是这条线的循环语言模型基础之一：它用 3.5B 参数、800B token、4 层 core 循环 32 次，训练时随机采循环深度、只在最终输出受监督，并在 §5 把“少循环草稿、多循环验证”作为 zero-shot self-speculative decoding 的设计提出——但没有 draft 长度、接受率、加速或质量实验；当前仓库后来才加入 `generate_speculative`，不能把后来代码当成论文结果。Ouro 进一步把 1.4B/2.6B 的整栈循环 4 次放到 7.7T token 预训练上，用每步 LM 头、退出门和熵正则训练，并在 §7.3 提出“浅循环做草稿、深循环做验证”的自投机设想；该设想同样没有实验。Floodgates 把这条线落到多 token 草稿、验证与 serving 测量。Huginn 的完整公式、表格、代码核对和局限见 [Huginn 精读](../papers/huginn.md)；Ouro 的见 [Ouro 精读](../papers/ouro.md)；Floodgates 的见 [Floodgates 精读](../papers/floodgates.md)；投机解码的通用机制、训练配方、验证频率和系统实现见 [Speculative Decoding README](../../speculative_decoding/README.md)。

## 交叉线的三个问题

### 1. 草稿器为什么可以从模型自己里面长出来

对普通 dense 模型，草稿器要么是一个独立小网络，要么是目标模型的早期层；两种做法都只用目标模型的一部分参数或一部分深度。循环模型提供了第三种可能：同一组共享层块已经在不同循环深度上被训练过，浅循环本身就是同一模型的一个“少算几次”的版本。只要浅循环能读出多个未来 token，它就可以在保留全部共享参数的同时，用更少的循环次数做草稿。

这条线的代价是：浅循环的原始读出头通常只被训练成预测紧接着的下一个 token；要把“浅循环隐状态含有未来信息”变成“一次读出多个未来 token 的草稿”，需要额外的读出适配（例如 mask 槽位、低秩 adapter 或多 token 输出头）。[Floodgates](../papers/floodgates.md) 选择的是 mask 槽位 + 低秩 adapter；其他工作可能用不同的读出结构，但问题相同。Ouro §7.3 给出的是概念分解（用 $\mathrm{Text}(R_s)$ 作 proposal、$\mathrm{Text}(R_T)$ 作 verifier），没有草稿长度、接受率或吞吐；它说明循环模型在结构上具备 draft–verify 的接口，但不构成投机解码证据。

Huginn 的接口更简单：它没有每步 LM head、没有学习到的退出门，只有最终 coda 读 $s_r$；§5 的自投机设想是“run with fewer iterations to draft the next N tokens … then verified with any desired number of iterations M > N”。它同样只给设计，没有实验；当前仓库的 `generate_speculative` 是论文之后的实现，不是论文结果。Huginn 的价值在于提供“同一组 4 层 core、不同循环深度”的最直接实例，而不是证明多 token 草稿或吞吐。


### 2. deep prefix cache 与 all-depth training 各自解决什么

循环模型的验证阶段会把前缀 token 在最后一个循环的 key/value 算出来；浅循环要做草稿时，可以直接读取这份深前缀缓存，而不必自己再跑 $R$ 次循环。这使浅循环能用很少的循环次数，看到前缀的全深表示。另一方面，all-depth training 让基础模型在多个循环深度上都接受 next-token 监督；它被用来解释为什么浅层隐状态会携带未来 token 的信息，但“带有信息”和“已经会读出多个位置”不是同一件事，读出适配仍然必要。

这两个机制在比较时要分开：deep prefix cache 是验证阶段已经付出的计算，使用它的边际成本主要是读取；all-depth training 是基础模型的预训练性质，改变它需要重新预训练，不能靠 adapter 训练替代。Floodgates 的受控比较显示，不同模型对深前缀缓存的未训练可用性不同，训练 adapter 后才会出现稳定的收益；这说明该机制更适合作为“循环模型 + 读出适配”的组合来理解，而不是单独归因于缓存深度。Ouro 的 all-depth 预测（每一步都接 LM 头）与 4 步循环是 Floodgates 浅循环多 token 草稿的基础；Ouro 的 Table 14 还显示循环步的 KV cache 是 4 份，末步共享只在解码阶段可行。

Huginn 不属于 all-depth 这一类：它只在最终 coda 输出上算 next-token loss，没有每步 LM 头；训练时随机采循环深度的目的是覆盖最终输出，而不是让每个浅层都成为可解码的“未来 token 读出器”。这使 Huginn 的浅循环草稿假设更需要额外的读出训练；它 §5 只提出设计，没有给出浅层是否能读多个未来 token 的证据。把 Huginn 与 Ouro 放在同一条“浅循环做 draft”线上时，必须区分“训练时见过多个深度”和“每个深度都被监督成可读出”。


### 3. 为什么循环模型的草稿更容易和高并发 serving 发生冲突

循环模型的每个循环深度通常都有自己的前缀缓存。把不同循环深度的 token 放进同一个 batch（深度流水线）会提高并行度，但也会让每个请求同时维护多份缓存，在高并发下把内存带宽推到瓶颈。按块草稿、一次验证的方式不需要把不同深度的 token 混批，因此更容易和“跨循环共享缓存”这类模型侧优化组合；代价是放弃了部分“下一 token 的循环与当前 token 的验证重叠”的并行度。这个取舍属于系统层，不能只看单请求加速。Ouro 的 Table 14 已经把 4× cache 问题量化；Floodgates 的 serving 证据进一步说明深循环缓存与 batch 组织的代价。

Huginn 的 Table 8/9 给了一个不同的缓存证据：在 MT-Bench 1-turn 与 GSM8K 8-way CoT 上，`compress-s16`/`s4`/`s8` 的准确率接近 baseline；但公开代码的 `s` 是核心层缓存槽位数（s=4 约等于保留 1 个 loop），不是“16 个 loop”，且 adaptive 路径 batch=1、没有 tokens/s 或显存实测。因此这条证据适合读成“模型侧用小槽位缓存覆盖多个循环、准确率没有明显崩”，不适合读成“生产服务已经能把 32 份 cache 压成 1 份并保持吞吐”。这也是 Topic 只做关联、不把 Huginn 登记为投机解码 Paper 的原因之一。


## 与投机推理领域的边界

Floodgates 的方法外壳是 self-speculative decoding：它有 draft、verify、accept，和投机解码的合同相同。它被放在 Loop Transformers 领域，是因为它的核心问题是循环模型的浅循环读出与循环模型的推理形态，而不是再造一个通用 drafter。Huginn 与 Ouro 的 canonical owner 也在本领域；Huginn §5 的 self-speculative 与 Ouro §7.3 的自投机都只是设计，没有实验，因此不把 Huginn/Ouro 登记为 speculative_decoding Paper。投机解码领域的通用合同、EAGLE/DFlash 等独立 drafter、LoopSpec/WaveFront 等循环模型解码方法，仍由 `speculative_decoding` 领域维护；本领域只保留循环模型一侧的机制判断，并通过本 Topic 与它们交叉引用。

已有的 canonical 条目：

- [Huginn](../papers/huginn.md)：本领域的循环深度基础论文，提供 3.5B/800B 的 prelude–core–coda、随机深度、截断反传、零样本退出、KV cache 共享与 1024 步稳定性；§5 的自投机是设计，不是实验。
- [Ouro](../papers/ouro.md)：本领域的循环语言模型基础论文，提供 1.4B/2.6B 架构、4 步循环、退出门与 KV cache 证据；§7.3 的自投机是设想，不是实验。
- [Floodgates](../papers/floodgates.md)：本领域的 self-speculative 方法论文，提供浅循环多 token 草稿、验证与 serving 证据。
- [DLoop](../../speculative_decoding/papers/dloop.md)：投机解码领域中把多个 drafting stage 合并到一次无损验证的 looped speculative decoding 工作。
- [D-Loop](../../speculative_decoding/papers/d-loop.md)：共享 backbone、按前缀条件化重构后缀的 looped diffusion drafting 工作。
- [Reasoning with Latent Thoughts](../../llm_foundations/papers/reasoning-with-latent-thoughts.md)：循环 Transformer 的推理/潜在思维方向，提供“循环深度 vs 参数量”的问题背景。

这些条目分别在各自领域保持 canonical owner；本 Topic 不复制它们的分析，也不改变 Ouro/Floodgates 的领域归属。

## 需要持续观察的开放问题

1. **all-depth training 与多 token 读出的直接消融**：在没有 all-depth supervision 的循环基础模型上，mask 槽位 + adapter 是否仍能学到多 token 草稿，还是必须依赖预训练时的浅层监督？
2. **training-free 与 trained 的边界**：如果只允许训练极小的读出适配，循环模型的草稿能力下限在哪里？如果允许重新预训练基础模型，能否把多 token 读出做进预训练目标？
3. **lossless 的数值合同**：算法上的无损合同和 bf16/特定内核下的逐位一致是两件事；服务系统要采用哪一层合同，取决于接受规则、内核归约顺序和是否允许与逐 token 解码出现极小的概率偏差。
4. **缓存共享的系统边界**：跨循环共享缓存能在哪些模型上保持准确率、在哪些模型上会改变质量？这与循环块的位置（整栈循环 vs prelude/core/coda）和验证深度的关系尚未系统化。
5. **per-token 早退与块草稿的组合**：Ouro 的门是 token 级深度分配，Huginn 的零样本 KL 退出是 token 级收敛判据，Floodgates 是块级并行草稿；三者都在选择“少算”，但一个改深度、一个改草稿长度，服务系统需要同时调度这些预算。Huginn 的 adaptive 路径 batch=1、无端到端延迟，正好说明这个组合还没有被系统化。
6. **最终输出监督 vs all-depth 监督对浅层草稿的影响**：Huginn 只在最终 coda 输出上算 loss，Ouro 每步都有 LM head；在“浅循环要读多个未来 token”的任务上，哪一种预训练目标更有利？这需要同架构、同 token 预算的对照，不能只比较各自论文里的速度。

## 证据边界

本 Topic 只陈述跨论文的概念关系与问题边界，不把某篇论文的加速数字当作通用事实。Huginn 的模型、数据、深度、KV cache、吞吐与代码证据见 [Huginn 精读](../papers/huginn.md)；Ouro 的模型、数据、深度、KV cache 与代码证据见 [Ouro 精读](../papers/ouro.md)；Floodgates 的模型、任务、batch size、硬件、代码与检查点证据见 [Floodgates 精读](../papers/floodgates.md)；投机解码的通用比较见 [Speculative Decoding README](../../speculative_decoding/README.md)。
