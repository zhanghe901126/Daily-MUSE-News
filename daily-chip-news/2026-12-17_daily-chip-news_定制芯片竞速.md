# 🎯 每日芯片速递-20261217-定制芯片竞速

## 一、🔥 芯片热点

① **OpenAI Jalapeño 首次跑 AgentX：低延迟点每兆瓦吞吐宣称达 Vera Rubin NVL72 的 17.1 倍**
链接🔗 https://chipdispatch.com/articles/openai-s-jalapeno-posts-22-1m-tokens-s-per-mw-17x-nvidia-vera-rubin-in-agentic-t
🎯 概要：SemiAnalysis 12 月 15 日披露 OpenAI 提交的 InferenceX Official Preview 结果：在 Meta Muse Spark Open 816B、FP4 的 AgentX 智能体推理测试中，Jalapeño 在 P90 端到端延迟 4.36 秒时达 2210 万 token/s/MW，Vera Rubin NVL72 在 4.39 秒时为 129 万；但延迟放宽到约 8 秒、13 秒时领先分别收窄至约 3.21 倍、1.41 倍。口径为含冷却与网络的设施级预留功率，且是 OpenAI 自行提交的预览结果，验证中仍可能调整。
💡 点评：17.1 倍是最苛刻延迟切片、不是全曲线结论，不能直接读成芯片能效领先 17 倍。真正重要的是 AgentX 把评测从单轮问答推向多步智能体轨迹——低延迟下每瓦吞吐成为定制推理芯片与通用 GPU 正面交锋的主战场，host CPU 的调度与工具调用延迟也会被一并计入系统账。

② **海光发布 DCU-4G「深算四号」：2900 亿晶体管，宣称最高达 GB300 约 70% 性能**
链接🔗 https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations
🎯 概要：海光与曙光 12 月 15 日在北京 HAIC 2026 发布新一代 AI 平台。Tom's Hardware 报道 DCU-4G 约 2900 亿晶体管、厂商宣称最高约 GB300 的 70% 性能，但 FP4 每瓦性能 NVIDIA 仍保持约 6.49 倍领先；其他发布会报道给出 288GB 显存、7.2TB/s 带宽、2.5D 封装、单卡最高 3000W，目前为工程样片阶段，尚无规模销售收入。
💡 点评：这是「以规模换单卡差距」的典型样本：显存容量与系统堆叠补性能，能效是明确代价。看点不在 70% 这个宣称数字，而在样片到量产的客户验证、良率与整柜功耗——三者决定它能否从发布会走进真实集群。

③ **Broadcom 定制 AI 芯片扩至四客户：FY2027 四款 XPU 大批量出货**
链接🔗 https://www.eetimes.com/broadcom-bets-on-a-bigger-market-for-custom-ai-chips/
🎯 概要：EE Times 梳理 Broadcom 财报口径：FY2026 三款定制加速器为三家客户量产，FY2027 增至四款四客户，FY2028 至少五款下一代产品；FY2027 AI 半导体收入预测由 1150 亿美元上调至 1250 亿美元（含网络）。分析师估算一颗定制芯片加系统约 10 亿美元投入、需数万至数十万颗摊薄，推理是定制化激励最强的环节。
💡 点评：与第①条互为表里：Jalapeño 是需求侧证据，Broadcom 订单簿是供给侧证据。定制芯片的经济性成立条件是工作负载足够大且稳定——这也意味着 host CPU、网络与软件栈要为每家客户的 XPU 单独适配，通用 CPU 的价值从「算」转向「编排异构系统」。

④ **DeepSeek V4.1-Flash 训练混用 NVIDIA GPU 与华为 NPU**
链接🔗 https://www.theregister.com/ai-and-ml/2026/12/14/deepseek-hasnt-kicked-its-nvidia-habit-yet-but-its-spreading-the-wealth-to-huawei-npus/5316510
🎯 概要：The Register 报道 DeepSeek 披露 V4.1-Flash 采用 NVIDIA GPU 与华为昇腾 NPU 混合训练，尚未摆脱对 NVIDIA 的依赖，但已把部分训练负载分流到国产 NPU。
💡 点评：混合异构训练比「全替代」叙事更真实：软件栈、互联与数值一致性决定国产加速器能承接的负载比例。对 CPU 规划的启示是，调度层要同时管理多厂商加速器池，CPU 侧的任务分发与数据预处理开销随之上升。

