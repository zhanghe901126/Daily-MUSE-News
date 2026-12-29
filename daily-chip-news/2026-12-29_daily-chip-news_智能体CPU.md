# 🎯 每日芯片速递-20261229-智能体CPU

> 本期 15 条。假期采集偏薄：采集器 45 条（24/24 源成功）中多为软件/嵌入式/促销，按硬排除规则剔除，并手动剔除昨日已报的 HBM4E 量产、Ling-3.3-flash、Fireworks、模拟存算等重复条目，与 webcheck/补充核查合并精选，不凑数。数字均标注口径（厂商宣称/媒体报道/机构估算/实测预告）。

## 一、🔥 芯片热点

① **SemiAnalysis 智能体 CPU 预告测试：同一批编码智能体会话，机器时间占比 EPYC 19% vs Xeon 30%（机构预告、未公布实例规格，12 月 27 日，补充核查）**
链接🔗 https://www.tikr.com/blog/ai-coding-agents-spend-very-different-machine-time-on-intel-and-amd-chips-per-semianalysis-thats-bad-news-for-intel
🎯 概要：SemiAnalysis 在 X 上预告新测试：在 AWS EC2 的 x86 与 Arm 实例上逐命令回放一大批录制的编码智能体会话，「同一智能体工作、机器时间很不同」——机器（CPU 执行命令/测试/构建）占单次 rollout 的比例从 AMD EPYC 的 19% 到 Intel Xeon 的 30%，即同一工作量下 Xeon 侧机器时间占比约为 EPYC 的 1.6 倍。未公布芯片代际、实例规格、核数与价格，Arm 落点也未公布。背景数字（媒体报道）：Intel 管理层称 AI 系统现约 1 CPU 配 1 GPU（训练时代为 1:8），Q3 数据中心与 AI 收入同比增 78% 至 73 亿美元。
💡 点评：这是本期唯一的 SUPER 级信号：Agentic CPU 的竞争指标第一次被写成「会话中机器时间占比」而非 SPEC 分数。但证据等级只是预告——无规格、无核数、无价格，19% vs 30% 不能直接换算成单核/IPC 差距，更不能外推到 Venice vs Diamond Rapids。真正要等的是完整报告的实例配置与 Arm 数据；在此之前，它证明的是「智能体负载可测、且差异可观」，不是「谁赢多少」。

② **深圳龙岗千卡昇腾 950DT 集群投运，称政务公共领域首次部署、已适配 GLM/DeepSeek-V4/通义千问（媒体报道引人民网深圳，12 月 25 日上线、12 月 28 日报道，补充核查）**
链接🔗 https://www.cnmdnews.com/index.php/2026/12/28/cnmd-20261228-71/
🎯 概要：深圳龙岗区人工智能算力公共服务平台 12 月 25 日上线，1000 卡华为昇腾 950DT 集群同日投运，由区属企业深圳万东智算建设运营，被称为昇腾 950DT 在国内政务公共领域的首次部署。集群采用超节点设计与华为灵衢高速互联，宣称大带宽、低延迟、跨物理节点统一内存编址，可支撑十万亿参数 MoE 模型训练与推理（厂商口径）；平台已适配智谱 GLM、DeepSeek-V4、通义千问 Qwen3.5/Qwen3.6，Kimi、MiniMax 适配中，向龙岗及大湾区企业开放租赁。
💡 点评：信号不在千卡规模本身，而在供给形态：昇腾 950 此前多见于互联网大厂与运营商自建训练集群，区属国企出资、面向中小企业与政务开放租赁，是国产算力从「能跑」到「公共供给」的一步。利用率、单卡吞吐与租赁价格未公布，这三项决定它是不是可复制的商业模式而非示范工程。

③ **特朗普称不签也不否决 AI 芯片对华限制法案，法案仍将于 1 月 1 日自动成法（媒体报道，12 月 28 日）**
链接🔗 https://www.tomshardware.com/tech-industry/artificial-intelligence/donald-trump-says-he-wont-sign-or-veto-new-ai-chip-restrictions-on-china-but-its-set-to-become-law-anyway-bundled-ai-legislation-will-pass-in-2027-with-veto-proof-majority
🎯 概要：特朗普周日表示对《2026 年出口管制现代化法案》既不签署也不否决；该法案对向中国出货 AI 处理器与芯片制造设备新增限制，据报道即使无总统签字也将于 1 月 1 日成为法律，且拥有可推翻否决的多数支持。
💡 点评：入选理由是直接影响芯片供应：限制从行政规则升级为成文法后，调整的政治成本更高、周期更长。对算力规划的含义是把「对华 AI 芯片与设备限制」当作长期约束而非可逆政策变量；具体管制清单与许可细则仍待实施文本，不能用标题代替条文。

