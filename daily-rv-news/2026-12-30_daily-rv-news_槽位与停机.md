# 🖥️ 每日RISC-V速递-20261230-槽位与停机

> 本期实际入选 7 条，低于 Top 12–15 目标，不凑数。采集器 28/28 源成功、原始 95 条经时间窗与 seen 去重（移除旧闻 65、已见 23）后仅 7 条，其中 ESP32-S31 智能家居面板为 MCU/IoT 排除、ISA 手册两版仅文档导航修正、LLVM 23.1.8 无 RISC-V 专属内容、Chiral 论文摘要无 RISC-V 实现（GPU kernel+28nm 综合）均未收；仅 tt-metal 日更与 RAN/K3 论文入选。补充核查厂商官网、中文源与 SemiAnalysis 官网后，补入太平洋科技年度盘点、香山两条新 issue、QEMU IOMMU 补丁与 RISE Developer Cloud。假期大算力硅片发布继续静默，本期主线是「进槽方式」与正确性审计。

## 一、🔥 芯片与产品热点

① **太平洋科技年度盘点：RISC-V 的 2026 年——出货 91.35 亿颗的均价被 GPU 主导，主处理器增量在消费电子**
链接🔗 https://notebook.pconline.com.cn/2188/21883066.html
🎯 概要：12 月 29 日前后发布的深度盘点（深度分析窗）：据 The SHD Group 2026 年 4 月预测，含 RISC-V 核的 SoC 2026 年出货 91.35 亿颗、销售额 1203 亿美元、均价 13.17 美元，但计数口径是「含核即计一件、整颗芯片售价全计」——5470 万颗含 RISC-V 核的 GPU（每套 10–40 个核做启动/管理）贡献新增销售额 46%，剔除 GPU 后其余芯片均价反而从 4.51 涨到 4.93 美元。按功能算，RISC-V 主处理器 SoC 从 7.42 亿增至 11.58 亿颗，新增约 4.2 亿颗中消费电子占 78%，计算领域仅多 3590 万颗却贡献近三分之一新增销售额。文中还给出服务器侧三条进槽路径：BMC 管理芯片（赛昉 JH-B100 已量产交货）、智能网卡（益思芯 C3000 双 100G 已点亮、2027 年 1 月送样）、存储控制器（群联 aiDAPTIV+ 用晶心 N25F），以及蓝芯 LX500 获超 20 万片订单但日常业务规模仍小、含跨年度储备。证据等级：媒体深度分析 + 机构预测 + 公司披露转述，非实测；SHD 数字为 4 月预测、非全年实际。
💡 点评：这篇的价值不在数字本身，而在把计数口径拆开：含核出货、主处理器出货、IP 授权/权利金是三本账，混算会同时高估数据中心渗透与低估均价。对大算力规划的启示是进槽顺序——先 BMC/网卡/存储控制器等不要求主机软件迁移的槽位，再争通用 CPU 槽位；且 20 万片订单要拆日常业务与储备，不能直接读作部署规模。

② **Tenstorrent tt-metal v0.86.0-dev20261229 日更：Compute 2.0 与旧 API 混用改为构建失败**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261229
🎯 概要：12 月 29 日开发版日更：Compute 2.0 与 legacy compute API 混用时直接 fail the build（PR 67177）；Quasar 修复 bf16 softplus 在 -O2 下编译（PR 71646），Wormhole silu/swish/swiglu 在 x∈[-91.9,-87.34] 区间 flush-to-zero（PR 71382）；Metalium 新增 torus express link 的 fabric graph builder 与 NoC 数据完整性诊断工具。证据等级：官方仓库 release 记录（开发版，无性能数字）。
💡 点评：连续日更从昨日的调试期契约检查走到今日的构建期硬隔离：API 迁移期最怕静默混用产生数值差异，把混用变成编译错误是把契约前移到最早可检阶段。Quasar 的 bf16 编译修复与 Wormhole 的 flush-to-zero 区间同批出现，提示新旧两代的数值语义仍在逐算子对齐，无实测数字不作性能结论。

