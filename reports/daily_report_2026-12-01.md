# AI × 量化交易前沿日报 — 2026-12-01

> 共收录 **20** 条 | 信息源成功 **7** 个 / 失败 **5** 个

## ⭐ Top 3 亮点

1. **[Don't Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation](https://arxiv.org/abs/2611.37390v1)** — `arXiv q-fin` · score 12
2. **[LLM Agent Performance on Obfuscated Financial Data](https://arxiv.org/abs/2611.37177v1)** — `arXiv q-fin` · score 12
3. **[ProvenanceTrace: Atomic Claim Verification Across Financial and Open-Domain AI Systems](https://arxiv.org/abs/2611.36371v1)** — `arXiv q-fin` · score 11

---

## 【量化精选】

### 1. [Generalised Market Impact for Equities and Derivatives](https://arxiv.org/abs/2611.37685v1)

- **来源**: arXiv q-fin | **评分**: 8 | **时间**: 2026-11-27 16:16 UTC
- **摘要**: 传统市场冲击研究多从流动性吃单方视角出发，本文转而站在流动性提供方立场：在均值-方差准则下推导做市商报价调整随持仓规模的标度规律，其指数由增量组合方差随规模与时间的标度、以及预期持有期与规模的关系三者决定，并推广至期权，解释库存风险如何影响报价。
- 💡 **为何关注**: 为做市与 execution 算法提供了统一的库存定价标度理论，高频与期权做市团队可据此校准报价偏移。

### 2. [From Prompt to Variable: How Acceptance, Section, and Label Rules Shape LLM-Extracted Financial Disclosures](https://arxiv.org/abs/2611.37293v1)

- **来源**: arXiv q-fin | **评分**: 8 | **时间**: 2026-11-27 11:29 UTC
- **摘要**: 作者用 4 种 LLM 配置处理 15,600 份 10-K 文件（2000–2025），固定模型输出不变，仅改变验收规则、章节选择与标签规则进行回放，发现即使同一模型同一提示，不同的后处理规则也能构造出不同变量并得出相反的经验结论；「全有或全无」式验收会系统性偏向更短、更新的披露文本。
- 💡 **为何关注**: 警示用 LLM 提取财报变量做因子研究的从业者：结论可能对后处理规则高度敏感，稳健性检验必须覆盖提取管线本身。

### 3. [When Multi-LLM Agreement Misses Shared Errors: Evidence from Debt Covenants in 10-K Filings](https://arxiv.org/abs/2611.37296v1)

- **来源**: arXiv q-fin | **评分**: 7 | **时间**: 2026-11-27 11:29 UTC
- **摘要**: 多 LLM 一致性常被当作自动标注准确的凭证，其隐含假设是各模型误差相互独立。本文以 10-K 文件中的债务契约提取为测试场景，证明原始一致性可能掩盖管线规则在所有模型中诱发的共同错误，即模型间「共享错误」会导致共识失效。
- 💡 **为何关注**: 对用多模型投票清洗金融文本数据的团队是重要警示：共识≠正确，需针对共享错误模式设计额外的验证机制。

### 4. [Expected Shortfall under the Asymmetric Laplace Working Likelihood in Bayesian Quantile Regression](https://arxiv.org/abs/2611.36770v1)

- **来源**: arXiv q-fin | **评分**: 7 | **时间**: 2026-11-27 01:17 UTC
- **摘要**: 贝叶斯分位数回归常用非对称拉普拉斯（AL）工作似然估计 VaR，其每次后验抽样也能顺带给出期望亏损（ES）及可信区间。本文指出该 ES 区间的中心位置存在系统性偏差，并给出修正方法，使同一拟合能同时产出校准良好的 VaR 与 ES 推断。
- 💡 **为何关注**: 风险度量是组合管理核心，该修正让贝叶斯 VaR/ES 联合估计更可信，适合用分位数回归做尾部风险管理的量化团队。

### 5. [Robust Nash Equilibria in Competitive Investment and Consumption Games with Relative Performance](https://arxiv.org/abs/2611.36589v1)

- **来源**: arXiv q-fin | **评分**: 7 | **时间**: 2026-11-26 19:16 UTC
- **摘要**: 研究一类带相对业绩考量的稳健投资-消费博弈：投资者在意自身财富与消费相对于群体均值的表现，且面对共同的不确定市场参数。在显式充分条件下构造出带确定性最坏情形参数轮廓的稳健纳什均衡，并揭示竞争会改变最坏情形的公共波动率——多资产市场中最低可行波动率反而可能成为最坏情形。
- 💡 **为何关注**: 为相对业绩竞争下的资产配置提供鲁棒均衡刻画，对理解基金排名竞争如何放大市场波动有理论价值。

### 6. [Calibration of the Hull-White One-Factor Model for amortizing Bermudan swaptions: How much calibration is actually necessary?](https://arxiv.org/abs/2611.36234v1)

- **来源**: arXiv q-fin | **评分**: 7 | **时间**: 2026-11-26 15:23 UTC
- **摘要**: 针对摊还型百慕大互换期权缺乏一致市场报价、无法用核心欧式互换期权直接校准的问题，本文梳理了用篮子复制生成合成目标价格的文献做法，并系统回答「到底需要多少校准」：比较不同校准集规模对 Hull-White 单因子模型定价精度的影响，给出实务上的最小充分校准方案。
- 💡 **为何关注**: 利率衍生品定价的实操指南，对做市与固收量化团队在模型校准成本与精度间的取舍有直接参考价值。

### 7. [Exact Quantum Search for Standard Quadratic Programming: Explicit Reversible Oracles and Resource Counts](https://arxiv.org/abs/2611.37725v1)

- **来源**: arXiv q-fin | **评分**: 6 | **时间**: 2026-11-27 16:40 UTC
- **摘要**: 标准二次规划（StQP）是 NP 难的单纯形上二次优化，覆盖一大类组合优化问题。本文提出无需离散化决策变量的门模型量子算法：利用结构性结论将 StQP 归约为对容许支撑集的有限搜索，再施加量子最小值查找，并给出显式可逆预言机与具体资源计数。
- 💡 **为何关注**: 组合优化是组合构建的核心，该工作为量子加速求解这类 NP 难问题提供了可核算的资源蓝图，适合关注量子金融前沿者。

### 8. [Perfect Bayesian equilibrium in a zero-sum stopping game with asymmetric foresight](https://arxiv.org/abs/2611.37163v1)

- **来源**: arXiv q-fin | **评分**: 6 | **时间**: 2026-11-27 09:57 UTC
- **摘要**: 本文为一类新型连续时间零和停止博弈给出闭式鞍点：标的过程为一维扩散，双方均观测到路径，但一方还掌握关于未来状态的额外信息（非对称先见）。作者将完美贝叶斯均衡概念推广到连续时间非对称信息场景，并通过创新方法构造出鞍点均衡。
- 💡 **为何关注**: 带非对称信息的最优停止理论对期权行权、做市对抗与 insider 建模有理论意义，是高频博弈建模的数学前沿。

### 9. [Accounting for News](https://arxiv.org/abs/2611.36771v1)

- **来源**: arXiv q-fin | **评分**: 6 | **时间**: 2026-11-27 01:20 UTC
- **摘要**: 语言模型的新闻嵌入能解释收益但缺乏经济含义。本文将文本「意义」定义为它对预期结果的修正，利用恒等式把文本所解释的价格变动分解到基本面、后续收益与估值三部分；在十年 8-K 公告样本中，文本解释了事件日收益方差的 5.5%，并承载了事件日收益与次年销售增长联动性的 28%。
- 💡 **为何关注**: 为 NLP 新闻因子赋予了可解释的经济记账框架，量化者可据此评估文本信号究竟定价了基本面还是估值 noise。

## 【AI 前沿】

### 1. [Last Week in AI #348 - IPO->Correction, new GPTs and Geminis, Nvidia’s Fate](https://lastweekin.ai/p/last-week-in-ai-348-ipo-correction)

- **来源**: Last Week in AI (替代 The Batch) | **评分**: 4 | **时间**: 2026-11-21 08:41 UTC
- **摘要**: 本期 Last Week in AI 周刊聚焦：Anthropic 以 810 亿美元估值 IPO、AI 板块进入回调、黄仁勋卸任英伟达职务、中美就军事 AI 达成协议等重大行业动态，是把握 AI 产业宏观节奏的一周综述。
- 💡 **为何关注**: AI 板块估值与监管动态直接影响 AI 概念股与相关衍生品定价，是跨资产配置者必读的行业情绪温度计。

## 【交叉热点（quant×ai）】

### 1. [Don't Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation](https://arxiv.org/abs/2611.37390v1)

- **来源**: arXiv q-fin | **评分**: 12 | **时间**: 2026-11-27 12:55 UTC
- **摘要**: 本文提出 RoleCast 新范式：不直接建模价格，而是建模投资者行为。用真实 13F 持仓披露训练 LLM 智能体模拟各类投资者原型的调仓动作，再将这些动作聚合为模拟市场需求，通过闭式方程推出价格预测，并采用在线策略蒸馏解决模仿真实投资者的两大挑战。
- 💡 **为何关注**: 将多智能体 LLM 与机构持仓数据结合用于价格预测，是「agent-based 市场建模」落地的代表性思路，值得做多因子/事件驱动策略者跟踪。
- **标签**: quant x ai 交叉

### 2. [LLM Agent Performance on Obfuscated Financial Data](https://arxiv.org/abs/2611.37177v1)

- **来源**: arXiv q-fin | **评分**: 12 | **时间**: 2026-11-27 10:08 UTC
- **摘要**: 针对 LLM 智能体做金融预测与资金管理的评估难题（难以获取对冲基金级数据、同提示下输出波动大、预测精度与资金配置相互纠缠），作者在脱敏的对冲基金级期货数据上从三个维度系统测评：固定提示的纯数据环境、自建黑客松平台以及更真实的交互场景，量化拆解了智能体的能力与方差来源。
- 💡 **为何关注**: 为「LLM 能否直接管钱」提供了少见的对冲基金级数据基准与评估方法论，对搭建 AI 交易智能体的团队是直接可参考的评测框架。
- **标签**: quant x ai 交叉

### 3. [ProvenanceTrace: Atomic Claim Verification Across Financial and Open-Domain AI Systems](https://arxiv.org/abs/2611.36371v1)

- **来源**: arXiv q-fin | **评分**: 11 | **时间**: 2026-11-26 16:46 UTC
- **摘要**: 这是一篇愿景论文，提出 ProvenanceTrace 企业级集成框架：将 LLM 输出分解为原子级声明，并通过检索把每条声明链接到证据或标记为无依据，弥补现有文档级溯源系统在声明级证据上的缺口，以满足金融等高风险场景对可审计性与问责的要求。
- 💡 **为何关注**: 金融场景落地 LLM 的合规瓶颈在可审计性，声明级溯源框架对构建研报生成、合规审查类 AI 工具的团队有直接借鉴意义。
- **标签**: quant x ai 交叉

### 4. [AutoSpec: Towards Verifiable Software Development via Automated Theorem Proving](https://arxiv.org/abs/2611.37395v1)

- **来源**: arXiv AI+Finance 搜索 | **评分**: 6 | **时间**: 2026-11-27 13:00 UTC
- **摘要**: AutoSpec 是一个 Rust-to-Lean 工具链与基准，让编码智能体能为已有程序实现证明其数学规约，并把基于翻译的形式化验证扩展到数值算法——将程序计算与 Lean 的数学抽象打通。基准含九大算法领域共 159 个测试用例，首次将实现与规约证明解耦评估。
- 💡 **为何关注**: 交易与定价代码的正确性至关重要，自动化定理证明的进展意味着未来数值核心代码有望获得机器可验证的正确性保证。

### 5. [GeoGroup: Scalable Geometry-Preserving Dictionary Sharing for LLM Compression](https://arxiv.org/abs/2611.37838v1)

- **来源**: arXiv AI+Finance 搜索 | **评分**: 5 | **时间**: 2026-11-27 18:00 UTC
- **摘要**: 针对 LLM 跨层冗余压缩，GeoGroup 提出免训练框架：在任意大小的投影组间共享稀疏字典，同时通过无矩阵的预条件共轭梯度求解器保留每个投影的激活几何结构，克服了池化统计抹平差异或仅限成对共享的既有局限。
- 💡 **为何关注**: LLM 压缩直接降低推理成本，对本地部署金融大模型做实时信号处理的团队是实用的效率技术。

### 6. [Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference](https://arxiv.org/abs/2611.37574v1)

- **来源**: arXiv AI+Finance 搜索 | **评分**: 5 | **时间**: 2026-11-27 14:59 UTC
- **摘要**: 扩散/流模型迭代采样成本高，缓存加速依赖轻量代理差异度决定何时刷新缓存，但代理只是不可获得的真实差异的点估计，规则本身不可靠。Conformal Cache 用共形预测为代理差异构造有统计保证的校准阈值，在保持画质的同时可靠地加速生成式推理。
- 💡 **为何关注**: 共形预测提供无分布假设的误差控制，这种「带保证的近似」思想同样适用于交易中用代理模型加速复杂定价/模拟的场景。

### 7. [JAMS: Optimizing Training-Free Decision Models with Judge-Gated Agentic Middleware Search](https://arxiv.org/abs/2611.37474v1)

- **来源**: arXiv AI+Finance 搜索 | **评分**: 5 | **时间**: 2026-11-27 13:53 UTC
- **摘要**: 决策模型把输入与候选选项映射为概率分布，支撑分类、路由、打分与验证。免训练方法直接基于现成 LLM 构建此类模型，但既有方法仅靠固定的手工流程适配。JAMS 提出「裁判门控的智能体中间件搜索」，自动搜索适配流程以优化免训练决策模型性能。
- 💡 **为何关注**: 交易信号路由、新闻分类等大量环节本质是决策模型，自动化搜索适配流程可减少手工调 prompt 的成本并提升稳定性。

### 8. [CAUSE: Context-Anchored State Editing for Modality-Consistent Multimodal Unlearning](https://arxiv.org/abs/2611.37104v1)

- **来源**: arXiv AI+Finance 搜索 | **评分**: 5 | **时间**: 2026-11-27 09:01 UTC
- **摘要**: 多模态大模型会通过视觉证据或文本查询泄露记忆的事实关联，而跨模态一致遗忘是多模态遗忘的根本难题：抑制单一模态无法阻止知识从另一模态恢复。CAUSE 通过「上下文锚定的状态编辑」建立可控机制，在保留无关知识的同时实现模态一致的定向遗忘。
- 💡 **为何关注**: 数据合规（如被遗忘权）正约束金融 AI 训练，模态一致的机器遗忘技术对需要删除敏感数据的模型治理有前瞻价值。

### 9. [Babelfish: Balancing Quality and Latency in SimulST](https://arxiv.org/abs/2611.37088v1)

- **来源**: arXiv AI+Finance 搜索 | **评分**: 5 | **时间**: 2026-11-27 08:46 UTC
- **摘要**: Babelfish 是开源的英中双向同声传译端到端模型，基于 Qwen3-Omni-30B-A3B 微调。核心创新是从离线模型推导流式监督：用 Qwen3-Omni 对渐进音频前缀下的教师译文打分，分数变化指示目标内容何时被已观测语音支撑，据此训练「何时译、译什么」，在质量与延迟间取得平衡。
- 💡 **为何关注**: 从离线模型蒸馏流式决策信号的思路，与交易中用慢速深度模型指导实时轻量策略的架构异曲同工。

## 【开源项目动态】

### 1. [[TauricResearch/TradingAgents] PR: feat(sentiment): add Bluesky, Mastodon & Fear & Greed sources (free, no-auth)](https://github.com/TauricResearch/TradingAgents/pull/922)

- **来源**: GitHub 项目动态 | **评分**: 5 | **时间**: 2026-11-30 04:32 UTC
- **摘要**: TradingAgents 项目的这个 PR 将情绪分析模块的预取数据源从 3 个扩展到 6 个，全部使用免 API key 的公开端点：在新闻、StockTwits、Reddit 之外新增 Bluesky（AT 协议公开搜索）、Mastodon 与 Fear & Greed 指数三个互补情绪信号。
- 💡 **为何关注**: 零成本扩充情绪因子数据源是 AI 交易智能体的实用升级，可直接复用到自有情绪面策略的数据管线中。

---

## 信息源抓取状态

| 信息源 | 类型 | 侧别 | 状态 | 条数 | 备注 |
| --- | --- | --- | --- | --- | --- |
| [Quantocracy](https://quantocracy.com/feed/) | rss | quant | ❌ 失败 | 0 | HTTPSConnectionPool(host='quantocracy.com', port=443): Max retries exceeded with url: /feed/ (Caused by SSLError(SSLEOFE |
| [Hugging Face Daily Papers](https://huggingface.co/papers/rss) | rss | ai | ❌ 失败 | 0 | HTTPSConnectionPool(host='huggingface.co', port=443): Max retries exceeded with url: /api/daily_papers (Caused by SSLErr |
| [r/algotrading](https://www.reddit.com/r/algotrading/) | reddit | quant | ❌ 失败 | 0 | HTTPSConnectionPool(host='www.reddit.com', port=443): Max retries exceeded with url: /r/algotrading/hot.json?limit=25 (C |
| [r/quant](https://www.reddit.com/r/quant/) | reddit | quant | ❌ 失败 | 0 | HTTPSConnectionPool(host='www.reddit.com', port=443): Max retries exceeded with url: /r/quant/hot.json?limit=25 (Caused  |
| [r/MachineLearning](https://www.reddit.com/r/MachineLearning/) | reddit | ai | ❌ 失败 | 0 | HTTPSConnectionPool(host='www.reddit.com', port=443): Max retries exceeded with url: /r/MachineLearning/hot.json?limit=2 |
| arXiv q-fin | arxiv | quant | ✅ 成功 | 12 | — |
| arXiv AI+Finance 搜索 | arxiv | both | ✅ 成功 | 10 | — |
| Alpha Architect | rss | quant | ✅ 成功 | 5 | — |
| Quantitativo | rss | quant | ✅ 成功 | 10 | — |
| Last Week in AI (替代 The Batch) | rss | ai | ✅ 成功 | 10 | — |
| Import AI | rss | ai | ✅ 成功 | 10 | — |
| GitHub 项目动态 | github | both | ✅ 成功 | 3 | — |

*由 ai-quant-daily 自动生成。*