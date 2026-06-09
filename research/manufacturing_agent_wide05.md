## Facet: 部署模式与基础设施

### Key Findings

- **本地/边缘部署主导工业AI Agent市场**：数据主权和超低延迟要求推动Edge/本地部署占工业AI Agent市场55%份额。工厂质检AI延迟从云端800ms降至本地15ms，瑕疵检测率提升40%[^1]。世界500强中83%已部署私有AI模型[^2]。

- **混合架构成为主流趋势**：Gartner预测2026年70%企业将采用混合AI架构[^2]。混合部署将计算密集型任务（如模型训练、通用知识检索）放云端，而将敏感数据交互、实时控制决策放本地或边缘[^3]。边缘-云协同架构的核心逻辑是"核心模型本地运行+长尾知识云端调用"[^2]。

- **信创替代政策驱动明确且紧迫**：国资委79号文要求2027年底前央企国企实现100%信创国产化替代，覆盖芯片、操作系统、数据库等全产业链[^4]。工信部《工业重点行业领域设备更新指南》明确提出2027年前完成80万台套工业操作系统（PLC、DCS、SCADA等）更新换代[^5]。制造业替代路径为2026年Q1试点、2027年Q4完成工业软件与PLC系统适配[^6]。

- **国产AI芯片性能与生态快速追赶**：华为昇腾910B FP16算力达320 TFLOPS，远超英伟达H20的148 TFLOPS；昇腾910C通过Chiplet技术实现FP16算力640TFLOPS，功耗仅310W[^7]。2026年国产AI加速卡出货量达165万张，本土市场渗透率突破41%，华为昇腾以37%市占率位居首位[^8]。DeepSeek大模型已实现华为昇腾、寒武纪、海光、摩尔线程、沐曦等八大国产AI芯片厂商的"零日适配"[^8]。国产芯片单价约为H20的65%，能效比突破10 TFLOPS/W[^7]。

- **边缘AI推理进入毫秒级实用阶段**：西门子Industrial Edge平台支持在车间现场进行实时洞察与智能数据处理[^9]。研华等厂商提供从低功耗到高性能的Edge AI加速模块，覆盖多种工业场景[^10]。边缘计算节点采用"分布式微中心"部署模式，形成车间级-产线级-设备级三级算力架构，单节点支持8路视频流实时分析，平均功耗控制在30W以内[^11]。工业自动化控制器间通信要求时延小于10ms、抖动小于1μs[^12]。

- **模型轻量化是边缘部署的关键使能技术**：通过剪枝、量化、蒸馏三大技术，可将大模型压缩至边缘设备可运行范围。Qwen-2B系列在多项评测中表现接近70亿参数模型，推理速度提升3倍，内存占用减少60%[^13]。DeepSeek R1蒸馏至1.3B参数后，在分拣机器人上实现97.2%的包裹识别准确率，推理速度提升3.2倍[^14]。工业质检场景中，经过优化的模型可在边缘端实现<50ms的单张图片推理速度[^15]。

- **5G专网+TSN融合是工业网络演进方向**：5G专网通过网络切片、专用频率、边缘计算、TSN等关键技术，为企业提供定制化网络能力。TSN技术具备确定性低时延特点，两者融合可满足工业4.0苛刻的网络指标需求[^12]。集团型工业企业面临IT、OT、CT深度融合的迫切需求，IP化无线接入网（IPRAN）工业环网可实现<50ms的快速保护倒换[^16]。

- **容器化与微服务成为工业软件交付标准**：Docker边缘计算采用轻量级运行时、声明式编排与智能调度，在资源受限终端节点实现确定性部署与自治运行[^17]。K3s + Docker runtime组合适合工厂产线、5G MEC节点群等轻量集群场景[^17]。离线部署通过`docker save/load`实现镜像迁移，是工业内网环境的刚需[^18]。91%的组织在生产中使用微服务，83%使用Kubernetes进行容器编排[^19]。

- **数据安全合规要求日趋严格**：《工业领域数据安全风险评估规范》（YD/T 6415-2025）于2025年8月1日起实施，是国内首个针对工业领域数据安全风险评估的行业标准，将工业数据划分为研发域、生产域、运维域等7大类别[^20]。等保三级是涉及敏感信息系统的 baseline 要求[^21]。工业场景要求"数据不出厂"，核心数据物理隔离在自有网络内[^22]。

