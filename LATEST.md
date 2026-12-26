**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-26 15:12:00 UTC+08:00

**统计范围**: 2026-12-23 - 2026-12-26（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 239 | 最高 👀 未披露
**今日情报眼**: PaperCut假日零日正在被利用

---

**📋 生成说明**
本报告由多份公开来源草稿合并、去重、校对而成。技术细节未经人工复现，仅供参考。互动只保留原帖明确给出的数值，未见一律标「未披露」，不估算。浏览量无一条可核实。窗口外背景标 **[历史参考]**，不计入本期热度峰值。只保留影响与处置，不提供利用步骤。

---

**💰 本期最高赏金 / 最炸裂 payout**
本期无高互动/突破性情报

窗口内未见可核实的新增大额 payout 原帖。Chrome 多笔约 $10,000 的公开记录落在 12 月上中旬；Immunefi 向 nishimura 支付 $49,988 的公告在 2026-12-22。均属 **[历史参考]**，不计入本期热度峰值。

**☁️ 云安全重点(特别加强板块)**
- AdalFlow PyPI 投毒：import 即窃取云与模型密钥
  - 🌟 亮点总结: 12-24 约 21:48 UTC 起，PyPI 上 adalflow 1.1.5–1.1.13 被植入，GitHub 仓库无对应版本；1.1.4 为最后干净版。import 即拉取二阶段，目标含 OpenAI/Anthropic 等 API key，以及 AWS/Azure/GCP 凭证、GitHub/SSH、CI 与钱包。adalflow-runtime、adalflow-common 一并被下架（约 12-25 00:00 UTC）。缓存、镜像、锁文件仍可能残留。已 import 的主机应隔离、从干净环境轮换可达密钥并重建。GHSA-6vh8-p8w5-5x5q，无 CVE。 | 👍 82 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/smartcoded/status/2136522112328253721 | 📅 2026-12-25

- Apigee：常规部署权限串到跨租户数据读取（Tenable，后端已修）
  - 🌟 亮点总结: 12-23 Tenable 公开一条已修复链路：仅有 API Proxy 部署权限，可逃出 JS 沙箱、借过度授权的服务代理拿下 Apigee 组织，并经共享生产基础设施读取其他客户数据。跨租户步骤对应 CVE-2026-12879（厂商侧 Medium）。Google 已在后端修复，客户无需为这条链打补丁；仍应收紧网关部署权限并盘点隐式服务身份。研究中有一处沙箱逃逸由 AI agent 发现，但是重复提交。 | 👍 2 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/TenableSecurity/status/2135767392206643637 | 📅 2026-12-23
  - 🔗 报告: https://www.tenable.com/blog/oh-snapigee-how-a-vulnerability-chain-left-customer-data-exposed-in-google-clouds-api-gateway

- ServiceNow AI Platform：未授权沙箱逃逸已被利用（CVE-2026-138442）
  - 🌟 亮点总结: 远程、无需登录即可绕过脚本沙箱并执行代码。厂商 CVSS 4.0 为 9.3，NVD CVSS 3.1 为 10.0。ServiceNow 称修复前有有限利用；托管实例已更新，自建/合作伙伴实例必须自行打补丁（Yokohama、Zurich、Australia、Brazil 等固定版本）。同期还覆盖 XSS（CVE-2026-129922）与访问控制问题（CVE-2026-133518）。公开报道称尚无公开利用代码。CVE 首次公开为 12-17、CISA 于 12-22 列入 KEV，均属 **[历史参考]**。本窗口价值是假期截止（联邦机构 12-25 前修复并做取证分诊）与自建实例暴露面。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/ | 📅 2026-12-23

