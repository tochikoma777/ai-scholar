---
id: "arXiv:2612.04403"
title: "Harness or Fine-Tuning? Execution-Verified Agents for Qiskit-to-CUDA-Q Porting"
arxiv_id: "2612.04403"
analyzed_at: "2026-12-07"
content_hash: "292c688ec5312e7cd4a0bed6e97c39628e2d552dac6dd3e3f51e7350a383d5a2"
schema_version: 1
selection_channel: "A1_watchlist"
selection_groups: ["ai-infra", "model-architecture", "training-alignment", "agent"]
selection_score: 4.0
selection_tier: null
selection_model: "deepseek-flash"
selection_fulltext: true
---
## TL;DR（三句半）
坐标：演进——在既有 LoRA 微调研究上，加入可开关的执行-验证 agent harness，并做验证器门控级联（§1、§4、§5.9）。｜痛点：Qiskit→CUDA-Q 单次生成/微调在真实 QED-C 核与未见风格上失效，前作 27 个 QED-C 核无一转译（摘要、§1）。｜手术：把“单次答案”改成“执行代码+状态验证+按错重试”的闭环，再用验证器决定是否从 7B 微调升级到 harness（§4、§5.9）。｜疗效：全 640 上级联达 98.9%，高于单独 7B 微调 93.6% 与单独 harness 93.8%（表5、§5.9）。｜代价：引入多回合推理、沙箱执行/验证与级联双模型开销；640 上全 harness 62.8 TFLOP/task，级联 21.3（表6），需优化回合、输出预算与触发率。

## 六段
### 总体介绍
本文是一篇实证研究：在 Qiskit→CUDA-Q 量子代码迁移上，对比“LoRA 微调单次生成”与“执行-验证 agent harness”，并进一步提出验证器门控级联。它回答 harness 哪些组件有效、何时替代/补充微调、计算代价与真实 QED-C 核表现。

### 核心思想
核心不是泛泛“上 agent”，而是利用量子程序可执行、参考态可精确比较这一条件，把状态保真度验证器放进循环，让模型在 API 知识支持下试错。论文主张 harness 的增益主要来自 API reference + loop 内验证；基座模型是否具备 tool-use 后训练决定 loop 能否被使用；微调与 harness 失败任务不同，因此用验证器做门控：便宜微调先跑，拒绝才升级到 harness。

### 技术路线与结构特点
- 任务：640 个翻译任务（240 larger、200 unseen family、200 unseen style）；消融用固定 60 样本；硬任务为 48 个参数化函数 + 27 个 QED-C 核（§3）。
- 验证器：抽取含 `cudaq` 的代码块，去测量，隔离进程执行，状态保真度 ≥0.999 才算对；模型不见参考核；候选进程 >3GB 被杀（§3）。
- Harness 组件：execute、verify、API reference、stopping、output cleaning、final-answer check，均可单独关闭，做 leave-one-out（§4、表1）。
- 模型：Nemotron Cascade 2 30B-A3B（3B active）、GLM-5.3 Flash（18B active）、dense 4B base/adapter、Qwen2.5-Coder 7B、Llama 4 Scout 17B active（§3）。
- 评测：accuracy + 估算推理计算 `2×active params×tokens`；另有 2048 vs 8192 输出预算的测量陷阱分析（§5.2、§5.8）。

### 主要贡献
- 可开关 harness + leave-one-out：API knowledge 与 verification 是主因；弱 run-only verifier 保留大部分增益；只有 execute 没有 verification 反而有害（§5.1、表2）。
- 测量陷阱：输出预算过小会让 stopping rules 看起来有用；8192 并检测截断后该效应消失（§5.2）。
- 证据指向 tool-use 能力而非规模：3B-active Cascade 能用 loop，dense 4B/7B 与 Llama 4 Scout 17B-active 不增益；强制调用 verifier 也难提升小 dense 模型（§5.3–5.4）。
- 真实 QED-C：前作 27 个核无一转译，harness 达到 63–100%（摘要、表4）。
- 计算-精度比较与级联：全 640 上级联 98.9%，约为 harness 计算的三分之一（§5.8–5.9、表5–7）。

