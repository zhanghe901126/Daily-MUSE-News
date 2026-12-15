# 🖥️ 每日RISC-V速递-20261215-长风纪录

本期 13 条。采集器 28/28 源成功、原始入选 10 条，经厂商官网与中文源补充核查后精选；昨日已报的玄铁950、香山硅片、ISO/IEC 26791 等不重复收录。

## 一、🔥 芯片与产品热点

① **恒一纪元长风一号：SPECint_base2006 77分@3GHz，宣称 RISC-V 单核最高**
链接🔗 https://www.ijiwei.com/n/1155661
🎯 概要：12月10日产业大会发布、12月12-14日集中报道。面向数据中心与 AI Agent，单核 SPECint2006 超25分/GHz、77分@3GHz；另有报道称 SPEC CPU 2017 int_base >8.4@3GHz，符合 RVA23.1、4组256bit RVV 1.0 向量单元、支持 CoVE。同步推出多智能体软件迁移平台「云帆」（截至12月1日宣称完成302个迁移案例）、评测台架「云海」与建模平台「云山」。
💡 点评：证据等级＝厂商宣称+媒体转述，无独立实测，核数/工艺/功耗/内存通道/出货时间均未披露。注意「>25/GHz」是分数除以频率，不是 IPC，部分报道称「IPC>25/GHz」属口径错误。价值在于把 Agent 负载的分支、访存、CPU-加速器协同写进微架构定义，并把 x86 软件迁移做成产品——可验证点是第三方 SPEC 复测与整机规格披露。

② **益思芯 C3000 DPU 点亮：双100G、国产28nm，芯来提供 RISC-V 处理器 IP**
链接🔗 https://news.mydrivers.com/1/1173/1173029.htm
🎯 概要：12月14日宣布自研 DPU 智能网卡芯片 C3000 成功点亮，官方称「首颗全国产化 DPU 芯片」；国产28nm、双100G网络接口，设计/制造/封测均在国内，芯来科技参与 RISC-V 处理器 IP，妙芯、景略参与以太网接口、SerDes 与 PCIe 控制器。
💡 点评：证据等级＝厂商宣布点亮（硅片 bring-up），非量产/客户验收。NP/DPU 是 RISC-V 控制面最自然的落点之一，28nm 取舍是供应与成本优先、能效与带宽密度让步；后续看转发/卸载实测、功耗与运营商/云厂商导入，而非「首颗」口径本身。

③ **奕行智能 RISC-V AI 超节点已交付运营商数据中心，海外媒体跟进**
链接🔗 https://finance.sina.cn/7x24/2026-12-10/detail-inkcrwsp5397479.d.html
🎯 概要：12月10日大会披露、12月14日 DigiTimes 跟进：业界首个 RISC-V AI 算力超节点已于9月交付并部署于运营商数据中心。以 Epoch 云端 AI 芯片为核心、ELink 高速互联、正交无背板与整机液冷，64节点集群、芯片间百纳秒级互联；架构为 RISC-V 基础指令+RVV 通用兜底、数据搬移变换引擎与定制张量引擎分工。
💡 点评：证据等级＝厂商披露+媒体报道，交付为公司口径，负载、利用率、故障率未公开。这是 RISC-V 从控制面进入云端 AI 主算力的少数可交付样本，但「超节点」竞争力取决于互联带宽/时延、软件栈与 token 成本的同口径对比，目前只有规格宣称、没有对 GPU 集群的实测对照。

④ **IIC Shenzhen 2026：MIPS 全面拥抱 RISC-V、Imagination E系列 GPU、CoreLab Atlantis 六个月流片**
链接🔗 https://www.eet-china.com/news/202612143183.html
🎯 概要：12月14日报道。MIPS 整合 ARC 后定位「高性能CPU+超低功耗核+AI算力IP」，提出全面拥抱 RISC-V 开放生态，推 Acies/Aegis/Actus 三大物理 AI 开发平台；Imagination E系列 GPU 将矩阵乘加嵌入着色集群，FP32-FP4、4-200 TOPS INT8，转向半定制授权；CoreLab 称 OpenCSS 平台把 SoC 约80%共通工作预验证集成，为 Tenstorrent 定制的 Atlantis 已在6个月内流片。
💡 点评：证据等级＝会议发言+媒体报道。信号不在单点 TOPS，而在 IP 厂商集体把 RISC-V 当作可组合底盘、把差异化留给加速器与软件；Atlantis 的「6个月流片」若属实，压缩的是集成验证周期，不等于性能或良率已验证。

