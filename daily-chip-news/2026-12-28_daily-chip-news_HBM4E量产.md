# 🎯 每日芯片速递-20261228-HBM4E量产

> 本期 15 条。节后采集偏薄：采集器 38 条中多为软件/促销/嵌入式，按硬排除规则剔除后与补充核查合并精选，不凑数。数字均标注口径（厂商宣称/媒体报道/机构估算/实测）。

## 一、🔥 芯片热点

① **SK hynix 提前量产 8 层 32GB HBM4E，单引脚 >16Gbps、能效较 HBM4 提升 >20%（厂商宣布，12 月 27 日，补充核查）**
链接🔗 https://en.yna.co.kr/view/AEN20261227000500320
🎯 概要：SK hynix 12 月 27 日宣布第七代 HBM4E 完成开发并提前量产，首批为 8 层 32GB 版本（8 颗 32Gb DRAM 堆叠），单引脚速率至少 16Gbps、能效较 HBM4 提升至少 20%（均为厂商口径）。公司称提前量产是为向多家全球客户提供量产级产品做认证、配合客户上市节奏供货；未公布具体客户与规模出货日期。6 月已送样 12 层 48GB 版，此次先量产 8 层版源于客户需求转向 32GB 规格。
💡 点评：这是本期唯一硬发布。注意「量产」与「规模出货」的区别：分析师引述称当前更像量产级样品供认证，真正放量取决于 Rubin Ultra 等下一代平台节奏（2027 年下半年）。8 层优先也说明算法效率提升后，单卡容量需求未必单调上升，HBM cube 数量（即加速器颗数）才是总量驱动。

② **华硕 EPYC Venice 服务器取消板载 PCIe 插槽，192 条 PCIe 6.0 通道全走 MCIO/MXIO 铜缆（媒体报道，12 月 27 日）**
链接🔗 https://www.tomshardware.com/pc-components/motherboards/asus-server-motherboard-ditches-onboard-pcie-slots-entirely-for-copper-cables-amd-epyc-venice-server-uses-mcio-and-mxio-to-route-192-pcie-6-0-lanes-instead
🎯 概要：华硕 RS720A-E14B-R32U 双路 2U 服务器（EPYC 9006 Venice，每颗 EPYC 9746 为 128 核 Zen 6c、加速 4.1GHz、8 通道 DDR5-8000/MRDIMM-11200）主板 K16-SP8-DD32 无传统 PCIe 插槽走线，192 条 PCIe 6.0 通道经 MCIO（SFF-TA-1016）与 MXIO（SFF-TA-1033，信号+供电一体）铜缆分发：128 条直连 32 块 E3.S SSD（每块 x4、约 30GB/s，聚合约 960GB/s，无 PCIe switch），64 条供 2 个 PCIe x16 与 2 个 OCP NIC 3.0 x16（可装 4 张 800GbE 网卡）。符合 OCP DC-MHS 规范，ServeTheHome 拆解确认。
💡 点评：PCIe 6.0 的 64GT/s PAM4 让 PCB 走线信号完整性成为瓶颈，铜缆化是平台级信号：下一代 CPU 的 I/O 预算（Venice SP8 每路 96 条 PCIe 6.0）要变现，先过连接器与线缆关。对 Agentic CPU 规划的含义是 host 侧存储/网络带宽的上限越来越由板级互联而非 CPU lane 数决定。

③ **黄仁勋：NVIDIA 要做前沿模型公司，有疑问的客户只租不卖、全生命周期监控芯片（播客表态经媒体报道，12 月 27 日）**
链接🔗 https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-plans-to-become-a-frontier-model-company-will-rent-out-ai-hardware-and-monitor-chips-for-decades-jensen-huang-eyes-massive-recurring-revenue-while-rivaling-top-customers
🎯 概要：黄仁勋在 No Priors 播客（12 月 22 日发布）表示 NVIDIA 将成为前沿模型公司（Nemotron 语言、Cosmos 物理 AI、Groot 机器人、Alpamayo 驾驶、BioNeMo 生物五线），并称对最终用途有疑问的场景将保留硬件所有权、改为出租并全生命周期监控，可信伙伴仍直接销售；目标是建成大型经常性收入业务。未公布租金、起始时间与具体客户。
💡 点评：与昨日「定制芯片过半」对照看：NVIDIA 的应对不是只拼硅，而是把所有权、合规追踪与模型层一起握住。租赁模式若落地，GPU 的二手流通与区域云定价都会被重写；但目前仍是表态，无条款可核。

