## Dimension 05: 人机协作与隐性知识

### Current State

制造业AI Agent的落地正处于"辅助增强"向"有限自主"过渡的关键阶段。与消费级AI的激进自动化不同，工业场景对安全、可追溯性和责任归属的要求，使得人机协作模式成为主流选择。53%的制造商明确偏好Copilot（辅助驾驶）模式，仅22%倾向于全自主Agent[^1]。这一偏好的背后，是工业领域根深蒂固的"信任鸿沟"——当AI以高度自信的姿态输出错误信息时，可能引发生产事故、质量缺陷甚至人身伤害，而当前解决路径已从被动纠错转向主动构建"认知免疫系统"和制度性保障[^2]。

在隐性知识（Tacit Knowledge）维度，制造业面临更为深层的挑战。据野中郁次郎的SECI模型估计，隐性知识占企业知识总量的80%[^3]，但它高度个人化、嵌入在身体记忆和直觉判断中，"自己都说不清楚"。全国劳动模范机车钳工张素丽可以徒手摸出毛衣针0.02mm直径的细微差别，但她总结的操作指南却远不如她的手艺来得精细[^4]。中国古人对此早有总结，《庄子》中描写制作车轮的老工匠说自己的技艺"口不能言，有数存乎其间。臣不能以喻臣之子，臣之子亦不能受之于臣"[^5]。这种"口不能言"的缄默知识，正是制造业智能化转型最坚硬的内核。

### Key Evidence

#### 1. Copilot vs 全自主Agent：信任鸿沟与责任归属

- **信任量化数据**：在人机监督控制集群机器人的实验中，参与者对自主模式（Autonomous LOA）的平均信任反馈值仅为2.571（满分7分），而手动模式为5.086，混合智能模式为4.014。低信任的主因是参与者不喜欢被排除在决策循环之外[^6]。
- **行业部署现状**：制药行业约85%的AI项目仍停留在辅助分析层（文档Copilot、分析Copilot），仅少数先行者进入Pipeline Agent阶段[^7]。Gartner预测到2028年，33%的企业软件交互将由Agent处理[^8]。
- **过渡风险**：McKinsey 2025年报告指出，从Copilot阶段（Stage 2）跳过"委托执行"阶段（Stage 3）直接部署"监督自主"（Stage 4）的企业，事故率高2.7倍[^9]。
- **企业采用率**：90%的企业正在采用AI Agent，79%期望在三年内实现全面部署，但成功的实施需要治理框架、数据质量、安全控制和人工监督机制[^10]。

#### 2. 人工确认与审计机制：ActionDraft→Confirm→Execute

- **工业安全确认流程**：制造业AI质检系统已普遍采用"置信度阈值"机制——当AI置信度低于95%时触发人工复检，低于75%时自动触发人工复核[^11][^12]。
- **代码级治理实践**：Agent Polis开源项目提出"Terraform plan"理念——在AI Agent执行任何操作前，先分析影响、展示diff预览、进行风险评估，经人工批准后才执行，防止"AI删除生产数据库"类事故[^13]。
- **三阶段治理模型**：工业级代码变更治理采用Pre-Exec（验证）→Exec（提交）→Post-Exec（审计）的物理分区，所有变更以提案（Proposal）形式启动，无审查不执行，并保留完整审计轨迹[^14]。
- **人机协同质量防线**：YOLO12工业质检实践构建了三道防线：机器毫秒级扫描过滤92%良品→工程师通过Web界面验证高置信度缺陷→JSON结果直连MES/PLM自动触发拦截/返工流程[^15]。

#### 3. 隐性知识理论：从Polanyi到Nonaka SECI模型

