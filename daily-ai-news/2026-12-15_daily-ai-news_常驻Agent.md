# 🔥 每日AI速递-20261215-常驻Agent

本期从采集 188 条（51/51 源成功）与 10 个 webcheck 源补充核查中精选 18 条，其中 Agentic AI 应用层 5 条、基础设施层 3 条，合计 8 条。

## 一、🔥 AI热点聚焦

① **Google 推出 Gemini agent：单一连续对话的个人常驻助手**
链接🔗 https://gemini.google/overview/agent/
🎯 概要：12 月 14 日 Google 在 Gemini 应用新增「Agent」页签，以一条连续、主动的对话承接提问、后台任务与晨间简报，连接 Gmail、Calendar、Drive、Photos 等第一方应用；后台网页工作据报道运行在 Google Cloud Agent Compute Engine 的硬件隔离虚拟机中，发送消息、完成购买等重要动作需一键或语音批准。先在美国、加拿大、澳大利亚、韩国免费推出。
💡 点评：personal agent 的竞争点从「能聊」转向常驻上下文+后台执行+审批边界；硬件隔离 VM 成为消费级 Agent 的默认叙事，意味着每用户一份隔离计算的成本与调度问题被推到台前（推断）。

② **OpenAI Skydive：实时音视频流驱动的计算机使用界面**
链接🔗 https://openai.com/index/meet-skydive
🎯 概要：OpenAI 12 月 14 日在 macOS 版 ChatGPT 桌面应用推出 Skydive，以连续桌面视频流+音频 token 流替代截图循环，由 GPT-6.1 Terra 驱动点击、输入与跨应用操作。OpenAI 宣称默认档反应速度为既有 computer use 的 17 倍、最快档 26 倍，OSWorld 2.1 单任务约 2 分钟（此前约 11 分钟）；先向 EEA/英国/瑞士以外的 Pro 与全球 Business Premium 用户推出，用量与 ChatGPT/Codex 共享额度。
💡 点评：computer use 的瓶颈被明确指向感知-行动回路延迟而非单步推理；但共享额度下 Pro 100 档全额投入也仅约 5 小时/周（OpenAI 估算），常驻监听的计费方式决定它更像「按分钟租用的操作员」而非免费后台进程。

③ **DeepSeek 发布 V4.1-Flash-1214，开放权重再更新**
链接🔗 https://api-docs.deepseek.com/zh-cn/updates/
🎯 概要：DeepSeek 12 月 14 日更新 V4.1-Flash-1214。据 Interconnects 同日综述，该模型为 MIT 许可、550B 参数 MoE，关键基准全面小幅提升，编码类基准与闭源前沿的差距收窄快于科学类任务，内部 RSI 任务亦有稳步改进；预计位列开放模型第二、三名且体积明显更小（综述判断，非官方排名）。
💡 点评：开放权重迭代节奏已进入「周更小步快跑」，对 Agent 场景的意义在于可自托管的 coding 底座成本持续下探；但科学/长程任务仍是与闭源前沿的真实差距所在。

④ **Kling 4.5 Preview 上线：45 秒视频直出、新增样片模式**
链接🔗 https://36kr.com/newsflashes/4112197033756162
🎯 概要：36氪快讯称 Kling 4.5 Preview 正式上线，支持 45 秒视频直接生成，并新增样片模式。快讯未披露分辨率、价格与可用范围，细节待官方文档确认。
💡 点评：视频生成竞争从单段时长转向「先样片、后成片」的工作流设计，本质是把昂贵的生成算力前置为廉价预览——与 Agent 领域的草稿/审批模式同构。

⑤ **TRACE Act 拟对开放权重模型下载实行 KYC，社区发起反对**
链接🔗 https://osaidefense.org/campaigns/stop-the-trace-act/
🎯 概要：Hacker News 热议的倡议页面呼吁反对 TRACE Act。据 Interconnects 综述，该已正式提交众议院的法案拟要求从 Hugging Face、GitHub 下载开放权重模型时做身份核验（KYC），并将中国等「受关注国家」模型自动纳入该 regime；另有讨论中的 SAFE AI Act 拟把微调责任回溯至原开发者。综述判断两案通过概率不高，但州级跟进风险上升。
💡 点评：开放模型监管从「能力阈值」转向「分发渠道身份核验」，若落地将直接改变开源权重在企业与沙箱平台中的获取方式，是 Agent 基础设施需预留合规接口的变量。

