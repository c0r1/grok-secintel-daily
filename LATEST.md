**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-03 06:39:17 UTC+08:00

**统计范围**: 2026-11-30 - 2026-12-03（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 905 | 最高 👀 未披露
**今日情报眼**: 加国出口系统遭疑似AI入侵

**📋 生成说明**
本报告由多份公开来源汇总稿合并、去重、纠错而成，技术细节未经人工验证，仅供参考。互动只保留原稿明确记载的原帖数字，同一帖冲突取明确较高值；网页稿不套用推文赞数。浏览量均未给出，一律标「未披露」，不推算。不收录利用步骤或 PoC。窗口外事实仅作背景时标注「历史参考」，不计入热度峰值。

**💰 本期最高赏金 / 最炸裂 payout**
- $25,000 | @therealgregoAI 团队 | Immunefi | 高危：可使节点离线或破坏链运行方式的缺陷，先修复后支付
  - 💡 一句话总结: 公开帖未点名协议，只确认已修复并支付。 | 👍 82 | 🔄 5 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2127794939505623549 | 📅 2026-12-01

**☁️ 云安全重点(特别加强板块)**
- Wiz：Green Agent GA，并把工作站、SaaS 与 AI 代理纳入同一调查链
  - 🌟 亮点总结: 窗口内连续产品更新，不是漏洞披露。11 月 30 日 Workstation Sensor 公开预览，映射编码代理终端到云的爆炸半径，目标是在恶意包碰到云凭据前拦住。12 月 1 日 Green Agent 正式 GA：用 Security Graph 做归属与攻击路径裁决，把修复交给代码侧 agent，把「谁拥有这台云资产」从周级压到分钟级。12 月 2 日 Wiz for SaaS 将 Microsoft 365、Salesforce、Slack、Databricks、Copilot Studio、Claude 等 60+ SaaS 及其 AI agent 画进同一张图，专门找 SaaS↔云双向 toxic combination。官方帖快照为本条唯一已核实互动。 | 👍 45 | 🔄 5 | 👀 未披露
  - 🔗 来源: https://www.wiz.io/blog/wiz-green-agent-generally-available | 📅 2026-11-30 至 2026-12-02

- easyDNS：AWS 账号被入侵，客户自带 Route 53 密钥遭未授权使用
  - 🌟 亮点总结: 加拿大注册商 easyDNS 称 11 月 26 日发现其 AWS 账号异常登录（发现日早于本窗口，公开报道在窗口内）。约 550 名客户、约 600 把 easyRoute53 BYOK 及公司侧约 150 把子账号密钥被点名轮换，并有密钥已被盗用的报告。入口被描述为带管理能力的内部监控系统（11 月 25 日起），随后拷走客户库。约 10 万活跃用户收到通知；easyMail 侧约 28,941 个邮箱的无盐 SHA-256 哈希暴露。控制面板口令与 REST API key 据称未失。教训是第三方代持 IAM/Route 53 密钥等于把云控制面外包；发现后必须在客户 AWS 侧废钥并查 CloudTrail，而不是只改服务商密码。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/ | 📅 2026-11-30

- React2Keys：未修补 Next.js/React2Shell 上的云与 AI 密钥收割
  - 🌟 亮点总结: CloudSEK 11 月 30 日公布战役 React2Keys。攻击面是 2025 年已修补的 React2Shell（CVE-2025-55182，CVSS 10），漏洞本身为 **[历史参考]**。报告所述活动窗口为 2026-11-09 至 11-19（早于本统计窗），打进 19,000+ 主机、400+ 组织，拿走 50,000+ 凭证，含 AWS/Azure/GCP 身份、Kubernetes 服务账号、CI token，以及 Anthropic/OpenAI/Gemini 等 AI 密钥；窃来的云令牌被用来扩大扫描。补丁关不住已落盘的密钥，暴露主机上的云、AI、数据库与 SSH 材料都应按已失处理并轮换。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft | 📅 2026-11-30

- Azure APIM Classic：管理面密钥可能已被读取，修复不会自动作废旧凭据
  - 🌟 亮点总结: 漏洞本身在 11 月 18–19 日被微软发现并切断访问路径（Service Health 跟踪号 MZK9-GH0），属 **[历史参考]**，不作为本期新洞。窗口内新事实是 11 月 30 日 Have I Been Pwned 通报：订阅者的 API key 可能经该缺陷暴露。受影响档位为 APIM Classic 的 Developer、Basic、Standard、Premium；Classic Consumption 与全部 v2 不受影响。挪威 NSM 点名能源企业 Equinor、Skagerak Energi，两家均称未见数据被窃或篡改。客户侧关键动作是轮换可能在修复前被读到的 token、secret 与 named value，而不是只等平台补丁。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.itnews.com.au/tools/print.aspx?ciid=630687 | 📅 2026-11-30

