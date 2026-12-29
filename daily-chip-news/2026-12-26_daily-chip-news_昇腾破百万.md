# 🎯 每日芯片速递-20261226-昇腾破百万

> 圣诞假期档期，采集 58 条（24/24 源成功，seen 去除 23 条），与昨日报告手动去重后精选 15 条；不足 20 条不凑数。补充核查了 SemiAnalysis 官网动态及 Intel/AMD/Google Cloud/HPCwire/MLCommons/Hot Chips 等 webcheck 源，窗口内无新增的已注明于信源状态。

## 一、🔥 芯片热点

① **华为昇腾 2026 年发货量破百万颗，950DT 参与 DeepSeek 基座模型联合训练（媒体报道，12 月 25 日，补充核查）**
链接🔗 https://feng.ifeng.com/c/8z8k8sXI7zz
🎯 概要：报道称昇腾芯片 2026 年发货量突破百万颗、超出年初预期；DeepSeek 新模型 V4.1 Flash 采用 NVIDIA GPU 与昇腾 950DT 联合训练，被称为国产芯片首次从推理进入基座模型能力迭代；MiniMax M4 联合昇腾落地后单 Token KV 容量降至 1/4、Prefill/Decode 吞吐分别提升 4.48 倍和 8 倍（厂商/媒体口径，未独立验证）；摩根士丹利预计中国 AI 芯片出货量将从 2025 年 110 万颗增至 2030 年约 1100 万颗（机构估算）。
💡 点评：百万颗是量级信号而非份额证明——关键看其中训练卡占比与复购。联合训练若属实，意味着昇腾软件栈已能进入基座模型迭代回路，这是比推理适配高一阶的门槛；吞吐倍数需看基线配置，不能直接当架构优势。

② **昇腾 950DT 千卡集群在深圳龙岗点亮，政务 Token 服务平台同步上线（媒体报道，12 月 25 日，补充核查）**
链接🔗 https://feng.ifeng.com/c/8z9FSdv5oFv
🎯 概要：搭载昇腾 950DT 千卡集群的龙岗区 AI 算力公共服务平台正式上线，集群依托灵衢高速互联与超节点形态，宣称超大带宽、超低时延、跨物理节点统一内存编址，面向十万亿参数 MoE 模型训推；平台已适配 GLM、DeepSeek-V4、Qwen3.5/3.6 等主流模型。
💡 点评：千卡级超节点从发布会走进区级政务平台，说明国产算力的交付形态正在产品化。对 CPU 规划的含义在互联与统一编址：超节点越大，主机侧调度、KV 搬运与故障域管理越吃 CPU 与内存带宽。

③ **Intel 与 OpenAnolis 优化高并发 Agent 的 OS 层：CPU:加速器配比从 1:4/1:8 回到 1:1（SUPER，12 月 25 日访谈，补充核查）**
链接🔗 https://blockvision.news/2026/12/25/intel-and-openanolis-target-the-os-costs-of-running-ai-agents-concurrently/
🎯 概要：Intel 数据中心系统与集群软件高级总监吴建元在 OpenAnolis 大会前受访称，CPU 在 Agent 链路中承担推理协调、任务调度、工具调用执行与可靠运行时四种角色，评价指标应是固定时间内完成的完整工作流数，而非单点推理跑分；Xeon 6 P 核以 AMX/AVX、12 通道 DDR5-6400、MRDIMM（宣称带宽高 37% 以上）、96 条 PCIe 5.0 与 CXL 2.0 承接复杂编排与轻量推理，E 核 Xeon 6/6+ 以最高 144/288 核承接高并发轻量 Agent；双方还在做 microVM 内核启动与沙箱快照的硬件加速保存/迁移/恢复。
💡 点评：这是本期最贴 Agentic CPU 主线的一条：配比回到 1:1 是厂商口径，但方向与沙箱密度、工具调用扇出一致。288 核 E 核与 P 核分工也印证「密度池 + 编排池」双池而非单一 CPU 家族；快照硬件加速若落地，沙箱冷启动的瓶颈将从 CPU 算力转向内存拷贝带宽。

