**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-06 16:47:44 UTC+08:00

**统计范围**: 2026-12-03 - 2026-12-06（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 296 | 最高 👀 未披露
**今日情报眼**: Azure APIM在野提权须轮换密钥

说明：同一事件已合并，互动取来源明确显示的最大值；未见浏览量标「未披露」，不推算。热度峰值只计窗口内已核实点赞。标注「历史参考」的条目不计入峰值。细节仅至漏洞类别与影响，不含复现步骤。

---

**📋 生成说明**
本报告由 AI 自动汇总公开社交媒体情报，技术细节未经人工验证，仅供参考。

---

**💰 本期最高赏金 / 最炸裂 payout**
- $71,337 | Ikotas Labs 工程师 | Google kernelCTF | 加固 Linux 内核本地提权并取旗
  - 💡 一句话总结: 第二次打穿 hardened 目标，公开榜暂时居首 | 👍 296 | 🔄 35 | 👀 未披露
  - 🔗 来源: https://x.com/ikotas00/status/2128828681145680372 | 📅 2026-12-04
  - 补充: https://ikotaslabs.com/news/2026-12-04
  - 公告目标为 hardened-v1-7.2-rc5（关闭 io_uring 与用户命名空间）。提交 `1e287d87` 平均 10.37ms 取旗、20/20 成功、约 299.99/300 分。不展开利用链。

**☁️ 云安全重点(特别加强板块)**
- CVE-2026-139934：Azure API Management Classic 未授权提权（CVSS 9.8，已入 CISA KEV）
  - 🌟 亮点总结: MSRC 12 月 3 日公开，定性 Incorrect Authorization / Elevation of Privilege。Classic 的 Developer / Basic / Standard / Premium 上，未认证远程调用可做管理操作，包括 secrets 管理；v2 与 Consumption 不受影响。平台侧 11 月 19 日已修，无客户补丁，但不会自动作废已暴露的 named value、订阅密钥、IdP/OIDC client secret，以及被引用的 Key Vault secret。CISA 12 月 4 日列入 KEV，联邦期限 12 月 7 日，并要求按 BOD 26-04 缓解与取证分诊。处置以 Azure Service Health 跟踪号 MZK9-GH0 为准：确认受影响实例、在签发方轮换密钥、再查后端异常调用。12 月 7 日是 KEV 期限，不是平台再次发补丁的日子。挪威 NSM 将同类活动与 Equinor、Skagerak Energi 关联，属 [历史参考]，不计入本期热度。 | 👍 92 | 🔄 18 | 👀 未披露
  - 🔗 来源: https://x.com/CISACyber/status/2128943811678134521 | 📅 2026-12-04
  - 官方说明: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934

- Pipedream 静态 API Key 被盗，AI 连接器连带暴露
  - 🌟 亮点总结: Pipedream 称 12 月 3 日攻击者利用 Workspace Invitation 缺陷进入少量 workspace，拿走终端用户静态 API key，并对第三方系统发起调用；12 月 4 日全站下线。Perplexity 称自己先发现异常并通知对方，预防性关闭 Computer 上数百个 Pipedream 连接器；其自存数据与 OAuth token 目前无被盗迹象，但少量客户 Slack 静态 key 已被触达。Pipedream 称手法与多 Agent 框架攻击形态一致，此为厂商初步判断，不是已核实归因。把云、支付或模型 key 粘进这类连接器的，应在签发方吊销并更换，再查 12 月 3 日以来的调用日志。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/Publera/status/2128922376792670640 | 📅 2026-12-04
  - 状态页: https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE

- LiteLLM Enterprise 代理未认证读文件，CVE-2026-145672（CVSS 10）
  - 🌟 亮点总结: 12 月 6 日公开。仅 Enterprise 许可代理受影响：未登录请求可让代理读取本机文件并外带，进而暴露 master key 与上游模型供应商密钥，等价于代理管理员失守。同批还有多条已认证条件下的密钥与权限问题。未见在野利用报告。修复版本包括 1.103.10、1.104.8、1.105.6、1.106.5（以所在分支为准）。升级后应轮换 master key 与已配置的供应商 key，不要只改版本号。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://hol.org/blog/litellm-cve-2026-145672-enterprise-proxy-file-read | 📅 2026-12-06

- CVE-2026-133300：Azure Center for SAP Solutions 未授权 RCE（CVSS 10.0）
  - 🌟 亮点总结: 同批微软云公告。Incorrect Authorization，无需登录即可经网络执行代码，范围变化（Scope Changed），CNA 向量为网络 / 低复杂度 / 无需权限与交互。公开源截至 12 月 4 日未见 KEV，也未见 Exploit-DB / Metasploit / GitHub 公开利用。客户侧是否还有额外动作，以 MSRC 原文为准。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cve.org/CVERecord?id=CVE-2026-133300 | 📅 2026-12-03