④ **估算称 NVIDIA AI 芯片消耗的 EUV 产能中，内存占比已超过 GPU 逻辑裸片（机构估算经媒体报道，12 月 28 日）**
链接🔗 https://www.tomshardware.com/tech-industry/semiconductors/nvidia-ai-chips-set-to-account-for-up-to-9-percent-of-all-total-euv-capacity-by-q2-2027-with-more-than-half-dedicated-to-memory-production-report-claims-hbm-production-comes-into-focus-as-ai-demand-continues-to-swell
🎯 概要：一份新报告估算，NVIDIA AI 系统到 2027 年二季度将占用全球 EUV 总产能的约 8–9%，其中约 5 个百分点仅用于其 AI 加速器中的 HBM，超过逻辑晶圆的占用。均为估算口径，非台积电/ASML 公布数据。
💡 点评：这组估算把瓶颈的物理形态说清楚了：HBM 不是「配套件」，它在最稀缺的光刻产能账上已经比 GPU 本体还贵。HBM 每比特的晶圆消耗数倍于普通 DRAM（此前机构口径约 3–4 倍），意味着 AI 加速器放量会系统性挤压普通内存供给——这正是⑮内存周期分歧的供给侧根源。数字本身是估算，只作量级引用。

⑤ **韩国 HyperAccel Bertha 500 推理芯片将亮相 CES 2027，目标 2027 年三季度全量生产（公司宣布经媒体报道，12 月 28 日，补充核查）**
链接🔗 https://www.aitechvue.com/stories/hyperaccel-bertha-500-ces-2027/
🎯 概要：韩国 LLM 推理芯片初创 HyperAccel 12 月 28 日宣布在 CES 2027（1 月 6–9 日）展示 Bertha 500：三星代工 4nm、裸片面积大于 500mm²，2026 年 9 月已与 SEMIFIVE 开始首批生产，目标 2027 年三季度全规模生产；已在泰国一物流中心做首个海外试点（与韩国 AI 视频公司 PIASPACE）。架构主打 LPDDR5X 内存与自称的 Streamlined Dataflow，未公布可复测的 tok/s 或能效数字。
💡 点评：LPDDR 路线与昨日 Intel Crescent Island/D270 的内存选择同向：推理侧用大容量低功耗内存换带宽，是 HBM 之外的第二条供给曲线。但目前只有面积、节点与时间表，没有性能数字，证据等级为公司宣称；CES 演示的模型、上下文与并发口径是下一个可核节点。

⑥ **Counterpoint：Q3 Foundry 2.0 市场 1094 亿美元同比增 31.5%，台积电约占纯代工 75%、2027 年 2nm 产能计划翻倍以上（机构报告，12 月 28 日，补充核查）**
链接🔗 https://sintelligent.org/en/tile/cmy7hq3na0067zeybpvt18bri
🎯 概要：Counterpoint Research 12 月 28 日报告：2026 年三季度全球 Foundry 2.0 市场（纯代工厂、无自有内存业务的 IDM 与 OSAT 封测）收入同比增 31.5% 至 1094 亿美元；纯代工贡献 623 亿美元（增 36%），其中台积电 467 亿美元（增 41%）、约占 75%；三星代工 40 亿美元，主要来自 HBM 基底芯片。报告称 CoWoS 封装仍是瓶颈，台积电已把部分后段工序交给 Amkor 与日月光；2027 年台积电计划把 2nm 产能提升一倍以上。
💡 点评：两个结构信号：一是先进封装产能开始外溢到 OSAT，CoWoS 瓶颈的解法从「台积电自建」变成「生态分工」；二是三星代工收入靠 HBM 基底芯片撑起，说明 HBM 竞争已把逻辑代工一起卷进来。份额与增速为机构统计口径。

