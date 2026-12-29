# 🖥️ 每日RISC-V速递-20261227-静默期实测

> 本期实际入选 8 条，低于 Top 12–15 目标，不凑数。采集器 28/28 源成功、原始 97 条经时间窗与 seen 去重（移除旧闻 59、已见 36）后仅 2 条：CNX 的 ESP32-S31 旋钮为 IoT 小芯片，按大算力范围排除；另一条为 tt-metal 开发版。补充核查厂商官网、中文源与 SemiAnalysis 后，补入 12 月 25–26 日的海思新品、进迭时空访谈与 kernel 实测、香山 RTL 缺陷报告及一篇年度深度盘点。圣诞假期大算力硅片发布继续静默，本期信噪比主要来自硅上实测与开源仓库的一手记录。

## 一、🔥 芯片与产品热点

① **海思发布 Hi3322V：RISC-V LINX 双核 + Nano NPU + 星闪 2.0，称售价不到 2 美元**
链接🔗 https://tech.ifeng.com/c/8zAj2IaYXiJ
🎯 概要：12 月 26 日上海海思在武汉开发者大会发布面向轻智能终端的 Hi3322V：RISC-V LINX 双核（主核 266MHz + 连接核 64MHz，主核深睡时连接核维持无线链路）、200MHz Nano NPU（INT8 50 GOPS，称基于达芬奇架构）、自研 2.5D 图形引擎、HiFi3 音频 DSP、星闪 2.0 与双模蓝牙 6.0，支持 LiteOS 与 OpenHarmony，海思称「一颗顶五颗」、价格不到 2 美元，对标市面 3–4 美元方案。证据等级：媒体报道转述厂商宣称；公开 SDK 显示其为 rv32 目标并带 xlinxma/b/c/d 四组私有扩展，属 RTOS 级而非 Linux 级处理器。
💡 点评：这颗不在大算力范围，入选只因生态信号——华为把 RISC-V 主控 + 昇腾系 NPU + 星闪 + OpenHarmony 打成一颗不到 2 美元的 SoC，私有扩展（xlinx*）与自研工具链并行。主控位置一旦从上一代架构换到 RISC-V，客户的软件资产就沉淀在新架构上，这正是年度盘点③所说「出货量看不出来的生意」；但私有扩展的碎片化代价也要记账，它与 RVA23 基线叙事是两条相反的路。

② **进迭时空访谈：K1 国内量产 15 万颗，预告新一代云端 RISC-V 芯片**
链接🔗 https://wav.pub/e/WPTK_sJywC5Unxtfj6O43
🎯 概要：12 月 26 日《大咖谈芯》对话进迭时空品牌负责人唐毅：K1 芯片国内量产 15 万颗，K3 跑上人形机器人并完成亦庄半程马拉松 21.0975 公里；其论点是 RISC-V 竞争力不在更快更省电，而在架构自由度与通用算力、AI 算力同构融合于一颗 CPU；节目末尾预告当月将发布新一代云端 RISC-V 芯片、已用于服务器场景。证据等级：厂商访谈口径，量产数字与云端芯片规格均无第三方核验，云端芯片未披露核数、工艺与客户。
💡 点评：15 万颗是端侧量产的实在数字，但离服务器 CPU 的量级还差两个数量级；「同构融合」是进迭 IME 路线的自我定位，与③中 V100（46 核、6 个昆明湖 V2R2 + 40 个 X100）互为注脚。云端芯片预告只作线索，等正式发布看核数、内存通道与整机名单再计入供给。

③ **年度深度盘点：RISC-V 的 2026 年，从电源芯片到数据中心**
链接🔗 http://news.marsbit.co/20261226151913023462.html
🎯 概要：12 月 26 日深度长文以 SHD Group 2026 年 4 月预测与上市公司披露为据拆解出货结构：2026 年含 RISC-V 核的 SoC 预计 91.35 亿颗、销售额 1203 亿美元，但 GPU 一项占新增销售额 46%（整颗 GPU 售价计入，RISC-V 只做控制面）；剔除 GPU 后均价从 4.51 美元升到 4.93 美元。主处理器口径 11.58 亿颗、165 亿美元，消费电子占新增量 78%、计算领域占新增销售额近三分之一。文中还给出可核查的节点：赛昉 JH-B100 服务器管理芯片 11 月量产交货、益思芯 C3000 双 100G DPU 12 月 11 日点亮（28nm、样品 2027 年 1 月）、蓝芯 LX500 从 2 月点亮到 7 月联想服务器下线、称订单超 20 万片。证据等级：深度分析（21 天窗内），数字为机构预测与厂商披露的转述，非实测。
💡 点评：这篇的价值在口径纪律——把「含 RISC-V 核」与「RISC-V 当主控」分开、把整颗 GPU 售价从 RISC-V 销售额里剥出来，正是评估时最容易被标题数字误导的两处。对大算力判断的直接含义：服务器里先落地的是管理芯片、DPU、存储控制器这类不要求换主机 CPU 的位置，通用服务器 CPU 仍在整机厂排队试产阶段。

