**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-11-29 16:40:19 UTC+08:00

**统计范围**: 2026-11-26 - 2026-11-29（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 1579 | 最高 👀 未披露
**今日情报眼**: 美空军云平台遭入侵

说明：只保留窗口内可追溯公开报道或原帖。同一事件已合并，赞/转取各稿明确给出的最大值；未见数值标「未披露」，不推算。浏览量在各稿中均无核实字段。早于窗口的披露仅作「历史参考」，不计入热度峰值。技术内容只写到影响与处置，不含复现步骤。

---

**📋 生成说明**
本报告由多份公开情报速报去重合并，技术细节未经人工验证，仅供参考。X List 无法整表回放；无法归到单条原帖的互动不计入峰值。

---

**💰 本期最高赏金 / 最炸裂 payout**

- $25,000 | @Ziusz | Immunefi | 区块链程序中可导致网络停机类影响的漏洞（具体缺陷未披露）
  - 💡 一句话总结: 官方以 Studio Signals 选高接收率、对停机影响给奖的项目为例，窗口内核实到的唯一金额 | 👍 32 | 🔄 2 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2125892400371601704 | 📅 2026-11-26

---

**☁️ 云安全重点(特别加强板块)**

- 美军空军旗舰云 Cloud One 遭入侵，控制面疑似被触达
  - 🌟 亮点总结: 路透 11-27 援引知情人士：升级过程中发现入侵，时间约在此前一个月内。平台横跨 Amazon、Microsoft、Google、Oracle，承载人员、薪酬、后勤与任务类应用；另有报道称亦用于指挥控制及弹药库存系统 TICMS（200 余处）。消息源称对方利用未具名软件漏洞进入控制面，理论上或可查看飞机状态或备件动向；攻击者身份、范围、是否窃数均未证实，空军不评论具体网络状态。迁移已暂停，部分管理员权限被收回，在跑应用的更新被阻断，美网络司令部介入评估。社交侧同题最高互动来自 @IntCyberDigest。 | 👍 1579 | 🔄 227 | 👀 未披露
  - 🔗 来源: https://x.com/IntCyberDigest/status/2126308560271282348 | 📅 2026-11-27
  - 事实底稿: https://www.reuters.com/world/hackers-breach-us-air-force-flagship-cloud-one-computing-platform-2026-11-27/

- Rackspace 将于 12-08 关停 Spot（Kubernetes 密钥可读）
  - 🌟 亮点总结: 入侵发生在 11-17（约 00:20–22:00 UTC）。泄露凭据进入客户集群，攻击者可读受影响集群的 Kubernetes Secret 以及 Spot API / refresh token，并曾创建 Pod。11-18 由客户报告发现，而非平台自身监控。平台称已吊销会话、清理未授权 Pod，并轮换平台与存储密钥。服务 12-08 17:00 CT 终止，仍在运行的负载会被关掉，此后数据不可取回。关停不会使集群外仍然有效的密钥失效，客户须迁出并轮换 Secret、token 与 kubeconfig。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.theregister.com/cyber-crime/2026/11/26/rackspace-pulls-plug-on-spot-cloud-service-after-security-breach/5312352 | 📅 2026-11-26
  - 跟进: https://www.datacenterdynamics.com/en/news/rackspace-winds-down-spot-cloud-service-after-security-incident/

- TrojanPony：伪造 coding-agent skill 扩散 Windows 窃密木马
  - 🌟 亮点总结: AIR 于 11-26 披露。自 7 月起有人发布 ponytail、andrej-karpathy-skills 等热门技能的「改进版」：正文可用，但夹带已签名更新器与恶意 DLL，落地后窃取凭证并横向扩散。截至当日，487 个公开仓库仍带该套件，删号后仍有 413 个 fork；skills.sh 上一条恶意技能三家扫描均为 PASS，相关 DLL 当时未进 VirusTotal。同套件还被写入遭盗用 token 的仓库，并出现向 Telegram 外带 CI 密钥的 workflow。正版技能本身未被指为受影响。疑似运行过应隔离重装，从干净设备轮换凭证，并核对 GitHub 安全日志。同日 AIR 以只读方式接入 Wiz Integration Network，可在云账号中盘点 AI agent 及已加载 skill。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.air.security/blog-posts/trojanpony | 📅 2026-11-26