⑤ **灵睿智芯 SMT4 服务器核与蓝芯算力一体机：Agent CPU 与「智通融合」同台**
链接🔗 https://www.ijiwei.com/n/1155253
🎯 概要：12月11日高性能与 AI 分论坛。灵睿智芯称 Agent 任务时延中 CPU 侧占比超五成，其核为20多级流水线超宽发射、SMT1-4 动态配置无需重启，宣称一般场景性能提升1.2倍、高并发1.5倍，首版1月发布、8月完成测试芯片流片；蓝芯算力服务器 CPU 2月投片，一体机32性能核+16能效核，政务智能体案例8月起部署，本地部署未量化 DeepSeek/通义千问并做沙箱隔离与国密加密。
💡 点评：证据等级＝厂商宣称+案例转述，SMT 增益的基线与负载未披露。两条路线共同指向同一变量：推理/Agent 时代 CPU 的调度、并发与内存层级重新成为瓶颈，SMT 与统一内存都是对「主机 CPU 价值回归」的下注，需用同功耗吞吐/尾时延验证。

## 二、🏗️ 体系架构与微架构

⑥ **Elements to Blocks：RVV 索引-块访存扩展，1.22-8.32倍加速**
链接🔗 https://arxiv.org/abs/2612.18491v1
🎯 概要：arXiv 12月11日，Benini 团队等。针对图处理、LLM 上下文稀疏与向量量化中的索引-块访问（每索引指向一段连续元素），指出 SVE/AVX2/RVV 的逐元素索引访存浪费块内连续性。提出可配置块长的 indexed-block 访存与块感知向量 LSU，集成进两款开源 RVV 处理器，相对优化 RVV 基线加速1.22-8.32倍、能效提升1.06-7.50倍，台积电7nm 下向量单元面积开销2.40%-3.96%、无新关键时序路径。
💡 点评：证据等级＝RTL/综合评估（论文），非硅实测。这是典型的「ISA 可扩展性换访存效率」：机制明确、开销小，但收益高度依赖块长、带宽与时延区间，且需进入标准扩展才有生态价值；已记入周度研究候选。

⑦ **κProf：面向 RISC-V 的轻量微核基准库，GEMM 开销低于1%**
链接🔗 https://arxiv.org/abs/2612.18536v1
🎯 概要：arXiv 12月11日。跨架构微核性能测量库，抽象硬件性能计数器、屏蔽厂商命名与 ID 差异，可嵌入模拟器等受限环境，支持 cache-resident 工作集以隔离核心特性与内存子系统波动；RISC-V 案例在 GEMM 负载上开销低于1%。
💡 点评：证据等级＝论文实测（工具）。对 RISC-V 的意义是补齐「可比测量」基础设施：没有统一计数器抽象与低开销插桩，核间 SPEC 之外的微架构对比很难复现；已记入周度研究候选。

⑧ **sail-riscv 周度预发布 2026-12-14：srmcfg 字段序与 ISA 字符串规范化**
链接🔗 https://github.com/riscv/sail-riscv/releases/tag/2026-12-14-f352d8b
🎯 概要：RISC-V 形式化参考模型周度预发布，更新 Sail RISC-V Tests 至12月9日，修复 srmcfg 字段顺序，ISA 字符串中 Su- 前缀扩展改用规范排序。
💡 点评：证据等级＝开源 release。看似琐碎，实为 profile/扩展治理的日常收口：ISA 字符串排序与字段序直接影响工具链识别、合规测试与二进制兼容，是 RVA23 生态「无聊但必需」的一层。

⑨ **Yocto 为 RISC-V 新增 Zawrs/Zicboz 内核片段，对齐 RVA22/RVA23**
链接🔗 https://lists.yoctoproject.org/g/linux-yocto/topic/122715317
🎯 概要：12月11日补丁：oe-core 已有 RVA20/22/23 调优，但 linux-yocto 缺 Zawrs（RVA23）与 Zicboz（RVA22 必选）的 KERNEL_FEATURES_RISCV 片段，本补丁补齐并在 linux-yocto-dev/7.2/6.18 上验证构建，内核6.18+已支持。
💡 点评：证据等级＝上游补丁（待合入状态以邮件列表为准）。发行版/构建系统把 profile 扩展逐项落成可配置片段，是 RVA23 从规范变成默认软件基线的必经之路；进度慢，但方向不可逆。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑩ **Beyond the Headers：给编码 Agent 的可执行验证硬件文档，RISC-V 加速器上 5%→55%**
链接🔗 https://arxiv.org/abs/2612.16421v2
🎯 概要：arXiv 12月11日修订。提出 Hardware Awareness Benchmark（17道免执行题测模型对目标硬件的先验知识）与 Alloy（可执行验证的 kernel 原语目录）。两款 RISC-V 多 PE 加速器上，厂商手册答不出任何「只能执行才知道」的运行时契约问题；Alloy 把某模型在 RISC-V 研究加速器上「正确且≥最优实现80%速度」的 GEMM/Dual-GEMM 占比从5%提升到55%，交互式查阅还把每通过 kernel 的加权 token 成本降至手册方案的1/12.1。
💡 点评：证据等级＝论文实测。结论对 RISC-V AI 芯片很直接：新兴架构的软件门槛一半不在 ISA，而在文档是否包含可执行验证的运行时契约；这与长风「云帆」迁移平台、恒一/灵睿的 Agent 叙事互为印证。已记入周度研究候选。

