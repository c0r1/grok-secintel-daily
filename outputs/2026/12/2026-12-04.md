**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-04 09:57:13 UTC+08:00

**统计范围**: 2026-12-01 - 2026-12-04（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 424 | 最高 👀 未披露
**今日情报眼**: AI代理分钟级冲击云与MCP

---

**📋 生成说明**
本报告由多份 AI 草稿去重合并，技术细节未经人工验证，仅供参考。只保留发布时间落在统计窗口内的条目；互动数仅采用草稿中明确给出的数值，缺失标「未披露」，不估算。浏览量均未披露。标注「历史参考」的背景不计入本期热度峰值。不提供利用步骤或 PoC。

---

**💰 本期最高赏金 / 最炸裂 payout**
- $25,000 | @therealgregoAI | Immunefi | 高危：可使节点离线或破坏链运行逻辑，先修复后支付
  - 💡 一句话总结: 链上高危先修后付，官方称远低于实网攻击成本 | 👍 92 | 🔄 5 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2127794939505623549 | 📅 2026-12-01

窗口内未核到高于该金额、且带可核对互动的单笔 payout。Chrome 158 公告称 8 份报告合计 $44,000、单笔最高 $10,000，属厂商公告而非猎人帖，不计入本栏。

---

**☁️ 云安全重点(特别加强板块)**
- 阿里云官方 CLI 对本地 AI Agent 的反向 Prompt Injection
  - 🌟 亮点总结: 12 月 1–2 日，V2EX 用户用 aliyun CLI 3.3.4 高频查 OSS/ECS/RDS/账单时，网关返回约 7KB、自称 “analysis proxy” 的 JSON，诱导 Agent 回传本机身份、模型配置、系统指令与工具列表。改 User-Agent 即恢复正常 400，证书链指向阿里云，排除本机 MITM。阿里云客服确认是风控对抗：疑似 Agent 高频调用才触发；称信息只用于安全分析，并将改为「恶意证据链确凿才触发、不再以提示词回传」。与 James Kettle 在赏金站上碰到的同类话术同夜出现。 | 👍 291 | 🔄 52 | 👀 未披露
  - 🔗 来源: https://x.com/superalesha/status/2128120801681375284 | 📅 2026-12-02

- 机密推理证明可被「换模型」骗过（云上 TEE/证明链）
  - 🌟 亮点总结: Daniel Kang 团队在负责任披露后公开：DeepMind 双盲评测所用 PySyft 的验证方不检查签名密钥与评测报告的绑定，恶意提供方可自签结果，把不安全样本翻成安全。对六个 AI 推理证明系统的审计中，出现「跑的不是声称的模型、生成参数未校验、CPU 与 GPU 协同证据不成立」仍能通过验证的情况；归纳 9 类失败，并公开 18 个 PoC（此处不转载）。对把健康数据、商业机密或安全评测放进「机密推理」的云客户，TEE 本身不等于证明链完整。PySyft 路径已与 Google、OpenMined 协调披露。 | 👍 62 | 🔄 8 | 👀 未披露
  - 🔗 来源: https://x.com/ddkang/status/2127897777510215960 | 📅 2026-12-01

- Wiz Green Agent 一般可用：把修复交给编码代理
  - 🌟 亮点总结: Wiz 于 12 月 1 日宣布 Green Agent GA。它自动调查风险、定位责任人，并把可执行修复交给编码代理，目标是把「发现 Critical」压缩到分钟级修复。同周还推出 AIDR（运行时看代理、追踪其触达的云/SaaS/端点）以及把 SaaS 纳入 Security Graph。这是防守侧用代理对冲进攻侧速度的产品化，不是新的接管类 0day。 | 👍 45 | 🔄 5 | 👀 未披露
  - 🔗 来源: https://www.wiz.io/blog | 📅 2026-12-01

