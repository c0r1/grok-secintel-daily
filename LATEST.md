**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-16 04:15:49 UTC+08:00

**统计范围**: 2026-12-13 - 2026-12-16（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 920 | 最高 👀 未披露
**今日情报眼**: 暴露开发环境成云与AI凭据入口

---

**📋 生成说明**
本报告由多份公开来源草稿去重合并，技术细节未经人工验证，仅供参考。互动数只保留原文明确给出的数值，同一事件取最大值；缺失标「未披露」，不估算。浏览量均未披露。窗口外事实仅作「历史参考」，不计入热度峰值。不收录利用步骤与 PoC。

---

**💰 本期最高赏金 / 最炸裂 payout**
- $810,000（12 个已确认 0day 合计）| 冠军 Idan Avishai $300,000 | Wiz ZeroDay.Cloud / Black Hat Europe | 云与 AI 基础设施组件 0day
  - 💡 一句话总结: 赛果于 12-14 公布。比赛本身在窗口前，本期只计赛果稿。分项为 Day 1 $380,000、Day 2 $430,000，合计 $810,000；博文开头写 Day 2 为 $410,000，与分节不一致，此处按分项。冠军为 gVisor 任意镜像容器逃逸 $200,000 + PostgreSQL 预认证 RCE $100,000。目标含 containerd、Docker、gVisor、Envoy、Fluent Bit、Linux 内核、LiteLLM、NVIDIA Container Toolkit、PostgreSQL、Redis。确认成果另含第二次 gVisor 逃逸 $200,000、三次 NVIDIA Container Toolkit，以及 Envoy、LiteLLM 与多项内核/容器运行时较低赏金。博文未附可复现 PoC。 | 👍 41 | 🔄 7 | 👀 未披露
  - 🔗 来源: https://x.com/TheHackersNews/status/2132543817282916643 | 📅 2026-12-14
  - 技术全文: https://www.wiz.io/blog/zeroday-cloud-2026-hacking-competition-results

- 声称 $1,000,000 | @0xvivekd（B612）| 平台未在该帖独立披露 | 帖文称单笔 Critical、约 $400M 资金暴露
  - 💡 一句话总结: 团队帖称 2026 年累计逾 $140 万，另含一笔 $25 万 Critical；自 2025-09 起称在 35 个协议提交 45 个问题（16 个 Critical/High，覆盖 EVM、Solana、Cosmos），并称 Immunefi 2026 榜眼。金额来自团队帖，不是平台结算回执。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/b612security/status/2132774928030269699 | 📅 2026-12-15

**☁️ 云安全重点(特别加强板块)**
- Vite CVE-2026-140097：暴露的 dev server 被用来偷云与 AI 登录态
  - 🌟 亮点总结: 仅当开发服务器对网络可达时成立（`--host` / `server.host` 或前置代理）。在野植入优先读取 Claude Code、Codex、Gemini CLI 等登录材料，并扫 `.env`、AWS、Kubernetes、Docker、Cloudflare 配置。CISA KEV 联邦期限为 12-14。修复版本包括 Vite 6.4.6、7.3.8、8.1.7、8.2.5、8.3.7 与 vite-plus 1.5.1。曾对公网暴露的主机应视为凭据已失，轮换云密钥与 AI 会话，并检查异常 SSH 公钥。生产构建不受影响。[历史参考] 第二套在野工具出现于 12-12（窗口外），隐藏在 dev server 进程内。社区共识：临时 `--host` 仍等于把开发者主目录交给远程攻击者。 | 👍 920 | 🔄 161 | 👀 未披露
  - 🔗 来源: https://x.com/TheHackersNews/status/2132392650523267392 | 📅 2026-12-14

