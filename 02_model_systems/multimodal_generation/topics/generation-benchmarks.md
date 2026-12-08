# 多模态生成 Benchmark：按任务与证据口径选用

> [!info] 文档关系
> - 文档类型：Topic
> - 领域入口：[README](../README.md)
> - 上位汇总：[Diffusion evolution](../surveys/diffusion-evolution.md)
> - 证据资产：无

这里的“benchmark”严格指有明确任务、样本/提示词和评分协议的评测集。FID、FVD、PSNR、VBench 分数、每秒帧数等是**指标**；ImageNet、COCO 等是**数据集**；“在 ImageNet 上报告 FID”才构成可解释的评测设置。部分技术报告使用未公开提示词或私有人评，不能与可复现的公开 benchmark 等同。以下目录基于本域已整理的 canonical Paper，不是全行业所有榜单的穷举。下文同一数据集内并列已核验的代表性结果。论文若报告 benchmark 的细分维度，表格逐项保留；若论文只报告总分或汇总分，则明确标为汇总项，不将其伪装成完整维度结果。每项指标均标注方向及模型对应的评测前提。

## 任务目录

| 问题                | 常见 benchmark / 评测设置                                 | 主要读数                             | 使用边界与本库例子                                                                                                                           |
| ----------------- | --------------------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 文本生图是否遵循对象、数量与关系  | GenEval；GenEval2                                    | 组合指令正确率或综合得分                     | GenEval 与 GenEval2 的题集、评分器不同，不能把分数直接并列；见 [BAGEL](../papers/bagel.md)、[dNaViT 跨域精读](../../multimodal_understanding/papers/dnavit.md) |
| 图像质量与文本渲染如何       | Qwen-Image-Bench、LongText-Bench、SpatialGenEval      | 综合质量、长文本绘制、空间关系                  | 子维度和评审模型会改变结论；这些榜单在 [dNaViT 跨域精读](../../multimodal_understanding/papers/dnavit.md) 的生成表中出现，属跨域补充                                    |
| 指令编辑是否保留原图并完成修改   | GEdit-Bench、IntelligentBench                        | 指令遵循、语义一致性、感知质量                  | IntelligentBench 是作者提出且使用模型裁判；GEdit 不应拿来代替无参照 T2I 质量；见 [BAGEL](../papers/bagel.md)                                                  |
| 视频生成的视觉质量、运动与条件遵循 | VBench、VBench++、VBench-Long                         | 质量/语义/运动子维度；长时一致性                | 版本、T2V/I2V、时长、分辨率、提示词不同就不是同一赛道；见 [MAGI-1](../papers/magi-1.md)、[LongLive-2.0](../papers/longlive-2-0.md)、[Vega](../papers/vega.md)  |
| 视频是否遵守物理或交互控制     | Physics-IQ、PAIBench、WBench Navigation、SANA-WM-Bench | 物理现象、Physical AI 场景、导航交互、相机轨迹误差  | 视频观感高不等于物理正确或闭环控制成功；见 [MAGI-1](../papers/magi-1.md)、[Cosmos 3](../papers/cosmos-3.md)、[EchoWM](../papers/echowm.md)                 |
| 视觉编码器能否保留原图       | ImageNet、TokBench 上的重建协议                            | rFID、PSNR、SSIM、LPIPS、文字/人脸相似度    | 重建不是从文本生成新图；rFID 与生成 FID 的比较对象不同；见 [DC-AE](../papers/dcae.md)、[dNaViT 跨域精读](../../multimodal_understanding/papers/dnavit.md)        |
| 类别条件图像生成的分布质量     | ImageNet 256/512；LSUN 等数据集上的生成协议                    | FID-50K、sFID、IS、precision/recall | 必须固定生成样本数、分辨率、条件、采样步数与特征提取实现；见 [DiT](../papers/dit.md)、[LDM](../papers/ldm.md)、[PixelDiT](../papers/pixeldit.md)                    |
| 视频加速后是否接近原模型      | 相同提示词/种子下的 dense 输出对照，辅以 VBench                     | PSNR、SSIM、LPIPS、VBench 与延迟       | 与 dense 输出相似并不等于生成视频本身优质；见 [Sparse VideoGen](../papers/sparse-videogen.md)、[Sparse VideoGen2](../papers/sparse-videogen2.md)        |

## 按数据集汇总的代表性结果