④ **MiniMax M4 用七款国产 EDA 完成 55nm 稀疏注意力加速器版图，宣称能效达 RTX PRO 6000 的 7.86 倍、仅跑过 FPGA（厂商宣称，12 月 27 日）**
链接🔗 https://www.tomshardware.com/tech-industry/semiconductors/chinese-minimax-ai-model-designed-a-55nm-ai-accelerator-with-china-made-chip-software-claims-up-to-7-86-times-the-energy-efficiency-of-nvidias-rtx-pro-6000-though-it-has-only-run-on-fpgas
🎯 概要：MiniMax 称其 M4 模型从规格出发、用七款中国产设计工具完成加速器 RTL 到版图：芯盟 55nm 工艺、12.05mm²、约 427.5 万逻辑门、184 个存储宏、1.2V/100MHz 下 308mW；架构由中科院计算所 ChipGPT 团队定义（MiniMax Sparse Attention）。设计已在两类 FPGA 上 100MHz 跑通 4920 万组测试向量逐位一致，尚无硅片。7.86 倍能效为项目组自评（32K 上下文、同延迟上限、单一注意力负载），推导方法未公开。
💡 点评：价值在流程而非数字：AI agent 驱动国产 EDA 全流程闭环是可复用的能力信号；但 55nm+FPGA+单负载自评与量产 AI 芯片之间隔着先进节点寄生参数、全芯片签核与流片三道关，7.86 倍不可外推。

⑤ **智遨通 3D 近存 GPGPU「天胜一号」天津点亮，未公布算力与三类带宽参数（公司通稿经媒体分析，12 月 27 日，补充核查）**
链接🔗 https://aiforefront.cn/article/ai-c027ee8e
🎯 概要：新紫光旗下智遨通宣布其 3D 近存 GPGPU「天胜一号」12 月 23 日在天津点亮、12 月 26 日官宣测试科目全部通过，思路是把内存叠在计算芯片上缩短数据路径、绕开 HBM 排队。通稿未给出总处理性能、DRAM 带宽、芯粒/芯片间互联带宽三个关键数；点亮仅为样品通电验证，离量产与订单尚远。同期美国 S.6088 法案（12 月 20–21 日两院通过）把内存带宽与互联带宽写进受管制集成电路判定线。
💡 点评：近存/存算路线在中国加速器里反复出现，本质是对 HBM 缺口（昇腾 2027 年 200 万颗备货指引 vs 本土产能估算约 80 万颗，口径不同仅量缺口）的绕行。没有带宽与算力数字前，只能记为样品级信号，看 2027 年是否进整机型号单与第三方跑分。

⑥ **北京 ICY Tech 发布 MRAM 存权重架构 uHBM/uLPU，目标 40 亿参数模型 >2000 tok/s（设计目标、未流片，12 月 26 日，补充核查）**
链接🔗 https://dzgnt.web.id/en/icy-tech-uhbm-ulpu-mram-ai-chip-2000-tokens-december-26-2026/
🎯 概要：ICY Tech（汉序科技）12 月 26 日发布 uHBM 与 uLPU 架构：用持久性 MRAM 把神经网络权重直接存于计算芯片、原位做矩阵-向量运算。厂商目标为一代 uHBM 片上读带宽 24TB/s、40 亿参数多模态模型 >2000 tok/s，均为设计目标，尚在准备流片，无流片日期、代工厂、功耗与价格。此前有 SpinPU-ED01 验证芯片（120 个 MRAM bank）。
💡 点评：与 Groq SRAM 路线同属「权重驻留」家族，MRAM 的卖点是密度与非易失；但来源为二手转述、数字全是目标值，证据等级最低一档，只作路线跟踪，不进任何产能/性能账。

## 二、🏗️ 架构与竞品分析

⑦ **IEEE Spectrum：模拟存算进数据中心，Mythic Vanguard 宣称 120 TOPS/W、2027 年出样（媒体深度，12 月 26 日）**
链接🔗 https://spectrum.ieee.org/analog-ai-chips
🎯 概要：Mythic AI 计划 2027 年一季度定版 Vanguard（模拟闪存+数字逻辑+片上 SRAM 混合，矩阵乘在模拟区、非线性在数字区，片上自测与软件补偿噪声/温漂），宣称 120 TOPS/W、年底出样，仅做推理不做训练；EnCharge EN100 以开关电容求和宣称 40 TOPS/W，目前面向笔记本/工作站。文章指出 H100 上开源 LLM 推理时处理器平均逾半时间空等数据，内存访问吃掉大部分功耗预算；模拟的精度、制造变异与权重重载开销仍是硬约束，大模型权重无法与逻辑同片共置。
💡 点评：与⑤⑥同看：本期三条「绕开数据搬运」路线（3D 近存、MRAM 存权重、模拟存算）同日出现，说明瓶颈共识已从算力转向搬运能耗。TOPS/W 均为厂商宣称且口径不一，不可横比；可比的是谁先拿到可复测的系统级 tok/s/W。

