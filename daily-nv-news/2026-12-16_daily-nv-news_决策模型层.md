# 🎯 每日英伟达速递-20261216-决策模型层

> 本期窗口：NVIDIA Dev Blog 近 15 天 + NVIDIA Newsroom，共采集 43 条（Dev Blog 28 条、Newsroom 15 条），精选 14 条。数字口径按原文标注：厂商宣称、合作方测试与独立榜单不混写。

## 📣 官方发布

① **Vera Rubin 在 AWS EC2 正式可用：P7 UltraServer 宣称 2.3x GPU 算力，Vera CPU 同步进云**
链接🔗 https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/
🎯 概要：Amazon EC2 P7-VeraRubin UltraServers（含 Vera Rubin NVL72）与 P7-Rubin 实例正式可用，NVIDIA 宣称前者 GPU 算力为上一代 P6e-GB300 的 2.3 倍、后者为 P6-B300 的 2.6 倍（厂商口径，未给同负载实测细节）。双方还在推进 Vera CPU 基础设施上 AWS，原文明确其角色是托管 sandbox、运行 agent/工具/代码、检索与处理上下文；软件侧 SageMaker HyperPod Inference 已支持 Dynamo 的 KV 感知路由与 prefill/decode 分离，cuVS 向量索引宣称最高 10x 建索引速度、约 1/4 成本。
💡 点评：这是本期对 CPU 规划最直接的一条：云厂商把 Vera CPU 的卖点写成「agent 主机层」而非通用计算，sandbox 密度、工具调用与上下文处理被正式列为与 GPU 并列的瓶颈。2.3x/2.6x 是算力口径而非 tokens/美元，选型时仍需同模型、同延迟 SLA 的实测。

② **Perplexity Computer 落地 NVIDIA 内部：云端 GPU + 本地 DGX Spark/RTX 的混合 agent**
链接🔗 https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/
🎯 概要：Perplexity 的 agent 平台在云端跑 NVIDIA GPU（Dynamo、FlashInfer 与自研 CuTeDSL 内核优化），本地版 Portable Computer 跑 DGX Spark、RTX Spark PC 与 RTX GPU，Nemotron 负责多模型编排与端侧 agent，OpenShell 做 sandbox 隔离与策略治理。NVIDIA 称内部试点超过 200 万次会话、平均每次 15 个 agent 动作；周度战略报告由 1 小时以上压缩到分钟级，零售商品匹配准确率由 95% 升至 99%（均为 NVIDIA 自述的内部使用数据）。
💡 点评：云—端混合的划分标准是数据敏感性与边际成本，而非模型大小；本地零边际成本推理 + 云端升级的模式，意味着端侧与边缘主机 CPU 的常驻 agent 负载会长期存在，功耗与待机效率比峰值性能更重要。

## 一、🔥 Agentic AI / 生成式 AI

③ **Nemotron 3.5 Decision：8B 开源决策模型不生成文本，只输出每个选项的概率**
链接🔗 https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
🎯 概要：NVIDIA 首个决策模型，输入「状态+问题+选项列表」，直接返回各选项概率，低置信度再升级给大模型或人工。原文引 OpenRouter 数据称决策类请求 2026 年 9 月中至 10 月底已占全部请求 20% 以上。性能上，Hugging Face Decision Index 显示其在单张 RTX PRO 6000 上中位延迟约 18ms/决策，为 5B–10B 参数档最快；EXO Labs 的 local.ai 独立基准在 DGX Spark 上将其列入速度—精度前沿。合作方数据包括：CrowdStrike 微调后安全分诊准确率相对提升 15%、算力约 1/5；Thoughtworks 银行助手基准中拦截 59/66 隐藏提示注入、72/72 敏感数据输入，耗时 0.48 秒/条对推理模型 14.2 秒；SAP 发票流程 4062 条留出决策答对 98.7%。
💡 点评：Agent 栈正在分层：大模型负责生成，小型决策模型负责路由、安全检查与分诊。18ms 级、每步必调用的负载形态对主机侧意味着高频小请求与低尾延迟要求——这类「控制面推理」跑在 GPU 还是 CPU 上，将直接影响下一代 CPU 的 AI 加速与内存带宽设计。

