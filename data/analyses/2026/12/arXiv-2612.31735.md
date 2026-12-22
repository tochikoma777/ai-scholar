---
id: "arXiv:2612.31735"
title: "NusaStack: An Open Zero-PyTorch Sovereign Indonesian AI Suite and NusaBench 1.0 Zero-Leakage Benchmarks"
arxiv_id: "2612.31735"
analyzed_at: "2026-12-23"
content_hash: "0832b119cf981e5447a241e946c9a1da4d450d53400eb2b29fc4f48625135b2c"
schema_version: 1
selection_channel: "A1_watchlist"
selection_groups: ["llm-inference", "model-architecture", "agent", "multimodal"]
selection_score: 3.2
selection_tier: null
selection_model: "deepseek-flash"
selection_fulltext: true
---
## TL;DR（三句半）

`paper_id: arXiv:2612.31735`

坐标：缝合（工程集成型）——在既有主干（Qwen3-4B/8B、Qwen3-VL-8B、whisper-small、SpeechT5、mmBERT-small，Table 3）上叠加 LoRA 微调 + 量化 + 自建评测，并附带两处局部方法增量（选择性 INT8 配方、灵敏度引导 DP 背包比特分配，§5）。｜痛点：印尼生产部署在英文中心栈上，卡在六项瓶颈——短上下文截断、UU PDP 标识符未脱敏、方言与语码切换崩溃、领域幻觉、边缘量化不稳定、PyTorch 运行时臃肿（§1）。｜手术：把「通用大模型 + PyTorch」换成「15 个印尼小模型 + 零 PyTorch 运行时（仅 numpy/onnxruntime/huggingface-hub，§4）+ 选择性 INT8 / DP 背包混合 GGUF（§5）+ 18 个零泄漏 benchmark（§3）」。｜疗效：1.949 GB 的 LAMQ Tier B 达到 BF16 的 99.76%、87.65 tok/s（§5.2 Table 2），冷解码比 flash-offload 35B MoE 快 51.5×（§5.2 Panel B）；NusaDoc v3.0 exact-record 3.01%→95.14%（§6.1）。｜代价：需要 imatrix/DP 校准流水线，并依赖自建 benchmark 与自审 CLI（Table 1/§3），且多项 Wave 6 结果仍 Pending（Table 3/4）。

## 六段

### 总体介绍
NusaStack v2.4 是一套面向印尼主权部署的 15 模型开源套件，覆盖 12 类多模态文档 OCR、ASR/TTS、UU PDP 隐私护栏、8 种地方语体、8K 检索、6 个 8B 垂直专家、MCP 工具代理与 token 级 span 审计；配套 NusaBench 1.0，即 18 个 clean-room 评测集 + 零依赖审计 CLI（§3、§6）。

### 核心思想
不做新主干，而是把「合规、域内、边缘」三个约束强绑成 fail-closed 级联：先用确定性规则（NusaVerticalRouter 路由 + NusaSpecialistAdvisor 前后置校验：IGD 急诊分诊、法条编号边界、只读 sqlite3 authorizer、CoreTax/QRIS 安全扫描、禁限农药与非法捕捞拒答，§4），再让 LLM 上场；量化上否定「位宽平均分配」，改为逐边保留关键 FP32 节点（C2/C5）与逐张量 dKL 灵敏度引导的 DP 背包比特分配（LAMQ Tier A/B，§5.1–5.2）；评测上把「零泄漏」当作结构约束——跨切分的实体、签发方、说话人、模板、schema-seed 与 6-gram 全隔离，以及 real_pii_hits=0（§3），而不是事后清洗。

### 技术路线与结构特点
Stage 0 摄入侵入（NusaDoc/NusaVoice/NusaSpeak）→ 1 UU-PDP 脱敏（TamengNusa mmBERT INT8 + 4B 升级判断）→ 1.5 方言转码（NusaDialek-4B）→ 2 8K 检索（NusaRAG mmBERT）→ 2.5 MCP 编排 + 六个 8B 垂直专家 → 3 span 级幻觉审计（NusaVerif C5 + 4B judge）（Figure 1、§6）。运行期纯 Python BPE 解析 tokenizer.json 取精确字符偏移、NumPy 实现 Whisper log-Mel（与 PyTorch STFT 最大差 2.07×10⁻⁵，§4），全权重流式 SHA-256 固定校验；交付面为 OpenAI 兼容 HTTP/MCP server、Cloudflare Workers Edge REST/Web Studio、LangChain/LlamaIndex 连接器与 19 个 HF Spaces（§4、§8）。