以下按数据集或 benchmark 整理本域及相关跨域精读中已核验的代表性分数。按论文实际报告的指标层级列出：有细分项时逐项展开；仅有汇总分时保留汇总口径并说明缺少哪些细项。协议差异随结果注明。分数是论文报告值，不构成跨论文排行榜。

**箭头表示指标方向：↑ 越高越好；↓ 越低越好。** 表内吞吐、速度、准确率和质量分数按定义标注 ↑，延迟、误差、FID 类距离指标标注 ↓；同一行含多种指标时逐项标注。`未摘录`表示当前已核验的精读材料没有保留该数值，不代表论文未报告。T2V/I2V/V2V 分别指文本/图像/视频条件视频生成；CFG 指无分类器引导，NFE 指模型函数评估次数。

## 图像生成

### ImageNet：类别条件生成（FID-50K ↓ / gFID ↓）

| 模型 / 来源 | 主要读数 | 模型特有子项 | 评测前提与备注 |
|---|---|---|---|
| DiT-XL/2-G（[DiT](../papers/dit.md)） | 256² FID-50K **2.27↓**；512² **3.04↓** | 256² precision **0.83↑**、recall **0.57↑** | 类别条件生成；含 CFG。与不同训练配方、采样器或分辨率的结果不宜直接排名。 |
| LDM-4-G（[LDM](../papers/ldm.md)） | 256² FID **3.60↓** | — | 作为 DiT 文献对照值；训练配方与 DiT 并非完全匹配。 |
| PixelDiT（[PixelDiT](../papers/pixeldit.md)） | 256² gFID **1.61↓**；512² **1.81↓** | — | 类别条件 pixel-space 生成；与 PixelFlow-XL/REPA 的模型规模、训练轮数、数据和 guidance 未全部匹配。 |
| DC-AE + UViT-H（[DC-AE](../papers/dcae.md)） | 256² CFG FID **3.55↓**（SD-VAE-f8p2）→ **3.01↓**（DC-AE-f64p1） | 同论文报告推理吞吐与成本 | 30 NFE；AE 压缩率、token 数与运行成本同时变化。 |
| DC-AE + DiT-XL（[DC-AE](../papers/dcae.md)） | 256² CFG FID **3.04↓**（f8p2）→ **2.84↓**（f32p1） | 训练速度 **54→241↑**、推理速度 **0.85→4.03↑**（论文表中同口径） | 同一比较中 AE 路径和 token 数改变；此处记录系统结果，不将收益单独归因于压缩。 |
| ADM-G+U、StyleGAN-XL（由 [DiT](../papers/dit.md) 汇总） | 512² FID：ADM-G+U **3.85↓**；StyleGAN-XL **2.41↓** | — | DiT 表中的历史对照；不同论文训练与评测实现可能有差异。 |
| FEB-Cache + DiT-XL/2（[FEB-Cache](../papers/feb-cache.md)） | 256²、50-step FID **3.05↓**（FEB-Cache） vs **3.69↓**（no-cache） | 延迟 **10.40 s↓** vs **15.52 s↓**；250-step 时 FID **2.40↓**、约 **2.48×↑** 加速 | 50-step 为 DDPM；250-step 结果相对 no-cache 的 FID **2.27↓** 仍略差。不同步数下质量与速度需一起看。 |

### LSUN-Bedrooms：无条件图像生成（FID ↓）

| 模型 / 来源 | 主要读数 | 模型特有子项 | 评测前提与备注 |
|---|---|---|---|
| LDM-4（[LDM](../papers/ldm.md)） | FID **2.95↓** | 训练成本与样本吞吐 | 论文 Table 18 的异构系统比较；同表 ADM FID **1.9↓**，质量和系统成本需一起看。 |

### GenEval：文本生图组合能力（六项及总分均 ↑）

| 模型（[BAGEL](../papers/bagel.md) Table 5） | 单对象 ↑ | 双对象 ↑ | 数量 ↑ | 颜色 ↑ | 位置 ↑ | 颜色属性 ↑ | 总分 ↑ | 配置 |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| BAGEL | 0.99 | 0.94 | 0.81 | 0.88 | 0.64 | 0.63 | **0.82** | 裸模型。|
| BAGEL + LLM 改写器 | 0.98 | 0.95 | 0.84 | 0.95 | 0.78 | 0.77 | **0.88** | 提示词经过额外语言模型改写；单对象略降。|
| FLUX.1-dev + LLM 改写器 | 0.98 | 0.93 | 0.75 | 0.93 | 0.68 | 0.65 | **0.82** | BAGEL 论文沿用的对照值；同表标有改写器。|