## 二、🏗️ 架构与竞品分析

⑦ **Intel Nova Lake BFC 144MB 缓存型号英国早期挂牌价 500–713 美元（零售商挂牌经媒体报道，12 月 28 日）**
链接🔗 https://www.tomshardware.com/pc-components/cpus/early-uk-listings-peg-intels-144mb-cache-nova-lake-bfc-cpus-at-usd500-to-usd713-core-ultra-9-4970k-and-core-ultra-7-4870k-hint-at-higher-prices
🎯 概要：英国零售商 LambdaTek 挂出未发布的 Intel Nova Lake BFC 芯片价格，Core Ultra 7 4870K 至 Core Ultra 9 4970K 区间约 500–713 美元；该系列均带 144MB BFC 缓存（位于计算 tile 内）。为上市前挂牌价，非 Intel 官方定价。
💡 点评：桌面型号本身不入选，入选的是缓存策略信号：144MB 片上大缓存从服务器/3D V-Cache 叙事下沉到主流桌面定价带，说明「缓存容量」正在成为 CPU 分级的核心卖点而非核数。智能体与本地推理负载对缓存与内存延迟敏感，这条产品线是 Intel 在 Diamond Rapids 之外对同一趋势的桌面侧回应；挂牌价只作量级参考。

⑧ **Linux 在 Apple M6 上性能与 macOS 很有竞争力（第三方评测，12 月 28 日）**
链接🔗 https://www.phoronix.com/review/apple-m6-macos-linux
🎯 概要：Phoronix 评测上周发布的 Aurora Silicon Beta（覆盖 Apple M1–M6 的 Linux 发行版，AI 工程成果）与 macOS 在 M6 上的性能对比，结论为 Linux 表现很有竞争力；背景是 Asahi Linux 仅支持 M3 及更早、Gravity Linux 12 月初刚支持 M4。具体分项数字见原文图表，本摘要未逐项核数。
💡 点评：价值在方法论：同一硅片、不同操作系统栈的对比，隔离出软件栈对 CPU 有效性能的贡献。服务器侧同理——①的 EPYC/Xeon 差距里有多少是硅、多少是云实例的软件与调度配置，要等完整报告拆解。桌面数据不外推服务器，只作「软件栈是一等变量」的提醒。

⑨ **微软工程师 3 行代码近乎减半 Linux 多核 SMP 初始化时间（开源动态，12 月 28 日）**
链接🔗 https://www.phoronix.com/news/Linux-Init-SMP-Half-Microsoft
🎯 概要：继此前优化多核系统启动过程后，微软工程师又一已合并补丁以 3 行代码近乎减半 Linux 内核 smp_init() 时间，即启动时拉起次级 CPU 核的耗时。
💡 点评：主角虽是软件，机制直接落在高核数 CPU 上：核数进入数百量级后，启动、热插拔与沙箱冷启动的串行段会被放大。智能体沙箱场景的冷启动延迟与密度，越来越取决于这类「多核管理开销」而非单核性能；Venice/Diamond Rapids 的有效吞吐账应把系统软件开销单列。

⑩ **Linux 7.5 图形驱动大批新增：从 AMD RDNA5 到 Intel Crescent Island（开源动态，12 月 28 日）**
链接🔗 https://www.phoronix.com/news/Linux-7.5-DRM-Graphics
🎯 概要：Linux 7.5 的 DRM（图形/AI/NPU 硬件驱动）更新已于上周合并，Phoronix 盘点其中从 AMD RDNA5 到 Intel Crescent Island 的大批驱动新增。
💡 点评：按硬排除规则驱动合入主线一般不选，本条例外入选的理由是硬件路线图信号：Crescent Island（Intel Xe3P 数据中心推理 GPU）与 RDNA5 同时进主线驱动，说明两家下一代 GPU 硅已在合作伙伴与生态手中做使能。驱动先行的时间差可用来校准发布时间表，但不能当作性能证据。