⑤ **台积电在德州建 226 亿美元晶圆厂，美国先进产能再扩围**
链接🔗 https://www.eetimes.com/tsmc-to-build-22-6b-fab-in-texas/
🎯 概要：EE Times 12 月 16 日报道台积电将在德州 Brazos County 投资 226 亿美元建厂，从亚利桑那基地外扩；同州已有三星 Taylor 厂区（首厂投产、二厂在建、另规划三厂，投资或达 1330 亿美元）与 SpaceX Terafab。台积电 2026 年资本开支预算已上调至 600–640 亿美元，且未否认 2027 年仍可能供不应求。
💡 点评：产能地理从「台湾集中」向「美国多点」迁移，但投产周期以年计，短期缓解不了 AI 芯片与先进封装的紧缺。选址扎堆德州也把电力、水与人才竞争推到台前——晶圆厂选址本质上是能源选址。

⑥ **MLPerf v6.1 新增 Qwen3.5-397B GRPO：Vera Rubin 领跑智能体 RL 训练**
链接🔗 https://wccftech.com/nvidia-tensorrt-llm-nemo-rl-become-engines-that-accelerate-vera-rubin-in-rl-training/
🎯 概要：MLCommons 新结果中，56 加速器组 Vera Rubin 用 28.47 分钟完成 GRPO 后训练目标，GB300/GB200 约 40–42 分钟；1024 加速器组约 10.94 分钟。报道引 NVIDIA 口径称 decode 延迟占训练步一半以上、工具调用约占 5%。
💡 点评：基准本身比名次重要：MLPerf 把「智能体 RL 后训练」正式纳入测量，rollout（生成）而非梯度计算成为瓶颈。这直接抬高对推理侧内存带宽、低延迟互联与 host CPU 编排效率的要求，训练与推理的硬件边界继续模糊。

⑦ **Intel 在韩国推进 Crescent Island 推理 GPU 服务器与 CXL 内存机架**
链接🔗 https://www.thelec.net/news/articleView.html?idxno=16485
🎯 概要：The Elec 报道 Intel 韩国 12 月 15 日年终简报：与 23 家韩国企业（K-AI Full Stack Alliance）把 CPU/GPU 板级合作推进到明年测试与产品开发，覆盖明年发布的 Crescent Island AI 推理 GPU（大容量 LPDDR5X）；同时与韩国存储厂商讨论 AI 数据中心内存机架，并已与 Panmnesia 签 CXL 合作备忘录。Intel 预期内存机架普及将增加管理内存资源的 CPU 需求。
💡 点评：这条的 CPU 含义最直接：当 HBM 容量成为推理瓶颈、内存被抽离成独立机架按需分配时，负责地址映射、一致性与调度的 CPU 重新成为系统枢纽——CXL 内存池化是 Agentic CPU 的一条具体落点，而非口号。

## 二、🏗️ 架构与竞品分析

⑧ **Chipstrat《Peak Nvidia?》：顺风退潮后 NVIDIA 的增长靠什么**
链接🔗 https://newsletter.chipstrat.com/p/peak-nvidia
🎯 概要：Chipstrat 12 月 15 日长文复盘 NVIDIA 此轮上涨中行业顺风（需求爆发、供给紧缺、定价权）的贡献占比，并论证这些顺风正在消退。
💡 点评：与第①③条同读更完整：定制 XPU 抢推理份额、客户自研芯片量产、供给扩张，都会侵蚀「紧缺溢价」。评估 NVIDIA 后续要分清哪些是架构与生态的持久优势、哪些只是周期红利——差异不等于优势，顺风也不等于护城河。

⑨ **Q3 全球服务器收入 2276 亿美元同比增 97%：无加速器机器也翻倍**
链接🔗 https://www.nextplatform.com/compute/2026/12/15/to-infinity-and-beyond-with-ai-server-spending/5316581
🎯 概要：The Next Platform 引 IDC 数据：2026 年 Q3 全球服务器收入 2275.9 亿美元、同比 +97.3%、环比 +36.8%，出货 552 万台；GPU 服务器 1304 亿美元（均价约 21.39 万美元），其他 XPU 机器 273 亿美元；无加速器机器 699 亿美元、451 万台，收入同比翻倍以上，作者将其部分归因于智能体 AI 的沙箱集群需求与存储软件上量。
💡 点评：这是本期对 CPU 规划最硬的一条数据：加速器机器占收入 69.3% 但只占出货 18.3%，而纯 CPU 服务器的量价齐升说明 agent 沙箱、工具执行与数据服务正在独立拉动 CPU 需求。Agentic CPU 不是 GPU 的配角市场，而是已经出现在 IDC 账本里的增量。

⑩ **Gimlet Labs 把 NVIDIA GPU 与 Cerebras 晶圆级芯片拼成推理系统**
链接🔗 https://www.theregister.com/systems/2026/12/16/gimlet-labs-serves-up-nvidia-gpus-on-cerebras-dinner-plate-sized-chips-for-super-fast-inference/5316845
🎯 概要：The Register 报道 Gimlet Labs 的异构推理方案：NVIDIA GPU 与 Cerebras 晶圆级芯片协同，宣称在 Meta Muse Spark Open 模型上超过 1600 token/s。
💡 点评：prefill 与 decode 分工、SRAM 驻留与 HBM 容量互补，异构拼装正成为推理系统的默认形态。拼得越异构，中间的调度、KV cache 搬运与负载均衡越吃 CPU 与互联——系统集成能力本身在变成产品。

