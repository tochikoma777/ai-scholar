---
id: "arXiv:2612.22935"
title: "BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching"
arxiv_id: "2612.22935"
analyzed_at: "2026-12-16"
content_hash: "f2a3e87005541d7bf20feb0dfe3a4aeaadb3a4341c2389067c4a8080edbfbcf6"
schema_version: 1
selection_channel: "A1_watchlist"
selection_groups: ["llm-inference", "ai-infra", "model-architecture", "agent"]
selection_score: 4.0
selection_tier: null
selection_model: "deepseek-flash"
selection_fulltext: true
---
## TL;DR（三句半）

坐标：演进 —— 在 FreeToken 之上新增并发学习器 / 调度器 / CUDA‑VMM 统一内存池（§7：约 12,900 行代码，其中 10,100 行新增或修改），把离线成本模型 + 在线控制闭环接入本地 MoE 卸载引擎｜痛点：本地消费级 GPU 场景，MoE 权重超出显存只能保留 expert cache，而它与请求 KV 争用同一块显存，decode 吞吐在中间批量处见顶，且上下文从 1K 增到 30K 时最优批量下降 2–4×（§2.3），串行执行损失 1.88–6.35×、continuous batching 损失 1.47–1.86×（§1、§8.3）｜手术：把「固定批量 / 贪心填满显存」换成「在线追踪随请求平均内存 x̄ 移动的最优并发 k\*(x̄)」，靠仅含两个工作负载参数 (α,β) 的 LRU miss 模型 + 每 128 步一轮的在线拟合 + CUDA VMM 在固定虚拟地址下无拷贝地把物理块在 KV 与 expert cache 间重映射｜疗效：最高 1.75× Strata 的 decode 吞吐（§8.2，64 并发会话），总 decode 时间平均只比知道未来长度的离线 LP 调度多 1.4%（§8.3）｜代价：引入 pause–resume 与 VMM 重映射开销（一次 pause→resume 67–70 ms + 4.4–5.7 ms/千 token，全程占 0.1–1.7%，映射管理占 1.4% host 时间，§6.1–6.2）与最多 4.3 GiB host 暂停态缓冲（§8.3），落地需优化换批频率、block 回收路径与 host 内存预算

## 六段

### 总体介绍
BigRabbit 是面向消费级/工作站 GPU 的 MoE 卸载服务引擎。它解决的问题是：当专家权重驻留主机内存、GPU 只留一份 expert cache 时，请求 KV 状态与 expert cache 争用同一块显存，decode 吞吐因此存在一个内点最优并发数，且该值随上下文增长不断移位，现有本地引擎（串行或静态 slot）与 datacenter 式连续批处理都抓不住它。

### 核心思想
不是「固定批量」也不是「填满显存」，而是把并发数当作一个**受内存竞争决定的可控量**：每 token 解码时间 = 共享步成本（t0 + dD(k)）/k（随 k 递减）+ 每请求成本 c + miss 成本 πX(k, M−kx̄)/k（随 k 递增），故在 t0 ≥ d·D_min 条件下严格单峰、唯一最优 k\*(x̄)，且 x̄ 增大时 k\* 严格下降（定理 1）。第二个更关键的思想是**请求内存守恒**：每个被解码的 token 无论排在哪个 step 都占用其请求内存，所以任何调度下的总请求内存相同，调度只能通过 g\* 的曲率获益——因此「每步都贴着当前峰值」就不需要预测未来到达与输出长度，误差被 ε_mix（实测 0.06–0.90%）与尾部余量界住（定理 2）。于是控制问题被压缩为：只需在线学两个**与上下文长度无关**的工作负载参数 (α, β)。

### 技术路线与结构特点
三段闭合控制环（图 4）：
1. **性能模型（§4）**：T_step = t0 + c·k + d·D(k) + π·X(k,C)；miss 模型把专家流行度偏斜建成 Gamma(α)、请求内复用建成工作集 T^β、LRU 用 Che 近似，得 U(k,T) = W[1−(1+ρkT^β/α)^(−α)] 与 X(k,C) = U(k,T_C+1) − C；硬件常数 (t0, c, d, π) 每平台标定一次，混合 CPU–PCIe 执行时 1/π = 1/t_P + 1/t_C。对 8 条记录路由的工作负载做交叉验证，miss 预测误差 5.6–11.7%（均值 7.5%）。
2. **在线并发学习器（§5）**：每 S = 128 个稳态 decode step 一轮，m = 2 轮几何间隔初始化，之后对步数加权的 log-miss 做最小二乘拟合 (α̂, β̂)，直接由解析式重算目标批量，含 bounded stepping（最多外推一档）与 ε = 0.2 邻域探测（保证峰值两侧持续有观测）。
3. **统一显存池 + 调度器（§6）**：按 VMM 最小粒度（A6000 上 2 MiB）预分配物理块池，各张量预留各自连续虚拟地址区间，引擎在块级重映射物理后端 → 无需拷贝、不重写 kernel、不需重捕获 CUDA graph；expert cache 保底一整层专家，其余槽位可回收，并为每个运行请求预留一块 headroom；被暂停的最晚进入请求的状态搬到 host state tier（而非重算）；长 prompt 隔离在独立 prefill wave（每个运行请求搭一个 decode token），短 prompt 按 nq < E·ln(2E) 判据走 inline 按需加载。实现上有两条内存安全不变量：map-before-use / reclaim-after-use。