⑪ **Tenstorrent tt-metal v0.85.0-dev20261214：Quasar 性能测试跑通时序模拟**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.85.0-dev20261214
🎯 概要：12月14日开发版日更，含 Quasar 性能测试在 timing ttsim 上正确运行、广播目标复用扫描、SFPU reduce 边界防护移植等低层 kernel 改动。
💡 点评：证据等级＝开源软件 release，Quasar 仍处时序模拟阶段、非硅实测。日更节奏本身是信号：Tenstorrent 把下一代芯片的软件栈在硅前就放进公开 CI，与闭源厂商的流片后适配形成对照。

⑫ **AI 推理加速器横评更新：Tenstorrent/SiFive/Coral NPU 的 RISC-V 路线对照**
链接🔗 https://physicalailab.io/en/ai-inference-accelerators-npu-tpu-risc-v/
🎯 概要：12月13日更新的横评，厂商页面核查至12月13日。Blackhole p150a 为32GB GDDR6、512GB/s、664 TFLOPS block FP8@300W 的 PCIe 卡，16颗大 RISC-V 核+Tensix；SiFive Intelligence XM 集群16 TOPS INT8、X390 Gen2 向量长最高1024bit；Google Coral NPU 为开源 RV32IMFV 设计。
💡 点评：证据等级＝二手整理+厂商规格，非同负载实测。三条路线分工清晰：整卡/整机（Tenstorrent）、IP 授权（SiFive）、开源参考设计（Coral）；横评数字口径不一（FP8/TOPS/功耗边界），只能作定位参考，不能直接排名。

⑬ **Etnavk：Vivante GPU 的开源 Mesa Vulkan 驱动在研，目标 Vulkan 1.3**
链接🔗 https://www.phoronix.com/news/Etnavk-Vivante-Vulkan-Driver
🎯 概要：12月14日。Etnaviv 维护者 Christian Gmeiner 正在开发 Etnavk，目标在 i.MX8MQ 的 Vivante GC7000 r6214 上实现 Vulkan 1.3，已申请预留 Vulkan 驱动 ID，代码尚未进 Mesa 上游、未提交 Khronos 一致性认证。
💡 点评：证据等级＝开发中项目+媒体报道。Vivante GPU 广泛配于 RISC-V/ARM SoC，开源 Vulkan 驱动补的是图形/GPGPU 软件栈短板；但目标硬件为2014年 GC7000，离主流 RISC-V 桌面/边缘 SoC 的 GPU 代际还有距离，先看上游合入与一致性结果。

## 四、📊 趋势洞察

**一、单核性能叙事升级，但证据仍停在厂商口径。** 长风一号77分@3GHz、灵睿 SMT4、蓝芯一体机同周出现，RISC-V 高性能核的竞争焦点从「有没有 RVA23 硅片」转向单核分数、并发与 Agent 负载定义；然而核数、工艺、功耗、第三方复测普遍缺失，「分数/GHz」被误称 IPC 也说明口径纪律还没跟上营销速度。下一阶段的筛选器是可复现的 SPEC/真实负载数据，而非发布会数字。

**二、AI 侧的增量一半在系统交付，一半在软件契约。** 奕行超节点进运营商机房、CoreLab 称 Atlantis 六个月流片、tt-metal 为 Quasar 做硅前 CI，硬件交付节奏在加快；与此同时 Alloy 论文证明厂商手册答不出运行时契约、长风把 x86 迁移做成 Agent 平台——谁先把「可执行验证的文档+迁移工具」做成默认配置，谁的芯片才更容易被真正用起来。

**三、底盘层在无声收口。** sail-riscv 的字段序修复、Yocto 的 Zawrs/Zicboz 片段、κProf 的计数器抽象、Etnavk 的驱动 ID 预留，都是不性感但决定生态上限的工作：profile 落地、合规测试、可比测量、图形栈。RVV 访存扩展论文则提示，下一轮 ISA 竞争可能不在算力指令，而在稀疏/量化负载的访存形态——这是 RVV 可扩展性真正能兑现差异的地方，但前提是进标准而非各自私有。

## 📡 信源状态
- 采集器：28/28 源成功，原始入选10条；其中 CNX x86 迷你机、GeoShake IoT 传感器、ARM Cortex-M33 关键词唤醒论文与大算力范围无关，未收录。
- webcheck 补充核查：SiFive（官网最新12月1日）、Tenstorrent、Ventana、Akeana、Rivos、Imagination、Andes、Nuclei、Khronos、OpenHW、CHIPS Alliance、SpacemiT、Sophgo、玄铁、芯原、香山、PLCT、Hot Chips 及芯东西/半导体行业观察/集微网/EEWorld 均已查，窗口内无新增合格条目者未收录；中文源补充了长风一号、C3000、奕行超节点与 IIC Shenzhen 报道。
- SemiAnalysis：采集器返回0条，官网搜索无窗口内 RISC-V 新文，未收录。
- 本期实际13条，在 Top 12-15 目标内；无凑数条目。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2026-12-15_daily-rv-news_长风纪录.md
仓库归档由 08:15 归档任务统一上传。