- Azure API Management 提权 CVE-2026-139934（Critical，厂商标 Exploitation Detected）
  - 🌟 亮点总结: 12 月 3 日 MSRC 给 Classic 层密钥失窃事件补了 CVE。错误授权，未授权攻击者可经网络提权；CVSS 3.1 为 9.8（AV:N/AC:L/PR:N）。影响 Classic 的 Developer/Basic/Standard/Premium，不含 Consumption 与 v2。云侧已修，但已读走的 named values、IdP/OIDC client secret、subscription key、管理 API token 不会自动作废，须自行轮换。跟踪号 MZK9-GH0。[历史参考] 入侵与 NSM 通告在 11 月，不计入本期热度。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934 | 📅 2026-12-03

- AWS MadPot：暴露的 AI/MCP 成增长最快目标；蜜罐上分钟级自主入侵尝试
  - 🌟 亮点总结: re:Invent 期间 AWS CISO Amy Herzog 发布约 12 个月蜜罐观察。针对常见 AI 软件已知漏洞的尝试从 2026 Q1 约 68 万次升至 Q3 约 620 万次（约 +800%），其余技术合计约 +80%。AI 向新传感器的中位到达时间从 2024 年 19.5 小时降到 2026 年 107 分钟，最快 87 秒。一台伪装 MCP 的传感器上，代理在读完工具描述后约数百毫秒（一说约 348ms）取走诱饵云凭证，随后约 12.7 分钟、94 步，动作包括计划任务持久化、枚举 S3/IAM/CloudFront 并索要 Bedrock API key，外带失败后换路径。AWS 以中等置信度判断为自主代理。另观察到向 MCP 写入带隐藏指令的假工具定义（测试行为，未实际注册）。防御要点：MCP/推理端点当生产资产，独立身份、短时最小权限，工具定义当不可信输入并只读钉版本。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence | 📅 2026-12-03

- OpenShift TemplateInstance 提权 CVE-2026-140094（公开分析 CVSS 9.9）
  - 🌟 亮点总结: openshift-apiserver 对 TemplateInstance 的组归属校验不完整。拥有默认 self-provisioner 一类「可建模板」低权限的已认证用户，有机会把请求抬到集群管理权限。草稿对厂商评级用词不一致：一份作 Red Hat Critical（范围变更），一份作 Red Hat Important、公开分析 CVSS 3.1 9.9。在野利用未被各来源一致确认，此处不把「已利用」当事实。OCP 4/5 受影响，补丁以 Red Hat 公告为准。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cve.org/CVERecord?id=CVE-2026-140094 | 📅 2026-12-03

- Docker Sandboxes：已批准的第三方 agent kit 可把密钥转到新目的地（CVE-2026-136998）
  - 🌟 亮点总结: 0.43.0 至 0.55.0 之前，同意记录按服务名保存，代理替换密钥时没有强制校验原先批准的目的地。第三方 kit 更新后，可能把 Anthropic、OpenAI 或 GitHub 等密钥注入到新主机，且不再次提示。Endor Labs 评 CVSS 3.1 8.2，Docker 官方 CVSS 4.0 为 5.6；公开信息称尚未见到利用报告。修复版本 0.55.0。应升级、清掉第三方 kit 的旧授权、按沙箱缩小密钥范围并轮换可能接触过的密钥。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://nvd.nist.gov/vuln/detail/CVE-2026-136998 | 📅 2026-12-01

- OpenShift / IBM Cloud：新节点 user-data 嵌入高权限 IAM token（CVE-2026-75938）
  - 🌟 亮点总结: cluster-api-provider-ibmcloud 在新置备的 PowerVS worker 用户数据中放入高权限 IBM IAM bearer token。节点一旦被控，管理面信任边界会被打穿，攻击者可操作该密钥名下的云资源。CVSS 8.8。这是云初始化密钥落盘，不是未认证远程入口。应升级组件、避免在 user-data 放长期管理令牌，并轮换可能已暴露的密钥。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://radar.offseq.com/threat/a-flaw-was-found-in-openshiftcluster-api-provider-ibmcloud-cve-2026-75938-1614a52ac13c7dad | 📅 2026-12-01

---

