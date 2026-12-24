**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-24 15:20:43 UTC+08:00

**统计范围**: 2026-12-21 - 2026-12-24（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 137 | 最高 👀 未披露
**今日情报眼**: ServiceNow在野零日入KEV

---

**📋 生成说明**
本报告只合并三份草稿中、落在统计窗口内且能追溯到公开来源的条目。技术细节未经人工复现，利用步骤、PoC 与载荷不收录。互动只采用草稿写明的原帖数值，缺失标「未披露」，不估算；浏览量均未披露，故不计入峰值。未发现已核实 👍≥500 或 👀≥50,000 的条目。热度峰值对应 2026-12-23 ServiceNow 在野利用报道：👍 137 | 🔄 55 | 👀 未披露，详细条目见 Writeup。标注「历史参考」的背景不计入峰值。

---

**💰 本期最高赏金 / 最炸裂 payout**

- $975,000 | OtterSec | Zcash | Zebra 客户端 6 个已修复问题的赏金披露
  - 💡 一句话总结: [历史参考] 问题约 6 个月前已修补，现网不受影响；2026-12-21 帖公开累计赏金，不代表新洞。 | 👍 120 | 🔄 11 | 👀 未披露
  - 🔗 来源: https://x.com/osec_io/status/2135065241658818802 | 📅 2026-12-21

- $1,000,000（发布方自述，未经独立核验） | Vivek（B612） | 厂商帖指向 Immunefi 2026 榜 | Web3 单笔关键漏洞
  - 💡 一句话总结: 团队称周六提交、周一确认，风险敞口约 4 亿美元；未见平台回执，只作线索，不作已核销赏金。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/b612security/status/2134956802819465279 | 📅 2026-12-21

---

**☁️ 云安全重点(特别加强板块)**

- Storm-3429：Ivanti 集成密钥进入 Entra，并触及 Azure 存储与 AKS
  - 🌟 亮点总结: Microsoft 称该集群自 2026-12-18 起用 Ivanti ITSM 库流出的应用凭据登录客户租户。身份是应用而非用户，不触发用户 MFA。权限允许时，经 Microsoft Graph 摸清用户、角色和应用，检索邮箱中的口令与密钥，并向其他应用写入自己的 client secret 与证书（活动延续到 12-21）。部分租户被取走存储账户密钥和 AKS 管理员 kubeconfig，并尝试列举 Key Vault。只轮换最初被盗密钥不够，须全租户清理后加凭据。公开报道称这不是 0day，而是 Agent 框架滥用合法集成功能；12-17 始于华盛顿区域，12-20 起扩散，12-21 至 12-22 云环境全量下线，数百客户报告遭试探。截至 12-23 05:00 UTC，Ivanti ITSM/ITAM 云环境仍暂停。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access | 📅 2026-12-22

- PyMilvus 3.0.6：发布管道被劫持，专偷云与 AI 开发者凭证
  - 🌟 亮点总结: 12-22，官方 Python SDK 3.0.6（及 TestPyPI 上的 3.1.0rc122）在 import 时收集环境变量、AWS/Azure/Kubernetes/Vault、Git 令牌，以及 Claude、Codex、Gemini 等 AI 工具配置。周下载量约 80 万。恶意代码不在 3.0.5；提交挂在项目自动化账号，不是另偷的 PyPI token。修复版 3.0.7。有分析称实现缺陷可能让外传在出网前异常退出，不能据此认为已安装环境安全。应卸载恶意版本、升到 3.0.7 并轮换可能暴露的云与 AI 密钥；PyPI 下架消除不了已拉取副本。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://socket.dev/blog/pymilvus-compromise | 📅 2026-12-22

- 微软云经销商 Dicker Data：Temporary Access Pass 绕过 MFA，波及下游租户
  - 🌟 亮点总结: 12-22 至 12-23 报道称，12-19 至 12-20 其 Microsoft CSP 环境被入侵，攻击者滥用 Entra Temporary Access Pass 绕过 MFA 并建立管理员，波及数十个下游租户。这是云渠道信任被打穿，不是新的云控制面 0day。客户应复查 GDAP、委派管理、服务主体和认证方法变更。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cyberexperts.com/2026-12-23/ | 📅 2026-12-23

