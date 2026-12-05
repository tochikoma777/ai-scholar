---
id: "arXiv:2611.41659"
title: "Time to Ground: Can GUI Grounding Match Human Efficiency?"
arxiv_id: "2611.41659"
analyzed_at: "2026-12-06"
content_hash: "88121f5fcada9b155d1aae93fb19e1be825a62b9708f175cefdddca5c57ed14d"
schema_version: 1
selection_channel: "A2_heat"
selection_groups: []
selection_score: 0.0
selection_tier: null
selection_model: "deepseek-flash"
selection_fulltext: true
---
paper_id：arXiv:2611.41659

## TL;DR（三句半）
坐标：缝合（把真实屏幕录制 benchmark、逐任务 11 专家完成时间与 H-GATE 联合评分接成效率评测；§3.1–3.4, Table 1）｜痛点：GUI grounding 评测以前卡在只报总体准确率/平均延迟，样本级“正确且及时”与人类效率不可见（§1, §4.4）｜手术：把静态截图/总体指标换成 9,160 条含有效时间窗的真实录制任务 + 逐任务专家时间 + H-GATE（§3.1–3.4）｜疗效：SS-E 上最高展示 Acc 42.2、H-GATE 43.0，Human 为 99.0、66.2；Table 2 所有配置 Acc-S→Acc 掉 5.5–14.3 点（Table 2, §4.2）｜代价：引入逐任务人类计时与多硬件多配置测量开销，落地要按时序、视觉预算和部署硬件优化延迟（§3.3, §4.3–4.5, §K）。

## 六段
### 总体介绍
论文提出 ScreenSpot-Efficiency（SS-E）与 H-GATE，用真实屏幕录制任务和逐任务人类专家完成时间，联合评估 GUI grounding 的正确性与延迟。

### 核心思想
核心不是再刷 grounding 准确率，而是把一次 grounding 看成有有效时间窗的动作：答对但错过窗口、答快但答错、答对但慢都应被区分；因此用每任务专家时间作共同尺度，把正确完成收益与所有尝试耗时放进同一评分，并让失败也计入时间惩罚（§3.4）。

### 技术路线与结构特点
SS-E 由 7 名有经验用户定 36 类场景、5 名采集者用日常设备录屏，标注指令、目标区域/点与有效时间区间，并经多轮人工与 AI 检查（§3.1）。11 位专家为 SS-E 与 4 个既有 benchmark 的每个任务计时（§3.3）。H-GATE 以 \(p_i=h_i/(h_i+t_i)\)、\(q_i=t_i/(h_i+t_i)\)、\(B_i=c_i p_i-q_i\) 构造 \(u_i=c_i+B_i\)，映射到 0–100 后对全任务平均；33.33 为中性参考，66.67 为专家速度参考（§3.4, §C.3）。评测用 vLLM 覆盖 5 benchmark、7 GPU、14 模型家族、38 模型、87 配置，并做 thinking、zoom-in、视觉 token 预算干预（§4.1–4.3）。

### 主要贡献
在 Table 1 对比范围内，SS-E 列出 9,160 个 human-timed 任务并评估 latency，覆盖 5 种 UI 语言、6 平台、238 软件；相对多数既有 grounding benchmark 只覆盖静态截图/无 human-timed，它增加了 routine 与 time-sensitive 两类任务（Table 1, §3.2）。同时提供跨 5 benchmark 的逐任务专家时间、H-GATE 指标，以及跨硬件/模型配置的效率诊断（§1, §4）。

### 历史地位
待观察：发表 6 天，被引 0 次，施引数据不足。

### 局限与不足
- 作者承认：开放环回放、单帧无历史，不能评估闭环纠错与跨帧事件推断（§K）；计时依赖响应协议，Acc-S 与 Acc 的差距混合了过早/过晚响应（§K）；benchmark 组成偏斜：Windows 82.14%、QHD 78.36%、中文界面 44.68%、手机/平板 6.42%、swipe 仅 3 任务，Region Cropping+Carousel Timing 占 35.7%（§K）；专家参考刻意严苛；H-GATE 对瞬时失败只计耗时，接近 33.33 中性参考，且未归一硬件成本；H200 上 MoE 用 8 加速器，属部署级比较（§K, §C.3）。
- 分析推断：逐任务 11 专家计时使新 benchmark 扩展成本高；开放环单帧设定对需要历史/多步恢复的任务外推有限；汇总分数受场景组成影响，跨场景结论应看分场景结果；H-GATE 排名可能受失败尝试时间分布影响，需与 Acc/Acc@Human 同读（依据 §K、§4.4）。

## 背景透镜（chip）
- 瓶颈资源：推理延迟（端到端 client latency，含帧编码与请求往返）与显存/部署容量；正文未给带宽/FLOPs 分解（§K, §4.5）。
- 把什么换成了什么：N/A（非芯片机制论文）；评测层面把总体 Acc/平均 latency 换成逐任务 correctness+latency 的 H-GATE（§3.4）。
- 代价落在哪个环节：数据构建与测量环节——11 专家逐任务计时、5 benchmark×7 GPU×87 配置；模型侧 thinking/zoom 增加推理时间，视觉预算调优可能反而增延迟。可优化：专家参考用 median/leave-one-out 保持排序（§H.3），部署仍需逐硬件测量。
- 什么条件下会失效：开放环回放、单帧无历史、单请求评测下结论不外推到并发/闭环；有效窗口极短或极长时 Acc-S→Acc 差距含义变化；H-GATE 对瞬时失败接近 33.33，需配合 Acc/Acc@Human 读（§K, §C.3）。
- 能否反向迁移到我的领域：可迁移“逐任务人类参考 + 正确性/时延联合评分”的基准设计到芯片/系统评测；但硬件成本未归一，跨硬件比较需谨慎（§K）。

## 客观信号
paper_id：arXiv:2611.41659｜venue：—｜被引：0｜发表至今：6 天｜有无代码：正文未见明确代码仓库链接（输入正文）

## 引用出处
- 9,160 / 36 / 5 UI Lang / 6 platforms / 238 software / 11 experts：Table 1, §3.1–3.3。
- 5,149（56.2%）/ 4,011（43.8%）：§3.2。
- 38 models / 14 families / 87 configs / 7 GPUs / 5 benchmarks：§1, §4.1。
- 42.2/43.0 vs 99.0/66.2；Acc-S→Acc 5.5–14.3：Table 2, §4.2。
- thinking H-GATE −7.7~−25.0；zoom Acc +2.65~9.75、H-GATE −1.23~−5.52；Qwen3.5-9B 0.74→53.90s：§4.3。
- UI-Venus-1.5-8B 6.44/1.99/1.37s，H-GATE 21.2/32.9/36.0：§4.5。
- MoE 42.2/43.0/1.45s vs dense 32.2/35.1/1.86s：§4.5, Table 2。
- 82.14/78.36/44.68/6.42/3 tasks/35.7%：§K。
- 33.33/66.67：§3.4, §C.3。
