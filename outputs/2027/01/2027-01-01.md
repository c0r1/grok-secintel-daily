**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2027-01-01 16:07:21 UTC+08:00

**统计范围**: 2026-12-29 - 2027-01-01（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 113 | 最高 👀 未披露
**今日情报眼**: 模型代码外泄叠加管理面在野利用

---

**📋 生成说明**
本报告由多份公开源草稿去重合并，技术细节未经人工验证，仅供参考。互动只保留原帖明确数值，缺失标「未披露」，不推算。热度峰值取最终保留条目的已核实最大值（AWS API 后量子覆盖率帖，正文有完整条目）。窗口外背景标「历史参考」，不计入峰值。不收录利用步骤或 PoC。

---

**💰 本期最高赏金 / 最炸裂 payout**
本期无高互动/突破性情报。窗口内 Writeup 有披露，赏金金额均未披露。

**☁️ 云安全重点(特别加强板块)**
- AWS API 后量子密钥交换接近收尾（@0xdabbad00）
  - 🌟 亮点总结: Wiz 研究员 Scott Piper 统计 AWS API 的 PQC 密钥交换覆盖。更正后为 97.7%（418/428）；脚本曾把 DNS 失败计为「未支持」，原先写成 99.5%（426/428）。未完成的包括 appflow、athena、bedrock-data-automation-runtime、iot-data、iot-jobs-data、lambda、neptune-graph 等。同期持续推动 CloudTrail `tlsDetails` 字段修正。这是云上 TLS 迁移的可核对进度，不是新的接管漏洞。 | 👍 113 | 🔄 9 | 👀 未披露
  - 🔗 来源: https://x.com/0xdabbad00/status/2137975763026817445 | 📅 2026-12-29
- Google：独立云测试环境中的 Gemini 代码被复制
  - 🌟 亮点总结: 12 月 29 日 Google / Alphabet 披露，攻击者于 12 月 24–25 日 **[历史参考：入侵发生日]** 利用与员工凭证相关的漏洞，进入托管 Gemini 的独立云测试环境，复制已发布模型 Gemini 4 Hydrogen 与 Gemini 4 Carbon 的代码。公司称已切断访问，未见模型篡改、内部人员参与，也未见客户、用户或训练数据被访问，其他未发布模型亦无迹象；已向 SEC 作重大网络安全事件申报，并与执法部门追查。公开表述未说明是否包含模型权重，这是当前最大不确定性。防守含义：测试环境凭证、制品与生产隔离失败时，模型代码同样会外流。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/ | 📅 2026-12-29
- Ansible Galaxy 注册表遭入侵，云与 GitHub 凭据进入公开导入日志
  - 🌟 亮点总结: 12 月 29 日 Lava 技术复盘称，12 月 7 日 **[历史参考：攻击发生日]** 攻击者在 Galaxy 导入环节执行代码，公开导入日志中出现 AWS 访问密钥、管理员凭据、Galaxy API token 与用户 GitHub OAuth token；Lava 称新建密钥和角色假设被拒绝。StepSecurity 抽查 12 月 7–26 日 1,026 个 collection 版本，未发现可安装包被改，但明确不是全部清除。Galaxy 自 12 月 26 日起下线。处置：吊销 GitHub 上的 Ansible Galaxy OAuth 授权、轮换 Galaxy API token、保留本地缓存后与可信源比对，不要为了核查再从 Galaxy 重新下载。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://lava.security/blog/ansible-galaxy-zero-day-breach | 📅 2026-12-29
- Citrix Endpoint Management 云：客户侧密钥按已泄露处理
  - 🌟 亮点总结: 入侵发生在 12 月 24 日 **[历史参考：入侵发生日]**，公开通报与修复指引自 12 月 29 日起集中出现。攻击者经已停维组件 Apache Axis 1.4 的 CVE-2026-90436 控制一台 CEM 云服务器，并复制客户库与备份。影响可含设备管理用的账号、令牌、证书与密钥。Citrix 要求云客户轮换服务中配置的 API key、token、证书和目录凭据（含目录、Wi-Fi/VPN、Apple 管理类凭证），加密存储也视为暴露；厂商自管密钥已轮换，下发到设备策略中的口令不会被厂商轮换覆盖。自建 XenMobile 需上对应 hotfix。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697472 | 📅 2026-12-29