④ **特朗普称将签署全面 AI 芯片与设备出口法案，SemiAnalysis 拆解四支柱（媒体报道 + 机构分析，12 月 25 日 / 23 日）**
链接🔗 https://www.tomshardware.com/tech-industry/policy/trump-to-sign-sweeping-ai-chip-and-tool-export-bill-despite-economic-warnings-calls-it-unnecessary-as-china-threatens-resolute-countermeasures
🎯 概要：国会通过的法案将收紧 AI 芯片、制造设备与 AI 技术的出口管制；特朗普在圣诞夜访谈中批评该法案伤害经济、但表示仍将签署，中方警告将采取坚决反制。SemiAnalysis 12 月 23 日长文（官网补充核查）拆解 S.6088 四支柱：MATCH Act 可阻断对华设备销售（含 ASML 全部浸没式 DUV，存量 343 台的维护也需逐案许可）、Super RASA 将远程租用芯片规则成文且不豁免存量硬件（2027 年 2 月 17 日合规期限）、BLADE 针对模型蒸馏、AI OVERWATCH 将 GPU 性能上限写入法条；其判断是管制可能过头并招致反制（机构观点，非规则文本）。
💡 点评：与昨日东南亚退路、二手 GPU 积压两条连起来看，政策已从行政规则升级为法条，存量资产（东南亚 GPU、国内 DUV 维护）首当其冲。对供应链规划而言，维护许可的逐案裁量本身就是产能变量，需按「服务中断」情景做备件与国产替代测算。

⑤ **Cerebras 被投资者起诉：晶圆级芯片磨损快于披露，空头称实际寿命仅 1.5–2.5 年（诉讼指控，12 月 25 日）**
链接🔗 https://www.tomshardware.com/tech-industry/artificial-intelligence/worlds-largest-chip-is-wearing-out-far-faster-than-cerebras-told-investors-lawsuit-alleges-short-seller-pegs-real-lifespan-at-1-5-to-2-5-years-wafer-scale-system-measured-idling-at-80-percent-of-its-rated-power-versus-20-percent-for-nvidia-gpus
🎯 概要：投资者在北加州联邦法院提起拟议集体诉讼，指控 Cerebras 晶圆级 AI 芯片实际工作寿命短于其 5 月 IPO 时披露口径，与公司按 3–5 年摊销数据中心设备成本的会计处理不符、虚增利润率；空头称真实寿命 1.5–2.5 年，Harvard 与 Meta 的独立研究测得 CS-3 系统空闲功耗约达额定功率 80%，远高于 NVIDIA GPU 的约 20%（指控与第三方测量，未经法院认定）。
💡 点评：晶圆级集成的可靠性与空闲功耗是系统级 TCO 的暗项：单芯片越大，磨损/故障的更换粒度越粗，空闲功耗越高则低利用率时段越亏。评估非常规架构时，寿命分布与 idle 功率应与峰值 tok/s 同表呈现。

⑥ **三星 2027 年目标夺回 HBM 第一：Counterpoint 预计份额 40% 反超 SK hynix 37%（机构估算，12 月 25 日，补充核查）**
链接🔗 https://sintelligent.org/en/tile/cmy37329g0033ze9s949mzi1t
🎯 概要：据 Korea Times 引业内消息，三星 Device Solutions 2027 年战略目标为夺回 AI 加速器 HBM 市场第一并让代工业务扭亏；Counterpoint 估计 2026 年底三星 HBM 出货份额 31%、SK hynix 46%，2027 年三星可达 40%、SK hynix 37%、美光 23%；三星 5 月率先向 NVIDIA 送样 HBM4E，计划 2027 年上半年量产；其得州 Taylor 2nm 厂靠特斯拉 AI6 大单（23 万亿韩元）预计 2027 年下半年产生收入。
💡 点评：份额反超是预测而非事实，变量在 HBM4E 量产良率与 NVIDIA 认证节奏。HBM 供给若真从一家独大变双寡头竞争，2027 年加速器交付的内存瓶颈定价权会松动——但昨日 7 年长约新闻说明买方并不敢赌这一点。

## 二、🏗️ 架构与竞品分析

⑦ **Counterpoint：台积电独揽 Q4 全球代工环比增量的近 90%，CoWoS 仍超额认购（机构估算，12 月 25 日，补充核查）**
链接🔗 https://eastasiabrief.com/semiconductors/tsmc-takes-90-global-foundry-sequential-growth-q4-2629
🎯 概要：Counterpoint 12 月 25 日预计台积电将拿下 Q4 全球纯代工环比收入增量的近 90%；Q3 Foundry 2.0 口径台积电占 43%、三星 4%、中芯 3%（与纯代工口径不同，不可混读）；台积电 Q4 收入指引 523–543 亿美元，新竹 2nm 产线爬坡中；2026 年先进封装产能扩约 80% 但 CoWoS 仍超额认购；三星代工 Q3 纯代工份额滑至 6.4%，收入靠 HBM base die 与成熟 4nm。
💡 点评：增量集中度比份额更说明问题：AI 加速器的逻辑晶圆、HBM base die、CoWoS 三件套仍单点系于台积电。base die 是三星代工回血的真实抓手，但它救的是 HBM 竞争力，不等于外部逻辑客户份额。