④ **TensorRT LLM 拿下 MLPerf v6.1 RL 训练最快：rollout 占训练步大头，decode 占 rollout 54%**
链接🔗 https://developer.nvidia.com/blog/nvidia-tensorrt-llm-delivers-fastest-mlperf-v6-1-rl-training-on-nvidia-vera-rubin/
🎯 概要：MLPerf Training v6.1 新增 Qwen3.5 397B GRPO 基准（约 10 个训练步达目标精度），TensorRT LLM 作 rollout 引擎的 Vera Rubin 提交在 56、64、1024 GPU 三档均为最快：56 卡 28.47 分钟、64 卡（Nebius 提交）24.82 分钟。64 卡配置下单条 rollout 约 140 秒，其中 decode 76.2 秒（54%）、首 token 前 20.1 秒、sandbox 启停 14.7 秒、工具仅 7.2 秒（约 5%）；每条轨迹约 30 次依赖调用、上下文 8k→30k tokens、前缀缓存命中约 96%。优化包括 ADP 同步合并使每迭代快约 16%、分片到分片权重 refit 使 refit 时间降约 88%（21 秒→2.5 秒）。
💡 点评：RL 后训练的瓶颈已从「训练算力」移到「rollout 推理 + 环境交互」的配比问题。原文特别点名 host CPU 被 Gym 与 sandbox 争抢——训练集群的主机 CPU 配比需要按 sandbox 并发而非 GPU 数量来规划，这是容易被低估的一行 BOM。

⑤ **Amazon Ergo 上 Vera Rubin NVL72：1.1T MoE 编程 agent 宣称高交互下 10x 吞吐/GPU**
链接🔗 https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/
🎯 概要：Ergo 为 Amazon 开源权重模型，总参数 1.1T、每 token 激活 55B，256 路由专家选 8 加 1 共享专家，1M tokens 上下文，混合滑动窗口与全局注意力（64 层中仅 16 层全局层保留完整 KV cache），配约 3B 的 DSpark 草稿模型做投机解码。NVIDIA 与 RadixArk/SGLang 优化后宣称：Vera Rubin NVL72 上最高约 89,500 tokens/秒/GPU（含输入与缓存输入）、整机约 650 万 tokens/秒，GB300 NVL72 为 58,500；高单用户速率下吞吐/GPU 最高 10x、tokens/美元估算 6x（后者基于假设的 GPU 小时成本，非实测价格）。
💡 点评：10x 只出现在高交互（高单用户速率）区间，低交互区间的差距小得多，引用时必须带条件。架构上「只有 1/4 层保留完整 KV」是长上下文 agent 的成本关键，也说明 KV cache 容量规划不能按全注意力模型外推。

⑥ **零售购物助手蓝图实测：前缀缓存关掉后 TTFT 翻倍、吞吐最多降 40%**
链接🔗 https://developer.nvidia.com/blog/serve-more-shoppers-at-once-scale-your-retail-ai-assistant-with-nvidia-nemotron/
🎯 概要：基于 Nemotron 3.5 Super VL 的开源参考 agent，用 25 条脚本化购物旅程录制真实流量回放：每轮 880 次模型调用、约 930 万 prompt tokens 对 12.6 万 completion tokens，比值约 74:1，prompt 均长 10,608 tokens。在 4×H100、vLLM 上，64 并发时开前缀缓存 TTFT p50 602ms 对关缓存 1,168ms，吞吐 5.4 对 3.2 请求/秒（1.7x），缓存命中约 60%；按此估算支撑 100 请求/秒需 76–128 张 H100，取决于缓存命中比例。原文明确数字是方法演示而非基准。
💡 点评：74:1 的输入输出比是 agent 负载与聊天负载的根本差异：成本由重复读入的上下文主导。缓存亲和路由、KV 卸载到主机内存、prompt 前缀稳定性，这三件事的收益量级与换一代 GPU 相当，主机内存容量因此成为推理节点的硬约束。

## 二、🏗️ 数据中心 / 算力

