**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-29 16:14:14 UTC+08:00

**统计范围**: 2026-12-26 - 2026-12-29（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 589 | 最高 👀 未披露
**今日情报眼**: Halo2Shell公开后即遭利用

---

**📋 生成说明**
本报告由多份公开来源汇总稿合并去重，技术细节未经人工验证，仅供防御参考。互动数只采用原稿明确给出的数值并取最大值，缺失标「未披露」，不推算；浏览量均未披露。不收录可直接复现的利用步骤或 PoC。窗口外背景仅标「历史参考」，不计入本期热度峰值。未达高互动、但属于窗口内 Critical / 在野利用 / 云凭证事件的条目仍收录。

---

**💰 本期最高赏金 / 最炸裂 payout**
本期无高互动/突破性情报。

窗口内无新披露且互动达标的单笔高额 payout。GitHub 年度累计，以及单笔 $100,000（Wiz，CVE-2026-3854，2026-03-04）均为 [历史参考]，不计入本期热度峰值。

**☁️ 云安全重点(特别加强板块)**
- AI Agent 沙箱经 IMDSv2 hop limit 泄露节点角色，并打到 Entra 应用密钥（Exaforce）
  - 🌟 亮点总结: 2026-12-26 公开的真实入侵中，攻击者用弱口令进入可执行代码的 AI Agent 沙箱。gVisor 只隔离进程，未隔离云元数据。IMDSv2 已开启，但 hop limit 为 2，Pod 仍能取得节点角色临时凭证，随后读取 SSM Parameter Store 与 Secrets Manager，并用 Entra 应用密钥登录（无用户密码、无 MFA）。四个租户出现六次节点角色会话被盗；其中一个应用对 1000+ 邮箱做了 3211 次日历读取。防御重点：元数据 hop limit 设为 1、沙箱拒绝 169.254.169.254、节点角色不可读应用密钥，新启动模板不得把 hop limit 带回 2。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.exaforce.com/threat-intelligence/ai-agent-sandbox-imds-credential-theft-entra | 📅 2026-12-26

- Ansible Galaxy 下线：导入工人可读库，含用户 GitHub OAuth 令牌
  - 🌟 亮点总结: galaxy.ansible.com 自 2026-12-26 起下线。社区于 12 月 28 日确认安全事件：导入流程中执行的代码能够读取数据库，范围包括用户 GitHub OAuth 令牌。凭证已轮换、会话作废；截至相关简报，尚未发现被篡改的 collection。属供应链/凭证面事件，使用 Galaxy 令牌的 CI 应视为可能泄露并轮换。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://tlpclear.fr/ | 📅 2026-12-29

- AhnLab：暴露面失陷后窃取云凭证，再用合法 CSP API 侦察与外带
  - 🌟 亮点总结: 2026-12-29 案例显示，攻击者从对外服务拿到执行权限（可见 webshell）后，读取主机上的长期密钥或实例 IAM 临时凭证（AWS 场景涉及 IMDS），随后只用 GetCallerIdentity、列桶/角色/实例、改策略与 AssumeRole 等正常 API 完成侦察与外带，不一定再投恶意软件。报告把「确认使用 AI」限制为有工具日志或 prompt 等直接证据，间接特征只能称怀疑。同期韩媒称某 MS Web 漏洞披露后一周 webshell 投放上升，并集中搜寻云与生成式 AI 密钥。处置重点是暴露面收敛、IMDSv2、清点长期 Access Key、最小权限，并用 CloudTrail 异常（异地使用角色凭证、连续列举、AccessDenied 激增）检测。 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/DFIR_Radar/status/2137731090022645889 | 📅 2026-12-29

- 攻击者已在打暴露的 MCP Server（AWS 蜜罐观察）
  - 🌟 亮点总结: 2026-12-28 Stacklok 对 AWS 蜜罐的复盘：一类是向诱饵 MCP 写入带隐藏指令的工具描述（tool poisoning）；另一类是攻击方 Agent 连上伪装成可取云凭证的 MCP 后，在数百毫秒内调用凭证工具并继续做账户枚举。说明 MCP 已从「提示词风险」变成可被主动扫描和利用的云入口。控制措施是默认不把 MCP 暴露到网络、工具描述与安装包做供应链检查、凭证不进入 Agent 可调用工具。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://stacklok.com/blog/attackers-are-already-targeting-mcp-servers-what-awss-honeypots-caught | 📅 2026-12-28