③ **RISE Developer Cloud 首批真硅 CI 上线：100 块玄铁 A210 板、已抓四个真机 bug**
链接🔗 https://riseproject.dev/2026/12/16/building-the-risc-v-developer-cloud-first-boards-online-and-real-silicon-in-ci/
🎯 概要：12 月 16 日 RISE 官方进展（深度窗，此前未入选）：与 RISC-V International 共建 Developer Cloud，北美 OSU Open Source Lab 以达摩院捐赠的 100 块知合 A210 板（4×C920+4×C908、RVV 1.0、8GB/64GB）起步，5 块 bench 板已接入 GitHub Actions 跑 Yocto meta-riscv、Android 17 flash-and-boot、RISE GitHub Runners 三条流水线，首块上架板通过 45 分钟热应力（<37°C 无降频）；计划补进迭时空 K3 等 RVA23 平台，欧洲 Scaleway 已跑 EM-RV1 裸金属。真硅 CI 已抓四 bug：OpenSBI PMP 在内存压力下 fatal、Android warm-reboot eMMC 挂死、异构核 hwprobe 返回 -1、USB 串口重枚举。证据等级：官方项目博客 + 真机 CI 记录。
💡 点评：模拟器测不出电源时序、eMMC 复位与 bootloader 交接，真硅 CI 是生态成熟度的硬指标——抓到的四类 bug 全是集成层而非 ISA 层，与本期香山 issue 的分布一致。A210 先行、K3 补 RVA23 的顺序也说明：CI 覆盖先于 profile 覆盖，软件生态的瓶颈在板卡运维而不在指令集。

## 二、🏗️ 体系架构与微架构

④ **香山昆明湖 V3 新缺陷：分支误预测可取消已退休 store，用户态程序可永久停机**
链接🔗 https://github.com/OpenXiangShan/XiangShan/issues/7514
🎯 概要：12 月 28 日 19:20 UTC 新增 issue（kunminghu-v3，DefaultConfig）：64 条 store 等待全缓存 miss 的 load、load 返回后退休，约 320 条指令后一次分支误预测，VirtualStoreQueue 按 ROB age 取消 store 的比较在分支落后 store ≥160 个 ROB 项时反转，已退休 store 被当作更年轻而取消，队列 tail 移到 head 之后、不再接受新 store，后续 fence 永不完成，定时器中断也救不回（M-mode handler 挂在首条访存）。GSIM 仿真在 60–400 周期四种访存延迟下均停机，对照程序（差一条指令不触发误预测）均正常；报告者定位到 9 月 16 日 commit 引入、昨日已报的 ROB 提交宽度 8→4（PR #7303）使该缺陷更易触发，并附修复 diff（40 次停机运行修复后全部完成）。证据等级：开源 RTL issue + 周期仿真复现，非硅实测，修复未见合入。
💡 点评：这是本月香山缺陷中最严重的一类——不需要虚拟化、不需要特权模式，纯用户态标量代码即可停机，且与昨日 ROB 重构直接相关：宽度收窄改变了队列排空速率，把潜伏的 age 比较反转推到可达。age 计数器回绕/反转是乱序核的经典坑，x86/ARM 都有长期防护；评估开源核成熟度时，这类「已退休状态被投机取消」的缺陷权重远高于峰值 IPC。已记入周度研究候选。

⑤ **香山 Bitmap 检查缓存不一致：BCLEAR 不清 PtwCache.l0BitmapReg，权限收回后仍放行**
链接🔗 https://github.com/OpenXiangShan/XiangShan/issues/7512
🎯 概要：12 月 28 日 17:22 UTC 新增 issue（kunminghu-v3，同影响 v2）：Bitmap Check 有两份缓存——BitmapCache 在 mbmc.BCLEAR 时清 bcv，但 PtwCache.l0BitmapReg（64 sets×4 ways×8 PTEs）从不读 BCLEAR、只在 l0Refill 时按 set/way 清；L0 命中且 l0BitmapReg=1 时直接 clean hit、完全跳过 BitmapCheck。M-mode 把某物理页 bitmap 从 0（允许）改 1（禁止）并脉冲 BCLEAR 后，冷 dtlb_st/itlb 的后续 store/取指仍命中陈旧通过位、不报 Access Fault；别名 VA 加定向 SFENCE.VMA、G-stage onlyStage2 驻留两种情形同样漏。证据等级：开源 RTL issue + 仿真复现程序，非硅实测。
💡 点评：与④同为「状态有两份、失效只清一份」的结构性问题：权限类缓存的失效语义必须覆盖所有副本与在途流水级，否则收回权限只是名义动作。对服务器场景，bitmap 检查若用于隔离/安全分区，这种陈旧放行直接击穿隔离假设；修复方向是 BCLEAR 全清 l0BitmapReg 并冲刷在途检查，而非逐项补漏。

