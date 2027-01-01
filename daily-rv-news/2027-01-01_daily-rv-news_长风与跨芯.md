# 🖥️ 每日RISC-V速递-20270101-长风与跨芯

> 本期实际入选 6 条，低于 Top 12–15 目标：元旦窗口内大算力 RISC-V 新发布稀少，如实报数、不凑数。采集器 28 源全部成功，去重后仅 6 条，其中 ESP32-C5 MCU 板卡与两篇年度回顾按大算力口径排除，余下条目与 webcheck 补充核查合并精选如下。

## 一、🔥 芯片与产品热点

① **恒一纪元完成数亿元天使++轮、半年三轮：数据中心 RISC-V CPU「长风一号」称单核 SPECint2006 Base 77 分@3GHz、RVA23.1 + 4×256bit RVV**
链接🔗 https://news.pedaily.cn/202612/573866.shtml
🎯 概要：12 月 30 日投资界报道，深圳恒一纪元完成数亿元天使++轮融资，半年内连续三轮；本轮投资方包括启赋资本、朝希资本、国中资本、穗开基金及某 AI 产业背景基金等，力合基金、海松资本、卓源亚洲等老股东超额追加。公司定位为面向 AI 推理与智能体场景的高性能 RISC-V 数据中心 CPU。性能口径为公司自述：截至 12 月 1 日「长风一号」微架构累计迭代超 1000 次，实现超 25 分/GHz（注明非 peak performance），单核 SPECint2006 Base 达 77 分@3GHz，满足 RVA23.1、4×256 bit RVV 1.0 向量与 CoVE 机密计算扩展，针对智能体的复杂任务调度、频繁分支、不规则访存及 CPU 与 AI 加速器协同做优化。其「云帆」多智能体迁移平台（分析/迁移/审查/验证四智能体）称截至 12 月 1 日累计迁移软件案例 302 个，覆盖工具链、数据库、云原生与 AI 软件栈。证据等级：投融资媒体报道 + 公司自述；77 分与 302 例均为公司口径，报道未披露流片/量产时间、客户订单，也未说明该分数是硅实测、FPGA 还是建模结果，不能当作已交付硅片成绩。
💡 点评：值得盯的不是融资额，而是两个可证伪的宣称：25 分/GHz 若能在硅片上以 Base 口径复现，将进入高性能服务器核的第一梯队讨论；4×256bit RVV 与 CoVE 的组合则表明其目标不是通用云主机，而是带机密计算与向量加速的智能体宿主 CPU。但在流片节点、核数、内存子系统、功耗与第三方复测出现之前，这仍是「管线 + 资本」信号。云帆 302 例迁移案例若属实，恰好回应了服务器 RISC-V 最痛的软件迁移成本——建议后续核查其案例清单是否公开、是否含生产级负载。

② **Tenstorrent tt-metal v0.86.0-dev20261231 日更：Blackhole 全面切 Compute API 2.0 测试、FP32 操作数按 TF32 解包，Quasar 压缩矩阵乘落地**
链接🔗 https://github.com/tenstorrent/tt-metal/releases/tag/v0.86.0-dev20261231
🎯 概要：12 月 31 日 tt-metal 发布日更版。关键变更：Blackhole 改跑 compute_api_2_0 测试套件、旧 Blackhole 测试下线，且 Blackhole 上 Float32 FPU 操作数按 Tf32 解包；下一代 Quasar 侧实现 compressed custom_mm 与 face-compressed custom_mm，SFPU 全部算子走 SfpuOp compute API，MxFp8P 在 matmul/逐元素/归约上做 sweep；Metalium 新增 Metal 2.0 host-device socket 绑定、Fabric 一对多 router sender API，DRISC service 让 Tensix 核可启停 copy list；TT-NN 侧 MoEBlock 持久化 routed-expert 权重缓存、sdpa_flash_decode 归约统计修正等。证据等级：上游官方 release 说明（软件状态自述，无性能数字）。
💡 点评：两点有架构含义。其一，Blackhole FP32 按 TF32 解包是精度取舍的显式化——跑 FP32 接口不等于 FP32 精度，做科学计算或精度敏感推理时必须计入，这与⑥论文绕开原生 FP64 的做法互为印证。其二，Quasar 的压缩矩阵乘与 MxFp8P sweep 表明下一代 Tensix 的优化重心在低精度格式与数据压缩，而非堆 FP32 通道。日更 release 本身不是产品新闻，但 Compute 2.0 成为 Blackhole 唯一测试面，意味着旧 API 的兼容负担正式卸下。

