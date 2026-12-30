# 🎯 每日芯片速递-20261230-国产超节点

> 本期 16 条（采集器 60 条 + 补充核查合并筛选；已与 12 月 27–29 日三期手动去重，台积电涨价、SK hynix HBM4E 量产、美国出口管制法案等重复事件不再重报）。RISC-V 无 SUPER 级条目入选。

## 一、🔥 芯片热点

① **摩尔线程发布 MTT S6000 / T1000 与 C256 超节点，夸娥十万卡集群宣称 240 EFLOPS、新品尚无销售收入（厂商宣称经媒体报道，12 月 29 日，补充核查）**
链接🔗 https://www.trendforce.com/news/2026/12/29/news-moore-threads-unveils-s6000-eyes-100k-gpu-clusters-as-ceo-highlights-7x-u-s-china-ai-compute-gap/
🎯 概要：12 月 29 日 MUSA 开发者大会上，摩尔线程发布旗舰 GPU MTT S6000（FP4–FP64、厂商口径 AI 算力为 S5000 的 3 倍）、16 卡服务器 SGX6000H（厂商口径同配置训练性能为上代 5 倍）、256 卡液冷超节点 C256 与夸娥 KUAE 3.0 十万卡集群设计（目标 240 EFLOPS、支撑十万亿参数模型），以及 PCIe 推理卡 T1000（192GB 显存）与 32 卡 C32 超节点；同场还有 96GB 显存的 S180。同日报道引公司文件称新品仍在市场导入、与关键客户谈技术需求与潜在订单，尚未产生销售收入，十万卡设计未经商业验证；S6000 制程、代工厂与显存供应商未披露。
💡 点评：国产算力的叙事已从单卡对标转向超节点系统对标（C256 宣称 Kimi K3.1 Pro 吞吐为国际旗舰超节点的 106%，厂商口径、无公开复现）。对 CPU 规划的含义是间接的：超节点规模越大，主机 CPU、互联与调度软件的配比越决定有效利用率；但在订单、交付与第三方实测出现前，这仍是发布会口径，不是可规划的供给。

② **SemiAnalysis 年终展望：2027 年 CPU 出货增速或与 NVIDIA GPU 同量级，推理侧 CUDA 护城河被指已终结、软件效率或成通缩冲击（机构预测经媒体报道，12 月 26–27 日播客，补充核查）**
链接🔗 https://finance.biggo.com/news/8faa3425-bc8d-4c45-971b-65a7dab194d0
🎯 概要：SemiAnalysis 年终特辑中，研究员 Nick Doyle 预测 2027 年 CPU 出货增长与 NVIDIA GPU 同量级，且即便 2028 年加速器资本开支大跌 CPU 仍可继续增长；理由是智能体执行、工具调用、文件处理与工作流协调吃 CPU，且 CPU 性能年增约 20%–30% 远慢于 GPU，维持 CPU:GPU 配比本身就需要更多 CPU。团队同时称推理侧替代芯片已在特定吞吐/延迟区间表现强劲，「2026 年是 CUDA 护城河在推理侧终结之年」，并警告软件/算法效率增益 2027 年或超过硬件本身，对 AI 交易形成通缩效应；另预测至少四起 5 亿美元以上新兴云厂商并购或清算。
💡 点评：这是本期与下一代 CPU 规划最直接相关的一条：它把昨日智能体 CPU 实测预告（EPYC 19% vs Xeon 30% 机器时间占比）放进出货量框架——智能体负载不只是性能问题，还是 CPU 总量问题。注意这是机构预测而非出货数据，且「CUDA 护城河终结」限定在推理侧、特定区间，不能外推到训练。

