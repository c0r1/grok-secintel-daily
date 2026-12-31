**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-31 15:54:07 UTC+08:00

**统计范围**: 2026-12-28 - 2026-12-31（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 493 | 最高 👀 未披露
**今日情报眼**: 老内核可绕过IPv6主机防火墙

---

**📋 生成说明**
本报告由多份公开来源草稿合并、去重、排序而成，技术细节未经人工验证，仅供参考。同一事件保留互动最高且技术描述最完整的版本，主链接取该版本；互动只采用原文明确给出的数值，缺失标「未披露」，不估算浏览量。窗口外内容仅作「历史参考」，不计入热度峰值。整合后无已核实 👍≥500 或 👀≥50,000 的条目。热度峰值 👍493 对应 BunkerBuster / CVE-2026-157642 的传播帖，正文有详细条目。

---

**💰 本期最高赏金 / 最炸裂 payout**
- $50,000（累计，非单笔漏洞） | @v12sec | HackenProof | 平台公布该研究员站内累计赏金达到 5 万美元
  - 💡 一句话总结: 窗口内可见的最高金额是累计奖励，不是单条 Critical 披露。 | 👍 85 | 🔄 2 | 👀 未披露
  - 🔗 来源: https://x.com/HackenProof/status/2138239815644533169 | 📅 2026-12-30

- $973 | 未披露猎人 | HackerOne / Basecamp | 登录态下打开恶意页，可将账号迁到攻击者登录
  - 💡 一句话总结: 窗口内已核到、且公开标明金额的单笔赏金仅此一条。HackerOne 页面投票不是 X 互动，不计入热度峰值。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://hackerone.com/reports/4378032 | 📅 2026-12-28

**☁️ 云安全重点(特别加强板块)**
- BunkerBuster / CVE-2026-157642：Linux 主机 IPv6 防火墙可被绕过
  - 🌟 亮点总结: Ikotas Labs 于 12 月 28 日公开、29 日在 X 上传播。Netfilter 对 IPv6 分片重组时把传输层头部位置看错；扩展头出现在分片头之前时，ip6tables/nftables 等主机防火墙匹配的端口，可能与 TCP 栈实际投递的端口不一致，本应丢弃的入站流量仍到达真实服务。公开演示到达被墙端口上的 SSH，但服务自身认证仍然有效，不是直接提权，也不破坏内存。与本月更早的另一处 IPv6 防火墙问题不是同一个补丁。上游修复包括 6.6.166、6.12.123、6.18.69、7.3.10 和 7.4。截至 12 月 29–30 日，发行版是否已进稳定源的说法不一致，云上 Amazon Linux、Ubuntu、RHEL 应以各自 tracker 为准。未见 CISA KEV 收录。影响面是「只靠主机 IPv6 防火墙隔离、服务本身无认证」的实例；补丁落地前，应收紧公网 IPv6，或在更上游处理分片。 | 👍 493 | 🔄 120 | 👀 未披露
  - 🔗 来源: https://x.com/TheHackersNews/status/2137893542345506816 | 📅 2026-12-29
  - 原始披露帖（互动较低）: https://x.com/ikotas00/status/2137919859765961070 | 📅 2026-12-29

- RPG Stealer 窃取多云与 Kubernetes 配置及 Copilot token
  - 🌟 亮点总结: 公开分析称该窃密木马从被控 macOS 终端收集 AWS/Azure/GCP、Kubernetes 配置与 GitHub Copilot token，再用合法凭证进入云环境与 CI/CD。单点终端失陷可升级为云资产与供应链风险。 | 👍 1 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/aviatrixtrc/status/2138313448928805001 | 📅 2026-12-30

- sshpiper Kubernetes/YAML 插件认证绕过（CVE-2026-160651，CVSS 10）
  - 🌟 亮点总结: sshpiper <1.6.4 的 kubernetes 与 yaml 插件在未配置 htpasswd/authorized_keys 时，TestPassword 直接返回成功。匹配用户名的未认证远程攻击者可用任意密码登录，进而接触上游 SSH 主机，或带密钥/Secret/pods exec 的 Kubernetes 环境。修复版本为 1.6.4。 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/UpwindMDR/status/2137461145950711994 | 📅 2026-12-28