- Elastic：AWS 入侵基础设施追溯到 CyberStrikeAI 等攻击框架主机
  - 🌟 亮点总结: 2026-12-28 公开的基础设施分析，把一次 AWS EC2 user-data 枚举关联到香港三台主机，其上部署了 CyberStrikeAI、ARTEX、PentAGI 等开源攻击/Agent 框架。横幅与证书只能证明控制台可达，不能单凭时序认定是哪一个控制台发起了 API 调用。防御价值是把 CloudTrail 里极短时间的批量 API，与对外 AI 攻击框架主机画像结合起来狩猎，而不是只看单条高危 API。不作为可复现攻击步骤。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.elastic.co/security-labs/threat-command/cyberstrikeai-aws-intrusion-infrastructure | 📅 2026-12-28

- CAPZ / AzureClusterIdentity：多租户管理集群可跨命名空间借用 Azure 身份
  - 🌟 亮点总结: 原始 GHSA 为 2026-12-18 [历史参考]，窗口内 12 月 26 日仍有复盘。CVE-2026-150035 与 CVE-2026-153060 被标 CVSS 9.9：低权限租户在自有命名空间创建 Cluster API 对象，即可引用其他命名空间的 Azure 身份并读取复制出的服务主体机密，或借该身份操作其可达订阅。另有 certPath 任意文件读取（CVE-2026-153059，约 9.6）。修复版本为 1.26.3 / 1.27.2 / 1.28.2（部分来源亦提到 1.29.0）。只影响允许多租户在管理集群创建 CAPZ 对象的环境；未见在野利用报道。不计入本期热度峰值。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://shattered.io/capz-azureclusteridentity-four-flaws-two-cvss-9-9-dec-26/ | 📅 2026-12-26

**📚 最值得读的 Writeup / 公开报告**
- Halo2Shell：HaloPSA 未授权链到管理员与 SYSTEM，公开后即有探测
  - 📝 技术摘要: Sean Bales（@seankbales）于 2026-12-27 约 20:35 UTC 公开 Halo2Shell（MSP 常用 PSA）。公开描述为未登录即可取得管理员级 API 能力，部分 Windows 自托管配置可执行到 SYSTEM；自评约 9.8，演示版本 2.250.112。Halo 于 22:37 UTC 将全部托管实例下线，12 月 28 日 06:25 UTC 恢复并称托管侧日志未见攻破。修复构建为 Stable **2.250.115**、Beta **2.264.9**。Huntress 自 12 月 28 日约 08:47 UTC 起看到针对未修补自托管的有限利用（至少 1 家，在代码执行前遏制）。后续记录给出 CVE-2026-160777（认证绕过，CVSS 9.8）与 CVE-2026-160778（授权缺失）。自托管（含 UAT）应先下线再升级，并排查未知 API 应用与异常管理员口令重置；一台 PSA 失陷可能带出下游客户的 RMM 与 Microsoft 365 凭据。此处不展开利用链。 | 👍 333 | 🔄 61 | 👀 未披露
  - 🔗 链接: https://x.com/seankbales/status/2137292767231451394 | 📅 2026-12-27

- PaperCut NG/MF：互联网暴露服务器遭针对性攻击后发布 7 个补丁
  - 📝 技术摘要: 公告日期 2026-12-29。26.0.8 与 25.0.15 修复 7 个问题。厂商称少量面向公网的服务器遭攻击，攻击最多串联 4 个缺陷在 Application Server 上执行代码。两条 9.2：CVE-2026-160619（MF 设备集成反序列化，需能向敏感位置写入文件）与 CVE-2026-160620（用户名归一化导致权限抬升）。24 及更早分支无修复。升级不会清除已入侵主机，需另行排查。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ | 📅 2026-12-29

- SonicWall SMA 1000：管理 API 认证绕过进入 CISA KEV
  - 📝 技术摘要: CVE-2026-152654，CVSS 9.8。12.4.x 管理控制台 REST API 可被未认证远程读取配置并修改安全相关设置；若 SSH 可达，存在接管操作系统的可能。受影响型号含 6210、7210、8200v，修复构建 **12.4.3-04052**；12.5.x 与 SMA 100 系列不受此问题影响。CISA 于 12 月 28 日列入 KEV，联邦机构期限 **12 月 31 日**。补丁前应在上游防火墙限制管理口（TCP 8443）与 SSH，不要只靠设备自身访问控制。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.sonicwall.com/support/notices/product-notice-sma-1000-series-12-4-3-firmware-affected-by-vulnerability/kA1VN000002vTyb0AE | 📅 2026-12-28