③ **CES 2027 前瞻：NVIDIA 或谈 AI 服务器租赁、AMD Zen 6 移动版与 Intel Nova Lake 更新在列（媒体前瞻汇总，12 月 28 日，补充核查）**
链接🔗 https://www.trendforce.com/news/2026/12/28/news-ces-2027-preview-nvidia-may-outline-server-rental-plans-amd-intel-cpu-updates-samsung-humanoid-debut/
🎯 概要：CES 2027 于 1 月 6–9 日在拉斯维加斯举行。TrendForce 汇总称黄仁勋据报 1 月 5 日另设媒体活动，或谈 NVIDIA 保留基础设施所有权、由第三方云厂商运营的 AI 服务器租赁模式，并展示开放模型与物理 AI；AMD 预计展示 Zen 6 架构 Medusa 移动处理器，桌面 Olympic Ridge 据报推迟到 COMPUTEX 2027；Intel 或谈 Nova Lake-S 与 Raptor Lake Next，但正式发布据报可能在 2 月下旬柏林单独活动。以上多为预期/传闻，未经厂商确认。
💡 点评：若 NVIDIA 租赁模式在 CES 落地，它与昨日报道中黄仁勋「只租不卖、全生命周期监控」的表态构成同一条线：从卖芯片转向卖受控算力。CPU 侧看点不在 CES 本身，而在 Nova Lake 正式发布时点与 Zen 6 桌面节奏——两者都指向 2027 年上半年而非 CES 当周。

④ **马斯克否认 SpaceXSI 从 NVIDIA 拿 AI 硬件折扣，称「与所有人同价」（当事人表态经媒体报道，12 月 29 日）**
链接🔗 https://www.tomshardware.com/tech-industry/data-centers/elon-musk-denies-that-spacexsi-gets-discounts-from-nvidia-on-ai-hardware-were-paying-the-same-price-as-everyone-else-says-ceo-but-doesnt-address-other-possible-perks
🎯 概要：针对《纽约时报》关于 SpaceXSI 获得 NVIDIA AI GPU 优惠定价的报道，马斯克在 X 上回应称据其所知 NVIDIA 维持统一价格、己方与所有人同价；报道指出他未回应其他可能的优待（如供货优先级、配额或支持条款）。
💡 点评：同价不等于同条件。在供给受限期，真正的稀缺资源是配额与交付时点而非标价；这条否认只覆盖价格一项，规划时不应据此推断大客户之间无差异化安排。

⑤ **韩国成 RTX 5090 走私入华新通道，价格据报三倍至 1.2 万美元（媒体报道引 ETNews，12 月 29 日）**
链接🔗 https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers
🎯 概要：Tom's Hardware 引 ETNews 称，尽管美国出口限制严格，RTX 5090 近期经韩国流入中国，部分卡在深圳华强北出现并带韩国市场保修贴纸，价格据报涨至约 1.2 万美元、为正常价三倍左右。
💡 点评：消费级旗舰卡的灰色通道溢价是出口管制执行强度的一个可观测温度计：溢价越高，说明正规供给缺口越大。它也与 1 月 1 日自动成法的管制法案叠加——法案把远程调用与设备维保也纳入后，灰色通道的成本结构还会再变。

⑥ **AMD 称 AI 辅助迁移已把 127 个 CUDA 项目适配到 ROCm（厂商口径经媒体转述，12 月 29 日，补充核查）**
链接🔗 https://wittywires.com/activity/item/?id=78140
🎯 概要：报道引 The Motley Fool 称，AMD 披露其 AI 辅助软件迁移计划已将 127 个 CUDA 项目适配到 ROCm 平台；报道同时提醒，项目数是 AMD 报告的计数，不证明 127 个项目在 ROCm 上性能等效。
💡 点评：与②中「推理侧 CUDA 护城河终结」的判断互为表里：迁移工具链成熟度是替代芯片能否吃下推理份额的关键变量。但计数口径（适配完成 vs 性能达标 vs 生产可用）未披露，引用时只能当生态信号，不能当等效性证据。

⑦ **AI 需求把运动控制部件交期推至 12 个月，芯片设备厂商等编码器与轴承（媒体报道，12 月 29 日）**
链接🔗 https://www.eetimes.com/ai-demand-pushes-lead-times-for-motion-control-components-to-12-months/
🎯 概要：EE Times 报道称，AI 需求外溢使运动控制部件交期长达 12 个月，连芯片制造设备厂商都在等编码器和轴承等基础部件，供给跟不上 AI 扩张速度。
💡 点评：瓶颈叙事通常盯着 EUV、CoWoS 与 HBM，这条提醒还有一层「无聊部件」约束：设备产能本身被通用机电部件卡住时，先进封装与晶圆扩产的时间表都要打折。做供给推演时，交期分布比单点产能数字更重要。

