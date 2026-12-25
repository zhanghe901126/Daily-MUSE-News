# 🖥️ 每日RISC-V速递-20261224-矩阵草案

> 本期实际入选 6 条，低于 Top 12–15 目标，不凑数。采集器 28/28 源成功、去重后仅 4 条（3 条 ESP32/RTOS 小板与 1 条 tt-metal 开发版）；补充核查厂商官网、中文源与 SemiAnalysis 后新增 EPIC Semi、汽车芯片联盟、openRuyi、Tensorica IME 等。圣诞假期窗口大算力发布明显静默，GPT-Ada、晶心虹光 MFP、oneDNN/Linux 7.4 均为此前已报事件的二次报道，不重复入选。

## 一、🔥 芯片与产品热点

① **EPIC Semi 披露 Contrail Compute：RISC-V 服务器 CPU 与 AI 加速同芯片、共享内存**
链接🔗 https://wsil.marketminute.com/article/marketersmedia-2026-12-23-epic-semi-details-contrail-compute-the-risc-v-cpu-and-ai-chip-in-its-contrail-aix-server
🎯 概要：12 月 23 日 EPIC Semi 通过新闻稿披露其 Contrail AIX 服务器主处理器 Contrail Compute 的设计思路：将传统 CPU 处理与 AI 加速放在同一颗 RISC-V 芯片上，共享内存与存储，面向智能体与主权 AI 部署，公司为美国/沙特双总部。稿件未披露核数、工艺、内存带宽、算力、流片状态与客户。
💡 点评：证据等级——厂商新闻稿（付费分发渠道转载），无规格、无实测、无第三方验证，只能作线索。CPU+AI 同芯片共享内存的叙事与算能 SG2044、进迭时空开放整机是同一方向，但没有带宽与一致性细节就无法判断是紧耦合还是封装级拼装；后续只认规格表与送样信息。

② **中国汽车芯片联盟与 RISC-V 国际协会签署战略合作，车规落地列入 2026 路线重点**
链接🔗 https://finance.ifeng.com/c/8z5DyRmwrhB
🎯 概要：12 月 23 日披露，12 月 17 日上海 2026 中国汽车芯片产业创新战略联盟全体成员大会期间，联盟与 RISC-V 国际协会签署战略合作协议；RISC-V 国际协会 CEO Andrea Gallo 作主旨报告，并与一汽、东风、长安、广汽、长城、理想、小米、极狐、宝马等整车企业代表闭门研讨开放指令集的车规落地。开放指令集被列为联盟 2026 年国际合作与技术路线布局重点。
💡 点评：证据等级——联盟公众号消息经媒体转述，无协议文本、无车型/芯片导入承诺。价值在治理层：车规是 profile、功能安全与认证体系的试金石，整车厂集体进场意味着需求侧开始为 RISC-V 的安全扩展与认证买单；但从合作协议到定点量产的距离，历史上以年计，不作订单解读。

## 二、🏗️ 体系架构与微架构

③ **openRuyi 27 LTS RC0 发布：首个 LTS 预览，正式版拟提供 15 个月维护**
链接🔗 https://dev.openruyi.cn/news/2026-12/27-lts-rc0-release/
🎯 概要：12 月 22 日 openRuyi 社区发布 27 LTS RC0，为其首个长期支持版本预览，正式 LTS 预计提供至多 15 个月维护。主线内核 7.2.6→7.3.8、LTS 内核 6.18.54→6.18.67，新增 ESWIN EIC7702、HiFive Premier P550 1.6GHz OPP、进迭时空 K3 PMIC/MicroSD 等板级支持；GCC 16.2.1、Go 1.27.4、OpenSSL 4.1.0、Python 3.15 同步升级，提供 Server/Container/Desktop/Zero 镜像。
💡 点评：证据等级——社区官方发布说明，RC0 为测试版。发行版从滚动实验版转向 LTS 周期，是 RISC-V 软件生态成熟度的硬指标：服务器与整机厂商需要可承诺的维护窗口。15 个月仍短于主流企业发行版，且板级支持清单以国内芯片为主，通用服务器平台（UEFI/ACPI/BRS）覆盖度是下一步要看的。

