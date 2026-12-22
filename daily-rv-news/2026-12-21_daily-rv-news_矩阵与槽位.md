# 🖥️ 每日RISC-V速递-20261221-矩阵与槽位

> 本期 7 条，低于 Top 12–15 目标：周末新料薄，采集器去重后仅 1 条，webcheck 补充后仍不足，如实报实际条数，不凑数、不拿旧闻充数。

## 一、🔥 芯片与产品热点

① **第三方把 29.8B 多模态模型 Muse-Glimmer-1.5-30B 裸机移植到单张 Tenstorrent Blackhole p150**
链接🔗 https://huggingface.co/changh95/Muse-Glimmer-1.5-30B-p150
🎯 概要：12 月 20 日发布的第三方移植（与 Meta 无关、未经其背书）：29.8B 稠密多模态模型在单张 p150 的全部 120 个可用 Tensix tile 上运行，裸机 C++20 程序、内嵌 Blackhole RISC-V BRISC/TRISC 固件，直接跑在 Linux 上，不用 Python/PyTorch/tt-metal/Docker，上下文宣称最高 1,048,576 token，提供 OpenAI/Anthropic 兼容接口；主机为 x86-64 Linux，需 tt-kmd 驱动 2.10+ 与 1 GiB hugepage。证据等级：第三方自述 + 可下载预编译包，无独立实测与 tok/s 口径披露。
💡 点评：价值不在模型本身，而在「绕开 tt-metal、直接对 RISC-V 固件编程也能把 30B 级模型塞进单卡」这一软件可达性信号——Blackhole 的 RISC-V 控制面是开放可编程的，这正是它与封闭加速卡的取舍点；但无性能数字，不能据此判断与 GPU 的实际差距。

② **Tenstorrent tt-metal v0.86.0-dev20261220 日更：Quasar 上 TRISC 指令缓存改为 kernel 启动时关闭**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261220
🎯 概要：12 月 20 日 CI 生成的日更开发版，低层 kernel（LLK）变更包括 Quasar 上 kernel 启动时关闭 TRISC 指令缓存（AIHWE-8776）等。证据等级：厂商开源仓库发布，可查。
💡 点评：日更本身不构成里程碑，增量信息只有一条：Quasar（下一代）的低层软件仍在处理指令缓存这类 bring-up 级问题，说明其软件成熟度尚处早期；生产用户继续锁定 stable/rc，不追 dev 标签。

## 二、🏗️ 体系架构与微架构

③ **2026 高性能 RISC-V 架构全景综述：IME 与 AME 两条矩阵路线正式分叉**
链接🔗 https://notify.show/post/techpulse/risc-v-high-performance-ai-compute-architecture-in-2026-rva23-rva231-profiles-rvv-10-integrated-vs-attached-matrix-extensions-imeame-server-platform-v10-open-source-silicon-and-chericove-security
🎯 概要：12 月 20 日更新的深度综述（二级综合，非一手规范）：把 2026 年的收敛归纳为四层——RVA23/RVA23.1 profile、矩阵标准化、Server Platform v1.0 与 BRS、CHERI/CoVE 安全。其中矩阵分叉最值得看：IME（Zvvm 家族）在既有 32 个 RVV 向量寄存器内做矩阵乘加、零新增架构状态，含 OCP Microscaling；AME（v0.6，文中称 8 月 16 日发布）则引入独立 M/Acc 寄存器文件的可分离矩阵后端、无 RVV 前置要求。文中还称 BRS v1.0.8 于 12 月 16 日发布——此日期本期未在 RISC-V 官方源独立核实，仅作线索。证据等级：二级综述，规格数字须回一手规范核对。
💡 点评：IME vs AME 是 RISC-V 矩阵标准之争的核心取舍：IME 复用向量寄存器、上下文切换与编译器路径简单，但矩阵规模受 VLEN 约束；AME 解耦后可做大 tile，却引入新状态与新软件契约。两者并存意味着 2027 年矩阵软件栈可能要同时支持两条路线，这是选型时要计入的生态成本，而非谁「更先进」。

④ **Hercoss RV128IMAC：128 位 RISC-V 核宣称在硅上跑 Linux，细看是 FPGA 原型**
链接🔗 https://www.hercoss.com/projects/rv128imac/
🎯 概要：厂商页面 12 月 15 日更新：128 位 RISC-V 核（兼 64 位）、双硬件线程、Linux 6.6、跨 CPU 调用 1.35 µs、硬件 SHA-3 最高 129 MB/s；12 月 7 日单/双精度 FPU 通过 140/140 测试程序、6600 万+ IEEE-754 向量逐位比对；12 月 15 日双线程内存隔离 35/35 检查通过。关键口径：页面自承全部数字来自 FPGA 原型（75 MHz），「on silicon」指 FPGA 硅片而非流片 ASIC，隔离技术细节因专利申请未公开。证据等级：厂商自述，FPGA 原型，非硅实测。
💡 点评：RV128 本身不在 RVA23/服务器主线内，产品价值存疑；这条的价值是证据纪律样本——标题写「running on silicon」、正文才承认是 FPGA。看任何「硅上实测」宣称，先找频率与载体：75 MHz + FPGA 就是原型验证，与流片硅实测差两个等级。

