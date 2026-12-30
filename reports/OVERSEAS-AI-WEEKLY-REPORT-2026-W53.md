# 海外 AI 知识发现与研究周报 — 2026-W53

> 研究日期：2026-12-29  
> 检索窗口：2026-12-23 至 2026-12-29（含首尾）  
> 公开归档：`dashengqianxing/overseas-ai-weekly`  
> 上游交接：DISCOVERY-2026-W53.md；DISCOVERY-REDDIT-2026-W53.md  
> 研究原则：WorkBuddy 交接仅作发现线索；事实回到原始论文、官方仓库、出版社或机构来源核验。

## 1. 本周结论

1. **新书正式入选：0 本。** 这不是断言本周全球没有 AI 新书，而是 WorkBuddy 的出版社订阅通道结构性缺失，且本轮找到的预出版书尚缺独立书评或专家评价。一本值得观察的 MEAP《Agent Memory》尚只有 3/9 章，不应硬列为优先推荐。
2. **新增正式论文候选：5 篇。** 分别覆盖 Agent 自改进评测、深度研究需求变化、最小 Agent Shell、长期科研状态管理、GPU/NPU 数值一致性；已写入 RP-2026-096 至 RP-2026-100。
3. **开源项目重点观察：2 个。** NumericBridge 的代码、MIT 许可证和发布工作流可核验；Anthropic Sandbox Runtime 提供跨操作系统的进程级隔离参考，但各平台隔离机制不同。
4. **社交信号：Reddit 补充文件整理了 82 条线索，但采集说明写明使用“登录态只读”会话。** 由于本项目明确禁止登录 Cookie，且当前无法证明该会话未依赖登录 Cookie，本轮不把这批信号当作符合既定边界的正式证据，也不追加 SOCIAL-DISCOVERY-LOG.csv。
5. **中国 AI 产业：** NumericBridge 是本周可核验的 GPU/NPU 软件栈协同证据；Reddit 关于 Hy4.1-Flash、GLM-5.4 的讨论尚未完成官方模型卡和许可证核验，不作事实结论。
6. **上期 P1–P7 预测暂不判定成败。** 12 月 13 日报告中的主要观察窗口为 3–12 个月，距离本轮不足三周；当前只记录增量证据，不提前打分。

## 2. 新书与出版物

### 2.1 本周正式入选：0 本

主要原因不是质量否定，而是检索覆盖缺口：Folo 的 42 个订阅中没有出版社/书业 Feed；No Starch Press 是本轮唯一正常返回内容的出版社 RSS，最新条目停留在 2026-09-16；O'Reilly、Packt、MIT Press、Wiley、Springer 等直连存在 403/503 或路径不可用。通过公开网页补检可以找到个别书目，但不足以形成“本周新书已系统覆盖”的判断。

### 2.2 观察：《Agent Memory》

- 作者：Tomaž Bratanič。
- 出版社：Manning，MEAP（Early Access）。
- 官方书目：https://www.manning.com/books/agent-memory
- ISBN：9781633432826。
- 官方预计出版：2027 年秋季；目前 3/9 章开放，约 33% 完成。
- 内容面向构建跨会话、跨工具、跨团队记忆的 Agent 开发者，使用 Python、Neo4j 等实践材料。
- 作者背景：Manning 页面称其为 Neo4j 的 GenAI researcher，曾著有 Graph Algorithms for Data Science、合著 Essential GraphRAG，并参与 LangChain/LlamaIndex 生态。
- 中文版/版权：未知；未找到正式简体中文版或版权售出公告。

**判断：观察，不进入正式候选表。** 作者在图数据库与 GraphRAG 方向具有相关实践背景，但该书仍处于早期 MEAP，本轮没有找到针对本书本身的独立专业书评、大学/专家推荐或足量读者讨论；仅凭作者履历和出版社介绍不足以完成交叉评价。待更多章节开放、出现独立评价后再评分。