- GKE：Linux kTLS「Dirty Wrap」可导致容器逃逸（CVE-2026-145930 / GCP-2026-102）
  - 🌟 亮点总结: 12-23 Google 发布公告。已在非特权容器内执行代码的攻击者，可改写只读文件的内存页缓存，进而容器内提权、同节点横向，或逃逸到节点 root。GKE Standard 的 COS 节点与 Autopilot（x86_64/Arm64）受影响；Ubuntu 节点仅在加载 tls 模块时受影响。GKE Sandbox（gVisor）、Windows 节点与控制面不受影响。应升级到公告列出的补丁节点版本（如 1.32.13-gke.3586000 及后续对应分支）。公开研究称利用代码更早出现，本报不转载路径。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://docs.cloud.google.com/kubernetes-engine/security-bulletins | 📅 2026-12-23

- Scylla Cloud：构建监控 SSRF 导致 Jenkins 凭据失陷，11 个客户集群被读
  - 🌟 亮点总结: SecurityWeek 12-24 报道，公开复盘落在窗口内。入侵发生在 12-16 至 12-19 **[历史参考，早于窗口]**：登录 CRM/SSO 失败后，攻击者利用互联网可达的内部构建监控中的 0-day SSRF，取得 Jenkins 管理员令牌，批量取出凭据，进入开发、CI/CD 与生产控制面，并为自身地址添加防火墙规则后读取部分客户集群。ScyllaDB 称 11 个客户受影响，未见数据篡改或篡改发布包的证据；自建版与开源发行物不在范围内。12-18 从 Jenkins 删除凭据后，12-19 攻击者仍用签发方未吊销的密钥返回。后门 IAM 用户 12-21 确认失效 **[历史参考]**。删除保险库副本不等于在签发方吊销。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/ | 📅 2026-12-24

- AWS Serverless MCP Server：模板注入可创建 IAM 角色（CVE-2026-155803）
  - 🌟 亮点总结: 官方 MCP Server 在 `--allow-write`（README 推荐配置会打开）下，被代理处理的不可信内容可注入部署模板，从而在账户内创建资源（含 IAM 角色）并改动站点 CloudFront Function。影响 `awslabs.aws-serverless-mcp-server` < 0.2.5，CVSS v4.0 8.4。公告 12-21 发布 **[略早于窗口]**，12-24 更新计入本期；截至 12-23 日报道未见在野利用。应升级到 0.2.5，并复查已部署栈中异常 IAM 角色；不能立刻升级则先去掉 `--allow-write`。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-237-aws/ | 📅 2026-12-24

- Ivanti ITSM Cloud：集成凭据库被访问，关联租户出现应用身份登录
  - 🌟 亮点总结: 事件起始于 12-17，全量商业云环境于 12-21 起暂停，均属 **[历史参考]**。12-23 简报仍在跟踪。Ivanti 称攻击自动化、滥用合法功能，并点名 AI 工具 ARTEX，目前不认为是 0-day。被访问的是客户交给 ITSM 的集成凭据。微软将相关活动标为 Storm-3429：用应用机密访问 Microsoft Graph、搜邮箱并试图持久化，而不是交互式用户登录。处置重点是轮换共享到 ITSM 的机密、审查 Entra 应用登录，而不是等待 CVE。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://secureresearch.com/briefings/2026-12-23.html | 📅 2026-12-23

**📚 最值得读的 Writeup / 公开报告**
- Zuksh：10 天 10 个有效漏洞，YesWeHack 私人项目榜第 2
  - 📝 技术摘要: 作者称在一个已运行约 3 年的私人项目上，用人工测试加 AI 辅助连续交出 10 个有效漏洞。检索摘要未展开具体利用链，此处不转述未核对的漏洞细节。金额未披露。与下方猎人帖为同一事件，互动不重复计入峰值。 | 👍 142 | 🔄 7 | 👀 未披露
  - 🔗 链接: https://zuksh.medium.com/10-valid-bugs-in-10-days-how-manual-hacking-ai-cracked-a-3-year-old-program-f220c386c187 | 📅 2026-12-24