改写器收益集中在位置和颜色属性等子项，不能把 0.88 全部归给 BAGEL 权重本身。

### GenEval2、Qwen-Image-Bench、SpatialGenEval、LongText-Bench：文本生图（按原论文字段展开）

| 模型 / 来源 | GenEval2 GM ↑ | Qwen-Image-Bench ↑ | SpatialGenEval ↑ | LongText EN ↑ | LongText CN ↑ | 评测前提与备注 |
|---|---:|---:|---:|---:|---:|---|
| dNaViT-8B（[dNaViT](../../multimodal_understanding/papers/dnavit.md) Table 7） | **49.5** | **52.17** | **0.68** | **0.94** | **0.94** | 跨域论文结果；原论文 Table 7 逐项报告这五个字段。GenEval2 GM 与 Qwen-Image-Bench 均为各自综合分，其他三列是 SpatialGenEval 及 LongText-Bench 英/中文子集。|
| Qwen-Image-2512（同表） | 29.0 | 52.06 | 0.60 | 0.96 | 0.97 | 原论文对照；模型、训练数据、采样和评测协议不完全匹配。|
| Qwen-Image（同表） | 33.8 | 49.23 | 0.61 | 0.94 | 0.95 | 原论文对照。|
| BAGEL（同表） | 23.1 | 42.04 | 0.57 | 0.37 | 0.31 | 此处为 dNaViT 论文引用的跨论文结果；不能与 BAGEL 自己论文中的 GenEval 0.82 混为同一 benchmark/协议。|
| Emu3.5（同表） | 25.4 | 49.89 | 0.57 | 0.98 | 0.93 | 原论文对照。|

注：GenEval2 与 GenEval 的题集/评分协议不同。dNaViT Table 7 对 Qwen-Image-Bench 只给一个总分，但对 SpatialGenEval 和 LongText-Bench 分开报告；此处逐项呈现，不把总分拆成论文没有报告的子项。

### WISE：知识推理文本生图（六个领域及总分均 ↑）

| 模型（[BAGEL](../papers/bagel.md) Table 6） | 文化 ↑ | 时间 ↑ | 空间 ↑ | 生物 ↑ | 物理 ↑ | 化学 ↑ | 总分 ↑ | 评测前提 |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| BAGEL | 0.44 | 0.55 | 0.68 | 0.44 | 0.60 | 0.39 | **0.52** | 直接生成。|
| BAGEL + Self-CoT | 0.76 | 0.69 | 0.75 | 0.65 | 0.75 | 0.58 | **0.70** | 同模型增加推理规划，计算量不同。|
| FLUX.1-dev | 0.48 | 0.58 | 0.62 | 0.42 | 0.51 | 0.35 | **0.50** | 原论文对照。|

### TokBench：视觉 tokenizer 文字重建准确率（↑）

| 模型 / 来源 | 主要读数 | 模型特有子项 | 评测前提与备注 |
|---|---|---|---|
| dNaViT（[dNaViT](../../multimodal_understanding/papers/dnavit.md)） | 512²：G16 **33.58%↑**、G64 **51.69%↑**；1024²：G16 **45.05%↑**、G64 **63.08%↑** | 512² 小实例 G64 **12.18%↑** | tokenizer 重建评测，不是文本生图质量榜。G16/G64 是不同 tokenizer 配置。 |

### ImageNet：图像重建（rFID ↓）

| 模型 / 来源 | 主要读数 | 模型特有子项 | 评测前提与备注 |
|---|---|---|---|
| DC-AE（[DC-AE](../papers/dcae.md)） | 512²，f64c128 rFID **0.22↓**；f128c512 **0.23↓** | 对照 SD-VAE 分别 **16.84↓**、**100.74↓** | 这是输入图像重建，不是生成 FID；压缩率配置不同。不要与上方生成 FID 并表排名。 |

## 图像编辑

### GEdit-Bench：英文完整集（语义一致性、感知质量、综合分均 ↑）