## 二、🤖 Agentic AI专题

### SaaS 应用层

⑥ **字节 TRAE 上线 Agent Team：Super Agent 统筹多角色子 Agent**
链接🔗 https://www.qbitai.com/2026/12/517110.html
🎯 概要：量子位 12 月 14 日实测报道，TRAE 上线「Agent Team」：团队助理（Super Agent）为唯一交互入口，按项目组建产品、研发、测试等职能 Agent，支持按岗位分发 Skill 做上下文硬隔离、可视化 Agent Flow 编排 SOP、飞书连接器入群协作与真人 Mentor 带教；会员限免一周。报道为媒体实测体验，非独立基准。
💡 点评：国内 coding agent 的差异化已从单 Agent 能力转向「组织形态」——单一入口+角色隔离+流程编排，直指用户注意力而非模型智力成为瓶颈这一判断。

⑦ **LangChain 把 LangSmith Chat 重构为常驻 Agent，与 Engine 合一**
链接🔗 https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent
🎯 概要：LangChain 12 月 14 日发文，将 LangSmith Chat 与 Engine 统一为常驻 Agent：可设定目标并持续扫描生产 trace 推荐改进、主动做定期分析与告警、在 Slack 中多人协作。工程细节包括用 61 个真实使用任务做 eval、每次尝试在独立 Harbor sandbox 中恢复完整后端、每会话独立 sandbox 且无凭证、经 LangSmith MCP Server 暴露工具（减少约 2.47 万行手写工具代码，厂商自述）。
💡 点评：这是 harness-in-compute 的完整样本：eval、sandbox、MCP 工具层、权限模型缺一不可；「Agent 改进 Agent」成为可售卖的产品形态，而非内部技巧。

⑧ **Sierra Unity：harness-first 架构对抗 Copilot 碎片化**
链接🔗 https://futurumgroup.com/insights/sierra-unity-the-harness-first-bet-that-could-end-copilot-sprawl/?utm_source=rss&utm_medium=rss&utm_campaign=sierra-unity-the-harness-first-bet-that-could-end-copilot-sprawl
🎯 概要：Futurum 12 月 14 日分析 Sierra 12 月 11 日发布的 Unity：每个 Agent 定义为一个文件目录（AGENTS.md、Journeys、Tools、Knowledge Bases、Simulations），Codex、Claude Code 或自研 harness 均可挂载；Agent Studio 与 Git 仓库双向同步，Simulations 在 CI 中运行、行为回归即构建失败。据报道已有 15+ 家银行、医疗、电信等企业早期接入。
💡 点评：把 Agent 配置当代码仓库管理（Git 原生审计、CI 行为测试）是企业级 harness 的收敛方向；bring-your-own-harness 直接挑战各 SaaS 封闭 Copilot 的锁定逻辑。

⑨ **context-mode：把工具输出挡在 coding agent 上下文之外**
链接🔗 https://github.com/mksglu/context-mode
🎯 概要：GitHub Trending 项目 context-mode 为免费本地插件，宣称用 sandbox 与 SQLite FTS5 检索处理工具输出，使进入上下文的字节减少 99%（项目自述），兼容 Claude Code、Codex、Gemini CLI、Copilot CLI 等 10 种 Agent，零遥测。
💡 点评：上下文工程正在从 prompt 技巧变成独立组件层；工具输出治理的价值随 Agent 长程运行放大，也提示 host 侧本地检索/过滤是 CPU 侧可承接的真实负载（推断）。

⑩ **Bloom 调查：企业终端上过半 shell 命令已由 AI Agent 执行**
链接🔗 https://siliconangle.com/2026/12/14/ai-agents-now-run-more-than-half-of-shell-commands-on-enterprise-endpoints-bloom-finds/
🎯 概要：SiliconANGLE 12 月 14 日报道 Bloom 的发现：企业终端上 AI Agent 运行的 shell 命令占比已超过一半。报道未在标题层披露样本规模与统计口径，数字应按厂商调查口径看待。
💡 点评：即便口径待核，方向与本期多条新闻一致——终端与沙箱中的命令执行量正从人转移到 Agent，审计、权限与隔离随之从附加功能变成主需求。

### PaaS 基础设施层