⑦ **Health Validation：给 AI 工厂节点做统一健康裁决，PASS 也要看检查覆盖率**
链接🔗 https://developer.nvidia.com/blog/evaluating-gpu-node-health-in-ai-factories-with-nvidia-health-validation/
🎯 概要：DSX 平台的健康验证工具包用共享检查目录评估单节点 GPU/CPU 状态、NVLink、Xid 错误与 mlx5 RDMA 链路中断，输出带严重度与处置建议的 NodeVerdict（drain、reset_gpu、service_required 等有序动作），但不自动执行。GB200 已验证、GB300 为实验支持。原文反复强调：被跳过的检查不计入严重度，全部跳过也可能报 PASS，准入决策必须同时核对必需检查是否真的跑过；退出码 0 也不等于可准入。
💡 点评：大规模集群的可用性正在从「监控告警」走向「准入裁决」：一个不健康节点拖慢整个分布式作业，健康检查的统一目录与版本化阈值本身成为平台资产。对运维方的提醒很实在——覆盖率盲区比已知故障更危险。

⑧ **Tensor Flop Utilization（TFU）：用遥测替代公式测 GPU 效率，LLM 训练均值仅 17.2%**
链接🔗 https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/
🎯 概要：TFU = Tensor Core 管线活跃度 × SM 时钟/参考时钟，来自 DCGM 遥测，无需逐模型推导 FLOPs/token。验证：在 6,144 张 GB200、约 30 天的 MoE 混合架构预训练中，TFU 与应用上报 MFU 平均差在 1 个百分点内，174 个作业相关性 0.98；其研究样本中 608 个 H100 生产作业有 82 个 FLOPs 算错。舰队统计（54.8M GPU 小时）显示通用 LLM 训练 GPU 小时加权 TFU 均值 17.2%，推理 5.8%，多模态训练 11.4%；787 个运行达 30% 以上。局限：计入 padding 与重计算的 Tensor Core 工作，会比 MFU 读高 1–2 个百分点。
💡 点评：这是本期最值得收藏的方法论文章。17.2% 的均值说明舰队级效率空间主要不在芯片峰值，而在调度、数据供给与作业配比；同时 TFU 与 MFU 互相校验的思路，可直接迁移到任何加速器的利用率度量设计。

⑨ **NIM 自动调优：37 个开源模型几何平均 1.39x 吞吐，最高 2x**
链接🔗 https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/
🎯 概要：NIM 用 agent 驱动、测量把关的搜索流程调 KV cache 精度、批大小、CUDA graph、内核与投机解码，固定权重/精度/并行度/上下文，只改运行时配置；约束为平均 ITL ≤20ms、TTFT ≤10s。58 个模型-GPU 组合几何平均 1.39x；Gemma 4 26B 在 H200 上 2.01x、Llama 3.1 8B 在 GB300 上 1.96x（均未用投机解码），也有三个组合仅在默认配置 3% 以内。同一模型在不同 GPU 上收益差异明显，如 Mistral Small 4 在 B200 上 1.63x、H200 上无增益。
💡 点评：1.39x 的几何平均比「最高 2x」更能说明问题：默认配置离效率前沿普遍还有三到四成距离，且这段距离靠软件搜索而非硬件。推理软件栈的自动调优能力正在成为与芯片同等重要的竞争维度。

⑩ **Mokka + DSX Air：硬件到货前在 CPU 节点上模拟 GPU 集群，预演故障处置**
链接🔗 https://developer.nvidia.com/blog/how-to-validate-an-ai-factory-software-stack-ahead-of-hardware-delivery/
🎯 概要：开源项目 Mokka 在普通 CPU 节点的 Kubernetes 上模拟 GPU、SuperNIC 与交换织构的接口层（mock NVML、PCI/sysfs、CDI、NVLink/Fabric Manager 状态），真实 nvidia-smi、GPU Operator、DCGM、Slurm 等可未修改运行；它不跑 CUDA 内核、不是模拟器。配合 DSX Air 的网络拓扑仿真，可注入 lost/fallen_off_bus/ECC 不可纠正与 Xid 79，验证修复控制器是否正确 cordon/drain；规模测试从 36 节点扩到 2,304 节点，瓶颈常是单副本 labeler、MongoDB 内存或 conntrack 表而非 Kubernetes 本身。内置 8 种 GPU profile（含 vrnvl72）。
💡 点评：把 bring-up 与故障演练左移到硬件交付之前，压缩的是机房点亮到产出有效算力的周期。对平台团队的启示是：控制面软件的规模上限要用仿真先测，真实集群里发现的代价高一个数量级。