- **Polanyi的奠基**：1958年，迈克尔·波兰尼（Michael Polanyi）在《个体知识》中首次系统描述tacit knowledge，提出"we can know more than we can tell"（我们知道的比我们所能言说的更多）[^16]。他将人类知识比作冰山——可见部分是显性知识，水下部分是隐性知识[^17]。
- **Nonaka的SECI模型**：1995年，野中郁次郎与竹内弘高提出知识创造螺旋模型，包含四个转化过程：
  - **社会化（Socialization）**：隐性→隐性，通过师徒制、现场观察、Gemba Walk传递[^18]
  - **外部明示（Externalization）**：隐性→显性，将经验转化为语言、模型、故障树、A3报告[^19]
  - **组合化（Combination）**：显性→显性，整合知识库、手册、课程体系[^20]
  - **内化（Internalization）**：显性→隐性，通过模拟训练、在岗实践将知识转化为身体记忆[^21]
- **传统SECI的局限**：原始模型诞生于前AI时代，存在三大缺陷：缺乏技术支撑（依赖人工总结，难以规模化）、知识留存于人（员工离职即知识流失）、闭环不完整（缺少自动化反馈机制）。某制造企业曾尝试用SECI整理工艺经验，耗时半年仅完成3条产线的知识沉淀[^22]。

#### 4. 老师傅经验数字化方法论

- **多模态采集技术**：当前主流方法包括访谈转录、操作日志分析、AR实时标注、语音采集。AR系统让专家在真实工作环境中通过手势和语音创建3D操作指令，新手可回放学习[^23]。
- **AR标注效率**：ProcessAR等系统支持专家用户在AR中直接扫描工具、移动虚拟工具并录制语音指令，创建可搜索的"how-to"视频片段。研究表明，AR辅助的指令创建在时间效率和完整性上显著优于传统手动文档化[^24]。
- **知识流失代价**：Deloitte 2022年研究显示，67%的全球公司因关键员工离职（brain drain）经历运营绩效下降；Panopto 2018年研究发现，42%的员工工作知识是该个体独有的[^25]。空客A380生产线曾因老技师退休出现长达3年的技术真空期[^26]。
- **波音的困境**：波音飞机维修手册达20万页，但老师傅通过敲击机身听音辨故障的经验无法文档化[^27]。

#### 5. 知识捕获技术平台

- **滴普科技DeepSense**：提出"老师傅的AI分身"方案，其工业智能体通过"本体意识"构建，将依赖个人经验传承的隐性知识转化为可复用、可沉淀的企业级生产力。支持私有化部署，确保核心工艺数据不出域，是业界首个完成深度合成算法及生成式人工智能服务双重监管备案的通用企业运营决策大模型[^28]。
- **Tacit.io**：专注工业隐性知识捕获的海外平台，服务电力水务、油气、制造、建筑等行业。核心功能包括：实时知识捕获（跨现场和办公室团队录制和标注实时会话）、智能搜索（自然语言和元数据标签即时查找）、专家协作（安全连接内部专家和现场团队）、视频片段（创建与资产/站点/程序绑定的可搜索"how-to"剪辑）[^29]。
- **Emerson AMS Optics**：通过AR捕获服务过程中创建的实践知识，存储在专用知识库中，支持搜索、编辑和复用。其数字程序提供逻辑化步骤帮助技术人员执行预防性维护，内置清单确保完整执行[^30]。

#### 6. 新员工培训与技能传递：量化效率提升

- **三一重工**：使用AR智能巡检系统用于重型机械装配，安装误差接近零；设备点检与维修指导场景中，工人佩戴AI眼镜自动识别设备型号并调取三维装配图纸，首次修复率从65%提升至92%，平均维修时间从45分钟缩短至18分钟[^31]。
- **钉钉×科沃机械**：通过智能课程包（自动生成SOP、安全规范）、AR实景指引（扫描设备二维码调出3D操作演示）、实时问答辅助，新员工独立上岗时间从两周缩短至三天（缩短85%），设备故障率下降35%，IT工单减少60%[^32]。
- **宝马汽车**：在慕尼黑工厂部署AR眼镜指导工人安装复杂线束，错误率降低50%，培训时间缩短50%，效率提升15%[^33]。
- **波音公司**：AR辅助飞机布线，生产效率提升25%，质检通过率显著提高[^34]。
- **某汽车零部件厂**：引入AI质量助手后，整合20年缺陷案例和工艺参数，新员工培训周期从3个月缩到1个月，独立上岗合格率从60%升到90%[^35]。
- **综合数据**：通过3D作业指导书自动生成功能，操作人员通过AR设备实时查看动态演示，培训时间减少70%，操作错误率下降50%[^36]。

