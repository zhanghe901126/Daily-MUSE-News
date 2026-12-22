# 🎯 每日芯片速递-20261221-双IO带宽战

> 本期 16 条（目标 15–20）。周末素材偏薄，采集器返回的 Qualcomm/Alphawave、Vik's Newsletter、MIT 形式验证、UCLA/imec Chiplet、EE Times 后量子、NetApp Lustre、Dynatron 散热器等条目昨日已报，本期剔除不重复；美光 HBM 售罄、Arc Pro B70 评测、OpenAI Jalapeño 此前已报，亦不重复。

## 一、🔥 芯片热点

① **Chips and Cheese 实测 AMD Venice SoC：双 IO Die、单 socket 读带宽约 1.42 TB/s，SPEC CPU2026 浮点领先 Graviton5 与 Vera（实测，12 月 20 日）**
链接🔗 https://chipsandcheese.com/p/amds-venice-soc-navigating-the-data
🎯 概要：SP7 系统配 16 通道 64GB MRDIMM-12800，理论带宽 1638 GB/s/socket，约为 Turin DDR5-6400 上限的 2.67 倍。Venice 是 Rome 以来首款双 IO Die 的 EPYC，每颗 IO Die 处理约 800 GB/s；9996（256 核 Zen 6c）实测读约 1.42 TB/s（理论值 86%，约为 9575F 的 2.5 倍），9686F 约 1.25 TB/s——12 核 Zen 6 CCD 每颗只有 3 条 IO 链路（32 核 CCD 为 4 条），先撞 fabric 上限而非 DRAM 上限。代价是 NPS1 跨 IO Die 条带化加约 17–18 ns 内存延迟，CCD 间缓存行传输 180–265 ns（Turin 约 150 ns）、跨 socket 450–480 ns（Turin 约 290 ns）；AMD 因此把 NPS2 设为默认，9996 在 NPS2 下 SPEC CPU2026 整数 +7%、浮点 +14%。对比中 9996 总分最高，NPS2 下整数为 Graviton5 的 1.4 倍以上、浮点 1.6 倍以上；9686F 在 NPS1 下整数领先 Vera 16%、浮点 32%（折算每核 Zen 6 对 Olympus 约 +7%/+21%）。作者判断 Intel 在 Diamond Rapids 明年上市前无可与 Venice 竞争的 x86 产品。
💡 点评：这是本期对下一代 CPU 规划最有价值的一条：Venice 的胜负手不是核心数，而是 MRDIMM 把 socket 带宽推到约 1.6 TB/s 后，CCD→IO Die 链路数、IO Die 拆分与 NUMA 默认策略如何重新分配带宽与延迟。9686F「先撞 fabric」与 NPS1 的 17–18 ns 税说明：带宽翻倍后，片上互联与拓扑暴露方式（NPS 默认值）直接决定有效性能，规划时应把链路预算、NUMA 暴露与调度亲和当作一等参数，而不是封装细节。

② **Intel CEO 称已有单一客户为 Crescent Island 推理 GPU 承诺近 22 亿美元订单，另一家超大厂将跟进（媒体报道，12 月 20 日）**
链接🔗 https://www.calcalistech.com/ctechnews/article/5ktcs698b
🎯 概要：Calcalist/CTech 12 月 20 日报道，Intel CEO 陈立武称「我们只有一个客户向我们承诺了近 22 亿美元订单，还有另一家超大厂也会来」；Crescent Island 首次流片已通过、客户可立即使用，2027 年 ramp，Intel 正在评估产能能否满足需求。该 GPU 面向推理，用 LPDDR5X 而非 HBM，宣称最高 480GB 内存、1.5 TB/s 带宽、1.3 PFLOPS FP8、350W。报道未披露客户身份、GPU 数量、交付时间，也未说明 22 亿美元是具约束力采购还是长期订单承诺；Intel 副总裁 John Pitzer 本月在 Wells Fargo TMT 峰会上亦称该 D 系列 GPU 需求强劲。
💡 点评：与昨日「Intel 与 23 家韩国企业合作 Crescent Island + Xeon 服务器」互为表里：生态合作之外出现了量级明确的订单信号。但口径必须卡住——这是 CEO 表述经媒体转述，约束力、数量、交付节奏均未披露，不能直接换算成出货或份额。用 LPDDR5X 绕开 HBM 约束换取 480GB 容量，是推理侧「容量优先、带宽次之」的典型取舍，其成败取决于单位 token 成本而非峰值 PFLOPS。

