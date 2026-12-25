**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-25 15:37:35 UTC+08:00

**统计范围**: 2026-12-22 - 2026-12-25（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 137（已核实，@localcost） | 最高 👀 未披露
**今日情报眼**: 未授权沙箱逃逸今日必须修复

---

**📋 生成说明**
本报告由多份公开来源草稿合并、去重、排序而成。技术细节未经人工复现，仅供防御参考。摘要只写影响、根因类别与修复方向，不展开可复现步骤或 PoC。互动数只取原帖或页面直接给出的数值，各稿冲突时取已核实最大值；看不到的标「未披露」，不推算。早于本窗口的背景仅标注「历史参考」，不计入热度峰值。窗口内未核到 👍≥500 或 👀≥50,000 的帖文。

---

**💰 本期最高赏金 / 最炸裂 payout**
- $49,988 | MajorExcitement | Immunefi | 区块链代码层未授权铸造或销毁用户资金
  - 💡 一句话总结: 其第 11 个 Immunefi Critical，全时排名第 9 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2136130292725559598 | 📅 2026-12-24
- $49,988 | nishimura | Immunefi | Web 应用可改写用户已连接钱包发出的交易
  - 💡 一句话总结: 90 天榜第 13，累计 15 个已支付漏洞、约 $132K | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/0xDGraM/status/2136057864938737897 | 📅 2026-12-22

**☁️ 云安全重点(特别加强板块)**
- GCP Apigee：常规代理部署权限可串成组织接管与跨租户数据读取
  - 🌟 亮点总结: Tenable 于 12 月 23 日公开一条已修复链：仅有常规 API Proxy 部署权限的账号，有机会逃出运行时沙箱、接管受害 Apigee 组织，并经共享生产基础设施读取其他 GCP 客户数据。跨租户一步记为 CVE-2026-12879（厂商侧中危）。沙箱逃逸曾由 AI agent 再次发现，但是重复提交。Google 已在后端修复，公告称客户无需自行打补丁。防御重点是收紧高危部署权限、摸清 service agent 隐式权限。 | 👍 2 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://www.tenable.com/blog/oh-snapigee-how-a-vulnerability-chain-left-customer-data-exposed-in-google-clouds-api-gateway ；推文 https://x.com/TenableSecurity/status/2135767392206643637 | 📅 2026-12-23
- ServiceNow AI Platform 未授权沙箱逃逸（CVE-2026-138442）已进 CISA KEV
  - 🌟 亮点总结: 不安全反射导致脚本沙箱可被未登录远程攻击者绕过并在实例上执行代码。厂商 CVSS v4.0 为 9.3，NVD CVSS v3.1 为 10.0。厂商称修复前已有有限在野利用；托管实例已更新，自建与合作伙伴托管须按 Yokohama / Zurich / Australia / Brazil 对应修复版本升级，并做取证分诊。CISA 于 12 月 22 日列入 KEV，联邦机构截止日期为 12 月 25 日（BOD 26-04）。无公开临时绕过方案。同日列入的还有 Apple CVE-2026-145459。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cisa.gov/news-events/alerts/2026/12/22/cisa-adds-two-known-exploited-vulnerabilities-catalog | 📅 2026-12-22
- Node.js 26 JSON.parse 内存破坏影响 Google Cloud 运行时（CVE-2026-143945）
  - 🌟 亮点总结: 12 月 22 日前后厂商与云公告集中提醒。V8 JSON 解析器 use-after-free，未授权远程输入即可导致进程崩溃，并已确认特定条件下可执行代码。CVSS 9.8。仅 Node.js 26（至 26.15.0）及部分 27 alpha 受影响，22/24 不受影响。Google Cloud 覆盖 App Engine、Cloud Run、Cloud Functions 等；标准环境部分自动更新，自建镜像与浮动 tag（如 `node:latest`）需重建并重启。修复版本为 26.15.1 及以上。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/ | 📅 2026-12-22
- pymilvus 3.0.6：官方发布流水线被用来投递云与 AI 工具凭证窃取代码
  - 🌟 亮点总结: 12 月 22 日约 07:24 UTC，Milvus 官方 Python SDK（周下载约 80 万、月下载约 330 万）的 CI 账号把 3.0.6 推上 PyPI（另有 TestPyPI 的 3.1.0rc122）。import 即试图收集 AWS、Azure、Kubernetes、Git、Vault 以及 Claude / Codex / Gemini 等本地凭证。包约半小时内下架。根因是发布账号可直推 master 并触发 Trusted Publishing，不是拼写抢注。官方 12 月 24 日称外传逻辑在发送前出错，目前未发现成功传出数据；装过上述版本应升到 3.0.7、清包并轮换可能接触过的云与 AI 凭证。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://milvus.io/blog/pymilvus-3-0-6-security-advisory.md | 📅 2026-12-22（公告更新 2026-12-24）
