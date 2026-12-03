# 多模态生成 Paper 评测索引

> [!info] 文档关系
> - 文档类型：Evidence
> - 领域入口：[README](../README.md)
> - 上位汇总：[Diffusion evolution](../surveys/diffusion-evolution.md)
> - 分类说明：[Benchmark 任务目录](../topics/generation-benchmarks.md)
> - 证据资产：无

范围：截至 2026-12-03，本域 [22 篇 canonical Paper](../README.md#文档索引)；逐篇以已有精读的实验段、表格和证据边界核对。下表列的是**确认在精读中出现的主要评测**，不是论文全文的所有附录指标。“数据集 + 指标”“公开 benchmark”“作者协议”“系统测量”分开记录；空缺表示现有精读没有足够证据，不能据此断言原论文未做评测。跨域 dNaViT 的生成榜单见[专题说明](../topics/generation-benchmarks.md#任务目录)，不计入这 22 篇。

| Paper | 主要任务与确认的评测 | 证据位置与口径 |
|---|---|---|
| [LDM](../papers/ldm.md) | 图像生成：LSUN-Bedrooms 等数据集上的 FID；训练成本、样本吞吐 | Table 18 与[实验讨论](../papers/ldm.md#实验结果与证据边界)；跨系统训练配置不完全一致 |
| [DiT](../papers/dit.md) | ImageNet 256/512 类别条件生成：FID-50K、precision/recall；模型 FLOPs | Tables 2–3；[实验段](../papers/dit.md#5-实验与收益归因)；不是文本生图 |
| [Transfusion](../papers/transfusion.md) | 图像生成 FID/CLIP、图像描述 CIDEr、语言任务指标 | Table 3/5/8 与[机制对照](../papers/transfusion.md#5-实验结果与证据归因)；混合生成/理解任务 |
| [DC-AE](../papers/dcae.md) | ImageNet 重建 rFID/PSNR/SSIM/LPIPS；ImageNet 生成 FID；吞吐/延迟/显存 | Tables 1–3；[实验段](../papers/dcae.md#5-实验结果与归因)；rFID 与生成 FID 分开 |
| [PixelDiT](../papers/pixeldit.md) | ImageNet 256/512 类别条件生成 gFID | Tables 2–3/5；[实验段](../papers/pixeldit.md#实验结果与证据边界) |
| [BAGEL](../papers/bagel.md) | GenEval 文本生图；GEdit-Bench 与作者 IntelligentBench 编辑；MMBench/MMMU/MathVista 等理解 | Tables 4–8；[主结果](../papers/bagel.md#5-实验结果与证据归因)；带提示词改写的 GenEval 需另列 |
| [HunyuanVideo 1.5](../papers/hunyuanvideo-1-5.md) | T2V/I2V：作者五维绝对评分、GSB 人评胜率；延迟/显存 | §5、Tables 4–5；提示词与原始评分未公开，不能当公共榜单 |
| [SANA-Video 2.0](../papers/sana-video-2.md) | 视频质量对照与 720p/8 秒端到端生成时间；具体质量 benchmark 名称待源表复核 | Tables 4/6 与[实验讨论](../papers/sana-video-2.md#实验结果与判断)；现有精读保留系统时间，未保留完整质量榜单 |
| [Helios](../papers/helios.md) | 实时视频生成：单 H100 端到端 FPS；组件质量消融 | Tables 3/5 与[实验讨论](../papers/helios.md#实验结果与判断)；具体质量榜单名称待源表复核 |
| [Vega](../papers/vega.md) | VBench/VBench++ 视频生成；四项理解基准与 token 敏感性 | Tables 3–5；[证据边界](../papers/vega.md#判断与边界)；理解结果为统一模型补充，不是生成指标 |
| [MAGI-1](../papers/magi-1.md) | VBench-I2V、Physics-IQ；首块/后续块延迟 TTFC/TPOC | §6、Table 6；[质量与延迟](../papers/magi-1.md#5-实验证据与收益归因) |
| [MAGI-2 Preview](../papers/magi-2-preview.md) | 未公开可核验质量主表、受控消融或完整训练效率曲线 | [资料状态](../papers/magi-2-preview.md#资料与修订)；不纳入榜单排名 |
| [Cosmos 3](../papers/cosmos-3.md) | PAIBench 的 T2V/I2V Physical AI Domain/Quality；DOVER 视觉质量与运动忠实度；训练/serving 性能 | Tables 28–30、Figure serving latency；[消融](../papers/cosmos-3.md#5-质量与系统证据)；Domain 不等于物理闭环成功率 |
| [EchoWM](../papers/echowm.md) | WBench Navigation；SANA-WM-Bench；VBench 与相机姿态误差、长时漂移 | Tables 3–6；[实验段](../papers/echowm.md#5-实验结果与证据归因)；音频主指标不足 |
| [LongLive-2.0](../papers/longlive-2-0.md) | VBench、VBench-Long；端到端 FPS、延迟和显存 | Tables 1–7；[完整决策字段](../papers/longlive-2-0.md#table-4vbench完整决策字段)；时长/精度需匹配 |
| [Causal-rCM](../papers/causal-rcm.md) | Wan2.1 T2V 上 VBench；FPS、延迟、NFE | Table 4/5、Figure 6；[实验段](../papers/causal-rcm.md#5-实验与收益归因)；迭代数优势不等于训练时间优势 |
| [Sparse VideoGen](../papers/sparse-videogen.md) | VBench 子项；对原 dense 视频的 PSNR/SSIM/LPIPS；端到端与 kernel 延迟 | Tables 1–3、Figure 8；[实验段](../papers/sparse-videogen.md#5-实验结果与收益归因) |
| [Sparse VideoGen2](../papers/sparse-videogen2.md) | VBench；对 dense 的 PSNR/SSIM/LPIPS；attention recall/density、kernel 工作量和延迟 | Tables 1/6、Figure 7；[实验段](../papers/sparse-videogen2.md#5-实验结果与收益归因) |
| [Jenga / TokenCarve](../papers/jenga.md) | VBench、CLIP 与 70 份问卷；DiT 时间/PFLOPs | Tables 1/3；[实验段](../papers/jenga.md#5-实验结果与收益归因)；问卷无置信区间 |
| [FEB-Cache](../papers/feb-cache.md) | ImageNet FID/sFID/IS/precision-recall；PixArt 图像 CLIP；CogVideoX VBench；延迟 | Tables 1–9；[评测设置](../papers/feb-cache.md#5-实验结果与收益归因)；缓存质量须与速度合看 |
| [SwiftFusion](../papers/swiftfusion.md) | DiT 跨机 attention/通信和训练 step 延迟；未保留独立生成质量榜单 | Figure 10/12；[证据边界](../papers/swiftfusion.md#5-实验结果与收益归因)；属于系统 benchmark |
| [Qwen-Image-2.0](../papers/qwen-image-2-0.md) | 图像生成/编辑系统与 VAE 重建、4 NFE 蒸馏；现有精读未保留可核验的公开质量榜单名称 | Table 1、Figure 11；[证据边界](../papers/qwen-image-2-0.md#实验结果与判断)；需回原报告核验完整评测协议 |

## 阅读与维护规则

- **同名不同版先分开**：GenEval/GenEval2、VBench/VBench++/VBench-Long，以及 T2V/I2V split 不合并成一个分数。
- **模型质量与系统效率配对**：缓存、稀疏 attention、少步蒸馏论文至少同时看质量退化和端到端时间；kernel 微基准不可直接代替整机收益。
- **自建协议单列**：GSB、私有人评、作者 IntelligentBench 需要记录提示词、裁判、样本量与置信区间；缺失时只作论文内观察。
- **新增 Paper**：先查[覆盖矩阵](../../../00_meta/research-paper-coverage-matrix.md)，再补本表，并把任务/版本/指标/协议限制写回对应 Paper。