⑧ **Linux 7.5 perf 工具加入 AMD Zen 6 指标，为 Diamond Rapids 与 Nova Lake 做准备（开源动态，12 月 27 日）**
链接🔗 https://www.phoronix.com/news/Linux-7.5-Perf-Tools
🎯 概要：Linux 7.5 合并窗口中 perf 子系统更新：新增 Zen 6 性能指标支持，并为 Intel Diamond Rapids（下一代 Xeon）与 Nova Lake 做 CPU 报告能力准备，同时降低每符号内存开销。
💡 点评：perf 指标先行通常意味着硅已在合作伙伴手里跑性能调优。Zen 6（Venice 已量产）与 Diamond Rapids（2027）同批进工具链，2027 年服务器 CPU 对决的观测窗口已打开；后续看指标定义能反推出哪些微架构计数器被公开。

⑨ **Linux 7.5 早期基准：AMD Strix Halo 出现性能提升（第三方实测，12 月 27 日）**
链接🔗 https://www.phoronix.com/news/Linux-7.5-Early-Benchmarks
🎯 概要：Phoronix 在合并窗口过半时对 Linux 7.5 做早期基准，与 7.4 稳定版对比，Strix Halo 平台多项测试有可见提升（具体幅度见原文图表，本摘要未逐项核数）。
💡 点评：Strix Halo 是大显存统一内存跑本地 LLM 的代表平台，内核调度/驱动层收益会直接传导到本地推理体验；但早期内核数据波动大，等正式版复测再下结论。

⑩ **Dav1d 1.6 发布，大幅提升高核数 CPU 上的 AV1 解码可扩展性（开源发布，12 月 27 日）**
链接🔗 https://www.phoronix.com/news/dav1d-1.6-Released
🎯 概要：VideoLAN 的 Dav1d 1.6 CPU AV1 解码器发布，主打在今日高核数处理器上显著更高的并行性能。
💡 点评：这类「软件吃满多核」的更新是 Agentic CPU 核数竞赛的另一面：核数涨了，生态软件的并行度决定实际利用率。服务器侧同理，沙箱/工具调用的并行粒度决定 Venice/Diamond Rapids 的有效吞吐。

⑪ **蚂蚁 Ling-3.3-flash 开源智能体模型：智能体指数 41、延迟降 50.9%（机构报道，12 月 27 日）**
链接🔗 https://futurumgroup.com/insights/ant-groups-ling-33-flash-open-source-agentic-ai-closes-the-gap/
🎯 概要：Futurum 报道蚂蚁集团 Ling-3.3-flash 在 Artificial Analysis Intelligence Index 得 41 分、延迟降低 50.9%（对比基线见原文），定位开源智能体模型追赶闭源。
💡 点评：入选理由是机制而非模型本身：智能体负载的延迟结构（长上下文、短输出、多轮工具调用）决定 host CPU 与加速器的配比。开源智能体模型越强，推理侧对 CPU 编排与 KV 缓存带宽的压力越大。

## 三、🖥️ 平台、存储与互联

⑫ **Counterpoint 预计 2027 年三星 HBM 出货份额 40% 反超 SK hynix 的 37%（机构估算，12 月 27 日，补充核查）**
链接🔗 https://cj.sina.com.cn/articles/view/5597884738/14da8f14202002c2hq
🎯 概要：新浪财经引 Counterpoint Research 12 月下旬报告：2026 年 SK hynix 以 46% 份额居首、三星 31%、美光 22%；2027 年预计三星升至 40%、SK hynix 回落至 37%、美光 23%。三星 HBM4E 采用自家 4nm 基底芯片，SK hynix 用成熟 12nm 基底强调良率与供货稳定，并称已与 14 家大客户签长协锁定 2027–2028 年过半产能。
💡 点评：与①合看：SK hynix 抢跑量产、三星靠基底芯片制程与份额预测反攻，2027 年 HBM 竞争变量从「谁先有」变成良率、长协锁定与定制 HBM。份额为机构预测，非出货实绩。

⑬ **台积电得州 Brazos County 2nm 厂 226 亿美元，1.6/1.4nm 留台至 2030 年（媒体分析，12 月 27 日，补充核查）**
链接🔗 https://pulse.z-rex.net/article/tsmc-texas-chip-campus-geopolitics
🎯 概要：分析文称台积电在得州 Brazos County 建 2nm 晶圆厂、投资约 226 亿美元（12 月 17 日宣布），州级激励约占 1%；台方官员称 1.6nm/1.4nm 生产 2030 年前只在台湾。文中时间表（建设/量产年份）为作者推演，台积电未公布该厂建设与量产日期。
💡 点评：2nm 出海、更先进节点留台的梯队已成明牌；对算力芯片的实际影响在 2028 年后，短期变量仍是台湾本岛 N2/CoWoS 产能与昨日报道的 97% 稼动率。作者推演部分不作事实引用。