- **高可用与断网续传是工业场景刚需**：边缘节点必须具备断网续传与本地自治能力，网络恢复后自动同步数据至云端[^11]。边缘场景下AI Agent Harness必须支持断网时数据存在本地Flash，网络恢复后自动断点续传，不需要上层业务处理[^23]。强弱依赖梳理和降级、可灰度/可监控/可回滚是工业系统稳定性设计的核心原则[^24]。

- **国际工业巨头全面进入AI Agent产品化阶段**：西门子2025年9月推出新一代Simatic Edge AI平台，在本地分析振动和热数据，实现不依赖云端的实时维护[^25]。ABB 2025年3月宣布1.5亿美元扩建状态监测生产设施[^25]。博世与西门子合作将IoT电机监测系统与MindSphere平台集成，提供统一的预测性维护和能效解决方案[^25]。罗克韦尔自动化与微软合作在北美工厂部署Azure AI驱动的状态监测，可提前30天预测设备故障[^25]。

### Major Players & Sources

- **华为（昇腾/华为云Stack）**：国产算力领军，昇腾910C FP16算力640TFLOPS，MindSpore社区开发者突破120万；华为云Stack推出"高性价比智算边缘"方案，支持中心训练、边缘推理及模型边学边用[^8][^26]。
- **西门子（Siemens）**：Industrial Edge平台+MindSphere工业云，2025年推出Simatic Edge AI平台，与博世深度合作[^9][^25]。
- **ABB**：Ability Wireless Condition Monitoring，2025年投资1.5亿美元扩建生产，强调可持续实践和能效[^25]。
- **博世（Bosch）**：IoT-enabled motor monitoring system，与西门子MindSphere平台集成，同时推出边缘AI智能相机[^25]。
- **研华（Advantech）**：提供从低功耗到高性能的Edge AI加速模块、计算系统及全面AI软件运行环境[^10]。
- **寒武纪**：思元590在Transformer模型优化上展现独特优势，与字节跳动联合开发的视频生成大模型训练效率较A100提升22%[^7]。
- **海光信息**：DCU3凭借类CUDA生态获阿里订单，单集群4096卡无损扩展，时延较英伟达NVLink降低15%[^7]。
- **罗克韦尔自动化（Rockwell Automation）**：与微软合作部署Azure AI-powered condition monitoring[^25]。
- **艾默生（Emerson Electric）**：Plantweb Optics平台，推出10年电池寿命的无线传感器，内置边缘分析[^25]。
- **长扬科技**：参与制定《工业领域数据安全风险评估规范》（YD/T 6415-2025）[^20]。

### Trends & Signals

- **信创替代进入倒计时**：2027年大限推动制造业2026-2027年集中进行工业软件与PLC系统适配，催生万亿级市场机遇[^4][^6]。国产操作系统授权费仅为进口产品的1/3，同时保证数据自主可控[^5]。
- **国产AI芯片从"可用"走向"好用"**：DeepSeek等国产大模型对八大国产芯片实现Day 0适配，打破了长期以来单一生态依赖[^8]。华为昇腾、寒武纪、海光等厂商在金融、电网、航天等关键领域深度部署[^7][^8]。
- **边缘AI市场爆发式增长**：边缘计算市场预计从2022年的117亿美元增长至2028年的454亿美元[^27]。NVIDIA Jetson Orin Nano、华为昇腾边缘设备、瑞芯微RK3588等多样化硬件平台推动边缘AI普及[^28][^23]。
- **轻量化大模型+边缘计算成为新范式**：Qwen、DeepSeek等国产模型通过蒸馏、量化技术实现从云端到边缘的迁移，参数规模从百亿级压缩至0.5B-3B级别，可在消费级GPU甚至嵌入式设备上运行[^13][^14][^29]。
- **容器化交付成为工业软件标配**：Docker+K3s/Kubernetes的轻量级编排方案适配工厂内网、5G MEC等场景，支持离线部署、断网自治、灰度发布[^17][^18][^24]。
- **5G+TSN融合网络从标准走向落地**：5G专网与TSN融合架构满足工业自动化控制器间通信时延<10ms、抖动<1μs的严苛要求，替代工厂内有线网络[^12]。
- **工业数据安全标准体系加速完善**：《工业领域数据安全风险评估规范》填补国内工业数据安全标准空白，推动形成评估-整改-优化的良性循环机制[^20]。

### Controversies & Conflicting Claims