⑪ **LangChain 模型路由实测：只把开放式请求送强模型，单线程成本降 42%**
链接🔗 https://www.langchain.com/blog/second-frontier-of-intelligence
🎯 概要：LangChain 12 月 12 日披露内部 Slack Agent「Robin」的路由实验：按首条消息的开放程度分流，约 70% 线程走较便宜的 GPT-6.1 Sol、30% 走 Claude Opus 5.5，平均单线程成本从 1.94 美元降至 1.13 美元（-42%，含路由调用，厂商自测），完成率、摩擦与合并 PR 无显著下降；其 eval 尚不覆盖 PR 代码质量等维度。
💡 点评：这是「cost-to-outcome」而非 token 单价的实证样本：路由层本身成为 Agent 平台的核心组件，也说明多数任务并不需要前沿模型——对算力规划是结构性变量。

⑫ **Think Tasks, Not Tokens：AWS 重新思考 Agent 时代云计算**
链接🔗 https://www.infoq.cn/article/lfD7RfLSYeh12eFzVFb1?utm_source=rss&utm_medium=article
🎯 概要：InfoQ 12 月 14 日长文梳理 re:Invent 2026：NBER 工作论文显示自主编程 Agent 使代码提交活动累计增 240%、项目数增 80%，但软件发布仅增 30%；AWS 以「Think Tasks, Not Tokens」主张按任务完成质量/时间/成本评估 Agent，并推出共享记忆的 Shared Kiro Crew、形式化验证的 Project C2、Amazon Context 与 Greenlight 等。文中亦指出 Agent 任务中编译、测试、工具等待等 CPU 侧环节占比上升，推理加速受阿姆达尔定律约束。
💡 点评：本期最具 CPU 规划价值的一篇：Agent 负载把瓶颈从单次推理扩散到编译/测试/数据访问的通用计算与隔离，任务级计量（而非 token 计量）将重塑云与芯片的需求表达。

⑬ **Amazon Greenlight：为 Agent 生成策略并做形式化验证**
链接🔗 https://www.infoq.cn/article/CUUoEbxcVXDQERH7Sewp?utm_source=rss&utm_medium=article
🎯 概要：InfoQ 报道 AWS 推出 Greenlight：由模型参与起草企业策略，经自动化推理检查规则冲突、遗漏与越权风险，审核后部署到 Bedrock AgentCore Gateway 或 Strands Box，在 Agent 外部逐次检查工具调用，违规请求在执行前拦截，受控调用无法靠改 Prompt 绕过。
💡 点评：「规则制定与执行分离、执行不依赖模型自觉」是 Agent 治理的正确分层；策略检查点的位置（网关/沙箱侧）决定了它能否成为平台级能力而非应用自律。

## 三、🔬 科技动向

⑭ **字节发布 3D 生成大模型 Seed3D 3.0**
链接🔗 https://36kr.com/newsflashes/4112074762897157
🎯 概要：36氪快讯称字节跳动发布 3D 生成大模型 Seed3D 3.0。快讯未披露参数、输入模态与可用方式，细节待官方发布确认。
💡 点评：与 Kling 4.5 同日出现，显示国内大厂多模态生成在视频与 3D 两条线同步迭代；信息量有限，先记为方向信号而非能力结论。

⑮ **开放模型周报：Qwen4-35B-A3B、Inkling-2 与 Kimi K3.1 Pro 同场**
链接🔗 https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek
🎯 概要：Interconnects 12 月 14 日第 26 期开放模型综述：Qwen4-35B-A3B 采用 MoE+大 n-gram embedding 架构、GGUF 版增长迅速；Thinking Machines 发布多模态 Inkling-2-Small（594B-A17B，Apache 2.0）与设备端 Inkling-2-Mini（26.4B-A3.4B，looped transformer）；Kimi K3.1 Pro 仍为多数基准的开放权重榜首，且其开放版在两阶段训练中移除了 cyber 相关数据。
💡 点评：开放生态的竞争维度已包括许可、架构（looped transformer、n-gram embedding）与安全数据治理，而非单一榜单分数；小模型本地运行需求被 GGUF 热度再次验证。

⑯ **CNCF：六模型提示注入评测，「无数据离开公司」边界测试**
链接🔗 https://www.cncf.io/blog/2026/12/14/prompt-injection-evals-six-models-one-boundary-nothing-left-the-company/
🎯 概要：CNCF 12 月 14 日博客介绍一组提示注入评测：以六个模型、同一条数据边界为设定，检验注入攻击下是否有信息离开公司环境。具体模型名单与结果需见原文，标题层未披露通过率。
💡 点评：提示注入评测进入云原生社区的议程，说明 Agent 安全正从模型层话题转为平台层（边界、出口、审计）话题，与 Greenlight 的外部策略检查互为印证。