| 模型 / 来源 | Semantic Consistency ↑ | Perceptual Quality ↑ | Overall ↑ | 评测前提与备注 |
|---|---:|---:|---:|---|
| BAGEL（[BAGEL](../papers/bagel.md) Table 7，dNaViT Table 8 复引） | 7.36 | 6.83 | 6.52 | BAGEL 原表与 dNaViT 复引数值一致。|
| dNaViT-8B（[dNaViT](../../multimodal_understanding/papers/dnavit.md) Table 8） | 7.41 | 7.20 | 7.30 | 32× 空间压缩；英文完整集。|
| Qwen-Image-Edit（同表） | 8.00 | 7.86 | 7.56 | 20B 对照。|
| Emu3.5（同表） | 8.11 | 7.70 | 7.59 | 34.1B 对照。|
| Step1X-Edit（同表） | 7.66 | 7.35 | 6.97 | dNaViT Table 8 对照值；BAGEL Table 7 则为 7.09 / 6.76 / 6.70，不能按同一次实验相减。|

来源：dNaViT Table 8 明确指出三项指标越高越好，并保留 SC、PQ 和 benchmark 自带 Overall；没有将 SC/PQ 算术平均重算为综合分。结果来自不同模型规模与训练设置，不能当作参数量匹配消融。

BAGEL 原论文 Table 7 还报告 GEdit-Bench 中文完整集（GPT-4.1 评分）：

| 模型 | 中文语义一致性 ↑ | 中文感知质量 ↑ | 中文综合分 ↑ |
|---|---:|---:|---:|
| BAGEL | 7.34 | 6.85 | 6.50 |
| Step1X-Edit | 7.20 | 6.87 | 6.86 |

不能用英文总分替代中文子集。

### IntelligentBench：作者提出的编辑/生成能力评测（总分 ↑）

| 模型 / 来源 | 主要读数 | 模型特有子项 | 评测前提与备注 |
|---|---|---|---|
| BAGEL（[BAGEL](../papers/bagel.md)） | direct **44.9↑** → Self-CoT **55.3↑** | — | GPT judge；同模型不同推理模式。Self-CoT 有额外推理计算，不能解释为模型权重本身提升。 |

## 视频生成质量与效率

### VBench：I2V

| 论文 / 配置 | VBench 报告字段 | 分数 | 评测前提与细分维度边界 |
|---|---|---:|---|
| MAGI-1，VAE 2× decoder（[MAGI-1](../papers/magi-1.md)） | Quality（汇总项） | **82.44↑** | I2V；论文精读记录仅保留 Quality 与 I2V score，未保留 VBench 各底层维度分数。 |
| MAGI-1，VAE 2× decoder | I2V score（任务汇总项） | **96.12↑** | I2V score 与 Quality 是不同报告字段，不应相互替代或合并。 |
| MAGI-1，VAE 1× decoder | Quality（汇总项） | **81.67↑** | 同论文 decoder 对照；不是底层 VBench 维度消融。 |
| MAGI-1，VAE 1× decoder | I2V score（任务汇总项） | **96.08↑** | 同上。 |

### VBench：T2V

| 论文 / 配置 | VBench 报告字段 | 分数 | 评测前提与细分维度边界 |
|---|---|---:|---|
| Causal-rCM，frame-wise 2-step（[Causal-rCM](../papers/causal-rcm.md)） | VBench-T2V total（总分） | **84.63↑** | Wan2.1 T2V；论文此处报告总分与配置对照，已核验摘录未包含底层维度分数。吞吐 12.2 FPS。 |
| Causal-rCM，frame-wise 1-step | VBench-T2V total（总分） | **84.63↑** | 同一论文；15.9 FPS。 |
| Causal-rCM，frame-wise 4-step | VBench-T2V total（总分） | **84.29↑** | 同一论文配置对照；不能由总分推断每个 VBench 维度均提升。 |
| Causal-rCM，chunk-wise 4-step | VBench-T2V total（总分） | **84.37↑** | 同一论文；17.4 FPS。 |
| Causal-rCM，2-step noisy-context | VBench-T2V total（总分） | **84.24↑** | 同一论文；25.6 FPS，需连同吞吐/延迟看质量效率折中。 |
| FEB-Cache，CogVideoX 原模型 / FEB-Cache（[FEB-Cache](../papers/feb-cache.md)） | VBench 总分 | **80.91↑ / 78.79↑** | 50-step CogVideoX；加速后总分下降。论文摘录未保留各子维度分数；延迟 142.10→98.01 秒。 |
| Jenga，HunyuanVideo baseline / AttenCarve-only / ProRes-only / AttenCarve+ProRes / Jenga-Flash（[Jenga](../papers/jenga.md)） | VBench 总分 | **82.74↑ / 83.42↑ / 82.85↑ / 84.65↑ / 82.73↑** | 论文 Table 1 配置；各变体的 NFE、分辨率调度和稀疏设置不同，Jenga-Flash 8.83× 是组合系统结果。精读摘录未保留底层维度分数，不能从总分断言哪些具体维度变化。 |
| LongLive-2.0，NVFP4（[LongLive-2.0](../papers/longlive-2-0.md)） | Total（总分） | **83.14↑** | 1280×720、2 步、5B、45.7 FPS；不同分辨率/模型规模/精度与其他行并非严格匹配。 |
| LongLive-2.0，NVFP4 | Quality（汇总项） | **85.40↑** | 与 Total、Semantic 并列报告的汇总字段，不是单一底层维度。 |
| LongLive-2.0，NVFP4 | Semantic（汇总项） | **74.12↑** | 不能用 Semantic 代替对象、动作、关系等各个语义维度分数；该表未逐项给出。 |

