# 🎯 每日芯片速递-20261231-智能体配比

## 一、🔥 芯片热点

① **Intel：智能体数据中心或需 2 颗 CPU 配 1 颗 GPU，以色列实验室亮出 Diamond Rapids 样品与在研推理 GPU（厂商表态经媒体报道，12 月 30 日，补充核查）**
链接🔗 https://www.calcalistech.com/ctechnews/article/b1icq00mg7x
🎯 概要：Intel 高管 Karin Eibschitz Segal 在 Calcalist Forecasts 会议上称，训练型系统 CPU:GPU 约 1:8，而以运行智能体为主的基础设施最高可达 2:1；同场展示了下一代 Xeon「Diamond Rapids」开发样品（计算单元在以色列开发），并称一款面向推理与智能体持续运行的 Intel GPU 正在以色列实验室开发，产品名、规格与时间表未披露。报道同时指出，该配比为 Intel 的示意性估算、非行业基准，且 Intel 本身是 Xeon 需求上升的直接受益方。
💡 点评：配比口径从 4 月的 1:4、11 月的约 1:1 一路升到 2:1，方向与 SemiAnalysis 的智能体 CPU 判断一致，但数字是厂商叙事而非实测——真正的验证点是云厂商的 CPU-only 节点采购量与单任务 CPU 时间占比，而不是发布会比例。

② **微软 Azure HDv2 节点实物：EPYC 9006「Venice」SP7、每插槽 16 通道 DDR5，展牌称「500+ 核」（第三方上手，12 月 30 日）**
链接🔗 https://www.servethehome.com/microsoft-azure-hdv2-hardware-amd-epyc-9006-venice-node/
🎯 概要：ServeTheHome 补发 SC26 现场照片：Azure HDv2 为风冷、母线供电的双路 EPYC 9006 节点，SP7 插槽每路 16 通道 DDR5，插槽间 XGMI 部分走线缆、PCIe 与 E1.S 全部前置出线。微软展牌写「500+ cores」，作者猜测实为每节点 500+ 核或每插槽 500+ 线程，口径未确认。
💡 点评：云厂商自研主板把 Venice 放进通用计算节点，说明 EPYC 9006 的落点不止 Helios 机架；但「500+」在确认是核还是线程之前不能用于竞品对比，16 通道内存的每核带宽才是这台机器真正的约束变量。

③ **Broadcom 下一代 3.5D XPU 功耗破 3000W：6000mm² 堆叠硅、12 颗 HBM，Frore 定制 LiquidJet 冷板（厂商宣称经媒体报道，12 月 30 日）**
链接🔗 https://www.tomshardware.com/pc-components/liquid-cooling/broadcoms-upcoming-ai-chip-packages-to-consume-3-000w-ai-xpus-pack-6-000-mm2-of-stacked-silicon-and-12-hbm-stacks-frores-multistage-liquidjet-coldplates-step-in-to-cool-extreme-hotspots
🎯 概要：Frore Systems 称已为 Broadcom 下一代 3.5D XDSiP AI XPU 定制直触芯片冷板：封装功耗 >3000W，计算裸片热点热流密度 >400W/cm²、HBM >100W/cm²；平台基于 CoWoS-L 加面对面混合键合，单封装最高约 6000mm² 硅、12 颗 HBM 堆栈。Frore 宣称冷板热阻 0.0079°C/W、最高可提升 25% tokens/W，但后者非在 Broadcom 芯片上实测；芯片名、客户与出货时间均未披露。
💡 点评：3000W 单封装意味着 72 卡机架仅加速器就 >216kW，散热与供电先于算力成为交付门槛；25% 是冷板厂商的通用宣称，规划时应按「未验证」处理，看流量、压降与进水温度等设施侧参数何时公开。

④ **芯动科技 DRAM-on-Logic 宣称已出货：带宽 32TB/s 相当于 16 颗 HBM4，客户与用途保密（厂商宣称经媒体报道，12 月 30 日）**
链接🔗 https://www.tomshardware.com/pc-components/dram/chinas-innosilicon-demos-shipping-dram-on-logic-chip-with-32-tb-s-of-bandwidth-matches-16-stacks-of-hbm4-mystery-client-and-application-kept-under-wraps
🎯 概要：芯动科技（Innosilicon）在台积电慕尼黑 OIP 生态研讨会上展示大型 DRAM-on-Logic 处理器，称是「实际产品、非技术演示」，内存带宽最高 32TB/s（约等于 16 颗 8GT/s 的 HBM4 堆栈）；客户、制程、内存配置与应用均未披露，报道甚至提醒该数字不排除笔误（3.2TB/s 已足够可观）。同类方案中 GUC 宣称其 DoL 延迟约 30ns、0.5pJ/bit，对比 HBM4 的 200ns、3pJ/bit（均为厂商口径）。
💡 点评：把 DRAM 直接键合到逻辑裸片上是绕开 CoWoS 面积与 HBM 配额的另一条路，但温度上限（JEDEC DDR5 85°C / HBM4 95°C）与已知良品测试是硬约束；在客户与功耗公开前，32TB/s 只能记为未验证宣称。