## 二、🏗️ 架构与竞品分析

⑧ **Phoronix 年终横评：RTX 50 vs RX 9000 vs Intel Arc B 系列 Linux 性能（第三方实测，12 月 29 日）**
链接🔗 https://www.phoronix.com/review/linux-graphics-eoy2026
🎯 概要：Phoronix 在 CachyOS Linux、最新驱动下横向测试 NVIDIA GeForce RTX 50、AMD Radeon RX 9000 与 Intel Arc Battlemage 独显的年末性能状态。
💡 点评：消费级独显本身不是算力芯片主线，但 Linux 驱动成熟度的三方对比对工作站与边缘推理选型有参考价值：驱动栈差距往往比峰值算力更先决定可用性。引用具体帧数前应回原文看测试项目与功耗口径。

⑨ **Chiplet GPU 上 LLM 服务的四类架构根因与优化：MI300X 原型吞吐最高 5.08 倍、尾延迟降 16.3 倍（论文，12 月 28 日）**
链接🔗 https://semiengineering.com/improving-llm-serving-performance-on-chiplet-based-gpus-uw-madison-uc-davis/
🎯 概要：威斯康星大学麦迪逊分校与加州大学戴维斯分校论文系统刻画 chiplet GPU 在计算与通信并发下的四类根因——跨 die 同步、共享 I/O 争用、物理链路不对称、die 级隔离不足；提出按物理数据通路选传输、硬件感知队列与同步管理、拓扑感知放置与 die 级分区三条准则。在 8 卡 MI300X 服务器上以 vLLM 构建 chiplet 感知服务系统，评估 30B–671B 四个模型的预填-解码分离服务，宣称吞吐最高为共置服务的 5.08 倍、尾延迟低 16.3 倍，并消除张量并行下的运行时崩溃（论文口径）。
💡 点评：这条对 AMD 路线的含义是双面的：chiplet 带来的成本/良率收益要靠服务软件把跨 die 代价吃回去，而论文证明软件层有数倍空间——同时也说明默认共置部署离硬件上限很远。做 MI300/MI400 系统评估时，放置与分区策略应列为与芯片规格同级的变量。

⑩ **Duet：让计算受限的 FC 层与内存受限的注意力在同一阵列上互补（论文，12 月 28 日）**
链接🔗 https://semiengineering.com/balancing-compute-and-memory-demands-for-efficient-llm-decoding-duke-meta/
🎯 概要：杜克大学与 Meta 的 Duet 指出，解码阶段中共享权重的全连接层随批大小增大变计算受限，而每请求私有的 KV 注意力始终内存受限；顺序执行时两者各闲置对方需要的资源，现有把两类算子分到专用器件的做法又无法跨器件共享、须按各自峰值配给。Duet 以软硬协同在单一阵列上同时服务两类算子（摘要未给出量化收益）。
💡 点评：这是解码硬件设计的一个清晰问题定义：批处理把两种瓶颈推向相反方向，静态分区必然浪费。它与存算一体、近存计算是同一问题族的不同解法；没有量化结果前，只宜当架构方向信号。

⑪ **VG-HBM：可变粒度 HBM 接口兼顾权重顺序传输与 KV 稀疏访问（论文，12 月 28 日）**
链接🔗 https://semiengineering.com/variable-granularity-hbm-for-more-efficient-llm-decoding-snu/
🎯 概要：首尔大学提出 VG-HBM：LLM 访问模式异质——权重是大块顺序传输，稀疏注意力下 KV 是可变稀疏访问；固定细粒度接口（如传统 HBM）在大块传输时命令/地址开销高，粗粒度行级系统（如 RoMe）则在局部性变差时过度取数耗能。VG-HBM 把列级选择性与紧凑的行级命令抽象结合，试图打破这一权衡（摘要未给出量化收益）。
💡 点评：内存接口粒度正成为 HBM 之后的又一设计轴：带宽数字相同，命令开销与过度取数决定有效带宽。它与本期③章的 sHBM、东京大学立式 DRAM 一起，说明「内存形态」竞争已从容量/带宽扩展到接口语义。