> **阅读规则：**标准 VBench 含多个底层维度，但上述多数论文/已核验精读记录只给总分或 Quality/Semantic 等汇总字段。此处保留原始报告层级并标明信息缺口；只有论文确实给出分项数值时才进行逐项横向展示。不要把总分当成维度齐全的结果。

### VBench-Long：60 秒长视频（按论文报告的维度展开）

| 模型（[LongLive-2.0](../papers/longlive-2-0.md) Table 5） | 平均排名 ↓ | 主体一致性 ↑ | 背景一致性 ↑ | 运动平滑 ↑ | 动态程度 ↑ | 美学质量 ↑ | 成像质量 ↑ |
|---|---:|---:|---:|---:|---:|---:|---:|
| NOVA | 8.50 | 77.50 | 88.06 | 98.94 | 12.00 | 47.53 | 44.97 |
| MAGI-1 | 6.67 | 79.46 | 87.76 | 99.26 | 56.00 | 52.10 | 54.54 |
| Causal-Forcing | 6.50 | 93.52 | 94.12 | 95.74 | 72.32 | 51.24 | 62.30 |
| SkyReels-V2 | 6.00 | 84.99 | 89.95 | 98.67 | 44.00 | 57.64 | 66.67 |
| Self-Forcing | 5.83 | 95.84 | 95.27 | 98.20 | 51.72 | 56.05 | 62.22 |
| CausVid | 5.33 | 86.75 | 89.85 | 98.47 | 52.00 | 62.88 | 67.47 |
| Rolling-Forcing | 4.50 | 94.09 | 94.47 | 98.65 | 36.00 | 63.50 | 72.42 |
| LongLive | 4.17 | 97.13 | 95.89 | 98.61 | 44.56 | 58.17 | 67.56 |
| LongLive-2.0 | 3.67 | 97.48 | 97.00 | 98.86 | 60.62 | 53.68 | 65.51 |
| LongLive-2.0 → NVFP4 | 3.83 | 97.62 | 96.97 | 98.94 | 45.88 | 53.72 | 66.24 |

平均排名越低越好，其余六个质量/运动维度越高越好。此为 60 秒 VBench-Long 结果，不能与上方普通短视频 VBench 混成同一排行榜。完整维度数值来自 LongLive-2.0 Table 5；这是本库当前已核验材料中可逐维比较的结果例子。

### dense-output 对照：稀疏加速生成与原模型输出的差异

PSNR↑、SSIM↑、LPIPS↓ 比较同输入下稀疏输出和 dense 输出的接近程度；VBench 项单独衡量视频质量。两篇论文的评测提示词、模型版本及 VBench 报告字段不同，表格分开列出。

[Sparse VideoGen](../papers/sparse-videogen.md) Table 1（720p，原模型与 SVG 均按论文协议）：

| 生成模型 / 任务 | 配置 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | VBench Image Quality ↑ | VBench Subject Consistency ↑ | 计算量 ↓ | 延迟 ↓ | 加速比 ↑ |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| CogVideoX-v1.5 I2V | dense | 不适用 | 不适用 | 不适用 | 70.09% | 95.37% | 147.87 PFLOPs | 528 s | 1× |
| CogVideoX-v1.5 I2V | SVG | 28.165 | 0.915 | 0.104 | 70.41% | 95.29% | 74.57 PFLOPs | 237 s | 2.23× |
| CogVideoX-v1.5 T2V | dense | 不适用 | 不适用 | 不适用 | 62.42% | 98.66% | 147.87 PFLOPs | 528 s | 1× |
| CogVideoX-v1.5 T2V | SVG | 29.989 | 0.910 | 0.112 | 63.01% | 98.67% | 74.57 PFLOPs | 232 s | 2.28× |
| HunyuanVideo T2V | dense | 不适用 | 不适用 | 不适用 | 66.11% | 93.69% | 612.37 PFLOPs | 2253 s | 1× |
| HunyuanVideo T2V | SVG | 29.546 | 0.907 | 0.127 | 65.90% | 93.51% | 259.79 PFLOPs | 1171 s | 1.92× |
| HunyuanVideo T2V | SVG + FP8 | 29.452 | 0.906 | 0.128 | 65.70% | 93.51% | 259.79 PFLOPs | 968 s | 2.33× |