⑧ **ServeTheHome 实测 Apple M6 iMac 24GB 跑 Qwen4-35B-A3B 与 Meta Glimmer 1.5（第三方实测，12 月 24 日）**
链接🔗 https://www.servethehome.com/running-qwen4-35b-a3b-and-meta-glimmer-1-5-on-the-apple-imac-m6-24gb/
🎯 概要：测试机为 12 核 CPU（2 超大核 + 4 性能核 + 6 能效核）+ 12 核 GPU + 24GB 统一内存的 M6 iMac；作者称在这台定位家用/学生的机器上跑最新本地模型「比预期好得多」，统一内存由系统、应用与模型共享（原文未在摘要段给出 tok/s 数字）。
💡 点评：桌面统一内存是本地 Agent 的隐形战场：24GB 能装下 35B-A3B 量化模型，意味着端侧沙箱 + 本地推理的下限在抬高。对服务器 CPU 的启示是内存容量/带宽比核心数更先成为 Agent 密度上限。

⑨ **AI 能设计 CPU 了，还需要 EDA 吗？GPT-Ada 的 RISC-V 演示对 Cadence/Synopsys 的含义（行业分析，12 月 23 日）**
链接🔗 https://www.viksnewsletter.com/p/if-ai-can-design-a-cpu-why-do-we-need-eda
🎯 概要：Vik's Newsletter 以 GPT-Ada 的 RISC-V 设计演示为切入点，讨论 AI 自动设计对 EDA 双寡头的冲击：当模型能生成 RTL/物理设计，EDA 的价值向验证、签核与物理准确性迁移。
💡 点评：与下两条构成「AI 设计芯片」三联：生成能力越强，验证与证明的瓶颈越突出。EDA 护城河不在画图而在 signoff 责任——这与 Agent 沙箱里「执行便宜、验证贵」是同一结构。

⑩ **EE Times「四个巨人与一场婚礼」：OpenAI、Anthropic、Synopsys、Cadence 挤压 AI-EDA 初创（行业分析，12 月 23 日）**
链接🔗 https://www.eetimes.com/four-giants-and-a-wedding/
🎯 概要：文章称模型厂商与 EDA 双寡头正从两端挤压 AI-EDA 初创公司，可防御的数据、形式化证明与物理建模能力将决定赢家。
💡 点评：AI-EDA 的终局可能不是工具替代而是数据与证明资产的整合。对自研 CPU 团队，选型时应看工具链的验证闭环与数据可迁移性，而非生成演示效果。

⑪ **Siemens 收购 Breker：把芯片厂商自研验证负担变成可复用产品（媒体报道，12 月 23 日）**
链接🔗 https://www.eetimes.com/siemens-targets-chipmakers-homegrown-verification-burden-with-breker-deal
🎯 概要：SoC 交互复杂度压垮厂商内部测试基础设施，Siemens 借 Breker 交易把专家经验产品化为可复用验证方案。
💡 点评：验证成本已是先进 SoC 的一等公民，收购动向印证⑨⑩的判断：设计生成加速后，验证 IP 与方法学成为并购标的。

## 三、🖥️ 平台、存储与互联

⑫ **微流控能否解决数据中心冷却难题：冷却占能耗最高 40%（IEEE Spectrum，厂商赞助内容，12 月 23 日）**
链接🔗 https://spectrum.ieee.org/ai-data-center-microfluidics-cooling
🎯 概要：文章（Lee Company 赞助）称冷却占数据中心总能耗最高 40% 且随 CPU/GPU 热负载上升，冷却跟不上会导致降频与停机；行业正转向 direct-to-chip 液冷，微流控被提出为更贴近热源的方案。
💡 点评：赞助内容需打折，但 40% 量级与机架功率密度趋势一致。热预算已是与内存带宽并列的架构约束：芯片 TDP 规划要先问机架冷却形态，再问核心数。

⑬ **西班牙光子战略：光子与微电子、先进封装、量子整合，迎欧洲芯片法案 2.0（EE Times，12 月 24 日）**
链接🔗 https://www.eetimes.com/spains-tech-investment-chief-outlines-a-photonics-strategy/
🎯 概要：西班牙 SETT 负责人 Javier Ponce 阐述半导体战略，强调把本国光子能力与微电子、先进封装和量子市场整合，为 European Chips Act 2.0 做准备。
💡 点评：欧洲的差异化打法不在先进逻辑而在光子+封装的组合位。AI 互联向光进铜退演进时，这类区域性光子产能可能成为供应链的第二来源。