#### 7. 人机协作界面设计：可解释性与置信度

- **置信度阈值机制**：工业检测中，AI质检结果需人工复检（设置置信度阈值<95%时触发）；法律行业合同生成后由律师修订并反馈至训练闭环[^37]。
- **决策透明度三方案**：智能体分步骤展示规划逻辑与依赖项（过程可追溯）；基于置信度设置人工介入阈值（低置信度触发人工审核）；训练模型主动求助能力（无法决策时主动请求人工介入）[^38]。
- **可解释AI（XAI）实践**：在制造业质检场景中，AI先完成90%常规检测，剩余10%疑难案例标注可疑区域并附上3条最可能缺陷类型，由人工复核。这种"人机接力"设计使整体效率提升210%[^39]。
- **认知负荷优化**：德国INFORM的FELIOS系统通过集成工业级语义理解引擎，支持自然语言交互的实时排程调整，操作员认知负荷降低40%（基于NASA-TLX量表评估）[^40]。
- **可视化证据层**：解释层通常包含特征重要性排序（SHAP值可视化）、相似历史案例对比库、置信度区间动态提示[^41]。

#### 8. 组织行为学与变革管理

- **员工抵触是最大障碍**：研究表明，IT实施的最大障碍不是成本或技术问题本身，而是用户抵触（user resistance）。每个员工会根据自己的参考框架对变革信息进行不同解读[^42]。
- **知识保护心理**：员工会紧密保护知识，因为知识可以用来获得竞争优势。尽管技术可以跨越层级界限促进知识共享，但非正式的个人和社会网络决定了共享的内容和对象[^43]。
- **AI意识的双刃剑**：员工对AI应用态度矛盾且不清晰，甚至存在敌对、抵抗情绪。一方面需积极学习突破思维定式，另一方面组织需建立畅通反馈渠道，关注员工心理反应，培育数字自我效能感[^44]。
- **成功扩展AI的投入**：近90%成功扩展AI的公司将其分析预算的一半以上用于推动采用的活动，如工作流程重新设计、沟通和培训；只有23%的其他公司投入了类似资源[^45]。
- **激励机制设计**：通过创建鼓励合作和共享的组织文化，并建立奖励团队成就而非个人努力的激励计划，组织可以克服对信息共享的抵抗[^46]。

#### 9. ROI与量化效益

- **隐性知识转化ROI**：据Phase 1W广泛探索数据，隐性知识数字化转化的短期ROI约36%，长期ROI可达94%；在专家不可用（退休/离职）的情况下，未来ROI可达1,474%[^47]。
- **AR知识捕获完整度**：AR采集转化完整度达传统方法2.7倍[^48]。
- **知识流失的财务影响**：Fortune 500公司每年因未能有效分发知识而损失超过315亿美元（IDC 2004年数据，被广泛引用）[^49]。
- **McKinsey洞察**：经历高隐性知识流失的公司，其新想法实施数量下降25%[^50]。

### Tensions and Counter-Arguments

