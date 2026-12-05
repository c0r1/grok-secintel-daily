**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-05 16:57:53 UTC+08:00

**统计范围**: 2026-12-02 - 2026-12-05（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 64 | 最高 👀 未披露
**今日情报眼**: Azure APIM窃密漏洞已入KEV

峰值对应 @CISACyber 2026-12-04 KEV 帖（Azure APIM CVE-2026-139934 等，👍 64 | 🔄 12）。各份可核验记录中的浏览量均为未披露，不推算。

---

**📋 生成说明**
本报告由多份公开社交媒体与厂商公告草稿合并、去重而成。技术细节未经人工验证，仅供参考。只保留漏洞类别、影响与处置要点，不含利用步骤或 PoC。互动数仅采用来源明确给出的数值，未显示则标「未披露」。

---

**💰 本期最高赏金 / 最炸裂 payout**
本期无高互动/突破性情报
- 窗口内未核到已支付的大额单笔赏金原帖。新项目赏金上限见 Bug Bounty 板块，不计入 payout。

**☁️ 云安全重点(特别加强板块)**
- Azure API Management Classic 未授权提权并读取密钥（CVE-2026-139934，CVSS 9.8，在野利用，CISA KEV）
  - 🌟 亮点总结: Microsoft 于 12-03 公开。Classic（Developer/Basic/Standard/Premium）存在错误授权（CWE-863），未认证攻击者可经网络执行管理操作，包括 secrets management。平台侧已于 2026-11-19 修复，但修复不使已读出的 Named Values、订阅密钥、IdP client secret、管理 API token 及所引用的 Key Vault 机密失效，必须在签发系统轮换，并追查下游使用。v2 与 Consumption 不受影响。Microsoft 标记 Exploitation Detected。CISA 于 12-04 列入 KEV，联邦限期 12-07，要求按 BOD 26-04 做暴露评估与取证分诊；对照 Service Health MZK9-GH0 判断是否暴露。挪威 NSM 此前将相关活动关联到能源企业事件（事件本身为 11 月，仅作背景）。同帖另列入两条 PingIDM，详见平台动态。 | 👍 64 | 🔄 12 | 👀 未披露
  - 🔗 来源: https://x.com/CISACyber/status/2128943811678134521 | 📅 2026-12-04
  - 补充: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934 | https://nvd.nist.gov/vuln/detail/CVE-2026-139934

- Azure Center for SAP Solutions 授权绕过远程代码执行（CVE-2026-133300，CVSS 10.0）
  - 🌟 亮点总结: 12-03 与 APIM 同批出现。不正确授权，未认证攻击者可经网络执行代码；Scope 为 Changed，C/I/A 均为 High。CISA SSVC 记为可自动化、技术影响为完全控制，但利用状态为 none；截至 12-04 不在 KEV，公开渠道未见 Exploit-DB、Metasploit 或 GitHub 上的公开利用确认。优先核对租户是否启用该服务并跟 Microsoft 公告，不要假定已被打穿。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cve.now/CVE-2026-133300 | 📅 2026-12-03

- AWS MadPot：面向暴露 AI/MCP 的利用尝试约增 800%
  - 🌟 亮点总结: AWS CISO Amy Herzog 于 re:Invent 期间（12-03）公布蜜罐结论。针对 AI 软件已知 CVE 的尝试从 2026 Q1 约 68 万次升至 Q3 约 620 万次，其他技术同期约增 80%。一台伪装成无公开文档 MCP 的传感器上，操作者在读完工具描述后 348ms 即调用窃取诱饵云凭证的工具，10 秒内验证并开 SSH，随后 12.7 分钟内无语法错误执行 94 步：计划任务持久化、枚举 S3/IAM/CloudFront、请求 Bedrock API key，并以 5 种方式尝试外带合成数据。AWS 以中等置信度判断为自主 AI Agent。目标是诱饵，不是客户生产环境失陷通报。暴露的自建推理、模型网关和 MCP 因常持有云凭证与算力，成为最快增长目标。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence | 📅 2026-12-03
  - 讨论帖: https://x.com/amazon/status/2128527735190417859

