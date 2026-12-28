# FuseSpec Figure Inventory

> [!info] 文档关系
> - 文档类型：Evidence
> - 领域入口：[Speculative Decoding README](../README.md)
> - 上位汇总：[Speculative Decoding evolution](../surveys/evolution.md)
> - 证据资产：`../assets/papers/fusespec/`
> - 相关文档：[FuseSpec Paper](../papers/fusespec.md)

论文：*FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding*，arXiv:2612.37709v1，2026-12-22，26 页。来源 PDF 页面尺寸均为 595.28 × 841.89 pt；所有裁图从该版本 PDF 以 300 dpi 渲染，坐标使用 PDF 点 `(x0,y0,x1,y1)`，像素尺寸按 300 dpi 记录。裁图均保留原编号对象的完整 caption，且只包含一个编号对象。

| Paper | Object | Source / page | Caption | Crop / bbox | Usage | QA |
| --- | --- | --- | --- | --- | --- | --- |
| fusespec — arXiv:2612.37709v1 | Figure 1 | PDF p. 1；source-page 595.28×841.89 pt | FuseSpec overview. Left: FuseSpec achieves up to 14–43% higher acceptance lengths per target-model forward than prior drafters on SPEED-Bench across 8B–27B target models in BF16 with greedy decoding while using ≥34% fewer additional parameters than DSpark. Middle: FuseSpec achieves up to 52% faster decoding than prior drafters on a single GB200 GPU using FP8 with concurrency 1 on SPEED-Bench across input context lengths on Qwen3.8-27B. Right: FuseSpec verifies the current proposal and prepares next-round drafts from selected prefixes in one shared forward pass, retaining the accepted prefix and its aligned draft. | `../assets/papers/fusespec/fig1-overview-caption.png`；bbox `(49.0,357.7,536.5,610.1)`；2032×1053 px | 问题场景后的总体主张；Figure 1 的三面板把接受长度、速度和融合前向放在一起 | Contact-sheet 初筛后逐图原分辨率检查；首轮 crop 左侧带入了 arXiv 竖排标识，已把 x0 从 33.6 改到 49.0；复核无页眉、无竖排标识、无正文段落，caption 完整，边界紧；通过 2026-12-28 |
| fusespec — arXiv:2612.37709v1 | Figure 2 | PDF p. 3；source-page 595.28×841.89 pt | Overview of FuseSpec inference. (1) A lightweight micro-verifier reuses draft features to predict provisional acceptance lengths for next-round drafting. (2) The shared backbone verifies the current proposal while simultaneously drafting continuations from the provisionally accepted prefixes. The draft adapter is disabled on verification rows and enabled on drafting rows. (3) Exact verification advances the committed context; the draft rooted at the longest compatible prefix and its features are reused for the next round. | `../assets/papers/fusespec/fig2-inference-overview-caption.png`；bbox `(59.0,86.0,536.3,345.9)`；1990×1084 px | 方法总览与算法阅读路径；在“机制”开头作为 reader-usable overview | 逐图原分辨率检查；三步编号、验证/草拟行颜色图例、micro-verifier 与恢复箭头均完整；caption 完整，无页眉/邻段，边界紧；通过 2026-12-28 |
| fusespec — arXiv:2612.37709v1 | Figure 3 | PDF p. 5；source-page 595.28×841.89 pt | Attention mask for proposal length B = 3 and selected prefix lengths k̂₁ = 1 and k̂₂ = 3. Verification rows x¹:³ retain causal attention. Each next-round drafting branch attends only to the cached prefix c, its selected proposal prefix x¹:ᵏ̂ⁱ, and all query rows within its own branch. | `../assets/papers/fusespec/fig3-attention-mask-caption.png`；bbox `(59.0,82.0,295.1,330.0)`；985×1034 px | 结构化掩码的行列关系；在式 (3) 后的注意力解释处 | 逐图原分辨率检查；首轮 crop 顶部裁掉了 “Cache” 标签上缘，已把 y0 从 89.8 改到 82.0；复核 Cache、行组标签、色块、完整 caption 均在；无页眉/右栏正文；通过 2026-12-28 |
| fusespec — arXiv:2612.37709v1 | Figure 4 | PDF p. 5；source-page 595.28×841.89 pt | Latency–acceptance trade-off versus parallel draft count M for Qwen3-14B FP8. We plot GSM8K acceptance per target forward τ against profiled decoding-round latency. Points correspond to M = 1, . . . , 8 parallel drafts; green stars highlight preferred configurations. | `../assets/papers/fusespec/fig4-draft-budget-tradeoff-caption.png`；bbox `(302.0,131.0,536.3,345.0)`；977×893 px | 并行草稿数 M 的边际收益递减；与 Figure 9 的吞吐对照 | 逐图原分辨率检查；曲线、绿色星标、M=1…8、标注文字与 caption 完整；无页眉/邻栏正文，边界紧；通过 2026-12-28 |
| fusespec — arXiv:2612.37709v1 | Figure 5 | PDF p. 10；source-page 595.28×841.89 pt | Average acceptance length τ per target forward pass across SPEED-Bench categories: greedy decoding. All methods are train-matched. Targets and drafters use BF16. | `../assets/papers/fusespec/fig5-domain-acceptance-caption.png`；bbox `(59.4,82.0,537.6,386.6)`；1993×1270 px | 11 个领域和 4 个目标的跨域结果；支持多语言域增益 | 逐图原分辨率检查；四个面板、11 个领域、图例、数值标签、Avg 柱和 caption 完整；无页眉/正文，边界紧；通过 2026-12-28 |
| fusespec — arXiv:2612.37709v1 | Figure 6 | PDF p. 11；source-page 595.28×841.89 pt | Decoding speed (tokens/s) versus input length on SPEED-Bench. Drafters use FP8 on a GB200 with concurrency 1. Methods are train-matched with verification width ≤16 tokens. | `../assets/papers/fusespec/fig6-decoding-speed-caption.png`；bbox `(59.4,82.0,536.0,254.1)`；1987×718 px | 长上下文吞吐曲线；与 Table 6(a) 的数值结果并列 | 逐图原分辨率检查；四个目标面板、对数 x 轴、数值增益标签与 caption 完整；无页眉/正文；通过 2026-12-28 |
| fusespec — arXiv:2612.37709v1 | Figure 8 | PDF p. 11；source-page 595.28×841.89 pt | Ablation against sequential self-speculative decoding on Qwen3-14B. All methods are train-matched. We report speedups on SPEED-Bench throughput split with FP8 serving on a single GB200 GPU at concurrency 1. | `../assets/papers/fusespec/fig8-sequential-ablation-caption.png`；bbox `(302.1,269.5,538.7,522.2)`；987×1054 px | 融合前向相对串行自投机的接受长度/吞吐对照；并用于说明 τ 的分母效应 | 逐图原分辨率检查；上/下两面板、AR/DSpark/w/o fusion/FuseSpec 图例与完整 caption 均在；无 Figure 6 caption 或正文，边界紧；通过 2026-12-28 |
| fusespec — arXiv:2612.37709v1 | Figure 9 | PDF p. 22；source-page 595.28×841.89 pt | Selective next-round drafting ablation on Qwen3-14B. Acceptance length per target forward and decoding speedup over AR at 16K and 32K input lengths. FuseSpec w/o fusion uses separate drafting and verification passes; FuseSpec w/o selective drafting retains fusion but prepares a single fixed-prefix continuation. Evaluation uses greedy decoding with FP8 serving on a single GB200 GPU at concurrency 1. Results are averaged across entropy groups. | `../assets/papers/fusespec/fig9-selective-ablation-caption.png`；bbox `(301.9,82.0,537.8,437.1)`；984×1481 px | 选择性草拟本身的代价与收益；说明接受长度 +20–25% 只带来 1.5–4.8% 吞吐 | 逐图原分辨率检查；两组柱、三色图例、完整 caption 与 16K/32K 标签均在；无页眉/邻段，边界紧；通过 2026-12-28 |