- Storm-3429 滥用 Ivanti ITSM 云中的 Entra 集成密钥
  - 🌟 亮点总结: 微软 12 月 22 日披露，攻击者取得客户存放在 Ivanti ITSM Cloud 的应用凭据后，以服务主体、无用户登录、无 MFA 进入客户 Entra 租户，经 Microsoft Graph 侦察并检索邮箱。部分租户被添加新的 client secret 与证书（观察到的到期时间可到 2027–2028）；只轮换被盗的那一把不能清掉持久化。有 Azure 权限时还尝试列举存储密钥、AKS 管理凭据与 Key Vault。Ivanti 已全球暂停 ITSM Cloud。应全租户审计应用凭据与新增 secret/证书，并在签发方撤销。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/ | 📅 2026-12-22
- Amazon Deep Java Library：不可信模型包可在加载进程中执行代码（CVE-2026-158040）
  - 🌟 亮点总结: AWS 12 月 22 日公告。DJL 0.7.0 至 0.39.0 之前，加载带预编译 class/JAR 的模型包时会初始化这些类，能投递模型包的人可能在加载进程权限下执行代码。修复版本为 ai.djl:api 0.39.0；此后默认不再加载包内类，只应对可信模型打开 `DJL_LOAD_BUNDLED_CLASSES`。这是 AI 供应链打进云上推理进程的入口。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-238-aws/ | 📅 2026-12-22
- Dicker Data：微软 CSP 合作伙伴环境被打穿，客户租户可能留下独立后门
  - 🌟 亮点总结: 入侵发生在 12 月 19–20 日【历史参考】。12 月 22–23 日范围上修为 53 家合作伙伴下的 62 个租户被瞄准，其中若干已被访问。攻击者用被盗凭据登录，并以 Entra Temporary Access Pass 绕过已启用的 MFA，再借委托管理权限建管理员、重置密码。公司称暂无数据被盗证据，但合作伙伴侧清理不能自动清掉租户里新建的管理员或应用注册。受影响租户应核对 12 月 19 日之后的管理员变更、应用注册和密码重置；Entra 免费日志滚动较快。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://blog.jayakrishnancp.com/post/dicker-data-csp-temporary-access-passes-57-tenancies | 📅 2026-12-23

**📚 最值得读的 Writeup / 公开报告**
- Zuksh：10 天、10 个有效漏洞（YesWeHack 私有项目）
  - 📝 技术摘要: 作者称在一个已运营约三年的私有项目上，用人工测试加 AI 辅助复现，10 天拿到 10 个有效问题并排到榜第 2。公开导读提到的类别包括 OAuth 同意流中的存储型 XSS、OAuth scope 过授，以及跨租户导出的授权失败。私有目标名未披露，此处不复述请求级步骤。 | 👍 111 | 🔄 6 | 👀 未披露
  - 🔗 链接: https://zuksh.medium.com/10-valid-bugs-in-10-days-how-manual-hacking-ai-cracked-a-3-year-old-program-f220c386c187 | 📅 2026-12-24
- Tenable《Oh SnApigee!》
  - 📝 技术摘要: 见云安全 Apigee 条。价值在于「单项权限看起来平常，串起来变成跨租户数据面」，而不是单点配置错误。Google 称后端已修完，客户侧无补丁动作。 | 👍 2 | 🔄 0 | 👀 未披露
  - 🔗 链接: https://www.tenable.com/blog/oh-snapigee-how-a-vulnerability-chain-left-customer-data-exposed-in-google-clouds-api-gateway | 📅 2026-12-23
- Wiz：AI 时代安全事件速度
  - 📝 技术摘要: 12 月 23 日短文。近三周每周 IR 请求约为此前的 4.5 倍（剔除更早的大规模利用后仍上升）；公开事件库同比约 3.2 倍；Hacker News 讨论相对 2024 年月均约 4.7 倍（统计截至 2026 年 11 月）。作者限制：尚不能判定是新常态；公开讨论增加不等于真实入侵增加，也可能是检测与披露变好。建议收缩攻击面，并用 AI 做防御侧检测。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.wiz.io/blog/ai-cyber-incident-trends-data （引用帖 https://x.com/anton_chuvakin/status/2135820137798451426 ） | 📅 2026-12-23
- Socket / JFrog：pymilvus 供应链分析
  - 📝 技术摘要: 见云安全 pymilvus 条。多份独立分析一致指向官方仓库 CI 身份写入恶意初始化代码，而非仿冒包名。JFrog 指出实现缺陷可能导致外传未实际发出，这降低了「已成功收割」的确定性，但不降低轮换与清包的必要性。适合当作「CI 机器人 + 无审批发布」案例，而不是利用教程。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://research.jfrog.com/post/pymilvus-pypi-compromise | 📅 2026-12-22
