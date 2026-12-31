# 🖥️ 每日RISC-V速递-20261231-标准与实测

## 一、🔥 芯片与产品热点

① **BSC 发布 Sargantana 4.0 并力推欧洲主权 RISC-V 超算：单发射顺序核逼近 RVA23，八路乱序八核测试芯片瞄准 2028 年**
链接🔗 https://www.eetimes.com/barcelona-researchers-press-for-sovereign-risc-v-supercomputers/
🎯 概要：12 月 30 日 EE Times 报道 CHIPNATION 2026 现场交锋：SiPearl CTO Vincent Casillas 认为纯服务器 CPU 侧 RISC-V「还没到」，理由是客户不愿从 x86/Arm 迁移、企业软件移植难、服务器级韧性规范未完备，商业机会更在可加自定义指令的加速器；BSC 高性能计算机架构研究主管 Miquel Moretó 当场反驳，主张欧洲下一代超算应基于 RISC-V。技术更新为 Lagarto 家族开源处理器 Sargantana 4.0：64 位、单发射、顺序执行、SystemVerilog 实现，接近完整 RVA23 兼容，仅缺向量 LMUL>1；本版修复多项 bug，其中 25 项由 GitHub 外部贡献者发现或修复，此前已被 Eclipse Foundation 选入 OpenHW Foundation 工作组。实验室中四核经开源 mesh 与缓存互连在 FPGA 上启动 Linux，定位为大加速器的伴随控制器。BSC 与 Intel Foundry 的 Barcelona Zettascale Laboratory 已做 8 颗原型测试芯片：2025 年 Intel 3nm 测试芯片、2026 年 2 月提交 Intel 18A 双核测试芯片，现场演示硅片运行 Linux 与 Doom；后续八核（八路乱序核）测试芯片目标 2028 年，第四颗目标 2030 年。证据等级：媒体现场报道 + 机构自述；FPGA 启动与现场演示为实物展示，性能/功耗数字未披露。
💡 点评：这条的价值不在 Sargantana 本身的性能（单发射顺序核与服务器 CPU 相距甚远），而在它把欧洲路线之争摆到台面：加速器先行（Casillas）还是主权通用 CPU 必须自建（Moretó）。BSC 的可信度来自 100+ 人全栈团队与 Intel Foundry 工艺通道，但 2028 年八路乱序核才是真正的检验点；在那之前，「主权超算 CPU」仍是管线承诺，不是已交付硅片。与 x86/Arm 的差距不在 ISA，而在 Casillas 点名的三件事：迁移意愿、软件移植、韧性规范——这三件恰是 RVA23 与服务器平台规范要逐项补的。

② **《RISC-V 开源生态发展报告（2026）》12 月 30 日发布：标准落槌、平台制胜、AI 原生三大趋势，AME v0.6 称已过技术组投票**
链接🔗 https://news.sciencenet.cn/htmlnews/2026/12/577103.shtm
🎯 概要：中国科学院成都文献情报中心连续第二年发布该报告，构建宏观/技术/产业三大生态框架，数据源包括 RISC-V 国际基金会工作日志、GitHub 活跃度、论文专利与多家机构市场预测（标明口径差异）。三大趋势：其一标准落槌，2026 年 12 月 RISC-V 指令集手册获批 ISO/IEC 26791 国际标准，报告称其为首个进入国际标准体系的指令集架构，对车规、工控、航天与政府采购意味着可写入招标要求；其二平台制胜，客户关注点从运算性能扩展到可靠性、安全性、开发成本、供货与长期支持，全栈能力成「分水岭」；其三 AI 原生，IME/VME/AME 三条矩阵路线并行，报告称阿里达摩院牵头的 AME v0.6 已通过技术组投票、有望 2027 年 4 月成为国际标准，并以 Profile 机制做云边端差异化配置。治理数据：基金会 40 国 297 家机构会员，中国 76 家居首、高级会员占比 55%；60 个技术工作组负责人所属机构中国 11 家、美国 9 家。短板自陈：自定义扩展碎片化、基础软件需长期公共投入、高性能通用 CPU 企业尚未上市、盈利模式待验证。证据等级：智库报告经科学网转述；AME 投票与 2027 年 4 月时间表为报告单方说法，未见基金会原文核对，作线索处理。
💡 点评：ISO/IEC 26791 的意义应按报告自己的限定理解：它解除的是长周期系统与公共采购的合规顾虑，不直接带来性能或生态迁移。真正值得盯的是 AME 时间表若属实，矩阵扩展三线并行将在 2027 年迎来第一条收口线——但在基金会 ratified 清单出现之前，IME/VME/AME 仍是草案竞争，厂商「支持矩阵扩展」宣称需逐条问清是哪条路线、哪个版本。