⑫ **Congatec Wildcat Lake Pico-ITX 板：Core 3 304 至 Core 7 350、板载最高 48GB LPDDR5X（厂商产品经媒体报道，12 月 28 日）**
链接🔗 https://www.cnx-software.com/2026/12/28/congatec-conga-pc300-a-pico-itx-wildcat-lake-sbc-for-industrial-automation-hmi-and-edge-computing/
🎯 概要：Congatec 推出 conga-PC300 Pico-ITX 单板机，搭载 Intel Wildcat Lake 处理器（5 核 Core 3 304 至 6 核 Core 7 350），板载最高 48GB LPDDR5X 与最高 1TB UFS 3.1，双 2.5GbE，面向工业自动化、HMI 与边缘计算。
💡 点评：Wildcat Lake 是 Intel 18A 客户端/边缘一层的落地形态，规格本身不新；值得记的是 LPDDR5X 板载化与高内存容量下放到小板型——边缘推理对内存容量/带宽的要求正在改写低功耗平台的默认配置。

## 三、🖥️ 平台、存储与互联

⑬ **SK hynix 3D 堆叠 DRAM 定名 sHBM，据报 2027 年出样、目标 7 万以上数据通道（媒体报道引业界消息，12 月 28–29 日，补充核查）**
链接🔗 https://finance.biggo.com/news/346ebe6f-8135-4b53-9501-f47302d6d047
🎯 概要：韩媒引业界消息称 SK hynix 已将 3D 堆叠 DRAM 定名 sHBM，计划 2027 年推出样品，已为清州 P&T6 封装厂订购/安装验证设备；该技术把 DRAM 直接堆在 GPU 等计算芯片上方，业界目标为 7 万以上数据 I/O 通道（对比 HBM4 单栈 2048 通道），商业化预计在 2030 年前后。三星（zHBM）与美光（vHBM）亦在同一赛道。SK hynix 未官方确认时间表，层数、容量、带宽、良率均未披露。
💡 点评：从「HBM 贴在旁边」到「DRAM 堆在上面」，互联密度提升一个数量级以上，但散热与良率是硬约束，2027 年样品到 2030 年商用之间隔着客户验证。规划含义：2030 年前 HBM 仍是主线，sHBM 类技术决定的是再下一代加速器的内存拓扑与封装控制权归属。

⑭ **东京大学立式 DRAM：48 颗裸片竖立、无 TSV 目标单栈 84GB / 3.1TB/s、能耗不到一半（研究报道，12 月 29 日）**
链接🔗 https://www.tomshardware.com/pc-components/dram/researchers-stand-48-dram-dies-on-edge-aim-to-put-336gb-of-memory-directly-atop-a-gpu-rivals-hbm4e-without-tsvs-targets-84gb-and-3-1-tb-s-per-stack-at-less-than-half-the-energy
🎯 概要：东京大学研究者演示把 48 颗 DRAM 裸片竖立堆叠、无需硅通孔（TSV）的内存方案，目标在 GPU 上方直接放 336GB 内存，单栈目标 84GB、3.1TB/s，能耗不到 HBM4E 的一半（研究目标口径，非量产规格）。
💡 点评：与⑬同属「内存上移」路线，但走的是避开 TSV 成本的学术路径。两条同日出现说明 3D DRAM 已从单家厂商话题变成多路径竞赛；比较时要分清厂商样品时间表与实验室目标，两者证据等级不同。

⑮ **SemiAnalysis InferenceX 12 月 28 日更新：MiniMax M4 官方预览上线 GB300 AgentX（机构实测平台，12 月 28 日，SemiAnalysis 官网补充核查）**
链接🔗 https://inferencex.semianalysis.com/news
🎯 概要：InferenceX 新闻页显示 12 月 28 日 MiniMax M4 官方预览在 AgentX 上线，SGLang 与 vLLM 两种引擎在 GB300 上的结果均已进入仪表盘；此前 12 月 25 日更新为 Rubin SM107 微基准（跨 die 延迟 400 周期等，已于 12 月 27 日报告）。
💡 点评：InferenceX 的价值在同硬件、同工作负载下引擎与模型的横向可比性；新模型预览数据适合看相对位置，不适合直接当采购口径——预览结果在验证完成前可能变动，引用时须注明。

