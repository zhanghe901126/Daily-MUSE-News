# 🖥️ 每日RISC-V速递-20261229-死锁与插件

> 本期实际入选 7 条，低于 Top 12–15 目标，不凑数。采集器 28/28 源成功、原始 96 条经时间窗与 seen 去重（移除旧闻 64、已见 28）后仅 4 条：Phoronix Linux 7.5 DRM 图形驱动汇总与 RISC-V 大算力无关、排除；sail-riscv 12 月 28 日周版与 12 月 21 日已报版本同为 commit 63268e3、手动去重；仅 tt-metal 日更入选。补充核查厂商官网、中文源与 SemiAnalysis 后，补入香山 TLB 死锁 issue、ROB 重构、NEMU AIA 缺陷、difftest 检查点、进迭时空 IME2 优化与香山 CoreExtPlugin。圣诞假期大算力硅片发布继续静默，本期价值在虚拟化正确性与加速器集成方式。

## 一、🔥 芯片与产品热点

① **Tenstorrent tt-metal v0.86.0-dev20261228 日更：Compute 2.0 加入调试期契约检查**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261228
🎯 概要：12 月 28 日开发版日更：LLK 与 Metalium 的 Compute 2.0 加入调试检查——算子 buffer 须与其 init 匹配、block 形式须使用相邻 tile（PR 69995 等）。证据等级：官方仓库 release 记录（开发版，无性能数字）。
💡 点评：连续日更的重心从布局原语、数值精确性延伸到「契约在调试期可检」：把 buffer/init 一致性与 tile 相邻性这类隐含约定变成显式检查，是软件栈从能跑到可维护的标志。无实测数字，不作性能结论。

## 二、🏗️ 体系架构与微架构

② **香山昆明湖 V2 TLB 两阶段翻译死锁：G-stage PTE 更新后 need_gpa 不清、后续 refill 全被丢弃**
链接🔗 https://github.com/OpenXiangShan/XiangShan/issues/7480
🎯 概要：12 月 28 日前后新增 issue（kunminghu-v2 分支，Sv39 over Sv39x4 两阶段翻译、VS-mode）：load DTLB 命中带 guest page fault 的缓存项后置 need_gpa 等待 getGpa PTW walk；若期间 G-stage PTE 被更新为有效叶（未立即 hfence.gvma），walk 返回有效翻译，但 need_gpa 的清除条件要求 hasGpf(i)，于是 need_gpa 保持为 1，load DTLB 丢弃一切普通 PTW refill，下一次 miss 无限重放、核心永久死锁。报告者附 Verilator 复现环境与波形。证据等级：开源 RTL issue + 仿真复现，非硅实测，未见修复合入；分支为 V2 而非 V3。
💡 点评：这是虚拟化路径上最危险的一类缺陷——不是算错，而是挂死，且触发条件（PTE 更新与 fence 时序竞态）在真实 hypervisor 的页表维护中完全可能出现。x86/ARM 的两阶段 TLB 对「fault 状态与 refill 通道耦合」有长期踩坑史；RISC-V 服务器核要过虚拟化关，need_gpa 这类等待状态必须有超时或无条件清除路径。已记入周度研究候选。

③ **香山 ROB 改用 lookahead 选择、提交宽度 8 降 4：SPEC CPU2006 覆盖测试性能近零变化**
链接🔗 https://github.com/OpenXiangShan/XiangShan/pull/7303
🎯 概要：12 月 27 日合入 PR #7303：ROB 的 banked dequeue 选择改为 lookahead 选择（一次读 2×CommitWidth 项），ROB 提交宽度从 8 降到 4，load queue 提交宽度仍为 8；作者理由是 banked 选择代码复杂、有轻微提交宽度损失且与其他宽度参数耦合，改后 walk 逻辑拆为独立模块、CommitWidth 与 RobCommitWidth 参数合并。SPEC CPU2006 1.0 覆盖测试性能变化近零。证据等级：开源 RTL PR + 仿真覆盖测试，非硅实测。
💡 点评：提交宽度 8→4 而性能近零，说明该配置下提交带宽不是瓶颈、瓶颈在别处（取指/执行/访存）；用可维护性换冗余宽度是合理的工程取舍，但也提示读香山参数时不能把「8 提交」当作持续吞吐宣称——宽度数字与有效 IPC 之间隔着整条流水线。

④ **香山 NEMU 新增 AIA 与 MNRET 配置缺陷：hviprio1 保留字节可写、kmh/v3 配置漏 MNRET 保留位**
链接🔗 https://github.com/OpenXiangShan/NEMU/issues/1385
🎯 概要：12 月 28 日新增 issue #1385：AIA hviprio1 的保留字节可写而非只读零；12 月 27 日 issue #1381：configs/riscv64/xs/kmh/v3/base.config 漏掉 CONFIG_RV_MNRET_PRESERVE_MNPV_MNPP=y，导致 MNRET 清除 mnstatus.MNPP/MNPV、与昆明湖 V3 行为分叉。证据等级：开源参考模型 issue，非硅实测。
💡 点评：两条都是「参考模型与 RTL/规范不一致」而非 RTL 本身错误，但 Difftest 的可信度恰恰建立在参考模型严格性上：保留位可写会让错误行为在对比中被放行，配置漏项会让正确 RTL 被误报。昨日 LLC 错误被吞、今日参考模型保留位，验证基础设施的双向严格性是同一课题。

