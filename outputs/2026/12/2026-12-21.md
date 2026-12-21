**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-21 15:10:35 UTC+08:00

**统计范围**: 2026-12-18 - 2026-12-21（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 108 | 最高 👀 未披露
**今日情报眼**: 重置流程返回他人令牌

说明：互动只采用草稿中明确给出的原帖数值，缺失一律标「未披露」，不估算。窗口内已核实的最高赞为重置令牌讨论（👍 108）；浏览量均未披露。窗口外内容仅作「历史参考」，不计入峰值。以下只保留影响与修复信息，不含利用步骤。

---

**📋 生成说明**
本报告由多份公开来源速报合并、去重后整理，技术细节未经人工验证，仅供参考。

---

**💰 本期最高赏金 / 最炸裂 payout**
- $40,000 | @xhackerx007、@GodfatherOrwa | Bugcrowd | 同一项目约 $20k SSRF、$10k SQLi、$10k PII
  - 💡 一句话总结: 双人协作单月合计四万美元，转述帖称使用 Opus 5 与 Mythos 辅助；金额与漏洞类型来自转述，平台账单未核到。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/mdp_sec/status/2133857308023067054 | 📅 2026-12-18

[历史参考] Immunefi 单漏洞约 $1M（Vivek，约 2026-12-17）不计入本期统计与热度峰值。

**☁️ 云安全重点(特别加强板块)**
- CAPZ 跨命名空间 Azure 凭证窃取（CVE-2026-150035 / CVE-2026-153060 均为 9.9，CVE-2026-153059 为 9.6，CVE-2026-153061 为 8.5）
  - 🌟 亮点总结: 2026-12-18 披露。多租户管理集群上，非集群管理员的命名空间权限可打破隔离：allowedNamespaces 未全面执行，clientSecret 可指向其他命名空间，控制器借集群级 Secret 权限把其他租户的服务主体密钥/证书复制到调用方命名空间，或以其身份操作 Azure；另有 certPath 可读控制器 Pod 内文件（含可能的 ServiceAccount token），以及托管身份缓存键碰撞。核心 Kubernetes 不受影响。修复版本为 v1.26.3、v1.27.2、v1.28.2、v1.29.0。截至 2026-12-19 未见 CISA KEV 与在野利用通报。升级后应审计历史跨命名空间引用，并轮换疑似泄露的 Secret 与 Azure 身份。单租户或身份对全部建集群命名空间开放的环境风险较低。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/UpwindMDR/status/2134261453372678510 | 📅 2026-12-19
- LiteLLM Proxy 任意虚拟密钥读取主密钥与云凭证（GHSA-6g5v-v6mm-qqfv，CVSS 9.9）
  - 🌟 亮点总结: 2026-12-18 公开。低权限 virtual key 可因鉴权阶段与处理阶段对请求体解析不一致，读到供应商 API 密钥、master key、数据库连接串和云凭证，并进一步取得管理权限。同批还有旧版本上无需密钥通向 proxy_admin 的路径、MCP OAuth 发现指向内网，以及花费日志/预算投毒。当时无 CVE 编号，只扫 CVE 会漏报。1.114.0 仍受影响。应升到 1.108.33、1.112.9、1.113.7 或 1.114.1，并轮换 master key、供应商密钥与云凭证。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv | 📅 2026-12-18
- ServiceNow AI Platform 沙箱逃逸（CVE-2026-138442，CVSS 9.3）
  - 🌟 亮点总结: 窗口内简报列为未认证沙箱逃逸，可在实例上执行代码。托管实例由厂商侧更新；自建与合作伙伴实例需对照厂商公告（报道提及 KB3241765）。修复前有少量/受限利用的公开表述，与“未见恶意利用”存在分歧，以厂商对受影响客户的通知为准。同批另有权限与 XSS 问题，未见同等利用描述。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/the_incidentguy/status/2133887593771061290 | 📅 2026-12-18