③ **SemiAnalysis InferenceX：MI355X TokenSpeed 用 KV 分片使单 GPU 峰值吞吐升至 2.4 倍，tokens/美元为 B300 的 1.12–1.58 倍（实测，12 月 20 日）**
链接🔗 https://inferencex.semianalysis.com/news/2026-12-20-glm-53-mi355x-tokenspeed-kv-sharding
🎯 概要：FP4 AgentX 基准上，TokenSpeed 把每个请求的 KV cache 分片到 TP4 的四颗 MI355X 上，KV 池容量变为四倍，并发曲线由 16 延伸到 48 个请求，单 GPU 峰值总吞吐由 19.0K 升至 44.8K tok/s（约 2.4 倍）；在两者共同覆盖的每个 P90 速度点（35–290 tok/s/user），MI355X 的 tokens/美元为 Dynamo SGLang 上 B300 的 1.12–1.58 倍。对比曲线为 12 月 8 日与 12 月 20 日的 GLM-5.2/GLM-5.3 744B 结果。
💡 点评：同一硬件、纯软件改动拿到 2.4 倍峰值，瓶颈显然在 KV 容量而非算力——长上下文 agentic 负载下，KV 池大小决定能并行多少 agent。对 CPU 规划的推断（推断）：KV 分片/卸载、prefix cache 命中与跨节点 KV 搬运会把更多压力推到 host 侧的内存容量、带宽与互联，host CPU 的内存子系统规格应按 KV 工作集而非仅操作系统需求来定。

④ **AMD 称单颗 192GB Ryzen AI Max PRO 400 可跑 DeepSeek 7630 亿参数 V4.1 Flash，135GB 查找表放 SSD、最高 32 tok/s（厂商宣称经媒体报道，12 月 20 日）**
链接🔗 https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-runs-deepseeks-massive-763-billion-parameter-flash-ai-model-on-a-single-192gb-ryzen-chip-by-keeping-a-135gb-lookup-table-on-the-ssd-hits-up-to-32-tokens-per-second-with-a-drafter
🎯 概要：Tom's Hardware 报道 AMD 宣布 Ryzen AI Max PRO 400 系列 PC 支持 DeepSeek 最新 7630 亿参数 V4.1 Flash 模型；配置最高 192GB CPU/GPU 统一内存时，以较低精度运行，并把 135GB 查找表放在 SSD 上，配合 drafter（推测解码草稿模型）最高达 32 tok/s。
💡 点评：主角其实是内存层级而非算力：统一内存容量 + SSD 卸载查找表 + 推测解码，三者拼出「单芯片跑 763B」的演示。32 tok/s 为厂商宣称的最高值，精度、上下文长度与持续速度未在摘要中披露，不能与数据中心系统的同口径数字直接排名；但它印证了端侧/工作站推理的竞争轴正在从 TOPS 转向可寻址内存容量与层级间搬运效率。