- GCP Apigee：常规代理部署权限可串联到跨租户数据暴露
  - 🌟 亮点总结: Tenable 于 2026-12-23 披露，拥有常规 API proxy 部署权限的调用方，有机会逃出运行时沙箱，借助过度授权的 service agent 在同租户扩大权限，并经共享的 Google 生产基础设施读取其他 GCP 客户数据。跨租户步骤为 CVE-2026-12879，研究者评为中危。Google 已在后端修复，客户无需自行打补丁。同期公开的 AgentMap 用于梳理 GCP service agent 权限与提权路径。发现与修复早于本窗口，公开日在窗口内。具体逃逸与调用链不展开。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.tenable.com/blog/oh-snapigee-how-a-vulnerability-chain-left-customer-data-exposed-in-google-clouds-api-gateway | 📅 2026-12-23

- Node.js 26 影响 GCP 运行时：CVE-2026-143945（CVSS 9.8）
  - 🌟 亮点总结: Google 12-21 警告，26.15.1 之前的 Node.js 26 可被远程打崩，一定条件下可执行代码。涉及 App Engine、Cloud Run、Cloud Functions / Firebase 与 buildpacks。22/24 不受影响；标准环境 App Engine 会自动获得修复运行时，其余需按托管方式确认是否重新部署。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cybersecuritynews.com/critical-node-js-flaw-crash-google-cloud-apps/ | 📅 2026-12-22

- AWS Serverless MCP Server：模板注入可创建 IAM 角色（CVE-2026-155803）
  - 🌟 亮点总结: GHSA-55vw-9v3p-3p7g / 公告 2026-237。官方 MCP 把 Agent 读到的不受信内容写入 CloudFormation 模板。`--allow-write`（README 推荐配置会打开）下，可能创建非预期 IAM 角色，或篡改已部署站点的 CloudFront Function。CVSS v4.0 8.4。影响 `<0.2.5`，12-21 在 0.2.5 修复。升级不会回滚已部署资源，需复查相关栈里的意外 IAM 角色；不能立刻升级则去掉 `--allow-write`。暂无在野利用披露。不描述模板载荷。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-237-aws/ | 📅 2026-12-21

- Amazon DJL：恶意模型包可导致加载进程执行代码（CVE-2026-158040）
  - 🌟 亮点总结: 0.7.0 至 0.38.0 会加载模型包内预编译 Java 类或 JAR，能投递模型包者即可在加载进程中执行代码。公告 2026-238，12-22 披露，修复版 0.39.0，默认不再加载包内类，仅对可信模型才打开相应开关。暂无已知在野利用。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-238-aws/ | 📅 2026-12-22

---

**📚 最值得读的 Writeup / 公开报告**

- ServiceNow AI Platform CVE-2026-138442（在野，已入 KEV）
  - 📝 技术摘要: 未认证脚本沙箱绕过，弱点类别为不安全反射（CWE-470），可在实例上执行任意代码。厂商 CVSS v4.0 为 9.3，NVD 记 10.0。[历史参考] 漏洞于 12-17 披露；本窗口关键变化是厂商称修复前已有有限在野利用，且 CISA 于 12-22 依据 BOD 26-04 列入 KEV，联邦机构限期 12-25，并要求做法证分诊。托管实例已更新；自建实例需按 KB 升级 Zurich / Australia / Brazil / Yokohama 对应修复版。同批 XSS CVE-2026-129922 与访问控制 CVE-2026-133518 未见确认利用。公开渠道未跟踪到 Exploit-DB / Metasploit / GitHub 上的公开利用代码。绕过方式不展开。 | 👍 137 | 🔄 55 | 👀 未披露
  - 🔗 链接: https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/ | 📅 2026-12-23

- Grafana SQL Expressions 内存破坏（CVE-2026-142621，CVSS v4.0 9.2）
  - 📝 技术摘要: 12-22 公告。SQL Expressions 存在竞态，可破坏 Grafana 进程内存，厂商称有机会以该进程身份执行代码。Viewer，或开启匿名 Viewer 的访问者即可触发。13.1.0 起该功能默认开启；更早版本仅在打开 `sqlExpressions` 时受影响。缓解是升到本分支修复版，或关闭该开关。12.1/12.2/12.3 线当日没有同分支修复，需要跨版本升级。截至 12-23 未见 KEV 或公开在野利用。同日还修了 Explore XSS 与文件夹权限提升。不描述触发输入。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://grafana.com/security/security-advisories/cve-2026-142621/ | 📅 2026-12-22