## 三、🔬 开发工具与框架 / 其他领域精选

⑪ **DirectX Shader Model 6.10：神经网络直接在 HLSL 着色器里训练与推理**
链接🔗 https://developer.nvidia.com/blog/whats-new-for-game-developers-directx-shader-model-6-10-and-rtx-mega-geometry/
🎯 概要：微软 DirectX Agility SDK 1.621 使 DirectX Linear Algebra 在 Shader Model 6.10 正式可用，把 Cooperative Vectors 与 WaveMMA 合并为一个 HLSL API，在 RTX GPU 上硬件加速着色器内的向量-矩阵与矩阵-矩阵运算。RTX Neural Shading SDK 用其在着色器内训练/评估小网络复现复杂材质，Neural Texture Compression 新增平台无关的 LinAlg 路径（此前仅 CUDA）。另 WaveWorks 2.2 以 MIT 协议开源并新增 CPU 风浪后端；《Gears of War: E-Day》用 RTX Mega Geometry 让光线追踪打在全细节 Nanite 网格上，修复阴影/反射缺失。
💡 点评：神经渲染从「CUDA 旁路」进入图形 API 标准层，意味着端侧 GPU 的矩阵单元利用率会随游戏与创作负载自然上升；WaveWorks 加 CPU 后端也提醒：物理仿真仍是 CPU/GPU 协同的典型负载。

⑫ **Halos SAFE：用场景迁移+VLM 评审+统计合并加速自动驾驶安全验证**
链接🔗 https://developer.nvidia.com/blog/how-to-evaluate-autonomous-vehicle-behavior-and-safety-performance-with-nvidia-halos-safe/
🎯 概要：三组件框架：Scenario Transfer 把真实行车记录仪中的危险交互（如切入）用基于 Cosmos 3 的视频扩散模型与 agent 工作流移植进常规日志的神经重建场景，做有/无危险对照测试；Safety Reasoner 是 VLM，分析仿真视频与日志解释潜在不安全行为、排人工评审优先级（原文明确其可能幻觉，只作分诊）；Data Science 用控制变量法把少量目标策略实测与低成本仿真、其他策略/地区数据合并，在不引入 real-to-sim 偏差的前提下收紧风险估计置信区间。示例策略为 Alpamayo 2 Edge，对照 Qwen-Drive-1.0。
💡 点评：安全验证的瓶颈从「跑多少里程」变成「如何统计地使用仿真」：生成危险场景、自动分诊、偏差校正三件套，同样适用于机器人与工业 Physical AI 的验证体系设计。

⑬ **NCCL 2.32 运行时诊断：主动带宽校验 + RAS 一致性检查，专抓「慢而无错」**
链接🔗 https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/
🎯 概要：两类诊断均内置、仅提示不中止。主动诊断在 communicator 初始化时同步运行，2.32 新增 ib_write_bw 同 NIC/跨 NIC 带宽校验，偏离中位数 30% 以上的 rank 被点名；示例中被占用 NIC 的 rank 仅 136.1 Gbit/s 对中位数 440.0，清除竞争进程后恢复至 439.6/440.7/441.2，诊断耗时约 5.7 秒。RAS 诊断异步比对全 job 配置，2.32 新增 PCIe ACS/ATS/IOMMU、Xid/SXid、驱动版本、NVLink 链路数/速率与传输路径检查；示例中 64 节点 job 因单节点未设 NCCL_IB_HCA 而整体慢 30%，512 rank 的 RAS 查询 41.8ms 返回。
💡 点评：「一个节点拖慢全 job 且无任何报错」是超大规模训练最贵的故障形态。把一致性检查做进通信库、用中位数离群而非绝对阈值判读，是可迁移到任何集合通信与集群软件的设计。