[Sparse VideoGen2](../papers/sparse-videogen2.md) Table 1（14B Wan 2.1 I2V/T2V、13B Hunyuan T2V；720p，30% warmup）：

| 生成模型 / 任务 | 配置 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | VBench ↑ | 注意力密度 ↓ | 加速比 ↑ |
|---|---|---:|---:|---:|---:|---:|---:|
| Wan 2.1 I2V | dense | 不适用 | 不适用 | 不适用 | 0.841 | 100% | 1× |
| Wan 2.1 I2V | SVG | 24.059 | 0.813 | 0.174 | 0.836 | 30.25% | 1.56× |
| Wan 2.1 I2V | SVG2 | 26.562 | 0.861 | 0.138 | 0.838 | 31.28% | 1.58× |
| Wan 2.1 I2V | SVG2-Turbo | 24.510 | 0.812 | 0.179 | 0.836 | 14.13% | 1.84× |
| Wan 2.1 T2V | dense | 不适用 | 不适用 | 不适用 | 0.846 | 100% | 1× |
| Wan 2.1 T2V | SVG | 22.989 | 0.785 | 0.199 | 0.837 | 30.25% | 1.58× |
| Wan 2.1 T2V | SVG2 | 25.808 | 0.854 | 0.138 | 0.842 | 29.51% | 1.60× |
| Wan 2.1 T2V | SVG2-Turbo | 23.682 | 0.789 | 0.196 | 0.838 | 12.87% | 1.89× |
| HunyuanVideo T2V | dense | 不适用 | 不适用 | 不适用 | 0.850 | 100% | 1× |
| HunyuanVideo T2V | SVG | 29.157 | 0.905 | 0.120 | 0.845 | 29.86% | 1.91× |
| HunyuanVideo T2V | SVG + FP8 | 29.033 | 0.902 | 0.121 | 0.843 | 29.86% | 2.30× |
| HunyuanVideo T2V | SVG2 | 30.452 | 0.910 | 0.117 | 0.852 | 25.45% | 2.30× |
| HunyuanVideo T2V | SVG2 + FP8 | 30.389 | 0.908 | 0.118 | 0.851 | 25.45% | 2.55× |

SVG2 的密度是保留的注意力计算比例，↓ 只表示资源成本；不能脱离 PSNR/SSIM/LPIPS 判断质量。FP8 同时改变计算精度，不能把加速全部归给稀疏选择。两表中的 SVG/Hunyuan 结果分属不同评测配置，不应跨表相减。

## 物理一致性、导航与世界模型

### Physics-IQ：物理现象理解/生成一致性（分数 ↑）

| 模型 / 来源 | 主要读数 | 模型特有子项 | 评测前提与备注 |
|---|---|---|---|
| MAGI-1（[MAGI-1](../papers/magi-1.md)） | V2V **56.02↑**；I2V **30.23↑** | VideoPoet V2V **29.50↑** | 模态条件不同应分开看；模型规模、数据与训练目标未匹配，不能据此把差距因果归于 AR。 |

### WBench Navigation：综合分与五个细分维度（↑）

| 评测维度 | EchoWM | EchoWM-Flash | 其他论文报告值 | 评测前提与备注 |
|---|---:|---:|---:|---|
| Average（综合） | **81.7↑** | **81.0↑** | HiDream-O1-World **80.9↑** | 158 个交互导航案例；综合字段不能替代各维度。 |
| Quality | **81.5↑** | **81.1↑** | HiDream-O1-World **81.0↑** | 视觉质量子项。 |
| Setting | **79.4↑** | **88.3↑** | HiDream-O1-World **82.2↑** | Flash 比 base 高 8.9。 |
| Interaction | **87.2↑** | **87.9↑** | HiDream-O1-World **80.0↑** | Flash 比 base 高 0.7。 |
| Consistency | **89.8↑** | **77.5↑** | HiDream-O1-World **88.0↑** | Flash 比 base 低 12.3；不能概括为所有能力无损。 |
| Physical | **70.6↑** | **70.1↑** | HiDream-O1-World **73.3↑** | 综合分领先不代表各维度都领先。 |