## 二、🏗️ 体系架构与微架构

③ **Box64 0.4.6 发布：x86_64 用户态模拟覆盖 RISC-V 64，新增库形态构建支持 RISC-V 上模拟 CUDA 前端**
链接🔗 https://www.phoronix.com/news/Box64-0.4.6-Released
🎯 概要：12 月 30 日 Phoronix 报道 Box64 0.4.6 年终版。Box64 是运行于 ARM64、RISC-V 64 与 LoongArch Linux 上的 x86_64 用户态模拟器。本版含大量 scalability 修复（更多 DRM 保护游戏可正常运行）、非 4K 页大小处理改进（16K/64K 页内核），以及构建形态扩展：可构建为 Wine 中运行 x64 代码的 ARM64EC 版，也可构建为库形态，让原生程序调用 x86_64 库——报道举例为 RISC-V 上使用模拟 CUDA 的 AI 前端。证据等级：媒体报道 + 上游 release（功能自述，无性能基准）。
💡 点评：对 RISC-V 服务器/桌面生态，Box64 的价值是过渡期兼容层：x86 二进制存量（游戏、闭源工具、CUDA 前端）不必等原生移植即可运行。但模拟层解决的是「能跑」，不是「跑得快」——动态翻译的性能折损与向量/矩阵扩展的映射质量仍决定其上限，且 DRM 游戏兼容这类修复与数据中心负载无关。把它看作生态摩擦的减震器，而非与 x86 的性能对标证据。

④ **QuNPU 论文（arXiv 12 月 30 日）：全数据通路运行时精度缩放，7nm PDK 评估称 +3.8% 逻辑面积换 5.3%–34.6% 数据通路能耗节省**
链接🔗 https://arxiv.org/abs/2612.48007v1
🎯 概要：论文《Scale as You Need》指出，现有 NPU 只让 MAC 阵列精度可配，而 load/store、scale、累加器与后处理模块按最苛刻模型过度设计，其能耗甚至超过 MAC 阵列且同样决定输出质量。QuNPU 让每个模块都在运行时缩放精度并保留全精度精确模式：各模块入口的低成本逻辑清除操作数低位或压缩存储的激活值，低比特存储又让 MAC 阵列可几乎无损地清低位；配套 QTune 按层为每个模块选精度，在校准集测损失、测试集做统计认证，无需重训练。评估方式为集成进 7nm 工艺设计套件（PDK）的客户端 NPU，在 prompt processing 与图像分类上评估：逻辑面积 +3.8%，在 0.5% 质量退化界内节省过度设计 NPU 数据通路能耗 5.3%–34.6%，1% 界内节省 6.3%–35.2%；在 0.5%–5% 界内比「仅 MAC 可配」方案多省 4.3%–26%。证据等级：arXiv 预印本，PDK 级评估（非流片实测）；摘要未披露 RISC-V 宿主核，其与 RISC-V 的关联是 NPU 数据通路设计方法对 RISC-V AI 底盘的借鉴价值，属推断而非原文宣称。
💡 点评：这篇的贡献是把「低精度省电」从 MAC 阵列扩展到全通路，并量化了非 MAC 模块的能耗占比问题——对正在设计 IME/AME 矩阵单元的 RISC-V 厂商是直接提醒：只优化矩阵阵列的位宽，访存与后处理的过度设计会吃掉大半收益。QTune 的逐层配置 + 统计认证也比全局一刀切精度更可部署。局限同样明确：客户端 NPU、PDK 评估、两类负载，数据中心推理的长上下文/KV 访存场景未覆盖，数字不可外推。

## 三、⚖️ 与 x86 / ARM 对比 + AI 加速

