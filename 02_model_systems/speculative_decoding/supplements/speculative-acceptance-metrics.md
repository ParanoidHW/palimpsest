# 投机解码的接受率与接受长度

一次验证提出 5 个候选 token，如果前 3 个通过、第 4 个被拒绝，这轮的草稿接受率为 3/5，接受长度为 3。若目标模型在拒绝位置再提交一个校正 token，这轮共提交 4 个 token。报告“接受长度”时，应注明统计的是被接受的草稿数，还是包含目标模型额外提交量的总数。

## 从验证事件换算指标

在同一批请求内，记验证轮数为 $V$，提出的草稿 token 总数为 $P$，被接受的草稿 token 总数为 $A$。将各请求的计数相加后再求比值。

| 指标 | 计算 | 单位 |
| --- | --- | --- |
| 草稿接受率 | $A/P$ | 被接受的草稿占全部提议的比例 |
| 平均草稿接受长度 | $A/V$ | 草稿 token/验证轮 |
| 平均提交长度 | 若每轮恰好额外提交一个目标 token，则为 $1+A/V$ | 输出 token/验证轮 |

当每轮固定提出 $k$ 个候选时，$P=kV$，所以含额外 token 的平均提交长度**精确等于** $1+k(A/P)$。窗口可变时，用实际的 $P/V$ 代替 $k$。若停止条件截断了输出，则应按实际提交数统计额外 token。

## 位置接受率与前缀长度

对固定长度为 $\gamma$ 的线性草稿，记 $L$ 为一轮中连续通过的草稿数，$a_j$ 为前 $j-1$ 个位置均已通过时第 $j$ 个候选通过的条件概率。第 $k$ 个候选要贡献一个输出，前 $k$ 个候选必须全部通过。于是

$$
\mathbb{E}[L]=\sum_{k=1}^{\gamma}\Pr(L\ge k)=\sum_{k=1}^{\gamma}\prod_{j=1}^{k}a_j.
$$

即使各位置的条件概率都等于 $\alpha$，期望长度仍为 $\sum_{k=1}^{\gamma}\alpha^k$。前一节换算式中的 $A/P$ 以整窗全部提议为分母，$a_j$ 的分母只含走到位置 $j$ 的验证轮。比较两个草稿模型时，可同时报告平均长度、中位数、低分位、各位置条件接受率和首拒绝位置。

## 不同草稿结构怎样计数

| 草稿结构 | 一轮提议的预算 | 验证后计入的长度 |
| --- | --- | --- |
| 线性链或并行块（DFlash、DSpark） | 记录实际提出的位置数，并注明配置的 block size 是否含锚点 | 从起点连续通过的草稿 token 数 |
| 树式候选（SpecInfer、Sequoia、SpecPilot） | 分列最大路径深度 $D$ 和送验节点预算 $N$。使用候选格时另报其深度 | 目标模型最终提交的路径上被接受的草稿数 $L$，其期望为 $\sum_{d=1}^{D}\Pr(L\ge d)$ |
| 递归多 token 预测或多轮草拟（Nemotron MTP、D-Loop 等） | 分列递归预测步数、每轮窗口和草拟轮数 | 沿用论文对 AL 或 tokens per step 的原始定义，注明一步的边界和额外 token |
| 迭代式块扩散 | 分列候选位置数与去噪迭代次数 | 目标模型验证后连续通过的位置数 |

结构和验证流程详见 [接受长度与 rollout 验证](../topics/draft-acceptance-validation.md)、[DFlash](../papers/dflash.md)、[DSpark](../papers/dspark.md) 和 [SpecPilot](../papers/specpilot.md)。

## vLLM、SGLang 与 EvalScope 的字段

下表沿用原 HTML 于 2026-11-19 核对的源码版本。复现实验时应记录部署版本，以及是否将目标模型额外提交的 token（bonus）计入。

| 工具 | 接受率 | 长度与边界 |
| --- | --- | --- |
| vLLM | `draft_acceptance_rate = accepted drafts / proposed drafts`，分子只数草稿 | `mean_acceptance_length = 1 + num_accepted_draft_tokens / num_spec_steps`，包含 bonus。另有 verified draft 计数，可分别追踪提出、送验和接受 |
| SGLang | `spec_accept_rate = spec_num_correct_drafts / spec_num_proposed_drafts`。该版本按 `verify_ct × (num_draft_tokens - 1)` 计算提议数 | `spec_accept_length = completion_tokens / spec_verify_ct`，包含 bonus。若 completion 含这些验证轮以外的输出，读数会与 vLLM 有差异。按 cap 或 block 统计的长度也应单列 |
| EvalScope Perf | 通用压测报告提供完成 token 数、输出吞吐、首 token 延迟、每输出 token 耗时及 token 间隔 | 计算接受长度还需从服务端响应元数据或 Prometheus 获取同批请求的验证轮数、提议数和接受数 |

vLLM 与 SGLang 的长度字段都按验证轮数归一。判断部署收益还要在相同负载下比较端到端吞吐与延迟。源码依据见 [vLLM acceptance metrics](https://github.com/vllm-project/vllm/blob/2986b5cb092cb0f1a1fafcb1f031b2a59b1d7448/docs/features/speculative_decoding/acceptance_metrics.md)、[metrics.py](https://github.com/vllm-project/vllm/blob/2986b5cb092cb0f1a1fafcb1f031b2a59b1d7448/vllm/v1/spec_decode/metrics.py)、[SGLang spec_decoding_metrics.py](https://github.com/sgl-project/sglang/blob/9667988e9cc9a99292d92855cec271c454431d4d/python/sglang/srt/speculative/spec_decoding_metrics.py)、[EvalScope Perf summary](https://github.com/modelscope/evalscope/blob/e3fd1f42628c2a865458bb8cd0567d2fd34713da/evalscope/perf/utils/report/summary.py) 和 [per-request data](https://github.com/modelscope/evalscope/blob/e3fd1f42628c2a865458bb8cd0567d2fd34713da/evalscope/perf/utils/report/perf_data.py)。

返回 [投机训练全景第 3 节](speculative-drafter-training-kb.html#part3) · [领域入口](../README.md)