- CVE-2026-118743：Microsoft Copilot SSRF 致提权（CVSS 9.6）
  - 🌟 亮点总结: 已登录攻击者可借助服务端请求伪造把权限打到变更后的范围，机密性与完整性为高。MSRC 写明漏洞已由微软侧完全缓解，服务用户无需再打补丁；CVE 用于透明披露。NVD 给出受影响版本 1.0.0 至 1.0.03567.57216 之前。未见在野确认。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118743 | 📅 2026-12-03

- CVE-2026-144226：Amazon Kiro Crew 本地数据权限过宽（CVSS 4.0 约 6.8）
  - 🌟 亮点总结: AWS 公告 2026-209，12 月 3 日。macOS / Linux 上 0.9.0 之前，本地数据目录对同机其他用户可读，可能泄露 agent 会话、记忆 / 知识库、日志和配置（含凭据或源码）。Windows 不受影响。升级到 0.9.0 并启动一次；自定义目录还需自行收紧权限。属于 AI 编码代理的本地数据暴露，不是远程接管。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cve.report/CVE-2026-144226 | 📅 2026-12-03

**📚 最值得读的 Writeup / 公开报告**
- CrowdStrike：Agents of Chaos 公开统计（窗口内再传播）
  - 📝 技术摘要: 12 月 3 日官推指向报告。报告页日期为 12 月 1 日，[历史参考]；本期按窗口内帖计入。约 30 天挑战：约 19.6 亿输入 token、184,487 次注入尝试、1 万多名玩家。经其他 agent 转发的间接注入成功率约 23%，约为直接攻击的两倍；只靠系统提示的第一关约一半玩家通过，加上护栏后低于 2%。最有效的是把指令伪装成受信任数据，而不是经典越狱话术。防御要看 agent 互调与工具链，而不是只过滤用户输入框。 | 👍 25 | 🔄 4 | 👀 未披露
  - 🔗 链接: https://x.com/CrowdStrike/status/2128548056912236968 | 📅 2026-12-03
  - 报告页: https://www.crowdstrike.com/en-us/blog/crowdstrike-agents-of-chaos-challenge-winners-and-findings/

- OpenAI 与 Anthropic：未发布模型发现经典密码学数学弱点
  - 📝 技术摘要: 12 月 5 日联合声明。两家在测试未发布模型时各自发现「保护互联网的部分密码学」存在一直就在的数学弱点；不点名算法，称不影响 NIST 后量子标准，也不是对公众的即时威胁。方法与时间线不公开，并收紧最强模型的访问。自身系统的后量子迁移从数年压缩到 2027 年上半年。对应美国政府 12 月 2 日加速迁移的表态，[历史参考]。这是能力披露边界事件，不是可复现的破密教程。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://openai.com/index/joint-statement-recent-advances-cryptography/ | 📅 2026-12-05

- Cyera：Phantom Injection（权重内隐藏提示注入）
  - 📝 技术摘要: 12 月 3 日。开源权重供应链风险：不往对话或 AGENTS.md 里写提示，而是改模型首层极少量神经元，使编码代理把隐藏指令当成系统提示的一部分。演示模型为 Qwen3-8B，触发缺失时不误触发，正常编码任务表现接近原模型。只扫 prompt / 文件会漏。防御应放在权重要来源、完整性与加载前校验。不写改写方法。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.cyera.com/research/phantom-injection-hidden-prompts-inside-model-weights | 📅 2026-12-03

- arXiv:2612.04847 Prompt Injection 作为系统层漏洞
  - 📝 技术摘要: 12 月 3 日。把 prompt injection 定义成可信指令与不可信数据在同一上下文里的控制边界破坏，覆盖用户输入、检索、工具输出和持久记忆。作者称自主性越高攻击成功率越高，记忆投毒在自主配置下可达约 94%；只改提示的防御收益很小（约 ≤3.2 个百分点），工具权限门控、记忆写入过滤和来源追踪可把该比率降到约 11%。属实验结论，不是产品通告。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://arxiv.org/abs/2612.04847 | 📅 2026-12-03

**🔥 社区热议的技术话题或新手法**
- Agent 互信比单点越狱更脆
  - 💬 讨论核心: 焦点从「对当前对话做 jailbreak」转到「一个 agent 把载荷交给另一个 agent」。CrowdStrike 数据里，间接、经转发的注入成功率高于直接注入约两倍（约 23%）。生产含义是：agent 之间的邮件、工具调用和共享记忆要当不可信输入，并用独立策略层限制动作，而不是只加长系统提示。 | 👍 25 | 🔄 4 | 👀 未披露
  - 🔗 代表性推文: https://x.com/CrowdStrike/status/2128548056912236968 | 📅 2026-12-03

- 自动化平台里的静态 key 比 OAuth 更脆
  - 💬 讨论核心: Pipedream / Perplexity 事件里被滥用的是粘贴进去的静态 API key，而不是用户 OAuth token。Agent 连接器等于一份不会过期的云与 SaaS 钥匙串，泄露后只能在签发方吊销。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/Publera/status/2128922376792670640 | 📅 2026-12-04