⑤ **SemiAnalysis InferenceX 12 月 29 日更新：TokenSpeed 在 MI355X 上跑 GLM-5.4 达每 GPU 17.1K tok/s、226 tok/s/用户（机构实测平台，12 月 29 日，官网补充核查）**
链接🔗 https://inferencex.semianalysis.com/news
🎯 概要：InferenceX 新闻页显示，12 月 29 日 TokenSpeed 在 AgentX 基准上刷新 MI355X 的 GLM-5.4 成绩：48 并发请求下每 GPU 总吞吐 17.1K tok/s，P90 每用户 226 tok/s。此前一天该平台上线了 MiniMax M4 在 GB300 上的官方预览（已在昨日报告）。
💡 点评：MI355X 的竞争力越来越多来自推理软件栈而非裸规格；引用这类数字时必须带并发与每用户速度两个坐标，单看总吞吐会高估可用性能。

⑥ **摩尔线程 S180 早期光追实测：96GB 显存、纸面 57.6 TFLOPS，3DMark Speed Way 3461 分约等于 RTX 5060（早期演示实测经媒体报道，12 月 30 日）**
链接🔗 https://www.tomshardware.com/pc-components/gpus/early-moore-threads-s180-rt-performance-falls-short-of-its-paper-potential-new-chinese-flagship-card-trades-blows-with-the-rtx-5060-in-ray-traced-3dmark-speed-way-test
🎯 概要：S180（双芯粒、96GB 显存、768-bit 位宽、920GB/s 带宽，厂商口径 FP32 57.6 TFLOPS）在开发者大会演示机上的 Speed Way 成绩为 3461 分，接近 RTX 5060 的约 3539 分、约为 RTX 5080 的 37%；驱动版本与整机配置未披露，售价与上市时间未公布。
💡 点评：纸面算力与光追实测的落差主要暴露驱动与光追单元成熟度，而非显存规格；96GB 的价值在本地大模型装载，与游戏帧率是两本账，不能互相替代验证。

## 二、🏗️ 架构与竞品分析

⑦ **LastKV：只保留最后一层 KV 跨层共享，宣称全局 KV 缩小 10 倍、Qwen4 版质量保留 >95%（作者发布，12 月 30 日新版）**
链接🔗 https://zefancai.com/en/blog/lastkv/
🎯 概要：威斯康星大学与 Adobe 的 LastKV 把已完成 chunk 的历史只保留最后一层 KV 并供所有层共享，缓存由随层数倍增降向 1/L。12 月 30 日发布的 LastKV-Qwen4-Preview 基于 Qwen4-35B-A3B，以 <0.1% 预训练算力把 10 个全局 KV 层压到 1 层，全局 KV 由 20.0 降至 2.0 KiB/token（BF16，作者口径），宣称长上下文/编码/智能体/VLM 质量保留 >95%，单 H100 256K 下并发编码智能体 6→32。需注意：早期「10 倍」头条基线是最耗缓存的 MHA 模型，生产常用的 GQA 下收益较小，且存量模型需适配训练。
💡 点评：这是用模型结构换内存容量的典型交易——对智能体长上下文的并发数直接利好，但质量损失分布与适配成本决定它能否进生产；看第三方复现而非作者自测。

⑧ **AMD ROCm JAX-AITER MXFP4 专家训练：64 颗 MI355X 上吞吐 1.54–1.80 倍于 BF16，同等步数 loss 高 0.7–1.4%（厂商实测，12 月 29 日，补充核查）**
链接🔗 https://rocm.blogs.amd.com/software-tools-optimization/jax-aiter-mxfp4-moe-deepseek-v3/README.html
🎯 概要：AMD 官方博客给出受控对照：8 节点 × 8 MI355X、仅把路由专家换成 MXFP4 路径（其余设置不变），DeepSeek-V3 671B、Qwen3.5-397B-A17B、GPT-OSS-120B 在真实文本 batch 4/GPU 下吞吐分别为 BF16 基线的 1.80、1.54、1.69 倍；750–1000 步后 loss 高 0.7–1.4%，但到达同一 loss 的时间 BF16 需 1.32–1.75 倍。
💡 点评：这是少见的「只换一个变量」的厂商对照，口径可信度高于发布会数字；MXFP4 同时省 GEMM 与专家权重搬运字节，正是 MoE 训练的两处主要开销，机制上自洽。