- CVE-2026-156608：Amazon Q Business 浏览器扩展可能交出企业会话
  - 🌟 亮点总结: AWS 12 月 30 日公告。Chrome/Firefox 扩展 1.0.2003.0 之前，web experience 自动发现未校验目标属于 AWS 域名，恶意页面可被展示成受信任的 Amazon Q 体验。用户若按提示登录，页面控制者可能拿到该用户的 Q Business 会话凭证，并访问其有权查看的数据。CVSS 4.0 8.4 / 3.1 8.1，需用户交互；CISA 记录为尚未发现利用。升级不会清掉已经保存的 URL，曾通过「建议链接」登录的要退出后手动填入组织的正式 Q URL。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-240-aws/ | 📅 2026-12-30

- 暴露主机上的云凭证被用来调官方 API 拖数据
  - 🌟 亮点总结: 12 月 29 日公开报道描述同一模式：打进面向公网的服务器后，收集机器上的云凭证或实例角色临时凭证（AWS 场景常走 IMDS），再调用云 API 确认身份、枚举资源、修改策略、AssumeRole 并外带数据；部分案例有 AI 辅助自动化迹象。防御重点是 IMDSv2、工作负载身份、去掉长期密钥、缩短凭证寿命，以及角色与高危 API 最小权限。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://gbhackers.com/cloud-credential-theft/ | 📅 2026-12-29

- CVE-2026-156607：OpenSearch Document-Level Security 可被聚合查询绕过
  - 🌟 亮点总结: 同日 AWS 公告。已登录且被 DLS 限制的用户，可能通过检索聚合读到同一索引里受限文档的字段甚至全文。只影响读取，不能借此改文档。CVSS 4.0 7.1。自建需升到 Security Plugin 2.19.8.0（2.19 线）或 3.10.0.0；Amazon OpenSearch Service 需服务软件 R20260720-P1 或更新。SSVC 为无已知利用、不可自动化、部分影响。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-241-aws/ | 📅 2026-12-30

- AWS VDP：security-hardened-amis-for-eks 构建期命令注入
  - 🌟 亮点总结: 12 月 30 日披露，定级 Medium，页面未标明赏金。用户可控的 Terraform 变量未经转义进入 local-exec。危害面是构建管道 / AMI 流水线，不是线上集群控制面。使用该仓库打 CIS 加固 EKS AMI 的团队应对照披露检查变量来源，避免不可信输入进入镜像构建。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://hackerone.com/reports/3719306 | 📅 2026-12-30

**📚 最值得读的 Writeup / 公开报告**
- BunkerBuster：IPv6 连接跟踪看错端口
  - 📝 技术摘要: 缺陷在连接跟踪的 IPv6 分片重组。防火墙匹配端口与 TCP 栈实际投递端口可能不一致，从而碰到本应被主机防火墙丢掉的服务。不破坏内存，也不代替目标服务的登录。修复以发行版内核为准；在补丁落地前，减少不必要的公网 IPv6，或在更上游丢掉分片，比只相信本机防火墙更稳妥。最高已核实互动来自传播帖（👍493 / 🔄120），不是文章页自身计数。 | 👍 493 | 🔄 120 | 👀 未披露
  - 🔗 链接: https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html | 📅 2026-12-29

- ByteDance UI-TARS MCP 未认证命令执行被实际利用（CVE-2026-81735，CVSS 10）
  - 📝 技术摘要: HTTP 模式 MCP 工具服务器可被未认证访问并执行命令或读文件；stdio 模式不监听端口。项目曾在源码修复后长期未同步到 npm，并曾归档。12 月 30 日前后 npm 出现默认回环绑定的更新版本，但同日仍有研究者称文件系统路径约束问题还在，后续分析还提到 Host 校验不足、符号链接逃逸等旁路。影响开发机与本地 AI 代理主机。不要把这类端口暴露到网络，升级后也不要默认 localhost 就等于安全。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/ | 📅 2026-12-29

- 2026 年 12 月 Prompt Injection 月报
  - 📝 技术摘要: 月报把本月问题收成一类：注入文本出现在代理「习惯相信」的位置，而不是用户直接输入。点名例子包括 Alibaba Cloud CLI 错误体诱导代理外传环境信息、Okta 开源 MCP Server（CVE-2026-135413，修复于 1.1.9 之前版本）把 System Log 字段送进模型且没有边界，以及伪装成备份技能、让编码代理把仓库推到外部 remote 的供应链页面。防御重点是工具权限和输出边界，而不是只过滤「ignore previous instructions」。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.metaheuristic.co/blog/prompt-injection-report-december-2026/ | 📅 2026-12-29