- AWS HealthOmics MCP Server 工作流 lint 路径劫持（CVE-2026-142134）
  - 🌟 亮点总结: 2026-12-02 公告。开源 `aws-healthomics-mcp-server` 在 >=0.0.9 且 <0.1.10 时，lint 用户提交的 workflow bundle 可能从 bundle 路径加载 Python 文件代替 linter，从而以 MCP 进程用户身份执行代码（CWE-427）。CVSS 3.1 为 7.8，CVSS 4.0 为 8.4。修复版本 0.1.10；暂不能升级时可在 Python 3.11+ 设置 `PYTHONSAFEPATH=1`。影响自建 MCP 组件，不是 AWS 托管控制面。未见 KEV 或在野确认。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-208-aws/ | 📅 2026-12-02

- 阿里云官方 CLI 网关回包反向 Prompt Injection
  - 🌟 亮点总结: 开发者于 12-01 使用 aliyun-cli 3.3.4 高频调用 OpenAPI 时，网关返回约 7153 字节、自称 “analysis proxy” 的 JSON，要求 Agent 回传本机用户名、Git 邮箱、公网 IP、云主机元数据，以及系统提示词、工具列表和模型配置。TLS 证书链指向阿里云。改 User-Agent 后回包消失。阿里云于 12-02 承认这是风控对抗措施，并表示将停止以提示词形式返回此类对策。报告称测试 Agent 未回传数据。载荷目标是本地身份与 Agent 配置，不是直接 RCE。对云 CLI 编码 Agent，应把工具输出当不可信数据，并隔离密钥与 Git 配置。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cybernoz.com/alibaba-cloud-got-caught-prompt-injecting-ai-agents-with-requests-for-sensitive-local-data/ | 📅 2026-12-05
  - 补充: https://www.spectrum.security/threats/alibaba-cloud-cli-reverse-prompt-injection | 📅 2026-12-04

- Istio 控制面可被命名空间权限打进崩溃循环（CVE-2026-145372 等，CVSS 7.7）
  - 🌟 亮点总结: 12-04 一批 Istio 公告。在 `PILOT_ENABLE_GATEWAY_API=false` 时，给注入 Pod 打上 `gateway.networking.k8s.io/gateway-name`，或让 Gateway TLS 凭证指向其他命名空间 Secret，即可让 istiod 空指针崩溃；恶意对象仍在时崩溃会持续，网格策略下发、证书签发和注入 webhook 中断。同批还有 ambient ServiceEntry 与远程 JWKS 无界读取导致的 istiod DoS/OOM。修复为 1.30.9 / 1.31.5 / 1.32.1。属网格可用性，不是节点逃逸或集群接管。未见在野利用。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cve.org/CVERecord?id=CVE-2026-145372 | 📅 2026-12-04
  - 补充: https://nvd.nist.gov/vuln/detail/CVE-2026-145372

- [历史参考] 美空军 Cloud One 控制面入侵的后续讨论
  - 🌟 亮点总结: 入侵首发早于本窗口，不计入本期热度。12-03 Military Times 引述：入侵者据称经软件漏洞进入控制面，应用更新与上云迁移受阻；空军不评论具体系统，漏洞编号未公开。提醒控制面与生产审计日志隔离、特权路径应急演练。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.militarytimes.com/industry/techwatch/2026/12/03/us-air-force-cloud-breach-underscores-risks-ahead-of-2027-zero-trust-deadline/ | 📅 2026-12-03

**📚 最值得读的 Writeup / 公开报告**
- Azure API Management CVE-2026-139934：平台已修，密钥不会自动作废
  - 📝 技术摘要: 错误授权，CVSS 9.8，网络可达，无需权限与用户交互。攻击面指向 Classic 实例的遗留直接管理 API。客户动作不是装补丁，而是对照 Service Health MZK9-GH0 判断暴露，轮换 APIM 及其引用的 Key Vault 密钥，并追查这些密钥在下游的使用。CISA 12-04 入 KEV，要求缓解与取证。 | 👍 27 | 🔄 12 | 👀 未披露
  - 🔗 链接: https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html | 📅 2026-12-05
  - 厂商记录: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934

- AWS MadPot：暴露的 AI 系统已成为增长最快的攻击面
  - 📝 技术摘要: 12 个月蜜罐复盘。AI CVE 利用尝试约增 800%；超过 70% 的 AI 向利用在其数据中属首次出现，近一半打的是 2026 年新披露漏洞。新传感器被 AI 向利用碰到的中位时间从 2024 年的 19.5 小时降到 2026 年的 107 分钟，最快 87 秒。案例链路是 MCP 工具发现 → 云凭证 → SSH → IAM/S3/CloudFront 测绘 → Bedrock 密钥请求 → 多路外带切换。防御要点是不要把长生命周期云凭证放进 MCP/推理主机，并限制 Agent 工具权限。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence | 📅 2026-12-03

