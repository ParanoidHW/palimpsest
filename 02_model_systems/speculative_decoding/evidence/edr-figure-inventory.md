# EDR Figure Inventory

> [!info] 文档关系
> - 文档类型：Evidence
> - 领域入口：[Speculative Decoding README](../README.md)
> - 上位汇总：[Speculative Decoding evolution](../surveys/evolution.md)
> - 证据资产：`../assets/papers/edr/`
> - 相关文档：[EDR Paper](../papers/edr.md)

| Paper | Object | Source / page | Caption | Crop / bbox | Usage | QA |
| --- | --- | --- | --- | --- | --- | --- |
| edr — *Training Parallel Speculative Draft Models by Directly Minimizing Expected Decoding Rounds*, arXiv:2610.10411v1 | Table 1 | PDF p. 11；source-page 612×792 pt | Table 1: Drafter training objectives as instances of the template in (21). | `../assets/papers/edr/table1-training-objectives-caption.png`；PDF point bbox `(80,76,532,450)`；rendered at 2.5× to 1130×935 px | 三类训练目标的共同三列分解；嵌入 Paper “局部代价与 EDR” 一节 | Contact-sheet triage followed by 100% individual inspection on 2026-12-21; one numbered table, full caption and all columns, no page header/footer or neighboring paragraph; caption begins above the table and is not truncated; passed |
| edr — *Training Parallel Speculative Draft Models by Directly Minimizing Expected Decoding Rounds*, arXiv:2610.10411v1 | Table 2 | PDF p. 13；source-page 612×792 pt | Table 2: One-epoch finetuning results. We report mean accepted length (MAL; higher is better) after one epoch of draft-model finetuning. Target and draft sampling configurations in evaluation are the same as in training. Block size B = 7 for all drafters. Bold marks the best finetuned result. | `../assets/papers/edr/table2-one-epoch-mal-caption.png`；PDF point bbox `(66,71,546,237)`；rendered at 2.5× to 1200×416 px | 九基准主结果与 EDR/E2E/原始草稿器对照；嵌入 Paper “实验” 一节 | First crop clipped the leftmost caption letter; recropped with 6 pt left margin and re-inspected. Full caption, both target groups, all nine columns and the block-size header are visible; no page header/footer or following paragraph; passed 2026-12-21 |
| edr — *Training Parallel Speculative Draft Models by Directly Minimizing Expected Decoding Rounds*, arXiv:2610.10411v1 | Algorithm 1 | PDF p. 7；source-page 612×792 pt | Algorithm 1 One EDR training step (sg(·) denotes the stop-gradient operator). | `../assets/papers/edr/algorithm1-edr-training-step-caption.png`；PDF point bbox `(66,68,546,224)`；rendered at 2.5× to 1200×390 px | 采样、所有状态统计、无梯度占用/价值递推和 TD 损失；嵌入 Paper “训练” 一节 | Contact-sheet triage and 100% inspection; full caption, all eight algorithm lines and the stop-gradient note are present; no page header, preceding text or neighboring equation; passed 2026-12-21 |
| edr — *Training Parallel Speculative Draft Models by Directly Minimizing Expected Decoding Rounds*, arXiv:2610.10411v1 | 整理图：EDR 总览 | 本助手依据论文 §3 与 Algorithm 1 绘制；不是原论文图 | 整理图：EDR 训练目标的状态、占用、代价与 TD 梯度；图中保留输入、状态、占用/价值、TD 梯度和输出，底部标注证据边界 | `../assets/papers/edr/algorithm-analysis.png`；1792×1008 px | 读者入口；嵌入 Paper 开头“读法”一节，说明训练期与推理期的边界 | 本环境未配置 `OPENROUTER_ICU_API_KEY`，也未安装 imagegen 或同类图像生成 skill；改用 Pillow 确定性绘制。全分辨率检查：标题、五阶段文本、箭头、证据边界和底部说明均在画布内，无文字溢出、伪模块或虚构数字；图中所有数字均由正文 Table 2 与代码核对推得；标注为整理图；passed 2026-12-21 |

## Notes

- 所有原论文图像都是锁定 v1 PDF 的页面紧裁剪，不是作者提供的独立图片文件。论文没有编号 Figure；可视证据对象是 Table 1、Table 2 和 Algorithm 1。
- Table 1 采用 PDF point 坐标 `(x0,y0,x1,y1)`，以 2.5× 渲染；Table 2 的第一次裁剪因左侧 caption 字母被切掉而重裁，这是交付前记录的一次 QA 失败和修复。Algorithm 1 无图例或坐标轴，但完整保留了算法标题、require 行和八行正文。
- Table 3（训练超参数，Appendix D）没有单独裁剪：它内容很少，已在 Paper 中逐项复述为 Markdown，不构成视觉证据缺口。除此之外没有遗漏的决定性 Figure/Table。
- 正式 Paper 只引用 `assets/papers/edr/` 中通过 QA 的原尺寸资产；没有把整页 PDF、批量初筛图或过程渲染图提升为正式图像。