- Vertex AI 自定义训练暴露 Service Agent 凭证（CVE-2026-137925，CVSS 4.0 为 9.4）
  - 🌟 亮点总结: 有权创建自定义训练作业的低权限主体，可能经错误配置的 Google 训练镜像取得项目 Vertex AI Service Agent 凭证，而不是调用方指定的服务账号。[历史参考] 平台侧称已于 2026-11-09 修复；窗口内为公开讨论。客户无需再打平台补丁，但应回看该日前作业、IAM 与密钥使用。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://docs.cloud.google.com/gemini/platform/machine-learning/security-bulletins | 📅 2026-12-18
- AWS Kiro Crew 沙箱逃逸（CVE-2026-149931，CVSS 4.0 为 9.4）
  - 🌟 亮点总结: [历史参考] 披露日 2026-12-16；窗口内 12-18 仍在传播。自托管 AI agent 框架在 0.8.0 之前，工作流脚本沙箱拦截不完整，未认证远程输入可能导致以网关账户在沙箱外执行命令。0.8.0 早于公告。仍在旧版的应升级，并轮换 dashboard token 签名密钥及网关账户可触及的凭证。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/MichaelGannotti/status/2133917755975893088 | 📅 2026-12-18
- Portkey AI Gateway 日志流缺少认证（CVE-2026-156320，CVSS 约 7.5–8.7）
  - 🌟 亮点总结: 2026-12-20 由 VulnCheck 发布。默认模式下日志流缺少认证，能连上网关端口的调用方可订阅日志，带走供应商 API key、Authorization 头以及经代理的 prompt 与响应。影响 1.8.3 至 1.15.2。应限制端口暴露、关闭或加固该流，并轮换已暴露密钥。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.vulncheck.com/advisories/portkey-ai-gateway-1.8.3-through-1.15.2-missing-authentication-via-log-stream | 📅 2026-12-20
- AWS Lambda Deploy GitHub Action 打包泄露临时凭证（CVE-2026-155687 / CVE-2026-155688）
  - 🌟 亮点总结: 1.2.0 之前，能向制品目录加文件的人可经符号链接把部署角色临时 AWS 凭证打进 ZIP；另一路径可能把 checkout 默认保存的 GitHub token 带进函数包。影响 CI 到云的信任边界。应升级到 1.2.0，并避免把含 Git checkout 的目录直接打包。CISA SSVC 记为尚未利用。同日公告还涉及 FreeRTOS-Plus-TCP 报文处理与 DJL 加载远程模型/URL，使用对应组件的应对照公告升级。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-234-aws/ | 📅 2026-12-18

**📚 最值得读的 Writeup / 公开报告**
- AI Sweden：预填回复可绕过推理模型护栏
  - 📝 技术摘要: 2026-12-18。若应用把模型 reply 原样透传且调用方可改请求，预填顺从开头再叠加伪造思考步骤，可显著提高护栏绕过率：文中给出 Gemini 3 Flash 最高约 99%、DeepSeek V4 约 76%，Claude Haiku 4.5 约 1% 或更低。只注入伪造思考、不预填开头时，模型大多会自我纠正。产品侧不应把未清空的 assistant 前缀交给不可信调用方。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.ai.se/en/news/pre-filling-answers-can-bypass-guardrails-reasoning-models-ai-sweden-research-shows | 📅 2026-12-18
- 卫报：AI 正在改写漏洞赏金行业
  - 📝 技术摘要: 有效报告量上升的同时，AI 生成的“看起来有效”的无效报告在 2026 年 2 月后更难分辨。报道称近 12 个月有效漏洞报告约 9 万、同比上升；Nextcloud 取消现金赏金，Google 提高顶级项目门槛。部分厂商政策动作早于本窗口。对平台是分诊成本，对猎人是信号噪声。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.theguardian.com/us-news/2026/dec/20/ai-cybersecurity-bug-bounty-hunters | 📅 2026-12-20

**🔥 社区热议的技术话题或新手法**
- 密码重置逻辑缺陷仍是高互动赏金话题
  - 💬 讨论核心: 本期已核实最高赞。讨论指向“重置流程返回他人 token”一类逻辑问题及其接管影响。属业务逻辑，不是内存破坏；价值在于双账号可证明的账户接管，而不是新漏洞类。本条即热度峰值对应事件。 | 👍 108 | 🔄 2 | 👀 未披露
  - 🔗 代表性推文: https://x.com/mdp_sec/status/2134876847087509637 | 📅 2026-12-20
