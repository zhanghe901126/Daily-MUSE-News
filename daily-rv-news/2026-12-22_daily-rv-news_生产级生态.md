# 🖥️ 每日RISC-V速递-20261222-生产级生态

> 本期实际入选 8 条，低于 Top 12–15 目标，不凑数。采集器 28/28 源成功、去重后仅 6 条；补充核查厂商官网与中文源后新增 OpenAI GPT-Ada、芯来 NA900+ 白皮书、晶心 TEE 架构 3 条，剔除 1 条与 RISC-V 无关的 AMD XDNA 论文（AIEHalide）及 IoT 小芯片新闻。

## 一、🔥 芯片与产品热点

① **OpenAI GPT-Ada 从书面规格设计 64 位乱序 RISC-V 核：90% 设计过检、仿真吞吐估算为参考核 5.0 倍**
链接🔗 https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596
🎯 概要：12 月 21 日 OpenAI 发布邀请制 Voyager 计划，首个模型 GPT-Ada。芯片设计任务要求按书面规格从零设计高性能 64 位 RISC-V 核、微架构自选并写 RTL，须正确执行 RV64GC、守面积上限、胜过乱序参考核；以 EDA 工具与 Spike 参考模拟器校验，最高推理强度下 90% 设计满足全部条件且在留出负载上全胜，通过设计平均估算吞吐为参考核 5.0 倍（GPT-6.3 Astra 2.1 倍、GPT-6.2 Astra 1.6 倍），仿真中可启动 Linux 并过内存测试。SemiAnalysis GDPx 芯片设计子集得分 37.1（persistent 模式），对照 Claude Fable 5.2 的 15.6（max reasoning，模式不对等）。
💡 点评：证据等级——厂商自测+RTL 仿真估算，无流片、无独立复现，5.0 倍是相对未公开参考核的估算吞吐、不是硅实测，更不是对 x86/ARM 商用核的对比。真正的信号在别处：RISC-V 因开放 ISA+Spike 参考模型成为 AI 设计核的默认考题与验证底座，这本身是生态位优势；但规格可留白、功能可缺省，离可量产 CPU 还隔着物理实现、验证收口与 PPA 实测。

② **Intel oneDNN 3.15 把 RISC-V 支持从实验升为生产级，CI 跑在算能 SG2044 与进迭时空 K3 上**
链接🔗 https://www.phoronix.com/news/Intel-oneDNN-3.15
🎯 概要：Intel 与 UXL 基金会 12 月 21 日发布 oneDNN 3.15，RISC-V CPU 支持由 experimental 升为 production rated，称已满足全部生产要求，并在 Sophgo SG2044 与 SpacemiT K3 硬件上做双周 CI。oneDNN 被 TensorFlow、PyTorch、ONNX Runtime、OpenVINO 等使用；本版同时含 Nova Lake AVX10.2 与 AMD ZenDNN 优化。
💡 点评：证据等级——上游正式发布+真实硬件 CI。分量不在性能数字（本条未给 RISC-V 性能数据），而在「生产级」门槛：主流深度学习算子库把两颗国产 RISC-V 芯片当作持续回归的参考硬件，意味着 SG2044/K3 已进入上游软件的日常维护面，这是生态从能跑到被长期维护的转折标志。

## 二、🏗️ 体系架构与微架构

③ **Linux 7.4 正式发布：RISC-V 侧 crash 热插拔、向量化 user copy、Sv48/Sv57 编译期固化**
链接🔗 https://www.cnx-software.com/2026/12/21/linux-7-4-release-main-changes-arm-risc-v-and-mips-architectures/
🎯 概要：Linux 7.4 于 12 月 20 日发布。RISC-V 变更包括：支持 crash hotplug；对快速非对齐访问的核优化 user copy 并新增向量化 user copy 的 kselftest；pgtable_l4/l5_enabled() 在早期启动打补丁或以新 Kconfig 选项 RISCV_ISA_SV48/SV57 固化；PCIe 总线重分配改依 PCI_REASSIGN_ALL_BUS 标志（与 ARM64 一致）；上下文切换省去一次 sstatus CSR 读；重构 __switch_to_vector() 为后续向量上下文切换优化铺路；shadow stack 恢复令牌地址加边界检查。
💡 点评：证据等级——主线内核正式发布。没有 headline 级新特性，全是服务器化所需的打磨：热插拔、页表层级固化、PCIe 行为与 ARM64 对齐、向量上下文切换预备。RISC-V 内核成熟度正在从补功能转向补运维与性能细节，这与 RVA23 服务器平台的落地节奏一致。

④ **sail-riscv 周度发布：Zvl*b 依赖向量、扩展依赖检查补齐、向量加密标量寄存器组修复**
链接🔗 https://github.com/riscv/sail-riscv/releases/tag/2026-12-21-63268e3
🎯 概要：RISC-V Sail 形式化模型 12 月 21 日周度预发布：仅在支持向量时才支持 Zvl*b 扩展；ISA 字符串中 Zibi 改为规范顺序；rcid_length/mcid_length 允许为 0；新增缺失的扩展依赖检查；修复向量加密 .vs 指令的标量寄存器组；改进配置校验。
💡 点评：证据等级——官方形式化模型发布。条目虽小，但 Sail 是 ISA 语义的机器可读真源，扩展依赖检查与编码顺序这类收口直接影响合规测试与 AI 生成 RTL 的校验可信度——与本期 ① 中 Spike 校验是同一条验证基础设施线。

