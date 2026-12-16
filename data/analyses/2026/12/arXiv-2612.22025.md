---
id: "arXiv:2612.22025"
title: "Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents"
arxiv_id: "2612.22025"
analyzed_at: "2026-12-17"
content_hash: "a362c58f0c9400353c1a6d842ed9bfd1458051be8b7441047bc10cf2982d71a1"
schema_version: 1
selection_channel: "A1_watchlist"
selection_groups: ["llm-inference", "model-architecture", "training-alignment", "agent"]
selection_score: 4.0
selection_tier: null
selection_model: "deepseek-flash"
selection_fulltext: true
---
## TL;DR（三句半）
坐标：演进——在 Nanbeige4.2-3B 的 Mid→SFT→RL 管线中新增 OPD，并以 Nanbeige4.3-33B 为教师（§2；Abstract）｜痛点：同规模域专家作 OPD 教师时，教师自身能力受参数规模限制（§1）｜手术：把同规模域专家教师换成 33B 同族教师，OPD 置于 SFT 与 RL 之间，并加入 token 级 reverse KL 与 batch-normalized reward weighting（§1–§3）｜疗效：GDPval 从 SFT 24.36 到 SFT+OPD 51.92，+27.56 分（§4.3.1 Table 4）｜代价：新增 33B 教师前向、judge 评分与数据筛选/缓存开销（论文未量化；分析推断），落地要优化教师推理与评分成本。

## 六段
### 总体介绍
Nanbeige4.3-3B 是 3B non-embedding 参数的 Looped Transformer 紧凑模型，用同族 33B 教师做跨尺度 on-policy distillation，以增强长程多轮 agent 能力。

### 核心思想
把 OPD 当作 SFT 与 RL 之间的能力桥接器：在学生自己生成的 rollout 上给 token 级教师信号，并用 response 级权重把梯度集中到“学生明显更弱、教师明显更优”的回复；数据侧主动构造和保留这类状态。

### 技术路线与结构特点
四阶段管线：Mid-Training→SFT→OPD→RL；OPD 内部先做 trajectory slicing、hybrid-thinking mixing、targeted turn enhancement、capability-aware sampling，再做 prefix-conditioned rollout、clip 后 token advantage、无 PPO clipping/ref-KL/entropy 的 IS 目标，并以 judge 对 student vs teacher reference 的批内 min-max 归一化分数生成反权重 \(w_i=1-r_i\)（§2–§3）。

### 主要贡献
相对同规模专家 OPD 范式，新增：跨尺度同族 33B 教师 OPD；reward-weighted OPD 目标与 batch-normalized reward weighting；面向失败 turn、关键 turn 与能力差距的数据策展；41 个 benchmark、跨 harness 与非思考模式评估（§1–§4）。

### 历史地位
待观察：发表 3 天，被引 0 次，施引数据不足

### 局限与不足
- 作者承认：检索泄漏控制只能降低暴露、不能证明运行无泄漏，且 10-token 连续匹配可能误排独立来源（附录 B.2）。
- 分析推断：依赖 33B 教师与 judge，训练成本/复现门槛高且论文未量化；OPD rollout 不执行 tool call（§3.2.1），可能限制真实多轮错误恢复训练；0.8/0.2 过滤阈值与 batch 归一化对批次组成敏感。

## 背景透镜（chip）
- 瓶颈资源：N/A — 论文非芯片/硬件论文，未报告算力、带宽或显存。
- 把什么换成了什么：N/A — 非硬件；训练方法层面是把同规模专家监督换成跨尺度 33B 教师监督，不是“访存换计算”。
- 代价落在哪个环节：OPD 阶段的 33B teacher logprob 计算、judge 评分与数据筛选；可复用教师参考回复缓存（§3.2.3），但算力数字未给（分析推断）。
- 什么条件下会失效：作者未系统给出；数据侧会过滤教师评分<0.8 或学生>0.2 的 prefix（§3.1.3），其他失效边界未报告（分析推断）。
- 能否反向迁移到我的领域：可迁移的是“错误/关键 turn 上采样 + 批内归一化奖励加权”的数据选择与蒸馏思路；不是硬件稀疏化/流水线方案（N/A — 非硬件论文）。

## 客观信号
paper_id：arXiv:2612.22025｜venue：—｜被引：0｜发表至今：3 天｜有无代码：有（§2 给出 GitHub: Nanbeige/venus；Abstract 给出 HuggingFace 权重）

## 引用出处
- 3B non-embedding、33B teacher：Abstract、§1–§2
- 四阶段管线与 OPD 位置：§2
- GDPval 24.36→51.92（+27.56）：§4.3.1 Table 4
- 41 benchmarks：Abstract、§4.1
- 阈值 teacher≥0.8、student≤0.2：§3.1.3
- 0 被引/3 天：输入元数据（非正文）