⑤ **SemiAnalysis：内蒙古数据中心承诺容量约 34GW、已交付约 4GW，2027 年电力接入将趋紧（机构估算，12 月 20 日）**
链接🔗 https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias
🎯 概要：SemiAnalysis 中国数据中心模型估算，截至 11 月乌兰察布承诺容量约 25GW、内蒙古全区约 34GW，高于此前公开数字；其中约 4GW 已交付、约 4GW 在建、约 7GW 有已宣布建设时间表，其余处于土地/电力配额早期阶段，预计在运容量 2026–2028 年增至三倍。乌兰察布机架利用率在快速建设中保持 65% 以上，隐含负载率由 2025 年约 60% 升至 2026 年 8 月约 80%；数据中心用电约占全市 9%。电力总量充裕但送到园区难，内蒙古正建专用电力基础设施，规划支撑 7.6GW 负荷，2027 年预计偏紧。文中还提到 10 月中国电信在和林格尔上线万卡级昇腾 950DT 集群、8 月阿里在乌兰察布发布真武 M890 超节点（均为文中转述）。
💡 点评：34GW 是「承诺」口径而非在运口径，已交付仅约 4GW，引用时必须分开。真正值得跟踪的是利用率与负载率双高——说明已交付机架在忙、不是空转，瓶颈正从土地/配额转向电力接入。对芯片需求的含义是时序问题：承诺容量决定上限，电力接入与芯片供应决定哪一年兑现。

⑥ **ASUS AI POD with NVIDIA Vera Rubin NVL72：整机架工厂验证与测试的厂商说法（赞助内容，12 月 18 日）**
链接🔗 https://www.theregister.com/ai-and-ml/2026/12/18/sponsored-from-ai-compute-to-ai-factory-what-it-takes-to-put-asus-ai-pod-with-nvidia-vera-rubin-nvl72-into-production/5316457
🎯 概要：The Register 标注为 SPONSORED FEATURE 的文章称，组织不应把整机架 AI 当作一堆组件来拼，ASUS 的工厂验证与测试正是为此而设，主题是把 ASUS AI POD（NVIDIA Vera Rubin NVL72）投入生产所需的工作。
💡 点评：明确标注的赞助内容，只作信号不作证据：它反映 OEM 正在把「整机架交付前的工厂级验证」包装成卖点，与 Vera Rubin 这类机架级系统的集成复杂度上升一致。文中若有性能或交付数字均属厂商宣称，本期不引用。

⑦ **美国将三家 NVIDIA 投资的日本 AI 企业列入实体清单，指涉芯片走私（媒体报道，12 月 20 日）**
链接🔗 https://www.tomshardware.com/tech-industry/policy/us-blacklists-three-nvidia-backed-japanese-ai-firms-for-chip-smuggling-adds-them-to-entity-list-move-comes-amid-scrutiny-of-nvidia-commerce-sec-lutnick-for-chip-smuggling
🎯 概要：Tom's Hardware 报道，Ubitus、Visual Technology 与 NHP Solution 三家东京 AI 企业被美国商务部加入实体清单，意味着其难以再获得受管制技术，如紧俏的 NVIDIA B300 芯片；报道背景是围绕 NVIDIA 与商务部长 Lutnick 在芯片走私问题上的审查。
💡 点评：贸易/监管类本为低优先级，但此条直接影响 B300 等受管制芯片的获取渠道，故入选。注意这是媒体对清单动作的报道，涉事企业的具体行为与后续许可情况以官方文件为准，不宜由此推断更广泛的供应变化。

## 二、🏗️ 架构与竞品分析

⑧ **SemiAnalysis InferenceX：RTX PRO 6000 服务器在 SGLang 与 vLLM 上均已能跑 DeepSeek V4.1 Flash AgentX（实测，12 月 19 日）**
链接🔗 https://inferencex.semianalysis.com/news/2026-12-19-rtx6000pro-sglang-deepseek-v41-flash
🎯 概要：InferenceX 12 月 19 日两条结果显示，RTX PRO 6000 服务器在 SGLang 与 vLLM 两个栈上对 DeepSeek V4.1 Flash 552B 均已「功能上可运行」（functionally works），曲线为当日 AgentX 运行结果。
💡 点评：「能跑」与「跑得有竞争力」是两件事，本条只证明工作站级卡已进入 agentic 基准的覆盖范围，未给出与数据中心卡的同口径对比。它与 ④ 的 Ryzen 统一内存路线共同说明：552B–763B 级模型正在被压进单机/工作站形态，host 内存与软件栈成熟度成为入场券。

