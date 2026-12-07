# 多模态生成 Paper 评测索引

> [!info] 文档关系
> - 文档类型：Evidence
> - 领域入口：[README](../README.md)
> - 上位汇总：[Diffusion evolution](../surveys/diffusion-evolution.md)
> - 分类说明：[Benchmark 任务目录](../topics/generation-benchmarks.md)
> - 证据资产：无

范围：截至 2026-12-07，本域 [22 篇 canonical Paper](../README.md#文档索引)；逐篇以已有精读的实验段、表格和证据边界核对。下表列的是**确认在精读中出现的主要评测**，不是论文全文的所有附录指标。“数据集 + 指标”“公开 benchmark”“作者协议”“系统测量”分开记录；空缺表示现有精读没有足够证据，不能据此断言原论文未做评测。跨域 dNaViT 的生成榜单见[专题说明](../topics/generation-benchmarks.md#任务目录)，不计入这 22 篇。

| Paper | 主要任务与确认的评测 | 证据位置与口径 |
|---|---|---|
| [LDM](../papers/ldm.md) | 图像生成：LSUN-Bedrooms 等数据集上的 FID；训练成本、样本吞吐 | Table 18 与§5 主结果；跨系统训练配置不完全一致 |
| [DiT](../papers/dit.md) | ImageNet 256/512 类别条件生成：FID-50K、precision/recall；模型 FLOPs | Tables 2–3；§5.1；不是文本生图 |
| [Transfusion](../papers/transfusion.md) | 图像生成 FID/CLIP、图像描述 CIDEr、语言任务指标 | Tables 3/5/8；§5.2；混合生成/理解任务 |
| [DC-AE](../papers/dcae.md) | ImageNet 重建 rFID/PSNR/SSIM/LPIPS；ImageNet 生成 FID；吞吐/延迟/显存 | Tables 1–3；§5.1；rFID 与生成 FID 分开 |
| [PixelDiT](../papers/pixeldit.md) | ImageNet 256/512 类别条件生成 gFID | Tables 2–3/5；§5.2 |
| [BAGEL](../papers/bagel.md) | GenEval 文本生图；GEdit-Bench 与作者 IntelligentBench 编辑；MMBench/MMMU/MathVista 等理解 | Tables 4–8；§5.1；带提示词改写的 GenEval 需另列 |
| [HunyuanVideo 1.5](../papers/hunyuanvideo-1-5.md) | T2V/I2V：作者五维绝对评分、GSB 人评胜率；延迟/显存 | §5、Tables 4–5；提示词与原始评分未公开，不能当公共榜单 |
| [SANA-Video 2.0](../papers/sana-video-2.md) | 视频质量对照与 720p/8 秒端到端生成时间；具体质量 benchmark 名称待源表复核 | Tables 4/6 与§3；现有精读保留系统时间，未保留完整质量榜单 |
| [Helios](../papers/helios.md) | 实时视频生成：单 H100 端到端 FPS；组件质量消融 | Tables 3/5 与§3；具体质量榜单名称待源表复核 |
| [Vega](../papers/vega.md) | VBench/VBench++ 视频生成；四项理解基准与 token 敏感性 | Tables 3–5 与§4；理解结果为统一模型补充，不是生成指标 |
| [MAGI-1](../papers/magi-1.md) | VBench-I2V、Physics-IQ；首块/后续块延迟 TTFC/TPOC | §5.1、Table 6 |
| [MAGI-2 Preview](../papers/magi-2-preview.md) | 未公开可核验质量主表、受控消融或完整训练效率曲线 | §0 资料状态；不纳入榜单排名 |
| [Cosmos 3](../papers/cosmos-3.md) | PAIBench 的 T2V/I2V Physical AI Domain/Quality；DOVER 视觉质量与运动忠实度；训练/serving 性能 | Tables 28–30、§5 与 serving latency 图；Domain 不等于物理闭环成功率 |
| [EchoWM](../papers/echowm.md) | WBench Navigation；SANA-WM-Bench；VBench 与相机姿态误差、长时漂移 | Tables 3–6、§5.1；音频主指标不足 |
| [LongLive-2.0](../papers/longlive-2-0.md) | VBench、VBench-Long；端到端 FPS、延迟和显存 | Tables 1–7；时长/精度需匹配 |
| [Causal-rCM](../papers/causal-rcm.md) | Wan2.1 T2V 上 VBench；FPS、延迟、NFE | Tables 4–5、Figure 6、§5.1；迭代数优势不等于训练时间优势 |
| [Sparse VideoGen](../papers/sparse-videogen.md) | VBench 子项；对原 dense 视频的 PSNR/SSIM/LPIPS；端到端与 kernel 延迟 | Tables 1–3、Figure 8、§5.1 |
| [Sparse VideoGen2](../papers/sparse-videogen2.md) | VBench；对 dense 的 PSNR/SSIM/LPIPS；attention recall/density、kernel 工作量和延迟 | Tables 1/6、Figure 7、§5.1 |
| [Jenga / TokenCarve](../papers/jenga.md) | VBench、CLIP 与 70 份问卷；DiT 时间/PFLOPs | Tables 1/3、§5.1；问卷无置信区间 |
| [FEB-Cache](../papers/feb-cache.md) | ImageNet FID/sFID/IS/precision-recall；PixArt 图像 CLIP；CogVideoX VBench；延迟 | Tables 1–9、§4.5；缓存质量须与速度合看 |
| [SwiftFusion](../papers/swiftfusion.md) | DiT 跨机 attention/通信和训练 step 延迟；未保留独立生成质量榜单 | Figures 10/12、§5.1；属于系统 benchmark |
| [Qwen-Image-2.0](../papers/qwen-image-2-0.md) | 图像生成/编辑系统与 VAE 重建、4 NFE 蒸馏；现有精读未保留可核验的公开质量榜单名称 | Table 1、Figure 11、§4；需回原报告核验完整评测协议 |

## 代表性指标结果（论文报告值）

以下汇总从本域精读的主结果与关键消融中摘录，链接回逐篇 Paper。分数只在**同一 benchmark 版本、split、分辨率/时长、提示词与评测协议**内有比较意义；“-”表示本索引没有可核验数值，不能解释为论文没测。指标方向：FID/rFID/LPIPS/误差越低越好；PSNR、SSIM、VBench/GenEval 等按各自定义通常越高越好；VBench-Long 平均排名越低越好。

### 图像生成与编辑

| Benchmark / 数据集与设置 | Paper 报告结果 | 口径与解释 |
|---|---|---|
| ImageNet 256 类别条件生成，FID | [DiT](../papers/dit.md)：DiT-XL/2-G **2.27**；[LDM](../papers/ldm.md)：LDM-4-G **3.60**。DiT Table 2 同时报 recall **0.57**、precision **0.83**。 | FID-50K；DiT 相对 LDM 的对照跨训练配方，且 DiT 结果含长训练、CFG 与 decoder。 |
| ImageNet 512 类别条件生成，FID | [DiT](../papers/dit.md)：DiT-XL/2-G **3.04**；[ADM-G+U](../papers/dit.md) **3.85**；StyleGAN-XL **2.41**。 | DiT 优于此前 diffusion baseline，但不是表中所有生成模型最低 FID。 |
| ImageNet 类别条件 pixel-space 生成，gFID | [PixelDiT](../papers/pixeldit.md)：256 **1.61**、512 **1.81**。 | 与 PixelFlow-XL/REPA 的对照未匹配模型规模、训练轮数、数据和 guidance，不能归因于取消 VAE。 |
| ImageNet 256，latent AE 压缩生成，CFG FID | [DC-AE](../papers/dcae.md)：UViT-H、30 NFE 下，SD-VAE-f8p2 **3.55** → DC-AE-f64p1 **3.01**；DiT-XL 对应 f8p2 **3.04** → f32p1 **2.84**。 | 生成 FID；不同压缩路径也改变 token 数与运行成本。不得与重建 rFID 混为一项。 |
| LSUN-Bedrooms 生成，FID | [LDM](../papers/ldm.md)：LDM-4 **2.95**；ADM **1.9**。 | 论文 Table 18 的异构系统比较；LDM 成本较低、吞吐较高，但 FID 数值更差。 |
| GenEval 文本生图 | [BAGEL](../papers/bagel.md)：base **0.82**；加 LLM prompt rewriter **0.88**；FLUX.1-dev **0.82**。 | 0.88 是模型加改写器的系统分数，不应记作 base BAGEL。 |
| GenEval2 / Qwen-Image-Bench / GEdit-Bench | [dNaViT](../../multimodal_understanding/papers/dnavit.md)：GenEval2 **49.5**（Qwen-Image **33.8**、Emu3.5 **25.4**）；Qwen-Image-Bench **52.17**（Qwen-Image-2512 **52.06**）；GEdit-Bench overall **7.30**（Qwen-Image-Edit / Emu3.5 **7.56 / 7.59**）。 | dNaViT 属跨域补充；GenEval 与 GenEval2 不同版，不能拼成同一排行。完整系统配置不匹配。 |
| GEdit-Bench（English overall） | [BAGEL](../papers/bagel.md)：**6.52**；Step1X-Edit **6.70**。 | 指令编辑分数，不代表无条件文生图质量。 |
| IntelligentBench（作者提出，GPT judge） | [BAGEL](../papers/bagel.md)：direct **44.9** → Self-CoT **55.3**。 | 同一模型推理模式比较；额外推理计算与模型裁判限制外推。 |
| ImageNet 重建，rFID | [DC-AE](../papers/dcae.md)：512 分辨率 f64c128 **0.22**（SD-VAE **16.84**）；f128c512 **0.23**（SD-VAE **100.74**）。 | 重建任务，不是生成 FID。 |
| TokBench 文字重建准确率 | [dNaViT](../../multimodal_understanding/papers/dnavit.md)：512² 下 G16/G64 **33.58% / 51.69%**；1024² 下 **45.05% / 63.08%**。 | 视觉 tokenizer 重建评测，不等于文本生图榜单；512² 小实例 G64 仅 **12.18%**。 |

### 视频生成、物理一致性与世界模型

| Benchmark / 设置 | Paper 报告结果 | 口径与解释 |
|---|---|---|
| VBench I2V | [MAGI-1](../papers/magi-1.md)：VAE 2× decoder Quality **82.44**、I2V score **96.12**；1× decoder **81.67 / 96.08**。 | I2V 指标；结果在不同子项上不全占优。 |
| VBench-T2V | [Causal-rCM](../papers/causal-rcm.md)：frame-wise 2-step 与 1-step 均 **84.63**，4-step **84.29**；chunk-wise 4-step **84.37**，2-step noisy-context **84.24**。 | 需连同 FPS/latency 和训练 preset 阅读；后两配置的吞吐为 17.4 与 25.6 FPS，不能只看质量分。 |
| VBench，CogVideoX 加速 | [FEB-Cache](../papers/feb-cache.md)：CogVideoX 50-step 原模型 **80.91**；FEB-Cache **78.79**。 | FEB-Cache 为 98.01 s，原模型 142.10 s；该分数是在质量与加速折衷下报告。 |
| VBench，稀疏 attention 加速 | [Jenga](../papers/jenga.md)：HunyuanVideo baseline **82.74**；AttenCarve-only **83.42**；ProRes-only **82.85**；AttenCarve+ProRes **84.65**；Jenga-Flash **82.73**。 | 组合行的 NFE、分辨率调度和稀疏率不同；Flash 的 8.83× 是组合系统结果。 |
| VBench-Long，60 秒 | [LongLive-2.0](../papers/longlive-2-0.md)：平均排名 **3.67**（越低越好），主体一致性 **97.48**、背景一致性 **97.00**、运动平滑 **98.86**。 | NVFP4 变体平均排名 **3.83**；与普通 VBench 或短视频结果不等价。 |
| Physics-IQ | [MAGI-1](../papers/magi-1.md)：V2V **56.02**、I2V **30.23**；VideoPoet V2V **29.50**。 | 模型规模、数据与训练目标未匹配；不能据此把差距因果归于 AR。 |
| WBench Navigation | [EchoWM](../papers/echowm.md)：EchoWM Average **81.7**；EchoWM-Flash **81.0**；次高基线 HiDream-O1-World **80.9**。 | EchoWM-Flash Interaction **87.9**，但 Consistency 从 base **89.8** 降为 **77.5**；综合分不代表每维领先。 |
| SANA-WM-Bench，961 帧 | [EchoWM](../papers/echowm.md)：Flash Simple/Hard VBench **80.13 / 81.06**；Hard rotation error **14.221°**。 | 长时控制/漂移 benchmark；不是短视频生成质量榜。未蒸馏 EchoWM 在 961 帧 Hard rotation error 为 **12.05°**。 |
| PAIBench，Reasoner 初始化消融 | [Cosmos 3](../papers/cosmos-3.md)：T2V Domain **73.7 → 75.7**（+2.0）；I2V Domain **80.0 → 80.8**（+0.8）；T2V Robot **66.5 → 71.3**（+4.8）。 | 相同 Nano 架构、从头训练与 90K iterations，只替换 understanding initialization；Domain 不等于真实机器人闭环成功率。 |

### 加速论文的 dense-output 对照（不是绝对生成质量）

| Paper / 模型 | 相对 dense 输出指标 | 同表系统结果 | 解释 |
|---|---|---|---|
| [Sparse VideoGen](../papers/sparse-videogen.md)，CogVideoX I2V/T2V、HunyuanVideo | Hunyuan FP8 PSNR **29.546 → 29.452**，LPIPS **0.127 → 0.128**。 | Hunyuan latency **2253 → 968 s**（含稀疏与 FP8 顺序优化）。 | PSNR/LPIPS 衡量对原 dense 输出的接近程度；非独立人评或绝对视频质量。 |
| [Sparse VideoGen2](../papers/sparse-videogen2.md)，Wan2.1 / HunyuanVideo | Wan I2V PSNR **24.059 → 26.562**；Wan T2V **22.989 → 25.808**；Hunyuan **29.157 → 30.452**（SVG → SVG2）。 | speedup 分别 **1.56×→1.58×**、**1.58×→1.60×**、**1.91×→2.30×**；Hunyuan + FP8 为 **2.55×**。 | 同论文对照；Hunyuan FP8 另含数值格式变化，不能归为算法单项收益。 |

### 当前精读中的指标缺口

现有索引确认这些工作做了评测，但精读尚未保留足以复核的部分主榜单分值：HunyuanVideo 1.5 的 GSB 已摘录，Rating 五维表仅摘录部分维度（T2V 结构稳定性 **79.75**、指令遵循 **61.57**；I2V 视觉质量 **60.33**、运动 **58.62**），未完整复录；SANA-Video 2.0、Helios、Vega、MAGI-2 Preview、SwiftFusion、Qwen-Image-2.0 的部分质量主表；Transfusion 的主结果完整数据集行；Sparse VideoGen 的完整 VBench 子项；以及 Cosmos 3 的 PAIBench 主表全量、DOVER 主榜。这些未用推断填补。该表是代表性数值摘录，不是每篇 Paper 的全量复刻；完整表格、split 和限制仍以链接的 Paper 原文证据段为准。

## 阅读与维护规则

- **同名不同版先分开**：GenEval/GenEval2、VBench/VBench++/VBench-Long，以及 T2V/I2V split 不合并成一个分数。
- **模型质量与系统效率配对**：缓存、稀疏 attention、少步蒸馏论文至少同时看质量退化和端到端时间；kernel 微基准不可直接代替整机收益。
- **自建协议单列**：GSB、私有人评、作者 IntelligentBench 需要记录提示词、裁判、样本量与置信区间；缺失时只作论文内观察。
- **新增 Paper**：先查[覆盖矩阵](../../../00_meta/research-paper-coverage-matrix.md)，再补本表，并把任务/版本/指标/协议限制写回对应 Paper。