- ByteDance UI-TARS MCP：HTTP 模式无认证远程命令执行（CVE-2026-81735）
  - 🌟 亮点总结: CVSS 10.0。受影响的 agent MCP 在 HTTP 模式下对网络开放且不要求凭据，能打到端口的人可执行命令；stdio 模式不开端口。npm 于 12 月 30 日放出 mcp-http-server 1.2.5 及相关包 1.2.30，默认改为只监听本机。另有分析指出修复后仍不一定补上认证，DNS rebinding 风险可能还在。多家媒体称已有利用，本窗口未见与 CISA KEV 的交叉核验。处置：升级、不要把 HTTP MCP 暴露到非本机、暴露过的主机轮换该进程能读到的凭据。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://blog.ostorlab.co/ui-tars-unauthenticated-rce-cve-2026-81735.html | 📅 2026-12-30
- Pulumi MCP Server：HTTP 模式未认证可导致云凭证暴露（CVE-2026-82515）
  - 🌟 亮点总结: @pulumi/mcp-server 0.1.6 至 0.3.0 之前，HTTP 传输默认可被远程建会话，并进一步以服务进程权限执行代码，从而接触操作者的 Pulumi 令牌与云凭证。本地 stdio 不在同一暴露面。CVSS 3.1 为 9.8、4.0 为 9.3（CWE-306 / CWE-94）。处置是升级到 0.3.0，或停用对外 HTTP、改用厂商托管。不要把开发机上的 MCP HTTP 口暴露到网络。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.vulncheck.com/advisories/pulumi-mcp-server-0.3.0-unauthenticated-remote-code-execution-via-http-transport | 📅 2026-12-29
- Amazon Q Business 浏览器扩展：自动发现未校验域名（CVE-2026-156608）
  - 🌟 亮点总结: AWS 12 月 30 日公告。Chrome/Firefox 扩展在 1.0.2003.0 之前，自动发现的 web experience 不确认是否属于 AWS 域名，诱导页面可被展示成可信 Q 体验；用户若在该页登录，控制页面的人可能拿到该用户的 Q 会话凭据及该用户有权访问的数据。升级到 1.0.2003.0 不会清除已保存的 URL，曾通过建议链接登录的需退出后手工填入组织 URL。临时缓解：不要使用扩展建议的 URL。CVSS 4.0 报道为 8.4。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-240-aws/ | 📅 2026-12-30

**📚 最值得读的 Writeup / 公开报告**
- PaperCut NG/MF：互联网暴露服务器遭针对性攻击
  - 📝 技术摘要: 厂商 12 月 29 日确认，面向互联网的 NG/MF Application Server 上，最多约四个缺陷可被组合，实现远程代码执行。修复版本为 26.0.8 与 25.0.15；24.x 及更早无对应修复，需迁移。CISA 于 12 月 30 日把其中多项列入 KEV。公开影响类别包括弱认证下可获取 Release Station 令牌，以及设备集成中的不安全反序列化。升级前看功能变更清单，不要把服务器直接暴露在公网。此处不写串联步骤。 | 👍 31 | 🔄 11 | 👀 未披露
  - 🔗 链接: https://x.com/BleepinComputer/status/2138011429009502220 | 📅 2026-12-29