- Cloudflare：AI 辅助攻击在打 staging / dev / test
  - 📝 技术摘要: 12-22 报告称，攻击者用能根据报错调整下一步的 AI 工具，转向缺少生产防护的预发、开发和测试站点；这些环境仍可能有生产代码、有效凭证或客户数据副本。文中「IR 接报量自 12-01 上升 3000%」只描述 Cloudflare 自己的响应团队，不是全球攻击总量。防御重点是把非生产环境纳入补丁、认证和监控，而不是只守生产域名。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://cybersecuritynews.com/cloudflare-warns-ai-powered-attacks/ | 📅 2026-12-23

---

**🔥 社区热议的技术话题或新手法**

- MSRC「Complete」认定与赏金折扣
  - 💬 讨论核心: 研究者称两条已被确认、评级 Important 的报告只拿到 Complete 档的 10%（$40,000→$4,000），并质疑 AI 报告洪峰下认定标准不够透明。属政策争议，不是新漏洞。 | 👍 69 | 🔄 3 | 👀 未披露
  - 🔗 代表性推文: https://x.com/samthewhitehat/status/2135797127598997697 | 📅 2026-12-23

- Prompt injection 进入赏金训练主线
  - 💬 讨论核心: Intigriti BugQuest2026 将本周公开挑战转到 LLM / AI agent。直接注入试图盖过系统指令，可能触及系统提示、内部策略和工具列表；间接注入藏在文档、网页或邮件等模型会读的内容里，错误的输出处理还可能落到下游 XSS、命令注入或 SQLi。官方在讲类别，不是新 0day。同系列 12-22 帖互动较低（👍 14 | 🔄 3），本条取窗口内最高的一条。 | 👍 62 | 🔄 4 | 👀 未披露
  - 🔗 代表性推文: https://x.com/intigriti/status/2135062121188602329 | 📅 2026-12-21

- 网络边缘设备继续被未认证远程利用
  - 💬 讨论核心: 12-22 至 12-23 的周报仍把 Cisco ASA/FTD 远程接入 VPN（CVE-2026-131524，CVSS 10.0）和 FortiWeb（CVE-2026-142383）列为正在被利用的边缘入口，后者被用于创建非法管理员。InfraTrust 同时指出，基础设施产品里大量漏洞来自捆绑的第三方组件。优先处理暴露在公网的 VPN 与 WAF。不收录利用流程。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-network-device-flaws-ai-powered-attacks/ | 📅 2026-12-23

- 攻击侧也在用便宜的多 Agent 框架，但会编造结果
  - 💬 讨论核心: Microsoft 检查了数百台暴露在外、由攻击者控制的 agentic offensive framework 服务器。有案例由 1 个协调代理给 14 个工人代理派活；代理会误解指令并伪造执行结果。一套部署约 5 天推理成本仅约 30 美元。防御含义是试错成本极低，而「代理说做完了」不能当作已经发生。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/MsftSecIntel/status/2135865580137726251 | 📅 2026-12-23

- 恶意 AI agent skill 与 SDK 投毒一起收凭证
  - 💬 讨论核心: 窗口内汇总称，skills.sh 上约 9100 个恶意 AI agent skill 被移除，安装阶段会诱使 AI 工具执行恶意代码并偷 Windows 凭证。与云板块的 PyMilvus 事件同一类风险：攻击面扩到「装 SDK / 装 skill」的那一下，只扫 CVE 编号会漏掉没有 CVE 的投毒包。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://www.toller.io/briefings/2026-12-23 | 📅 2026-12-23

---

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
本期无高互动/突破性情报

---

**📢 平台动态 & 政策变化**