③ **北京日报评论：2025 年中国 RISC-V 芯片出货占全球 46%、产值仅占全国 IC 设计业销售额 3.1%，「规模之后拼标准话语权」**
链接🔗 https://xinwen.bjd.com.cn/content/s6b3322cfe4b0e42f8f04bc5b.html
🎯 概要：12 月 29 日北京日报客户端原创评论给出两组数字：2025 年中国 RISC-V 芯片出货量占全球 46%，产值仅占全国 IC 设计业销售额的 3.1%，据此判断「产业规模做起来了，但产值贡献仍然偏低」。文章列出四道关卡：软件底座（编译器、工具链、操作系统、行业模型需持续打磨）、标准话语权、交付能力、规模应用，并给出检验标准——「只有当客户愿意把它放进数据中心、放进整车平台，RISC-V 才算真正跨过规模化门槛」。北京侧进展包括香山开源高性能处理器系统、如意原生操作系统与北京 RISC-V 数字基础设施创新中心。证据等级：党媒评论，数字为转述口径（与 12 月上海产业大会披露同源），出货/产值统计方法未在文中展开。
💡 点评：46% 与 3.1% 的落差本质是产品结构问题：出货主力在低单价 MCU/嵌入式，高价值的服务器/汽车/AI 主处理器尚未放量。这与②报告「高性能通用 CPU 企业尚未上市、盈利模式待验证」互为印证。判断拐点不看总出货，看高单价品类（数据中心、整车、AI 加速）里 RISC-V 主处理器的实际导入——这也是本速递坚持大算力口径的原因。

## 二、🏗️ 体系架构与微架构

④ **OpenSBI 1.10 发布：新增 RISC-V Worlds 扩展支持与进迭时空 K3 平台，domain 隔离与 MPXY 通道绑定收紧**
链接🔗 https://github.com/riscv-software-src/opensbi/releases/tag/v1.10
🎯 概要：12 月 30 日 OpenSBI 发布 v1.10。通用变更包括：MPXY 通道访问绑定到所属 domain、hart 保护抽象扩展至 ID 配置、平台可覆写本地 TLB 操作、引入 domain 初始化顺序与 domain notifier 基础设施、固件二进制加固定 128 字节头、新增 RISC-V Worlds ISA 扩展支持、HART 到 domain 的分配原子化、domain 切换保留 hypervisor 与 VS 状态、mailbox 通道引用计数与可增长 heap、LibFDT 升至 v1.8.1。平台新增 Metanoia MT2824、进迭时空 SpacemiT K3、Anlogic DR1V90；驱动侧扩展 IMSIC/APLIC 的 M-mode 中断处理，新增 RPMI MPXY 日志服务组（实验性）与 MPXY RPMI domain bridge。证据等级：上游官方 release 说明（软件状态自述）。
💡 点评：OpenSBI 是服务器级 RISC-V 的固件地基，这版的关键词是「隔离」：Worlds 扩展、domain 绑定、切换时保留虚拟化状态，都是把多租户/机密计算的边界往固件层下沉。K3 进入上游 OpenSBI 平台列表，意味着进迭时空的启动链进一步主线化——对国产高性能核而言，上游固件支持是比单次跑分更耐久的生态资产。注意 RPMI 日志服务仍标实验性，量产采用需等其稳定。

⑤ **香山 BPU 合入 pTAGE 成对预测器：一次 SRAM 读给出整组两块预测，目前只喂性能计数器、IPC 不变**
链接🔗 https://github.com/OpenXiangShan/XiangShan/pull/7279
🎯 概要：12 月 29 日 OpenXiangShan/XiangShan 合并 PR #7279，引入 TAGE 风格的 pTAGE 预测器：每条表项保存一个预测组——第一个块加上学得的后续条件块；以前一组起始 PC 与折叠路径历史提前一组索引，一次 SRAM 读同时给出成对两块；第二块仅在该对连续预测正确 10 次后才输出，规则与 XS-GEM5 的 PairTAGE 相同。BPU 在 ahead BTB 旁实例化 pTAGE 并以 fast train 训练，但第一块仍来自 ahead BTB 与 micro TAGE，pTAGE 的块目前只进入性能计数器，不参与前端取指；重定向或 s2/s3 覆写时在飞查询既不预测也不训练，调试断言校验 s1 所用查询确由真实前驱组索引。证据等级：开源 RTL 仓库 PR 说明（设计自述，无性能数据）。
💡 点评：这是典型的「先观测、后启用」微架构推进：成对预测的收益要先用计数器量化命中率与覆盖率，再决定是否让它驱动取指。香山近期多条动态（昆明湖 V3 缺陷、ACT4 合规轮次）与此合看，项目重心明显在验证与可观测性而非堆新特性——对开源高性能核，这比再涨一档 SPEC 数字更决定其可被产业采用的上限。