⑰ **METR：Agent 面对人类与 AI 对手时的行为研究**
链接🔗 https://metr.org/notes/2026-12-11-agents-vs-adversaries/
🎯 概要：METR 12 月 11 日研究笔记探讨 AI Agent 在面对人类与 AI 对抗者时的行为表现。属深度源（21 天窗）条目，具体实验设计与结论见原文。
💡 点评：当 Agent 之间开始互为攻防双方（如本期安全类条目所示），对抗环境下的行为评测将成为能力评测之外的必备维度。

⑱ **不抽帧、不上云：多模态大模型实时看懂视频的端侧方案**
链接🔗 https://www.infoq.cn/article/WSolFmmYpsRoNhxjjFqw?utm_source=rss&utm_medium=article
🎯 概要：InfoQ 12 月 14 日文章探讨在不抽帧、不上云的约束下，让多模态大模型实时理解视频流的工程方案。标题层未披露具体模型与延迟/精度数字。
💡 点评：与 Skydive 的云端实时视频流形成对照：实时视觉理解同时在云端（隔离 VM+流式推理）与端侧（本地实时）两条路线推进，隐私与延迟决定分工。

## 四、📊 趋势洞察

**一、常驻化成为 personal agent 的主战场，隔离计算随之产品化。** Gemini agent（①）与 Skydive（②）同日发布，一个主打连续对话+后台任务，一个主打实时音视频操控电脑；LangSmith Chat 重构为常驻 Agent（⑦）则把同一形态带进企业开发工具。三者的共同底座是隔离执行环境——硬件隔离 VM、每会话 sandbox、审批卡点——常驻不再是聊天界面特性，而是计算形态变更。

**二、harness 正在标准化：文件化、Git 化、CI 化。** Sierra Unity 把 Agent 定义为可被任意 harness 挂载的文件目录并让行为模拟进 CI（⑧），TRAE Agent Team 用 Super Agent+角色 Skill 隔离组织多 Agent（⑥），context-mode 把上下文治理做成跨 harness 插件（⑨）。竞争焦点从「谁的 Agent 更聪明」移向「谁的 harness 更可治理、可迁移、可回归测试」。

**三、计量单位从 token 转向任务，路由与 CPU 侧负载同步上升。** AWS 的 Think Tasks, Not Tokens（⑫）与 LangChain 路由降本 42% 的自测（⑪）指向同一结论：多数任务不需要前沿模型，价值应按任务结果计量；而任务内部编译、测试、工具等待等通用计算环节占比上升，使 host CPU、隔离与调度成为 Agent 规模化的真实约束（⑫原文机制，推断延伸）。

**四、治理从模型自觉转向外部强制，开放模型则面临分发层监管。** Greenlight 的外部策略检查（⑬）、CNCF 的提示注入边界评测（⑯）、Bloom 所示过半 shell 命令由 Agent 执行（⑩），共同把安全重心推向平台层；与此同时 TRACE Act 拟对开放权重下载实行 KYC（⑤），而 DeepSeek、Qwen、Kimi 等开放模型仍在加速迭代（③⑮）——开放生态的供给与监管在同一周内双双加码。

**五、多模态生成与实时理解双线推进，工作流设计成为差异化。** Kling 4.5 的样片模式（④）、Seed3D 3.0（⑭）与端侧实时视频理解（⑱）显示，生成侧在拼「预览-成片」工作流，理解侧在拼云端流式与端侧本地两条路线；算力消耗的组织方式，而非单次生成质量，正在成为产品胜负手。

## 📡 信源状态

采集器 51/51 源成功，共 188 条，无采集失败源。webcheck 源 10 个已逐一补充核查：LangChain 有时间窗内新文并入选 2 条（⑦⑪）；E2B（最新 12 月 7 日）、Modal（12 月 10 日）、Vercel（12 月 3 日）、Browserbase（12 月 11 日 Model Router）、Baseten（12 月 10 日）、Fireworks（12 月 10 日 Forge-cyber-1）、Prime Intellect（12 月 7 日）、DeepInfra（12 月 3 日）最新条目均在 3 天窗外，未收录；Anthropic 官网新闻页未确认到 12 月 12–14 日新条目，未收录。本期实际入选 18 条。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-ai-news/2026-12-15_daily-ai-news_常驻Agent.md（仓库归档由 08:15 归档任务统一上传）