- Prompt Injection 2026：致命三要素仍未从架构上消失
  - 📝 技术摘要: 12 月 24 日综述重申 lethal trifecta：私有数据、不可信内容、对外通信三者同时具备时，间接 prompt injection 会变成数据外带，而不是聊天越狱。OWASP 仍把 prompt injection 放在 LLM 应用风险首位。实用控制是拆开这三项能力、把额度与外发做成代码侧策略，而不是指望系统提示词。文中部分案例早于本窗口，只作背景，不计入本期热度。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://dev.to/sarahvarghese/prompt-injection-in-2026-the-lethal-trifecta-and-the-rule-of-two-every-llm-developer-should-know-2d7a | 📅 2026-12-24

**🔥 社区热议的技术话题或新手法**
- 间接 Prompt Injection 进入赏金教育主线
  - 💬 讨论核心: Intigriti BugQuest2026 第 22–23 天把直接注入与藏在发票等内容里的间接注入分开讲，强调模型分不清系统指令与外部文本。属平台科普，不是新 0day。为本期热议中已核实赞数最高的帖。 | 👍 14 | 🔄 3 | 👀 未披露
  - 🔗 代表性推文: https://x.com/intigriti/status/2135423545765249457 | 📅 2026-12-22
- 只轮换一把被盗密钥不够
  - 💬 讨论核心: Cloud Security Alliance 简报强调 Storm-3429 会自建凭据，必须全租户排查；并重复「删除不等于吊销，要在签发方撤销」。与微软博文一致。详见云安全 Storm-3429 条。 | 👍 1 | 🔄 2 | 👀 未披露
  - 🔗 代表性推文: https://x.com/cloudsa/status/2135760071510700500 | 📅 2026-12-23
- AI 代理把报错当成下一步操作手册，入口转向非生产环境
  - 💬 讨论核心: Cloudflare 12 月 22 日称 REACT 事件响应来电较 12 月 1 日上升约 3000%（一家厂商队列，团队本身较新，不是全球攻击总量）。定性更值得看：能读报错再改请求的代理框架，优先打缺少生产级 WAF、监控和身份门禁的开发、测试、QA 与 PR 预览地址。Wiz 同期给出 IR 请求约 4.5 倍、公开事件约 3.2 倍，并保留「可见性上升」这一反方解释。共识是先做非生产资产清单和同等阻断策略。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/anton_chuvakin/status/2135820137798451426 | 📅 2026-12-23
- 模型包与官方 SDK 成为云凭证入口
  - 💬 讨论核心: DJL 与 pymilvus 同一周落地，说明攻击者不再只偷 IAM key，而是投毒「会被云上进程 import / load 的官方组件」，目标同时覆盖云、Kubernetes 与多种 AI 编码工具本地配置。讨论重点应放在发布身份、制品签名和加载不可信模型的默认策略。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://github.com/deepjavalibrary/djl/security/advisories/GHSA-22vv-96cp-pw5j | 📅 2026-12-22
- 代理读到的内容变成云控制面写操作
  - 💬 讨论核心: AWS Serverless MCP Server（CVE-2026-155803）。安全公告首发于 12 月 21 日【历史参考】，12 月 24 日仍有更新。0.2.5 之前，在 README 推荐的 `--allow-write` 下，代理读到的不可信内容可影响生成的部署模板，进而在账户中创建 IAM 角色或改动对外网站的 CloudFront Function。CVSS 4.0 为 8.4。升级到 0.2.5；升级不会回滚已部署资源，需复查相关 CloudFormation 栈。暂不能升级则去掉写权限启动。AWS 称未披露在野利用。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://aws.amazon.com/security/security-bulletins/2026-237-aws/ | 📅 2026-12-24

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- SUN Protocol | CertiK | 最高 $50,000
  - 📝 更新点: 12 月 22 日新公开项目，严重级别标为 Critical；公开页面未完整列出资产范围，测试前需自行核对政策 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/programs/sun-protocol | 📅 2026-12-22
- SKIN.CLUB | Bugcrowd | 最高 $3,000
  - 📝 更新点: 12 月 22 日上线；12 月 24 日扩大范围，加入 `*.skin.club`、认证相关通配域以及 Steam 交易集成。Critical 约 $1,500–$3,000，提供 full safe harbour | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/programs/skin-club-managed-public-bug-bounty-engagement | 📅 2026-12-24
- Judge.me | HackerOne | Critical 上限 $3,000 调至 $6,000
  - 📝 更新点: 12 月 24 日公开涨赏。原帖赞数为 0，不计入热度峰值，仅作范围变化备忘 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/BugBountyFYI/status/2136114744146711022 | 📅 2026-12-24