### 主要贡献
1. 首个（作者自述，此处不作为证据）针对「请求状态与 expert cache 争用显存」的 step-time 性能模型，并证明最优批量存在且唯一、随上下文严格下降（定理 1）。
2. 定理 2：给出「逐步贴峰值 ≈ 离线最优」的条件式界 1 + ε_mix + δ，且与到达顺序无关（FCFS 亦可），从而免去 lookahead。
3. 只需学两个与上下文无关参数即可跟踪移动峰值的在线算法（含收敛性与探测开销命题）。
4. 开源实现（基于 FreeToken，约 12,900 行）与三 GPU × 三量化共九组设置的端到端评测；消融：统一内存池 1.47×、在线调度 1.33×、wave prefill 1.15×，合计 2.25×（§8.4）。

### 历史地位
待观察：发表 2 天，被引 0 次，施引数据不足。

### 局限与不足
- **作者承认（§9）**：只优化聚合 decode 吞吐，不覆盖 TPOT SLO 等延迟目标；用统计量 U(k,T) 近似 token→expert 路由，无法按专家亲和度成组批（这解释了到 routing-known 上界仍有差距，§8.3 报 14.8%）；不含 speculative decoding（其验证步会改变专家工作集会破坏模型）；KV 仍在 GPU，未把稀疏注意力 + KV 卸载引入池内计价；学习器历史摘要无衰减，分布突变需指数衰减；仅单 GPU，多卡需跨卡协调。
- **分析推断（我加的）**：模型建立在 LRU 策略 + 稳态假设之上（批变化后的 warm-up 步被排除），换缓存策略需重写 miss 律；Gamma 拟合与工作集复用假设在路由高度非平稳或 per-request 差异大时可能失准，尽管 g 在极小值附近平坦使误判代价低（§5 报 k\*±1~2 内 per-token 时间差 1.7%）；定理 1 依赖 t0 ≥ d·D_min（A6000 上 t0 = 11.3 ms 对 d·D_min ≤ 1.1 ms，约 10× 裕度），在固定开销小的硬件/小模型上可能不成立；需要 per-platform 标定四个硬件常数；存在明确负收益点（AIME on RTX 5090 + UD-IQ4_XS 仅 0.93× Strata，§8.2）与收益稀释区（GLM-5.3-Flash 峰谷平坦，最佳批量仅比串行快 11%，与 fixed-8 差 4%，§8.5）；host 侧需承载最多 4.3 GiB 暂停态。

## 背景透镜（chip）

- **瓶颈资源**：显存**容量**（而非算力/带宽）。论文明确表达为同一 VRAM 预算 M 在请求状态（KV/循环层状态）与 expert cache 之间的分配；miss 的换算代价则由 PCIe H2D 带宽（表 1：Gen4 18.4 GB/s、Gen5 57.1 GB/s）与 CPU 访存带宽决定，故表 1 需同时报 VRAM / 显存带宽 / H2D / 初始驻留比例。
- **把什么换成了什么**：用「更大的批量（摊薄固定步开销 t0 与共享专家读）」换「更小的 expert cache（更多 PCIe/CPU 侧 miss）」；反过来，在上下文变长时用「更小批量」把显存让回给 expert cache。同时用「host 内存 + PCIe」换「GPU 显存」（暂停态下沉，而非丢弃重算）。
- **代价落在哪个环节**：落在**换批点**与**显存重分配路径**（不是在 decode kernel 内）：(a) 一次 pause–resume 固定 67–70 ms + 约 4.4–5.7 ms/千 token 上下文（§6.2），全程累计仅占 0.1–1.7%；(b) host 侧 VMM 映射与同步在 8.69 s 解码窗口中占 125 ms（1.4%），块取整浪费 0.04%；(c) 学习器 20–25 μs/step CPU + 4–15 ms/轮重拟合，总计约 0.04%（§7）。**可优化**：靠 128 步一轮降低换批频率、每请求预留一块 headroom、以「先回收已释放块再动 expert 槽」的顺序减少热专家驱逐、把所有映射操作移出 CUDA graph 重放路径。
- **什么条件下会失效**：a) 上下文极长/请求内存增长陡（k\* 掉到 2，如 GLM-5.3-Flash 30K 时 4→2；Qwen3.6-35B 16→4）；b) 初始 expert 驻留率很高（A6000 IQ2 达 95.5%）→ thrashing 有限，收益缩到 3–8%，极端情况为 0.93× 负收益；c) g\* 谷太平坦（GLM-5.3-Flash 与 fixed-8 差 4%）；d) 缓存策略非 LRU 或分布非平稳；e) 投机解码；f) 若 host 内存耗尽，暂停态退回重算，代价回升。
- **能否反向迁移到我的领域**：可以，迁移的不是 MoE 细节而是两条论证模板：①「预算在两块相互争夺的容量池之间分配 + 单位工作量的资源占用与调度无关」⇒ 存在内点最优，且贴每步最优即近似离线最优（无需 lookahead）；② 两级控制解耦——慢环只学 2 个与状态长度无关的分布参数并解析求最优点，快环只做执行与观测——以及「暂停到便宜层级而非重算」的物化策略。原论文未讨论对其余领域的类推，此处迁移判断为分析推断。