⑪ **GCPU：把 AI agent 的操作系统搬进 NVIDIA GPU 显存**
链接🔗 https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu
🎯 概要：Tom's Hardware 报道开源项目 GCPU 让模型、agent 文件与工具（bash/git/Python）都驻留在 GPU VRAM 内运行，宣称沙箱启动比 CPU 方案快 130 倍（开发者自测口径，未经独立复现）。
💡 点评：这是对 Agentic CPU 叙事的反向信号，值得认真对待：若工具执行能安全地进 GPU，CPU 的沙箱增量会被分流。但通用性、隔离强度与复杂工具链兼容性仍是硬门槛，130 倍是启动延迟而非任务完成时间——先按「值得跟踪的实验」而非「路线替代」处理。

⑫ **Intel Nova Lake 桌面芯片 Geekbench 7 泄漏：多核宣称领先上代旗舰约 10%**
链接🔗 https://www.tomshardware.com/pc-components/cpus/core-ultra-7-4850k-tops-270k-plus-by-10-percent-in-leaked-multi-core-test-yet-core-ultra-5-4650kf-sample-stumbles
🎯 概要：泄漏跑分显示 Core Ultra 7 4850K 多核领先上代旗舰 270K Plus 约 10%，但 Core Ultra 5 4650KF 样品表现不佳；均为未发布样品的单一基准泄漏。
💡 点评：样品跑分只能当温度计不能当结论，频率、功耗墙与内存配置都未知。结合第⑦条 Nova Lake 含大 L3 缓存型号的消息，Intel 客户端路线在补缓存短板；服务器侧 Diamond Rapids 才是与本报告主线更相关的变量。

⑬ **ServeTheHome 评测 MSI Ryzen AI Max+ 395 系统：统一内存的功耗账**
链接🔗 https://www.servethehome.com/msi-pro-max-edge-ai-review-ryzen-ai-to-the-max/
🎯 概要：ServeTheHome 实测搭载 AMD Ryzen AI Max+ 395 的 MSI PRO MAX EDGE AI+，重点在整机功耗表现与边缘 AI 定位。
💡 点评：大统一内存 APU 是「小模型本地推理 + agent 工具执行」的天然载体，与云端沙箱形成两端分工。实测功耗数据比峰值 TOPS 更能说明这类机器能否 7×24 跑 agent 负载。

## 三、🖥️ 平台、存储与互联

⑭ **曙光 scaleX192：192 张海光卡单柜互联，宣称 FP4 1.2 EFLOPS、统一寻址 55.3TB**
链接🔗 https://finance.biggo.com/news/23183e25-9435-4708-b153-c3c6310d16e3
🎯 概要：发布会报道称 scaleX192 以一层 HySwitch 2.0 实现 192 卡全互联，单卡互联带宽 3.2TB/s、交换容量 38.4Tbps，聚合内存带宽约 1.38PB/s；另有约 10.5 万卡集群设计（1056 台 scaleX96）。同场海光还发布面向 agent 沙箱场景的 C86-4G/H 处理器：96 物理核、384 线程、最高 3.2GHz、192MB L3。全部为厂商披露，无第三方基准与具名客户部署；有报道估算 scaleX192 整柜功耗超 1MW。
💡 点评：两点值得记：一是国产路线明确用「超节点规模 + 统一寻址」对冲单卡差距，代价是整柜功耗与供电基建；二是 C86-4G/H 直接以 agent 沙箱为卖点做 96 核/384 线程设计，说明 Agentic CPU 已成为国产厂商的产品定义语言——高线程密度与大缓存的取舍值得与 Venice、Diamond Rapids 对照看。

⑮ **OCP 2026：800V DC 让 AI 数据中心故障保护变难，固态断路器找经济性**
链接🔗 https://www.viksnewsletter.com/p/ocp-2026-power-protection-and-fault
🎯 概要：Vik's Newsletter 解析机架向 800V DC 演进后短路能量与电弧风险上升，传统机电保护响应太慢，固态断路器在何种规模下算得过账。
💡 点评：当单柜走向 500kW–1MW（见第⑭条），供电保护从配电细节变成系统可用性问题。芯片规划要把「每柜功耗上限」当作与算力同级的约束输入，否则纸面 FLOPS 无法落地。

