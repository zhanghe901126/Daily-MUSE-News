# 🖥️ 每日RISC-V速递-20261226-正确性优先

> 本期实际入选 9 条，低于 Top 12–15 目标，不凑数。采集器 28/28 源成功、去重后仅 2 条：Phoronix 的 Linux 7.5 RVA23 报道与昨日已报的 RVA23U64 hwprobe 合入为同一事件，手动去重不重复入选；另一条为 tt-metal 开发版。补充核查厂商官网、中文源与 SemiAnalysis 后，补入 12 月 24 日仍在 3 天新闻窗内、昨日未入选的国内团队进展。圣诞假期大算力硅片发布继续静默。

## 一、🔥 芯片与产品热点

① **芯际无限与舜行奇点合作：RISC-V 端侧算力打通机器人关节控制，V1000 称已流片**
链接🔗 https://www.eetrend.com/content/2026-12/63797dca-8546-47a1-b78a-82aa0da68f54-100606911.html
🎯 概要：12 月 24 日双方宣布战略合作，聚焦具身机器人「大脑—小脑—关节」分层架构联合适配：舜行奇点提供关节模组、力控机械臂与工程验证，芯际无限提供自研 RISC-V 芯片平台、工具链与软硬件适配。报道称其机器人关节控制芯片已量产、中端算力芯片在头部具身智能企业量产验证、高端算力 V1000 已进入流片。证据等级：媒体报道转述厂商宣称，V1000 的核数、工艺、算力与回片时间均未披露。
💡 点评：值得记的是分工形态而非合作口号——RISC-V 在具身侧的切入点是关节控制与端侧算力的确定性链路，不是与 GPU 拼峰值。V1000 流片在回片实测前只作线索，不计入大算力供给。

② **算能 SG2042 固件加入 PCIe KCS 管理通道，IPMI 上报 PCIe 拓扑**
链接🔗 https://github.com/sophgo/edk2-platforms/commit/9eed1d8ec4ef5bd89a1af0109c6c4a0bad036126
🎯 概要：12 月 24 日 sophgo/edk2-platforms 合入提交，基于 ManageabilityTransportLib 增加 AST2600 PCIe KCS 传输，在 ReadyToBoot 时收集 PCIe 拓扑并通过 IPMI 命令 0x30 与 0x54 上报，在 SRA1-20 板上启用，提交称已在该板 RELEASE 构建验证。证据等级：开源固件提交（构建验证，非整机带外管理实测）。
💡 点评：服务器可管理性是 RISC-V 平台与 x86/ARM 服务器对标时最容易被低估的一环：BMC 通道、拓扑上报、固件身份这些「无聊」功能决定了能否进数据中心运维体系。SG2042 补 KCS 是平台成熟度信号，性能无关但采购相关。

③ **RevyOS 内核 7.3.y 批量合入 debian_defconfig，一次覆盖 8 个 RISC-V 平台**
链接🔗 https://github.com/revyos/linux/commits/revyos/7.3.y
🎯 概要：12 月 24 日 revyos/linux 合入 20 笔提交，新增 Debian riscv64 内核配置 debian_defconfig（基线 6.17.11），启用 EIC7700、SG2042、SG2044、K1、K3、DP1000、TH1520 与 A210 等平台，并加入跨/原生 CI 构建；同批修复包括 SpacemiT X100 上 RISC-V KVM 不信任 HTVAL 等。证据等级：开源仓库提交记录。
💡 点评：多平台共用一份发行版配置，是 RVA23 基线叙事落到工程层的样子：平台差异收敛到设备树与驱动，而不是每块板一份内核。覆盖名单里 SG2044、K3、DP1000 并列，也说明国内大算力 SoC 的软件维护正在被同一发行版统一承接。

## 二、🏗️ 体系架构与微架构