④ **CMRX 开源 RTOS：用 RISC-V PMP / Arm MPU 自动隔离无 MMU 微控制器组件**
链接🔗 https://www.cnx-software.com/2026/12/23/cmrx-an-open-source-rtos-with-automatic-memory-protection-for-arm-cortex-m-and-risc-v-microcontrollers/
🎯 概要：12 月 23 日 CNX Software 报道 CMRX：面向无 MMU 的 32 位 Arm Cortex-M 与 RISC-V 微控制器的开源实时操作系统，微内核架构，借 Arm MPU 或 RISC-V PMP 硬件内存保护自动隔离应用与驱动等固件组件；C 语言实现，已支持多款 Cortex-M，对 RP2350 的 Hazard3 RISC-V 核为初步支持。
💡 点评：证据等级——媒体报道+开源项目，RISC-V 侧仅初步支持。本条属 MCU 范围、按架构例外入选：PMP 是 RISC-V 特权架构里最容易被低估的一块，同一套隔离语义跨 Arm/RISC-V 实现，说明 PMP 的编程模型足够支撑微内核隔离——这对 NP/DSP 的控制面核、车规域控的安全分区都有直接参考价值。开销数据缺失，不作性能结论。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑤ **Tensorica 首个 IME 草案端到端 LLM：FPGA 上 prefill 较 RVV 快 19 倍、decode 仅 1.3 倍**
链接🔗 https://www.tensorica.ai/blog/risc-v-ime-llm-end-to-end/
🎯 概要：12 月 17 日 Tensorica 公布，在伯克利 Shuttle 核+AWS F2 FPGA（FireSim，1GHz 建模）上实现 RISC-V 集成矩阵扩展 IME（Zvvm v0.9.0 草案，操作数与累加器都在现有向量寄存器、无新增架构状态），用 IREE 编译 Qwen2.5-0.5B FP32 端到端推理：prefill 1.39s，较标量 179.01s 快 129 倍、较同核 RVV 26.55s 快 19 倍；decode（2 token）较 RVV 仅快 1.3 倍；全程较 RVV 快 8.5 倍。作者自陈：RVV 基线为 IREE 原生代码未手调、模型加载 56–81s 未计入、草案未批准。
💡 点评：证据等级——厂商自测、FPGA 原型、单一小模型单 prompt，倍数不可外推为硅性能。但结构信号真实：IME 与 RVV 共享向量寄存器使 softmax/归一化等非 GEMM 算子零拷贝接力，且 prefill/decode 收益差（19x vs 1.3x）再次证明矩阵扩展只解决计算密集段、decode 仍是内存带宽问题。IME/VME/AME 三提案并行时，第一个可复现的端到端草案实现对标准收敛的权重，高于任何峰值 TOPS 宣称。

⑥ **Tenstorrent tt-metal v0.86.0-dev20261223 日更：LLK 修复 SrcA tile 读取偏移**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261223
🎯 概要：12 月 23 日 tt-metal 发布开发版，变更含 LLK 低层 kernel 修复：sub_bcast_col_custom 读取第一块之后的 SrcA tile 时 L1 字节偏移错误（PR 69885）等小项，为 CI 自动生成的每日开发版。
💡 点评：证据等级——官方仓库开发版发布。无功能与性能信息，价值仅在节奏与正确性信号：广播类逐元素运算的 tile 寻址 bug 被持续修复，与昨日 Quasar SFPU 发射瓶颈同属非 GEMM 路径的工程收口；不作产品解读。

## 四、📊 趋势洞察

**假期静默期，信号从发布转向草案实现与生态周期。** 本期没有新的大算力硅片发布，可入选的是 IME 草案的端到端 FPGA 实现（⑤）、发行版 LTS 化（③）、车规治理合作（②）与无规格的厂商叙事（①）。这组构成说明 RISC-V 大算力竞争的当前瓶颈不在峰值宣称，而在标准草案能否被独立实现、软件能否给出维护承诺、认证体系能否被需求侧接受。

**矩阵扩展的收益边界被再次量化：prefill 与 decode 是两个问题。** ⑤ 中 IME 对 prefill 是 19 倍、对 decode 是 1.3 倍，与昨日 Top-k、Quasar 发射瓶颈连成一线——矩阵单元解决吞吐段，向量/标量底盘与内存带宽决定延迟段。评估任何 RISC-V AI 芯片（包括 ① 的同芯片共享内存叙事）都应分开问这两段的规格，合并的 TOPS 数字没有信息量。

**隔离与认证成为跨市场共性需求。** ② 车规合作、④ PMP 微内核隔离、③ LTS 维护承诺，分别对应功能安全、内存隔离与生命周期三类非性能门槛。RISC-V 过去靠开放与可定制进入市场，下一阶段的准入条件是这三件套能否标准化交付；差异不等于优势，但这三处同时出现需求侧动作，是结构性信号。

## 📡 信源状态

采集器 28/28 源成功（SemiAnalysis、CNX Software、ServeTheHome、Phoronix、RISC-V International、arXiv、GitHub 等均正常返回），原始 94 条经时间窗与 seen 去重（移除旧闻 52、已见 38）后仅 4 条。webcheck 补充核查 SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（集微网/芯东西等）与 SemiAnalysis 官网：SemiAnalysis 无新的 RISC-V 专题；晶心虹光 MFP 为昨日已剔除的嵌入式采用、GPT-Ada 与 oneDNN/Linux 7.4 为此前已报事件的二次报道、ESP32-P4/S31 开发板按大算力口径剔除；其余厂商官网无新的大算力发布。实际入选 6 条，低于 12–15 目标，如实报数、不凑数。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-24_daily-rv-news_矩阵草案.md（仓库归档由 08:15 归档任务统一上传）