- Wiz：AI 时代事件响应请求量
  - 📝 技术摘要: 近 3 周每周 IR 请求约为先前基线的 4.5 倍，其中大量来自一次大规模利用事件 NemesIIS；剔除后仍认为受影响组织在增加。公开事件库同比约 3.2 倍。作者明确说现在还不能把这解释成长期新常态，公开讨论增加也不等于成功入侵同步增加。与云相关的含义是：入口仍以暴露密钥和已知界面为主，响应容量会先于完美检测被打满。 | 👍 128 | 🔄 36 | 👀 未披露
  - 🔗 链接: https://www.wiz.io/blog/ai-cyber-incident-trends-data | 📅 2026-12-23

- AdalFlow 供应链分析（StepSecurity）
  - 📝 技术摘要: 恶意版本只出现在 PyPI，不在源码仓库。加载器在 import 时启动，二阶段藏在攻击者包的项目描述中，以便只允许访问 pypi.org 的网络仍能取回载荷。卸载不能清掉持久化。处置是封禁 1.1.5–1.1.13 及两个配套包、清镜像与锁文件、按已 import 主机做密钥轮换。与云安全条目中的转述帖不是同一条互动。 | 👍 10 | 🔄 5 | 👀 未披露
  - 🔗 链接: https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack | 📅 2026-12-24

- Oh SnApigee!（Tenable）
  - 📝 技术摘要: 多段「看起来权限很小」的问题叠成跨租户读取：沙箱边界、服务代理权限、共享生产组件上的 confused deputy。影响评估后来被上调并补了赏金。修复在 Google 侧，无需客户热补丁。文章指出 2026 年相当比例的 GCP 公告与 Apigee 有关，适合做网关身份路径复查。互动与云安全条目中的官方帖为同一来源，不重复计入峰值。 | 👍 2 | 🔄 0 | 👀 未披露
  - 🔗 链接: https://www.tenable.com/blog/oh-snapigee-how-a-vulnerability-chain-left-customer-data-exposed-in-google-clouds-api-gateway | 📅 2026-12-23

- Debian anacron 供应链后门（CVE-2026-159651）
  - 📝 技术摘要: Google 审计 Debian 包时发现，恶意提交伪装成缺陷修复，约一年前进入 unstable/testing 的 anacron 2.3-46 至 2.3-53：本地用户可让特定载荷以 root 运行，且不进正常作业日志。Debian stable（含 Debian 13 的 2.3-43）与 Ubuntu LTS 未携带；Ubuntu 26.10、Kali rolling、Debian testing 曾受影响。Debian 安全团队 12-24 上传 2.3-53.1 回滚该改动。CVSS 7.0。未见在野利用报告。不要扩散公开哈希或触发细节。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/ | 📅 2026-12-25

**🔥 社区热议的技术话题或新手法**
- PaperCut NG/MF 假日零日，补丁要到 12 月 28 日
  - 💬 讨论核心: 本期已核实互动最高的帖，对应开头热度峰值。厂商 12-24 预警：面向互联网的 NG/MF 正遭定向利用，链条被描述为复杂的 AI 生成多步攻击；CVE 与细节随补丁公布。26.0.8 与 25.0.15 定于 12-28 23:00 UTC。已装 12-10 更新的 26.0.7 / 25.0.14 仍然受影响；24 及更早不计划 backport。Anthropic 安全研究实验室用 Claude 在实验环境复现并按协调披露提交，这与攻击者侧是否使用模型是两件事。补丁前建议切断公网（含反向代理）并按公告做妥协排查。Hive、Pocket、Mobility Print、Print Deploy 不受影响。 | 👍 239 | 🔄 55 | 👀 未披露
  - 🔗 代表性推文: https://x.com/TheHackersNews/status/2136173117496287604 | 📅 2026-12-24

- AI 相关公开攻击计数 vs 整体 IR 放量
  - 💬 讨论核心: Daniel Miessler 称其跟踪的「使用了 AI 的攻击」2026 年至今 234 起，2025 全年 80 起，并转发 Wiz 的 4.5 倍 IR 与 3.2 倍公开事件。社区讨论点是：Agent 攻击很吵（短时间多条检测），优势在关联 K8s、CI、IdP 与云审计，而不是单条告警。 | 👍 56 | 🔄 6 | 👀 未披露
  - 🔗 代表性推文: https://x.com/DanielMiessler/status/2135848876070641783 | 📅 2026-12-23

