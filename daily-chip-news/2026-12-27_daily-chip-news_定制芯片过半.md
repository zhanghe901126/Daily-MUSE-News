# 🎯 每日芯片速递-20261227-定制芯片过半

圣诞假期源头明显变薄：采集 45 条、24/24 源正常，但多数为软件/嵌入式/消费促销，且 seen 去重仍有泄漏（TrendForce 东南亚新规、LLNL ATS-6、Venice 主板、M6 实测、西班牙光子、Together AI、出口法案、Cerebras 诉讼等均为 12 月 25–26 日已报条目回流，已人工剔除）。补充核查后本期精选 15 条（目标 15–20 条下限，不凑数）。主线有三条：前沿实验室已签算力协议里定制芯片份额过半、台积电先进产能满载并涨价、海光深算四号从发布进入送样；内存侧则出现 HBM 议价结构松动的早期信号与 DDR5 现货价回落并存。

## 一、🔥 芯片热点

① **JPMorgan AI Tracker：前沿实验室已宣布算力协议中，定制芯片占 52.4%、NVIDIA GPU 占 28%（机构估算二次整理，12 月 26 日，补充核查）**
链接🔗 https://www.vlsi.kr/en/nvidia-frontier-28-52-factcheck-en/
🎯 概要：J.P. Morgan Asset Management 2026 年 12 月 AI Tracker 统计 2026 年及以后部署的前沿实验室已宣布算力协议共 43.86GW：NVIDIA GPU 12.11GW（28%），Broadcom 定制芯片 10GW（23%）、Amazon Trainium 7GW（16%）、Google TPU 6GW（14%），三家定制合计 23GW、占 52.4%（VLSI Korea 依 tracker 数据计算）；AMD GPU 8GW（18%）、Cerebras 0.75GW（2%）。tracker 未公布逐份合同清单、签署日期与逐年交付表，属基于公开披露的估算，且不代表 JPMorgan Research 观点。
💡 点评：口径要看清——这是「已签协议的计划容量」不是已部署容量、更不是收入份额，GW 也不等同于有效算力（不同芯片的 perf/W 与利用率差异未计）。但方向性信号明确：前沿实验室的增量算力采购中，云厂商自研/定制 ASIC 已是多数派，NVIDIA 的护城河正从「唯一选择」变成「性能与交付确定性的溢价选择」。对 CPU 规划的含义是推断：定制加速器每多一颗，其 host CPU、内存与互联的配套需求就多一份，且 host 选型（x86/Arm/自研）随加速器阵营分化。

② **台积电先进制程稼动率约 97%、2027 年 1 月 1 日起晶圆价涨 5%–10%（媒体报道引行业估算，12 月 24 日，补充核查）**
链接🔗 https://eastasiabrief.com/semiconductors/tsmc-leading-edge-fab-utilization-hits-97-ai-chip-2624
🎯 概要：12 月 24 日行业估算称台积电 2nm/3nm/5nm 产线稼动率约 97%，高于台湾代工平均约 90%，先进产能至 2027 年基本订满，HPC 占其营收 68%；报道称 2027 年 1 月 1 日起合同晶圆价上调 5%–10%，加急订单另收附加费。台积电未公布官方价目表，具体涨幅为逐客户双边合同，属报道口径而非公司指引。
💡 点评：昨日已报 Counterpoint「台积电独揽 Q4 代工环比增量近 90%」，今日增量是价格落地的时间点与幅度。97% 稼动率意味着先进节点已无弹性产能，涨价本质是稀缺配给而非成本传导；对 AI 加速器与高端 CPU 而言，2027 年 BOM 里晶圆与 CoWoS 两项同时涨价，perf/$ 的竞争会更依赖架构效率与良率，而非单纯堆面积。1 月 14 日台积电 Q4 业绩会是验证点。