- fetch-mcp：重定向到字面 IP 绕过 SSRF 检查，模型不该能自己关开关
  - 📝 技术摘要: @yawlabs/fetch-mcp 0.3.0 至 0.7.1 之前（CVE-2026-159632），SSRF 防护检查了首个 URL，但对重定向到字面 IP 的一跳跳过校验。结合 Prompt Injection，Agent 抓取工具可能访问回环、内网或云元数据并回传结果。修复版 0.7.1 取消了「模型自己打开 allow_private_hosts」的能力，开关必须由运维环境变量控制。CVE 记录在窗口前公开 [历史参考]，窗口内（12 月 27–28 日）仍有分析。影响面是安装该 MCP 且能出网的 Agent，不是单点大面积接管。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.magellansec.com/blog/limit-what-your-agent-can-reach | 📅 2026-12-27

- ByteDance UI-TARS MCP：CVE-2026-81735（CVSS 10.0）在野利用，npm 仍是有问题的包
  - 📝 技术摘要: Pluto 于 2026-12-28 披露，UI-TARS 随附的 MCP 命令/文件服务在 HTTP 模式下缺少认证，网络可达即可在启动用户权限下执行命令或访问文件。VulnCheck 已将其列入已知利用（目录更新时间为 2026-12-26）。GitHub 源码侧曾改回仅本机监听，但截至 12 月 28 日 npm 上的相关包仍未带上该修复，且仓库已归档，因此「装 @latest」不能视为已修复。另有 DNS rebinding，即使只监听本机也可能被同网页面打到。防御：清点是否以 HTTP 模式对外监听、改为 stdio 或隔离、不要依赖版本号判断已修补、把相关 npm 包从可访问网络的环境移除。 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 链接: https://pluto.security/blog/cvss-10-in-bytedance/ | 📅 2026-12-28

**🔥 社区热议的技术话题或新手法**
- AI 辅助把漏洞提交量打高，但质量并没有同步
  - 💬 讨论核心: 本期已核实最高赞。GitHub 官方 2026-12-26 帖：截至 2026-11-30 提交超过 4,100，约为 2025 全年两倍（约 +119%），赏金 $967,280；增量部分被归因于 AI 辅助研究，同时要求研究者自行验证并证明真实影响，项目重心转向 VIP。评论直接质疑有多少报告是 AI 写成、过不了分诊。这是「量增、质未同步」的信号，不是窗口内新的单笔天价漏洞。全年金额本体早于本窗口的回顾数据，传播帖在窗口内。 | 👍 589 | 🔄 53 | 👀 未披露
  - 🔗 代表性推文: https://x.com/github/status/2136927535631900793 | 📅 2026-12-26

- Halo2Shell 公开即利用，MSP 平台再次整平台下线
  - 💬 讨论核心: 社区焦点不是赏金，而是无认证、有公开材料、托管全量下线数小时、自托管仍暴露。帖下有人质疑未先通知厂商。事件把「公开即武器化」再次摆到 MSP 供应链上：一台自托管 PSA 失陷，可能带出下游客户的 RMM 与身份令牌。防御共识是自托管先断网再补丁，并排查异常管理员 API 应用。 | 👍 333 | 🔄 61 | 👀 未披露
  - 🔗 代表性推文: https://x.com/seankbales/status/2137292767231451394 | 📅 2026-12-27

- Prompt 不是授权边界，工具参数必须在服务端校验
  - 💬 讨论核心: Intigriti 窗口内题目把一个「只能操作本客户订单」的支持 Agent 拆开：系统提示要求守界，但真正的缺口在工具是否信任模型生成的对象 ID。社区共识仍是默认只读凭证、写操作拆工具、服务端白名单校验，出站邮件和破坏性写操作要人工确认。 | 👍 20 | 🔄 0 | 👀 未披露
  - 🔗 代表性推文: https://x.com/intigriti/status/2136872230084575247 | 📅 2026-12-26

- Agent Skill 安装前扫描（SkillSpector）
  - 💬 讨论核心: NVIDIA SkillSpector 被用来在安装 Claude Code / Codex / Gemini CLI 的 Skill、压缩包和 MCP 定义之前，检查 prompt injection、凭证外带、命令执行和 MCP 工具投毒。第三方页面在 12 月 28–29 日给出约 3.1 万 star 的仓库热度，但对应推文赞与浏览未能核对，故不计入峰值。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://github.com/NVIDIA/skillspector | 📅 2026-12-28