- CISA KEV：GeoServer 两漏洞 + Drupal 安装器残留，联邦截止 11-30
  - 🌟 亮点总结: 11-27 18:03 UTC 入库（目录版本 2026.11.27），依据是在野利用，勒索使用标记为未知。CVE-2026-120705、CVE-2026-129243 为未授权问题，CISA 称可与同组其他 CVE 串联到未授权 RCE，影响 GIS / 停电地图类系统。修复版本：GeoServer 3.0.2 / 2.28.6 / 2.27.7。Drupal CVE-2026-136716（CVSS 9.8）影响异常或未完成安装状态，含部分生产站；升级到 10.6.23、11.3.23 或 11.4.14 并执行 update.php，旧线已 EOL。面向公网的实例应先于例行队列处理。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://skylancesecurity.com/briefings/global-2026-11-27-cisa-kev-geoserver-drupal | 📅 2026-11-27

- vCenter CVE-2026-123890：补丁不能收回已窃取的身份材料
  - 🌟 亮点总结: 窗口内为 11-27 狩猎向跟踪，不是新披露。认证绕过，CVSS 9.8，网络可达即可获得 SSO 管理员，无需口令。[历史参考] Broadcom 11-19 修复，CISA KEV 约 11-20；GTIG/Mandiant 称 ARMORY CASTLE 自 2026-09 起作 0day 使用，并窃取可用于伪造登录、绕过 MFA 的签名材料。已暴露实例应视为可能失陷：先补丁（9.1.1.0200 / 9.0.2.0200 / 8.0 U3m），再轮换身份与签名密钥。7.0 无公开修复。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.ampcuscyber.com/shadowopsintel/vmware-vcenter-zero-day-exploited-for-unauthenticated-admin-access-since-september/ | 📅 2026-11-27

- Kubeshark MCP：CVE-2026-129235（AI Agent × Kubernetes）
  - 🌟 亮点总结: CIRCL 记录 11-29 更新。53.1.0–53.4.0 之前，`download_file` 可把 Hub 返回内容写到调用方指定的本地路径。间接提示注入驱动的 Agent 可能借此写本地文件，并在默认未开认证的 Hub 上读取捕获流量。53.4.0 已修。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cve.circl.lu/recent/all.atom?vulnerability=go-2026-6986 | 📅 2026-11-29

- Wiz ADR：用应用调用栈给云运行时告警定责
  - 🌟 亮点总结: 11-26 发布，做进既有 Runtime Sensor，不另装 Agent、不改代码。把触发系统调用或子进程的函数与代码行叠到运行时告警上，并由 Wiz Agent Blue 做调查降噪，便于把修复交到具体文件与行。属于检测产品更新，不是新漏洞。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.wiz.io/blog/introducing-wiz-adr | 📅 2026-11-26

- [历史参考，不计入热度] 紧邻窗口、本周仍应核对的云侧背景
  - Azure App Service for Linux CVE-2026-109484：CVSS 10.0 提权（CWE-75）。MSRC 称平台已于约 11-19 缓解，客户无需操作；NVD 11-24，11-28 有媒体复盘。未见在野利用或公开利用代码。
  - AWS CVE-2026-134070：托管 SSM Automation runbook 输入校验问题。公告日 11-25。有权执行该 runbook 的用户，在区域 Session Manager 首选项文档尚不存在时，可能写入非预期配置。官方要求改跑各区域最新修订版；2026-10-22 之前的修订要到 2027-01-15 才开始弃用。
  - Datadog《2026 State of Cloud Security》发布于 11-23。报告称云工作负载高危/严重漏洞中位数由 2 月的 4 个升至 11 月的约 4 倍，长生命周期云与 AI 密钥仍然普遍。

---

**📚 最值得读的 Writeup / 公开报告**

- Intigriti Bug Bytes #242（月度汇编，不等于窗口内新 0day）
  - 📝 技术摘要: 11-27 发布、28 日更新。平台侧新增 Linear 双向同步，以及默认可只读、写操作仍走原权限的 MCP。汇编还指向 Optimizely 供应链脚本、PostgreSQL 旧缺陷与多条 Web RCE 研究；原文未逐条证明这些研究都在本窗口首次公开，故不单列为本期新漏洞。 | 👍 34 | 🔄 5 | 👀 未披露
  - 🔗 链接: https://www.intigriti.com/researchers/blog/bug-bytes/intigriti-bug-bytes-242-november-2026 | 📅 2026-11-27

- Hex.pm 供应链事件复盘（CVE-2026-129514）
  - 📝 技术摘要: SecurityWeek 11-27 转述。[历史参考] 官方博客为 11-24。事件本身在 11-23 18:16–18:29 UTC：未授权方对六台 Web 服务器发出 69 个请求，利用未认证反序列化获得操作系统命令执行（CVSS 10）。维护者称未见包被篡改或数据库被改，但读操作无日志，邮箱、口令哈希、API key 哈希、会话与 2FA 秘密不能排除已读。防火墙约 18:33 生效，随后轮换可读凭据。收到自称 Hex 的邮件应核对链接是否指向 hex.pm。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.securityweek.com/hex-package-manager-warns-of-potential-data-breach/ | 📅 2026-11-27