⑪ **EE Times：从晶圆厂到 AI 工厂——摩尔定律与资本置换经济学（媒体深度，12 月 28 日）**
链接🔗 https://www.eetimes.com/from-silicon-fabs-to-ai-factories-moores-law-and-the-economics-of-capital-replacement/
🎯 概要：文章以半导体制造史为框架，讨论硬件置换周期、经济折旧与 AI 基础设施的资本生产率：当加速器代际性能跃升远快于传统 IT 设备时，旧设备的经济寿命由新一代的每瓦/每美元性能决定，而非物理寿命。
💡 点评：这是给①④⑥补的会计视角：智能体负载把 CPU 拉回中心、HBM 吃掉 EUV 产能、代工市场单季千亿美元，背后是资本置换速度问题。下一代 CPU/GPU 规划若只比峰值性能、不比「置换旧机群的回收期」，会系统性高估慢速迭代产品的竞争力。

## 三、🖥️ 平台、存储与互联

⑫ **台积电据报为 CoPoS 方形面板封装选设备，量产最早 2028 年；Rubin 级封装每片 300mm 晶圆仅放 4–7 颗（媒体报道引 ETNews/TrendForce，12 月 28 日，补充核查）**
链接🔗 https://txsejournal.com/briefs/2026-12-28-square-panels-ai-chip-packaging-121-vs-18.html
🎯 概要：韩国 ETNews 经 TrendForce 12 月 28 日转述：台积电正在为方形面板组装 AI 芯片的产线（CoPoS，chip on panel on substrate）选择设备，2027 年可能加大投入，量产普遍预计在 2028 年前后。背景数字：台积电现量产 5.5 倍光罩尺寸封装，计划 2027 年 9.5 倍、2028 年 14 倍（中介层约 12000mm²、带 20 颗 HBM 堆叠）；NVIDIA 5.5 倍光罩的 Rubin 级封装在 300mm 圆晶圆上仅放 7 颗、有时低至 4 颗。面板首批预计 310×310mm，布线密度与翘曲仍是量产障碍；台积电高管 6 月曾称晶圆工艺「远比面板先进」。
💡 点评：封装几何正在成为算力供给的硬约束：中介层越大，圆晶圆的面积浪费越严重，面板化是几何上的必然，但时间表（2028 年最早量产、首批产品或 2029–2030 年）决定它救不了 2027 年的产能。2027 年的变量仍是 CoWoS 扩产与⑥的 OSAT 外溢，CoPoS 是 2028 年后的期权。

⑬ **Dynatron J25 4U AMD SP7 散热器：可移除 600W 热量、面向 Venice 旗舰（第三方上手，12 月 27 日）**
链接🔗 https://www.servethehome.com/dynatron-j25-4u-amd-sp7-cooler-quick-look/
🎯 概要：ServeTheHome 上手 Dynatron 为 AMD SP7 插槽设计的 4U 塔式散热器 J25，宣称可移除高达 600W 热量，足以应对 AMD 最强的 Venice 处理器。
💡 点评：散热器规格是 CPU TDP 的影子指标：SP7 平台需要 600W 级风冷方案，说明 Venice 旗舰的功耗包络已进入「机架密度由散热而非插槽决定」的区间。智能体 CPU 若走高核数高功耗路线，host 侧的供电与散热预算要与 GPU 一起算进机架总账，不能再按传统通用服务器预留。

⑭ **Chipstrat《给半导体人的光学》第一部分：光纤（深度科普，12 月 28 日）**
链接🔗 https://newsletter.chipstrat.com/p/optics-for-semis-people-part-1-the
🎯 概要：Chipstrat 开新系列讲光互联基础，第一部分讲光纤本身：材料构成、光如何被约束在纤芯内、如何耦合进纤芯，以及纤芯有多细。
💡 点评：入选理由是补课价值：当 scale-up 域从铜缆走向光（昨日报告的 PCIe 铜缆化是铜的极限信号），CPU/GPU 规划者需要能判断光引擎的耦合、损耗与可维护性账。系列后续若讲到 CPO 与光 I/O 的成本结构，值得跟读；本篇为基础篇，无新产品数字。