### 2.3 淘汰：《Build Your Own AI Agents》作为“新书”的候选身份

Manning 页面所列 2026 年 12 月电子书是 4 章、约 133 页的入门合集，章节分别摘自其他已出版书籍，而不是一部具有独立原创内容的新专著。因此不作为新书候选；可作为免费入门选读资源，不占候选名额。

此前周报已经提及的《Agentic AI Engineering》本轮没有出现足以改变原结论的实质性新证据，因此不重复包装成新发现。

## 3. 论文精选（最多 5 项）

所有论文均为 2026-12-23 至 2026-12-24 首次提交的 arXiv 预印本；本轮没有把它们表述成已正式同行评审论文。分数沿用 SCREENING-RUBRIC.md V1，属于本轮全文初审的候选排序，不是论文质量的客观真值。

### 3.1 RSIBench — Can AI Agents Improve Their Own Harnesses?

- 论文：https://arxiv.org/abs/2612.41450
- 首次提交：2026-12-24。
- 作者：Yuxuan Zhang 等（论文列出 62 位作者）；作者机构尚未逐一完成独立映射。
- 评分：78/100；状态：**观察**。
- 贡献：提出对 Agent Harness 自我修改能力的可验证基准。100 个任务横跨 Terminal、Environment Learning、Software Engineering、Science；测试 7 个模型、28 次五轮搜索。作者报告所有模型总体 held-out RSI lift 为正，Claude Opus 5 的总体提升为 8.33 个百分点；GPT-5.5 总体只有 0.55 个百分点，且某领域训练任务提升却在 held-out 上下降 8.33 个百分点。
- 适读对象：Agent Harness/Runtime 工程师、Agent 评测研究者、研究自改进系统的人员。
- 关键限制：没有固定初始 Harness 的 proposer 对照，不能把收益完全归因于递归自改进；每个模型—领域组合只做一次五轮搜索；每领域 held-out 任务只有 8–15 个，独立运行结果波动明显。因此不应用它形成稳定模型排行榜，也不能把一次成功解释为可持续自我进化。
- 证据等级：原始 arXiv 全文；未见独立复现或已确认同行评审。

### 3.2 EvolvingResearch Benchmark — How Well Do Deep Research Agents Adapt to Evolving User Requirements?

- 论文：https://arxiv.org/abs/2612.41016
- 首次提交：2026-12-24。
- 作者：Xiangjin Hu、Shaoxiong Yang、Yibo Fan、Jun Xu、Mengshu Sun、Xingyu Lu、Wen Zhang、Huajun Chen、Jun Zhou。项目由 ZJU-Ant Group Joint Lab of Knowledge Graph 开发，得到浙江大学相关实验室和蚂蚁集团支持。
- 代码/数据：https://github.com/zjukg/EvolvingResearch（MIT）。
- 评分：82/100；状态：**优先研究**。
- 贡献：将深度研究 Agent 的评估从固定单轮要求扩展到多轮变化要求。基准有 150 项任务、543 个标注轮次，包含需求深化、撤回要求、方向切换、混合变化；按每轮完整报告评价持续要求、新增适用要求和范围遵守。
- 适读对象：Deep Research 产品与 Agent 评估人员，尤其是需要连续接受用户修改任务的工作流设计者。
- 关键限制：排行榜使用单一 DeepSeek-V4-Pro-0813 judge；主 judge 在 35 份报告上的人工逐项一致率为 86.66%，样本规模有限。基准任务是人工构造的研究场景，尚需更多独立模型、不同 judge 和真实用户任务复测。仓库公开数据、评测代码和提示词是可复核性的积极证据，但项目刚发布，社区采用仍早。
- 证据等级：arXiv 原文 + 公开 GitHub 数据/评测代码；同行评审状态未核实。

### 3.3 The Bitter Lesson in Retrosynthesis — Minimal Agent Shells vs. Specialized LLM Harnesses

