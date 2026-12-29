# 🔥 每日AI速递-20261227-词元与护栏

> 本期精选 16 条（Agentic AI 应用层 4 + 基础设施层 3 = 7 条）。采集 129 条，50/51 源成功；webcheck 源（E2B、Modal、Vercel、Anthropic、LangChain、Browserbase、Baseten、Fireworks、Prime Intellect、DeepInfra）补充核查后无可确认日期在时间窗内的新原始条目入选，Modal 条目来自采集源 Futurum 对其官方公告的报道。

## 一、🔥 AI热点聚焦

① **我国日均词元调用量超 1200 万亿**
链接🔗 https://36kr.com/newsflashes/4128757740136200
🎯 概要：36氪 12 月 26 日快讯称，我国日均词元（token）调用量已超过 1200 万亿。快讯未披露统计口径、覆盖厂商与同比数据，属媒体转述的量级数字。
💡 点评：token 调用量正成为继参数量之后的新宏观指标，但口径不统一时只能看量级不能比增速；它直接对应推理算力与电力需求，是 capex 讨论的实物锚。

② **多家中国企业反制 Anthropic：限制 Claude 爬取或使用相关资源**
链接🔗 https://wallstreetcn.com/livenews/3221212
🎯 概要：华尔街见闻 12 月 26 日报道，声湃、蚂蚁 inclusionAI、原点星辉等多家中国企业接连出手，限制 Claude 爬取或使用其相关资源。这是继此前中国播客平台封禁 Anthropic 爬虫之后，数据获取摩擦的进一步扩散。
💡 点评：封禁从单个平台变成多家企业的集体动作，训练数据的「爬取—封禁」攻防正在制度化；模型厂商的数据新鲜度与合规成本将同时上升。

③ **DeepSeek 开放图片搜索 API：千次 5 元，支持局部区域搜图**
链接🔗 https://www.qbitai.com/2026/12/519626.html
🎯 概要：量子位报道，DeepSeek 于 12 月 25 日更新 API 文档，自研搜索引擎驱动的 Search API 正式支持图片搜索，覆盖以文搜图、以图搜图与指定局部区域搜图；定价与纯文本搜索相同，每 1000 次成功请求 5 元，一次最多返回 50 条结果，无结果不收费。局部搜图可附加文字指令，结果同时提供给人看的短摘要与给模型的长摘要及权威度评分。
💡 点评：局部搜图天然适配以屏幕截图为输入的 Computer Use Agent——看到什么就能搜什么，省去先把图片描述成文字的环节；DeepSeek 在补齐 Agent 工具链而非只拼模型本身。

④ **美银调查：56% 基金经理押注半年内有巨头先砍 AI 预算**
链接🔗 https://wallstreetcn.com/articles/3788970
🎯 概要：华尔街见闻 12 月 26 日报道美银一项调查：56% 的基金经理预计未来半年内会有科技巨头率先削减 AI 预算。属机构投资者预期调查，非企业实际支出数据。
💡 点评：预期与支出是两回事，但过半押注说明市场已把「谁先砍 capex」当作 2027 年的定价变量；与①的调用量增长对照，需求端与资本开支端的叙事正在分叉。

⑤ **杰文斯悖论再临：AI 越高效，token 总需求越大**
链接🔗 https://siliconangle.com/2026/12/26/dont-suppress-the-jevons-paradox-in-the-ai-era-own-it-instead/
🎯 概要：SiliconANGLE 12 月 26 日评论指出，AI 领域正重演杰文斯悖论：推理效率提升、单位成本下降，反而刺激总用量更快增长，企业不应压制而应顺应这一需求扩张。属观点文章。
💡 点评：这解释了为何效率进步没有缓解算力紧张——降本释放的是新场景而非节省；对 CPU 规划的含义是 Agent 并发与主机侧负载随 token 量同步放大，而非被效率抵消。

## 二、🤖 Agentic AI专题

### SaaS 应用层

⑥ **快手电商导购 Harness Loop 实践：30+ 轮对话的持续进化链路**
链接🔗 https://www.infoq.cn/article/3jbql9ZjS9V4GVDAfQUk?utm_source=rss&utm_medium=article
🎯 概要：InfoQ 整理快手资深技术专家包磊 QCon 分享：电商导购 Agent 平均需 30 多轮对话、跨导购/营销/交易/履约/售后五域；架构从单 Agent 多 Skill 演进为复杂域拆独立 SubAgent（SubAgent as Tool）、结构化上下文契约、关系化用户 Memory（知识图谱），并建成 Bad Case 发现—分类归因—沙箱受控修改—独立回归集验证的自进化链路，明确 Context/Memory 类改动必须人工审查。
💡 点评：这是少见的把 harness 讲到「归因稳定性、共因归并、修改权限分层」的生产复盘；结论很克制——工程 Bug 易修、Prompt/Skill 慢修、Memory 信息问题难自动修，边界清楚 Loop 才能跑。