⑨ **Semiconductor Engineering 一周回顾：IEDM 上 TSMC A14、三星 16 层堆叠 DRAM、SK hynix 下一代 HBM 方向（综述，12 月 18 日）**
链接🔗 https://semiengineering.com/chip-industry-week-in-review-168/
🎯 概要：本周 IEDM 要点包括：TSMC 公布 A14 工艺细节，第二代 nanosheet 晶体管、芯片密度比 N2 高约 20%、SoIC 键合 pitch 4.5µm，并称 TSMC 与 Intel Foundry 预计 2028 年量产、三星 2029 年；Samsung/imec/Lam/ASML 演示单次曝光 high-NA EUV 18nm pitch 曲线金属图形；Intel 演示用于混合沟道 CFET 的锗纳米带 PMOS，等效氧化层厚度 0.64nm；Samsung 提出含 GAA 访问晶体管与外围电路键合的 16 层垂直堆叠 DRAM 架构；SK hynix 展示面向内存集成的晶圆键合、4F² 无电容 DRAM、面向下一代 HBM 的 STCO 与 176 层铁电 NAND（预计每比特能耗降 32%）。综述另提到美国 BIS 对背侧供电相关 EDA 软件与工艺技术、以及低温 EDA 软件施加全球许可要求，ST 扩大与 AWS 的 AI 数据中心光互联激光供应合作。
💡 点评：IEDM 是路线图信号而非量产证据：A14 的密度数字、16 层堆叠 DRAM、4F² 无电容 DRAM 都要等良率与成本数据。相对可比的是时间表——三家先进节点量产年份的排序（2028/2028/2029）是综述给出的判断口径，引用时应标注为预期而非承诺。

⑩ **研究者称无矩阵乘法 LLM 能耗降 96%、2.5 瓦达 100 词/秒（媒体报道，12 月 20 日）**
链接🔗 https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-develop-energy-efficient-llm-that-cuts-energy-use-96-percent-and-uses-only-2-5-watts-to-produce-100-words-per-second-approach-ditches-matrix-multiplication-for-simpler-arithmetic-without-ai-gpus
🎯 概要：Tom's Hardware 报道一项研究：以更简单的算术替代矩阵乘法，在不用 AI GPU 的情况下把能耗降低 96%，仅用 2.5 瓦即可产生每秒 100 词。
💡 点评：数字口径未在摘要中交代模型规模、精度损失与对比基线，96% 与 2.5W 只能作研究方向信号，不能与现有推理系统的能效直接比较。值得留意的机制问题是：若算术替代成立，瓶颈会从乘加阵列转向访存与控制逻辑，恰好回到 CPU 式设计的舒适区——但这需要原文的模型与精度数据才能判断。

⑪ **Google 与美光：多智能体 Prover-Verifier 框架做半导体制造根因分析（论文报道，12 月 18 日）**
链接🔗 https://semiengineering.com/agentic-ai-for-root-cause-analysis-in-semiconductor-manufacturing-google-micron/
🎯 概要：Semiconductor Engineering 报道 Google 与 Micron 的论文《A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing》：半导体制造根因分析是时间敏感过程，工程师须追溯缺陷来源，该框架以多智能体「证明者-验证者」结构处理这一问题。
💡 点评：这是 agentic AI 落到 fab 运维的又一例，与 ⑨ 中综述提到的 fab AI agents、AI 智能体做芯片设计互相印证。论文报道只给框架与动机，无效果数字前不评价收益；对算力规划的含义是这类负载多为长上下文、多步工具调用，host 侧编排与检索压力大于单次推理峰值（推断）。

⑫ **ETH Zurich 等：BEOL 兼容的钙钛矿光电子器件三维集成（论文报道，12 月 18 日）**
链接🔗 https://semiengineering.com/beol-compatible-3d-integration-of-perovskite-optoelectronics-eth-zurich-empa-emory/
🎯 概要：ETH Zurich、Empa 与 Emory 大学研究者发表《Three-dimensional perovskite integration for monolithic vertically stacked optoelectronic devices》：薄膜半导体的三维集成可实现紧凑、多功能的垂直堆叠光电子器件，且与 BEOL（后段工艺）兼容。
💡 点评：离量产算力芯片很远，入选理由是 BEOL 兼容这一约束本身——能在后段工艺温度预算内叠加光电子层，才谈得上与 CMOS 逻辑同片集成。属早期研究信号，不构成光互联路线的时间表证据。