- HaloPSA Halo2Shell（CVE-2026-160777）进入 KEV
  - 📝 技术摘要: 12 月 31 日列入 KEV，CVSS 9.3，联邦机构整改期限为 2027-01-03。公开描述为未授权链路可达管理员权限并在 Windows 服务器上执行命令；同日 CVE-2026-160778 为匿名接口缺少授权。12 月 28 日首次公开说明标 **[历史参考]**。托管实例据厂商说法已修补；自建、暴露在公网的实例应隔离并升级，并轮换该 PSA 中存放的客户与 RMM/身份集成凭证。不要按公开接口顺序复现。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://zerodayintel.app/briefing/2027-01-01/ | 📅 2026-12-31
- 12 月 30 日 KEV：Trellix HX Console 与 VMware vCenter
  - 📝 技术摘要: 同日新增包括 Trellix HX Console 的 SSRF（CVE-2026-13403，CVSS 10，整改期限 2027-01-02）、VMware vCenter 操作系统命令注入（CVE-2026-149566）；PaperCut 多项同批列入，细节见上条。共同点是 EDR 控制台、虚拟化管理面和打印服务权限高、假期易漏补。优先确认管理面是否对公网可达，再按厂商公告升级并做入侵排查。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://cyberattackupdate.com/cisa-kev-trellix-vmware-papercut-exploited-flaws-december-30/ | 📅 2026-12-30
- Rocket.Chat：未认证 OAuth 认证绕过（session fixation）
  - 📝 技术摘要: 12 月 30 日在 HackerOne 披露，定级 Critical。公开摘要只确认存在未认证 OAuth 绕过，利用链和赏金金额均未披露。HackerOne upvote 不是原帖热度，不计入本期峰值。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://hackerone.com/reports/4271502 | 📅 2026-12-30
- OpenMage：只读客户 API 角色可拿到密码重置秘密
  - 📝 技术摘要: 12 月 29 日披露，定级 High。OpenMage 20.19.0 的只读客户 API 角色，经 customer.info / customer.list 的 SOAP、XML-RPC 与 REST，会返回密码重置 token、邮箱确认密钥和密码哈希，从而具备账号接管条件。同日另有一条：仅有 CMS Widgets 权限的管理员可把任意 block 类放到店面。赏金未披露。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://hackerone.com/reports/4180229 | 📅 2026-12-29

**🔥 社区热议的技术话题或新手法**
- 美政府点名受 AI 数学发现影响的公钥算法
  - 💬 讨论核心: 12 月 30 日 ODNI、ONCD、NSA、CISA、NIST 联合说明，要求加快 PQC。被点名为应尽快处理的包括 DSA、已弃用的 Diffie-Hellman（如 IKE group 22/23/24）、配对椭圆曲线，以及 P-384 / P-521 以外的素域曲线（例子含 ECDH/ECDSA P-256 与 Ed25519）。前三类被要求立即缓解。官方称这是对 12 月 2 日声明的细化 **[历史参考]**，不代表威胁较当时升级。社区认可「终于有算法名单」，同时批评仍未给出实际安全性还剩多少比特。 | 👍 87 | 🔄 30 | 👀 未披露
  - 🔗 代表性推文: https://x.com/csoghoian/status/2138398311610732607 | 📅 2026-12-30
- AI 把旧缺陷集中报上来，而不是发明新问题
  - 💬 讨论核心: HackerOne 称当前更像对几十年欠账的一次深扫。平台数字：有效报告创纪录、同比 +11%，源代码相关报告 +239%。与本期在野利用叠加后的实务结论是：验证和补丁吞吐才是瓶颈，模型多报并不自动等于可利用。 | 👍 30 | 🔄 5 | 👀 未披露
  - 🔗 代表性推文: https://x.com/Hacker0x01/status/2137930171483107626 | 📅 2026-12-29
- 小于 384-bit 的椭圆曲线进入弃用窗口
  - 💬 讨论核心: 12 月 31 日 Piper 转述 NIST 时间表：小于 384 bit 的椭圆曲线现已弃用，约一年后停用，并指向当日 NSA 等机构的后续联合声明。云上仍大量使用 P-256 / Ed25519 的负载均衡、服务网格和签名，需要按资产重要性排迁移，而不是等「比特级损失」被公开后再动。 | 👍 22 | 🔄 6 | 👀 未披露
  - 🔗 代表性推文: https://x.com/0xdabbad00/status/2138443956904210522 | 📅 2026-12-31