③ **海光确认深算四号（DCU-4G）已向客户送样，288GB 显存、厂商口径算力为 B300 的 42%–64%（厂商确认经媒体报道，12 月 24–25 日，补充核查）**
链接🔗 https://semimap.ai/en/site/semiconductor-news-db/2026-12-25-hygon-ai-2538/
🎯 概要：海光 12 月 24 日确认深算四号计算芯片已向客户送样并推进软硬件兼容适配，大规模商业化取决于客户验证结果；该芯片 12 月 15 日在光合组织 AI 创新大会正式发布（本报告 12 月 16 日已报发布本身），288GB 显存为上代两倍，厂商口径 AI 算力约为 NVIDIA B300 的 42%–64%、TDP 3000W（B300 上限 1400W），尚无独立 benchmark，十万亿参数模型支持为仿真口径而非完整训练实测。
💡 点评：今日增量是「送样」这一节点，而非规格本身。3000W 对 42%–64% 算力意味着 perf/W 明显落后，竞争力不在单卡效率而在可获得性、显存容量与 DTK 的 CUDA 兼容迁移成本；真正的分水岭是客户验证后能否拿到规模订单与超节点级互联的实测数据。在出口管制收紧背景下，国产加速器的评估标准正从「对标 B300」转向「能否交付万卡级可用集群」。

④ **SemiAnalysis InferenceX 圣诞更新：Rubin SM107 微基准——跨 die 延迟 400 周期、L2 与 SM 间延迟公开（机构实测数据，12 月 25 日，SemiAnalysis 官网补充核查）**
链接🔗 https://inferencex.semianalysis.com/news
🎯 概要：SemiAnalysis 的 InferenceX 于 12 月 25 日发布 Rubin 微架构微基准：SM107 各 MMA 形状下每 SM 每周期 FLOPs（何种 MNK 形状达峰、K 需多大）、UBenchX 跨 die 延迟 400 周期及 locality domain、L2 延迟与 SM-to-SM 延迟；同日 GLM-5.4 上线 AgentX。免费 feed 本期仍停更，此为官网 web-check 补入。
💡 点评：这类数据的价值不在峰值 FLOPs，而在延迟结构——跨 die 400 周期说明 Rubin 的双 die 封装在编程模型上仍需 locality 感知，kernel 的数据放置与通信重叠决定实际利用率。对竞品分析而言，微基准是少数不依赖厂商口径、可横向复现的证据；后续应看 InferenceX 是否补齐 Vera CPU 侧与 NVLink 域内的延迟数据，那才是 Agentic 负载的瓶颈所在。

⑤ **SemiAnalysis Weekly 年终特辑：2027 年展望——50GW 已成共识，下一步看什么（机构分析，12 月 24 日，SemiAnalysis 官网补充核查）**
链接🔗 https://semianalysis.com/weekly/latest/
🎯 概要：SemiAnalysis Weekly 12 月 24 日发布 27 分钟年终特辑「2027 Outlook - 50 Gigawatts Is Now Consensus. What Happens Next?」，主题为 AI 基建扩张的下一阶段。节目页仅公开标题与时长，具体论点需听正文，本条只作源头提示、不转述未核实内容。
💡 点评：50GW 从激进预测变成「共识」本身就是信号：讨论焦点正从「建不建」转向电力交付、芯片配给与利用率兑现。结合①的协议容量结构，GW 口径的竞赛会掩盖有效算力差异，2027 年更值得跟踪的是 tokens/$ 与 perf/W 的实测曲线，而非签约 GW 数。

⑥ **Broadcom AI 半导体收入单季 223 亿美元、同比 +245%，XPU 量产客户从 1 家扩至 3 家、2027 财年拟达 4 家（财报数据经媒体整理，12 月 24 日，补充核查）**
链接🔗 https://www.zacks.com/stock/news/3050559/broadcoms-ai-growth-accelerates-can-nvda-and-mrvl-slow-it
🎯 概要：Broadcom 2026 财年 Q4 半导体解决方案收入 265.3 亿美元、同比 +140%，占总收入 75%；其中 AI 半导体收入 223 亿美元、同比 +245%，XPU 收入同比 +270%、约占 AI 半导体收入 75%。量产 XPU 客户从 2024 财年 1 家扩至 2026 财年 3 家，预计 2027 财年支持 4 家客户、4 款不同 XPU；Tomahawk 6（100T 以太网交换芯片）已量产出货，Tomahawk 7（200T）计划 2027 财年推出。公司指引 2027 财年 Q1 半导体收入约 301 亿美元、其中 AI 约 260 亿美元（厂商指引）。
💡 点评：与①互为印证：定制 ASIC 不是叙事而是已兑现的收入，且 Broadcom 同时吃 XPU 与 AI 网络两条线。XPU 客户数翻倍意味着设计服务模式可复制，但也意味着每个客户的 host CPU 与互联选型更分散——对通用 CPU 厂商，这是配套市场扩大与被自研 host 替代的双向风险。