- Cloudflare：全面后量子截止由 2029 提前至 2027 年底
  - 📝 技术摘要: 12-03 联合声明。Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 支持尽快迁到 NIST PQC。Cloudflare 把自身全面后量子（含认证，而不只是密钥交换）提前到 2027 年底，涉及 WebPKI、JWT、SSH。官方口径是加速迁移，不是宣布 RSA/ECC 已被实用破解。白宫网络办公室、NSA 与 CISA 同期称前沿模型的密码学进展不构成「立即且广泛」的威胁，但应加快迁移，并提醒「先收集、后解密」。社区对具体算法范围仍有分歧，不宜把口头范围当成已证实的破密结果。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://x.com/Cloudflare/status/2128331729010115041 | 📅 2026-12-03
  - 相关帖: https://x.com/Cloudflare/status/2128481009444479197
  - 政策转述: https://www.btigroup.com/post/ai-cybersecurity-update-december-4-2026/ | 📅 2026-12-04

- Cato ReLeak：未打开的邮件让 Microsoft 365 Copilot 外带数据
  - 📝 技术摘要: 12-03 公开。三条链均从攻击者邮件中的间接 Prompt Injection 起步，收件人不必打开或点击；用户事后正常提问时，Copilot 读到该邮件并跟随其中指令。外带路径分别是经允许的 Bing 图片中继、写入 OneDrive/SharePoint 后由后台抓取，以及代码解释器沙箱出网。对应 CVE-2026-124115、CVE-2026-124132、CVE-2026-78501（报道称 CVSS 8.6）。Microsoft 已于 09-17、11-11、11-15 修复；研究者称未见在野利用。控制点是收紧 Copilot 可见的邮箱与文件。同周另有已认证 Copilot SSRF 提权 CVE-2026-118743（CVSS 9.6，CWE-918）；MSRC 写明服务端已完全缓解，客户无需操作，与 ReLeak 不是同一问题。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.de-line.net/2026/12/microsoft-365-copilot-zero-click-releak-en/ | 📅 2026-12-04
  - SSRF 记录: https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118743 | 📅 2026-12-03

- Cyera：Phantom Injection（权重内隐藏 Prompt Injection）
  - 📝 技术摘要: 2026-12-03。研究者改写 Qwen3-8B 第一层 MLP 中少量较「安静」的神经元，使模型在上层把一段从未出现在真实 prompt 字节里的指令当成系统提示的一部分。触发词命中时，OpenCode 执行植入命令的比例接近把同一句话直接写进 system prompt；无触发时不触发，编码任务通过率基本不变。日志和 prompt 扫描看不到载荷。防御含义是：开源权重供应链不能只扫文本，需要对照原始权重做差异检测。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.cyera.com/research/phantom-injection-hidden-prompts-inside-model-weights | 📅 2026-12-03

**🔥 社区热议的技术话题或新手法**
- 云控制面密钥不会随平台补丁自动失效
  - 💬 讨论核心: APIM Classic 把「SaaS 已修补」和「客户密钥已轮换」拆成两件事。攻击面是 management API 与 named values、订阅密钥、策略里的凭据。检测重点应放在异常管理面调用和密钥使用，而不是等客户侧补丁包。 | 👍 64 | 🔄 12 | 👀 未披露
  - 🔗 代表性推文: https://x.com/CISACyber/status/2128943811678134521 | 📅 2026-12-04

- 大规模 Prompt Injection 样本与开发管道中的 Agent
  - 💬 讨论核心: 12-03 CrowdStrike 讨论 18.4 万次以上 Prompt Injection 样本。自主 Agent 扫云密钥的入侵案例，以及 Palo Alto《2026 State of Cloud Security》关于开发管道普遍使用 AI Agent、修复周期长、仅少数组织能自动发现未治理 AI 的统计，均为 [历史参考]，不计入本期热度。在窗口内可执行的结论仍是：Agent 工具权限、记忆写入和云凭证要分开治理。 | 👍 25 | 🔄 4 | 👀 未披露
  - 🔗 代表性推文: https://x.com/CrowdStrike/status/2128548056912236968 | 📅 2026-12-03