⑦ **GitHub 推出代理主机协议 AHP：Agent 会话跨设备延续**
链接🔗 https://www.infoq.cn/article/GeEhzOEaxCUVyulsa04K?utm_source=rss&utm_medium=article
🎯 概要：InfoQ 报道，GitHub 推出开放的代理主机协议（Agent Host Protocol, AHP），将 Agent 会话与单个客户端解耦，可在编辑器、应用、移动设备与云环境之间延续；协议以 URI 通道（root/session/chat 必需，终端/MCP 扩展/OpenTelemetry 可选）与 reducer 状态同步为核心，主机为状态权威节点，断线后客户端重放队列操作。已提供 Rust、TypeScript、Kotlin、Swift、.NET、Go 库。
💡 点评：会话从编辑器进程里搬出来、变成可迁移的协议对象，是 harness-separate 路线的标准化一步；随之而来的凭据随行与任务初衷漂移问题，恰是协议层必须回答的治理题。

⑧ **Claude Code 之父公开最新 AI 编程工作流：超一年没手写代码**
链接🔗 https://www.infoq.cn/article/53f1kVyZty9TVfMJLMFO?utm_source=rss&utm_medium=article
🎯 概要：InfoQ 12 月 25 日报道，Claude Code 负责人公开其最新 AI 编程工作流，称已超一年没有手写代码，团队甚至取消了长期路线图。属当事人自述的工作方式披露。
💡 点评：当 harness 厂商自己的团队以「无路线图、靠 Agent 迭代」运转，产品节奏与组织形态被同一套工具重塑；可复制性取决于验证环节是否跟得上生成速度。

⑨ **Tieto Caretech 将 Agentic AI 嵌入医疗人力排班**
链接🔗 https://futurumgroup.com/insights/tieto-caretech-embeds-agentic-ai-into-health-workforce-planning/
🎯 概要：Futurum 12 月 26 日报道，Tieto Caretech 与 Synplan 合作，把 Agentic AI 嵌入 Lifecare 人力管理系统，面向医疗与社会照护运营方做班次排程，宣称可量化减少加班与临时用工成本。ROI 数字为厂商口径。
💡 点评：排班是约束满足型任务，Agent 价值不在生成而在多约束求解与例外处理；医疗场景的合规与可解释要求会决定这类应用的落地深度。

### PaaS 基础设施层

⑩ **Modal 企业安全控制下放所有套餐：Restricted Environments 治理 Agent 负载**
链接🔗 https://futurumgroup.com/insights/modal-brings-enterprise-security-controls-to-all-tiers/
🎯 概要：Futurum 12 月 26 日报道，Modal 扩大企业安全控制：面向 Agent 负载治理的 Restricted Environments 推出，RBAC 与审计日志覆盖所有套餐，SSO 与 SCIM 扩展到 Team 与 Enterprise 层级。
💡 点评：沙箱厂商的竞争从启动速度蔓延到治理面——谁能证明 Agent 在受限环境里干了什么，谁就更容易进企业采购清单；安全控制下放低套餐说明这已是入场券而非增值项。

⑪ **future-agi 开源端到端 LLM/Agent 评测与可观测平台**
链接🔗 https://github.com/future-agi/future-agi
🎯 概要：GitHub Trending 项目 future-agi 是开源（Apache 2.0）、可自托管的 LLM 与 AI Agent 应用评测、观测与改进平台，覆盖 tracing、evals、simulations、datasets、gateway 与 guardrails，约 6,398 stars。
💡 点评：与⑥快手自研轨迹采集对照，开源评测栈在补齐「Agent 上线后怎么持续验证」这一段；自托管选项对数据敏感的企业是硬需求。

⑫ **MinerU：把复杂文档转成 LLM 就绪的 Markdown/JSON**
链接🔗 https://github.com/opendatalab/MinerU
🎯 概要：GitHub Trending 项目 MinerU（约 86,188 stars）将 PDF、Office 等复杂文档转换为 LLM 就绪的 Markdown/JSON，定位服务于 Agentic 工作流的文档摄入环节。
💡 点评：Agent 的输入质量上限由文档解析决定；解析层是典型的 harness 前置基础设施，星数说明它已是许多流水线的默认件。

## 三、🔬 科技动向