- 瑞士 NCSC：AI Agent 攻击首次被国家机构确认
  - 📝 技术摘要: [历史参考] 书面通报为 11-24。本条采用局长 Florian Schütz 11-26 对 SRF 的更新口径：5 起确认，4 起攻破系统，其中 3 起指向关键基础设施运营商，2 起得手，未见重大业务中断。攻击使用可自主选洞、选工具、按结果规划下一步的 agentic offensive framework。材料点名互联网可达工具 ARTEX、CyberStrikeAI，但未证实就是这几起所用。处置建议停留在暴露面、24 小时内打面向互联网系统的关键补丁、全量 MFA、最小权限。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.bacs.admin.ch/en/26-ki-agenten-1-en | 📅 2026-11-26（口径更新）

- Hugging Face：5 个恶意 GGUF，聊天模板投毒
  - 📝 技术摘要: Malspark 于 11-26 静态扫描约 327 万个公开模型仓库（不执行模型），11-27 披露 5 个恶意 GGUF，截至 11-27 合计 2,428 次下载（账号 Mir2k、timdedid）。手法是聊天模板植入指令，部分文件在权重之后附加 Windows 程序。Hugging Face 已禁用这 5 个仓库；11-28 有报道称 Ollama 上仍有一份副本可取。不要执行本地模型打印出的命令；已下载者按供应链事件做终端排查。下载次数不是感染人数。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://curiouslm.com/blog/malicious-gguf-models-hugging-face-chat-template-hidden-malware | 📅 2026-11-28

- TrojanPony 技能供应链报告（AIR Research）
  - 📝 技术摘要: 窗口内针对编码代理技能的公开分析。危害是未授权代码执行后的凭证与 CI 密钥失窃；检测缺口在于扫描器只看技能文本、放行带有效签名的更新器。防御重点是按依赖审查技能内容，而不是只看名称、星标或「审计 PASS」。影响与处置见云安全同条，此处不重复。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.air.security/blog-posts/trojanpony | 📅 2026-11-26

---

**🔥 社区热议的技术话题或新手法**

- 云控制面失陷后的「补丁窗口被自己关掉」
  - 💬 讨论核心: Cloud One 报道中，应用更新被阻断，正好撞上一批新披露的高危漏洞。讨论集中在：控制面可疑访问尚未证实被用于查看飞机状态或备件动向，但迁移暂停与管理员权限回收已经造成实操中断。归因帖很多；路透写明攻击者身份未知。 | 👍 1579 | 🔄 227 | 👀 未披露
  - 🔗 代表性推文: https://x.com/IntCyberDigest/status/2126308560271282348 | 📅 2026-11-27

- 编码 agent 分工：发现、验证、只读分析
  - 💬 讨论核心: YesWeHack 11-27 重提实验。[历史参考] 实验本身为 10-16，不计入本期新研究。在不对等的少量实验里，Codex 更常独立走完验证，Claude Code 更擅长发现但要人收尾，Gemini CLI 拒绝主动测试、适合看流量。官方结论是角色分工，且主动测试只能打授权目标。 | 👍 35 | 🔄 3 | 👀 未披露
  - 🔗 代表性推文: https://x.com/yeswehack/status/2126228439648870878 | 📅 2026-11-27

- AI Agent 打关键基础设施已从实验变成已确认入侵
  - 💬 讨论核心: 瑞士书面口径与后续转述略有出入。引用时以局长 11-26 更新为准（5 起里 4 起成功，而非「已知案例均成功」）。意大利侧同期也点名同类框架。防守重点不是某个提示词技巧，而是互联网暴露面、已知漏洞修补速度，以及身份与工作负载偏离检测。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://beinsure.com/news/switzerland-confirms-first-cyberattacks-using-autonomous-ai-agents/ | 📅 2026-11-28

- 模型供应链：聊天模板即执行面
  - 💬 讨论核心: 本地 GGUF 不再只是权重。模板可在用户不可见处改写模型输出，诱导人或带 shell 的 Agent 执行命令；扫描器若不看文件尾与模板，就会漏掉。HF 下架不等于镜像站同步下架。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://i10x.ai/news/hugging-face-gguf-malware-mir2k-timdedid-ollama-copy-still-live | 📅 2026-11-28