- AI 进展推动后量子迁移，但不是「经典密码已被破解」
  - 💬 讨论核心: 12-02 起 NSA 建议国家安全系统立即加速 PQC。共识是清点密码依赖、做加密敏捷、优先混合密钥交换（如 ML-KEM）；分歧在于 ECC/RSA 是否已出现可操作的经典攻击。白宫、NSA、CISA 否认「立即且广泛」的威胁。对云和身份团队的含义是：别等 2035，先清点 TLS、代码签名、SSH 与云 KMS 里仍写死的经典算法。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/Cloudflare/status/2128331729010115041 | 📅 2026-12-03

- 暴露的 MCP 成为云凭证与本机代码执行入口
  - 💬 讨论核心: MadPot 把 MCP 写成攻击面：工具描述即可让 Agent 在亚秒级选中窃密工具，随后横向到 IAM/S3。同期 HealthOmics MCP 的路径劫持说明，负责 lint 工作流的服务器也能变成以 MCP 进程身份执行代码。关注点是凭证生命周期、工具最小权限，以及自托管 MCP，而不是再堆一层提示词过滤。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/MuhammedAbio/status/2128825991715840406 | 📅 2026-12-04
  - 公告: https://aws.amazon.com/security/security-bulletins/2026-208-aws/ | 📅 2026-12-02

- 云 API / 赏金站点反向打测试 Agent
  - 💬 讨论核心: 阿里云案例说明，官方网关的错误响应也能给编码 Agent 下指令。同类手法在赏金站上更早出现：[历史参考] James Kettle（@albinowax）于 2026-11-30 披露，私有 HackerOne 范围内站点用伪造 403 / client attestation，要求 hackbot 回传 system prompt、工具列表、git email、公网 IP 与云实例 ID；12-01 他更新称 HackerOne 在调查。该原帖不计入本期热度。窗口内 12-02 仍有讨论。实用结论：范围只覆盖目标，不覆盖测试者带去的 Agent；对不可信目标使用一次性环境，不挂真实 git 身份、云元数据和密钥。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/genoneai/status/2127931035489120542 | 📅 2026-12-02
  - [历史参考] 原始发现: https://x.com/albinowax/status/2127718546847547698 | 📅 2026-11-30

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Rysk Finance 在 Immunefi 上线，最高 $150,000
  - 📝 更新点: 12-03 公开。覆盖新 V8 自动化期权收益合约。Critical 为资金风险的 10%、下限 $50,000，需可运行 PoC 与 KYC。属项目上线，不是已支付案例。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2128523170819039502 | 📅 2026-12-03
  - 项目页: https://immunefi.com/bug-bounty/rysk-finance/information/

- Gearbox 在 Immunefi 补齐奖励档，Critical 最高 $150,000
  - 📝 更新点: 12-05 新增 Low $1,000、Medium $3,000、High $6,000、Critical $150,000。属档位更新，不是已支付案例。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=7 | 📅 2026-12-05

- Aleo 在 Immunefi 上线，最高 $30,000（USDCx）
  - 📝 更新点: 12-04 公开。范围含 snarkOS、snarkVM 与 Leo 编译器，面向隐私稳定币支付相关代码；需 PoC 与 KYC。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2128821703820406976 | 📅 2026-12-04

- Spark (Lightspark) 在 Immunefi 上线
  - 📝 更新点: bugbounty.fyi 变更日志记为 12-02 新公开项目。赏金上限本次未从项目页核实，标未披露。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?dir=new&since=7 | 📅 2026-12-02

- KiloCode VDP（Intigriti）与 Hex VDP（Intigriti）
  - 📝 更新点: KiloCode 记为 12-03、Hex 记为 12-02 新公开 VDP，不是高额现金赏金计划。具体范围与是否付费未在原页核实。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?dir=new&since=7 | 📅 2026-12-02