## 二、🏗️ 架构与竞品分析

⑦ **AMD GFX13 / RDNA5 启用进入 Mesa ACO 着色器编译器（开源代码动态，12 月 26 日）**
链接🔗 https://www.phoronix.com/news/ACO-AMD-GFX13-Enablement
🎯 概要：ACO（Valve 主导、RADV 与 RadeonSI 默认使用的着色器编译器）开始合入 GFX13 启用代码，GFX13 对应下一代 RDNA5 图形处理器；此前其他组件已陆续出现 GFX13 支持。
💡 点评：开源驱动的启用节奏是未发布硬件的可靠先行指标：编译器后端先行通常意味着硅已回片、软件栈在为发布做准备。但 RDNA 是图形线，与 CDNA/Instinct 数据中心线分开评估；其信号价值主要在 AMD 图形 IP 的迭代未停滞，不宜外推为 AI 加速器路线图。

⑧ **Qualcomm Snapdragon X2 笔记本的 Linux 安装痛点：固件提取仍依赖保留 Windows 分区（第三方评测，12 月 26 日）**
链接🔗 https://www.phoronix.com/review/omarchy-snapdragon-x2
🎯 概要：Phoronix 实测 Omarchy Linux 在 Snapdragon X2 硬件上的安装流程：当前多数 Snapdragon X 笔记本装 Linux 需保留 Windows 11 ARM 分区，以便安装后运行 qcom-firmware-extract 提取 WiFi、图形、声卡等固件；少数厂商把机型固件上游合入 linux-firmware。Omarchy 提供了简化的 Snapdragon X 支持路径。
💡 点评：主角虽是安装流程，暴露的是 Arm PC 的结构性短板——固件与驱动上游化程度远逊 x86 的 ACPI/UEFI 生态，硬件规格再强也被部署摩擦抵消。这对服务器 Arm 是反面参照：Graviton/Cobalt/Axion 之所以成立，靠的是云厂商自控固件与镜像栈；Arm 向通用市场的扩张，瓶颈在生态工程而非核心 IP。

⑨ **国产 CIX P1（12 核 Armv9）LLM 推理优化：两个社区项目提升推理与硬件编解码性能（社区项目报道，12 月 24 日）**
链接🔗 https://www.cnx-software.com/2026/12/24/cix-p1-soc-gets-faster-llm-inference-improved-hardware-video-decoding-encoding-performance/
🎯 概要：CIX P1 为 12 核 Cortex-A720/A520 Armv9 SoC，用于 Orion O6/O6N、Orange Pi 6/6+、Minisforum MS-R1 等产品；两个独立项目优化了其 LLM 推理性能，其中一个同时改进 VPU 硬件视频编解码。报道指出该平台此前被认为软件支持夸大、待机功耗高，社区开发仍在持续。
💡 点评：边缘 Arm SoC 的 AI 卖点最终取决于软件栈成熟度而非 TOPS 标称；社区优化能补性能，但待机功耗与驱动维护的可持续性决定其能否进入长期部署。对国产 Arm CPU 的观察框架相同：看上游合入与功耗实测，不看发布会参数。

⑩ **Neutrino-2：26.4B 推理模型压缩至 4.8GB，M5 MacBook Air 上 102 tok/s、8GB 显存 NVIDIA 卡可跑（媒体报道，12 月 26 日）**
链接🔗 https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops
🎯 概要：Fermion Research 发布 Neutrino-2，将 26.4B 参数推理模型压缩至 4.8GB 文件，可在 16GB 内存的无风扇 MacBook Air 与 8GB 以上显存 NVIDIA 显卡运行；厂商口径 M5 MacBook Air 上最高 102 tok/s、保持原模型绝大部分 benchmark 精度，但早期测试者报告存在无限循环问题。模型本体为已有模型的压缩版而非新训练。
💡 点评：压缩比与速度是厂商口径、精度保持待独立复现，循环问题提示压缩对推理链稳定性的损伤未被 benchmark 充分捕获。硬件含义是推断：若极端压缩成立，边缘推理的瓶颈从显存容量转向内存带宽与 CPU/GPU 协同，统一内存架构的相对价值上升；但在复现之前，不宜据此调整硬件选型。