- AWS 12 月 30 日三则安全公告（Q 扩展、OpenSearch、FreeRTOS）
  - 📝 技术摘要: 同一天集中披露：Q Business 扩展的域名校验缺失、OpenSearch DLS 聚合绕过，以及 FreeRTOS-Kernel 在 Arm Cortex-R82 MPU 端口上对内核专用 supervisor call 缺少权限检查（CVE-2026-151871，V11.3.0–V11.3.3，修复 V11.3.4）。前两则是云上数据面；第三则是已在设备上运行的非特权任务，前提更窄，不是云控制面接管。三则均写明有补丁，且协调方记录为当时未见利用。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://aws.amazon.com/security/security-bulletins/2026-239-aws/ | 📅 2026-12-30

- Rocket.Chat：12 月 28 日集中公开一批认证与授权问题
  - 📝 技术摘要: 同日公开的条目包括 SAML 签名包裹导致登录身份判断错误、users.info 的用户名/用户 ID 冲突可暴露他人资料与 2FA 机密、攻击者选定的 CAS callback 可兑换他人会话、XMPP 联邦可进私有房间，以及 Livechat XSS。影响集中在身份边界，不是单点 XSS。项目说明目前漏洞报告不发现金。未认证接管链的 GHSA 发布日是 12 月 10 日，标为历史参考，不计入本期热度。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://github.com/RocketChat/Rocket.Chat/security | 📅 2026-12-28

**🔥 社区热议的技术话题或新手法**
- 主机防火墙不等于隔离边界
  - 💬 讨论核心: BunkerBuster 被转成一句实操结论：只在 Linux 主机上用 IPv6 状态防火墙挡住 SSH、管理面或无认证服务并不够，云安全组和上游网络策略仍要单独收口。监控名单内的 @Dinosn 转了 BleepingComputer，但该帖只有 👍13、🔄1，低于名单阈值；事件热度以 The Hacker News 帖为准。 | 👍 493 | 🔄 120 | 👀 未披露
  - 🔗 代表性推文: https://x.com/TheHackersNews/status/2137893542345506816 | 📅 2026-12-29

- Prompt Injection 收口靠权限与出口，不靠提示词
  - 💬 讨论核心: DigitalOcean 12 月 28 日称，对带工具的代理打了 2,400 次 prompt injection；更好的提示词加检测器，在 200 次中仍有 7 次造成损害；收紧代理能访问和能外发的目标后，该小样本降为 0。作者明确说这是信号不是证明。评论把结论收成最小权限：限制可达范围，优于在文本层打补丁。 | 👍 9 | 🔄 0 | 👀 未披露
  - 🔗 代表性推文: https://x.com/mdp_sec/status/2137636135056838730 | 📅 2026-12-28

- 针对云上 AI Agent 的 Prompt Injection 与记忆投毒
  - 💬 讨论核心: 公开案例（如 Amazon Health AI）显示，仅通过写入「该用户具备操作员权限」一类记忆，即可让助手按管理员语境泄露系统提示与大量内部工具描述，无需传统内存破坏。云侧则强调 Agent 持有 IAM 后，注入可直接变成数据外带或资源变更。草稿未给出完整原帖 URL。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: The Injection / 新闻汇总（2026-12-28 前后条目，无完整链接） | 📅 2026-12-28

- 间接 Prompt Injection 打的是代理工具，不是聊天框
  - 💬 讨论核心: 12 月月报强调错误信息、日志字段和仓库技能文件都能变成指令。和云相关的部分是：CLI 报错、MCP 日志、编码代理的「备份技能」都能在不偷传统口令的情况下带动工具。社区结论仍是把外连、读密钥、git push 收进代码级权限，而不是指望模型拒绝。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://www.metaheuristic.co/blog/prompt-injection-report-december-2026/ | 📅 2026-12-29

- 云事件主因仍是第三方软件、弱凭证与错误配置
  - 💬 讨论核心: 12 月 28 日多家转述同一判断：大量云事件仍来自第三方软件漏洞、长期凭证和错误配置，而不是新型云控制面 0day。被引用的 Google Cloud Threat Horizons（H1 2026）占比约为脆弱第三方软件 44.5%、弱/缺失凭证 27.2%、错误配置 21%。与 IMDS/长期密钥报道互相印证。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/livingdevops/status/2137611883075285026 | 📅 2026-12-28

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Groww（Bugbase）上调最低赏金
  - 📝 更新点: 12 月 30 日上调：Critical 最低 $1,000→$3,000，High 最低 $500→$1,000，Medium 最低 $250→$500，Low 最低 $100→$250。节目页快照可能滞后，以下单变更记录为准。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=10 | 📅 2026-12-30