### 主要贡献
(1) 18 个 clean-room 评测集 + `nusabench` 四命令审计（audit/summary/verify-parity/export-table），强制跨切分隔离与 SHA-256 一致性（§3 Table 1）；(2) 零 PyTorch 运行时 + 确定性垂直护栏 + 边缘部署面（§4）；(3) ModernBERT 选择性 INT8 配方（C2 用于 8K 检索、C5 仅量化 Gather）与 2,380 次 dKL 探针 / 253 张量的 DP 背包 GGUF 编译，量化了 flash-offload 35B MoE 的 54.98–60.77 MB/tok 冷 I/O 瓶颈（§5）；(4) 15 模型端到端评测 + 七项负结果取证（§6–§7 Table 6）。

### 历史地位
待观察：发表 5 天，被引 0 次，施引数据不足。

### 局限与不足
- **作者承认**（Table 6、§7）：精确标识符检索上 BM25 0.8890 nDCG@10 高于 256d INT8 dense 0.7163，必须做混合融合；TamengNusa ONNX 在 11,391 条真实 YouTube 评论上 benign FPR 0.7789，需 p(judol)≥0.85 门控 + 4B judge；NusaVoice 在干净 FLEURS id_id 上归一化 WER +1.45 pp（17.23%→18.68%）；NusaVerif 在 indonli（n=2,040）仅 0.5319 F1，对比 mDeBERTa-v3 0.7966；8B 专家多步算术仍弱（辞退补偿 26.67%、QRIS 对账 41.67%）；Wave 5 v1.0 过拟合导致 NusaCode 安全 −5.00 pp、NusaAgri 施肥 −48.33 pp；Wave 6 v2.0 多项指标标注 Pending（Table 3/4）。
- **分析推断**：单作者、非学术机构（Bandung, Indonesia）交付 15 模型 + 18 benchmark + 31 checkpoint + 19 Spaces，广度远超单点资源能支撑的深度，关键训练细节（如 val_loss=0.0007、train_loss=0.0014）无法在正文内交叉验证；评测集与审计器由同一作者发布并自审，缺少第三方独立复现；主结果样本量小（n=360/432/420），置信区间宽（最优项 [98.66%, 99.96%]），多处 100.00% 与 0.0000 drop 需在外部数据上复核；"零泄漏"依赖自报的隔离合同与 SHA-256 pin，未见独立审计报告；语料时效（KUHP 2026、PMK 131/2024）使其领域结论随时间衰减。

## 背景透镜（chip）

- **瓶颈资源**：内存容量与冷闪存 I/O 带宽（Table 2 Panel B：35B MoE flash 分片 54.98–60.77 MB/tok disk read，仅 1.246–1.497 tok/s），以及 CPU 单查询延迟（NusaRAG 162.85 MB 规模下 26.4 ms/query）与依赖体积（PyTorch 阻塞 WASM/serverless，§1、§4）。
- **把什么换成了什么**：把「更大的模型 + 更高精度」换成「更小的 4B/8B + 敏感层保留 FP32」（8.051 GB BF16 → 1.949 GB @3.86 bpw，精度 99.76% 不变，§5.2 Panel A），即用位宽分配策略换回显存/闪存 I/O 与算力；同时把 PyTorch 运行时换成 numpy + onnxruntime + huggingface-hub。
- **代价落在哪个环节**：编译与部署前处理环节——2,380 次 dKL 灵敏探针 × 253 张量 + 1,500 行 imatrix + llama.cpp b13097 混合精度编译（§5.2），检索侧需额外 BM25 融合，护栏侧需 4B judge 二次升级路径（p≥0.85 门控，§7），以及纯 Python BPE/STFT 自实现（§4）。以上均可离线一次性完成，不落在推理热路径的通信上。
- **什么条件下会失效**：精确编号类检索（BM25 优于 dense，§7）；多步嵌套算术（26.67%/41.67%，§7）；句对 NLI（0.5319 F1，§7）；干净朗读语音（+1.45 pp 退化，§7）；压缩预算过低时——Tier A 1.550 GB 掉到 93.81%、无 imatrix 的 Q2_K 1.669 GB 崩塌至 45.71%（§5.2 Panel A）。
- **能否反向迁移到我的领域**：可以——(a)「逐边/逐张量灵敏度 + DP 背包分配位宽，关键节点保 FP32」可直接迁移到任何 <2 GB 的边缘压缩；(b)「确定性护栏先于 LLM、LLM 后置校验」适合高合规场景；(c)「跨切分实体/模板/6-gram 隔离 + real_pii_hits=0」的零泄漏评测协议可迁移到隐私敏感评测。注意：其「小模型 + 全驻内存优于大模型 + 闪存流式」的结论只在有内存上限的边缘场景成立，不是通用替换律。