## 二、🏗️ 体系架构与微架构

④ **香山昆明湖 V3 被报 prefetch.w 绕过权限检查：向无权限区域发出 M_PFW 预取**
链接🔗 https://github.com/OpenXiangShan/XiangShan/issues/7437
🎯 概要：12 月 25 日 OpenXiangShan/XiangShan 新增 issue（kunminghu-v3 分支）：NewLoadUnit 对 Zicbop 的 prefetch.w 以写意图发 TLB 请求，但 LoadUnitS1/S2 只检查 load 侧故障与 pmp.ld，综合后 store 侧故障信号被剪除，导致 U 态对 PTE.U=0、PMP 拒绝或只读区域执行 prefetch.w 仍会发出不可取消的 M_PFW 缓存预取并填充 L1D。报告者在全核 emu 上给出可复现用例，指出 Zicbop 规范要求无任何权限时必须抑制且不发起访存。证据等级：开源 RTL issue + 仿真复现（emu），非硅实测，尚未见修复合入。
💡 点评：预取指令的权限语义是微架构里最容易漏的角落——它不产生异常、不写寄存器，错误只表现为缓存状态被无权限代码污染，属于隔离性问题而非功能问题。对要进服务器的核，PMP/页表权限在预取、CMO 等「无副作用」指令上的一致性，应与主访存路径同等审计；这类公开 issue 本身也是开源核可审计性的证据。

⑤ **NEMU cbo.zero 无条件清除 LR 预留，与昆明湖 V3 的规范行为冲突致 Difftest 不一致**
链接🔗 https://github.com/OpenXiangShan/NEMU/issues/1380
🎯 概要：12 月 25 日 OpenXiangShan/NEMU 新增 issue：此前 PR #1295 让 cbo.zero 等 CMO 在触及预留集时无条件清除 cpu.lr_valid，但 Zicboz + Zalrsc + RVWMO 把 cbo.zero 定义为同 hart 的 store，SC 是「可以失败」而非「必须失败」；昆明湖 V3（LRSCCycles=64、预留窗 56 周期）行为合规，NEMU 作为 Difftest 参考模型却比规范更严，3 条指令即可触发确定性 DIFFTEST_MISMATCH。报告者还提示香山侧移除 cbo.zero 后 sbuffer 排空的 PR 会进一步放大暴露面。证据等级：开源仓库 issue + 最小复现用例，规范语义分析。
💡 点评：参考模型必须保持规范允许行为的上界，否则验证会把合规 RTL 误报为 bug——这是「正确性优先」在工具链层的另一面。LR/SC 预留语义在 CMO、预取等新指令加入后反复出边界问题，说明原子与缓存维护的交互是 RISC-V 服务器核验证的长期高风险区。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑥ **进迭时空 spine-kernel 合入 FP16/FP32 反量化输出：K3 X100 上 IME1 kernel 延迟降 18.5%–33.5%**
链接🔗 https://github.com/spacemit-com/spine-kernel/pull/6
🎯 概要：12 月 26 日 spacemit-com/spine-kernel 合并 PR #6，为 INT8 MMT4D v2 的 Scalar/IME1/IME2 kernel 增加 FP16/FP32 真实输出（此前 HP 矩阵路径与量化残差 Add 只支持再量化），HP 路径先完成整数点积再缩放收窄、避免逐 K 块舍入。PR 给出 K3 X100 单核（VLEN 256）实测：四种尺寸/尾处理组合延迟下降 18.5%–33.5%，8 组交替进程对全部更快且输出逐字节一致；IME1 回归 1129/1129、IME2 821/821 通过，同时披露既有 IME2 HP Repack 测试有 24/112 例失败、与本改动无关且未修。证据等级：厂商仓库 PR 自带 K3 硅上实测，含未达标项披露；下游 EP 集成口径为 A100 上 8 例中位延迟低 2.68%–5.85%。
💡 点评：本期证据质量最高的一条：有硅、有交替对照、有逐字节一致性、还主动披露存量失败。kernel 级 18%–33% 到整网 2.7%–5.9% 的衰减也再次说明，矩阵扩展的净收益要按端到端算——尾处理（epilogue）从再量化改成真实输出，收益来自少走一遍内存与转换，而不是矩阵峰值本身。