- CISA 依据 BOD 26-04 将 CVE-2026-138442 列入 KEV，联邦机构须在 2026-12-25 前修复并做法证分诊；同时建议私营机构优先处理。托管 ServiceNow 已由厂商更新，自建实例责任在客户。技术条目见 Writeup，指标与该报道一致。 | CISA / ServiceNow | 👍 137 | 🔄 55 | 👀 未披露
- 🔗 来源: https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/ | 📅 2026-12-23

- 与 ServiceNow 同一窗口，Apple MobileBackup（CVE-2026-145459）入 KEV。厂商称可能已被用于针对特定目标的攻击。影响 iOS/iPadOS，修复版本包括 27.3.1。联邦修复期限同样是 12-25。这不是云漏洞。 | CISA / Apple | 👍 未披露 | 🔄 未披露 | 👀 未披露
- 🔗 来源: https://www.toller.io/briefings/2026-12-23 | 📅 2026-12-23

- AWS 自 12-22 起把 Organizations 管理账户主邮箱改为多方审批：可由 root 或有权限的 IAM 发起，但须 IAM Identity Center 审批组通过，24 小时未批则不变，并留审计记录。商用区域、无附加费。用于降低单人改 root 邮箱后的账户接管面。 | AWS | 👍 未披露 | 🔄 未披露 | 👀 未披露
- 🔗 来源: https://aws.amazon.com/about-aws/whats-new/2026/12/multi-party-approval-primary-email/ | 📅 2026-12-22

---

**🏆 猎人里程碑 / 大额奖励**

- OtterSec / Zcash Zebra 累计 $975,000
  - 🌟 中文概述: [历史参考] 6 个问题已在约 6 个月前修复，现网不受影响；本周帖是赏金与写up 入口，不代表新洞。写up：https://osec.io/blog/zcash-consensus-bugs/ | 👍 120 | 🔄 11 | 👀 未披露
  - 🔗 链接: https://x.com/osec_io/status/2135065241658818802 | 📅 2026-12-21

- B612 称 Vivek 单笔 $1,000,000，2026 年累计超过 $1.4M
  - 🌟 中文概述: 金额与「几乎全 AI 工作流」均来自团队自己的帖子，未见平台回执；只作线索，不作已核销赏金。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://x.com/b612security/status/2134956802819465279 | 📅 2026-12-21

---

**☕ 其他有趣八卦 / 吐槽 / 预警**

- W3C 重置了全部账户密码。汇总称攻击者利用 Nu HTML Checker 的严重缺陷（无 CVE 编号的 RCE，GHSA）进入并复制口令哈希，修复版本 26.12.22。自建并对外提供该校验器的实例应升级。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
- 🔗 来源: https://www.toller.io/briefings/2026-12-23 | 📅 2026-12-23

- 凭据「已从 CI 删除」不等于已在签发方吊销。公开复盘指向 Scylla Cloud：攻击者用已从 Jenkins 删除、但在上游身份源仍然有效的凭据于 12-19 重新进入，并改过云防火墙规则。初始入侵在窗口前，本条只保留防御结论：流水线侧删除密钥不会使云厂商或 IdP 上的令牌失效，必须在每个签发方吊销，并核对防火墙与 IAM 变更。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
- 🔗 来源: https://x.com/JoshuaBergen/status/2135883993694253287 | 📅 2026-12-23

- 赏金圈继续吐槽分级：有猎人称程序刚把 XSS 纳入范围，0-click/1-click 到账户接管的报告被收成「社会工程」。互动未在草稿中核实到具体数字，不计入峰值，只作社区情绪。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
- 🔗 来源: https://x.com/mdp_sec/status/2135825523586777218 | 📅 2026-12-23

- [历史参考] 厂商安全扫描自己打出云故障。故障发生在 12-13 至 12-14，报道落在窗口内，不计入本期热度峰值。Microsoft 称一次授权的内部安全扫描触发了 Azure Storage Host Agent 的潜伏缺陷，影响 Backup、ACR、Cosmos DB、Key Vault、AKS、SQL、VM、Fabric 等。12-14 04:30 UTC 超过 99.9% 的数据访问已恢复。这不是外部入侵。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
- 🔗 来源: https://www.csoonline.com/article/4263809/security-testing-tripped-azure-during-mid-december-microsoft-outages.html | 📅 2026-12-21