⑯ **MacDermid Alpha 把 SiC、GaN 封装材料带到印度，瞄准电动车、数据中心与可再生能源（厂商动态经媒体报道，12 月 28 日）**
链接🔗 https://www.eetimes.com/macdermid-alpha-brings-sic-gan-packaging-materials-to-india/
🎯 概要：MacDermid Alpha 在班加罗尔设应用实验室并推进本地化，面向电动车、数据中心与可再生能源对 SiC、GaN 功率器件封装材料的需求。
💡 点评：数据中心功率密度上升使功率半导体封装材料成为平台级约束的一环；材料厂商向印度布局是封装产能地理分散的又一信号，与先进封装产能仍高度集中的格局形成对照。

## 四、📊 趋势洞察

**一、智能体把 CPU 从配角推回出货量主线。** 本期②的 SemiAnalysis 预测（2027 年 CPU 增速与 GPU 同量级、2028 年加速器下行期 CPU 仍增长）与昨日智能体 CPU 机器时间占比实测预告是同一逻辑的两面：负载结构（工具调用、沙箱、编排）决定 CPU 总量，单核性能与内存带宽决定份额。对下一代 CPU 规划，这意味着需求模型应以「每智能体会话的 CPU 秒数 × 会话量」为锚，而不是沿用 CPU:GPU 固定配比的旧假设。

**二、国产算力进入超节点叙事期，证据等级仍停在发布会。** ①摩尔线程把 S6000、C256、十万卡集群一次摆齐，系统级对标口径（106% 吞吐）已与国际厂商同构；但同日文件披露无销售收入、十万卡未经商业验证，制程与显存来源未披露。判断国产供给何时能进入真实规划，看三个可验证节点：首批订单与交付、第三方可复现的训练/推理实测、显存与封装的供应链披露——在此之前，超节点数字只能当路线图信号。

**三、内存形态竞争三线并进：HBM 扩产、3D 堆叠、接口粒度。** ⑬sHBM 定名出样、⑭立式 DRAM 学术路径、⑪VG-HBM 接口粒度，三条同日出现且分属厂商、高校、接口架构三个层面。共同指向是：2030 年前后的加速器差异将更多来自内存拓扑（贴旁边 vs 堆上面）与有效带宽（命令开销、过度取数），而非峰值带宽标称值。CPU 侧的对应问题是内存通道数与每核带宽——智能体负载的 KV 与上下文搬运会把这一指标推到与核数同等重要。

**四、供给约束从芯片扩散到「无聊部件」与商业模式。** ⑦运动控制部件 12 个月交期、④同价不等于同条件、③NVIDIA 或推服务器租赁、⑤灰色通道三倍溢价，四条拼出同一图景：稀缺的不只是先进制程与 HBM，还有设备基础部件、配额与交付时点，以及「拥有算力」本身的权利结构。做 2027 年供给推演时，价格、配额、交期、所有权四件事要分开建模，混为一谈会系统性低估约束。

---

📡 信源状态：采集器 24/24 源成功，共 60 条；SemiAnalysis 免费 feed 本期 0 条，已按要求 web-check 其官网（Weekly 年终特辑与 InferenceX 12 月 28 日更新，见②⑮）。webcheck 源补充核查：Intel Newsroom、AMD/ROCm、Google Cloud、HPCwire、MLCommons、Hot Chips 均已查，时间窗内无可确认日期的官方新条目入选——其中 AMD/HPE Helios 与 Helion 智能体机架为 12 月 2 日官方发布（搜索结果以更新时间戳冒充新文，已剔除），MLPerf Inference v6.1 为 9 月轮次（12 月 29 日的二次分析文章未采用），Hot Chips 相关为 8 月会议的二次整理。Tom's Hardware、Semiconductor Engineering 各入选 3 条，为单源上限。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-chip-news/2026-12-30_daily-chip-news_国产超节点.md（仓库归档由 08:15 归档任务统一上传）