⑪ **NVIDIA 工程师拒绝免费 GeForce GPU 共享驱动 Open-IOV 进入 Linux 内核（媒体报道，12 月 26 日）**
链接🔗 https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-engineer-rejects-free-geforce-gpu-sharing-driver-for-the-linux-kernel-calls-its-developers-email-nonsensical-llm-word-salad-open-iov-dev-alleges-conflict-of-interest-is-told-to-stop-harassing-this-project
🎯 概要：社区驱动 Open-IOV 可让多个虚拟机共享一块 GeForce GPU——该功能（GPU 虚拟化/分区）通常是企业卡的付费授权特性。NVIDIA 工程师、Nova 开源驱动共同维护者 Alexandre Courbot 在邮件列表拒绝将其合入内核，开发者指控利益冲突，NVIDIA 另一位工程师要求其停止「骚扰」Nova 项目。
💡 点评：这是产品分段策略与开源治理的正面冲突：硬件能力存在、软件授权人为设限。Agent 沙箱与多租户推理的普及正在放大 GPU 分区共享的需求，若消费级/工作站卡持续锁死虚拟化，增量需求会被推向企业卡或竞品的开放分区方案——这是可观察的份额变量，而非单纯的社区口水战。

## 三、🖥️ 平台、存储与互联

⑫ **台媒称 NVIDIA 等大客户请台积电评估制造 3D DRAM，HBM 议价结构或松动（媒体报道、未经官方确认，12 月 26 日分析，补充核查）**
链接🔗 https://www.vlsi.kr/en/tsmc-3d-dram-memory-foundry-en/
🎯 概要：台湾媒体 12 月 21 日报道 NVIDIA 等主要客户请台积电评估制造 3D DRAM（内存层直接堆叠于逻辑芯片之上），由先进封装副总 K.C. Hsu 牵头，方向包括无电容单元与 gain-cell（定位 SRAM 与 HBM 之间），路线图目标指向 2029 年。截至 12 月 26 日仍属媒体报道阶段，台积电与 NVIDIA 均未官方确认，无产品、合同、投资额或量产时间表公开；背景是 HBM 供不应求、2027 年 HBM 均价预测大涨（机构预测口径）。
💡 点评：即便评估属实，也改变不了 2027 年 HBM 供给；其真实作用是给大客户一个议价筹码与封装设计控制权——逻辑代工厂若接管内存集成，封装定义权从内存厂商移向台积电与客户。三家内存厂商中 Samsung 的价格敞口最大、SK hynix 有长约垫底。证据等级为「报道」，与昨日三星 HBM 份额预测分开看，不合并为确定趋势。

⑬ **信号级动态：Broadcom 3nm/2nm HBM-PHY 与 Marvell cHBM 产品组织，定制 HBM 控制权或移向 ASIC 厂商（传闻级、零官方确认，12 月 26 日，补充核查）**
链接🔗 https://www.vlsi.kr/en/custom-hbm-2nm-phy-chbm-org-en/
🎯 概要：VLSI Korea 汇总两条公开信号：Broadcom 出现「关键 3nm 与 2nm HBM-PHY」组合信号；Marvell 存在 cHBM（定制 HBM，base die 与接口为客户芯片定制）产品管理总监的组织信号，其背景含 Samsung HBM 经历。无客户名、无 HBM 代际信息，官方确认数为零，来源自评传闻等级 2/5。
💡 点评：单信号只作线索不作结论，但方向与⑫一致：HBM 竞争正从堆叠本身移向接口与 base die——谁控制 PHY 与 base die，谁就控制定制加速器的内存子系统定义。对 ASIC 设计服务商，这是把 HBM 从采购件变成设计件的机会；验证点是 2027 年内 Broadcom/Marvell 是否有官方 cHBM 产品或客户项目披露。

⑭ **TrendForce：DDR5 2Gx8 现货价 12 月初至 22 日跌 16%，年末清仓与买家观望压价（机构数据，12 月 23 日）**
链接🔗 https://www.trendforce.com/news/2026/12/23/insights-memory-spot-price-update-dram-selling-pressure-mounts-as-ddr5-2gx8-prices-slide-16-since-early-december
🎯 概要：TrendForce 内存现货周报称，年末财务结算与库存清理使部分卖家降价、买家预期进一步下跌而观望，DDR4/DDR5 现货普遍下行：DDR5 2Gx8 价格 12 月初至 12 月 22 日跌 16%；DDR4 1Gx8 3200MT/s 均价从 12 月 16 日的 39.80 美元降至 22 日的 38.56 美元（-3.12%）；512Gb TLC wafer 报价约 9.236 美元、周跌 1.48%。
💡 点评：现货跌与合同价、HBM 长约的坚挺并不矛盾——现货是边际库存的出清价，HBM 与服务器 DRAM 的主体量在长约里。信号在于 PC/消费侧需求疲软已传导到现货，而 AI 侧仍锁量锁价，内存市场继续双轨运行；判断拐点要看 2027 年初合同谈判是否引用现货低价，而非现货单周波动。

