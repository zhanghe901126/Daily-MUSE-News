# 🖥️ 每日RISC-V速递-20261225-主线与异构

> 本期实际入选 9 条，低于 Top 12–15 目标，不凑数。采集器 28/28 源成功、去重后 6 条；补充核查厂商官网、中文源与 SemiAnalysis 后新增香山 NEMU JIT、Linux 7.5 RVA23 hwprobe 合入、进迭时空 AI 软件栈开源等。圣诞假期大算力硅片发布继续静默，GPT-Ada 为此前已报事件的二次报道，不重复入选。

## 一、🔥 芯片与产品热点

① **Linux 7.5 SoC 树合入：Tenstorrent Atlantis（8×Ascalon）、MIPS Boston、CVA6 平台进入主线**
链接🔗 https://www.phoronix.com/news/Linux-7.5-SoC
🎯 概要：12 月 23 日 Phoronix 报道，Linux 7.5 合入规模比 7.4 周期大约 50% 的 SoC 更新，RISC-V 侧新增 Tenstorrent Atlantis SoC 平台（八颗高端 Ascalon 核）、面向 P8700 RISC-V 核的 MIPS Boston FPGA 开发板、OpenHW Group 的 CVA6 FPGA 实现的设备树支持；同期删除约 54k 行旧 ARM32 板级代码。
💡 点评：证据等级——媒体报道+主线合入事实。Atlantis 的 DT 此前已在 Tenstorrent 树中排队（8×RVA23 Ascalon-XG、内部 bring-up 板），本次是正式进主线的节点，意义在软件可移植性而非性能披露；无频率、带宽与实测，不作产品竞争力结论。MIPS Boston 与 CVA6 同批入树，说明 FPGA 参考平台正成为 RISC-V 核厂商的默认主线入口。

② **进迭时空宣布开源 K3 AI 软件栈：SpacemiT-EP、SpineKernel 与 Agent 优化工作流**
链接🔗 https://forum.banana-pi.org/t/spacemits-ai-software-stack-is-opening-up-from-inference-to-kernels/28904
🎯 概要：12 月 24 日进迭时空在 Banana Pi 论坛发帖，称其 AI 软件栈正在打开：开源 SpacemiT-EP、SpineKernel，以及团队用于在 K3 上分析、优化与验证 AI 软件的 Agent 工作流。帖文正文较短，未披露仓库地址、许可证与性能数据（链接列表在抓取中未展开）。
💡 点评：证据等级——厂商论坛公告，细节未核实，只作线索。方向值得记：从推理框架（EP）下沉到 kernel 层（SpineKernel）再到优化方法本身（Agent 工作流）三层同时开源，若仓库与许可证落地，对 K3/IME 生态的第三方可复现性是实质增量；在此之前不引用任何性能数字。

③ **西班牙 SETT：微电子设计支柱以 RISC-V 为中心，光子+封装为另两支柱**
链接🔗 https://www.eetimes.com/spains-tech-investment-chief-outlines-a-photonics-strategy/
🎯 概要：12 月 24 日 EE Times 报道，西班牙科技转型协会（SETT）总干事 Javier Ponce 在 CHIPNATION 2026 闭幕发言中提出设计、光子、封装三支柱：设计侧依托欧洲虚拟设计平台、压低中小企业成本，明确以 RISC-V 技术为中心；光子依托 PIXEurope 试点线，封装承认落后、需靠 2.5D/3D 异构集成补齐；瓦伦西亚原型/工业设施约六个月内运行，巴塞罗那 2028 年、马拉加 2028 年底至 2029 年初。
💡 点评：证据等级——政府官员公开表态经媒体报道，无项目清单与资金数字。RISC-V 在欧洲的定位再次被官方表述为「低成本设计入口」而非高性能主战场，这与大算力口径有距离；价值在治理信号——公共采购被点名为原型转市场的工具，后续只认采购与流片项目落地。

## 二、🏗️ 体系架构与微架构

④ **香山 NEMU 合入 x86-64 基本块 JIT：SPEC 负载模拟速度 1.62–4.12 倍**
链接🔗 https://kubuds.io/ch/risc-v/daily/2026/1224.html
🎯 概要：12 月 23 日 OpenXiangShan/NEMU 合并 PR #1344，新增独立的 x86-64 RISC-V 基本块 JIT 引擎（src/engine/jit/，CONFIG_RISCV_JIT 控制、默认关闭，可在 fastref 配置启用，NEMU_JIT 环境变量开关）。PR 给出同机 A/B：DUT 模式 429.mcf 140.0→563.0 MIPS（4.02 倍）、470.lbm 65.3→269.0（4.12 倍）、854.graph500_s 173.4→525.6（3.03 倍）、710.omnetpp_r 86.7→140.5（1.62 倍）；FASTREF 模式四项分别为 5.10/4.13/3.80/2.01 倍；五个 SPEC 负载 stdout SHA-256 与 origin/master 逐位一致，CI 新增 JIT 构建与差分测试。
💡 点评：证据等级——开源 PR 自测数据（模拟器吞吐，非硅性能），经第三方日报转述、原始 PR 可查。NEMU 是香山的黄金参考模型与 checkpoint 生产者，JIT 把功能模拟速度抬升数倍，直接缩短昆明湖迭代的 difftest 与 SimPoint 采样周期；收益随负载的分支/访存形态分化（omnetpp 仅 1.62 倍）也提醒：JIT 解决的是基本块执行，不解决访存建模。