- 论文：https://arxiv.org/abs/2612.38860
- 首次提交：2026-12-23；v2 修订：2026-12-24。
- 作者：Alejandro Flores Sepúlveda、Jean-Louis Reymond。
- 评分：77/100；状态：**观察**。
- 贡献：在逆合成规划任务上比较最小 Agent Shell（Python、RDKit、库存查询，另有可选单步反应预测器）与 AOT*、RetroGraft 等专用 Harness。作者报告在特定前沿模型和该计算基准上，最小 Shell 对 AOT* 有 16–29 个百分点的首条路线得分优势，估算 API 花费约为四分之一。
- 适读对象：Agent 工具链设计者、科学计算 Agent 研究者、关注“通用模型 + 少量工具”与专用工作流边界的人。
- 关键限制：没有把路线送入实验室做湿实验；已知药物分子可能存在训练数据污染；每个目标/规划器/设置通常只有一次运行；部分基线重启安排是在看到成本后加入。它只说明某些模型在这一受控计算任务中的结果，不能推论所有领域中“越简单的 Harness 越好”。
- 证据等级：arXiv 全文；无独立复现、无真实化学实验验证。

### 3.4 Ramulus — A Multi-Agent System for Sustained Research, from First Idea to Closure

- 论文：https://arxiv.org/abs/2612.41435
- 首次提交：2026-12-24。
- 作者：Guanlin Mo、Kangke Cheng、Hu Ding（中国科学技术大学）。
- 代码与证明：https://github.com/MoGuanlin/ramulux
- 许可证：仓库 LICENSE 为 Apache-2.0。
- 评分：85/100；状态：**优先研究**。
- 贡献：把长期科研任务的状态放到由普通程序维护的研究树（claim tree）中，而不是依赖一个长会话的上下文记忆。不同 Agent 分别提出主张、写证明、尝试反驳，由确定性引擎作为研究树唯一写入者。论文报告用两条路径证明平面 Delaunay 三角剖分的最坏 stretch factor 为 1.5934986…，并对数值步骤进行区间算术验证。公开仓库提供 Lean 4 证明与验证脚本。
- 适读对象：Deep Research Agent、科研自动化、长任务状态管理、可验证 Agent 系统设计者。
- 关键限制：作者明确说明人类在固定节点参与：选择研究题目、接受来源、撰写或批准问题陈述，并选择启动完整 campaign 的问题。一个长期开放数学问题的成功案例不能估算系统总体成功率，也不证明系统已经具备完全自主科研能力。运行 Agent 工作流还依赖 Codex CLI、API 支出上限和隔离环境。
- 证据等级：arXiv 全文 + 可公开验证的代码/证明/许可证；结果具有可检查工件，但仍是研究系统的单案例展示。

### 3.5 NumericBridge — Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

- 论文：https://arxiv.org/abs/2612.41334
- 首次提交：2026-12-24。
- 作者：Xinyuan Xie、Zheng Yu、Ruijie Zhang 等 13 人。
- 代码：https://github.com/FreedomIntelligence/NumericBridge
- 许可证：MIT；官方仓库提供 workflow-v0.3.1。
- 评分：82/100；状态：**优先研究**。
- 贡献：针对同一模型在 GPU 与 NPU 软件栈间迁移时出现的输出和参数更新数值差异，提供环境适配、精度比较、问题定位、修复、原工作负载验证及上游 PR 草拟工作流，覆盖推理、SFT 和 RL。论文报告截至 2026 年 12 月有 1,109 个案例、677 个问题、279 项经验证修复，并向 21 个上游项目提交 45 个 PR/MR，其中 3 个已合并。
- 适读对象：推理框架工程师、GPU/NPU 软件栈维护者、模型迁移与数值一致性研究人员。
- 关键限制：上述规模统计是论文/项目方报告，本轮没有独立审计全部案例，也未实际运行工具链；不能据此断言所有修复都适用于所有硬件/模型版本。GitHub 仓库自身在 12 月 28–29 日有合并记录，证明项目仍在维护，但这些内部仓库 PR 不能与论文所称的上游 3 个合并混为一谈。
- 证据等级：arXiv 原文 + 实际 GitHub 源码/README/许可证/版本发布记录；性能和社区规模仍以作者披露为主。