- **国产芯片性能：纸面参数 vs 实际生态**：国产旗舰芯片在核心算力指标上已不逊于甚至超越英伟达H20（如昇腾910B FP16算力320 TFLOPS vs H20的148 TFLOPS），但CUDA生态支持超1200个AI框架，成熟度远超国产平台，开发者迁移仍需时间[^7]。先进制程差距依然存在：国产芯片以7nm为主，英伟达已进入3nm时代，晶体管密度差距达2.3倍[^7]。
- **本地部署 vs 云端部署的成本争议**：本地部署初期投入高（需购买GPU服务器、网络设备），但长期成本可预见；云端部署初期低，但持续订阅费用可能更高，且存在数据泄露潜在损失[^1][^2]。3年期TCO对比显示，本地部署在第11个月实现成本交叉[^2]。
- **边缘AI的精度-延迟权衡**：模型轻量化（剪枝、量化）虽然使边缘部署成为可能，但会带来精度损失。例如DeepSeek R1蒸馏至1.3B后准确率下降1.8个百分点[^14]。工业质检场景中需要在毫秒级响应与98%以上检测精度之间取得平衡[^29]。
- **容器化带来的安全与复杂度挑战**：容器共享主机OS内核，存在潜在安全漏洞风险；微服务架构引入网络开销和运维复杂度，在工业现场往往缺乏专职IT人员[^17][^19]。
- **信创替代的"生态痛点"**：诚迈科技董事长指出，到2027年信创国产化替代将全面完成，但下一步还要解决两个痛点——生态系统建设和充足的采购资金[^30]。工业软件国产化率预计2030年提升至70%，但产品研发类软件CAD/CAE外资品牌仍占较大份额[^31]。

### Recommended Deep-Dive Areas

- **国产AI芯片与大模型的协同优化**：DeepSeek-V4已实现八大国产芯片Day 0适配，但如何在工业Agent场景下针对昇腾CANN、寒武纪NeuWare、海光DTK等异构平台进行深度算子优化和推理加速，仍需要具体工程实践数据。建议深入调研华为ModelArts Edge、寒武纪MagicMind等推理引擎在工业视觉/时序预测场景的实际表现。

- **工业内网离线环境下的模型更新与MLOps**：工厂内网通常与互联网物理隔离，如何在断网环境下实现模型版本管理、A/B测试、灰度发布和自动回滚？Docker save/load和本地registry方案已有实践，但缺乏系统性的工业级MLOps流水线案例。建议调研华为云Stack、西门子Industrial Edge的离线模型分发机制。

- **OT网络隔离与AI Agent的数据打通**：工业现场OT网络（生产网）与IT网络（办公网）严格隔离，AI Agent需要同时对接MES/ERP（IT侧）和PLC/SCADA（OT侧）。如何在满足等保和IEC 62443安全标准的前提下，实现跨DMZ区的安全数据流动？建议深入研究5G专网+TSN融合架构中的安全域划分和数据 diode 设计。

- **轻量化Agent Harness的工程化实现**：通用AI Agent框架（如LangChain）镜像大小超2GB、内存占用超800MB、启动时间超2秒，无法满足产线每秒钟3个零件的检测要求[^23]。需要针对工业边缘场景（RK3588、Jetson Nano、昇腾Atlas 200等）开发Rust/C++核心层+可插拔组件的轻量化Harness，这是一个值得深入的技术方向。

- **断网续传与边缘自治的一致性保障**：边缘节点断网时数据存在本地Flash，网络恢复后自动断点续传。但在工业连续生产场景下，如何保障边缘本地决策与云端全局策略的一致性？当网络分区恢复后，如何处理冲突和时序问题？建议调研Raft/Paxos等共识算法在边缘集群中的轻量化实现。

- **信创全栈替代的成本效益分析**：国产芯片（昇腾/寒武纪/海光）+国产操作系统（麒麟/统信UOS）+国产数据库（达梦/人大金仓）+国产大模型的全栈方案，在工业AI Agent场景下的总体拥有成本（TCO）与英伟达+Windows/Linux+MySQL+开源模型的方案相比，究竟如何？需要更多真实部署案例的财务数据支撑。

---

### 来源脚注

[^1]: 数据主权时代本地部署人事系统优势解析，本地部署真的更安全吗？https://blog.ihr360.com/p/250950/；解锁数据主权与极致性能：AI本地部署的全面指南 https://blog.csdn.net/2301_81771576/article/details/152506534

[^2]: 解锁数据主权与极致性能：AI本地部署的全面指南 https://blog.csdn.net/2301_81771576/article/details/152506534

[^3]: 8.1 Deployment Options – Cloud, On-Premise, and Hybrid Systems https://agenticaiguide.ai/ch_8/sec_8-1.html