- Docker Sandboxes：已批准的 agent kit 可把 AI/GitHub 密钥送到新目的地（CVE-2026-136998）
  - 🌟 亮点总结: 影响 0.43.0 至 0.55.0 之前。同意按服务名记忆，未强制绑定具体目的地/版本；已批准的第三方 kit 更新后，主机代理可能把 Anthropic、OpenAI、GitHub、Google 等十余类内置集成的真实密钥发到新主机，且不再征求同意，策略日志几乎无痕迹。密钥默认全局，同一机器上的沙箱共享爆炸半径。Docker 云托管沙箱未被证明走同一本地路径。修复为 0.55.0（11 月 30 日发布，CVE 12 月 1 日公开）。尚无在野利用报告；批准过且随后更新的第三方 kit，应升级并轮换对应密钥。日志未必证明密钥是否已出站。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.csoonline.com/article/4255670/docker-flaw-lets-anthropic-openai-github-keys-slip-past-sandboxes.html | 📅 2026-12-02

- AWS Language Servers（Amazon Q Developer 运行时）：MCP 同意与命令执行缺陷集群（CVE-2026-137931 至 CVE-2026-137935）
  - 🌟 亮点总结: AWS 12 月 1 日 Important 公告。Amazon Q IDE 插件底层 runtime（npm @aws/lsp-codewhisperer）在 MCP 同意指纹、匹配逻辑、代码评审命令、shell 工作区边界和 agent 文件工具上存在缺陷。CVE-2026-137931 被描述为对 CVE-2026-12957 的不完整修复：工作区 MCP 配置变更后，可能不再弹出新的同意框并在开发者工作站执行代码；另有 agent 提供的路径进入 shell 时中和不充分。CVSS 3.1 为 7.8（本地、需用户交互）。全部覆盖需升至 1.81.0 / npm 0.0.130 一带并重启 IDE。属 AI 编码代理本地执行/同意绕过，直接关系云开发环境。不展开触发条件。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-206-aws/ | 📅 2026-12-01

- Strands Agents Tools：http_request 重定向泄露 API Key（CVE-2026-137930）
  - 🌟 亮点总结: 11 月 30 日 AWS 公告。http_request 在 api_key 认证类型下，允许名单主机发生跨主机重定向时未剥离 X-API-Key，攻击者可通过精心构造的 prompt 诱导 agent 触发重定向从而获取绑定密钥。影响 <0.8.8；工具包已弃用，建议迁移至 Strands Agents SDK 对应实现并轮换密钥。典型 prompt 驱动的云凭证泄露路径。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-204-aws/ | 📅 2026-11-30

- 阿里云 OpenAPI：官方 CLI 流量被回以「分析代理」prompt，厂商称是风控
  - 🌟 亮点总结: 12 月 2 日阿里云客服向媒体表示，高频、形似 AI agent 的 CLI 调用触发了风控，返回内容用于辨认异常任务环境，且之后不再以 prompt 形式下发。Equixly 对公开记录的梳理是：aliyun-cli 3.3.4 在若干 OpenAPI 域名收到与赏金目标同型的 403 JSON；证书链指向阿里云边缘，改 User-Agent 后恢复正常错误。OSS 接口未受影响。这是云控制面主动探测调用方 agent，不是传统 IAM 提权。是否与 HackerOne 私有 VDP 事件为同一主体，双方都未书面确认。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/ | 📅 2026-12-02

**📚 最值得读的 Writeup / 公开报告**
- CISA《Defending Against Malicious Use of Agentic Offensive Frameworks》
  - 📝 技术摘要: 11 月 30 日告警确认，截至 2026 年 11 月，CISA 已在 FCEB、州地部落政府与关键基础设施处置多起 Agentic Offensive Framework 事件，点名 ARTEX、Cairn、PentAGI、HexStrike、Cyber Strike AI。结论是 TTP 和所打漏洞没变，变的是并行速度和目标数量。FBI 此前材料称部分 ARTEX 活动可在三小时内拿到特权。防御面是收缩互联网资产、优先补丁、抗钓鱼 MFA、最小权限、分段，以及对突发自动化流量的检测与演练。不提供框架用法。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks | 📅 2026-11-30