⑨ **Phoronix 年终横评：开源 Nouveau+NVK 约为 NVIDIA 官方驱动性能的 60%（第三方实测，12 月 30 日）**
链接🔗 https://www.phoronix.com/review/nvidia-nouveau-eoy2026
🎯 概要：Phoronix 在 RTX 4080 与 RTX 5080 上对比上游 Nouveau 内核驱动 + Mesa NVK（Linux 7.4 / Mesa 26.3.2）与 NVIDIA R620 官方驱动，开源栈整体约为官方的 60%；新一代 Nova Rust 内核驱动仍在 bring-up、尚不可用。
💡 点评：60% 是图形负载口径，不代表 CUDA/计算生态；它量化的其实是「无官方驱动时硬件能兑现多少」，对国产 GPU 的软件成熟度评估同样是个参照系。

⑩ **CMACS：用微架构建模检测缓存侧信道泄漏（论文，12 月 28 日）**
链接🔗 https://semiengineering.com/detecting-cache-side-channel-leakage-through-microarchitectural-modeling-ucla/
🎯 概要：UCLA 的 CMACS 框架把缓存侧信道分析建立在微架构模型之上，用于系统性检测泄漏路径，而非逐个攻击逐个打补丁。
💡 点评：智能体沙箱把多租户隔离压到 CPU 上，缓存侧信道从学术问题变成产品规格问题；这类建模工具的价值在设计期就能量化泄漏面。

⑪ **GlobalFoundries FDX Fusion 进北美：无 EUV 的 7nm 级 FD-SOI，2028 年德累斯顿量产（媒体深度，12 月 30 日）**
链接🔗 https://www.eetimes.com/can-globalfoundries-take-european-developed-fdx-to-north-america/
🎯 概要：EE Times 报道 FDX Fusion 计划 2028 年在德累斯顿制造，宣称无 EUV 实现 7nm 级数字性能，并集成 RF、模拟/混合信号、嵌入式非易失存储与存内计算；GF 称已与美国客户洽谈但不具名。受访学者认为北美首批市场更可能是航天国防、卫星通信与数据中心光 I/O，而非物理 AI 本身，并提醒纯数字团队从 FinFET 迁移的阻力「巨大」。
💡 点评：FD-SOI 的卖点是体偏置运行时调功耗与功能集成，不是密度；把它与先进逻辑节点对位比较是错位竞争，真正的看点是光 I/O 与国防等利基的订单。

⑫ **映泰 Wildcat Lake 薄型 Mini-ITX 工业板：Core 3 304 五核至 Core 7 360 六核（厂商产品经媒体报道，12 月 28 日）**
链接🔗 https://www.cnx-software.com/2026/12/28/biostar-biwcl-iht-an-industrial-grade-wildcat-lake-thin-mini-itx-motherboard-with-dual-2-5gbe-six-com-ports/
🎯 概要：BIOSTAR BIWCL-IHT 工业级薄型 Mini-ITX 主板搭载 Intel Wildcat Lake 平台，提供双 2.5GbE 与六个 COM 口，处理器从入门 Core 3 304（五核）到 Core 7 360（六核）。
💡 点评：Wildcat Lake 在工业板上的铺货节奏是观察 Intel 低功耗核出货的窗口；对算力规划的意义有限，主要作产品线完整度信号。

## 三、🖥️ 平台、存储与互联

⑬ **Lambda 部署 NVIDIA Quantum-X CPO 交换机：实测延迟小规模降 3.8%、大集群降 10.1%（用户实测经媒体报道，12 月 30 日）**
链接🔗 https://www.theregister.com/networks/2026/12/30/less-power-less-complexity-less-latency-lambda-sings-praise-for-cpo-switching/5318365
🎯 概要：The Register 报道 Lambda 已在数据中心部署 NVIDIA Quantum-X 共封装光学交换机：单个 800Gbps 可插拔光模块功耗最高约 30W，115.2Tbps 交换机的光模块合计约 4.3kW；NVIDIA 宣称 CPO 能效最高为可插拔方案的 3.5 倍（厂商口径）。Lambda 称部署组件更少、上线更快，早期测试延迟在小规模降 3.8%、集群放大后降 10.1%；代价是单个光引擎故障的爆炸半径远大于一个可插拔端口，长期可靠性尚未经生产验证。
💡 点评：这是 CPO 从路线图进入真实 neocloud 运维的首批一手反馈，延迟收益随规模放大值得注意；但 MTBF 仍是宣称，故障域与备件策略才是规模化部署的决定项。