④ **香山双周报 118 期：TraceRTL 合入主线，XSAI 默认矩阵配置加入 NVFP4/MXFP4/MXINT4**
链接🔗 https://github.com/OpenXiangShan/XiangShan-doc/commit/a27b39e60b306c41dca9fbae991a9e02284a14ff
🎯 概要：12 月 24 日香山发布第 118 期双周报，专题 TraceRTL 已合入主线：用 NEMU/QEMU 预采集的指令踪迹（PC、编码、控制流、异常中断、访存地址）驱动 RTL，重命名、发射、分支预测、缓存、TLB 与预取器仍跑真实 RTL，DRAM 由内存模型模拟，对应论文入选 HPCA 2026。同期 XSAI 默认矩阵配置新增 NVFP4、MXFP4、MXINT4 与两种 MXFP8 块缩放矩阵乘加，XS-GEM5 增加 10 宽昆明湖 V5 探索配置；双周报给出 SPEC CPU2006 估算分（GCC16 int 61.13/fp 74.32，XSCC 69.23/79.11）。证据等级：项目官方双周报；SPEC 为估算分，非硅实测，编译器口径不同不可直接与商用核对比。
💡 点评：TraceRTL 把功能正确性与性能组件解耦评估，等于给微架构迭代加了一条快速通道——与昨日 NEMU JIT 是同一条「工具链速度决定迭代速度」的线。XSAI 默认开低精度块缩放格式，则是矩阵单元跟随 NVFP4/MX 格式演进的明确信号；估算分只看趋势，不作对标结论。

⑤ **昆明湖 V3 的 Sbuffer 支持预取，XS-GEM5 合入 Zfa 并修分支预测缺陷**
链接🔗 https://github.com/OpenXiangShan/XiangShan/pull/7217
🎯 概要：12 月 24 日 OpenXiangShan/XiangShan 的 kunminghu-v3 分支合入 PR #7217，为 Sbuffer（store buffer）加入预取支持；同日 XS-GEM5 合入 Zfa 支持、共享 L1D MainPipe skid buffer，并修复 ITTAGE、ABTB 与 TAGE 的 UpperBound 缺陷。证据等级：开源 RTL/模拟器提交，未附性能数据。
💡 点评：Sbuffer 预取是访存侧的细粒度优化，收益取决于 store 模式与预取准确率，无数据前不称优势；但它与 L1D ECC/RERI、前端 BPU 接口扩展同期推进，说明昆明湖 V3 正在做系统级收口而非单点刷分。

⑥ **玄铁 damo-rv-ats 合入覆盖点矩阵与 CI 回放，向量密码套件接入**
链接🔗 https://github.com/XUANTIE-RV/damo-rv-ats/pull/14
🎯 概要：12 月 24 日达摩院 RISC-V 架构兼容性测试框架 damo-rv-ats 合并 PR #14，新增各扩展的 CSV 覆盖点矩阵与数据生成器，把 zvkg、zvkned、zvknh、zvksed、zvksh 五个向量密码套件接入 make data，CI 增加 data-replay 用预生成激励回放十二个套件的同一批 ELF；框架当前覆盖 671 个指令用例，支持 QEMU、Linux 原生与裸机三条流程。证据等级：开源测试框架提交。
💡 点评：向量密码扩展是最容易「实现有、验证缺」的角落，覆盖点矩阵+CI 回放把兼容性从口头宣称变成可复现证据。对玄铁这类要进车规/服务器的 IP 线，验证资产的厚度本身就是竞争力的一部分。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑦ **进迭时空 llama.cpp 统一 Q6_K 的 IME2 打包：tile 体积降 22.06%，长上下文有回退**
链接🔗 https://github.com/spacemit-com/llama.cpp/pull/157
🎯 概要：12 月 24 日 spacemit-com/llama.cpp 合入 PR #157，让 MUL_MAT 与 MUL_MAT_ID 共用同一套 IME2 Q6_K 布局，完整 N32×K256 tile 从 8704 字节降到 6784 字节（-22.06%），此前 K3 只对输出头保留 Q6_K 紧凑布局、其余张量转 Q8_0。PR 给出 K3 实测：MiniCPM5-15B-A2.5B 的 PP128 127.27→129.14 tokens/s、TG128 13.38→13.58；同时记录长上下文 Qwen3.6 的 TG128 下降 3.02%，作者将性能项标为 FAIL。证据等级：厂商仓库 PR 自带 K3 硅上实测，含未达标项披露。
💡 点评：这是本期证据质量最高的一条 AI 数据：有硅、有前后对照、还主动披露回退。tile 体积 -22% 换来的吞吐只涨约 1.5%，说明 K3 当前瓶颈不在权重打包而在别处（带宽或调度）——矩阵扩展的净收益必须这样算，不能只报压缩率。