[^4]: 2027年信创国产化替代路线图：10大行业100%替代时间表解析 https://cj.sina.cn/articles/view/6106520611/16bfa1c23001018pso

[^5]: 国产电脑操作系统加速替代，2027年前完成80万台套更新换代 http://mp.weixin.qq.com/s?__biz=MzIyOTE0MTY2Ng==&mid=2650509598

[^6]: 2027年信创国产化替代路线图：10大行业100%替代时间表解析 https://m.sohu.com/a/873068703_122014422

[^7]: 寒武纪、海光信息、云天励飞深度对比，国产替代华为昇腾CANN如何破局？https://m.10100.com/article/5632127

[^8]: 信创的新疆域：数字孪生与CIMPro孪大师的国产"底座平台" https://developer.volcengine.com/articles/7634374232714084406

[^9]: 借助Industrial Edge 边缘计算实现智造升级 https://www.siemens.com/zh-cn/products/industrial-edge/

[^10]: 边缘AI计算解决方案 https://www.advantech.com.cn/zh-cn/solutions/edge-computing-and-wise-edge/edge-ai-computing

[^11]: 制造业数字化：ArkClaw工厂内网+边缘端部署方案 https://www.shushangyun.com/article-32621.html

[^12]: 5G专网融合时间敏感网络架构技术 http://dbase.gslib.com.cn:8000/DRCNet.Mirror.Documents.Web/docview.aspx?DocID=6619765

[^13]: Go集成Qwen-2B轻量化推理模型：本地部署与边缘计算实战 https://blog.csdn.net/shaobingj126/article/details/157686462

[^14]: DeepSeek R1模型蒸馏实战：AI Agent轻量化部署指南 https://developer.baidu.com/article/detail.html?id=3611656

[^15]: 从云端到边缘：基于六行神算模型的轻量化部署实践 https://juejin.cn/post/7587779957675524147

[^16]: 集团型工业企业IT、OT和CT融合组网技术应用研究 http://mp.weixin.qq.com/s?__biz=MzU4NTY4Mjg1Mg==&mid=2247632432

[^17]: Docker边缘计算入门到落地：7天掌握ARM64容器化部署、离线更新与资源自适应调度 https://blog.csdn.net/ProceSeed/article/details/160408005

[^18]: docker 离线模式-部署容器 https://blog.csdn.net/weixin_42903592/article/details/132161351

[^19]: Microservices Containerization Leveraging Docker and Kubernetes for Deployment https://moldstud.com/articles/p-microservices-containerization-leveraging-docker-and-kubernetes-for-deployment

[^20]: 助力工业数据安全防护，长扬科技参与制定的《工业领域数据安全风险评估规范》正式发布 http://mp.weixin.qq.com/s?__biz=MzUzNjQ4MTIyNw==&mid=2247505293

[^21]: 一文读懂等保到底是什么？为什么你的系统要过等保三级 http://mp.weixin.qq.com/s?__biz=MzIwOTEyNjc1MA==&mid=2247507130

[^22]: 本地化部署的数据主权保障：AI卫士企业级价值 https://blog.csdn.net/weixin_33814090/article/details/156888164

[^23]: 边缘场景下AI Agent Harness轻量化设计 https://openeuler.csdn.net/6a0de6b610ee7a33f273febc.html

[^24]: 3+1保障：高可用系统稳定性是如何炼成的？https://www.cnblogs.com/yunqishequ/p/14343612.html

[^25]: Wireless Condition Monitoring Services Market to Reach USD 5,633.97 million by 2032 https://www.prnewswire.co.uk/news-releases/wireless-condition-monitoring-services-market-to-reach-usd-5-633-97-million-by-2032

[^26]: 政企AI平台架构及应用实践 https://res-static.hc-cdn.cn/cloudbu-site/china/zh-cn/HuaweiCloudStack/HDC2025/aiplatform.pdf

[^27]: Picking the right deployment model: on-premise vs. off-premise software https://miro.com/blog/on-premise-vs-off-premise-software/

[^28]: Edge AI Market Research Report - Global Forecast till 2035 https://www.marketresearchfuture.com/reports/edge-ai-market-36158

[^29]: AI 轻量化部署核心方案：模型量化与算子优化的工程化实现逻辑 https://blog.csdn.net/zyxzyx49/article/details/155431670

[^30]: 诚迈科技董事长王继平：预计到2027年，信创国产化替代将全面完成 https://www.nbd.com.cn/articles/2024-12-09/3677940.html

[^31]: 科技类国产替代！信创国产替代的几大方向 https://www.sina.cn/news/detail/5153770250437084.html