## 客观信号

paper_id：arXiv:2612.22935｜venue：—（arXiv 技术报告，cs.AI，2026-12-14）｜被引：0｜发表至今：2 天｜有无代码：有，https://github.com/ProjectDMX/BigRabbit｜作者机构：University of Maryland College Park、University of California Los Angeles

## 引用出处

（数字均为事实引用，未直接摘录原文；全部来自该论文）

| 数字/事实 | 定位 |
|---|---|
| 串行损失 1.88–6.35×；最优批量 19–40、固定批量慢 1.32× | §1 Introduction；§8.3 |
| datacenter continuous batching 损失最多 1.86×（实测 1.47–1.86×） | §1；§8.3 |
| 最优批量跨 2–48；1K→30K 上下文时峰值降 2–4×；欠批损失 6.3×、过批 3.0× | §2.3，图 3 |
| miss 模型交叉验证误差 5.6–11.7%，均值 7.5%（8 条路由记录工作负载） | §4.2 |
| t0 = 11.3 ms vs d·D_min ≤ 1.1 ms（≥10× 裕度，RTX A6000） | §4.3 |
| ε_mix 范围 0.06–0.90%（六组设置明细 0.056%–0.899%） | §4.4；附录 C 表 |
| 平均比离线 LP 多 1.4% decode 时间；距 routing-known 上界 14.8% | §1；§8.3 |
| 最高 1.75×、平均 1.39× Strata decode 吞吐；P95 低 1.2–2.9×（vs FreeToken）/1.4–3.1×（vs Strata）；例外 0.93× Strata（AIME, RTX 5090, UD-IQ4_XS） | §8.2，图 7 |
| 多 agent 3D 场景：15.9 min vs 18.0（tuned Strata）/22.8（serial Strata）/46–104 min（2.88–6.58×） | §8.2，图 2 |
| 消融：内存池 1.47×、在线调度 1.33×、wave prefill 1.15×，合计 2.25× | §8.4，图 10 |
| VMM host 侧映射 125 ms / 8.69 s = 1.4%；池未用 0.04% | §6.1 |
| pause–resume 67–70 ms + 4.4–5.7 ms/千 token；全程占 0.1–1.7% | §6.2 |
| 学习器 20–25 μs/step、4–15 ms/轮、约 0.04%；ε = 0.2、S = 128、m = 2；探测开销 ≤0.34%；k\*±1~2 内 1.7% | §5；§7 |
| 混合负载：未分配 ≤0.10 GiB / 38.5 GiB；host 暂停态最多 4.3 GiB；静态预留会把 cache 压到 26.7 GiB；39 min vs load control 46 min / fixed-40 52 min | §8.3，图 9 |
| 泛化：Qwen3.6-35B-A3B 峰值 16→4；GLM-5.3-Flash 4→2、最佳批量仅比串行快 11%、与 fixed-8 差 4% | §8.5，图 11 |
| 平台：RTX 4090 24GB/1008 GB/s/H2D 18.4；RTX 5090 32GB/1792/H2D 57.1；A6000 48GB/768/H2D 26.7；初始驻留 24.6–95.5% | 表 1 |
| 代码规模约 12,900 行（10,100 新增或修改，2,700 保留），基于 FreeToken | §7 |
| 只优化聚合 decode 吞吐、路由统计近似、不含投机解码/KV 卸载、学习器无衰减、单 GPU | §9 Discussion |