⑭ **Fireworks AI Flex/Spot 推理模式 GA，宣称后台智能体负载成本最高降 75%（厂商宣称经机构报道，12 月 27 日）**
链接🔗 https://futurumgroup.com/insights/fireworks-ai-cuts-agent-inference-costs-75-with-flex-and-spot-ga/
🎯 概要：Fireworks AI 的 Flex 与 Spot 推理模式正式可用，宣称后台智能体工作负载成本最高节省 75%，主打用可中断/低优先级算力承接非实时智能体任务。
💡 点评：智能体负载分层（实时交互 vs 后台批处理）正在变成推理平台的标准产品形态，这会改变加速器利用率曲线与 host CPU 的调度压力分布；75% 为厂商口径上限值，非典型值。

⑮ **Intel Jay 着色器编译器在 Mesa 26.3 成默认，Xe2/Xe3 图形与 AI 性能受益（第三方评测，12 月 27 日）**
链接🔗 https://www.phoronix.com/review/intel-jay-linux
🎯 概要：Phoronix 评测 Intel Mesa 内 Jay 着色器编译器（替代旧 BRW），随 Mesa 26.3 发布对新 Xe2/Xe3 图形成为默认，Linux 游戏/AI/图形性能有明显增益（幅度见原文）。
💡 点评：Intel 的 GPU 软件栈补课进度是 Crescent Island（Xe3P）叙事的前置条件：硬件规格之外，编译器与驱动成熟度决定推理客户是否敢下单。桌面图形数据不能直接外推数据中心推理，但方向可跟踪。

## 四、📊 趋势洞察

**一、HBM 竞争从「代际首发」切换到「规格与锁定」。** 本期①⑫构成完整对照：SK hynix 提前量产 8 层 32GB HBM4E 抢认证窗口，三星以 4nm 基底芯片与 2027 年份额预测反攻，SK hynix 则用 14 家客户长协锁定过半产能。需求侧先量产 8 层而非 12 层，说明算法效率与集群规模化正在改写单卡容量曲线——总量由加速器颗数驱动，单栈容量反而可能回落。对下一代 CPU/GPU 平台规划，HBM 的约束变量排序应是：长协覆盖 > 良率 > 单引脚速率。

**二、「绕开数据搬运」三线同日出现，瓶颈共识完成迁移。** ⑤3D 近存、⑥MRAM 权重驻留、⑦模拟存算，路线不同但靶心一致：权重搬运的能耗与延迟。它们共同的短板也一致——无硅片或无系统级复测、数字为目标/自评、装不下大模型全部权重。短期内 HBM 仍是唯一规模答案，但这些路线决定了 2027–2028 年推理芯片的差异化叙事，评估标准应统一为可复测的系统级 tok/s/W 与可服务模型规模，而非单点 TOPS/W。

**三、平台层信号比芯片层更密：铜缆、租赁、负载分层。** ②PCIe 6.0 铜缆化说明 I/O 变现受板级信号完整性约束；③NVIDIA 租赁模式把所有权与合规变成产品的一部分；⑭推理负载分层改变利用率曲线。三者都不是新硅，却都直接改变算力的实际供给与价格。Agentic CPU 规划若只盯核数/频率，会漏掉 host 侧 I/O、合规形态与调度分层这三个同量级变量。

**四、AI 设计芯片的价值在流程闭环，不在单点能效数字。** ④MiniMax 的 7.86 倍不可外推，但「agent 驱动国产 EDA 全流程+FPGA 逐位验证」是可积累的工程能力；与⑧perf 指标先行、⑮编译器补课合看，2027 年的竞争越来越是工具链与生态成熟度的竞争。硅规格发布只是入场券，签核、驱动、性能工具与客户认证的节奏决定出货。

## 📡 信源状态

- 采集器：38 条，23/24 源成功；Azure 源超时（TimeoutError）无条目。
- SemiAnalysis：免费 feed 本期 0 条；官网补充核查未发现 12 月 27–28 日新文（最近为此前 InferenceX/Weekly，已在昨日报告），不重复收录。
- webcheck 源（Intel Newsroom、AMD/ROCm、Google Cloud、HPCwire、MLCommons、Hot Chips）：补充搜索未发现时间窗内可确认日期的新发布，相关条目以媒体/机构报道形式入选并标注。
- Tom's Hardware 原文抓取 403，本期 3 条依据采集摘要与搜索交叉核对细节，数字口径已标注。
- 同一来源上限：Tom's Hardware 3 条、Phoronix 3 条、Futurum 2 条，其余各 1 条。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-chip-news/2026-12-28_daily-chip-news_HBM4E量产.md（仓库归档由 08:15 归档任务统一上传）