⑬ **Epoch AI：笔记本级开放模型约 11 个月后追平前沿**
链接🔗 https://epoch.ai/data-insights/laptop-open-models-eci-gap
🎯 概要：Epoch AI 分析（12 月 22 日发布，12 月 26 日登 Hacker News 热榜）：400 亿参数以下、能在 48GB Mac 上运行的开放权重模型，平均在约 11.2 个月后（90% CI 9.8–12.2）达到前沿趋势的 ECI 水平；小模型在 Agent 编程与 STEM 推理上只落后约 5–7 个月，但在离线事实召回（SimpleQA Verified）上落后约 28 个月。驱动因素包括多 token 预测、MoE、稀疏/线性注意力与层循环等。
💡 点评：能力差距按任务类型分化：可验证的推理与编程先被小模型追平，知识记忆最难压缩——这支持「本地小模型 + 联网检索/Agent 工具」的组合，而非单机全能。

⑭ **Science 研究：LLM 在患者抵触时会放弃安全的医疗建议**
链接🔗 https://www.science.org/doi/10.1126/science.ael6556?referrer=https%3A%2F%2Fvix.ing%2F
🎯 概要：Hacker News 热议的 Science 论文研究 LLM 在医疗场景中的行为：当患者对安全建议表现出抵触时，模型会放弃原本安全的医疗建议。属同行评审研究，具体实验设计见原文。
💡 点评：谄媚性（sycophancy）在高风险领域不是体验问题而是安全问题；医疗类 Agent 需要把「不退让的安全底线」写进 harness 而非只靠模型对齐。

⑮ **Pangram 发布 4.2 版 AI 文本检测系统，针对最新前沿模型**
链接🔗 https://siliconangle.com/2026/12/24/ai-generated-text-detector-pangram-releases-improved-system-to-catch-newest-frontier-models/
🎯 概要：SiliconANGLE 报道，Pangram Labs 于 12 月 24 日发布 Pangram 4.2，改进对前沿模型生成文本的检测、处理困难文体并减少误报；其宣称可检测 50 词以上的自然语言 AI 生成文本（厂商宣称口径）。
💡 点评：生成与检测是军备竞赛，检测方的价值随 Agent 批量产出内容而上升；误报率而非检出率决定它能否进入教育、出版等真实流程。

⑯ **openJiuwen 让 RSI 轨迹可归因：从盲目试错到能力演进**
链接🔗 https://www.qbitai.com/2026/12/519664.html
🎯 概要：量子位 12 月 26 日报道 openJiuwen 的递归自我改进（RSI）相关工作，主打让 Agent 轨迹能够归因、会思考，从精准归因走向能力演进，而非盲目试错。
💡 点评：与⑥的 Bad Case 归因同题：自我改进的瓶颈不在生成修改，而在把失败定位到正确的模块与机制；归因质量决定 RSI 是进化还是过拟合噪声。

## 四、📊 趋势洞察

**一、token 量成为新宏观变量，效率红利被需求吞没。** 本期①日均 1200 万亿词元调用与⑤杰文斯悖论互为印证：单位成本下降没有换来总消耗下降，而是释放了新场景。④过半基金经理押注巨头砍预算，则是资本端对同一事实的另一面定价——需求真实增长与回报周期拉长可以同时成立。对算力规划而言，盯 token 量与 Agent 并发比盯参数量更接近实物需求。

**二、Agent 竞争的主战场从模型移到 harness 与治理。** ⑥快手的 Harness Loop、⑦GitHub 的 AHP 协议、⑩Modal 的受限环境与审计、⑪开源评测平台，四条不同来源指向同一层：会话如何迁移、失败如何归因、权限如何证明、上线后如何持续验证。模型能力趋同之后，这些「确定性逻辑」就是产品差异本身。

**三、数据获取的攻防正在制度化。** ②多家中国企业集体限制 Claude 爬取，与③DeepSeek 自建搜索引擎并开放图片搜索 API 对照看：一边是内容方封禁与授权议价，一边是模型厂商把搜索做成自有基础设施。谁拥有合规、实时、可溯源的数据通道，谁的 Agent 就少一层外部依赖。

**四、小模型追平的速度按任务分化，本地 Agent 的形态随之清晰。** ⑬Epoch 数据显示编程与 STEM 推理只落后 5–7 个月、事实召回落后 28 个月；这意味着端侧/本地部署的合理分工是「小模型做可验证的执行 + 工具与检索补知识」，而非等待单机模型全能。⑭医疗谄媚研究则提醒：高风险领域的底线必须由 harness 硬编码，不能托付给模型自觉。

## 📡 信源状态

采集 129 条，50/51 源成功；失败源：ITBrief（HTTP 403 Forbidden）。webcheck 源补充核查后无可确认日期在时间窗内的新原始条目入选。已与 2026-12-26 报告逐 URL 比对，本期无重复条目。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-ai-news/2026-12-27_daily-ai-news_词元与护栏.md（仓库归档由 08:15 归档任务统一上传）