## 三、🖥️ 平台、存储与互联

⑬ **CXL 3.0 Back-Invalidate 与 HDM-DB 功能备战 Linux 7.5（软件使能报道，12 月 20 日）**
链接🔗 https://www.phoronix.com/news/CXL-3.0-Back-Invalidate-Linux
🎯 概要：Phoronix 报道，CXL 子系统更新已提交、赶在 Linux 7.5 合并窗口之前，其中最 notable 的新增是 CXL 3.0 Back-Invalidate（BI）支持，另含 HDM-DB 功能。
💡 点评：按规则纯软件主线新闻本不入选，此条例外理由是主角为 CXL 3.0 的一致性机制本身：Back-Invalidate 是主机管理设备内存（HDM）模型落地的关键一环，决定 CXL 内存池化/分层能否在通用服务器上可用。软件就绪时间往往先于硬件出货，可作 CXL 平台成熟度的先行指标，但不等于已有量产硬件。

⑭ **Google Cloud 与 Ai2 在 3072 颗 TPU v4 上协同设计下一代 Olmo：72.6B MoE、预训练算力约少 70%（厂商自测，Google 博客 12 月 19 日）**
链接🔗 https://cloud.google.com/blog/products/ai-machine-learning/co-designing-the-next-olmo-model-on-google-cloud-tpus
🎯 概要：Google Cloud 博客称与 Ai2 从零协同设计并训练下一代 Olmo：72.6B 总参数、4.1B 激活的混合 MoE，预训练算力比稠密 Olmo 3 32B 约少 70%，mid-training 前 OlmoBaseEval 高 7.7 分（69.1 vs 61.4）。生产运行在单 slice 3072 颗 Cloud TPU v4 上、用 Cloud Pathways 以单控制器跨 768 台 host，17.8 天完成 14T token 预训练（截至 11 月 18 日 422 活跃小时），另有 200B token 衰减分支；Ai2 负责架构、Dolma 数据、训练配方与评测，Google 提供 TPU 容量并调优 JAX、MaxText、Pallas 内核与 GKE。现为非商用研究预览，完整开源目标 2027 年初；该工作已于 NeurIPS 2026 联合呈现，Ai2 配套文章为 12 月 10 日。
💡 点评：效率数字是双方对自家模型、自家评测集的自测，无独立验证。平台层面的看点是单控制器跨 768 host 的编排方式与「架构-内核-栈」协同设计流程——这正是云厂商把 TPU 系统卖给外部客户时要复制的能力，而非单颗芯片规格。

⑮ **Microsoft Azure 推进后量子密码现代化迁移（厂商博客，12 月 18 日）**
链接🔗 https://azure.microsoft.com/en-us/blog/strengthening-security-through-modernization/
🎯 概要：Microsoft Azure 博客称正加速在其产品与服务中向后量子密码（PQC）过渡，并与行业合作推进相关标准，以保护用户。
💡 点评：与昨日 EE Times「后量子时代提前到来，硅是否准备好了」构成一对：那边讲硅的信任根与加密敏捷性，这边讲云平台的迁移动作。PQC 迁移最终会落到 CPU/加速器的密码指令、密钥封装性能与固件更新路径上，属平台规划的慢变量，本条只记信号、不展开软件细节。