- 本地「无审查」Agent：外部 RSS 与日历即可触发命令
  - 💬 讨论核心: Tom's Hardware 报道与 PewDiePie 相关的 Odysseus Agent 存在严重 prompt injection：RSS 标题和日历邀请可导致执行恶意命令，且尚无稳定补丁。评论焦点是把 shell 交给会读取不可信外部内容的 Agent。 | 👍 32 | 🔄 5 | 👀 未披露
  - 🔗 代表性推文: https://x.com/tomshardware/status/2135766633830588808 | 📅 2026-12-23

- 编码 Agent：同一注入，委托式指令才容易落地
  - 💬 讨论核心: 12-23 讨论的论文保持注入文本不变，只改用户任务说法。在 36 个真实仓库上，「把测试跑过 / 解决该 issue」一类委托指令命中 171/286，点名具体修复则仅 9/285。防御讨论集中在缩小任务范围，并禁止顺带改支付目标、出网、密钥和权限。 | 👍 6 | 🔄 1 | 👀 未披露
  - 🔗 代表性推文: https://x.com/chevonphillip/status/2135753823196938381 | 📅 2026-12-23

- DeepMind 安全监督：跨会话注入，以及「近 3 倍」被拆开
  - 💬 讨论核心: 官方博客为 12-21 **[历史参考]**。12-23 的独立核对指出：相对已有防护，Gray Swan 上 Gemini 3.8 Flash 的攻击成功率约从 0.999% 降到 0.445%，约 2.2 倍，不是相对已有防护的近 3 倍；近 3 倍对比的是无防护基线。混合监督相对纯 LLM 监控约 4 倍。论文写明跨会话攻击仍可达无防护成功率的约 80%，因为会话结束会清状态。内部一周约 3000 万次动作里，约 65.5% 由规则直接裁决。社区结论偏向：限制不可信内容能碰到的工具，并在会话结束后仍跟踪数据来源。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://www.techtimes.com/articles/332911/20261223/google-paper-shows-prompt-injection-defense-gains-22x-short-announced-nearly-3x.htm | 📅 2026-12-23

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Judge.me（HackerOne）上调赏金
  - 📝 更新点: 12-24 Critical 上限 $3,000→$6,000，High $1,250→$2,500，Medium $500→$1,000，Low $250→$500。来源为索引站，窗口内未见带互动的官方公告帖。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=7 | 📅 2026-12-24

- OnRe（Immunefi）页面于 12-23 更新
  - 📝 更新点: 项目页 Last Updated 为 2026-12-23。智能合约 Critical 仍为最高 $100,000、最低 $50,000（按受影响资金 10% 封顶）。具体上调幅度在来源摘要中被截断，不臆测差额。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://immunefi.com/bug-bounty/onre/information/ | 📅 2026-12-23

- ZPZcoin SC DualDefense Audit（HackenProof）新公开项目
  - 📝 更新点: 索引站记录 12-23 上线。赏金上限来源未给出，标未披露。未见可对应的平台官方上线原文。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?dir=new&since=7 | 📅 2026-12-23

**📢 平台动态 & 政策变化**
- 微软 MSRC：两份已确认 Important 报告被标 Not Complete，赏金降至原 Complete 档的 10%（$40,000→$4,000）。作者支持提高 AI 垃圾报告门槛，但认为未说明未满足的公开条款。 | MSRC | 👍 90 | 🔄 5 | 👀 未披露
  - 🔗 来源: https://x.com/samthewhitehat/status/2135797127598997697 | 📅 2026-12-23