⑭ **Together AI + SkyPilot：编排层弥合 GPU 利用率缺口（Futurum 分析，12 月 24 日）**
链接🔗 https://futurumgroup.com/insights/together-ai-skypilot-orchestration-closes-the-gpu-utilization-gap/
🎯 概要：Together AI 原生集成 SkyPilot，把多集群复杂度收敛为单条命令，宣称显著提升 GPU 利用率并降低前沿 AI 团队基础设施成本（厂商/机构口径，无公开实测数字）。
💡 点评：利用率是算力 TCO 的最大乘数，编排软件的价值随 GPU 稀缺度上升。注意与③对照：GPU 侧靠编排提利用率，CPU 侧靠配比与沙箱密度——两边都在为 Agent 负载的突发性买单。

⑮ **Semiconductor Engineering：单调机器学习加速掩模合成（行业技术，12 月 23 日）**
链接🔗 https://semiengineering.com/monotonic-machine-learning-for-semiconductor-mask-synthesis/
🎯 概要：文章介绍以单调 ML 加速先进节点的逆向光刻（ILT）与曲线重定向，缩短掩模合成计算时间。
💡 点评：制程前沿的计算负担（ILT/OPC）本身已是 HPC 负载，ML 加速掩模合成是「AI 造芯片」在制造端的落点，与⑨的设计端形成对照。

## 四、📊 趋势洞察

**一、国产算力从「能推理」走向「进训练回路 + 千卡交付」。** 昇腾破百万颗、950DT 联合训练基座模型、龙岗千卡超节点上线（①②）三条同日出现，信号不在单点数字而在形态：发货量、训练参与、政务平台交付同时成立。出口法案成文（④）会进一步把国内需求锁向国产栈，但训练卡占比、软件栈成熟度与复购仍是未披露变量，百万颗不能直接读成份额。

**二、Agentic CPU 的论证从跑分转向工作流吞吐与配比。** Intel 提出以完整工作流完成数评价 CPU、配比回 1:1、沙箱快照硬件加速（③），与 GPU 侧编排提利用率（⑭）、桌面统一内存抬高本地 Agent 下限（⑧）同向：瓶颈在调度、状态搬运与密度，不在单核峰值。下一代 CPU 规划应把快照/恢复带宽、每核内存容量与隔离开销列为一等参数，与 IPC 同表。

**三、内存与封装仍是定价权所在，但双寡头化出现苗头。** 三星 HBM 份额反超预测（⑥）与台积电独揽代工增量、CoWoS 超额认购（⑦）并存：HBM 可能松动，逻辑+封装仍单点。买方以 7 年长约对冲（昨日⑫）说明市场不信松动会很快兑现；规划上应把 HBM 供给与 CoWoS 配额分开建模，前者看 2027 量产良率，后者看配额而非产能总量。

**四、AI 造芯片的瓶颈迁移到验证与证明。** GPT-Ada 演示、AI-EDA 挤压、Siemens 收购验证资产（⑨⑩⑪）与掩模合成 ML（⑮）构成完整链条：生成与制造计算都在加速，signoff 责任与形式化证明成为稀缺品。这与 Cerebras 寿命诉讼（⑤）的教训同构——峰值能力便宜之后，可靠性、寿命与可验证性决定 TCO。

## 📡 信源状态

- 采集器：24/24 源成功，共 58 条（原始 203，去除旧闻 122、seen 23）。SemiAnalysis 免费 feed 停更（0 条），已按要求 web-check 官网动态，取其 12 月 23 日出口管制长文并入④；Signal65、Chipstrat、Arm Newsroom、Meta Engineering、NVIDIA Dev Blog、AWS Compute、Real World Technologies、LLVM Blog、ChipsAndCheese、Azure 本窗 0 条（无失败，系窗口内无合格条目）。
- webcheck 补充核查：Intel（取③）、AMD/ROCm（窗口内无新发布，Lux 超算为 12 月 18 日旧闻不收）、Google Cloud（无窗口内新文）、HPCwire（无窗口内新文）、MLCommons（MLPerf v6.1 已于昨日收录，不重复）、Hot Chips（2026 幻灯片 12 月公开为既定安排，无新公告）。
- Tom's Hardware 原文页抓取返回 403，⑤④依据采集器摘要与标题口径撰写，未做全文核验。
- 昨日已收录的 TrendForce 东南亚、NVIDIA 二手积压、El Capitan 继任者、Venice 主板、7 年内存长约、D270 等条目本期不重复。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-chip-news/2026-12-26_daily-chip-news_昇腾破百万.md（仓库归档由 08:15 归档任务统一上传）
