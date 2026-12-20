# 🖥️ 每日RISC-V速递-20261220-主机与实测

本期 10 条，低于 Top 12–15 条目标，如实标注、不凑数。采集器 28/28 源成功但去重后仅 1 条（seen 抑制移除 43 条、过期移除 55 条），其余为 webcheck 补充核查（厂商/社区官网与中文源，SemiAnalysis 官网近 3 天无 RISC-V 大算力新文）。

## 一、🔥 芯片与产品热点

① **灵睿智芯 P100 获 IC 风云榜年度 RISC-V 技术创新奖：SMT4、8 译码 10 发射细节再披露**
链接🔗 https://www.ijiwei.com/n/1158045
🎯 概要：12 月 19 日成都 2027 IC 风云榜上，上海灵睿智芯获「年度 RISC-V 技术创新奖」。集微网披露其旗舰 P100 为动态 4 线程（SMT4）服务器级 RISC-V 内核，可在单/双/四线程间灵活切换；20 级乱序超标量流水线、8 译码、10 发射，企业级 RAS 与微秒级内核错误恢复（厂商口径）；SPEC CPU2006 单核性能宣称大于 20 分/GHz。公司称已有多家客户早期试用，2025 年营收数百万元、2026 年预计千万元级，基于 P100 的处理器仍在推进中。
💡 点评：证据等级＝厂商宣称＋媒体报道，无硅实测/第三方复测。SMT4 是 RISC-V 服务器核里少见的并发路线，对 Agent 工具调用这类控制密集、I/O 密集混合负载的机制是成立的；但 20 级流水线＋10 发射的功耗、频率与同工艺对比均未披露，分数/GHz 不能直接读成对 x86/ARM 服务器核的优势。看点在客户试用能否转成可核查的整机数据。

② **印度 Aheesa VIHAAN 光纤宽带网络 SoC 在 Semicon 2.0 正式发布：RISC-V NP 路线拿到订单时间表**
链接🔗 https://bharat.digital/originals/aheesa-digital-innovations-vihaan-risc-v-broadband-chip-semicon-2-0-chennai-dec-2026/
🎯 概要：12 月 18 日 MeitY Semicon 2.0 Pillar 1 活动上，钦奈 fabless 公司 Aheesa Digital 作为 10 家 DLI 扶持初创之一发布 VIHAAN——面向光纤宽带设备的网络 SoC（NP 类），基于 C-DAC 的 VEGA RISC-V 核。Vihaan-I 于 2026 年 1 月 26 日流片、8 月 15 日一次成功点亮；公司此前已披露约 300 万美元、两家印度客户的初始订单，计划 2027 年 6 月开始商业交付，并与印度 7–8 家及马来西亚、印度尼西亚客户洽谈中。
💡 点评：证据等级＝硅点亮（公司披露）＋媒体报道。订单额不大，但 NP/宽带网关是 RISC-V 替代 ARM 嵌入式核的典型可落地场景：协议栈与成本比峰值性能更重要。2027 年 6 月交付是否兑现，是检验「印度本土设计」叙事的硬节点。

③ **openKylin 完成 tt-metal RISC-V64 主机适配：RISC-V 成为 Tenstorrent 加速卡的第三种主机架构**
链接🔗 https://www.openkylin.top/news/4277-en.html
🎯 概要：openKylin 社区 12 月 18 日宣布，Tenstorrent 开源 AI 软件栈 tt-metal 已完成 RISC-V64 主机适配并合入主线，RISC-V 与 x86_64、aarch64 并列为 tt-metal 支持的主机架构。在超睿 UR-DP1000（openKylin 2.0）与进迭时空 K3（openKylin 3.0）双平台上完成 Wormhole n150 的构建、设备识别与推理验证，n300 双芯片卡亦可识别；UR-DP1000 上 1939 项 tt-metalium-validation-smoke 与 636 项 tt-nn-validation-basic 全部通过，add/matmul/exp/softmax 等算子结果与 x86_64 平台逐比特一致。K3＋n150 上 Qwen2.5-1.5B-Instruct 端到端推理跑通；K3 快速调度下的缓存一致性问题已提交 tt-umd/tt-metal 上游修复，上游仍将 RISC-V 主机支持标记为 experimental。
💡 点评：证据等级＝实测验证（社区双平台）。这条的价值不在跑通一个 1.5B 模型，而在主机侧软件栈补齐：过去 RISC-V 生态重 CPU、轻加速卡主机支持，PCIe 驱动、缓存一致性、运行时这层打通后，「RISC-V 主机＋RISC-V 底盘加速卡」的全栈路径才可部署。experimental 标记与一致性修复未合入是当前边界。