⑥ **香山 NEMU 统一打包 4 位矩阵访存路径：修复独立/REF 两种执行在不连续映射下访问不同物理地址的隐患**
链接🔗 https://github.com/OpenXiangShan/NEMU/pull/1393
🎯 概要：12 月 29 日 NEMU 合并 PR #1393，把 INT4、UINT4、NVFP4、MXFP4、MXINT4 五种打包 4 位格式的矩阵 load/store 统一走普通 AME 矩阵访存路径（含 MMU、HostTLB、物理内存访问与 AMU 分发）。此前专用路径在独立执行时逐字节翻译、REF 执行时只翻译基地址并假设物理映射连续，映射不连续时两种执行会访问不同物理地址，且绕过此前引入的矩阵页预检。统一后 PAGE_CHECK 开启时预检每个被访虚拟页的权限、PMEM 覆盖与映射连续性，页故障在数据传输前中止；关闭时软件必须保证全足迹物理连续。本地针对性回归 26/26 通过（五种构建配置，含 MPT、PMPTable 权限用例与 REF 字节精确回滚）；CI 性能汇总显示解释器 MIPS 变化在 -0.65%~+0.03% 量级。证据等级：开源模拟器 PR + 本地回归记录（仿真工具正确性，非硅实测）。
💡 点评：4 位打包格式是 LLM 推理量化的主力（NVFP4/MXFP4），矩阵访存在页边界与权限上的语义必须与普通访存一致，否则 difftest 的 REF 对比会失去意义——这正是该 PR 修的根子。代价是 PAGE_CHECK 关闭时不再支持跨不连续映射的打包传输，把连续性责任明确推给软件；这是取舍而非纯收益，写进文档比藏着好。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑦ **进迭时空 K3 上 llama.cpp D128 split-KV 快路径实测：Qwen3-4B 解码延迟 134.93→125.15 ms/token（-7.24%），输出逐字节一致**
链接🔗 https://github.com/spacemit-com/llama.cpp/pull/171
🎯 概要：12 月 29 日 spacemit-com/llama.cpp 合并 PR #171，为 K3 上 DK=DV=128 的四行 split-KV 组补快路径：复用既有 D256 路径处理完全可见、无偏置的 tile，只做分段 K 转置并原地读 V，避免把 V 拷进 scratch；在 2048 可见 key、36 层、8 个 KV 头场景下每步省去 9216 次 16KiB V tile 拷贝（逻辑拷贝估算）。单块 K3 Com260、Qwen3-4B Q4_0、8 worker 实测：2048 token KV 状态下中位同步解码延迟 134.93→125.15 ms/token（-7.24%，30 样本/臂，ABBA 配对）；2 worker 下 316.93→278.10（-12.25%）；512 深度下 -2.84%（8 worker）；64 token prefill 在测量波动内、无加速宣称。正确性：算子套件 43/43、A/B 输出逐字节一致、贪心 id 与 logits 全匹配；作者同时披露初始集成轮次 3/96 NaN（双后端均现、根源未确认）与工具链覆盖限制。证据等级：厂商仓库 PR + 真硅单板配对实测，原始日志与哈希随 PR 附件归档；单模型单量化配置，不外推。
💡 点评：这条的可贵之处是证据纪律：配对设计、样本数、MAD、失败轮次与「不宣称 prefill 加速」都写在明处，7.24% 因此可信但边界清晰——它优化的是长上下文解码的访存拷贝，不是矩阵峰值。对照 x86/Arm 侧同类优化，RISC-V AI 栈的差距正从「有没有 kernel」转向「kernel 是否有可复现的性能证据」，这类 PR 是差距收窄的直接样本。

