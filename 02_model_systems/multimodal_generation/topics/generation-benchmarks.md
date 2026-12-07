# 多模态生成 Benchmark：按任务与证据口径选用

> [!info] 文档关系
> - 文档类型：Topic
> - 领域入口：[README](../README.md)
> - 上位汇总：[Diffusion evolution](../surveys/diffusion-evolution.md)
> - 数据集结果：[按数据集查看多模态生成 Benchmark](../../../99_references/datasets/multimodal-generation-benchmarks.md)
> - 证据资产：无

这里的“benchmark”严格指有明确任务、样本/提示词和评分协议的评测集。FID、FVD、PSNR、VBench 分数、每秒帧数等是**指标**；ImageNet、COCO 等是**数据集**；“在 ImageNet 上报告 FID”才构成可解释的评测设置。部分技术报告使用未公开提示词或私有人评，不能与可复现的公开 benchmark 等同。以下目录基于本域已整理的 canonical Paper，不是全行业所有榜单的穷举；已核验数值按数据集归档于[多模态生成 Benchmark 结果页](../../../99_references/datasets/multimodal-generation-benchmarks.md)。

## 任务目录

| 问题 | 常见 benchmark / 评测设置 | 主要读数 | 使用边界与本库例子 |
|---|---|---|---|
| 文本生图是否遵循对象、数量与关系 | GenEval；GenEval2 | 组合指令正确率或综合得分 | GenEval 与 GenEval2 的题集、评分器不同，不能把分数直接并列；见 [BAGEL](../papers/bagel.md)、[dNaViT 跨域精读](../../multimodal_understanding/papers/dnavit.md) |
| 图像质量与文本渲染如何 | Qwen-Image-Bench、LongText-Bench、SpatialGenEval | 综合质量、长文本绘制、空间关系 | 子维度和评审模型会改变结论；这些榜单在 [dNaViT 跨域精读](../../multimodal_understanding/papers/dnavit.md) 的生成表中出现，属跨域补充 |
| 指令编辑是否保留原图并完成修改 | GEdit-Bench、IntelligentBench | 指令遵循、语义一致性、感知质量 | IntelligentBench 是作者提出且使用模型裁判；GEdit 不应拿来代替无参照 T2I 质量；见 [BAGEL](../papers/bagel.md) |
| 视频生成的视觉质量、运动与条件遵循 | VBench、VBench++、VBench-Long | 质量/语义/运动子维度；长时一致性 | 版本、T2V/I2V、时长、分辨率、提示词不同就不是同一赛道；见 [MAGI-1](../papers/magi-1.md)、[LongLive-2.0](../papers/longlive-2-0.md)、[Vega](../papers/vega.md) |
| 视频是否遵守物理或交互控制 | Physics-IQ、PAIBench、WBench Navigation、SANA-WM-Bench | 物理现象、Physical AI 场景、导航交互、相机轨迹误差 | 视频观感高不等于物理正确或闭环控制成功；见 [MAGI-1](../papers/magi-1.md)、[Cosmos 3](../papers/cosmos-3.md)、[EchoWM](../papers/echowm.md) |
| 视觉编码器能否保留原图 | ImageNet、TokBench 上的重建协议 | rFID、PSNR、SSIM、LPIPS、文字/人脸相似度 | 重建不是从文本生成新图；rFID 与生成 FID 的比较对象不同；见 [DC-AE](../papers/dcae.md)、[dNaViT 跨域精读](../../multimodal_understanding/papers/dnavit.md) |
| 类别条件图像生成的分布质量 | ImageNet 256/512；LSUN 等数据集上的生成协议 | FID-50K、sFID、IS、precision/recall | 必须固定生成样本数、分辨率、条件、采样步数与特征提取实现；见 [DiT](../papers/dit.md)、[LDM](../papers/ldm.md)、[PixelDiT](../papers/pixeldit.md) |
| 视频加速后是否接近原模型 | 相同提示词/种子下的 dense 输出对照，辅以 VBench | PSNR、SSIM、LPIPS、VBench 与延迟 | 与 dense 输出相似并不等于生成视频本身优质；见 [Sparse VideoGen](../papers/sparse-videogen.md)、[Sparse VideoGen2](../papers/sparse-videogen2.md) |

## 指标不要混用

| 指标族 | 测量对象 | 不能推出什么 |
|---|---|---|
| FID / sFID / FVD | 生成样本与参考数据的分布差异；FVD 面向视频时空特征 | 单样本指令遵循、文字正确性、物理因果性 |
| rFID、PSNR、SSIM、LPIPS | 原图/原视频与其重建或加速输出的差异 | 无条件生成质量；rFID 不是生成 FID |
| CLIP 类相似度、CIDEr | 图文或图像描述的一致性 | 美学、复杂关系准确性或人类偏好 |
| VBench 分项、GenEval、GEdit | 对应任务协议内的能力 | 跨版本、跨任务、跨提示词协议的绝对排名 |
| 人评胜率、GSB | 指定提示词/参照模型下的人类成对偏好 | 未公开提示词和原始标注时的可复现排名；见 [HunyuanVideo 1.5](../papers/hunyuanvideo-1-5.md) |
| FPS、延迟、首块时间、稳态块时间、NFE、峰值显存 | 运行系统的成本；NFE 是模型调用次数 | 单独的画质或真实用户体验；首块时间与稳态吞吐也不是同一量 |

## 对比论文时的最小记录

每个分数应同时记录：**任务与输入模态、benchmark 版本和 split、提示词/样本数、输出分辨率与时长、采样步数和引导设置、评分器/人评协议、模型与硬件、是否含编码/解码耗时**。缺任一关键项时，只把表格视为该论文协议内的结果，不做跨论文精确排名。逐项模型分数与评测前提见[按数据集组织的结果页](../../../99_references/datasets/multimodal-generation-benchmarks.md)。