④ **Tenstorrent tt-metal 发布 v0.86.0-dev20261219 日更开发版**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261219
🎯 概要：12 月 19 日 CI 生成的日更开发版，变更包括 Blackhole 上 LLK silu 在特定区间返回 0 的修复、Wormhole 上 erfc fp32 精度改进至 4 ULP、SFPU rand 存储修复等低层算子修正。
💡 点评：证据等级＝上游 release 记录。日更版本身信息量低，单列是为与 ③ 对照：tt-metal 主线保持高频迭代，RISC-V 主机支持刚合入，后续每个日更版的回归覆盖范围决定 ③ 的适配能否长期跟住主线而非停在一次性验证。

## 二、🏗️ 体系架构与微架构

⑤ **Fursoy：开源 64 位乱序 RISC-V 核在 AWS F2 FPGA 上跑通未修改的 OpenSBI＋Linux＋Alpine**
链接🔗 https://github.com/FURSOY/fursoy-cpu
🎯 概要：12 月 19 日 Show HN 发布的 Fursoy 是从零用 SystemVerilog 写的开源 64 位乱序超标量 RISC-V 处理器与目录一致性 SoC：2 发射、12 级解耦流水线、128 项 ROB、RV64GC＋Zba/Zbb/Sstc/Zicboz、Sv39、16 项 PMP，实验性 RVV 1.0 整数子集（VLEN=256，misa.V=0，未宣称合规）。在 AWS EC2 F2（AMD VU47P）FPGA 上以 25MHz 单核运行未修改的 OpenSBI v1.5.1、主线 Linux 6.6.50 与 Alpine 3.21，原生 gcc 编译 CoreMark 2.76 CM/MHz，35 分钟/526 亿周期/1.94 亿原子操作浸泡零错误；352/352 RISCOF 合规测试通过，N=2/N=4 多 hart SMP 仅 RTL 仿真验证；45nm 预布局 OpenSTA 45/45 模块闭合 500MHz。
💡 点评：证据等级＝FPGA 实测＋RTL 仿真＋预布局时序，分层标注清楚，这点值得肯定。2.76 CM/MHz 是 FPGA 原生编译口径，与仿真 4.81 CM/MHz 的差提醒读者别跨口径比。价值在可复现的乱序核＋一致性 SoC 教学/研究底盘，不在性能对标；多核一致性未经 FPGA 硅验证是主要未证项。已记入周度研究候选。

⑥ **SmolRV64：4 发射乱序 RVA23U64 软核在 FPGA 上启动 Ubuntu 26.10 并跑完 Geekbench**
链接🔗 https://github.com/tommythorn/smolrv64
🎯 概要：开源 SmolRV64 是面向 FPGA 的 4 发射乱序 RVA23U64 处理器（VLEN=128 向量单元、128KiB I/D Cache、2MiB L2），在 Kintex UltraScale+ FPGA 上以 166.67MHz 启动为 RVA23 构建的 Ubuntu 26.10。仓库 12 月 15 日板上数据：Geekbench 5.4.1 单核 20 分（整套跑 1 小时 26 分、IPC 1.49），内存依赖加载延迟 D$ 3.1 周期、L2 21.2 周期、DRAM 43.0 周期；每条提交指令与独立 ISA 模型锁步校验，变更须在板上零故障启动 Ubuntu 才合入。
💡 点评：证据等级＝FPGA 实测。绝对分数受 167MHz 频率主导、无对标意义；有意义的是 RVA23U64 全 profile（含 V、Zvbb 等）在软核上可启动主流发行版 RVA23 镜像——这正是 profile 基线想要的「软件开箱即跑」，与 ③ 的主机适配同属生态收口证据。已记入周度研究候选。