⑯ **Semiconductor Engineering：机架向 1MW 演进，token 成本取决于整系统协同**
链接🔗 https://semiengineering.com/architecting-ai-factories-what-the-next-ai-stack-makes-possible/
🎯 概要：文章讨论 AI 工厂架构：每美元 token、每瓦性能与 TCO 越来越由计算、内存、网络、供电与软件的整系统协同决定，而非单芯片峰值。
💡 点评：与第①条的设施级功率口径一致——评测与采购都在从「芯片参数」转向「系统产出」。CPU 在其中的份额要用任务完成率与系统利用率来证明，而不是核心数。

⑰ **增益单元存储（gain-cell）进 2.5D chiplet：为 LLM 推理做近存**
链接🔗 https://semiengineering.com/gain-cell-memory-for-energy-efficient-llm-inference-on-2-5d-chiplet-architectures-usc-stanford-yale/
🎯 概要：USC/Stanford/Yale 的 Let2Gain 工作把 2T 增益单元存储集成到 2.5D chiplet 架构，目标是降低 LLM 推理中 KV cache 等数据的搬运能耗（学术原型口径）。
💡 点评：近存/存算方向的又一证据：推理瓶颈在数据搬运而非乘加。学术方案离量产远，但它指出的「缓存层级重构」与 CXL 内存池化、SRAM 驻留是同一问题的不同解法，CPU 侧的缓存与内存控制器设计会被牵动。

⑱ **TrendForce 周报：MLCC 供应商 1Q27 定价分化，DRAM 交期略缩短**
链接🔗 https://insights.trendforce.com/p/weekly-radar-014
🎯 概要：TrendForce Weekly Radar 014 称元件供应状态大体不变，MLCC 厂商对 2027 年一季度定价态度分化，DRAM 交货周期略有缩短。
💡 点评：DRAM 交期边际改善不等于价格拐点，HBM 与通用 DRAM 的产能分配仍是主变量。对服务器 CPU 出货而言，内存配套往往比 CPU 本身更早成为交付瓶颈，值得持续跟踪。

## 四、📊 趋势洞察

**一、推理定制化进入「可测量」阶段，评测口径决定结论。** 本期三条互锁：Jalapeño 的 AgentX 预览（①）、Broadcom 四客户量产（③）、Chipstrat 对 NVIDIA 顺风的拆解（⑧）。定制芯片的优势只在特定延迟切片与设施级功率口径下成立，延迟放宽后倍数迅速收窄。往后看任何「X 倍于 NVIDIA」的宣称，先问三件事：什么延迟、什么功率口径、谁提交的结果。

**二、Agentic CPU 的需求已从叙事变成账本与产品定义。** IDC 数据显示无加速器服务器收入同比翻倍（⑨），海光直接以 agent 沙箱定义 96 核处理器（⑭），Intel 预期 CXL 内存机架拉动 CPU 需求（⑦），MLPerf 把智能体 RL 纳入基准且 rollout 成瓶颈（⑥）。反向信号是 GCPU 把沙箱搬进 GPU（⑪）。净判断：CPU 增量真实存在，但形态在分化——沙箱执行、内存编排、异构调度三类负载对核数、单核性能、缓存与 I/O 的要求并不相同，下一代 CPU 规划应按负载拆分而非一个规格打天下。

**三、系统规模对冲单卡差距，功耗成为硬约束。** scaleX192 用 192 卡统一寻址对冲能效差距（②⑭），Gimlet 用 GPU+Cerebras 异构拼装（⑩），机架功率向 1MW 演进并倒逼 800V DC 保护升级（⑮⑯）。竞争单位已从芯片变成整柜乃至数据中心，FLOPS 宣称必须附带功耗与供电条件才有意义。

**四、供给侧扩产与瓶颈转移并行。** 台积电德州 226 亿美元新厂（⑤）与三星、SpaceX 同州扎堆，显示先进产能地理重构加速；但投产以年计，短期瓶颈仍在先进封装、HBM 与电力。DRAM 交期略缩短（⑱）是边际信号，不构成供需反转证据。

📡 信源状态：采集器 24/24 源成功，共 85 条；SemiAnalysis 免费 feed 本窗 0 条，已按要求 web-check 其官网动态，补入 AgentX 结果（经二手报道核对，原始为 SemiAnalysis 12 月 15 日披露）。webcheck 源中 Intel、AMD/ROCm、Google Cloud、HPCwire、MLCommons、Hot Chips 已逐一核查：Intel 与 MLCommons 有窗内条目入选（⑦⑥），AMD Hyperloom 为纯软件工具扩展未入选，Google Cloud 与 Hot Chips 未找到窗内原始新文，HPCwire 未找到窗内可确认日期的原始条目，均未凑数。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-chip-news/2026-12-17_daily-chip-news_定制芯片竞速.md（仓库归档由 08:15 归档任务统一上传）