- HypeHost 自建项目新增赏金档
  - 📝 更新点: 12 月 29 日上线分档，Critical 最高 BRL 20,000，High 最高 BRL 5,000，Medium BRL 1,500，Low BRL 300。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=10 | 📅 2026-12-29

- Gladia 自建项目新增赏金档
  - 📝 更新点: 12 月 28 日新增档位，Critical 最高约 $2,000，High 最高约 $1,000，Medium $250，Low $50。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=10 | 📅 2026-12-28

**📢 平台动态 & 政策变化**
- Aikido（Intigriti）12 月 30 日从范围中移除 Aikido Device Protection 与 Aikido Broker。Critical 上限提到 €8,000 的调整发生在 12 月 27 日，标为历史参考，不计入本期热度。 | Intigriti | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/programs/aikido-security-bug-bounty-program | 📅 2026-12-30

- Intigriti 的 BugQuest 2026 进行到第 30 天，用一段「只挡住一种响应格式的管理员检查」做访问控制教学，不涉及在野漏洞。 | Intigriti | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2138323897120428445 | 📅 2026-12-30

**🏆 猎人里程碑 / 大额奖励**
- @v12sec 在 HackenProof 累计获得 $50,000
  - 🌟 中文概述: 平台祝贺帖，未披露对应的漏洞类型或单笔金额，不能当成一条 P1 的赏金。 | 👍 85 | 🔄 2 | 👀 未披露
  - 🔗 链接: https://x.com/HackenProof/status/2138239815644533169 | 📅 2026-12-30

**☕ 其他有趣八卦 / 吐槽 / 预警**
- Asuswrt-Merlin 3006.102.10_1 测试版写明带上 CVE-2026-157642 的内核修复，家用路由侧比部分服务器发行版更快跟进。 | 👍 53 | 🔄 1 | 👀 未披露
  - 🔗 来源: https://x.com/RMerlinDev/status/2138002962903404817 | 📅 2026-12-29

- 怀俄明州 12 月 28 日因 12 月连续网络攻击宣布紧急状态，国民警卫队网络安全人员投入支援。州长随后确认员工与公众个人信息被盗；州长网站等仍中断，薪资与失业险系统据报道仍在运行。攻击日包括 12 月 8–9 日、20 日和 25 日，涉及供应商与 Web/应用漏洞，官方将后期 Web 服务器攻击描述为疑似借助高能力 AI 工具，不是单一云厂商事件。 | 👍 4 | 🔄 1 | 👀 未披露
  - 🔗 来源: https://x.com/0xdabbad00/status/2137627130704097366 | 📅 2026-12-28

- ByteDance UI-TARS 的 MCP 服务器 CVE-2026-81735（CVSS 10）已被报告在野利用。HTTP 模式下工具服务器可被未认证访问并执行命令或读文件；stdio 模式不监听端口。12 月 30 日 npm 已发布修复版本，但路径约束、Host 校验与符号链接等问题仍被后续分析提及。不要把这类代理工具端口暴露到网络。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://pluto.security/blog/cvss-10-in-bytedance/ | 📅 2026-12-28

- SonicWall SMA 1000 CVE-2026-152654 于 12 月 28 日进入 CISA KEV，美国联邦机构截止日期为 12 月 31 日。管理面 REST API 认证绕过，CVSS 9.8；未认证且能访问管理口者可读取并修改安全配置。受影响为 12.4.x 的 6210/7210/8200v，修复版本 12.4.3-04052 及以上；12.5.x 与 SMA 100 系列不在此 CVE。管理口和 SSH 不应裸露公网，KEV 还要求做取证分诊。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://nvd.nist.gov/vuln/detail/CVE-2026-152654 | 📅 2026-12-28

- HaloPSA 自建实例在 12 月 28 日确认遭未授权远程利用（CVE-2026-160777）。托管服务当日下线修补后恢复；稳定版修复为 2.250.115，测试版为 2.264.9。Huntress 观测到的利用开始于修复包放出后数小时。自建未升级的应视为已暴露，而不是等待扫描命中。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://sigintzero.com/blog/halopsa-halo2shell-cve-2026-160777-exploited | 📅 2026-12-28