⑭ **混合键合的铜晶粒互混量化：低温预算下界面质量的图像计量（论文，12 月 28 日）**
链接🔗 https://semiengineering.com/quantifying-copper-grain-intermixing-for-hybrid-bonding-using-image-based-metrology-lam-research/
🎯 概要：Lam Research 的论文用图像计量量化 Cu–Cu 混合键合在降低热预算时的晶粒互混程度——键合界面质量直接决定 3D 堆叠的电学与机械可靠性。
💡 点评：当封装从 2.5D 走向 3D/3.5D（见③④），键合良率就是产能；这类计量工作是先进封装扩产的隐形前置条件。

⑮ **Semiconductor Engineering 年度专题总览：2026 年的突破、瓶颈与带进 2027 年的开放问题（媒体综述，12 月 30 日）**
链接🔗 https://semiengineering.com/what-2026s-special-reports-say-about-where-chips-are-headed/
🎯 概要：该刊把全年专题按制程、Chiplet 与先进封装、内存、光子与光互联、设计验证与安全、AI 数据中心架构、功耗热管理、测试与可靠性等归档，核心判断是 AI 把设计、验证、制造与测试的极限同时拉满，性能/瓦与 Tb/s 成为新指标，芯片-系统-封装协同设计成为默认抽象层。
💡 点评：作为年终索引的价值在于看瓶颈排序：先进封装、HBM 测试、CPO、1kW 级测试与热管理反复出现，与本期③⑬⑭的单点新闻互相印证。

## 四、📊 趋势洞察

**一、CPU:GPU 配比之争进入「各说各话」阶段，需要统一口径。** 本期 Intel 给出 2:1（①），与 SemiAnalysis 的智能体 CPU 出货判断同向，但两者一个是厂商示意估算、一个是机构预测，都不是部署实测。Azure HDv2 这类 CPU-only 节点的实际采购（②）与单任务 CPU 时间占比，才是能证伪配比叙事的数据；在此之前，配比数字应标注来源与利益关系使用。

**二、封装功耗与内存形态在同时改写平台约束。** 3000W 单封装（③）把冷板、供电与机架功率推到设计前台；DRAM-on-Logic（④）与混合键合计量（⑭）则从另一侧试图绕开 HBM 配额与 CoWoS 面积。两条线共同说明：2027 年算力交付的瓶颈排序里，热、键合良率与内存形态与逻辑裸片本身同级。

**三、软件与模型结构正在以「倍数」为单位回收硬件差距。** ROCm MXFP4 的受控对照（⑧）、InferenceX 上的 MI355X 新高（⑤）、LastKV 用结构换 KV 容量（⑦）、开源驱动只有官方 60%（⑨）——四个数字方向不同，但都说明同一件事：同一块硅的可用性能由软件栈与模型结构决定，竞品对比若不带软件版本与负载口径，结论基本不可用。

**四、国产 GPU 的验证从发布会宣称转向可复现的第三方数字。** S180 的早期光追成绩（⑥）与昨日 S6000 的集群宣称形成对照：前者是小而可核查的实测，后者是大而未验证的目标。后续跟踪应优先收录带驱动版本、整机配置与价格的实测，宣称类数字降权处理。

## 📡 信源状态
采集器 24/24 源成功，共 66 条；SemiAnalysis 免费 feed 本期 0 条，已 web-check 其官网（InferenceX 12 月 29 日更新见⑤，Weekly 年终特辑已在昨日报告）。webcheck 源补充核查：Intel（见①）、AMD/ROCm（见⑧）、Google Cloud、HPCwire、MLCommons、Hot Chips 均已查，后四者时间窗内无可确认日期的官方新条目入选。特别剔除两条被低质量站点以 12 月 30 日日期翻炒的旧闻：Arm AGI CPU 实为 2026 年 3 月 24 日发布、AMD 向 Anthropic 供应 2GW MI450 实为 2026 年 7 月 22 日协议，均未入选。Tom's Hardware、Semiconductor Engineering 各入选 3 条，为单源上限；与近三日报告重复的条目（马斯克折扣表态、运动控制交期、Chiplet GPU/Duet/VG-HBM 论文等）已剔除。本期实际入选 15 条。

📝 *仅供参考，不构成投资建议*