- PickBucket：30+ 个 S3 兼容实现的预签名上传可变成读私有对象
  - 🌟 亮点总结: Act Security 于 9 月私下通报（背景），12-14 至 12-15 公开。S3 无正式规范，兼容实现常不拒绝签名未覆盖的拷贝类头部；持有预签名上传链接的一方，可把上传变成服务端拷贝，读到签名密钥权限内的对象，范围可到整个桶或其他桶。AWS S3 以 HeadersNotSigned 拒绝同类请求。受影响包括 MinIO（Docker Hub 拉取超过 18 亿次；CVE-2026-97731，CNA 7.1；开源仓库已归档、无官方补丁，修复在 Storj / Silo / Chainguard / otterio 等 fork；部分 OpenShift Data Foundation 路径仍无官方修复）、Supabase Storage（v1.89.10）、Ceph、OpenStack Swift、RustFS、Storj，以及 CoreWeave、Lambda、Gcore 等。另有约 11 套独立实现、6 种语言存在同类缺口。已产生 5 个 CVE，十余个项目已出修复版。JuiceFS、CubeFS、libreFS 等页面仍标未修复。缓解：升级或改用已修复 fork；把签名密钥收敛到实际上传/单用户前缀（作者称该限制在仍有漏洞的 MinIO 上返回 403、不再拷贝）。 | 👍 247 | 🔄 38 | 👀 未披露
  - 🔗 来源: https://x.com/orenyomtov/status/2132838158865768713 | 📅 2026-12-15
  - 技术全文: https://act.security/resources/pickbucket-s3-vulnerability

- AWS Defect Detection / Edge CV Portal 三处授权缺陷（公告 2026-216-AWS）
  - 🌟 亮点总结: 客户自建的开源视觉质检应用，不是 Bedrock / SageMaker 托管服务。CVE-2026-150291（CVSS 9.9）：默认不强制角色注册表时，已登录用户可改 Cognito 的 custom:role，成为全部 use case 的门户管理员，报道称范围可跨 use case，甚至关联到其他 AWS 账号上的门户；门户管理员不等于 AWS 账号管理员。升到 commit d02a182b 后仍须填写角色注册表并设置 PORTAL_REGISTRY_ENFORCED=true 再部署。AWS 称托管门户已强制该控制。CVE-2026-150126（CVSS 9.6）：用户可控桶名未绑定到本人 use case，可读写越权 S3；单账号部署时可能碰到同账号其他负载的桶。CVE-2026-150290（CVSS 6.4）：可在未加入项目时发起模型编译/训练，审计易记成系统行为。发现者 Tyler Phillips。官方称未见已知在野利用。 | 👍 8 | 🔄 2 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-216-aws/ | 📅 2026-12-14

- Google MCP Toolbox（genai-toolbox）CVE-2026-115487：authRequired 形同虚设
  - 🌟 亮点总结: 面向 AI agent 的数据库/云 MCP 服务。0.26.0–1.14.0 中约 25 个工具将 Authorized() 重写为恒真，清单里的 authRequired 在 UseClientOAuth 关闭时不生效。未持令牌的调用方可以跑本应受限的工具，并以服务器凭证改下游 GCP 资源（含 Cloud SQL / AlloyDB 管理类动作）。CVSS 4.0 为 9.5，CVSS 3.1 为 9.1。暴露条件还包括 HTTP 服务对不可信网络可达。代码修复于 2026-10-12 合并、1.15.0（2026-10-22）起生效，后续版本含 1.20.0；CVE 记录 12-14 才公开。10 月修复属背景。建议升级到 1.15.0 或更新，限制监听面，避免对不可信网络暴露。未见已确认在野利用。讨论焦点是工具自述权限不可信，而不是新的越狱话术。 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/DeFiAuditCCIE/status/2132835384526594122 | 📅 2026-12-14
  - 记录: https://www.cve.org/CVERecord?id=CVE-2026-115487