⑤ **Linux 7.5 合入 RISC-V 更新：RVA23U64 一次查询、hwprobe 只报用户态可用扩展**
链接🔗 https://kerneltests.org/changes/1761199
🎯 概要：12 月 23 日 Linus 合入 riscv-for-linus-7.5-mw1（38 个提交）：新增性能监控计数器从 M 态固件向 Linux 的委托支持；Svpbmt 或 THeadMae 存在时支持可预取 PCIe BAR 的 write-combining mmap；hwprobe 改为只报告用户态可用的 ISA 扩展（SiFive 向量、XTheadVector、Supm、Zicfilp/Zicfiss、Zicbom/Zicboz、FP 扩展均按可用性报告）；/proc/cpuinfo 与 hwprobe 新增 RVA23 报告与 rva23u64 base behavior，用户态可一次查询 RVA23U64 符合性；移除 CONFIG_RISCV_ISA_V_DEFAULT_ENABLE 为向量报告清理做准备；arch_local_irq_restore 减少冗余 CSR 写，部分核部分负载约快 4%。
💡 点评：证据等级——主线合入记录（原始合并说明）。这是 profile 治理的硬收口：过去用户态要逐扩展拼凑判断 RVA23，现在内核给出权威 base 结论，且「报告=可用」消除了固件/内核禁用扩展仍被宣称的歧义——对发行版基线、JIT 与 oneDNN 类库的运行时分发都是前置条件。4% 为合并说明中的负载相关数字，非普适收益。

⑥ **EvoFFT：NSGA-II 驱动混合精度 FFT 架构探索，256 点 Pareto 核集成进 RISC-V SoC**
链接🔗 https://arxiv.org/abs/2612.38323v1
🎯 概要：12 月 23 日 arXiv 预印本（cs.AR）提出 EvoFFT：用 NSGA-II 多目标进化算法自动探索混合精度 FFT 处理器的精度、功耗、面积与时延权衡；闭环管线含参数化硬件模板编译器、Icarus Verilog 仿真做 SQNR 评估、Yosys+OpenROAD 与 Xilinx Vivado 双综合链提取面积/功耗/时序；模板在 FP4（E2M1）与 FP8（E4M3）之间做多级精度缩放，作者称将一颗 256 点 Pareto 最优核集成进 RISC-V SoC 验证。
💡 点评：证据等级——预印本、仿真+综合评估，无硅实测，摘要未给具体面积/功耗/SQNR 数字。属 DSP 子主题：FFT 是 NP/DSP 控制面核的典型常驻负载，逐级混合精度（而非全程单一格式）是合理的面积-精度取舍；但没有数字就无法与 RVV 软件 FFT 或专用 DSP 核比较，已记入周度候选待全文核查。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑦ **异构 AI-HPC 模型保真度论文：同代异构优势从简化模型 34% 缩到完整模型 1.3%**
链接🔗 https://arxiv.org/abs/2612.39325v1
🎯 概要：12 月 23 日 arXiv 预印本（cs.AR/cs.DC）构建约束感知解析评估器，覆盖 GPU、SRAM 数据流处理器、晶圆级引擎与 RISC-V 加速器的异构组合，计入厂商 scale-up 互联限制、分区传输成本、服务阶段资源共享、时延目标，并以已发表实测校准晶圆级 decode。结果：等功耗下最佳异构配置的同代优势从简化评估的 34% 降至完整模型的 1.3%；此前报告的 1.93 倍降至 1.70 倍，低于同构 B200 平台的 1.72 倍；FP64 求解器+晶圆级代理对耦合 AI+HPC 负载有 1.5–2.8 倍，GPU prefill+晶圆级 decode 对 LLM 服务仅 1–4%；训练与 FP64 密集核仍以同构最优；118 次 LLM agent 运行中强规划器在 <50 次评估内找到距同构最优 1% 内的配置。
💡 点评：证据等级——预印本解析建模（校准于已发表数据），非实测。方法论价值高于结论本身：互联限制与传输成本一旦入模，异构的账面优势大多蒸发——这正是评估 RISC-V 做 AI 底盘/控制面时必须过的显著性过滤（机制、净收益、普适性）。1.3% 与 34% 的差距应作为今后一切「异构 X 倍」宣称的默认折扣提醒。已记入周度候选。