来源：[EchoWM](../papers/echowm.md) Table 3。评价包含自动/模型裁判项；模型规模、数据及推理步数不完全匹配。

### SANA-WM-Bench：长时相机控制与轨迹

| 模型 / 来源 | 主要读数 | 模型特有子项 | 评测前提与备注 |
|---|---|---|---|
| EchoWM-Flash（[EchoWM](../papers/echowm.md)） | 961 帧 Hard split rotation error **14.221°↓** | VBench Simple/Hard **80.13↑ / 81.06↑**；未蒸馏 EchoWM Hard rotation error **12.05°↓** | 长时控制/漂移评测；旋转误差越低越好，VBench 越高越好。不是短视频质量排行榜。 |
| EchoWM（[EchoWM](../papers/echowm.md)） | 241 帧 VBench **83.91↑ / 83.96↑** | Hard split rotation error **1.697°↓**；SANA-WM Hard rotation error **1.248°↓** | 241 帧短时设定；不能与上方 961 帧结果直接比较。 |

### PAIBench：Physical AI 场景维度（↑）

| PAIBench 字段 ↑ | T2V：Qwen3-VL 初始化 | T2V：Reasoner 初始化 | I2V：Qwen3-VL 初始化 | I2V：Reasoner 初始化 |
|---|---:|---:|---:|---:|
| Overall（汇总） | 73.3 | 74.3 | 79.0 | 79.4 |
| Domain（领域汇总） | 73.7 | 75.7 | 80.0 | 80.8 |
| Quality（质量汇总） | 73.0 | 73.0 | 78.0 | 78.1 |
| Domain：Common Sense | 80.5 | 81.2 | 89.7 | 89.0 |
| Domain：AV | 52.6 | 54.9 | 59.8 | 59.4 |
| Domain：Robot | 66.5 | 71.3 | 74.0 | 77.0 |
| Domain：Industry | 77.4 | 78.4 | 84.0 | 84.8 |
| Domain：Human | 74.0 | 76.2 | 78.3 | 79.3 |
| Domain：Physics | 88.7 | 89.2 | 91.4 | 91.6 |
| Quality：Subject | 95.8 | 96.0 | 92.0 | 92.4 |
| Quality：Background | 96.6 | 96.8 | 94.5 | 94.7 |
| Quality：Motion | 99.4 | 99.4 | 99.4 | 99.4 |
| Quality：Aesthetics | 55.0 | 55.2 | 53.1 | 53.2 |
| Quality：Image | 72.2 | 71.4 | 69.3 | 68.7 |
| Quality：Consistency | 19.0 | 19.1 | 20.1 | 20.2 |
| I2V：Subject consistency | 不适用 | 不适用 | 97.9 | 98.0 |
| I2V：Background consistency | 不适用 | 不适用 | 97.9 | 98.0 |

来源：[Cosmos 3](../papers/cosmos-3.md) Table 28；表中字段方向均为 ↑。相同 Nano 架构、从头训练、90K iterations/256 GPUs，仅替换理解塔初始化。Reasoner 提高 T2V Domain 2.0 分、I2V Domain 0.8 分，但部分领域及 Image 质量分项下降；Robot 分数不等于真实机器人闭环成功率。

### HunyuanVideo 1.5：作者 Rating 维度与 GSB 成对比较

Rating 的每项评分方向均为 ↑。同一维度并列原论文 Table 3/4 的全部对照；I2V 的 480pSR 是先生成 480p 再超分到 720p，不能视作原生 720p。

| T2V Rating 维度 ↑ | HY1.5 720p | Wan2.2 | Kling2.1 Master | Seedance Pro | Veo3 |
|---|---:|---:|---:|---:|---:|
| 指令遵循 | 61.57 | 44.07 | 50.03 | 53.19 | 73.77 |
| 审美质量 | 63.30 | 65.98 | 68.00 | 68.22 | 67.98 |
| 视觉质量 | 57.35 | 56.37 | 59.68 | 60.20 | 58.64 |
| 结构稳定性 | 79.75 | 73.75 | 66.74 | 68.69 | 75.62 |
| 运动效果 | 57.67 | 53.08 | 58.59 | 55.17 | 60.81 |