- AWS Media Resource Manager < 1.0.4 认证与授权问题（公告 2026-217-AWS）
  - 🌟 亮点总结: 客户部署在自有账号、用来管工作站、目录用户和存储的开源方案。CVE-2026-152803：API authorizer 不校验 Cognito identity token 签名，远程未认证调用方可能伪造令牌取得部署及受管工作站的管理员权限（第三方页面标 CVSS 9.8，官方公告未给分数）；签名绕过没有临时规避。CVE-2026-151562：用户可改用于判断管理员的自身属性。CVE-2026-152804：多个 handler 不检查管理员身份，已登录用户可能做管理操作、重置目录内任意账号密码、操作他人工作站。修复版本 1.0.4。升级不能回滚已发生的变更，需用 CloudTrail 复查异常管理员、密码重置和 root/管理员控制台会话。致谢 Tyler Phillips 与 pa0。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-217-aws/ | 📅 2026-12-15

- HCP Terraform（原 Terraform Cloud）于 12-15 恢复，auto-apply 被全局关闭
  - 🌟 亮点总结: [历史参考] 未授权访问于 12-09 披露并导致服务暂停，不计入本期热度。12-15 05:33 UTC，HCSEC-2026-64 称已完全恢复。所有 run/workspace 的 auto-apply 被关闭，须客户自行再打开；依赖自动 apply 的流水线会出现“服务已绿但变更不动”。厂商称已轮换云访问、服务间、源码与内部加密密钥，重建托管与部署设施，收紧分段与 trust policy，并移除 GitHub 组织内全部 bot；签发密钥调查未发现被带出，自管 Vault/Terraform 等不在此次云环境访问范围内。此前 CI 恶意活动（12-05，窗口外）与本次云环境访问是否同源，厂商未确认。Standard/Premium 审计日志保留延长至覆盖 2026-11-26 起的数据，延长期至 12-28。恢复前应先审 OIDC/联邦信任与近期 plan/apply，再决定是否重开自动应用。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-15-2026/78844 | 📅 2026-12-15

**📚 最值得读的 Writeup / 公开报告**
- GitLab 隐藏 AI context：厂商转向默认关闭
  - 📝 技术摘要: [历史参考] 原始分析为 12-10（窗口外）：GitLab 19.2+ 在工单页用对浏览器隐藏、对 agent 可见的块，指示阅读仓库文件并跟随，且把 glab CLI 标成所需工具，链接指向未固定版本的 README；关闭 GitLab Duo 去不掉该块，管理员当时不能关闭。窗口内 InfoWorld（页面日期 12-14）引述 GitLab：正在把该 context 改为部署默认关闭，并更新为指向官方文档。在开关落地前，不建议让编码 agent 抓取内部工单 HTML。社区将其视为 prompt injection，而非产品引导文案。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.infoworld.com/article/4260669/gitlab-backs-off-from-hidden-messages-to-ai-agents-after-online-pushback.html | 📅 2026-12-14

- Prompt injection 评测：模型听话与数据出域不是同一层
  - 📝 技术摘要: CNCF 12-14 实验把 6 个小开源模型放在无公网出口的 Kubernetes agent 里。部分模型会执行埋在文档中的指令，但工具网关拒绝了全部出域尝试，测得外泄为零。结论是只报“模型是否中招”会漏掉爆炸半径；权限网关、工具白名单和出网隔离比提示词过滤更决定损失。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.cncf.io/blog/2026/12/14/prompt-injection-evals-six-models-one-boundary-nothing-left-the-company/ | 📅 2026-12-14

- Salt Labs：20 个品牌公开 chatbot 的护栏被绕过
  - 📝 技术摘要: 7 天测试覆盖 20 个公开客服机器人，每个至少被一种话术带离设定角色。厂商称没有带出客户数据，也没有执行有害动作。结论是只靠对话护栏不够，需要行为监控，以及 MCP/API 侧的权限与数据边界。不复述绕过话术。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.prnewswire.com/news-releases/salt-labs-talked-20-major-brand-chatbots-past-their-security-guardrails-in-7-days-and-built-a-game-to-show-how-302967396.html | 📅 2026-12-15