⑤ **香山 difftest 加入 FORK 按需检查点：FPGA 流程可稀疏保留已验证 SLOW 基线**
链接🔗 https://github.com/OpenXiangShan/difftest/pull/1093
🎯 概要：12 月 27 日合入 PR #1093（配套 NEMU #1373）：FPGA 流程新增基于 FORK 的按需检查点捕获，checkpoint_history 可用 --take-cpt 指定 grid 与 offset、稀疏保留已验证的 SLOW 基线；同批修复 DiffTrace 单流编号、支持 .zstd trace 解码、修复 64 槽 DPICBuffer 回绕后的陈旧事件残留。证据等级：开源验证工具 PR，无性能数字。
💡 点评：检查点成本一直是长负载 Difftest/FPGA 验证的吞吐瓶颈，按需稀疏捕获把「全程留痕」变成「只在需要处留基线」，直接决定能跑多长的真实负载。②的死锁类缺陷正是靠这类基础设施才抓得住——工具链投入与缺陷发现率是同一件事。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑥ **进迭时空 IME2 量化卷积与 GELU 优化推进：spacemit-ep 按通道选 IME1/IME2 路径**
链接🔗 https://github.com/spacemit-com/spacemit-ep/commits/main
🎯 概要：12 月 26–27 日 spacemit-ep 合入 PR #26–#31、spine-kernel 合入 PR #5–#8：量化 DirectConv 按每组通道数在 IME1/IME2 间选路（5×5 stride1、7×7 stride2 在权重打包前选定），IME2 固定行点积 kernel 接入 5×5 DirectConv、多块 7×7 启用；Default 与 TileCompiler 切标准浮点 GELU、RVV GeluErf kernel 用共享尺度尾多项式优化；量化 MV 尾处理融合进 IME 寄存器。证据等级：官方开源仓库 PR 记录，无公开性能数字（与 12 月 27 日已报的 spine-kernel 反量化延迟降 18.5%–33.5% 为同批不同 PR）。
💡 点评：IME 路线的软件现实是「同一算子多条路径、按形状选路」，与 x86 AMX/ARM SME 的单路径模型不同：集成式矩阵扩展把选路复杂度留给软件栈，收益是无需独立矩阵寄存器文件、尾处理可融合，成本是 kernel 矩阵的维护面。差异本身不是优势，净收益要看选路覆盖率与回退频率，目前无公开数据。

⑦ **香山 CoreExtPlugin：外部加速器以插件方式挂 XSCore，零插件时零新增端口**
链接🔗 https://github.com/OpenXiangShan/XiangShan/pull/7067
🎯 概要：12 月 25 日合入 kunminghu-v3 PR #7067（属深度窗，此前未入选）：新增 CoreExtPlugin 插件接口，外部加速器可连接 XSCore/XSTile 而不把加速器状态或子模块耦合进主线；提供 CoreExtIO、ExtDecodeHelper、ExtCoreHelper，挂在 Core 与 Tile 的四个 elaboration 阶段；通用执行单元 ExtProxyFu 挂 ALU0、由 HasExtExec 参数控制，无插件时新增端口数为零；含配置接线、自定义译码、组合响应、flush abort 的独立单元测试。证据等级：开源 RTL PR + 单元测试，非硅实测。
💡 点评：这与⑥构成对照：IME 是把矩阵能力集成进核内向量寄存器，CoreExtPlugin 是把加速器留在核外、以标准接口挂载——RISC-V 的定制自由度同时支持两条路线，代价分别是软件选路复杂度与接口/一致性契约。零插件零端口的设计说明主线在为「可插拔」付的常驻成本被刻意压到最低，这对开源核的生态分叉治理是关键细节。

## 四、📊 趋势洞察

**虚拟化与错误路径成为香山验证的主战场。** 本期②TLB 两阶段死锁、④参考模型 AIA/MNRET 严格性，加上前两日的 IOMMU/IOPMP、预取器翻译一致性、LLC 错误传播，缺陷面已从功能正确系统性扩展到 hypervisor 竞态、保留位语义与错误通道。对要进服务器的 RISC-V 核，这组公开审计的密度与深度，比任何峰值宣称都更能说明成熟度进程。

**加速器集成方式分叉为核内集成与核外插件两条路线。** ⑥进迭时空 IME2 在核内向量寄存器上做矩阵、软件承担选路；⑦香山 CoreExtPlugin 把加速器留在核外、接口承担契约。两条路线对编译器、一致性与生态分叉的含义完全不同，评估新核时应先问集成方式，再问 TOPS。

**假期静默期的信噪比来自一手记录而非发布。** 本期无大算力硅片发布，入选条目是开源仓库 issue/PR 与开发版日更，且每条都能分清 RTL 仿真/参考模型/官方记录的证据等级；sail-riscv 同 commit 重发被手动去重，说明假期更要防旧闻换装。

## 📡 信源状态

采集器 28/28 源成功（Phoronix、CNX Software、ServeTheHome、SemiAnalysis、ChipsAndCheese、RISC-V International、arXiv、GitHub 等均正常返回），原始 96 条经时间窗与 seen 去重（移除旧闻 64、已见 28）后 4 条：Phoronix Linux 7.5 DRM 汇总与大算力无关排除，sail-riscv 12 月 28 日周版与 12 月 21 日已报同 commit 63268e3 手动去重。webcheck 补充核查 SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（集微网/芯东西/半导体行业观察）与 SemiAnalysis 官网：SemiAnalysis 无新的 RISC-V 专题（GPT-Ada/GDPx 仍为 12 月 21–22 日已报事件的二次报道）；晶心 A45MP/N25F 打印机 IP 为嵌入式应用未收；海思 Hi3322V 与 Linux 7.5 RVA23 均为往期已报、不重复；其余厂商官网无新的大算力发布。实际入选 7 条，低于 12–15 目标，如实报数、不凑数。高价值 issue②已追加记入周度研究候选清单。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-29_daily-rv-news_死锁与插件.md（仓库归档由 08:15 归档任务统一上传）