- **Copilot vs Agent的演进争议**：一派认为工业AI的终极目标是"无人工厂"，自然语言输入并非刚性需求，当前人机协作只是过渡阶段，未来将逐步实现系统间直接对接、减少人工干预[^51]。另一派则认为，在高风险制造场景中，人类监督将长期不可或缺，完全自主Agent在可预见的未来不具备广泛落地的条件——制药行业85%项目仍停留在辅助层即是明证[^7]。
- **隐性知识能否被真正数字化**：波兰尼派学者认为，某些身体化知识（如骑自行车、研磨iPod背板至镜面光泽）本质上无法被形式化，"如果它不能被本质上语言化，波兰尼的隐性知识就不能被转化为形式知识或技术"[^52]。滴普科技等厂商则主张通过"本体意识"构建，可以将老师傅经验装进AI，实现可复用、可沉淀的企业级生产力[^28]。
- **AR培训的局限性**：尽管AR在标准化操作流程（SOP）培训中表现优异，但对于需要深度直觉判断的复杂故障诊断，AR目前仍主要扮演"指引"而非"替代"角色。此外，当前工业AR设备续航（4-6小时）与复杂光照下SLAM定位漂移（误差>10%）仍是主要挑战[^53]。
- **员工接受度的悖论**：一方面，77%的员工在 mundane tasks 被自动化后报告工作满意度提升[^10]；另一方面，员工对AI的抵触心理根深蒂固——某研究发现，使用AI进行招聘会负面影响雇主品牌感知，且这种负面影响部分由"对AI的厌恶"中介[^54]。如何平衡效率提升与员工心理安全，是变革管理的核心难题。
- **知识共享 vs 知识保护**：组织希望知识沉淀为资产，但员工将知识视为竞争优势和个人议价能力。没有管理层的鼓励和支持、没有奖励团队成就而非个人努力的激励计划，知识共享难以自发发生[^43][^46]。

---