## 未作为裁图嵌入的原文对象

| Object | 处理方式 | 理由 |
| --- | --- | --- |
| Table 1 | 在 Paper 中以 Markdown 重排 5 行，保留完整 caption | 数值少，重排后可直接检索；原文 caption 已保留 |
| Table 2 | 在 Paper 中以 Markdown 重排 4 行，保留完整 caption | 参数规模是短表，重排更利于比较 |
| Table 3 | 在 Paper 中以 Markdown 重排 24 个数据行，保留完整 caption | 是 greedy 主结果，必须逐目标给出；重排便于核对 `τ` 与上下文列 |
| Table 4 | 只保留方向性结论和 29–59% 区间 | 与 Table 3 的排序一致，且非贪心是补充稳健性；完整 15 单元表留在原文 p. 8 |
| Table 5 | 保留平均值、表现差距和三个例外；完整 9 个 benchmark 列留在原文 p. 9 | 平均优势需要，但 27B 的例外必须单独呈现；不复制全部 24 行 |
| Table 6 | 在 Paper 中重排 (a) 平均吞吐 8 行；保留 (b) 低熵结论 | (a) 是主结果；(b) 是同一趋势的低熵切片；避免重复 16 行 |
| Table 7 | 在正文说明微验证器和二元头的结构；不复制整表 | 与 Table 2 和 B.1.1 的架构段落重复 |
| Table 8 | 在 Paper 中以 Markdown 重排 4 行，保留完整 caption | 说明微验证器开销；数值少 |
| Table 9–11 | 在正文给出关键数字 | 训练消融的完整表与 §4.4/G 的文字重复；关键方向已保留 |
| Figure 7 | 不作为裁图嵌入 | 现成检查点的速度曲线是次要稳健性结果；主结论由 Figure 6 和 Table 6 的训练匹配对照支撑，正文已说明其边界 |
| Figure 10 | 不作为裁图嵌入 | 轮延迟随 M 的趋势与 Figure 4/Figure 8 重复；论文的主要结论不需要再嵌入一张 4 目标曲线 |
| Table 12–13 | 不作为裁图嵌入 | 附录的 15 单元全量接受长度表与 Table 3/4 同向，主表和定性图已覆盖决策相关结论 |

## 评审者生成图

本文不生成新的算法图。原论文 Figure 2 已给出输入、推理阶段、验证/草拟边界和恢复动作，足以作为 reader-usable overview；Figure 1 补充接受长度/速度/融合前向的总体主张。两张均为论文原始证据，不是生成图。所有裁图逐张检查过完整 caption、单一编号对象、紧边界、无页眉/页脚/邻段；contact sheet 仅用于批量初筛，不替代逐图原分辨率检查。