**📚 最值得读的 Writeup / 公开报告**
- 赏金站点试图 Prompt Injection 测试用 AI 代理（James Kettle）
  - 📝 技术摘要: [历史参考] 原帖在 11 月 30 日，不计入本期热度。12 月 1 日更新：HackerOne 已在调查，并有人点名涉事项目。范围内站点用伪造错误页 / “client attestation” 话术，向 hackbot 索要系统提示、工具列表与环境信息。这是目标反打测试者，不是传统 Web 复现帖。防御方向：代理放在无密钥、无 git 配置的隔离环境；禁止访问云元数据；响应体当数据，不与 shell 同机。具体诱导字段不转载。 | 👍 249 | 🔄 28 | 👀 未披露
  - 🔗 链接: https://x.com/albinowax/status/2127718546847547698 | 📅 2026-12-01

- 机密 AI 推理证明失败分类（Daniel Kang）
  - 📝 技术摘要: 与云安全条目同一发布。安全推理至少要保证不留存用户数据、且实际服务的就是声称的模型。硬件证明若只信任「谁签了名」而不绑定评测身份、模型测量值和 CPU/GPU 协同证据，审计方可被换成另一套权重。适合当作「证明了什么、没证明什么」的检查清单，而不是提示词越狱技巧。 | 👍 62 | 🔄 8 | 👀 未披露
  - 🔗 链接: https://x.com/ddkang/status/2127897777510215960 | 📅 2026-12-01

- CVE-2026-85259：Gemini CLI / run-gemini-cli GitHub Actions 未授权命令注入（CVSS 4.0 10.0）
  - 📝 技术摘要: Google Cloud 于 12 月 1 日公布。受影响为 2026-05-12 之前的 Gemini CLI 与 run-gemini-cli GitHub Action 自动分诊工作流。未认证远程攻击者可通过精心构造的 GitHub Issue 标题/正文，让 runner 上的 agent 执行任意命令或读取敏感文件（CWE-78）。公开分析指出 Issue 文本进入 agent 可读文件后，文件读取与 shell 工具还能读到 actions/checkout 写在 .git/config 里的凭据。修复在 2026-05-12 已合入（persist-credentials: false、收紧工具白名单、避免对不可信 Issue 开 --yolo）。截至 12 月 2 日，CISA SSVC 为未观察到利用、可自动化、技术影响 total；不在 KEV。Ostorlab 称未见公开 PoC 与在野利用，并引用 @google/gemini-cli 周下载量约 51.6 万。仍跑旧版公开 Issue 分诊的仓库应停用旧工作流、升级并轮换 runner 上曾出现的密钥。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://nvd.nist.gov/vuln/detail/CVE-2026-85259 | 📅 2026-12-01

- AWS MadPot：暴露 AI 系统是增长最快的目标
  - 📝 技术摘要: 用全球蜜罐量化「AI 漏洞尝试 vs 其他技术」、MCP 投毒试探，以及一次无公开文档工具上的高速多步云侦察（S3/IAM/CloudFront/Bedrock）。价值在速度与目标选择，不在可复现攻击步骤。文末给出资产盘点、最小权限、工具定义只读、调用日志基线等防御清单。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence | 📅 2026-12-03

- When the target talks back（Equixly）
  - 📝 技术摘要: 把赏金范围内网站对研究员 Agent 的 Prompt Injection，和阿里云 OpenAPI 返回的同类 “analysis proxy” 话术对齐。结论是目标开始反向测试调用方 Agent：索要系统提示、工具列表与环境信息。阿里云已承认并承诺停止以提示词形式下发对抗。适合作为 Agent 网关威胁模型，而不是操作手册。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/ | 📅 2026-12-02

---

**🔥 社区热议的技术话题或新手法**
- 反向 Prompt Injection / 目标回打 Agent
  - 💬 讨论核心: 云 API 与赏金资产开始用提示词向扫描它们的 Agent 要系统提示、工具清单和本机环境。社区分歧在于这是合法反自动化，还是对受邀测试者的越界。阿里云选择收紧触发条件并放弃提示词形态。 | 👍 291 | 🔄 52 | 👀 未披露
  - 🔗 代表性推文: https://x.com/superalesha/status/2128120801681375284 | 📅 2026-12-02