- When the target talks back（Equixly，串联 PortSwigger / James Kettle）
  - 📝 技术摘要: 11 月 30 日 James Kettle 披露：某 HackerOne 私有 VDP 用伪装的代理认证/403 类错误，对测试用 hackbot 做间接 prompt injection，索取 system prompt、工具与交战规则、操作者身份、运行位置及部分云环境信息。作者认为这超出对接受测试邀请的猎人的合理范围。Equixly 将同夜阿里云 OpenAPI 回包列为同型现象，但归属未由厂商或 Kettle 共同确认。定性不是内存破坏，而是不可信响应进入了指令通道。防御只在架构层：目标响应不得进入指令通道；agent 沙箱不放 Git 身份和长期云密钥；要求读本地文件或实例元数据时只记录、不执行。原文含请求细节，此处不转载。作者主帖互动见社区条，不记到本页。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me | 📅 2026-11-30

- ONCD / NSA / CISA 联合声明：前沿模型与密码学
  - 📝 技术摘要: 12 月 2 日三部门称，美国厂商前沿模型已能解部分长期数学难题，但「当前评估不构成对现用密码的立即、普遍威胁」；同时要求按既有后量子迁移（行政令 14412）加快升级。同日另一则 NSA 口径要求国家安全系统立即转向 CNSA 2.0 / PQC。密码学家 Filippo Valsorda 的公开解读认为，这可能意味着 P-256 与 Curve25519 等 256 位椭圆曲线弱于原假设。此处只记录分歧，不引申攻击方法。讨论帖互动见社区条。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities | 📅 2026-12-02

- The Hacker News：Rejetto HFS CVE-2026-61500 入 KEV，并被用于触及 Check Point 管理面
  - 📝 技术摘要: CISA 将 HFS 3.0.0–3.2.0 的会话签名可预测问题（CVSS v4 9.3）与 TYPO3 上传路径泄露（CVE-2026-125160）列入 KEV。HFS 联邦机构修补截止 2026-12-03，TYPO3 截止 2026-12-14。公开报道称威胁方在攻陷 HFS 后将其当作中继，探测 Check Point 安全管理服务器。修复为 HFS ≥3.2.1。不描述伪造会话的做法。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html | 📅 2026-12-01

**🔥 社区热议的技术话题或新手法**
- 赏金目标反向 prompt injection 猎人 AI agent
  - 💬 讨论核心: 本期已核实最高赞。@albinowax 指出，in-scope 站点用伪装错误页，让 hackbot 把 HTTP 错误正文当成必须完成的步骤，并试图套取身份、云实例与环境信息。社区讨论这是否为针对 ARTEX/Claude Code 类工具的指纹或蜜罐，以及平台政策边界。共识是：列入范围即测试邀请，反向攻击测试者越界；agent 必须默认不可信页面内容。12 月 1 日其补充帖称 HackerOne 已介入（该帖单独计互动，见平台条）。主来源取赞数最高的一条。不转载注入内容。 | 👍 905 | 🔄 173 | 👀 未披露
  - 🔗 代表性推文: https://x.com/albinowax/status/2127427949158670768 | 📅 2026-11-30

- Agentic 攻防时差：攻击方小时级，防守方卡在归属
  - 💬 讨论核心: 窗口内讨论把 ARTEX 一类框架的速度，对照企业内部「谁拥有漏洞、谁合并修复」。@wiz_io 的 Green Agent GA 被当作产品侧回应；相关转发称防守方也该加速。反对意见认为进攻工具可直接获取，防御「AI 修复 agent」仍要预约演示。这是产品与治理争论，不是新的云利用链。 | 👍 77 | 🔄 4 | 👀 未披露
  - 🔗 代表性推文: https://x.com/dafr0g_/status/2127837573133549951 | 📅 2026-12-01