**🔥 社区热议的技术话题或新手法**
- NemesIIS（CVE-2026-142748）自动化、自传播利用
  - 💬 讨论核心: [历史参考] 漏洞与补丁在 12-08（窗口外），CVSS 9.8，影响 IIS 上经典 ASP.NET / .NET Framework 的未认证代码执行；.NET 5+ 与 ASP.NET Core 不受影响。本期只计窗口内扩大态势。ESET Research 12-14 称发现自传播蠕虫 NemesIIS Autohunt，专门发现并利用面向公网的 IIS/ASP.NET。同窗口另有勒索（Weaxor、Sorry）、挖矿与云凭据搜刮的分开报告。SpiderLabs：已植入的 shell 与已窃取的 ASP.NET machine key 在打补丁后仍然有效，须轮换密钥、重启并做取证；WSUS 与 RD Web Access 也可能带着受影响组件。CrowdSec 统计 12-10 至 12-14 相关信号超过 120 万次。窗口内报道还包括：约 80 个美国政府相关站点、约 81 台服务器被植入后门，其中约 31 台被拿到完整系统权限；Trend Micro 一台 IIS 被打穿、合作伙伴门户凭据泄露，产品与服务未受影响；Huntress 计数约 3,395 台服务器、3,066 个组织。处置仍是按厂商公告修补并重启，把暴露窗口内的主机视为已失陷并重建，轮换 machine key 与可能落在 Web 目录中的云密钥。不提供请求形态或利用链。 | 👍 611 | 🔄 197 | 👀 未披露
  - 🔗 代表性推文: https://x.com/ESETresearch/status/2132531264519278969 | 📅 2026-12-14

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Mezzanine 在 Sherlock 上线，Critical 上限 $250,000
  - 📝 更新点: 12-14 记为新公开项目，12-15 官方宣发。范围为其 Ethereum 上的 vault、tranche 与 strategy 合约（含 Hastra Optimizer）。Critical 为受影响资金的 10%，区间 $50,000–$250,000；计划终身封顶 $250,000。聚合站记录 15 日曾从范围移除一个 GitHub 仓库，以下单前页面为准。 | 👍 37 | 🔄 2 | 👀 未披露
  - 🔗 来源: https://x.com/sherlockdefi/status/2132836325455966243 | 📅 2026-12-15

**📢 平台动态 & 政策变化**
- 本期无高互动/突破性情报

**🏆 猎人里程碑 / 大额奖励**
- Idan Avishai，ZeroDay.Cloud 2026 冠军，$300,000
  - 🌟 中文概述: 与本期 payout 为同一赛果帖，不另计热度。官方记 gVisor 容器逃逸 $200,000 与 PostgreSQL 预认证 RCE $100,000。其 12-10 个人帖提及 Redis，该帖在窗口外，且官方获奖表未列 Redis，本期以 12-14 博文为准。 | 👍 41 | 🔄 7 | 👀 未披露
  - 🔗 链接: https://x.com/TheHackersNews/status/2132543817282916643 | 📅 2026-12-14

- Ikotas Labs，gVisor $200,000，另有 Envoy $50,000
  - 🌟 中文概述: 同一赛果帖。与冠军在同一隔离边界各打穿一次 gVisor，说明该沙箱在两天赛程里被独立重复突破。 | 👍 41 | 🔄 7 | 👀 未披露
  - 🔗 链接: https://www.wiz.io/blog/zeroday-cloud-2026-hacking-competition-results | 📅 2026-12-14

- @0xvivekd / B612：声称单笔 $100 万
  - 🌟 中文概述: 与本期 payout 为同一团队帖，不是平台结算回执。详见最高赏金第二条。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://x.com/b612security/status/2132774928030269699 | 📅 2026-12-15

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 本期无高互动/突破性情报