[^1]: Phase 1W广泛探索发现：53%制造商偏好Copilot而非全自主Agent，仅22%偏好全自主。
[^2]: 新浪新闻，《当AI代理自信地胡说八道，人机协作如何跨越信任鸿沟？》，2026-01-20。https://news.sina.cn/bignews/insight/2026-01-20/detail-inhhyfur5999580.d.html
[^3]: Worktile知识库文章，《项目线上与线下的区别》，引用野中郁次郎SECI模型估计隐性知识占企业知识总量80%。https://worktile.com/kb/p/3899054
[^4]: 思谋资讯中心/36氪，《制造强国的“最后一公里”》，描述全国劳动模范张素丽的案例。https://cn.smartmore.com/article/post/30718.html
[^5]: 同上，引用《庄子》中轮扁斫轮的典故。
[^6]: Shen Li et al., "Trust of Humans in Supervisory Control of Swarm Robots with Varied Levels of Autonomy", 实验数据显示自主LOA信任均值2.571，手动LOA均值5.086。https://shenlirobot.github.io/docs/18-SMC-Nam-Li-Li-Lewis-Sycara.pdf
[^7]: CSDN博客，《AI Agent Pharma：从 Copilot 到 Autonomous Pharma》，2026-04-11。https://blog.csdn.net/qq_31808385/article/details/160057907
[^8]: Thinking.inc，《From AI Copilot to Autonomous Agent》，引用Gartner 2024预测。https://thinking.inc/en/blue-ocean/ai-native/copilot-to-agent-transformation/
[^9]: 同上，引用McKinsey 2025报告。
[^10]: MyWave.ai，《AI Copilot vs AI Coworker》，2026-01-21。https://www.mywave.ai/blog/ai-co-pilot-vs-ai-co-worker
[^11]: CSDN博客，《利用DeepSeek进行领域和行业部署的价值探讨》，2025-04-01。https://blog.csdn.net/PhD0791/article/details/146913717
[^12]: CSDN博客，《AI落地硬核自问：跑得通比一切技术都重要》，2025-07-20。https://blog.csdn.net/lifetragedy/article/details/149485390
[^13]: GitHub - agent-polis/impact-preview，"Impact Preview for AI Agents - Terraform plan for autonomous AI actions"。https://github.com/agent-polis/impact-preview
[^14]: GitHub - yuanguangshan/npm_yuangs，"Code Change Governance System"，三阶段模型。https://github.com/yuanguangshan/npm_yuangs
[^15]: CSDN博客，《YOLO12工业质检实战：缺陷检测完整流程》，2026-02-06。https://blog.csdn.net/weixin_31419153/article/details/157795060
[^16]: AIST期刊论文，解释Polanyi 1958年《Personal Knowledge》中tacit knowledge概念。https://www.aist.go.jp/pdf/aist_e/synthesiology_e/vol3_no1/vol03_01_full.pdf
[^17]: Viktoria Toth Dissertation，引用Polanyi 1966年冰山比喻。https://gsdi.gtk.uni-pannon.hu/wp-content/uploads/2023/12/Viktoria_Toth_Dissertation_v1.pdf
[^18]: CSDN博客，《【企业管理】【市场管理】企业组织、管理层与基层员工痛点指标体系-第二篇》，描述SECI社会化过程。https://blog.csdn.net/weixin_49199313/article/details/156312999
[^19]: 同上，描述外部明示过程。
[^20]: 同上，描述组合化过程。
[^21]: 同上，描述内化过程。
[^22]: 网硕互联/ CSDN博客，《AI落地为何频频受挫？企业知识库或是关键短板》，2025-08-12。https://www.wsisp.com/helps/53371.html
[^23]: Purdue University论文，《Exploration Of Codeless In-situ Extended Reality Authoring Environment》，描述ProcessAR系统。https://hammer.purdue.edu/articles/thesis/Exploration_Of_Codeless_In-situ_Extended_Reality_Authoring_Environment_For_Asynchronous_Immersive_Spatial_Instructions/21641738/1/files/38375525.pdf
[^24]: City University London论文，《COMIND 2018》，讨论AR技术中的自动数据分析与知识捕获能力。https://openaccess.city.ac.uk/id/eprint/22761/1/COMIND_2018_139-ACAIASLR-Manuscript_Reviewed.pdf
[^25]: IEIA期刊论文，《The impact of employee turnover on operational efficiency...》，引用Deloitte 2022和Panopto 2018数据。https://ieia.ristek.or.id/index.php/ieia/article/download/114/98/460
[^26]: Worktile知识库文章，引用空客A380因老技师退休出现3年技术真空期。https://worktile.com/kb/p/3899054
[^27]: 同上，引用波音飞机维修手册与老师傅经验对比。
[^28]: 证券日报/东方财富网/同花顺，《滴普科技DeepSense工业智能体破局工业AI落地难题 “老师傅”经验有了AI分身》，2026-04-20。http://www.zqrb.cn/gscy/qiyexinxi/2026-04-20/A1776675081694.html
[^29]: Tacit.io官网，"Turning Industrial Knowledge Into Intelligence"。https://www.tacit.io/
[^30]: Emerson产品数据手册，《AMS Optics Augmented Reality》，知识数据库与知识管理功能。https://www.emerson.com/documents/automation/product-data-sheet-ams-optics-augmented-reality-ams-en-6800838.pdf
[^31]: 微信公众号/知乎，《AI眼镜在工业运维领域的具体应用案例和效率提升数据》，2025-08-28。http://mp.weixin.qq.com/s?__biz=MzIwOTE0NDQ5OA==&mid=2653598487&idx=4&sn=9519e82d7c90edbd3a68b8b5dec6ade8
[^32]: 钉钉帮助中心官方页面，多篇案例文章（2024-09-10至2026-01-08），科沃机械案例。https://www.dingtalk.com/qidian/page-ZjXM4iZH.html
[^33]: 掘金/知乎，《AR智能巡检：制造业零缺陷安装的“数字监工”》，2025-07-17。https://juejin.cn/post/7527683190645014563
[^34]: 同上。
[^35]: 微信公众号，《别再让质量人熬夜“救火”！AI大模型重构质量管理》，2025-09-05。http://mp.weixin.qq.com/s?__biz=MzU4NDA4NjkwMA==&mid=2247485112&idx=1&sn=90189949a0149b36ee3a430e78f7df11
[^36]: 掘金/博客园，《AI生产工艺优化正在接管工厂“指挥权”》，2025-12-03。https://juejin.cn/post/7579169543232651264
[^37]: CSDN博客，《利用DeepSeek进行领域和行业部署的价值探讨》，2025-04-01。https://blog.csdn.net/PhD0791/article/details/146913717
[^38]: 中国计算机学会TF技术前线，《大模型驱动的制造智能体探索与实践》，2025-11-25。https://www.ccf.org.cn/Activities/Training/TF/TF/2025-11-25/853463.shtml
[^39]: CSDN博客，《人机协作设计：提升AI系统实用性的关键策略》，2026-04-23。https://blog.csdn.net/weixin_42608299/article/details/160453588
[^40]: 今日头条，《汉诺威工博会2025| 值得关注的9个工业AI应用》，2025-03-25。https://www.toutiao.com/article/7485643076413702691/
[^41]: 同上。
[^42]: Proceedings of the 14th Annual Acquisition Research Symposium，引用Chin (1998)等研究。https://core.ac.uk/download/pdf/343438381.pdf
[^43]: Semantic Scholar论文，《Understanding Knowledge Sharing in an Organization: A Perspective of Actor-Network Theory》。https://pdfs.semanticscholar.org/2c50/01ecc945f685843567a8cf7964ed45fd38b9.pdf
[^44]: 汉斯出版社PDF，《现代管理》期刊，"AI应用普及的时代，员工对AI的态度矛盾且不清晰"。https://pdf.hanspub.org/mm_15_04_content_2025040301524773.pdf
[^45]: InvestKL/McKinsey，《Building the AI-Powered Organization》。https://www.investkl.gov.my/clients/asset_28B5D799-69B3-4BCB-B61B-D284619547A3/uploads/R1904C-PDF-ENG_FINAL.PDF
[^46]: Proceedings of the 14th Annual Acquisition Research Symposium，引用Paghaleh et al. (2011)。https://core.ac.uk/download/pdf/343438381.pdf
[^47]: Phase 1W广泛探索发现：隐性知识转化短期ROI约36%，长期ROI可达94%；专家不可用情况下未来ROI可达1,474%。
[^48]: Phase 1W广泛探索发现：AR采集转化完整度达传统方法2.7倍。
[^49]: Academic Conferences论文，引用IDC 2004年关于Fortune 500知识损失数据。https://papers.academic-conferences.org/index.php/eckm/article/download/3989/3413/14215
[^50]: IEIA期刊论文，引用McKinsey 2021年研究。https://ieia.ristek.or.id/index.php/ieia/article/download/114/98/460
[^51]: 中国计算机学会TF技术前线，赵兵观点："工业场景的终极目标是无人工厂，自然语言输入并非刚性需求"。https://www.ccf.org.cn/Activities/Training/TF/TF/2025-11-25/853463.shtml
[^52]: AIST期刊论文，讨论Polanyi隐性知识本质上无法语言化。https://www.aist.go.jp/pdf/aist_e/synthesiology_e/vol3_no1/vol03_01_full.pdf
[^53]: 微信公众号，《AI眼镜在工业运维领域的具体应用案例和效率提升数据》，指出续航与SLAM定位漂移挑战。http://mp.weixin.qq.com/s?__biz=MzIwOTE0NDQ5OA==&mid=2653598487&idx=4&sn=9519e82d7c90edbd3a68b8b5dec6ade8
[^54]: LUISS大学论文，研究AI招聘对雇主品牌的负面影响。https://tesi.luiss.it/43171/1/785861_ESPOSITO_GAIA%20CLAUDIA.pdf