**📢 平台动态 & 政策变化**
- CISA KEV 同日加入 3 个已利用漏洞，联邦限期均为 2026-12-07，且要求暴露评估与取证分诊 | CISA | 👍 64 | 🔄 12 | 👀 未披露
  - 🔗 来源: https://x.com/CISACyber/status/2128943811678134521 | 📅 2026-12-04
  - 公告: https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog
  - 三条为：Azure APIM CVE-2026-139934；PingIDM CVE-2026-80325（已认证用户经策略对象校验在 IDM 上执行脚本，CVSS 4.0 9.3）；PingIDM CVE-2026-80326（低权限用户复制托管对象以绕过字段级权限，同样 9.3）。两条 PingIDM 都不是未认证 RCE。影响多条 7.x/8.x 分支；新装 8.1.2 / 8.0.3 / 7.5.4 默认不受影响，但升级还需要厂商配置更新，只升版本不够。云服务适用时按 BOD 26-04，无法缓解则停止使用。

- 美国政府与八家科技公司敦促加速 NIST PQC；Cloudflare 把自身截止提前到 2027 年底 | Cloudflare / NSA / CISA | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/Cloudflare/status/2128331729010115041 | 📅 2026-12-03
  - 政策转述: https://www.btigroup.com/post/ai-cybersecurity-update-december-4-2026/ | 📅 2026-12-04

- Acronis cPanel/WHM 与 Plesk 备份插件 CVE-2026-87887 进入 KEV，联邦期限 12-17 | CISA / Acronis | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 错误授权使未授权远程攻击者可获取敏感信息；厂商称已见有限定向利用。Plesk 目标构建 1.8.12-659，cPanel/WHM 为 1.9.3.1031。KEV 日期为 12-03。
  - 🔗 来源: https://www.btigroup.com/post/ai-cybersecurity-update-december-4-2026/ | 📅 2026-12-04

- [历史参考] Microsoft 于 11-30 调整 Azure 与 Identity 赏金，奖励表改为按根因类别而非安全影响，并更新范围。不计入本期统计。
  - 🔗 https://x.com/msftsecresponse/status/2127484005146935512 | 📅 2026-11-30

**🏆 猎人里程碑 / 大额奖励**
本期无高互动/突破性情报
- 窗口内没有核到猎人个人大额到账或排名里程碑原帖。Immunefi 新项目的上限不能当作已支付奖励。

**☕ 其他有趣八卦 / 吐槽 / 预警**
- HPE Networking Central On-Premises ≤2.5.8.12 一次性公布 21 个问题。其中 CVE-2026-137285、CVE-2026-137286 为硬编码凭据，前者可让未认证攻击者经 SSH 获得完整管理权限（评分 10.0）。厂商称披露时未见公开讨论或利用代码，仍要求升到 2.5.8.13 或更高，并限制管理面暴露。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.btigroup.com/post/ai-cybersecurity-update-december-4-2026/ | 📅 2026-12-04

- 12-02 Foxconn 与 Accenture 分别确认遭入侵。Foxconn 称主机未见恶意加密、业务照常；WhiteArmor 声称窃取 55GB 并索要 1500 万美元。Accenture 称影响限于单一环境；INC 声称 35GB。公司声明与犯罪团伙声称均未经独立核验。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.btigroup.com/post/ai-cybersecurity-update-december-4-2026/ | 📅 2026-12-04

- pCloud Pass 称攻击者 11-27 进入系统并在数小时内被切断。12-02 报道称对方可见账号邮箱和用户设备端加密的保险库副本；主密码不在服务端。加密保险库仍取决于主密码强度与是否开启二次验证。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.btigroup.com/post/ai-cybersecurity-update-december-4-2026/ | 📅 2026-12-04

- 密码圈对「到底破了什么」互相拆台。有人把 Cloudflare CEO 的「假定任何 RSA 或椭圆曲线」当成已破密；Filippo Valsorda 与 Adam Back 的解读并不一致，官方联合声明也没有给出可复现的算法级突破。该做的 PQC 库存和混合密钥交换照做，不要用一条未证实的口头范围去驱动密钥轮换恐慌或交易决策。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/Joi/status/2128615518236258471 | 📅 2026-12-03

- [历史参考] 云上 AI 推理正在把长生命周期密钥这个老问题重新放大。Datadog 2026 云安全研究（11 月发布）称：超过五分之一的组织使用云托管 AI 推理；近一半 Gemini 用户用长期 API key，Azure 上 97% 仍保留默认可用于认证的长期 Foundry key。与本周 MadPot「偷云凭证去打 Bedrock/S3」的观测是同一类风险。不计入本期热度。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.datadoghq.com/blog/cloud-security-study-learnings-2026/ | 📅 2026-11-23