⑧ **对照：TI AM67A 的 C7x DSP 获开源 NPU 驱动 Thames，Mesa+内核+固件全开源**
链接🔗 https://www.cnx-software.com/2026/12/24/beagley-ai-ti-am67a-sbc-gains-thames-open-source-npu-driver/
🎯 概要：12 月 24 日 CNX Software 报道，Tomeu Vizoso 的 Thames 项目为 TI AM67A（2×C7x DSP 核、合计 4 TOPS，见于 BeagleY-AI）带来全开源 NPU 驱动：Mesa 用户态、Linux 内核驱动与固件，复用其此前 Rockchip/NXP/Amlogic 的驱动栈，经 LiteRT+Teflon Mesa 前端接入；首个模型 SSDLite MobileDet 单 DSP 核 15.8ms/推理（其中 9ms 在 DSP，其余在 Cortex-A53）；目前仅支持 int8 量化张量加法与卷积；DSP kernel 由 Mesa 内逆向 C7x ISA 后自研汇编器发射，未用专有编译器；三模块均未合入上游，正在推进。
💡 点评：证据等级——媒体报道+开源项目，非 RISC-V（Arm+DSP），按 DSP/NPU 对照入选。看点在软件路线：同一 Mesa/Teflon 栈横跨多家 NPU、且靠逆向 ISA 绕开专有编译器，说明加速器软件的护城河正在被通用前端侵蚀——RISC-V NPU/DSP 若不能给出同等开放的编译路径，硬件开放的优势会被软件封闭抵消。15.8ms 为单模型自测，不作跨芯片比较。

⑨ **Tenstorrent tt-metal v0.86.0-dev20261224 日更：LLK dest_acc 与类型转换变体恢复**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261224
🎯 概要：12 月 24 日 tt-metal 发布 CI 自动生成的开发版，变更含 LLK 低层 kernel 测试项：恢复共享 dest_acc 扫描中的 Float32 输入、16 位 Dest 变体，及 bfloat8_b/bfloat4_b 类型转换等小项。
💡 点评：证据等级——官方仓库开发版。无功能与性能信息，与昨日日更同级：价值仅在确认假期窗口内低层 kernel 的精度变体覆盖仍在持续收口（dest 累加精度是矩阵单元正确性的高频雷区）；不作产品解读。

## 四、📊 趋势洞察

**主线成为 RISC-V 大算力的新发布渠道。** 本期最硬的两条都不是厂商发布会，而是 Linux 7.5 合入：Atlantis/MIPS Boston/CVA6 平台进树（①）与 RVA23U64 权威报告（⑤）。平台进主线与 profile 可查询，是发行版与运行时库敢于设基线的两个前提；相比之下 ②③ 的开源公告与政策表态都还停在承诺层。假期静默期里，主线合入记录是信噪比最高的信息源。

**异构与矩阵的收益必须过完整模型这一关。** ⑦ 把异构优势从 34% 压到 1.3%，与昨日 IME 的 prefill/decode 收益差连成同一条纪律：只算计算段、不算传输与互联限制的倍数没有信息量。对 RISC-V AI 底盘的评估顺序应是先问互联与内存、再问矩阵峰值，⑧ 的 Thames 则从软件侧补了一刀——编译路径不开放，硬件开放的净收益同样要打折。

**工具链速度决定架构迭代速度。** ④ NEMU JIT 数倍模拟加速、⑥ EvoFFT 的自动 DSE、⑦ 中 agent 规划器 <50 次评估逼近最优，三条共同指向：设计空间探索与验证的吞吐正在被 JIT、进化算法与 LLM agent 同时抬升。对香山这类开源核，参考模型速度就是迭代速度；对 DSP/NP 小核，自动 DSE 可能比手工微架构更先决定竞争力。

## 📡 信源状态

采集器 28/28 源成功（SemiAnalysis、CNX Software、ServeTheHome、Phoronix、RISC-V International、arXiv、GitHub 等均正常返回），原始 95 条经时间窗与 seen 去重（移除旧闻 51、已见 38）后 6 条。webcheck 补充核查 SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（集微网/芯东西/半导体行业观察）与 SemiAnalysis：SemiAnalysis 无新的 RISC-V 专题（GPT-Ada/GDPx 为 12 月 21–22 日已报事件的二次报道）；其余厂商官网无新的大算力发布。实际入选 9 条，低于 12–15 目标，如实报数、不凑数。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-25_daily-rv-news_主线与异构.md（仓库归档由 08:15 归档任务统一上传）