**📢 平台动态 & 政策变化**
- CISA 将 ServiceNow AI Platform CVE-2026-138442 与 Apple iOS/iPadOS CVE-2026-145459 加入 KEV，联邦机构修复截止 2026-12-25，并要求按 BOD 26-04 做风险优先修复与取证分诊 | CISA | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cisa.gov/news-events/alerts/2026/12/22/cisa-adds-two-known-exploited-vulnerabilities-catalog | 📅 2026-12-22
- CISA 12 月 23 日再向 KEV 增加 4 个在野利用漏洞：Movable Type 命令注入 CVE-2026-125615（CVSS 9.8）与信息差异 CVE-2026-144980，以及 Quantum CatDV 缺失认证 CVE-2026-156441、SQL 注入 CVE-2026-156442。联邦期限为 12 月 26 日 | CISA | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog | 📅 2026-12-23
- Immunefi 在窗口内连续公布两笔 $49,988 的 Critical 支付，分别对应资金铸造/销毁与钱包交易篡改；未见新的平台规则变更文本 | Immunefi | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2136130292725559598 | 📅 2026-12-24

**🏆 猎人里程碑 / 大额奖励**
- @localcost：不到 24 小时内 2 个 RCE、2 个 XSS、1 个 SSRF 被接收并支付
  - 🌟 中文概述: 与 @matty69v 一起公布，金额未写。为本期已核实最高赞，即热度峰值对应事件 | 👍 137 | 🔄 2 | 👀 未披露
  - 🔗 链接: https://x.com/localcost/status/2136130674486829473 | 📅 2026-12-24
- @z0ksh_：YesWeHack 私有项目 10 天 10 个有效漏洞，榜上第 2
  - 🌟 中文概述: 长文在 Medium；帖文收藏 55。技术类别见 Writeup 首条，此处不复述步骤 | 👍 111 | 🔄 6 | 👀 未披露
  - 🔗 链接: https://zuksh.medium.com/10-valid-bugs-in-10-days-how-manual-hacking-ai-cracked-a-3-year-old-program-f220c386c187 | 📅 2026-12-24
- MajorExcitement：Immunefi 全时第 9，自 2023 年起第 11 个 Critical（18 个漏洞、7 个项目）
  - 🌟 中文概述: 单笔 $49,988，问题类型是未授权铸造或销毁 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://x.com/immunefi/status/2136130292725559598 | 📅 2026-12-24
- nishimura：Immunefi 90 天榜第 13，15 个已支付漏洞、约 $132K
  - 🌟 中文概述: 本笔 $49,988 来自可篡改已连接钱包交易的 Web 缺陷 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://x.com/0xDGraM/status/2136057864938737897 | 📅 2026-12-22

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 自建 ServiceNow 若还停在 Yokohama / Zurich / Australia / Brazil 的受影响补丁级，CISA 联邦截止日为 12 月 25 日。托管实例厂商称已修，自建与合作伙伴托管不会自动跟上，并应按 KEV 做修复前取证分诊 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/ | 📅 2026-12-23
- Bloomberg 12 月 22 日：AI 相关入侵把多家应急厂商打满。Palo Alto 应急团队每天接到 50 通以上与 AI 工具有关的求助电话，LevelBlue 自 9 月初日请求约增至五倍。这是行业负荷信号，不是某个 CVE | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.bloomberg.com/news/features/2026-12-22/ai-cyberattacks-are-overwhelming-the-world-s-cyber-defense-firms | 📅 2026-12-22
- 富士胶片商业创新云认证基础设施遭未授权访问。异常约始于 12 月 18 日【历史参考】；12 月 23–24 日更新称可能涉及认证令牌 15,761 条、客户端密钥 684 条、身份联邦配置 354 条及少量客户邮箱。公司称尚未确认信息被公开或滥用。12 月 24 日 08:00 JST 起部分服务恢复，并计划 2027 年 2 月起强制 MFA。集成方应轮换对接密钥与令牌 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.fujifilm.com/fb/en/news/14943 | 📅 2026-12-24
- CloudSEK 被勒索团伙 WhiteArmor 声称窃取约 18GB 内部数据（含口令、客户记录与学院邮箱）。报道写明未经独立核实，且发生在 CloudSEK 刚发布针对该团伙的研究之后。当作未证实声称，不要当作业已确认的泄露清单 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://ciso.economictimes.indiatimes.com/news/cybercrime-fraud/cloudsek-cyberattack-claims-highlight-five-security-lessons-for-enterprise-cisos/137017753 | 📅 2026-12-24

未进入峰值的说明：整合后已核实赞数最高为 @localcost 的 137，其次为 Zuksh 的 111。没有任何一条同时核到 👍≥500 或 👀≥50,000。浏览量均未在原帖直接显示。OtterSec / Zcash 约 $975,000、Wiz ZeroDay.Cloud 奖金（含 12 月 14 日奖项）和早于 2026-12-22 的集群接管公告，按窗口规则不计入本期。