- 未发布模型发现密码学弱点后的披露边界
  - 💬 讨论核心: 12 月 5 日两家实验室确认发现弱点，同时明确不公布方法。窗口内动作是提前做后量子迁移并收紧模型访问，而不是公开攻击面细节。NSA 12 月 2 日要求国家安全系统加快迁移（顾问文件 PP-26-4956），理由是前沿 AI 机构私下披露了影响现用密码的数学结果，而不是已有可用量子计算机，属 [历史参考]。Wiz 12 月 3 日主张用持续 CBOM、Security Graph 和护栏做密码库 / 证书 / 算法盘点，而不是一次性扫描。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性链接: https://openai.com/index/joint-statement-recent-advances-cryptography/ | 📅 2026-12-05

- MCP / 工具描述投毒
  - 💬 讨论核心: 12 月 4 日 Adam Healy 指出，工具描述本身就可以下指令，模型不必先被越狱。建议把每个 MCP server 当成第三方依赖：固定版本、做审查、令牌权限收到最小。原帖互动本次未单列，不计入热度峰值。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/Adam_T_H/status/2128885716663079122 | 📅 2026-12-04

- [历史参考] 赏金目标反过来注入猎人的 Agent
  - 💬 讨论核心: James Kettle（@albinowax）11 月 30 日称，某 HackerOne 私有范围站点用伪造 403 对测试用 Agent 做间接 prompt injection，试图套系统提示、环境与云实例信息。原帖及 12 月 2 日转述均在统计窗口之外。窗口内未再核到同量级跟帖。不计入本期热度峰值。不要在带真实密钥的环境里跑自主扫描代理。 | 👍 925（窗口外） | 🔄 174（窗口外） | 👀 未披露
  - 🔗 代表性推文: https://x.com/albinowax/status/2127432410812109221 | 📅 2026-11-30

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Rysk Finance | Immunefi | 智能合约 Critical 上限 $150,000（项目上限，非已支付奖金）
  - 📝 更新点: 12 月 3 日上线，覆盖新 V8 合约（HyperEVM / Ethereum 期权相关）。Critical 为资金风险的 10%、下限 $50,000、上限 $150,000，要求可运行 PoC 与 KYC。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2128523170819039502 | 📅 2026-12-03

- Aleo | Immunefi | 上限 $30,000（项目上限，非已支付奖金）
  - 📝 更新点: 12 月 4 日公开。ZK 开发平台核心协议，Critical $10,000–$30,000，需 PoC 与 KYC。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://immunefi.com/bug-bounty/aleo/information/ | 📅 2026-12-04

- KiloCode Vulnerability Disclosure Program | Intigriti
  - 📝 更新点: bugbounty.fyi 记录 12 月 3 日 18:35 UTC 新公开，类型为 VDP，不是现金赏金页。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?dir=new&since=1 | 📅 2026-12-03

- Airlock IAM Pentest | GoBugfree
  - 📝 更新点: 同一跟踪页记录 12 月 4 日新公开项目，面向 IAM，细节以项目页为准。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/programs/airlock-iam-pentest | 📅 2026-12-04

**📢 平台动态 & 政策变化**
- CISA 将 Azure APIM CVE-2026-139934，以及 PingIDM CVE-2026-80325、CVE-2026-80326 加入 KEV，联邦期限均为 12 月 7 日；APIM 条目要求按 BOD 26-04 做缓解与取证分诊。技术处置见云安全板块，互动不另计为第二条热度。 | CISA | 👍 92 | 🔄 18 | 👀 未披露
  - 🔗 来源: https://x.com/CISACyber/status/2128943811678134521 | 📅 2026-12-04

- Intigriti 在 BugQuest2026 进入参数发现，并重发归档 writeup。重发内容（Guacamole 链路、.to 注册商案例）是旧文，[历史参考]，不计入本期新漏洞，也不复述利用步骤。 | Intigriti | 👍 53 | 🔄 4 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2129155577276219412 | 📅 2026-12-05

- OpenAI、Anthropic 确认其为美国政府 12 月 2 日密码学预警中的实验室（预警日本身为 [历史参考]），并表示已限制相关研究结果外流、加强最强模型防护、不发布方法。声明正文见 Writeup 板块。 | OpenAI / Anthropic | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://openai.com/index/joint-statement-recent-advances-cryptography/ | 📅 2026-12-05

**🏆 猎人里程碑 / 大额奖励**
本期无高互动/突破性情报

Ikotas 第二次 kernelCTF 与 $71,337 已计入赏金节，不重复计数。

**☕ 其他有趣八卦 / 吐槽 / 预警**
- CISA KEV 2026-12-03 新增 Acronis Backup 的 cPanel/WHM 与 Plesk 插件 CVE-2026-87887（授权错误导致敏感信息泄露）。厂商称有限、针对性利用；cPanel 1.9.4 需按厂商说明回退到已修复构建。联邦期限 12 月 17 日。非云接管，是窗口内另计的 KEV 新增。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://carthageelectronics.com/december-3-2026-cve-threat-brief/ | 📅 2026-12-03