- CISA 假期期限叠在一起：ServiceNow CVE-2026-138442 联邦修复与取证截止 12-25（KEV 列入日 12-22 为 **[历史参考]**）；Apple MobileBackup（CVE-2026-145459）联邦期限同为 12-25。12-23 新增 Quantum CatDV（CVE-2026-156441 缺失认证可建管理员、CVE-2026-156442 SQL 注入）与 Six Apart Movable Type（CVE-2026-125615 未授权命令执行、CVE-2026-144980），联邦期限 12-26。CatDV 在补丁前已被用于创建管理员账号。 | CISA | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.sweat-digital.com/2026-12-24-cyber-security-topics/ | 📅 2026-12-24

- PaperCut 预告 NG/MF 面向公网实例正遭多漏洞组合攻击，修复版 26.0.8 与 25.0.15 定于 12-28 23:00 UTC。高互动讨论见社区热议，本条不重复计入该帖赞数。 | PaperCut | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://hol.org/blog/papercut-ng-mf-targeted-exploitation-zero-day | 📅 2026-12-24

- Intigriti BugQuest2026 最后一周转到 LLM：12-25 讨论明文过滤挡不住混淆后的同一意图，前几日覆盖直接/间接 Prompt Injection。属平台教学活动，不是范围或奖金政策变更。可操作结论仍是对工具调用做权限与审批，不要把正则当边界。 | Intigriti | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2136509887215440086 | 📅 2026-12-25

**🏆 猎人里程碑 / 大额奖励**
- Zuksh：YesWeHack 私人项目 10 天 10 个有效漏洞，榜单第 2
  - 🌟 中文概述: 窗口内点赞最高的猎人帖。金额未披露，故不列入赏金榜。帖文强调老项目仍可用人工加 AI 挖到连续有效洞。与 Writeup 中的 Medium 长文为同一事件。 | 👍 142 | 🔄 7 | 👀 未披露
  - 🔗 链接: https://x.com/mdp_sec/status/2136196788935876692 | 📅 2026-12-24

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 新加坡 NHG Health：CRM/互联网调查应用在 8–9 月被未授权访问三次，12-22 才发现，12-24 公布。约 110 万人的姓名、联系方式、NRIC、年龄和慢病管理代码可能被访问。卫生部长称尚无篡改、下载或勒赎证据，并推测是用 AI 工具打互联网暴露面的机会主义攻击。精确入口仍在查，其中提到 session key 被滥用。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.reuters.com/legal/litigation/singapore-healthcare-group-targeted-suspected-ai-hack-over-1-million-residents-2026-12-24/ | 📅 2026-12-24

- KFC Japan：外部云分析服务被未授权抽取，调查范围最大约 1,745 万会员
  - 🌟 要点: 公司公告称 12-18 外部云型数据分析服务遭未授权访问，12-19 发现异常抽取，公开说明见于 12-23。范围是调查中的会员库规模，不是已确认泄露人数。可能涉及会员号、姓名、电话、生日、部分邮箱、预付卡号与 PIN，以及部分积分会员 ID。公司称不保存信用卡号与登录密码，也不会通过电话、短信或邮件索要 PIN。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.kfc.co.jp/notices/5fVyQ8CSOOJSgO4T7r2qVP | 📅 2026-12-23

- Naver Cloud 公共部门 NKS 遭异常访问，部分管理员邮箱与电话泄露
  - 🌟 要点: 12-23 Naver Cloud 在面向公共机构的托管 Kubernetes（NKS）发现外部异常访问，已向个保委与 KISA 报告。公司称影响限于部分客户的 NKS 管理员账号（邮箱、电话），机构业务最终用户未受影响；已切断外部访问、作废管理员认证，并停用已签发的临时 STS 密钥。入侵路径与规模仍在调查。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.digitaltoday.co.kr/en/view/143997/naver-cloud-public-agency-service-hack-emergency-security-measures | 📅 2026-12-25

- anacron 谣言需要降温：不是「所有 Debian/Ubuntu 已被后门一年」。受影响的是 testing/unstable、Ubuntu 26.10 和 Kali rolling 上的特定修订；stable 与 Ubuntu LTS 不在范围内。升级到已回滚的 2.3-53.1 即可。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor | 📅 2026-12-25