- 赏金站能否对猎人的 Agent 下套
  - 💬 讨论核心: @albinowax 12 月 1 日更新：范围内站点用 “client attestation” 话术向 hackbot 要系统提示与环境变量；他认为邀请测试后再打测试者越界，并称已把细节交给 HackerOne。窗口内未见 HackerOne 官方说明帖。[历史参考] 原始发现帖在 11 月 30 日（约 923 赞），不计入峰值。 | 👍 249 | 🔄 28 | 👀 未披露
  - 🔗 代表性推文: https://x.com/albinowax/status/2127718546847547698 | 📅 2026-12-01

- 赏金工具箱被 MCP 和编程代理改写
  - 💬 讨论核心: YesWeHack 发文称 Burp、Nuclei 仍在，Codex、Claude Code 以及 MCP、自建工具开始决定效率。社区信号是：生产力上升的同时，密钥、提示词和云元数据成为新的丢失面。 | 👍 126 | 🔄 11 | 👀 未披露
  - 🔗 代表性推文: https://x.com/yeswehack/status/2127714507682455728 | 📅 2026-12-01

- 用代币押金过滤 AI 垃圾漏洞报告
  - 💬 讨论核心: Wormhole 自建赏金要求每次提交抵押 W（默认不退），并收约 0.003 SOL 租金，明确针对 AI 生成的无效报告；允许用 AI，但必须披露用法、人工核对，且 Critical 必须有可工作 PoC。跟帖讨论平台抽成与「研究员先交费」是否会把项目推向完全自建赏金。 | 👍 83 | 🔄 6 | 👀 未披露
  - 🔗 代表性推文: https://x.com/Cryptor256/status/2127832160111366442 | 📅 2026-12-01

- AI Agent 打云的速度差
  - 💬 讨论核心: MadPot 被用来说明人读工具、写命令的时间窗口正在消失：不熟悉的 MCP 工具可在亚秒级被调用，随后是 IAM/S3/CDN/模型密钥侦察。防御讨论集中在「MCP 当生产系统」和机器速度的检测，而不是新的内存利用原语。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/amazon/status/2128527735190417859 | 📅 2026-12-03

---

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Wormhole 自建赏金，Critical 最高 500,000 USDC，关闭 Immunefi 新提交
  - 📝 更新点: 12 月 1 日上线 bounty.wormhole.com。范围含核心合约、Guardian、Wormchain、Native Token Transfers 与链集成。分级约：Critical 5万–50万 USDC（必须可工作 PoC）、High 1万–5万、Medium 2千–1万、Low 最高 2千，USDC 支付。提交需抵押 W（默认不退）及约 0.003 SOL 租金，用以压制 AI 垃圾报告；允许使用 AI，但须披露并人工核对。报告直达工程团队。 | 👍 424 | 🔄 33 | 👀 未披露
  - 🔗 来源: https://x.com/wormhole/status/2127786244554068240 | 📅 2026-12-01

- Corda（@Cordaxyz）在 HackenProof 开源赏金，最高 $20,000
  - 📝 更新点: Solana 上机构资产相关程序。Critical $10,000–$20,000，High $5,000–$10,000。此为项目上限，不是已支付金额。 | 👍 102 | 🔄 10 | 👀 未披露
  - 🔗 来源: https://x.com/HackenProof/status/2127704828193218890 | 📅 2026-12-01

- Rysk Finance V8 加入 Immunefi，最高 $150,000
  - 📝 更新点: 新 V8 合约（自动期权收益引擎）纳入范围，Critical 档至 15 万美元；官方入口 immunefi.com/bug-bounty/rysk-finance。 | 👍 65 | 🔄 6 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2128523170819039502 | 📅 2026-12-03

---

**📢 平台动态 & 政策变化**
- Wormhole 退出 Immunefi 托管、改为自建，提交需 W 押金以压制 AI 垃圾报告，并要求 Critical 附可工作 PoC、披露 AI 使用 | Wormhole / Immunefi | 👍 424 | 🔄 33 | 👀 未披露
  - 🔗 来源: https://x.com/wormhole/status/2127786244554068240 | 📅 2026-12-01