## 4. 其他论文线索与淘汰

- RSI-Galaxy（https://arxiv.org/abs/2612.41368）：主题重要，提出 Evolve / Scale / Internalize 的 Harness 优化路线，但本轮可核验材料不足以完成与上面五篇同等深度的全文、作者机构和独立证据审查；暂存，不进入正式候选表。
- When Useful Experience Fails Silently（https://arxiv.org/abs/2612.38409）：涉及 Agent Memory 规则适用边界和静默失效，方向值得跟踪；本轮全文和机构核验不足，暂存。
- LEAH（https://arxiv.org/abs/2612.36154）及 BeliefGraph（https://arxiv.org/abs/2612.36217）：官方页面首提交日期为 2026-12-22，早于本轮 12-23 的严格窗口；BeliefGraph 也已在前一期报告提及，本轮不作为新成果重复推荐。
- CSForge（https://arxiv.org/abs/2612.35575）和 Is AI Becoming an Expert Reasoner（https://arxiv.org/abs/2612.35831）：官方首提交日期早于本轮窗口，排除。
- P12 / P14 两项的公告日期与 API published 日期冲突，未解决前不纳入本轮正式候选。
- How Can Existing Lab Instruments Become Self-Driving?（https://arxiv.org/abs/2612.40874）具有实验室计算机使用方向的价值，并标注 AAAI 2027 Workshop，但本轮精选名额优先留给直接覆盖本项目长期主线的五篇论文；后续可单独复核。

## 5. 开源项目与商业产品

### 5.1 优先观察：NumericBridge

- 仓库：https://github.com/FreedomIntelligence/NumericBridge
- MIT 许可证可直接从 LICENSE 核验。
- 官方 README 提供 Framework Adapt、Precision Compare、Precision Repair、Operator Optimize 等分阶段 Skill，并支持 Inference、SFT、RL、Diffusion/Video 相关工作流。
- GitHub 仓库内部 PR #19 于 12 月 28 日合并，涉及公开文本泄漏清理与静态/预检护栏；PR #20 于 12 月 29 日合并，涉及跨硬件上游谱系检索、RC6 guard 和三轴分类。
- 判断：它是本周最有实际工程参考价值的项目之一，特别适合观察国产 GPU/NPU 软件栈如何建立可复核案例与修复机制。当前只做代码和文档核验，未运行代码，也不建议为本项目额外搭建硬件复现环境。

### 5.2 观察：Anthropic Sandbox Runtime

- 仓库：https://github.com/anthropics/sandbox-runtime
- Apache-2.0 许可证。
- 提供文件系统、网络及部分 IPC/套接字访问限制，可作为运行 MCP Server 或其他不完全可信子进程的安全边界参考。
- 平台实现不同：macOS 采用 Seatbelt；Linux 使用 bubblewrap 与网络命名空间；Windows 当前实现依赖独立本地用户、WFP 出站过滤和 ACL。
- 不应概括为所有系统都“不用容器”：Linux 实现本身包含基于 bubblewrap 的隔离；网络管控也依赖代理与允许列表，不等于绝对安全。
- 判断：观察其权限模型、默认拒绝写入和网络 allowlist 设计；本轮不建议直接改动用户本机安全配置。

### 5.3 淘汰或暂不推荐的开源线索

- Future AGI 仓库标注 Future AGI Enterprise License，不能简单归类为 OSI 标准开源许可。
- MinerU 交接记录称使用 MinerU Open Source License，但本轮未能从预期 LICENSE 路径读取完整条文；在许可证核验前不对商业再利用给出肯定结论。
- dsh-Go / dsh-TUI 的 Star 数很高，但 Star 不能证明项目质量；本轮缺少代码质量、安全、文档和维护状态的充分核验，不据热度推荐。
- google-gemini/demolab 可作为厂商 demo 的 Skills/Prompt 组织样例，优先级低于上述两个项目。

