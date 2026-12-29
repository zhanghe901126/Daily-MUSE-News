# 🖥️ 每日RISC-V速递-20261228-验证与编译

> 本期实际入选 7 条，低于 Top 12–15 目标，不凑数。采集器 28/28 源成功、原始 96 条经时间窗与 seen 去重（移除旧闻 62、已见 28）后 6 条，其中 XIAO CH32X035 为 48MHz MCU 小板、按大算力范围排除，sail-riscv 0.17/0.17.1 与 LLVM 23.1.7 为往期已报或通用发布、手动去重；仅 tt-metal 开发版入选。补充核查厂商官网、中文源与 SemiAnalysis 后，补入香山昆明湖 V3 三条一手缺陷报告、Weft 编译器论文与 Elberta 开源 SoC 技术报告。圣诞假期大算力硅片发布继续静默，本期价值在验证深度与软件栈实测。

## 一、🔥 芯片与产品热点

① **Elberta 开源 RISC-V SoC 技术报告：CPU 与 NPU 共享虚拟内存，FPGA 跑通 Linux 与 9B 模型**
链接🔗 https://broyojo.com/elberta/
🎯 概要：佐治亚理工团队 12 月技术报告（项目 12 月 9 日公开，属 21 天深度窗，此前未入选）：RV64GC（Rocket）CPU 与定制 NPU 通过同一 Sv39 页表与相干 L2 共享虚拟内存，PyTorch 张量指针可直接作 NPU 操作数，缺失算子回落 CPU；三块 NPU tile 各含 16×32×32 INT8×INT4 块缩放矩阵单元与微程序 FP32 向量单元（softmax、归一化、RoPE 等非 GEMM），12GB LPDDR5X-9600、307GB/s 共享带宽。证据等级分层：FPGA（VCU128、50MHz）已启动 Linux 6.12 并逐 token 跑 Qwen3.5-9B；28nm 测试芯片已布局布线签核；「32 个 Agent 各 44 tok/s、$0.0055/百万 token、9 倍于 M4 Mac mini」是 FPGA 校准的 4nm 模型投影，非硅实测，作者在报告中明确标注。
💡 点评：机制上值得看的是统一虚拟内存消除了 CPU↔加速器的拷贝与地址翻译双份维护，这正是 Agent 本地推理（多并发、长上下文、频繁小算子）与数据中心大 batch 的分水岭；非 GEMM 向量单元与矩阵单元同 tile 也是对「向量尾巴瓶颈」的正面回应。但 4nm 数字全部是投影、CPU 还是 Rocket 级，净收益要等流片或至少乱序核版本；已记入周度研究候选。

② **Tenstorrent 估值档案 12 月 27 日更新：$6.2B 估值对 Cerebras 市值比降至约 0.19x，tt-metal 开放 issue 8760 个**
链接🔗 https://thebenchmarque.com/articles/tenstorrent-company-profile
🎯 概要：第三方机构档案 12 月 27 日更新：Tenstorrent 10 月以 $6.2B 投后估值完成 $1.5B E 轮，Cerebras 12 月 24 日市值 $31.91B 后两者比值约 0.19x；其可直接购买的硬件线（Blackhole p100a $999、p150 $1,399、Galaxy 6U $110,000）与 RISC-V IP 授权（TT-Ascalon、LG/Hyundai/Bosch/Rapidus 2nm 等）构成双线；12 月 27 日 tt-metal 仓库开放 issue+PR 共 8760 个（issue 5920、PR 2840）。证据等级：第三方深度档案（21 天窗），估值与客户为转述、仓库计数为可核查的公开数据。
💡 点评：这条只作市场坐标、不作技术结论：可买硬件+IP 授权的组合是 RISC-V AI 公司里少见的「双现金流」结构，但 8760 个开放 issue 与昨日 tt-metal 日更的重心（布局原语、数值契约）互为注脚——软件栈完成度仍是其估值折价的主要变量。数字口径为第三方估算，不与实测混排。

## 二、🏗️ 体系架构与微架构