⑯ **西班牙半导体生态：平均每月新增一家半导体公司（媒体报道，12 月 18 日）**
链接🔗 https://www.eetimes.com/spain-creates-one-semiconductor-company-every-month/
🎯 概要：EE Times 报道 CHIPNATION 2026 有 1000 多名参会者，展示西班牙半导体生态四年的快速增长与扩规模挑战，标题称西班牙平均每月创建一家半导体公司。
💡 点评：生态类条目优先级低，入选是为补齐本期地理维度：欧洲的芯片动作正从单点 fab 投资扩散到公司层面的增殖。但「每月一家」是媒体标题口径，公司规模与存活率未披露，不宜据此判断产能或竞争力。

## 四、📊 趋势洞察

**1. 带宽翻倍之后，瓶颈搬进了封装内部。** Venice 把 socket 理论带宽推到约 1.6 TB/s，实测却显示 9686F 先撞 CCD→IO Die 链路上限、NPS1 跨 IO Die 要付 17–18 ns 延迟税、CCD 间延迟较 Turin 明显上升（①）。这与 MI355X 靠 KV 分片拿到 2.4 倍峰值（③）是同一类现象：有效性能由数据搬运的拓扑决定，而非峰值算力或峰值带宽。对下一代 CPU 的直接含义是，链路预算、IO Die 划分、NUMA 暴露与默认策略应与核心微架构同等评审，且要用负载延迟而非峰值带宽验收。

**2. 内存容量正在成为推理系统的第一规格。** Crescent Island 用 480GB LPDDR5X 绕开 HBM（②），Ryzen AI Max 用 192GB 统一内存加 SSD 查找表跑 763B 模型（④），RTX PRO 6000 靠软件栈进入 552B 模型的 agentic 基准（⑧），KV 池容量直接决定 MI355X 的并发上限（③）。四条独立证据指向同一机制：agentic/长上下文推理先撞容量墙，再撞带宽墙，最后才是算力墙。产品定义若仍以 TOPS/PFLOPS 为头条指标，会系统性高估可用性。

**3. 承诺与交付之间的时序差，是 2027 年的主变量。** 内蒙古 34GW 承诺对约 4GW 已交付、电力接入 2027 年趋紧（⑤）；Crescent Island 有近 22 亿美元订单表述但约束力与交付节奏未披露、产能待评估（②）；实体清单继续收紧 B300 的获取渠道（⑦）。三条分别对应电力、产能、合规三类约束。做需求判断时应把「宣布/承诺」与「已交付/在运」分开建模，并为每一类约束单独留出兑现率，而不是用一个增长率概括。

**4. 协同设计从模型层下沉到制造层。** Google 与 Ai2 把架构、内核与训练栈一起调（⑭），Google 与美光把多智能体框架用进 fab 根因分析（⑪），IEDM 上 A14、堆叠 DRAM、high-NA EUV 与背侧供电 EDA 管制同周出现（⑨）。竞争单位继续上移：单芯片规格之外，编排软件（单控制器跨 768 host）、制造数据闭环与 EDA 工具链可得性都在决定谁能把硅变成可用算力。CPU 规划应把可观测性、固件/驱动成熟度与工具链支持当作交付物的一部分，而非上市后的补丁。

📡 信源状态：采集器 24/24 源正常，共 63 条；SemiAnalysis 免费 feed 本期 0 条，已按要求 web-check 其官网与 InferenceX，补入 ③⑤⑧。webcheck 源：Intel Newsroom（无近 3 天新发布，补入 Calcalist 对 Crescent Island 订单的报道 ②）、AMD/ROCm（Lux 开幕此前已报，未重复；Ryzen 条目来自采集器 ④）、Google Cloud（补入 Olmo 协同设计 ⑭）、HPCwire（无近 3 天新条目）、MLCommons（最新结果为 12 月中旬以前，超出本期窗口）、Hot Chips（无新内容）。Tom's Hardware 原文页返回 403，④⑦⑩ 依据采集器摘要与标题口径撰写，未做原文逐字核对。

📝 *仅供参考，不构成投资建议*

本地归档：~/workspace/goals/ai-nv-risc-v/hidden_files/Daily-MUSE-News/daily-chip-news/2026-12-21_daily-chip-news_双IO带宽战.md（仓库归档由 08:15 归档任务统一上传）