⑤ **riscv-isa-manual 发布：Debug Module 规范规则打标**
链接🔗 https://github.com/riscv/riscv-isa-manual/releases/tag/riscv-isa-release-2c95522-2026-12-21
🎯 概要：12 月 21 日 ISA 手册新发布（commit 2c95522），主要变更为 Volume IV 中 Debug Module 规范性规则打标（#3535）。
💡 点评：证据等级——官方规范仓库发布。调试模块规则的规范化打标是合规测试可引用性的前提，对服务器/车载等需要标准化调试接口的场景是地基工作；单条价值低，但与 ④ 合看，规范与形式化模型在同一天同步收口。

⑥ **晶心提出 TEE 中断延迟隐藏架构：单周期上下文快照+同域中断绕过 M-mode**
链接🔗 https://www.design-reuse-embedded.com/news/202612094/hiding-tee-interrupt-latency-in-secure-risc-v-mcus/
🎯 概要：12 月 21 日晶心（Andes）Paul Ku 发表安全 RISC-V MCU 架构提案：M/U 两模式+M-mode 作安全监控，新增硬件管理的 Trusted State 区分可信/不可信 U-mode 执行并决定生效的 ePMP 条目；中断时硬件单周期把 GPR/CSR 快照进专用 Snapshot Buffer，ISR 立即执行，上下文经 128 位通路异步提交到 DLM，与 ISR 前导重叠；同安全域中断直接跳 ISR、完全绕过 M-mode，跨域才走完整路径。
💡 点评：证据等级——厂商架构提案（源自 RISC-V Summit Europe 2026 论文），无硅实测延迟数字。虽属 MCU 域、超出大算力主线，但机制有普适性：特权级与安全域解耦、用快照把上下文保存移出关键路径，对实时 NP/DSP 控制面同样成立；是否成标准扩展尚无迹象，先记为取舍型设计而非已验证优势。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑦ **芯来 NA900+ 白皮书：以 RISC-V H 扩展+hSPMP/vSPMP 对位 Cortex-R52 的 EL2+两级 MPU**
链接🔗 http://www.design-reuse.com/article/more/61656-risc-v-real-time-virtualization-solution-for-the-zonal-vehicle/
🎯 概要：芯来 12 月白皮书阐述 NA900+（车规 NA900 的下一版，NA900 称首个过 ISO 26262 ASIL-D 产品认证的 RISC-V CPU IP、已在多颗车载芯片量产）的实时虚拟化方案：区域控制器从 ARM 迁移可一一映射——Cortex-R52 的 EL2 hypervisor 级与两级 MPU 对应 RISC-V hypervisor 模式与 hSPMP/vSPMP 两级 S-mode 内存保护；另有 RSDP 两线串行调试协议替代 JTAG 传输、调试模块寄存器不变，规范为 draft v0.1.5，NA900+ 原型正与 Lauterbach 联合验证。
💡 点评：证据等级——厂商白皮书，NA900+ 本体未量产、RSDP 为草案。对标口径值得注意：它比的不是性能，而是迁移成本与认证连续性——实时虚拟化+功能安全是 ARM 在车载域控制的护城河，RISC-V 的打法是逐项对位而非性能碾压；白皮书自陈部分对比数据未公开，结论需打折。

⑧ **Tenstorrent tt-metal v0.86.0-dev20261221 日更：Quasar 上 eltwise 与 addcmul/addcdiv 性能行扩充**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261221
🎯 概要：12 月 21 日 tt-metal 开发版日更：LLK 层为更多 eltwise 二元运算性能行做 partial tiles 计时，在 Quasar 上测试并测量 addcmul、addcdiv 与 snake_beta，含 Float16_b 相关计时。
💡 点评：证据等级——官方仓库日更开发版，非正式发布。价值仅在于确认 Quasar（下一代 Tensix）软件栈在持续做算子级性能调优；无公开性能数字，不作产品级解读。RISC-V 在此是 Tensix 的控制/标量底盘，AI 算力本体在矩阵引擎。

## 四、📊 趋势洞察

**验证基础设施成为 RISC-V 的隐性护城河。** 本期 ①④⑤ 构成一条线：AI 设计核用 Spike 校验、Sail 形式化模型补扩展依赖检查、ISA 手册给调试规则打规范标。开放 ISA 的真正复利不在免授权费，而在语义真源公开可机读——当设计者（包括 AI Agent）需要自动验证时，RISC-V 是唯一能把「对不对」做成可执行判据的主流 ISA。

**生态信号从发布转向维护。** oneDNN 把 RISC-V 升为生产级并在 SG2044/K3 上跑双周 CI、Linux 7.4 全是热插拔/页表固化/PCIe 对齐这类运维打磨——本期没有一颗新芯片发布，但上游软件对 RISC-V 的投入已从适配转向长期回归维护。这类信号比发布会更能预测服务器/桌面落地的真实进度。

**对 ARM 的竞争形态是逐项对位、不是正面性能战。** 芯来白皮书对位 Cortex-R52 的虚拟化与内存保护、晶心在 TEE 中断路径上做机制创新、oneDNN 同版并列 AVX10.2 与 RISC-V 生产级支持——RISC-V 正在每个槽位里补齐 ARM/x86 已有的能力清单，差异多为取舍而非已证优势；判断进展应看对位清单的完成度与 CI/认证等硬证据，而非峰值宣称。

## 📡 信源状态

采集器 28/28 源成功（Phoronix、CNX Software、ServeTheHome、SemiAnalysis、RISC-V International、arXiv 等均正常返回），去重与时间窗过滤后仅 6 条；webcheck 补充核查 SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（集微网/芯东西等），厂商官网本期无新的大算力发布，SemiAnalysis 官网无新的 RISC-V 专题（GDPx 相关见 ①）。实际入选 8 条，低于 12–15 目标，如实报数、不凑数。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-22_daily-rv-news_生产级生态.md（仓库归档由 08:15 归档任务统一上传）