⑤ **FlagOS 2.3 发布（12 月 31 日）：奕行智能完成 RISC-V 云端 AI 芯片多层适配，进迭时空 K3 上 ggml-fl 生成吞吐为纯 CPU 的 2.20 倍**
链接🔗 https://blog.csdn.net/csdnnews/article/details/173343631
🎯 概要：众智 FlagOS 社区 12 月 31 日发布 2.3 版，RISC-V 相关有两条。其一，奕行智能完成从编译器、算子库到推理框架的多层适配，称首次将 FlagOS 支持范围拓展至 RISC-V 云端 AI 算力芯片：覆盖 FlagTree、FlagGems、FlagGems-vllm、vllm-plugin-FL 四仓，合入 20 个 PR、超 600 个文件、新增超 14 万行代码、算子覆盖超 350 个，完成 DeepSeek V4、Qwen-27B、Qwen-35B-A3B 等模型的多精度、多卡与多模态推理验证。其二，新增面向 llama.cpp 的 ggml-fl 后端，覆盖 Arm、x86 与 RISC-V；在进迭时空 K3 上支持 RISC-V CPU 与 8 个 AI 核协同，按片上存储调矩阵分块、子图整批提交、MoE 按专家分组复用权重。以同一块 K3 开发板的 llama.cpp 原生 CPU 后端为基准，Qwen3-4B（Q4_0）输入处理/生成吞吐分别为原生 CPU 的 12.34 倍/2.20 倍，Qwen3.6-35B-A3B（Q4_0）为 7.00 倍/2.43 倍。证据等级：社区发布稿（CSDN 转载），吞吐为社区自测、基准为同板纯 CPU 后端，非第三方复现；跨平台整图对比的量化格式与输入条件各异，原文已注明。
💡 点评：K3 的 2.20 倍生成加速本质是「CPU+AI 核协同 vs 纯 CPU」的同板对照，证明的是异构调度与分块提交的收益，不是 RISC-V CPU 本身与 x86/Arm 的对标——读时勿错位。更值得关注的是奕行智能这条：RISC-V 云端 AI 芯片接入 FlagTree/FlagGems/vLLM 插件栈，意味着国产跨芯软件层开始把 RISC-V 当作一等公民后端，与平头哥、昇腾、海光等同框竞争算子覆盖。软件栈的「同框」往往先于硬件的「同框」发生，这是生态位置的实质变化。

⑥ **Blackhole 无原生 FP64 的替代路径实测（arXiv 12 月 29 日）：四芯片 Ozaki 方案 II 模拟双精度 Cholesky 达 15.1 TFLOP/s，为宿主 OpenBLAS 的 18 倍**
链接🔗 https://arxiv.org/abs/2612.47031
🎯 概要：Camille Coti 的论文研究如何用四块 Tenstorrent Blackhole（无 FP64 单元）做 FP64 精度线性代数：自研首个公开的 StarPU 驱动，芯片间经以太网链路直拷数据；Cholesky/LU/QR 分解中 CPU 以 FP64 分解对角块与面板，芯片算矩阵乘；利用矩阵单元对小整数精确的特性，用 Ozaki 方案 II 把 FP64 乘积替换为多个小整数矩阵的精确乘积再组合，任务模型让多次乘积共享整数转换并与 CPU 工作重叠。平台为 Tenstorrent QuietBox 2（四块 Blackhole + 8 核 Ryzen 7 9700X + 256GB 内存，TT-Metalium 0.82.0）。结果：n=65,536 的 Cholesky 达 15.1 TFLOP/s（按分解运算量计），为宿主 8 核 OpenBLAS 的 18 倍，相对误差 4×10⁻¹⁵；n=32,768 时 LU/QR 分别为 OpenBLAS 的 12 倍/19 倍；消融显示优化组合使 Cholesky 比初版快 3.2 倍。证据等级：arXiv 预印本 + 真硅实测（四芯片工作站）；对照基线是桌面 8 核 CPU 的 OpenBLAS，不是服务器 CPU 或 FP64 GPU，作者亦将更大矩阵与跨设备调度列为未来工作。
💡 点评：这条的意义是给「AI 芯片砍 FP64」提供了一条量化过的补救路径：整数精确乘积 + 残差重构能把低精度矩阵引擎推到 FP64 级精度，且任务运行时能摊薄转换开销。但 18 倍的基线选择必须看清——对手是桌面 CPU 而非 H100 级 FP64 或服务器双路 CPU，换基线后结论可能完全不同；且 Ozaki 方案的多次乘积本质是拿吞吐换精度，在 FP64 原生硬件面前没有免费午餐。对 RISC-V 阵营的启示在于 Tensix 的 RISC-V 控制面 + 显式数据搬运 + 任务运行时这套组合的可编程性：第三方能写出 StarPU 驱动并做科学计算，本身就是生态开放度的证据。