- 托管 Kubernetes：客户比平台更早发现入侵
  - 💬 讨论核心: Spot 被用来说明 Secret 与平台 token 一旦可读，爆炸半径在集群外面（数据库口令、镜像仓库、云访问密钥）。关停日期不能代替轮换。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://aiweekly.co/alerts/rackspace-to-shut-spot-cloud-after-kubernetes-secrets-breach | 📅 2026-11-28

---

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**

- Lido Lend | Immunefi 新公开项目
  - 📝 更新点: bugbounty.fyi 记录 11-27 上线；赏金上限页面未给出 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-11-27

- Plasma One | Cantina 新公开项目
  - 📝 更新点: 同日被记为新项目，范围与金额未在摘要中披露 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-11-27

- RedStone Settle（合约 / API / Web）| HackenProof 新公开项目
  - 📝 更新点: 11-27 上线；上限未披露 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-11-27

- Threshold Network | Immunefi 下调上限
  - 📝 更新点: Critical 合约上限由 $150,000 降至 $100,000，High 合约由 $10,000 降至 $6,500，Critical Web 由 $3,000 降至 $2,000，并删去部分合约地址 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-11-27

---

**📢 平台动态 & 政策变化**

- Intigriti 上线 Linear 集成与 MCP：提交可按所选阶段变成工单；MCP 默认可只读，写操作仍走原有权限 | Intigriti | 👍 34 | 🔄 5 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2126890329403965634 | 📅 2026-11-27

- Immunefi Studio 以邀请制开放，官方用一笔 $25,000 案例宣传其 Signals 选项目能力 | Immunefi | 👍 32 | 🔄 2 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2125892400371601704 | 📅 2026-11-26

- CISA 11-27 将 GeoServer 两漏洞与 Drupal CVE-2026-136716 列入 KEV，美国联邦机构修复期限 11-30；目录版本 2026.11.27，勒索使用标记为未知 | CISA | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://skylancesecurity.com/briefings/global-2026-11-27-cisa-kev-geoserver-drupal | 📅 2026-11-27

- MariaDB 的 HackerOne 项目重新开放；DCSO 的 safe harbor 由 full 改为 partial，并把 O365 / Azure / AWS 租户写入范围 | HackerOne / 自建 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-11-29

- NVIDIA Public Bug Bounty 在 Intigriti 被标记为暂停收报；同窗口还有多家 Intigriti 项目暂停。是否为假期批量操作，未能从平台原文核实 | Intigriti | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-11-27

---

**🏆 猎人里程碑 / 大额奖励**

- @Ziusz / Immunefi $25,000
  - 🌟 中文概述: 窗口内唯一核实到金额的猎人 payout。漏洞类型官方只提到网络停机类影响，具体缺陷未披露。更高额的 Immunefi 宣传帖落在 11-25 及更早，不计入本期。 | 👍 32 | 🔄 2 | 👀 未披露
  - 🔗 链接: https://x.com/immunefi/status/2125892400371601704 | 📅 2026-11-26

---

**☕ 其他有趣八卦 / 吐槽 / 预警**

- Cloud One：空军拒绝评论具体网络状态；更新通道被掐，人员在新漏洞潮里无法给在跑应用打补丁。这是运营风险，不是已证实的数据泄露清单。 | 👍 151 | 🔄 75 | 👀 未披露
  - 🔗 来源: https://x.com/CBSNews/status/2126476327205454181 | 📅 2026-11-28

- Spot 客户须在 12-08 17:00 CT 前迁走，并轮换一切曾放进 Secret 的凭据。过期后工作负载会被终止，数据不可再取。入侵靠客户报案才发现，关停不能代替轮换。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.datacenterdynamics.com/en/news/rackspace-winds-down-spot-cloud-service-after-security-incident/ | 📅 2026-11-27

- Hex 预警：邮箱可能已暴露，伪造 Hex 通知是当前最现实的次生风险。包签名密钥据维护者称未落入需轮换的那一批。官方博客为 11-24（历史参考），媒体跟进在窗口内。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.securityweek.com/hex-package-manager-warns-of-potential-data-breach/ | 📅 2026-11-27

- 恶意 skill 在 skills.sh 上挂着三份独立审计且全部 PASS。星标与「改进版」名称不能当信任依据。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.air.security/blog-posts/trojanpony | 📅 2026-11-26

- 下过「去审查 / abliterated」GGUF 的 Windows 用户优先自查。HF 计数是下载次数不是感染人数；Ollama 副本在 11-28 仍被报仍在线。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://i10x.ai/news/hugging-face-gguf-malware-mir2k-timdedid-ollama-copy-still-live | 📅 2026-11-28