### 历史地位
待观察：发表 6 天，被引 0 次，施引数据不足。

### 局限与不足
- 作者承认：消融仅 60/640，小差异区间宽；两个模型走 model-as-a-service 且服务在研究期间变化；4B 的文本工具调用接口可能影响结果；API reference 作者自写；葡萄牙语固定，英文控制只在 60 样本；工具调用格式与 serving stack 交互；单一 harness、单一任务族、CUDA-Q 0.16 CPU；假设 Qiskit 源正确（§7）。
- 分析推断：模型对比受 serving 设置混杂（reasoning off/1024 tokens/text tools vs 8192/native tools），作者在 §6 也承认“not fully controlled”，因此“tool-use 而非规模”的因果强度有限；精确 state-vector 验证为 O(2^n)，只适合小实例；弱验证器作级联门控会放错（§5.9 弱门控放 4 个错核）；计算估计是上限且不含双模型常驻显存与沙箱墙钟（表6、§6）；仅一个领域/语言/框架版本，外部有效性待复现。

## 背景透镜（chip）
- 瓶颈资源：N/A（芯片/硬件）——本文无算力/带宽/显存硬件实验；其自身瓶颈是 LLM 推理计算与显存：表6 用 active params 估 TFLOP/task、total params 定内存，级联需保留 7.6B dense + 31.6B-total MoE。
- 把什么换成了什么：把单次生成/纯微调换成“推理时多回合执行-验证 + 验证器门控升级”；是拿推理计算换鲁棒性，不是访存换计算。
- 代价落在哪个环节：落在模型服务/沙箱执行/验证与级联双模型，不是额外 kernel/通信；640 上 full harness 62.8 TFLOP/task、级联 21.3 TFLOP/task（表6），可优化回合上限、输出预算、弱验证器与触发率。
- 什么条件下会失效：基座无 tool-use 后训练（dense 4B/7B、Llama 4 Scout 17B active）时 loop 不增益；输入接近训练分布时 7B 微调更便宜；输出预算过小（2048）会误判 stopping；精确验证 O(2^n) 只适合小实例。
- 能否反向迁移到我的领域：若领域有廉价可执行验证器，可迁移“快速路径+验证器门控慢路径”的级联模式；芯片硬件映射本身 N/A——本文无 kernel/流水线/稀疏化实验。

## 客观信号
paper_id：arXiv:2612.04403｜venue：—（arXiv:2612.04403v1 [cs.LG], 01 Dec 2026）｜被引：0｜发表至今：6 天｜有无代码：有（GitHub，Apache 2.0；tasks/adapters 来自 [2]，traces 可索取）

## 引用出处
- §5.1 表2：60 任务 full harness 97% [89–99]、single attempt 0%、无 verification 77%、weak verifier 93%、无 API reference 0%。
- 摘要/§5.7 表5：all 640 full harness Cascade 93.8%、GLM 99.8%；Qwen 7B LoRA 93.6%；级联 98.9%。
- 摘要/§5.9 表7：all 640 实跑级联 98.9% [97.8–99.5]，第二级触发 6.4%，21.3 TFLOP/task。
- §5.8 表6：Cascade 2 full harness 640 62.8 TFLOP/task；Qwen 7B LoRA 640 10.0 TFLOP/task。
- §3：640 任务构成、60 样本消融、verifier fidelity ≥0.999、>3GB kill。
- §4/表1：harness 六组件及可开关设计。
- §5.2：2048 输出预算导致 stopping rules 假效应；8192 后消失。
- §6/§7：计算估计不含双模型显存与沙箱墙钟；弱 verifier 作门控会放错；作者列出的外部效度限制。