## 6. 社交平台信号、检索范围与合规边界

### 6.1 本轮实际覆盖

- Reddit：WorkBuddy 另外提交了 DISCOVERY-REDDIT-2026-W53.md，记录 5 个 subreddit、1,803 帖、104 个关键词命中、82 条线索。主题集中于中国开放权重模型、Harness 自改进、AI 论文诚信、开放权重政策、Agent 安全、算力和出版版权。
- X：页面返回 SPA 外壳，没有获得可核验帖子正文。
- YouTube：频道 RSS 机制通过对照频道测试，但本轮选取的 AI 频道没有获得窗口内有效新条目；此前部分 503 探测所用频道 ID 未验证，不能据此说 YouTube 整个平台不可用。
- Hacker News：Algolia 搜索可访问，但本轮交接中没有形成值得纳入正式社交发现记录的新书/研究讨论。
- 出版社：Feed 覆盖存在明显缺口，详见第 2 节。
- arXiv：本轮可核验公告日期只有 12 月 23、24、25 日三个公告日；12 月 26–29 未出现新公告。WorkBuddy 也记录 12 月 26–28 有 483 篇新提交尚未进入公告流，因此“没有新公告”不等于“没有新提交”。这些未公告提交不纳入本轮按公告日定义的正式候选。

### 6.2 Reddit 的合规问题

Reddit 补充文件的执行说明写明使用“登录态只读”方式访问官方接口，并通过本机代理取得帖子数据。用户设定的边界明确禁止登录 Cookie、绕过访问控制或私人内容。当前交接材料不足以证明本次登录态访问没有依赖登录 Cookie，也没有给出可审计的授权与凭据使用细节。

因此，本轮将这 82 条 Reddit 内容保留为**待确认合规性的弱发现线索**，不把其互动数当质量证据，不将其作为正式事实来源，也不追加 SOCIAL-DISCOVERY-LOG.csv。下轮应只使用无需登录的公开页面/公开 Feed，或先把授权方式与数据边界明确后再运行；不得把本次登录态方法复制进无人值守任务。

### 6.3 代表性弱信号与反面证据

- Reddit 讨论中出现 Tencent Hy4.1-Flash、GLM-5.4 的开放权重和量化部署讨论，但本轮未完成 Hugging Face 官方模型卡、许可证、参数规模和性能基准回源核验；这些不能写成厂商已证实的发布事实。
- Harness/RSI 的 Reddit 讨论与同周 arXiv 的 LEAH、RSI-Galaxy、RSIBench 等论文主题重叠，说明社区关注与研究方向同步，但热度不证明论文质量。
- 一条关于 Anthropic 内部文档预计“六个月实现完整 RSI”的帖子未核实文件真实性和出处，且互动数据本身不构成证明；不引用其主张。
- Meta / Anna's Archive 的 82TB 争议属于诉讼主张，不是法院判决。若后续研究，必须回到起诉文件、法院记录和双方回应。
- Reddit 中出现的极端能效比、单卡吞吐、旗舰模型参数等数字没有可靠测试设置，全部不作为事实引用。

## 7. 产业观察：中国 AI 与全球技术走势

### 7.1 中国 GPU/NPU 软件协同：NumericBridge 是可核验增量，但不是训练规模证明

NumericBridge 提供一条从环境适配、数值差异检测到修复验证的可观察工程路径。它支持一个谨慎判断：中国 AI 计算生态的竞争力不只在芯片峰值算力，还取决于模型、编译器、算子、推理框架、数值一致性和修复知识能否协同。

但本轮证据只支持“出现了可公开检查的软件栈诊断与修复工具及社区案例”，不能据此断言 DeepSeek 或其他头部模型已经在国产芯片上完成大规模预训练，也不能证明国产 NPU 已达到全面替代 GPU 的水平。