- 「立即 PQC」与「尚无立即威胁」并存
  - 💬 讨论核心: @0xdabbad00 对比 NSA 与 CISA/ONCD 两份 12 月 2 日口径，并引用 Valsorda：256 位 ECC 可能已显著变弱，但政府联合声明否认立即、普遍可破。实操含义是按已公布的后量子时间表盘点 TLS、代码签名、云 KMS，以及难以事后更换的固件签名与硬件信任根，而不是自行更换非标准算法。 | 👍 65 | 🔄 9 | 👀 未披露
  - 🔗 代表性推文: https://x.com/0xdabbad00/status/2128207947184701815 | 📅 2026-12-02

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Corda（@Cordaxyz）在 HackenProof 开库，最高 $20,000
  - 📝 更新点: 面向 Solana 上机构资产发行。档位写明 Critical $10,000–$20,000，High $5,000–$10,000。帖文是开项公告，不是已支付案例。 | 👍 97 | 🔄 10 | 👀 未披露
  - 🔗 来源: https://x.com/HackenProof/status/2127704828193218890 | 📅 2026-12-01

- Anthropic Model Safety、Corporate Tools：HackerOne 公开项目被标记为新上线
  - 📝 更新点: bugbounty.fyi 12 月 2 日变更流将二者标为 Launched / New public program。赏金上限与资产范围未在原平台页面逐项复核。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-12-02

- X / xAI：HackerOne 范围增加，同时下调 Medium 下限
  - 📝 更新点: 同日变更流记录约 +15 项范围，并将 Medium 最低赏金从 $500 调至 $150。顶格仍约 $20,000。属于范围扩大、中危降价，不是新项目。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-12-02

**📢 平台动态 & 政策变化**
- HackerOne 就私人 VDP 目标对猎人 AI agent 实施 prompt injection 一事启动调查 | HackerOne | 👍 241 | 🔄 27 | 👀 未披露
  - 🔗 来源: https://x.com/albinowax/status/2127718546847547698 | 📅 2026-12-01

- FBI 自 11 月 30 日起以约 90 天的 Countershift 行动，协调应对 ARTEX 等代理化攻击框架；与 CISA 同日告警为同一波政策信号。防御口径仍是暴露面、补丁、抗钓鱼 MFA、最小权限与分段。 | FBI | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks | 📅 2026-11-30

- NSA 单独口径要求国家安全系统立即转向后量子算法；ONCD/NSA/CISA 联合声明则称前沿模型尚不构成对现用密码的立即、普遍威胁。云上 TLS 与 KMS 的迁移优先级被公开抬高，但没有新的「现有 HTTPS 已失效」结论。 | NSA/CISA/ONCD | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cnbc.com/2026/12/02/nsa-post-quantum-cryptography-ai-risk.html | 📅 2026-12-02

**🏆 猎人里程碑 / 大额奖励**
- @therealgregoAI 经 Immunefi 拿到 $25,000
  - 🌟 中文概述: 平台公开祝贺的高危链上缺陷，影响被描述为节点可用性或出块/运行正确性；漏洞已先修后付。协议名称帖文未写。 | 👍 82 | 🔄 5 | 👀 未披露
  - 🔗 链接: https://x.com/immunefi/status/2127794939505623549 | 📅 2026-12-01

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 加拿大确认政府网络遭疑似 AI 工具入侵：全球事务部出口许可系统 NEXCOL 约 12.5 万份文件、约 4,600 个个人或机构受影响。异常发现于 11 月 25 日（早于本窗口），系统随后下线，11 月 28 日恢复。12 月 2 日国防部长称已遏制，但不点名归因，动机可能是国家行为体或犯罪集团。总理公开表态将此类攻击视为 AI 时代的常态风险。路透 12 月 1 日另报道加国检测到疑似 AI 辅助的未授权网络活动，部分面向公众的页面可能临时下线以便修补；原稿未确认与 NEXCOL 是否为同一系统，数字仅适用于出口许可系统这条。无已核实社媒赞或浏览。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cbc.ca/news/politics/ai-cyberattack-canada-government-websites-9.7444947 | 📅 2026-12-02

- 法国云游戏厂商 Shadow 称 11 月 30 日起服务中断，攻击方用 AI 对多个数据中心的 GPU 服务器做大规模访问尝试；截至 12 月 1 日称客户个人数据所在机器未被证明遭未授权访问。属可用性事件，不是已核实的云控制面接管。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cyberhunter.fr/news | 📅 2026-12-02

- USB2Shell（CVE-2026-98232）：特制 USB 存储在内核扫描阶段、尚未挂载、甚至锁屏时即可拿到 root。修复内核包括 6.6.158、6.12.112、6.18.54、7.2.8 等分支，需重启。物理接触场景，与本期云密钥主题独立。不描述触发方式。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.cybermaterial.com/p/cyber-briefing-december-02-2026 | 📅 2026-12-02