③ **香山昆明湖 V3 IOMMU 集成缺陷：AXI5 原子写被降级为普通覆盖，且 dsMasterNode 绕过 IOPMP**
链接🔗 https://github.com/OpenXiangShan/XiangShan/issues/7468
🎯 概要：12 月 27 日前后新增 issue（kunminghu-v3 分支，WITH_IOMMU=1 仿真配置）：OpenIOMMU 宣称硬件原子 PTE A/D 与 MRIF 更新并发出 AXI5 AWATOP=0x13（AtomicStore SET），但 IommuLazy/SimMMIO 把原子语义丢弃、降级为普通 AXI4RAM 覆盖写，可破坏并发的 PTE A/D 与 MRIF 位更新；同时 iommu.dsMasterNode 直连 deviceMemXbar、绕过 ChiselIOPMP，即使 IOPMP 配置为拒绝全部 DRAM 访问，IOMMU 仍可读 DDT/PTE、写 A 位与 Fault Queue 记录。报告者附全核仿真复现日志。证据等级：开源 RTL issue + 仿真复现，非硅实测，未见修复合入；且缺陷在仿真集成层（src/test），不直接等同于流片 SoC 集成。
💡 点评：要分清两层：AWATOP 降级是验证环境失真（会掩盖或误报真实原子行为），dsMasterNode 绕 IOPMP 若在真实 SoC 集成中同构存在则是隔离性问题。服务器平台规范对 IOMMU+IOPMP 的要求正在收紧，这类「DMA 路径是否全覆盖 PMP」的审计应成为 RISC-V 服务器 SoC 的标准检查项，而非靠 issue 发现。

④ **香山昆明湖 V3 预取过滤器跨上下文保留已翻译物理地址：SFENCE/特权切换后仍向已撤销地址预取**
链接🔗 https://github.com/OpenXiangShan/XiangShan/issues/7451
🎯 概要：12 月 25 日新增 issue：MemBlock 把延迟 SFENCE/HFENCE 与 CSR 翻译上下文状态连到 DTLB，却未给 PrefetcherWrapper 提供地址上下文失效接口；多级预取过滤器（SMS、Berti 等）以短 VA 哈希为键缓存已翻译 PA，在 SFENCE.VMA、satp/ASID/VMID 切换、特权转换或 PMP/PBMT 更新后仍复用旧 PA，且不做 TLB/PMP/PBMT 复核，可向已被撤销、未映射或 PMP 拒绝的物理地址发出预取。证据等级：开源 RTL issue + 代码路径分析，kunminghu-v3 分支，非硅实测。
💡 点评：与昨日 prefetch.w 权限绕过同属一类：预取路径的权限与翻译一致性。x86/ARM 高性能核对预取器与 TLB shootdown 的耦合有二十年踩坑史，RISC-V 服务器核正在逐项补课；机制上，凡缓存翻译结果的旁路结构（预取器、stride 预测、缓存维护队列）都必须与主 TLB 同步失效，这是可推广到所有国产高性能核的审计清单项。

⑤ **香山 OpenLLC 丢弃 CHI 错误字段：DRAM 总线错误被静默吞掉**
链接🔗 https://github.com/OpenXiangShan/XiangShan/issues/7431
🎯 概要：12 月 25 日新增 issue（kunminghu-v3，XSCache OpenLLC 默认 SoC 配置）：OpenLLC 的 RXDAT/RXRSP 不携带 respErr、poison、dataCheck 字段，DRAM refill 的 CHI 错误信息在 LLC 处被丢弃、不向 CoupledL2 传播，下游无法感知数据已中毒或传输出错；报告者指出同仓 CoupledL2 与 RERI 侧正在补齐错误传播，OpenLLC 是缺口。证据等级：开源 RTL issue + 代码引用，非硅实测。
💡 点评：RAS 是服务器 CPU 与消费级核的分界线之一，错误传播链断一环，整机的故障定位与毒数据隔离就失效。昨日 NEMU 参考模型过严、今日 LLC 错误被吞，说明香山生态的验证重心正从功能正确扩展到错误路径正确——这恰是进数据中心前必须过的关，公开 issue 的密度本身是可审计性的证据。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑥ **Weft 编译器论文：同一 Triton 扩展生成 x86 与 RISC-V kernel，SG2044/K1/K3 上几何平均快 1.54–1.83 倍**
链接🔗 https://arxiv.org/html/2612.40002
🎯 概要：arXiv 12 月 25 日（cs.PL，论文 14 天窗）：Weft 把 kernel 组织决策（存储、布局、向量/矩阵指令选择）做成可编程的逻辑作用域，编译器对 x86 与 RISC-V 分别选实现，并证明逻辑值划分保持数值与可观测语义。543 组算子-平台对照、四颗 CPU 上生成 kernel 对生产库的逐目标几何平均加速 1.32–1.83 倍，其中算能 SG2044 1.60 倍、进迭时空 K1 1.54 倍、K3 1.83 倍、x86 1.32 倍，476/543 组更快；8 组 llama.cpp 部署 prefill/decode 几何平均 1.27/1.14 倍。证据等级：论文实测（真实硅片平台，含三颗 RISC-V），基线为优化库引用实现，非同功耗整机对比。
💡 点评：这是近期少见的「RISC-V 增益大于 x86」的同框架对照——机制解释是 RISC-V 向量/矩阵软件栈的历史包袱更轻、生产库基线更弱，可编程组织更容易挖到收益；但这也意味着增益部分来自基线差距而非 ISA 本身，差异不直接等于架构优势。真正可迁移的结论是：矩阵扩展（IME 等）落地后，编译器组织层决定能兑现多少峰值。已记入周度研究候选。