⑭ **CUDA Tile 与 SIMT 互操作预览：tile 内核直接调用 cuFFTDx 等库函数**
链接🔗 https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/
🎯 概要：CUDA 13.5 预览 Tile/SIMT 互操作，tile 内核可直接调用 SIMT 库设备函数，省去经全局内存交换中间结果。库以 .tilelib 文件声明函数与实现约束（线程数、数据布局、共享内存、同步方式），tile 编译器在编译期选实现、排数据、插屏障，合成单个内核。已提供或排期：MathDx Tile 0.5.0（cuFFTDx/cuBLASDx/cuSolverDx/nvCOMPDx）、NVSHMEM 3.9.0、Warp 1.20.0。分布式 3D FFT 示例在 VR200 NVL72 上 512³–2048³、1–64 GPU 与 cuFFTMp 性能相当、扩展性相近（厂商自测）。
💡 点评：Tile 编程模型补上「调用成熟库」这块短板后，才真正具备替代手写 SIMT 的完整性；编译器承担布局与同步决策的方向，与 CPU 侧自动向量化/库分发的演进逻辑一致。

## 四、📊 趋势洞察

**第一，Agent 栈正在形成明确的「决策层」，且它改变了主机侧的负载形态。** 本期三条证据指向同一件事：Nemotron 3.5 Decision 把路由、安全与分诊从大模型生成中剥离成 18ms 级的概率输出（③）；Perplexity 的云—端混合以数据敏感性划界、本地常驻 agent（②）；零售蓝图显示 agent 流量输入输出比约 74:1、成本由上下文复用决定（⑥）。合起来的图景是：每一步 agent 动作伴随多次小决策、长上下文重复读入与工具/sandbox 执行，主机 CPU 与内存系统承担的是高频控制面 + 大容量 KV/上下文搬运，而非传统意义的「喂数据给 GPU」。AWS 把 Vera CPU 的定位写成 sandbox 与上下文处理（①），正是这一判断的云厂商版本。下一代 CPU 规划若仍按「GPU 附属主机」配比内存带宽与核数，会在 agent 负载上系统性低估。

**第二，性能竞争的主战场从峰值算力移向「配比与利用率」。** MLPerf RL 基准里 decode 占 rollout 54%、工具仅 5%、host CPU 被 sandbox 争抢（④）；TFU 舰队统计显示 LLM 训练平均利用率 17.2%、且 608 个作业中 82 个 FLOPs 算错（⑧）；NIM 靠运行时自动搜索在 58 个组合上拿到几何平均 1.39x（⑨）。三条共同说明：同代硬件之间，rollout/训练配比、缓存亲和、运行时调优与度量口径造成的差距，量级不亚于一代芯片迭代。对产品规划的含义是，规格表上的峰值 FLOPS 越来越不能单独预测交付性能，配套的度量工具（TFU 式遥测）、自动调优与参考配比（CPU:GPU:sandbox 并发）应作为产品的一部分一起设计。

**第三，AI 工厂运维正在软件化、左移化，故障形态以「慢而无错」为主。** Health Validation 把节点准入做成带覆盖率核对的裁决（⑦），NCCL 诊断专抓单节点配置漂移造成的全 job 30% 减速（⑬），Mokka+DSX Air 把 bring-up 与故障演练移到硬件到货之前（⑩），Halos SAFE 则把同样的「生成场景—自动分诊—统计校正」思路用在自动驾驶验证（⑫）。这条线的共同点是：规模越大，显性故障越少、隐性不一致越贵，平台价值从硬件本身转向检查目录、一致性比对与仿真验证体系。谁的软件能更快定位「哪一个节点不一样」，谁的集群有效算力就更高——这也是评估任何 AI 基础设施方案时应单列的一组指标。

## 📡 信源状态

- NVIDIA Dev Blog：采集成功，28 条（近 15 天窗口，seen 去重后）
- NVIDIA Newsroom：采集成功，15 条
- 无 RSS 补充核查源（webcheck 清单为空）；本期无采集失败源
- 精选 14 条：官方发布 2 条、Agentic AI 4 条、数据中心/算力 4 条、开发工具与其他 4 条；与昨日报告无重复条目

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-nv-news/2026-12-16_daily-nv-news_决策模型层.md（仓库归档由 08:15 归档任务统一上传）