⑮ **KDDI 与古河电工路由器设备功耗降 87%、机架空间省 89%（厂商口径经 Futurum 报道，12 月 24 日）**
链接🔗 https://futurumgroup.com/insights/kddis-router-swap-cuts-power-87-signals-carrier-infrastructure-shift/
🎯 概要：KDDI 与 Furukawa Electric 联合开发的路由器型设备宣称功耗降低 87%、机架空间节省 89%，面向 AI 与 5G 流量激增及碳中和目标。报道未给出对比基线机型与测试条件，数字为厂商口径。
💡 点评：87% 这类数字在缺基线时只能作方向参考——大概率包含新旧代际与架构整合的叠加效应。值得看的是运营商基础设施的更新逻辑：AI 流量使骨干与边缘网络的 perf/W 成为采购变量，光电集成与专用转发芯片的份额会随之上升，与数据中心内的互联升级是同一条曲线。

## 四、📊 趋势洞察

**一、算力采购的多数派已经换边，评估框架要跟着换。** ①的 43.86GW 协议盘子里定制芯片占 52.4%、⑥的 Broadcom 收入兑现，共同说明前沿实验室与云厂商的增量算力不再默认等于 NVIDIA GPU。但 GW 是计划容量而非有效算力，定制阵营内部（Trainium/TPU/XPU）的利用率与软件成熟度差异巨大。2027 年的正确比较单位是实测 tokens/$ 与 perf/W——④这类微基准与 InferenceX 数据比签约新闻更接近真相。

**二、供给侧的定价权在产能与封装，不在芯片设计。** ②的 97% 稼动率与 1 月涨价、⑫⑬围绕 HBM 接口与 3D DRAM 的控制权争夺，指向同一事实：先进晶圆、CoWoS、HBM 三个瓶颈的持有者拿走产业链的定价权，芯片设计商在 perf/$ 上竞争、在配给上排队。对 CPU 规划的直接含义是：面积效率、chiplet 复用与先进封装兼容性，从工程优化项变成了供应链生存项。

**三、内存双轨运行，现货松动不等于 AI 内存松动。** ⑭的 DDR5 现货 -16% 与 HBM 长约锁量、2027 年均价预测大涨并存，反映消费侧出清与 AI 侧锁定的分化。把现货价当作 AI 基础设施成本的领先指标会误判；真正的变量是长约续签价格与 cHBM/3D DRAM 这类结构性替代能否在 2028–2029 年形成可量产的第二来源。

**四、国产加速器进入「交付验证」阶段，单卡参数退居其次。** ③海光深算四号送样、昨日昇腾发货破百万，说明国产阵营的竞争点正从发布规格转向客户验证、集群交付与软件迁移成本。perf/W 落后是已知项，未知项是万卡级集群的可用性与生态兼容深度——后续跟踪应盯订单与实测，而非下一场发布会的参数表。

📡 信源状态：采集器 24/24 源正常、共 45 条；SemiAnalysis 免费 feed 本期 0 条，已按要求 web-check 其官网，补入 InferenceX 12 月 25 日 Rubin 微基准（④）与 Weekly 12 月 24 日年终特辑（⑤），其 12 月 23 日出口管制长文昨日已报、不重复。webcheck 源补充核查：Intel Newsroom 命中 D270 与 OpenAnolis Agent 访谈（均为 12 月 25–26 日已报，不重复）；AMD/ROCm、Google Cloud、HPCwire、MLCommons、Hot Chips 本期无时间窗内可确认的新条目（MLPerf v6.1 结果 12 月 25 日已报），未纳入。AI/芯片 seen 去重仍有泄漏，本期已人工剔除与 12 月 25–26 日报告重复的 8 条回流条目。⑫⑬为媒体报道/传闻级信号，已标注证据等级。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-chip-news/2026-12-27_daily-chip-news_定制芯片过半.md（仓库归档由 08:15 归档任务统一上传）