⑧ **进迭时空 spacemit-ep 合入 K 分块与 Split-K 统一调度：IME1/IME2/RVV 三路径同框，K3-X100 上 resnet18_int8 +12.91% 且零回归**
链接🔗 https://github.com/spacemit-com/spacemit-ep/pull/35
🎯 概要：12 月 29 日 spacemit-com/spacemit-ep 合并 PR #35，在 K1（IME1 + RVV VLEN=256）、K3-X100、K3-A100 上统一 K 分块与 Split-K 调度：补齐 K1 的 IME1 INT8 K-chunk 内核（mmt4d m8n8k4 与 3x3 direct_conv2d）、RVV VLEN=256 手调 FP16/FP32 K-chunk 累加内核（带 VLA 回退），Roofline 代价模型统一覆盖三款目标并计入 Split-K 二阶段启动与跨簇屏障开销，避免小规模 SE/INT8 误触发；同时修复 Split-K/Split-IC 中 fiber 迁移导致的 shared_buffer 并发竞态。验证：K3-A100 全量 EP-benchmark 219/219 性能 + 73/73 精度通过；K3-X100 10/10 性能通过（resnet18_int8 +12.91%、resnet50_int8 +5.25%、yolov6s_int8 +3.93%，无 ≤-1.5% 回归）；K1-A60 16/16 FP16 + 16/16 INT8 性能与 17/17 精度通过。证据等级：厂商仓库 PR + 真硅硬件单测与基准记录（自测口径，基准集为自有 EP-benchmark）。
💡 点评：与⑦合看，进迭时空的软件打法是「矩阵扩展（IME1/IME2）与 RVV 向量同框调度」——这正是矩阵标准未收口期的务实路线：不押注单一扩展，用代价模型在运行时选路。竞态修复提示 Split-K 并行化在 fiber 调度模型下的隐蔽成本，这类 bug 只在真硅全量基准扫掠中暴露，说明其验证强度在提升。数字为自有基准自测，与第三方可比性有限，引用时须带口径。

## 四、📊 趋势洞察

**一、标准与话语权成为本期主线，性能数字退居其次。** ①的欧洲主权之争、②的 ISO/IEC 26791 与 AME 时间表、③的 46% 对 3.1% 落差，三条从不同地域指向同一判断：RISC-V 的下一阶段竞争不在 ISA 本身，而在标准采纳、合规验证与高价值品类导入。谁能在矩阵扩展收口（AME/IME/VME）与服务器平台规范上把规则定下来，谁就握有下一轮生态的定价权；出货规模本身不自动兑换为产业实力。

**二、固件与验证是高性能 RISC-V 的「隐形基建」，本期密度罕见。** OpenSBI 1.10 的 domain/Worlds 隔离（④）、香山 pTAGE 的先观测后启用（⑤）、NEMU 矩阵访存语义统一（⑥），都不是发布会型新闻，却决定了多租户隔离、分支预测演进与 difftest 可信度这些服务器级门槛。开源阵营把工程重心压在可观测性与正确性上，是其走向产业采用的必要补课。

**三、AI 加速的证据标准正在抬升。** ⑦⑧两条进迭时空 PR 都给出配对实测、样本数、回归守卫与失败披露，性能宣称带明确边界（单模型、单量化、自有基准）。这与厂商 TOPS 宣称形成对照：RISC-V AI 栈的可信度将由这类可复现的 kernel 级证据累积，而非峰值算力数字。矩阵三线未定之前，IME/RVV 同框调度是可落地的中间路线。

## 📡 信源状态

采集器 28/28 源成功（Phoronix、SemiAnalysis、ServeTheHome、CNX Software、ChipsAndCheese、RISC-V International、arXiv、GitHub 各仓等均正常返回），去重后 5 条：CNX 的 Rockchip RK3572 为 Arm 平台与大算力 RISC-V 无关、ESP32-P4 x86 模拟器为 MCU 小芯片，均按范围排除；Tenstorrent tt-metal v0.86.0-dev20261230 日更 release 仅有标题无变更说明，未入选。webcheck 补充核查 SiFive（官网博客最新为 12 月 1 日，无近 3 天新发布）、Tenstorrent（博客页返回客户端异常，改以 GitHub release 核查）、Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（芯东西/半导体行业观察/集微网方向检索）与 SemiAnalysis 官网：SemiAnalysis 无新的 RISC-V 专题（GPT-Ada/GDPx 仍为 12 月 21–22 日已报事件的二次报道）；海思 Hi3322V 已于 12 月 27 日入选、不重复；其余厂商官网无新的大算力发布。实际入选 8 条，低于 12–15 目标，如实报数、不凑数。高价值芯片①已追加记入周度研究候选清单。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-31_daily-rv-news_标准与实测.md（仓库归档由 08:15 归档任务统一上传）