## 四、📊 趋势洞察

**一、资本与软件栈先于硅片「同框」。** ①恒一纪元半年三轮、77 分仍是公司口径，⑤奕行智能 RISC-V 云端 AI 芯片接入 FlagOS 全栈——两条共同指向：2027 年 RISC-V 大算力的竞争前线暂时不在已交付硅片的跑分，而在谁先把融资、迁移工具（云帆 302 例）与跨芯算子栈（350+ 算子）凑齐。硅片兑现（流片节点、客户订单、第三方复测）是下一阶段的证伪点。

**二、低精度是共识，精度账本必须摊开算。** ②Blackhole FP32 按 TF32 解包、④QuNPU 全通路精度缩放、⑥Ozaki 方案拿吞吐换 FP64 精度，三条从不同方向说明：AI 加速器的精度取舍已从营销话术变成需要逐项披露的工程账本——接口位宽不等于有效精度，MAC 阵列之外的访存/后处理能耗不可忽略，模拟高精度的倍数要看基线是谁。未来读厂商数字，先问三件事：有效精度、对照基线、评估层级（硅/PDK/建模）。

**三、生态兼容层与异构协同是 RISC-V 的现实增量。** ③Box64 让 x86 二进制与模拟 CUDA 在 RISC-V 上可跑，⑤K3 以 CPU+8 AI 核协同换 2.20 倍生成吞吐——短期内 RISC-V 的增量不来自正面替换 x86/Arm 通用 CPU，而来自兼容层降低迁移摩擦、异构底盘承接 AI 负载。这与「加速器先行」的判断一致，也意味着评估 RISC-V 进展应看软件栈覆盖与异构调度质量，而非单核峰值。

## 📡 信源状态

采集器 28/28 源成功（Phoronix、CNX Software、EETimes、SemiAnalysis、ServeTheHome、ChipsAndCheese、RISC-V International、arXiv、GitHub 各仓等均正常返回），去重/时窗过滤后 6 条：CNX 的 ESP32-C5 DIN 导轨继电器为 MCU 小芯片、CNX 年度回顾与 EETimes 读者 Top 10 为回顾类，均按大算力口径排除；入选采集条目为 Box64 0.4.6、tt-metal 日更与 QuNPU 论文。webcheck 补充核查厂商官网与中文源（SiFive/Tenstorrent/Ventana/Akeana/Rivos/Imagination/晶心/芯来/进迭时空/算能/玄铁/香山/芯原/PLCT 及芯东西/半导体行业观察/集微网/EEWorld 方向检索）：新增恒一纪元融资（投资界）、FlagOS 2.3（社区发布稿）与 Blackhole FP64 论文（arXiv 原文）；SiFive 与 Bosch 的 TrusteD-V 合作、晶心与 Avision 的 MFP ASIC 采用均为 11 月底–12 月 22 日旧闻的 12 月 31 日转载，未入选。SemiAnalysis 官网已 web-check：站内 RISC-V 专题均为旧文，无近 3 天新发布（GPT-Ada/GDPx 仍为 12 月 21 日已报事件的二次报道）。实际入选 6 条，低于 12–15 目标，如实报数、不凑数。高价值论文④⑥已追加记入周度研究候选清单。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-rv-news/2027-01-01_daily-rv-news_长风与跨芯.md（仓库归档由 08:15 归档任务统一上传）