⑦ **Tenstorrent tt-metal v0.86.0-dev20261227 日更：标量优先整数比较与 tt-train GRPO**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261227
🎯 概要：12 月 27 日开发版日更：TT-NN 侧 int32/uint32 的 ge/le/eq 比较改为标量优先精确实现，tt-train 侧加入 GRPO 多轮工具调用与 calc-gsm8k 示例、解耦 TIS。证据等级：官方仓库 release 记录（开发版，无性能数字）。
💡 点评：连续日更的重心从布局原语延伸到数值精确性（标量优先比较）与训练侧 Agent 工具调用，与⑥的「组织与数值契约决定兑现率」同向。无实测数字，不作性能结论；与②的 8760 个开放 issue 合看，迭代速度与积压规模同时处于高位。

## 四、📊 趋势洞察

**验证从功能正确扩展到错误与权限路径。** 本期③④⑤三条香山 issue 分别落在 IOMMU 原子与 IOPMP 覆盖、预取器翻译一致性、LLC 错误传播，加上昨日 prefetch.w 与 cbo.zero，缺陷面已系统性地覆盖「无副作用指令、旁路结构、错误通道」三类最易漏的角落。对要进服务器的 RISC-V 核，这组公开审计比任何峰值宣称都更能说明成熟度进程。

**软件组织层成为 RISC-V 兑现 AI 算力的决定变量。** ⑥ Weft 在三颗 RISC-V 硅片上拿到高于 x86 的同框架增益、⑦ tt-metal 日更继续补数值契约、① Elberta 用统一虚拟内存消除拷贝，三条独立证据指向同一层：矩阵/向量峰值已不稀缺，编译器组织、布局与数据搬运决定端到端净收益。评估新核时应要求同框架、同基线的对照，而非 TOPS 标题。

**假期静默期的信噪比来自一手记录而非发布。** 本期无大算力硅片发布，入选条目是开源仓库 issue、论文实测与技术报告，且每条都能分清硅实测/FPGA/投影/转述的证据等级。标题数字（44 tok/s、$6.2B、1.83 倍）都必须带着口径读——这是本期所有条目共同的阅读纪律。

## 📡 信源状态

采集器 28/28 源成功（Phoronix、CNX Software、ServeTheHome、SemiAnalysis、ChipsAndCheese、RISC-V International、arXiv、GitHub 等均正常返回），原始 96 条经时间窗与 seen 去重（移除旧闻 62、已见 28）后 6 条：XIAO CH32X035 为 MCU 小板按大算力范围排除，sail-riscv 0.17/0.17.1 已于 12 月 14 日入选、LLVM 23.1.7 为通用发布，均手动去重。webcheck 补充核查 SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（集微网/芯东西/半导体行业观察）与 SemiAnalysis 官网：SemiAnalysis 无新的 RISC-V 专题（GPT-Ada/GDPx 为 12 月 21–22 日已报事件的二次报道）；海思 Hi3322V 已于昨日入选、其英文转述不重复；晶心 A45MP/N25F 打印机 IP 为嵌入式应用未收；其余厂商官网无新的大算力发布。实际入选 7 条，低于 12–15 目标，如实报数、不凑数。高价值论文⑥与开源 SoC①已追加记入周度研究候选清单。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-28_daily-rv-news_验证与编译.md（仓库归档由 08:15 归档任务统一上传）