- Agent 间接 Prompt Injection 仍无完整修复
  - 💬 讨论核心: 12 月 29 日综述强调风险不在传统漏洞编号，而在模型把网页、邮件、工单里的不可信文本当成指令，再调用已授权工具外带数据。公开测试仍显示过滤和更强模型只能降低成功率，不能降到零。防御落点是收紧工具权限、隔离不可信内容、敏感动作要人工确认。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://community.nasscom.in/communities/ai/how-prompt-injection-turns-ai-agents-own-tools-against-your-data | 📅 2026-12-29

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Gladia 自建项目新增赏金档
  - 📝 更新点: 12 月 28 日新增档位，Critical 最高 $2,000，High $1,000，Medium $250，Low $50。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=1 | 📅 2026-12-28

- Amartha（PT. Amartha Mikro Fintek）新增印尼盾档位
  - 📝 更新点: 12 月 26 日新增 Medium / High / Critical，Critical 最高 IDR 3,000,000。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=1 | 📅 2026-12-26

**📢 平台动态 & 政策变化**
- GitHub 重申 VIP 优先，并要求 AI 辅助报告必须自行验证影响；公共项目更看信号质量，而不是提交数量。公共项目 Critical 封顶 $10,000，VIP 邀请制 Critical 为 $30,000 起。结构调整来自更早博客 [历史参考]，本条只记 12 月 26 日窗口内传播。 | GitHub | 👍 589 | 🔄 53 | 👀 未披露
  - 🔗 来源: https://x.com/github/status/2136927535631900793 | 📅 2026-12-26

- Intigriti 月刊 Bug Bytes 更新，集中在预认证 RCE、CDN 功能做成大范围 XSS、AirDrop 链与 CSP 绕过等公开技术向内容，不是范围或赏金表变更。12 月 28 日另有 BugQuest 报告写作教程，同属内容运营。 | Intigriti | 👍 62 | 🔄 2 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2136932326324007257 | 📅 2026-12-26

- Aikido 在 Intigriti 上调 Critical 上限，从 €3,000 到 €8,000；High 从 €500 到 €750。范围仍很小（公开追踪为 1 个资产）。 | Intigriti | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/BugBountyFYI/status/2137162943502389719 | 📅 2026-12-27

**🏆 猎人里程碑 / 大额奖励**
- GitHub Security Bug Bounty 满 12 年：提交翻倍，赏金超过 2025 全年
  - 🌟 中文概述: 对应本期热度峰值帖。截至 2026-11-30 已支付 $967,280，高于 2025 全年 $756,278；2016 年以来经 HackerOne 累计超过 $720 万。提交超过 4,100，上涨约 119%，官方明确提到 AI 辅助研究。计划内历史最高单笔仍是 2026-03-04 授予 Wiz 的 $100,000（git push 处理管道 RCE，CVE-2026-3854），属 [历史参考]，不是这 4 天的新赏金，不计入本期峰值。 | 👍 589 | 🔄 53 | 👀 未披露
  - 🔗 链接: https://x.com/github/status/2136927535631900793 | 📅 2026-12-26

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 预警：Halo 托管侧已恢复，不代表自托管安全。未修补自托管（含测试/UAT）在公开后已有有限利用；MSP 平台一旦失陷，下游客户的身份与 RMM 凭据会成为下一跳。优先离线、升级到 Stable 2.250.115 或 Beta 2.264.9，并查管理员 API 应用。 | 👍 124 | 🔄 23 | 👀 未披露
  - 🔗 来源: https://4sysops.com/archives/halopsa-self-hosted-servers-hit-by-active-halo2shell-zero-day-attacks/ | 📅 2026-12-29

- 预览环境与默认主机名继续被当成生产边界的旁路。Cloud Security Alliance 转述 Cloudflare 案例：攻击方没有打穿生产，而是枚举 PR 预览地址并找到缺少同等防护的默认平台主机名。仅作云上暴露面提醒。 | 👍 2 | 🔄 2 | 👀 未披露
  - 🔗 来源: https://x.com/cloudsa/status/2137217197068243191 | 📅 2026-12-27

- 预警：UI-TARS 相关 MCP 包已有在野利用，GitHub 上的修复没有同步到 npm，归档仓库仍会被 `@latest` 装到有问题的版本。开发机若曾用 HTTP 模式启动，应按失陷排查，而不是只升级版本号。 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html | 📅 2026-12-29

- 预警：PaperCut 写明只升级不能证明没被打过。24 及更早没有补丁，暴露在公网的实例应隔离后再评估迁移。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/ | 📅 2026-12-29

- 预警：SMA 1000 管理口若仍对公网开放，KEV 期限就是 12 月 31 日；先断 8443/22 再补丁，并做取证，不要只升级。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://nvd.nist.gov/vuln/detail/CVE-2026-152654 | 📅 2026-12-28
