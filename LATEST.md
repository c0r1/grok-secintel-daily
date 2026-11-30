**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-11-30 17:47:26 UTC+08:00

**统计范围**: 2026-11-27 - 2026-11-30（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 1579 | 最高 👀 未披露
**今日情报眼**: 美军云平台遭入侵报道刷屏

---

**📋 生成说明**
本报告由公开社交媒体与公开披露情报去重合并，技术细节未经人工验证，仅供参考。互动数仅保留来源明确给出的数值，缺失标“未披露”，不推算。浏览量均未披露。标注“历史参考”的条目不计入本期热度峰值。利用步骤与 PoC 不予收录。

---

**💰 本期最高赏金 / 最炸裂 payout**
本期无高互动/突破性情报

**☁️ 云安全重点(特别加强板块)**
- 美军 Cloud One 遭入侵（媒体报道，官方完整确认口径未核实）
  - 🌟 亮点总结: Reuters 于 2026-11-27 援引知情人士称，美国空军旗舰云平台 Cloud One 在近期升级中被发现遭入侵，迁移与应用更新受影响，并有消息称已请 Cyber Command 评估。一名消息源称攻击者经某软件漏洞触及控制面，但漏洞编号、入侵者身份和是否窃取数据均未公开。空军方面未在该报道中确认细节。同事件多帖已合并；主链接取点赞更高且链接完整的推文。 | 👍 1579 | 🔄 227 | 👀 未披露
  - 🔗 来源: https://x.com/IntCyberDigest/status/2126308560271282348 | 📅 2026-11-27
  - 同事件补充: Reuters 原帖核实 👍 916 | 🔄 403；status ID 未完整返回，不作为主链接。报道页: https://www.reuters.com/world/hackers-breach-us-air-force-flagship-cloud-one-computing-platform-2026-11-27/

- Azure API Management Classic 密钥暴露后续处置与狩猎
  - 🌟 亮点总结: 缺陷本身于 11 月 18-19 日被发现（早于本窗口）。窗口内 CTI 指出：Microsoft 已封堵 Classic 层（Developer/Basic/Standard/Premium）管理面缺陷，未授权方可能已读取 named values、IdP/OIDC client secrets 等；修复不自动吊销已泄露凭据。挪威 NSM 关联能源企业受影响案例。建议假设密钥已失窃，并按“源端新建→更新网关→测试→吊销旧凭据”轮换。v2 与 Consumption 不受影响。Classic 未做网络加固或密钥未外置 Key Vault 时风险最高。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/douglasmun/status/2126567850483798068 | 📅 2026-11-28

- OpenShift cluster-ingress-operator RBAC 过宽（CVE-2026-136125）
  - 🌟 亮点总结: 启用 GatewayAPIWithoutOLM 时，ingress-operator 相关 ClusterRole 授予 escalate/bind，以及对 secrets、ServiceAccount、命名空间与 RBAC 的过宽权限。攻击者若已取得该高权限服务账号令牌，可进一步提升至接近 cluster-admin。前提是先控制该控制面身份，本身不提供外部未授权入口。Red Hat 评为 Important，CVSS 8.7，并改为最小权限。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cve.org/CVERecord?id=CVE-2026-136125 | 📅 2026-11-30

- Agentic 框架暴露面与 CyberStrikeAI 开源版下线
  - 🌟 亮点总结: 11 月 27 日报道称，Shadowserver 于 11 月 23 日统计约 4200 台互联网暴露的 AI 攻击框架实例（较前日上升），约 87% 为 ARTEX、6% 为 CyberStrikeAI。ThreatBook 因恶意活动于 11 月 26-27 日下线 CyberStrikeAI 开源版（曾超 7000 stars），企业版保留。相关研究称相关操作以机器速度做 IAM/EKS/凭据收割，住宅代理池使 IP 封锁失效；社区判断代理主要压缩现有手法时间，而非发明新 TTP。云上长生命周期凭据与过度授权仍是主要杠杆。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.infosecurity-magazine.com/news/cyberstrikeai-shut-down-threatbook/ | 📅 2026-11-27