⑤ **SemiAnalysis GDPx：用 Ibex RISC-V 核的 ECO 任务测编码 Agent，最高分仅 12%**
链接🔗 https://ceointerviews.ai/interview/3499283/
🎯 概要：SemiAnalysis 12 月 3 日在 SGLang Summit 介绍 GDPx 基准：206 个专家编写的私有任务、11 个领域，其中芯片设计 34 个，含对 Ibex RISC-V 核做时序修复 ECO（工程变更单）；最高模型得分 12%（后 Fable 5.2 居首），芯片设计子项 GPT-6 Astra 均分 0.344、Opus 5.5 0.135、Fable 5.1 0.071。证据等级：机构自述 + 访谈转录，任务私有不可复现。
💡 点评：RISC-V 在这里的角色是「Agent 能否做真实硬件工程」的试金石：开源核 + 开源工具链使 ECO 任务可构造、可判分，这是 x86/ARM 封闭核给不了的评测条件。对 CPU 规划的含义是间接的——若 Agent 做 ECO 的能力爬坡，核设计迭代成本结构会变，但当前 12% 的天花板说明还远。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑥ **VLSI Korea 深度：RISC-V 不会「取代 ARM」，而是逐个槽位进入**
链接🔗 https://www.vlsi.kr/en/riscv-slot-entry-threshold-en/
🎯 概要：基于 7 条一手记录（6 份企业新闻稿 + RISC-V International 年报）的分析框架：每个槽位用三道门判定——软件移植成本、安全/认证壁垒、TCO 优势。嵌入式与存储已「关闭」（AndesCore 累计出货超 200 亿颗、SiFive 核累计超 100 亿颗，均为厂商自报累计口径、不可相加）；汽车实时控制与数据中心头节点为「开启中」：前者等 AURIX RC1 在 2027 上半年样品，后者 SiFive BigSky（32 核 P870-D、RVA23、跑 CUDA）仍是限量开发平台、ROCm 演示 AMD 自称「早期一步」，无量产服务器出货的一手证据。作者给出可证伪条件：RC1 样品滑到 2028、无量产数据中心出货、Andes 出货增速大跌，任一成立则论点判错。证据等级：深度分析，证据为一手记录但样本仅 7 条。
💡 点评：这是本期最值得读的一条。「取代 ARM」是错误的问题单位；按槽位看，RISC-V 的真实进度是嵌入式已成、汽车等认证、数据中心等软件移植——与国内「服务器 CPU 已成势」的叙事相比，这份克制版图更接近一手证据。对规划的直接含义：数据中心槽位的门是软件移植成本，不是单核 SPEC 分数。

⑦ **ISO/IEC 26791 的采购含义：可写进 RFQ，但「已批准」不等于「已发行」**
链接🔗 https://reinforz.co.jp/bizmedia/100057/
🎯 概要：12 月 20 日的日文产业分析，从采购方视角拆解 RISC-V ISA 获 ISO/IEC 26791 批准（12 月 11 日两轮投票 100% 赞成）改变了什么：规格书与 RFQ 里可以引用国际标准编号指定 RISC-V；但截至 12 月 11 日状态是「批准、待发行」，ISO 页面尚未正式刊载，写「已发行」不准确；且标准编号不决定产品互兼容性，免授权费也不等于芯片免费。证据等级：二级分析，引 RISC-V International 12 月 11 日说明。
💡 点评：ISO 这条前几期已多次入选，本期只收这个新角度：标准化的实际收益在采购与合规指定，不在性能。写进内部材料时用「已批准、发行待定」的准确表述，并记住互兼容仍靠 RVA23 profile 与一致性测试，而非 ISO 编号本身。

## 四、📊 趋势洞察

**一、周末薄量本身是信号：增量在软件与框架，不在新硅。** 本期没有新的流片、发布或出货消息，入选条目是第三方模型移植（①）、日更软件（②）、两篇深度框架（③⑥）、一个证据口径样本（④）和一个 Agent 基准（⑤）。产业大会周之后进入消化期，下一批硬消息要看年末珠峰 200 等既定节点的兑现。

**二、矩阵扩展的「双路线并存」正在成为既定事实。** ③ 的 IME/AME 分叉与国内三提案并行是同一现象的国际版：复用向量寄存器 vs 独立矩阵后端，各有机制与成本。2027 年初标准定稿前，软件栈与编译器要为两条路线留接口，这是选核时比 TOPS 峰值更实际的变量。

**三、「逐槽位进入」比「取代谁」更适合做规划坐标。** ⑥ 的三道门（移植成本、认证、TCO）与 ⑦ 的采购指定、⑤ 的 Agent 评测条件拼在一起：RISC-V 在数据中心的门是软件，在汽车的门是认证，在嵌入式已靠出货关闭。把资源压在对应槽位的门上，比追单核分数更有效。

📡 信源状态：采集器 28/28 源全部成功（CNX、Phoronix、SemiAnalysis、ServeTheHome、ChipsAndCheese、RISC-V International、The Next Platform、arXiv cs.AR/cs.DC 及各 GitHub release 源等），原始 98 条、过期移除 57 条、seen 去重移除 40 条，去重后仅 1 条（②）。webcheck 补充核查了 SiFive、Tenstorrent、Ventana、Akeana、Rivos、Imagination、Andes、芯来、Khronos、OpenHW、CHIPS Alliance、进迭时空、算能、玄铁、芯原、香山、PLCT、Hot Chips 及芯东西/半导体行业观察/集微网/EEWorld 等中文源，SemiAnalysis 官网近 3 天无 RISC-V 大算力新文（⑤ 为其 12 月 3 日 GDPx 的访谈转录，属 21 天深度窗）；新增入选 ①③④⑤⑥⑦。12 月 19 日钛媒体/钜亨号中国 RISC-V 年度盘点与前几期已入选的同题盘点高度重叠，未重复收录；Fursoy 的深度拆解与昨日已入选的 Fursoy 条目同题，未重复；Karu64 论文为 11 月 ePrint、超出论文 14 天窗，未收录。本期 7 条，低于 12–15 条目标，如实标注。本期无新增高价值论文，未追加周度研究候选清单。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-21_daily-rv-news_矩阵与槽位.md（仓库归档由 08:15 归档任务统一上传）