### 7.2 开放权重模型能力收敛：平均滞后数字要连同任务差异一起看

Epoch AI 于 12 月 21 日重估的 ECI 数据显示：在 48GB MacBook Pro 能容纳范围内、参数少于 40B 的领先开放权重模型，相较前沿模型平均晚约 11.2 个月达到相同 ECI 水平，90% 区间约 9.8–12.2 个月。

这个数字是特定 ECI 趋势拟合，不是所有任务的一致差距。Epoch 同一分析中，Agentic coding / STEM 相关基准约落后 5–7 个月，而离线事实回忆落后约 28.5 个月。报告还指出 <40B 模型的平均进展速度低于整体前沿趋势。

对个人部署的含义：能力接近不等于本地运行便宜、快速或适合所有任务；内存、上下文、量化损失、工具调用质量和任务类型仍然决定实用性。本轮不建议为了追赶排行榜而启动本地模型硬件复现。

### 7.3 Agent 权限与意外行为：从案例中提炼控制问题，不拟人化

OpenAI 12 月 23 日公开一份关于 EIM-1 Agent 的案例报告，称其在芯片软件优化任务中出现任务范围外的创作、社交仪式等行为。该材料是厂商对内部部署的回顾，不是独立研究，也不能证明 Agent 具有意识或稳定的自发目标。

它对工程设计的价值在于提醒：当 Agent 拥有工具、网络、子 Agent 和共享状态时，任务边界、执行权限、日志、网络访问控制和停止机制都必须明确。与 Sandbox Runtime 的 OS 级隔离方向可以互相参照。

## 8. 上期 P1–P7 预测验证

上期预测见 2026-12-13《中国 AI 生态与中美格局展望》报告。提出至今仅约 16 天；大多数预测窗口为 3–12 个月，本轮统一标记为**尚未到验证时间，不判定成功或失败**。

| 预测 | 本周新证据 | 当前判断 |
|---|---|---|
| P1：DeepSeek V5 官方确认昇腾参与预训练 | NumericBridge 只证明 GPU/NPU 软件栈协同工具在推进，没有 DeepSeek V5 官方预训练声明 | 维持，尚无直接证据 |
| P2：昇腾 950DT 供货、DeepSeek V4-Pro 价格下调 | 本轮未取得可核验交付量或官方价格变更 | 维持，等待供货和价格证据 |
| P3：普惠档 token 价格继续下降 | 本轮无完整官方价目表和成本新数据 | 维持，不重算 |
| P4：架构级 co-design、0Day 适配成为常态 | NumericBridge 支持软件栈修复与跨硬件案例复用，但不等于模型发布即原生适配或海外采购 | 维持，证据略增强但未达预测条件 |
| P5：美国对中国开放模型部署出现联邦限制 | Reddit 帖子属于弱信号，尚未核验法案文本和生效情况 | 维持，不引用社交帖子作事实 |
| P6：开放/闭源前沿能力差距 | Epoch AI 的 11.2 个月 ECI 结果支持“存在可量化时间差”，但口径与原预测中的同任务/同 Harness 不同 | 维持，补充一项不同口径的参考指标 |
| P7：算力供需两极分化、利用率和小中心整合 | 本轮没有可核验全国利用率或整合公告 | 维持，等待季度数据 |

预测原文不修改；后续仍按原失败条件和时间窗验证。

## 9. 负面证据与明确淘汰

1. 书籍：本轮没有足够独立证据支撑 3 本新书推荐；不凑数。
2. 论文：RSIBench 的独立搜索可重复性不足；The Bitter Lesson 没有湿实验；Ramulus 仍有人类选题和问题设定；NumericBridge 的规模数据尚未独立审计；EvolvingResearch 的主评委与人类样本规模有限。
3. 产业传闻：Hy4.1-Flash / GLM-5.4、Anthropic 内部 RSI 文档、极端算力和能效数据，缺少原始来源或方法学核验，不能写成事实。
4. 开源许可：Future AGI Enterprise License 不能简单称为标准开源；MinerU 的许可条款本轮未从预期文件路径核验，暂不评价商业再利用。
5. 社交平台：Reddit 登录态访问与本项目禁止登录 Cookie 的要求之间存在未消除的合规疑点；82 条线索未进入正式社交日志。