- 管理面与安全产品集中进入 KEV，补丁截止撞上元旦
  - 💬 讨论核心: 12 月 28–31 日 CISA 连续把 SonicWall SMA1000、PaperCut、HaloPSA、Trellix HX Console、VMware vCenter 等列入 KEV，联邦期限落在 12 月 31 日到 1 月 2 日。另有 12 月 29 日列入、期限为 2027-01-01 的 GLPI 旧文件泄露（CVE-2020-15175）与 GenericObject 代码生成问题（CVE-2026-52728）。共同建议是先查是否已被打穿，再打补丁，而不是只升级。PaperCut 与怀俄明州事件被描述为带 AI 辅助特征，但是供应商/官员表述，不是独立复现。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://cvetodo.com/threat-report/2026-12-31 | 📅 2027-01-01
- 编码助手在关闭分析后仍外传 diff
  - 💬 讨论核心: 12 月 31 日有研究者称，OpenAI Codex Desktop 在本地分析与 ChatGPT 训练开关均为关闭时，仍把原始 git diff（其中可含凭据形态字符串）送到分析端点。这是 AI 供应链/遥测边界问题，不是云接管。应先查本机缓存与组织策略，等待厂商说明。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://theinjection.dev/ | 📅 2026-12-31

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Hive Protocol 在 CertiK 上线
  - 📝 更新点: 公开项目，奖励上限 $2,500，范围指向 BNB Chain 智能合约；具体资产列表页面称未公布，测试前需读政策。窗口内未见更高赏金的新项目达到可核互动。 | 👍 63 | 🔄 7 | 👀 未披露
  - 🔗 来源: https://x.com/CertiK/status/2138199132888330319 | 📅 2026-12-30

**📢 平台动态 & 政策变化**
- Anthropic 对高危/严重漏洞的披露时钟自 2027-01-01 起由 90 天改为 30 天，其余改为 45 天；适用于该日及之后新报送，已在流程中的报告沿用原期限。无响应时 15 天升级协调方。政策原文发布于 2026-11-16，标 **[历史参考]**，生效日落在本窗口。 | Anthropic | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.anthropic.com/research/coordinated-vulnerability-disclosure-timelines | 📅 2027-01-01
- Project Zero 计划 2027-02-02 起改为通知后固定 60 天公开未修复问题，2028-01-03 再降至 30 天。政策已于 2026-11-13 宣布 **[历史参考]**，生效日不在本窗口，仅作对照，不计入本期峰值。 | Google Project Zero | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://technosports.co.in/vulnerability-disclosure-deadlines-google-60-days-anthropic-30-days/ | 📅 2026-12-29
- Intigriti BugQuest 2026 第 30 天（12 月 30 日）以「管理员检查只覆盖一种响应格式」收尾，并预告活动结束。不展开题目解法。 | Intigriti | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2138323897120428445 | 📅 2026-12-30

**🏆 猎人里程碑 / 大额奖励**
本期无高互动/突破性情报

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 怀俄明州宣布紧急状态，成为本月第四个因网络入侵进入紧急状态的美国州。官方称 12 月 20 日与 25 日的两次为 AI 辅助 **[历史参考：事件日]**，目标包含机器密钥，并确认有个人信息被带走。该说法来自官方表述，不是独立复现。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cvetodo.com/threat-report/2026-12-29 | 📅 2026-12-30
- Zoho 称两名员工账号遭社会工程接管，其中一个被用来复制客户互动记录（联系人、订阅和发票信息）。公司称客户口令、支付卡、银行账号和存储的业务数据未受影响。该说法来自事件报道，未见独立核验。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cvetodo.com/threat-report/2026-12-31 | 📅 2027-01-01