- AWS 入侵仍走长期 IAM key 与 IMDSv1
  - 💬 讨论核心: 公开帖称 2026 年 8 月以来 AWS CIRT 案例中，近半数入口是泄露的长期 IAM key，约三分之一与 IMDSv1 有关。AI 代理被描述为把枚举到提权压到分钟级，并出现 artex/artx 命名痕迹。可执行方向是强制 IMDSv2、去掉长期 key、限制实例角色来源、打开 GuardDuty。互动未核实，不计入峰值。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/DFIR_Radar/status/2134612349122195720 | 📅 2026-12-20
- 删除泄露的 AWS key 不够，STS 会话仍有效
  - 💬 讨论核心: 针对 Entra 与 AWS 身份的快速入侵指南强调会话吊销：静态 key 删除后，已发出的 STS 会话仍可用。方向是联邦身份、短生命周期凭证和会话撤销，而不是只轮换密钥文件。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://www.ciso2ciso.com/insights/cloud-security-pulse-dec-20-2026 | 📅 2026-12-20
- 自主攻击代理 ARTEX 的云侧检测
  - 💬 讨论核心: AWS 安全博客建议在账号内检测 ARTEX 一类代理活动。公开报道称低技能操作者可用少量指令驱动大量自动化动作。防御重点是身份、日志与运行时分段，而不是单点补丁。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://aws.amazon.com/blogs/security/ | 📅 2026-12-18

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
本期无高互动/突破性情报

**📢 平台动态 & 政策变化**
- 微软把关键产品后量子加密目标从 2029 提前到明年年底；亚马逊云亦给出更早节点。公开理由是 AI 改变了对现有加密数学难度的判断，而不只是量子计算机时间表。Azure 负责人称持有大量敏感数据，必须加快。 | Microsoft / AWS | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.bloomberg.com/news/articles/2026-12-18/microsoft-accelerates-effort-to-ward-off-ai-assisted-hacking | 📅 2026-12-18
- AWS 宣布 IAM Cross Organization Delegation and Access（CODA）：服务商可对组织外账号做有时限访问，减少手工 IAM Role 跟踪。新能力扩大跨组织委托面，需配合最小权限与审计。 | AWS | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/blogs/security/ | 📅 2026-12-18

**🏆 猎人里程碑 / 大额奖励**
- @xhackerx007 与 @GodfatherOrwa：Bugcrowd 单项目月度 $40,000
  - 🌟 中文概述: 拆成约 $20k SSRF、$10k SQLi、$10k PII。公开帖将其归为工具辅助下的协作狩猎；金额与类型来自转述帖，平台账单未在本次核到。为本窗口内草稿能对应到帖子的最高 payout。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://x.com/mdp_sec/status/2133857308023067054 | 📅 2026-12-18

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 在野利用仍集中在邮件网关与协作/边缘系统，而不是上述云/AI 新洞：Barracuda ESG CVE-2026-151754（命令注入，已入 KEV，联邦期限曾到 12-20）、Mitel MiCollab/MiVoice 一系列含 CVE-2026-146888（CISA 期限 12-21）、Drupal JSON:API CVE-2026-154269。补丁优先级高于新研究；具体请求构造不收录。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/ | 📅 2026-12-18
- 英国媒体称 AI 驱动的攻击把事件响应团队打满，单一个体可被代理放大成并行任务；监管方称每周逾百起影响个人信息的攻击。属容量预警，不是新 CVE。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.theguardian.com/technology/2026/dec/19/ai-enabled-hacks-cybersecurity-firms-maxed-out | 📅 2026-12-19
- Azure 存储初步 PIR 落在窗口内，事故本身为历史参考：多区域 Azure Storage 子集于 12-13 至 12-14 不可用 [历史参考]，源自 Host Agent 潜伏缺陷被内部授权安全扫描触发，服务异常退出后平台按安全策略将服务器下线。不是外部入侵通报。最终 PIR 预计约 14 天内。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://ctxsec.com/news | 📅 2026-12-20