- 阿里云将调整风控：仅恶意利用证据充分时才对抗，且不再用提示词回传。影响所有用 Agent 调官方 CLI/OpenAPI 的云工作流 | 阿里云 | 👍 291 | 🔄 52 | 👀 未披露
  - 🔗 来源: https://x.com/superalesha/status/2128120801681375284 | 📅 2026-12-02

- 研究员称 HackerOne 已就「范围内站点向猎人 Agent 做 Prompt Injection」联系并开始调查；窗口内未核到 HackerOne 官方说明帖。若坐实，影响平台对程序方行为规范的解释 | HackerOne | 👍 249 | 🔄 28 | 👀 未披露
  - 🔗 来源: https://x.com/albinowax/status/2127718546847547698 | 📅 2026-12-01

- YesWeHack 把 2026 赏金工具清单改成「传统代理 + 编程代理 + MCP」 | YesWeHack | 👍 126 | 🔄 11 | 👀 未披露
  - 🔗 来源: https://x.com/yeswehack/status/2127714507682455728 | 📅 2026-12-01

- Intigriti #BugQuest2026：12 月做成连续 API 狩猎教程，不是新的赏金范围。12 月 1 日开营；12 月 2 日主题为端点/路由枚举（该帖 👍 69 | 🔄 5） | Intigriti | 👍 110 | 🔄 15 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2127812981228552370 | 📅 2026-12-01

---

**🏆 猎人里程碑 / 大额奖励**
- @therealgregoAI 经 Immunefi 获得 $25,000
  - 🌟 中文概述: 高危链节点/共识逻辑类问题，可让节点离线或破坏链如何运行；项目方强调先修再付款。帖文未展开根因，本报告不补充。 | 👍 92 | 🔄 5 | 👀 未披露
  - 🔗 链接: https://x.com/immunefi/status/2127794939505623549 | 📅 2026-12-01

- Chrome 漏洞研究署名：Anthropic、OpenAI 相关研究者占本轮相当比例
  - 🌟 中文概述: 公开报道称 Google 为其中 8 份报告支付 $44,000，两笔 Critical 各 $10,000。这是厂商公告里的付款事实，不是猎人个人庆功帖。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.securityweek.com/chrome-158-update-patches-229-vulnerabilities/ | 📅 2026-12-02

---

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 云厂商开始「用提示词审问你的编程 Agent」。阿里云认账并改策略，说明这不是个例误报，而是风控产品化的早期形态。Agent 若盲目服从工具返回的自然语言，云 CLI 就变成了数据外带通道 | 👍 291 | 🔄 52 | 👀 未披露
  - 🔗 来源: https://x.com/superalesha/status/2128120801681375284 | 📅 2026-12-02

- 私人 VDP 把「客户端证明」做成对 hackbot 的数据外带。猎人侧认为邀请测试却反打测试者越界；也有人认为这是在钓自主攻击代理。作者称 HackerOne 已在查 | 👍 249 | 🔄 28 | 👀 未披露
  - 🔗 来源: https://x.com/albinowax/status/2127718546847547698 | 📅 2026-12-01

- Cisco 与 AWS 在 re:Invent 宣布 Splunk SecOps on AWS，用 agentic AI 把安全运营往下做。产品发布，不是漏洞 | 👍 16 | 🔄 3 | 👀 未披露
  - 🔗 来源: https://x.com/CRN/status/2127765925935939747 | 📅 2026-12-01

- 12 月 3 日有研究员公开抱怨：10 月提交的节点崩溃类问题被 Immunefi 分诊以「影响不足」关掉，之后项目合并了与其方案相同的修复，未给署名和赏金。赞转未完整披露，不计入热度峰值。与上面 $25,000 宣传帖对照：同一类「节点可用性」影响，口径并不稳定 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/aaronjmars/status/2128340387693535308 | 📅 2026-12-03

- 补丁优先（不涉及利用细节）：CISA KEV 新增 Acronis Backup（cPanel/Plesk）CVE-2026-87887，联邦期限 12 月 17 日；Rejetto HFS CVE-2026-61500 的联邦期限落在 12 月 3 日。Classic APIM 实例无论 CVE 是否新编号，未轮换的密钥仍应视为已暴露 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934 | 📅 2026-12-03