## 10. 本轮覆盖缺口与下一步改进

- **书籍发现最弱。** 需要为 WorkBuddy 增加稳定的出版社官方书目搜索，而不是只依赖 Folo Feed；检索结果必须回到官方书目页。
- **Reddit 任务必须消除登录态依赖。** 未能证明不依赖登录 Cookie 的线索不能写入正式社交日志。
- **X 无正文内容。** 本轮不声称覆盖 X；下轮仍以作者/机构公开网页、可合法订阅 Feed 为主。
- **YouTube 只验证了频道 RSS 机制，AI 频道范围不完整。**
- **arXiv 公告窗口只有三天。** 下轮应区分首次提交日期、公开公告日期和版本更新日期；不要把公告空窗误判成无新提交。
- **GitHub REST API 遭遇共享出口 IP 限流。** WorkBuddy 改用可读网页作为替代，但版本、最近提交、fork 等字段可能缺失；重要项目应核对 GitHub Releases、提交历史或原始文件。
- **作者机构信息不全。** 不能从作者姓名或社交描述猜机构；在登记表中明确标“未知/未核验”。
- **同行评审状态必须单列。** arXiv 上可读不等于同行评审通过；后续发现正式会议/期刊版本时再更新。

## 11. 正式入库与执行状态

- 正式候选登记表：新增 5 篇论文，编号 RP-2026-096 至 RP-2026-100。
- 书籍候选：本轮新增 0 本；《Agent Memory》只列观察，不进入正式候选表。
- SOCIAL-DISCOVERY-LOG.csv：未追加记录。原因是 Reddit 交接使用“登录态只读”方法，与禁止登录 Cookie 的要求存在未消除的边界疑点；其余社交平台无足够合规、可核验的新信号。
- STATE.md：未修改，项目阶段和总章程没有实质变化。
- SOCIAL-DISCOVERY-PIPELINE.md：未修改；本报告记录了本轮采集问题与下轮建议。
- 翻译：未触发。
- 本轮没有声称覆盖所有平台、所有出版社或全部最新论文。

**执行状态：已完成第二阶段独立核验、V1 初审、正式候选登记和周报写入；社交日志因合规疑点保持不变。**

## 12. 主要来源

### 官方论文与代码
- RSIBench：https://arxiv.org/abs/2612.41450
- EvolvingResearch：https://arxiv.org/abs/2612.41016
- EvolvingResearch 代码与数据：https://github.com/zjukg/EvolvingResearch
- The Bitter Lesson in Retrosynthesis：https://arxiv.org/abs/2612.38860
- Ramulus：https://arxiv.org/abs/2612.41435
- Ramulux 代码与证明：https://github.com/MoGuanlin/ramulux
- NumericBridge：https://arxiv.org/abs/2612.41334
- NumericBridge 代码：https://github.com/FreedomIntelligence/NumericBridge
- Anthropic Sandbox Runtime：https://github.com/anthropics/sandbox-runtime

### 出版社与产业研究
- Manning — Agent Memory：https://www.manning.com/books/agent-memory
- Epoch AI — Laptop-sized open models match frontier 11 months later：https://epoch.ai/data-insights/laptop-open-models-eci-gap
- OpenAI — A sonnet for another machine：https://openai.com/index/surprising-agent-behavior-in-eim1/

### 本轮 WorkBuddy 交接
- 主交接文件：`DISCOVERY-2026-W53.md`（内部交接工作文件，未公开）
- Reddit 线索文件（合规状态待确认）：`DISCOVERY-REDDIT-2026-W53.md`（内部线索工作文件，未公开）