⑦ **K3 上 llama.cpp Split-KV Flash Attention 优化提案：2048 上下文解码延迟降 7.24%**
链接🔗 https://github.com/spacemit-com/llama.cpp/issues/170
🎯 概要：12 月 26 日 spacemit-com/llama.cpp 新增 issue，报告者在 K3 Com260 上 profiling Qwen3-4B 时发现 split-KV kernel 在解码时把每行 V 拷贝到 scratch buffer；改成跳过 V 拷贝、逐 tile 转置 K 后，8 worker 下中位解码延迟在 512 token 时降 2.84%、2048 token 时降 7.24%（Q4_0、Flash Attention、F16 KV cache、Spine Runtime 0.7.6）。证据等级：社区/用户在 K3 硅上的实测提案，尚未合入，单机单模型口径。
💡 点评：长上下文下收益放大，指向 KV cache 的数据搬运而非算力是 K3 解码的当前瓶颈——与⑥的 epilogue 结论同构：RVV/IME 路线拼到最后，拼的是谁少搬一遍数据。提案未合入前只作线索，合入后看是否保持数值一致与多模型复现。

⑧ **Tenstorrent tt-metal v0.86.0-dev20261226：Compute 2.0 tilize/reduce 与 Quasar Int16 解包**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261226
🎯 概要：12 月 26 日 tt-metal 开发版日更：LLK 侧 Quasar 将 Int16 直接解包到 32 位 Dest、Compute 2.0 增加 tilize/pack_untilize 与 reduce、多 tile Quasar matmul 改用 heavyweight golden、Quasar rand/dropout 改用基于计数器的 SFPU 哈希替代硬件 PRNG；TT-NN 侧 Blackhole MoE prefill 路由与专家投影流水线化、Kimi 投影优化。证据等级：官方仓库 release 记录（开发版，非稳定版，无性能数字）。
💡 点评：连续多日的日更重心都在 Compute 2.0 的数据布局原语（tilize、reduce、解包）与数值可复现性（计数器哈希、golden 对照），与⑥⑦同一主题：AI 加速的软件栈成熟度由布局与数值契约决定，不由峰值 TOPS 决定。无实测数字，不作性能结论。

## 四、📊 趋势洞察

**静默期里，实测与缺陷报告成了最高信噪比的信息。** 本期没有大算力硅片发布，真正有数据支撑的是⑥⑦的 K3 硅上对照（kernel 延迟降 18.5%–33.5%、长上下文解码降 7.24%）与④⑤的开源 RTL/参考模型缺陷复现。评估 RISC-V 进展时，这类可复现的一手记录应排在发布会数字之前。

**主控位置的争夺发生在不换主机 CPU 的地方。** ①海思把轻智能终端主控换成 RISC-V 并沉淀 OpenHarmony 应用，③盘点显示服务器内先落地的是管理芯片、DPU 与存储控制器，通用服务器 CPU 还在整机试产排队。RISC-V 的渗透路径是先占控制面与主控位，再谈替换 x86/ARM 通用核——出货与销售额的标题数字必须按「含核/主控/整机」三层口径拆开看。

**数据搬运是当前 AI 底盘的共同瓶颈。** ⑥的 epilogue 真实输出、⑦的 KV cache 免拷贝、⑧的 tilize/reduce 布局原语，三家不同路线（IME、RVV、Tensix）在同一窗口优化的都是少搬一遍数据。矩阵/向量峰值已不是区分项，布局、尾处理与数值契约的工程完成度才是；净收益为正且端到端可复现时才称优势。

## 📡 信源状态

采集器 28/28 源成功（Phoronix、CNX Software、ServeTheHome、SemiAnalysis、ChipsAndCheese、RISC-V International、arXiv、GitHub 等均正常返回），原始 97 条经时间窗与 seen 去重（移除旧闻 59、已见 36）后 2 条，其中 ESP32-S31 旋钮为 IoT 小芯片按大算力范围排除。webcheck 补充核查 SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山及中文源（集微网/芯东西/半导体行业观察）与 SemiAnalysis：SemiAnalysis 无新的 RISC-V 专题（GPT-Ada/GDPx 为 12 月 21–22 日已报事件的二次报道）；钛媒体年度盘点已于 12 月 19 日入选、灵睿智芯 P100 与 EPIC Semi 已于此前入选，均不重复；其余厂商官网无新的大算力发布。实际入选 8 条，低于 12–15 目标，如实报数、不凑数。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-27_daily-rv-news_静默期实测.md（仓库归档由 08:15 归档任务统一上传）