⑥ **QEMU RISC-V IOMMU 补丁 v2：有线中断数可配置，为进迭时空 K3 单中断建模**
链接🔗 https://patchew.org/QEMU/20261228102045.34835-1-w1355457260@gmail.com/
🎯 概要：12 月 28 日 QEMU 补丁 v2（已获 Reviewed-by）：riscv-iommu-sys 此前固定暴露 4 条有线中断并以 ICVEC 0x3333 广告 4 个向量，但进迭时空 K3 的 T100 IOMMU 只有 1 条，固定计数会虚占 APLIC 源并向软件谎报向量数；补丁新增 irq-count（1–4，默认 4）与 icvec-avail-vectors 属性、做一致性校验，virt 与 server_platform_ref 行为不变。证据等级：上游补丁邮件 + 评审记录，未合入。
💡 点评：小补丁折射大问题——真实 SoC 的 IOMMU 中断拓扑并不统一，模拟器若按理想平台建模，驱动在 QEMU 上调通、到真硅上错位。这与③真硅 CI 抓集成 bug 是同一主题的两面：平台差异必须显式建模，不能靠默认值掩盖。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑦ **RAN/边缘 AI 共享硅论文：两块进迭时空 K3 实测 OpenAirInterface 解码，调度与布局反转核型排名**
链接🔗 https://arxiv.org/abs/2612.41597v1
🎯 概要：12 月 24 日 arXiv 预印本（论文窗）：研究基站硅片在无线 PHY 与边缘推理间共享时加速接口应暴露什么信息——三台 testbed、五种接收机分区实测加处理器仿真；解码卸载后主机准备输入的时间与等解码器相当；在两块 SpacemiT K3 板上跑两种 RISC-V 实现的 OpenAirInterface 解码器，改解码调度与内存布局即可反转两种核型的排名；40MHz 回放下以平均输入功率 14.86W 维持每 slot 一个已验证输出。作者提出 O-RAN AAL 四项扩展：能力发现、有界准入、buffer 所有权、决策新鲜度；中等负载下派发前查输入年龄比仅交付时过滤过期输出省 59.6% 推理时间、但有效决策少 12.0%。证据等级：arXiv 预印本 + 真机板卡实测（K3）+ 仿真，未同行评审；无 x86/ARM 同口径对照。
💡 点评：对 DSP/NP 子主题这是少见的真机数据：排名被调度与布局反转，说明在 K3 这类集成核上软件组织方式的权重不亚于核型本身，单看 TOPS 或核参数会误判。59.6% 省时换 12.0% 有效决策的取舍也提醒：共享硅的接口设计（新鲜度、准入）是系统级变量，不是 kernel 优化能替代的。已记入周度研究候选。

## 四、📊 趋势洞察

**进槽顺序比替代叙事更可操作。** ①的计数拆解与服务器三槽位（BMC、网卡、存储控制器）、③真硅 CI 先覆盖 A210 再补 K3，共同指向同一现实：RISC-V 先进入不要求主机软件迁移的位置，通用 CPU 槽位是最后、也最难的一步。用含核出货量论证数据中心渗透会系统性误判。

**正确性审计的缺陷面从虚拟化扩展到投机与权限缓存。** 昨日 TLB 死锁、今日④已退休 store 被误预测取消、⑤权限收回后陈旧放行、⑥平台中断拓扑建模——缺陷不再集中于单一模块，而是「状态副本与失效语义不一致」的跨模块模式。开源核的公开审计密度正在成为比峰值宣称更硬的成熟度信号。

**软件组织方式的权重被真机数据反复放大。** ⑦调度与布局反转核型排名、②API 混用改构建失败、③真硅 CI 抓集成 bug：三条不同来源都表明，当前阶段决定交付质量的是软件栈与验证基础设施，而非 ISA 差异本身。差异不等于优势，净收益要看整条链路。

## 📡 信源状态

采集器 28/28 源成功（Phoronix、CNX Software、ServeTheHome、SemiAnalysis、ChipsAndCheese、RISC-V International、arXiv、GitHub 等均正常返回），原始 95 条经时间窗与 seen 去重（移除旧闻 65、已见 23）后 7 条：ESP32-S31 面板为 MCU/IoT 排除，ISA 手册两版仅文档修正，LLVM 23.1.8 无 RISC-V 专属内容，Chiral 论文无 RISC-V 实现未收。webcheck 补充核查 SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（集微网/芯东西/半导体行业观察）与 SemiAnalysis 官网：SemiAnalysis 无新的 RISC-V 专题（GPT-Ada/GDPx 仍为 12 月 21–22 日已报事件的二次报道）；晶心 A45MP/N25F 为 12 月 22 日打印机 IP、嵌入式应用未收；其余厂商官网无新的大算力发布。实际入选 7 条，低于 12–15 目标，如实报数、不凑数。高价值条目④⑦已追加记入周度研究候选清单。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-30_daily-rv-news_槽位与停机.md（仓库归档由 08:15 归档任务统一上传）