⑮ **内存股分化：美光财报后回撤逾 14%、三星 12 月累计跌约 7.5%，机构警告 2028 年内存价格或跌 15%（媒体报道，12 月 28 日，补充核查）**
链接🔗 https://news.czb.com/en/news/bb-385041
🎯 概要：12 月 28 日报道：AI 需求把内存推入新超级周期，但内存股走势分化——美光季度收入 636.1 亿美元、净利润 472.1 亿美元、下季指引 680 亿美元，仍在盈利峰值，但收入增速由 17% 放缓至约 7%、毛利率卡在 87%，财报后回撤逾 14%；三星 Q3 营业利润 107.44 万亿韩元中半导体 DS 部门占 99.1%，12 月 28 日收 178700 韩元、12 月以来累计跌约 7.5%。美银 12 月 26 日报告警告内存价格 2026 年涨约 300% 后，2028 年预计跌 15%（机构预测）。报道同时指出 HBM 与高端 DRAM 需求仍增、头部厂商产能已被长单大量锁定。
💡 点评：与④合看：HBM 吃 EUV、长单锁产能是供给事实，股价分化交易的是「涨价逻辑还能持续多久」。对平台规划，内存的约束变量排序不变——长协覆盖与可得性优先于价格预测；2028 年跌价是机构预测而非产能数据，不能据此推迟锁定。

## 四、📊 趋势洞察

**一、Agentic CPU 的度量衡正在成形，先有指标、后有规格。** ①SemiAnalysis 用「机器时间占会话比例」回放真实编码智能体会话，EPYC 19% vs Xeon 30% 的差距即便缺规格，也完成了关键一步：把 CPU 竞争从峰值跑分拉到智能体端到端时延的构成上。⑧同硅不同软件栈、⑨多核管理开销则提醒，差距里硅、软件栈、云配置各占多少尚未拆解。下一代 CPU 规划的验收标准应提前写好：同核数/同价格/同功耗三组对照、Arm 必须在场、回放负载公开——否则任何单点百分比都只是营销素材。

**二、瓶颈的物理形态三连：EUV 被内存吃、封装被几何卡、散热被 TDP 顶。** ④HBM 占 EUV 产能超过 GPU 逻辑裸片，⑫Rubin 级封装每片晶圆仅 4–7 颗、面板化要等 2028 年，⑬SP7 需要 600W 风冷。三者共同说明 2027 年算力供给的约束不在晶体管数量，而在光刻分配、封装面积利用率与机架热密度。⑥CoWoS 外溢 OSAT 是当前唯一在动的解法；CoPoS 与光互联（⑭）是 2028 年后的期权，规划时不能提前计入产能。

**三、供给形态分化：国产算力走向公共租赁，推理芯片走向 LPDDR。** ②昇腾 950DT 千卡集群由区属国企运营、向中小企业开放租赁，国产加速器的竞争从单卡规格转向可得性与利用率；⑤Bertha 500 与 Intel Crescent Island 同选 LPDDR 路线，推理侧在 HBM 之外开第二条内存供给曲线。两条线指向同一结论：2027 年推理成本的变量排序是内存可得性 > 单卡算力 > 峰值能效宣称。

**四、政策与资本周期同时收紧，规划要按「长期约束+快速置换」双账本。** ③对华 AI 芯片限制 1 月 1 日成法，调整成本显著上升；⑪资本置换经济学指出加速器经济寿命由下一代每瓦性能决定；⑮内存股已在交易 2028 年价格回落。合起来：供应侧按长期受限做布局，资产侧按短周期置换做回收测算，两本账不能混用同一个时间假设。

## 📡 信源状态

- 采集器：45 条，24/24 源全部成功，无失败源；seen 去重移除 25 条，另手动剔除昨日已报重复条目（HBM4E 量产、Ling-3.3-flash、Fireworks Flex/Spot、IEEE 模拟存算）。
- SemiAnalysis：免费 feed 本期 0 条（停更）；官网补充核查未发现时间窗内新长文，①为其 X 预告测试经 TIKR 报道，规格未公布，已标注证据等级。
- webcheck 源：Intel Newsroom、AMD/ROCm、Google Cloud、HPCwire、MLCommons、Hot Chips 补充搜索未发现时间窗内可确认日期的新发布（Intel D270 为 12 月 23 日新闻稿，超出 3 天窗，未收录）；相关动态以媒体/机构报道形式入选并标注。
- 同一来源上限：Tom's Hardware 3 条、Phoronix 3 条，其余各 1 条。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-chip-news/2026-12-29_daily-chip-news_智能体CPU.md（仓库归档由 08:15 归档任务统一上传）
