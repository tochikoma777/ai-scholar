---
id: "arXiv:2612.21671"
title: "M$^2$-Merge: Modality-Compatible Expert Merging for Multimodal Mixture-of-Experts Models"
arxiv_id: "2612.21671"
analyzed_at: "2026-12-24"
content_hash: "80e737f1a1bdc9bf451cb489852bfb0e89d651800bf082581ab94a2af8049023"
schema_version: 1
selection_channel: "A1_watchlist"
selection_groups: ["llm-inference", "model-architecture", "training-alignment", "multimodal"]
selection_score: 3.2
selection_tier: null
selection_model: "deepseek-flash"
selection_fulltext: true
---
paper_id：arXiv:2612.21671

## TL;DR（三句半）
坐标：演进——在已有 training-free expert merging 上，把单一 modality-agnostic pooled 冗余估计改为 text/visual 分离证据（Intro/Related Work/Method）。｜痛点：多模态 MoE 免训练合并中，单一池化会稀释小模态专家、把跨模态不一致专家误判为可互换（Abstract/Intro）。｜手术：把 pooled 冗余估计换成模态解耦画像、T/V/G 受保护中心配额、分模态 gated-output 分组，再做神经元置换对齐、中心锚定低秩融合与 router 中心收缩（Method）。｜疗效：75% 专家削减下峰值显存降低 51.8%（7.01→3.38 GB，Table 2）。｜代价：引入一次性校准前向与离线 Hungarian/SVD 融合开销，且固定逐层统一预算；落地要优化层间非均匀预算与校准覆盖（Experimental Setup/Limitations）。

## 六段
### 总体介绍
M$^2$-Merge 是面向预训练多模态 MoE 的免训练专家合并框架。它针对推理时全量专家表驻留显存的瓶颈，并纠正现有方法用单一模态无关 token 池估计冗余的做法。

### 核心思想
核心不是简单剪枝，而是把“哪些专家冗余”拆到 text 与 vision 两个 routing populations 上分别度量：先按各模态条件画像给专家分配 T/V/G 角色，按角色比例保留受保护中心；再用分模态 gated-output 一致性把非中心专家分配到中心；最后在中心锚定的共享低秩子空间中对齐并融合参数，收缩 router 得到标准小 checkpoint。

### 技术路线与结构特点
五阶段：① modality-decoupled profiling（式2–5，模态内标准化）；② modality-balanced center selection（式6–10，T/V/G 配额与 largest remainder，空角色回收）；③ modality-conditioned gated-output grouping（式11–14，按两模态平均余弦一致性贪心容量分配）；④ weight-space neuron alignment（式15–17，Hungarian 匹配 SwiGLU 三投影神经元）；⑤ center-anchored joint-subspace fusion 与 router reconstruction（式18–23，SVD 保留 $\tau$ 能量、中心锚定权重 $\alpha$、router 取中心行）。全程一次前向统计，无梯度更新，逐 routed MoE 层应用，压缩后为标准 MoE checkpoint，无运行时 indirection/custom kernel。

### 主要贡献
相对既有 pooled expert-merging：提出按 text/visual 分离的冗余定义；给出 T/V/G 受保护中心与分模态一致性分组；在不重训条件下完成参数空间对齐/子空间融合和 router 收缩，并保持压缩后标准 checkpoint。

### 历史地位
待观察：发表 10 天，被引 0 次，施引数据不足。

### 局限与不足
- 作者承认：采用跨层统一的 retained-expert budget $N'$；比例配额不能完全捕获层间冗余、模态特化与专家移除敏感度差异；未来需 utility-aware 的层敏感、非对称预算。
- 分析推断：校准仅用 1,024 个 GQA image–question pairs 的一次前向，目标域/小模态覆盖是落地风险；实验仅两个 backbone（均为 64 experts、top-6）和三个 budget，消融仅四个 benchmark；固定 $\gamma/\tau/\alpha$ 未做跨模型扫描（仅 $\alpha$ 在 DeepSeek-VL2-Tiny、$N'=16$ 扫描）；峰值显存降 51.8% 小于专家参数降 75%，因 attention/embedding/vision 参数未动，部署收益受非专家参数占比限制。

## 背景透镜（chip）
- 瓶颈资源：显存/权重驻留与权重流量；top-6 per-token FLOPs 保持不变，不是主算力瓶颈（Intro/Efficiency）。
- 把什么换成了什么：不是“访存换计算”，而是把全量 64 专家表/大 checkpoint 换成 $N'=16/20/24$ 物理专家 + $N'$ 行 router；在线用更小驻留专家表，离线用一次校准前向、统计与 Hungarian/SVD 融合换推理显存和权重流量（Method/Efficiency）。
- 代价落在哪个环节：离线校准前向、Hungarian 神经元匹配、SVD 子空间融合；在线 checkpoint 为标准 MoE，无额外 indirection/custom kernel，top-6 FLOPs 不变；显存节省受非专家参数限制（Method/Efficiency）。可优化点：逐层预算与校准覆盖（作者 Future Work）；离线融合工程优化（推断）。
- 什么条件下会失效：层间冗余/模态特化/移除敏感度差异大时，固定统一预算与比例配额会错配（作者承认）；校准域偏离或小模态样本不足时，模态条件统计会失准（分析推断）。
- 能否反向迁移到我的领域：可迁移“按 workload/模态分群统计 + 保护 minority 配额 + 中心锚定对齐融合”到芯片背景的专家稀疏化/流水线资源分配；需硬件 profiling 与校准，论文未验证（推断）。

## 客观信号
paper_id：arXiv:2612.21671｜venue：—（arXiv 预印）｜被引：0｜发表至今：10 天｜有无代码：正文未给出代码链接（缺）

## 引用出处
- 单一池化问题、text/visual 分离动机：Abstract、Introduction、Related Work。
- $N=64$、top-6、$N'\in\{16,20,24\}$、校准 1,024 GQA image–question pairs、$\gamma=0.5$、$\tau=0.99$、$\alpha=0.8$：Experimental Setup。
- 75% 专家削减、峰值显存 7.01→3.38 GB、-51.8%、吞吐 4079.9→7114.9 tok/s、1.74×、参数 2422.2M→605.6M、加载 2.5→1.0 s：Abstract、Table 2、Efficiency。
- 固定统一预算局限：Limitations；一次前向无梯度、逐层应用、标准 checkpoint：Method、Router Reconstruction。