⑧ **进迭时空修 RVV VL256 点积 int16 溢出：1088 组压力用例从 515 组不一致到 0**
链接🔗 https://github.com/spacemit-com/llama.cpp/pull/162
🎯 概要：12 月 24 日同仓合入 PR #162，修复 ggml_vec_dot_q4_K_q8_K 在 RVV VL256 路径的 int16 溢出：32 个 4 位权重与 int8 激活的乘积累加最高可达 60960，超出 int16 范围，改动把水平归约加宽到 i32。PR 给出 K3 上 1088 组压力用例，修复前 515 组不一致、修复后 0 组。证据等级：厂商仓库 PR + 硅上压力测试数据。
💡 点评：量化 kernel 的归约位宽是 RVV 落地推理时最常见的正确性陷阱——VLEN 不同、分组不同，溢出边界就不同。515/1088 的不一致率说明这类 bug 不是边角，而是主路径；RVV 与 AVX/SVE 对比时，kernel 正确性覆盖应与吞吐同等计分。

⑨ **Tenstorrent tt-metal v0.86.0-dev20261225：SFPU ldexp/hypot 正确性修复与 Compute 2.0 matmul**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261225
🎯 概要：12 月 25 日 tt-metal 开发版日更：融合 SFPU ldexp 改为对所有指数正确（此前仅 b∈[-126,127]），融合 hypot 先缩放两操作数再平方以避免溢出，修复 quick_gelu 在 [-53.65,-51.31] 区间返回 0 的问题（Blackhole 与 Quasar）；同时 Compute 2.0 matmul（编译期分块、in1 转置、MX/Float32 操作数）进入 LLK 与 Metalium。证据等级：官方仓库 release 记录（开发版，非稳定版）。
💡 点评：与⑧同理，SFPU 特殊函数的定义域正确性是 AI 加速器软件栈的隐形地基。连续多日的日更都在修这类问题，说明 Tenstorrent 的瓶颈仍在软件成熟度而非硬件峰值——这正是它与 CUDA 生态差距的真实所在。

## 四、📊 趋势洞察

**假期静默期里，正确性修复成了最高信噪比的信息。** 本期没有大算力硅片发布，真正有数据支撑的条目是⑦⑧⑨：Q6_K 打包的实测与回退披露、RVV 归约溢出的 515→0、SFPU 定义域修复。三家不同路线（IME2 矩阵、RVV 向量、Tensix SFPU）在同一窗口暴露同一类问题——低精度推理的数值正确性边界。评估 RISC-V AI 底盘时，kernel 正确性覆盖应列为与 TOPS 同级的一级指标。

**验证与工具链资产在加速积累。** ④TraceRTL 合入主线、⑥玄铁覆盖点矩阵与 CI 回放、③RevyOS 多平台统一配置、②SG2042 补带外管理通道，四条分别对应微架构评估、ISA 兼容验证、发行版收敛与服务器可管理性。它们都不产生峰值数字，但共同决定 RISC-V 能否从「能跑」变成「敢部署」——这正是与 x86/ARM 成熟平台对标时差距最大的部分，也是差距在缩小得最快的部分。

**矩阵格式演进已进入默认配置层。** ④XSAI 默认开 NVFP4/MXFP4/MXINT4、⑦IME2 的 Q6_K 统一打包、⑨Compute 2.0 的 MX 操作数，说明低精度块缩放格式不再是论文选项，而是各家矩阵单元的默认假设。但⑦的实测提醒：格式与打包的收益会被带宽与调度吃掉大半，净收益为正且普适时才称优势，否则只是取舍。

## 📡 信源状态

采集器 28/28 源成功（Phoronix、CNX Software、ServeTheHome、SemiAnalysis、ChipsAndCheese、RISC-V International、arXiv、GitHub 等均正常返回），原始 96 条经时间窗与 seen 去重（移除旧闻 56、已见 38）后 2 条。Phoronix「Linux 7.5 RVA23 支持易查」与昨日已报的 RVA23U64 hwprobe 合入为同一事件，手动去重未重复入选。webcheck 补充核查 SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（集微网/芯东西/半导体行业观察）与 SemiAnalysis：SemiAnalysis 无新的 RISC-V 专题（GPT-Ada/GDPx 为 12 月 21–22 日已报事件的二次报道）；晶心 12 月 22 日多功能打印机 IP 采用为嵌入式应用，不符合大算力范围未收；其余厂商官网无新的大算力发布。实际入选 9 条，低于 12–15 目标，如实报数、不凑数。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-26_daily-rv-news_正确性优先.md（仓库归档由 08:15 归档任务统一上传）