⑦ **算能 SG2044 EDK2 固件更新：PCIe1 x8 端口拆分为 PCIE1A/PCIE1B**
链接🔗 https://github.com/sophgo/edk2-platforms/commit/ee5a8ff25090b81cf9b823bcc311ce8dfcb9caeb
🎯 概要：12 月 17 日 sophgo/edk2-platforms 的 devel-sophgo 分支合入提交，将 SG2044 SRM31 的 PCIe1 x8 端口拆分为 PCIE1A 与 PCIE1B 两个端口；同日 sophgo-edk2 的 CI 增加 release notes 日期/格式校验、构建标识注入，trusted-firmware-a 的 edge_dev 分支跳过 PCIe 启动路径的看门狗使能。
💡 点评：证据等级＝上游代码提交。单条是固件细节，但 SG2044 是 64 核服务器平台，EDK2/UEFI 层的端口拓扑与发布流程维护是服务器平台可部署性的组成部分；与昨日盘点里「整机形态齐备」对照，固件层持续维护才是形态之后的长期成本。

⑧ **Linux 7.4-rc8 合入 RISC-V 修复：ftrace 空指针与 ACPI CPPC 误报**
链接🔗 https://gitnews.jcloud.no/?a=diff&package=kernel&commit=015013480955
🎯 概要：12 月 18 日 Linus 合入 riscv-for-linus-7.4-rc8：修复 ftrace_graph_ret_addr() 潜在空指针解引用（stacktrace 路径），以及 ACPI RISC-V CPPC 通过直接读本地 CPU 计数器消除同 CPU 读的误警告、不再走 smp_call_function_single()。
💡 点评：证据等级＝主线代码。两处都是收尾期修复，无新功能；CPPC 是服务器功耗/性能控制接口，这类 ACPI 路径的正确性是 RISC-V 服务器平台对齐 x86/ARM 运维预期的细活，值得在日报里留一笔而非只看发布。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑨ **DeepComputing DC-ROMA Mainboard III（进迭时空 K3）整机实测：IME2 矩阵核 prompt 处理 2.6–6.0 倍于通用核**
链接🔗 https://deepcomputing.io/dc-roma-risc-v-mainboard-iii-benchmark-32g/
🎯 概要：厂商近日发布的 Framework Laptop 13 第三代 RISC-V 主板（SpacemiT K3：8×X100 RVA23 通用核 2.0GHz＋8×A100 AI 核 1.8GHz、32GB LPDDR5、Ubuntu 26.04）完整基准：Geekbench 7 预览版单/多核 330/1822（厂商自注 RISC-V 版仍为 preview、跨架构对比需谨慎），7-Zip 单/8 线程 2530/18426 MIPS，STREAM Triad 8 线程 18.1GB/s，NVMe 顺序读/写 3294/2980MB/s，原生编译 Linux 6.12 defconfig 18 分 16 秒。llama.cpp 同模型同量化对比：A100 核（IME2 矩阵扩展）prompt 处理为 X100 通用核的 2.6–6.0 倍，生成速度 1.2–1.8 倍且 4→8 线程几乎不再提升、已受内存带宽限制；A100 单线程 7-Zip 仅为 X100 的约 58%，故系统默认不调度普通进程到 A100。
💡 点评：证据等级＝厂商整机实测（方法与口径披露较完整）。这是少见的同硅、同模型、通用核 vs 矩阵核对照：矩阵扩展的净收益集中在 prompt 的大 GEMM 阶段，生成阶段被带宽封顶——与 AMX/SME 在端侧的收益形态一致，差异是取舍而非全面优势。Geekbench preview 分数不要拿去和 x86/ARM 笔记本直接排名。