| I2V Rating 维度 ↑ | HY1.5 480pSR | HY1.5 720p | Wan2.2 | Kling2.1 Master | Seedance Pro | Veo3 |
|---|---:|---:|---:|---:|---:|---:|
| 指令遵循 | 63.11 | 63.05 | 56.19 | 68.43 | 62.90 | 67.86 |
| 图像一致性 | 68.82 | 72.07 | 73.53 | 64.09 | 73.06 | 72.19 |
| 视觉质量 | 59.87 | 60.33 | 58.31 | 59.28 | 58.95 | 59.29 |
| 结构稳定性 | 70.13 | 66.67 | 69.03 | 59.71 | 68.01 | 69.25 |
| 运动效果 | 57.60 | 58.62 | 57.41 | 57.36 | 60.47 | 60.91 |

GSB 的 HY Win Rate 是“HY 更好比例减去对手更好比例”，正值偏向 HunyuanVideo 1.5，负值偏向对手；它不是胜局占非平局的比例。

| 条件 / GSB 结果（均为百分比） | Wan2.2 | Kling2.1 Master | Seedance Pro | Veo3 |
|---|---:|---:|---:|---:|
| T2V：HY 更好 ↑ | 34.90 | 31.55 | 31.67 | 24.64 |
| T2V：对手更好 ↓ | 17.78 | 18.95 | 20.65 | 34.96 |
| T2V：两者同样差（描述性） | 40.70 | 42.76 | 38.61 | 30.71 |
| T2V：两者同样好（描述性） | 6.62 | 6.75 | 9.06 | 9.69 |
| T2V：HY Win Rate ↑（百分点） | +17.12 | +12.60 | +11.02 | −10.32 |
| I2V：HY 更好 ↑ | 45.60 | 40.60 | 30.62 | 37.44 |
| I2V：对手更好 ↓ | 32.95 | 30.88 | 36.39 | 41.05 |
| I2V：两者同样差（描述性） | 18.60 | 22.73 | 26.61 | 18.44 |
| I2V：两者同样好（描述性） | 2.85 | 5.79 | 6.38 | 3.07 |
| I2V：HY Win Rate ↑（百分点） | +12.65 | +9.72 | −5.77 | −3.61 |

来源：[HunyuanVideo 1.5](../papers/hunyuanvideo-1-5.md) Tables 3–6。作者以 300 个文本提示和 300 张图像、每输入各模型生成一次视频，组织超过 100 名专业评估者评分。默认配置、提示词及置信区间未充分公开，结果只在作者协议内解读。
GSB 的“同样好/差”是两种平局类别的占比，不具有不依赖对手及输入分布的单调优劣方向，因此不标箭头。

### 其他已确认但当前未保留可比主分的评测

| Benchmark | 已核验工作与结果状态 | 说明 |
|---|---|---|
| VBench++ | [Vega](../papers/vega.md) | Paper 确认评测覆盖；当前已核验的精读摘录未保留可复核的主榜单数字。 |
| DOVER | [Cosmos 3](../papers/cosmos-3.md) | 报告视觉质量与运动忠实度；主榜全量数字未摘录。 |
| SANA-Video 2.0、Helios、SwiftFusion、Qwen-Image-2.0 | [SANA-Video 2.0](../papers/sana-video-2.md)、[Helios](../papers/helios.md)、[SwiftFusion](../papers/swiftfusion.md)、[Qwen-Image-2.0](../papers/qwen-image-2-0.md) | 当前精读摘录未保留可核验且可放入相应公共 benchmark 表格的完整主分；性能时间、系统效率或局部消融应回各 Paper 查阅。 |
| GenEval2 / Qwen-Image-Bench / SpatialGenEval / LongText-Bench / GEdit-Bench | [dNaViT](../../multimodal_understanding/papers/dnavit.md) | 本页按原论文 Tables 7–8 列出可核验的逐字段结果；GenEval2 GM 和 Qwen-Image-Bench 在该表只报告综合值。 |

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

每个分数应同时记录：**任务与输入模态、benchmark 版本和 split、提示词/样本数、输出分辨率与时长、采样步数和引导设置、评分器/人评协议、模型与硬件、是否含编码/解码耗时**。缺任一关键项时，只把表格视为该论文协议内的结果，不做跨论文精确排名。逐项模型分数与评测前提见上文“按数据集汇总的代表性结果”。