## 客观信号

venue：—（arXiv preprint，v1）｜被引：0｜发表至今：5 天（2026-12-18）｜有无代码：有（`pip install nusastack==2.4.0`、`nusabench==1.0.0`；GitHub ridloabelian/nusabench；HF Hub 31 checkpoints + 19 Spaces；Apache-2.0）

## 引用出处

- NusaDoc v3.0：3.01%→95.14% exact record、99.52% field、n=432、12 genres；New-3 3.70%→97.22%；3D cam 2.08%→89.58% — §6.1、Table 3、Table 4 Panel A
- NusaVoice：WER 53.98%→17.41%、ITN 7.54%→91.65%、n=560 — §6.1、Table 3
- NusaSpeak：WER 64.61%→33.73%、entity 6.76×、RTF 0.9829、n=300 — §6.1
- TamengNusa：0.9756 Threat Macro-F1（ONNX）/ 0.9967（4B judge）、F1 0.9670 PII、135.11 MB、~77.8 ms — §6.2
- NusaDialek-4B：register 11.25%→70.00%、code-switch JSON 0.00%→96.74%、chrF++ 34.52→40.39、n=400 — §6.2 Table 5
- NusaRAG：C2 0.994570 cosine parity（min 0.987048）、162.85 MB、26.4 ms/query；slang 0.2947→0.8190；long trap 0.7163 — §5.1、§6.2
- NusaVerif：C5 0.999998 prob cosine、0.00000 flip rate、0.0000 Span-F1 drop、0.9824 Span-F1、255.71 MB — §5.1、§6.2
- LAMQ：Tier B 1.949 GB / 3.863 bpw / 99.76% [98.66, 99.96] / 87.65 tok/s；Tier A 1.550 GB / 93.81%；Q2_K 1.669 GB / 45.71%；BF16 8.051 GB — §5.2 Table 2 Panel A
- 35B flash-offload：54.98–60.77 MB/tok disk、1.246–1.497 tok/s、准确率 80.83%/82.50%；NusaAgent-4B 0.000 MB/tok、77.178 tok/s、51.5× — §5.2 Table 2 Panel B
- 量化校准：2,380 per-tensor dKL 探针 / 253 tensors / 1,500-row imatrix — §5.2
- 六专家：Edu 42.78%→69.72%、Hukum 37.50%→68.61%（fake-Pasal 97.78%）、Med 29.17%→75.83%（IGD 100.00%）、Fin 13.89%→63.06%（live sqlite3 0.00%→66.67%）、Code 26.11%→48.89%、Agri 52.78%→60.56%，n=360/域 — §6.3、Table 3、Table 4 Panel B
- 负结果：BM25 0.8890 vs dense 0.7163；TamengNusa 0.7789 benign FPR（n=11,391）；FLEURS WER +1.45 pp；NusaVerif indonli 0.5319 vs 0.7966（n=2,040）；多步算术 26.67%/41.67%；NusaCode 安全 −5.00 pp、NusaAgri 施肥 −48.33 pp — §7 Table 6
- 运行期：STFT 最大差 2.07×10⁻⁵ vs PyTorch — §4

（正文未直接引用原文语句，全篇为改写与数字引用；数字为事实性引用，不受词数限制。图表未复制，需图请见原文 Figure 1–4 / Table 1–6。）