⑩ **Lattice Jolt zkVM 宣称笔记本 CPU 每秒证明 500 万 RISC-V 周期：RISC-V 作为证明目标 ISA 的生态位**
链接🔗 https://www.chaincatcher.com/en/article/2313969
🎯 概要：12 月 18 日 a16z Frontier 宣布后量子 zkVM Lattice Jolt 支持原生零知识证明（Whiteout 技术使格基 SNARK 直接具备 ZK 属性，证明体积约 105–115KB）：笔记本仅用 CPU 可证明 500 万 RISC-V 周期/秒，Apple Metal 达 4000 万/秒，分别为 9 月口径的 2.5 倍与 4 倍；示例中 1 秒内、约 1GB 内存证明驾照有效且年满 18 岁而不泄露身份信息。团队称将推出 NVIDIA GPU 开源版，LayerZero Labs 的 Jolt Pro 已在生产环境运行。
💡 点评：证据等级＝项目方宣称＋媒体报道，无独立复测。这条与芯片无关，但说明 RISC-V 的另一条生态位：作为 zkVM 的目标 ISA，其简洁编码与开放性使「证明任意程序」以 RISC-V 周期计价。对 CPU 规划的启示是间接的——ISA 的软件工具链外溢价值不只在硅片出货。

## 四、📊 趋势洞察

**一、主机侧成为新瓶颈，生态收口从「能启动」转向「能驱动加速卡」。** 本期 ③ openKylin 把 tt-metal 主机支持合入主线、⑥ SmolRV64 启动 RVA23 版 Ubuntu、⑦⑧ SG2044 固件与内核 ACPI 修复，指向同一层：RISC-V 大算力的短板正从核本身移到主机软件栈、固件与运维接口。③ 里 K3 的缓存一致性挂死问题被定位到 host-device 一致性，正是 x86/ARM 主机多年打磨、RISC-V 主机刚开始补的课。

**二、实测口径在变好，但厂商宣称仍占头条。** ⑨ 同硅通用核 vs 矩阵核对照、⑤⑥ FPGA 数据分层标注（FPGA/仿真/预布局分开），是本期证据质量最高的几条；而 ① P100 的 20 分/GHz、⑩ 500 万周期/秒仍是单方口径。筛选器不变：同工艺、同功耗、同负载、可复现，才谈得上与 x86/ARM 对比。

**三、专用化路线多点开花，通用核之外各找生态位。** ② 宽带 NP、⑨ 矩阵 AI 核、① SMT4 Agent 核、⑩ zkVM 目标 ISA，四条线都不拼通用峰值，而是在确定负载上消除浪费或占据接口位置。RISC-V 可定制性的机制优势在这里成立，但每条线都要过交付关：VIHAAN 的 2027 年 6 月交付、P100 的客户试用转整机、tt-metal 主机支持摘掉 experimental，都是接下来可核查的节点。

📡 信源状态：采集器 28/28 源全部成功（Phoronix、CNX、SemiAnalysis、ChipsAndCheese、RISC-V International、The Next Platform、ServeTheHome、arXiv cs.AR/cs.DC 及各 GitHub release 源等），原始 99 条、过期移除 55 条、seen 去重移除 43 条，去重后仅 1 条（④）。webcheck 补充核查了 SiFive、Tenstorrent、Ventana、Akeana、Rivos、Imagination、Andes、芯来、Khronos、OpenHW、CHIPS Alliance、进迭时空、算能、玄铁、芯原、香山、PLCT、Hot Chips 及芯东西/半导体行业观察/集微网/EEWorld 等中文源，SemiAnalysis 官网近 3 天无 RISC-V 大算力新文；新增入选 ①②③⑤⑥⑦⑧⑨⑩。钜亨号 12 月 19 日中国 RISC-V 产业盘点与昨日已入选的同题盘点高度重叠，未重复收录；匠芯创 M7000 获奖稿与 12 月 18 日已入选的 M7000 商用报道同题，未重复；其余多为 12 月 10–11 日产业大会旧闻或日期/原始链接不可确认，未收录。本期 10 条，低于 12–15 条目标，如实标注。高价值开源核 ⑤⑥ 已追加记入周度研究候选清单。

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-20_daily-rv-news_主机与实测.md（仓库归档由 08:15 归档任务统一上传）

📝 *仅供参考，不构成投资建议*