- [历史参考] AWS Kiro Web 命令注入（CVE-2026-136267，公告 2026-11-25）
  - 🌟 亮点总结: 云托管 AI IDE 在特定模型（DeepSeek v3.2、GLM-5、MiniMax M2.x、Qwen3-coder-next）下，对内容中的工具调用标记净化不足，可能导致订阅者托管开发环境内命令执行。影响区间为 2026-05-18 至 2026-10-30；AWS 已于 2026-10-30 完成服务端修复，客户无需操作。公告日早于本窗口，不计入本期热度峰值。 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-202-aws/ | 📅 2026-11-25

**📚 最值得读的 Writeup / 公开报告**
- @bountywriteups 窗口内 Writeup 聚合帖
  - 📝 技术摘要: 窗口内汇总多篇公开技术文章链接（含访问控制、认证与 AI 相关标题）。具体漏洞是否为本窗口新披露未能逐条核实，不将历史赏金案例计为本期新情报。 | 👍 27 | 🔄 2 | 👀 未披露
  - 🔗 链接: https://x.com/bountywriteups/status/2126254748106121692 | 📅 2026-11-27

- Ghost in the Gateway：Azure API Management Classic 密钥窃取 CTI
  - 📝 技术摘要: 与上方 Azure 条目为同一事件的长文。梳理网关持有的 named values 与身份密钥、可能入口、为何服务端修复不撤销已取凭据，以及 APIM 所有者应轮换与狩猎的下游路径。 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 链接: https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Gateway-Azure_API_Management_Classic_secret_theft_v1.0.html | 📅 2026-11-28

**🔥 社区热议的技术话题或新手法**
- Cacti guest 面 RCE 讨论（4HTTP2ROOT / 4HTTP2SHELL）
  - 💬 讨论核心: 公开报道称 Cacti 1.2.31 在启用 guest 账户时存在可导致远程命令执行的问题，PoC 已出现，随后有补丁提交讨论。非云原生组件，窗口内有安全媒体转发。此处只保留弱点类别，不转载利用细节。 | 👍 37 | 🔄 11 | 👀 未披露
  - 🔗 代表性推文: https://x.com/BleepinComputer/status/2126784081820299556 | 📅 2026-11-27

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Lido Lend（Immunefi）
  - 📝 更新点: 2026-11-27 公开上线，合约 Critical 最高约 200 万美元（按风险资金比例），同时覆盖 Web。无 KYC 支付说明见项目页。社交互动未披露。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://immunefi.com/bug-bounty/lido-lend/information/ | 📅 2026-11-27

- 多平台范围与项目微调（Intigriti / Immunefi / Bugcrowd 等）
  - 📝 更新点: 窗口内可见 Partena Professional 等新公开项目、XOXNO 新增 Critical 档、AXIS OS 等范围增减；整体以增量范围为主，无单一超高关注新项目。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-11-30

**📢 平台动态 & 政策变化**
- HackerOne 累计赏金突破 5.5 亿美元
  - 窗口内公开宣布平台累计赏金突破 5.5 亿美元。 | 👍 177 | 🔄 7 | 👀 未披露
  - 🔗 来源: https://x.com/Hacker0x01/status/2126315208087843090 | 📅 2026-11-27

**🏆 猎人里程碑 / 大额奖励**
本期无高互动/突破性情报

**☕ 其他有趣八卦 / 吐槽 / 预警**
- CISA 将 3 个在野利用漏洞列入 KEV
  - 2026-11-27，CISA 称有在野利用证据，将 CVE-2026-120705（GeoServer XML Injection）、CVE-2026-129243（GeoServer Incorrect Authorization）、CVE-2026-136716（Drupal Core 异常条件检查缺陷）加入 KEV，并建议按风险优先修复。社交互动未核到，不计入本期热度峰值。此处只保留漏洞名称与影响类别。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog | 📅 2026-11-27
