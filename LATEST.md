**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-07 17:44:38 UTC+08:00

**统计范围**: 2026-12-04 - 2026-12-07（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 424 | 最高 👀 未披露
**今日情报眼**: Exchange OWA零日在野利用

---

**📋 生成说明**
本报告由多份公开社交媒体与安全媒体情报速报去重合并，技术细节未经人工验证，仅供参考。互动只保留来源明确写出的数值并取最大值；缺失标“未披露”，不估算。浏览量均未披露。标注「历史参考」的背景不计入本期热度峰值。只写影响与处置，不含利用步骤。

---

**💰 本期最高赏金 / 最炸裂 payout**
- $12,056 | @Assass1nmarcos（猎人自述，平台未独立核验） | 平台未披露 | 12 月初单笔
  - 💡 一句话总结: 猎人周报称 12 月开局单笔过万，同帖还列数笔中小额到账；仅见转述，非平台官方披露。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/mdp_sec/status/2128783873043779621 | 📅 2026-12-04

**☁️ 云安全重点(特别加强板块)**
- Azure APIM Classic 未授权管理面（CVE-2026-139934，CVSS 9.8）同期 PingIDM 两条缺陷进入 CISA KEV
  - 🌟 亮点总结: 12 月 4 日列入 KEV，联邦民事机构处置截止 12 月 7 日。CVE-2026-139934（CWE-863）仅影响 APIM Classic（Developer/Basic/Standard/Premium）；v2 与 Consumption 不受影响。未认证远程请求即可做管理操作并触达密钥类数据。微软侧称 11 月已做服务端缓解，但已暴露的 Named Values、IdP/OIDC client secret、订阅密钥、直连管理 API token，以及被引用的 Key Vault 密钥不会自动失效，须对照 Service Health（Tracking ID MZK9-GH0）轮换并排查下游。挪威 NSM 称该缺陷曾被用于针对能源企业（含 Equinor、Skagerak Energi）。同帖另两条为 PingIDM CVE-2026-80325 / CVE-2026-80326：已认证低权限前提下的策略脚本执行或托管对象访问控制绕过；公开分数口径不一致，以厂商公告为准。独立报道只坐实 APIM 的能源目标案例，不应把 PingIDM 串成同一条攻击链。 | 👍 98 | 🔄 20 | 👀 未披露
  - 🔗 来源: https://x.com/CISACyber/status/2128943811678134521 | 📅 2026-12-04
  - 补充: https://www.bleepingcomputer.com/news/security/cisa-warns-of-actively-exploited-microsoft-azure-vulnerability/ | 📅 2026-12-07；狩猎帖 https://x.com/0x534c/status/2129072672059613536 | 👍 35 | 🔄 7 | 📅 2026-12-05

- AWS re:Invent 后 Agent 身份治理与 Bedrock 成本/权限控制
  - 🌟 亮点总结: 社区继续消化 re:Invent 的 Agent 安全能力：可验证的 Agent 身份（而非借用人类凭证）、Greenlight 规则约束、Continuum 对恶意包/影子 Agent 的发现与响应，以及 Nitro Sandboxes 的硬件级隔离。同期讨论强调盘点持有 bedrock:InvokeModel 的主体，并为 Agent 会话设置硬预算与最小权限。 | 👍 61 | 🔄 14 | 👀 未披露
  - 🔗 来源: https://x.com/awscloud/status/2128955775145963570 | 📅 2026-12-04

- Azure Center for SAP Solutions 未授权网络代码执行（CVE-2026-133300，CVSS 10.0）
  - 🌟 亮点总结: 不正确授权，未认证攻击者可经网络在该云服务上执行代码。CVE 发布于 12 月 3 日［历史参考］，不计入本期热度。12 月 4 日 CISA SSVC 评估为可自动化、技术影响完全控制，且尚无已知利用与公开 PoC。无公开利用证据。 | 👍 44 | 🔄 16 | 👀 未披露
  - 🔗 来源: https://x.com/cvedotnow/status/2128940504700133825 | 📅 2026-12-04

- NHN Cloud 光州 AI 数据中心：NVIDIA GPU 驱动缺陷触及 hypervisor
  - 🌟 亮点总结: 厂商 12 月 6–7 日确认，首次入侵尝试约在 11 月 29 日。攻击者经部分 NVIDIA GPU 驱动漏洞进入容器，并触及隔离客户虚机的 hypervisor；部分客户虚机出现外联痕迹并被植入恶意代码。公司称尚未确认个人信息泄露；已隔离节点、切断相关 API、吊销凭据，并向 KISA 报告。约 200 家机构/商业客户的 AI 负载在该设施。属 GPU 运行时打破租户隔离的实报，不是配置传闻。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://dataconomy.com/2026/12/07/nhn-cloud-confirms-nvidia-gpu-driver-breach-at-ai-data/ | 📅 2026-12-07

- Entra ID 设备代码钓鱼：rogue 设备与 PRT 可熬过密码重置
  - 🌟 亮点总结: 战役发生在 11 月，12 月 4 日起被主流媒体集中报道，按披露计入本期。攻击者滥用合法 device code 流程获取令牌，再注册其控制的 Windows 设备（命名多为 “MH-” + 16 位大写十六进制）以取得 Primary Refresh Token。公开统计约 468 台设备、326 个身份、305 个租户。只重置密码不够，须在 Entra 删除 rogue 设备并吊销相关令牌。目标指向 OneDrive、SharePoint、Exchange 等数据。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.helpnetsecurity.com/2026/12/04/microsoft-entra-id-device-code-phishing/ | 📅 2026-12-04

**📚 最值得读的 Writeup / 公开报告**
- Step Inside The 0day Machine - Hunting CVEs with LLMs（@Dinosn 转发）
  - 📝 技术摘要: 用 LLM 多阶段流水线做 CVE 狩猎的公开拆解：先以目标评分与已知防御库降噪，再把结构化中间结果交给下一阶段，最后必须独立复现。高召回伴随大量幻觉；价值取决于离线干净环境复现与人工复核，而不是直接采信模型输出。 | 👍 276 | 🔄 52 | 👀 未披露
  - 🔗 链接: https://x.com/Dinosn/status/2129194314484085187 | 📅 2026-12-05

- pnpm Global Virtual Store 路径穿越（CVE-2026-145650，CVSS 10.0）
  - 📝 技术摘要: 影响 pnpm 12.0.0 至 12.10.0 之前，且仅当非默认的 enable-global-virtual-store 开启时。恶意依赖可在 fresh/resolving install 时借未校验的 manifest version 把文件写出虚拟仓库之外；公开说明指向 git hook 等可执行位置，从而在开发机或 CI 上执行代码。锁定锁文件的安装路径已有约束。修复为升级到 12.10.0 或关闭该开关。尚无确认在野利用。二进制修复包更早发布（约 10 月）［历史参考］，本期是 CVE 进入公开跟踪。 | 👍 19 | 🔄 2 | 👀 未披露
  - 🔗 链接: https://x.com/UpwindMDR/status/2129473383003783299 | 📅 2026-12-06

- LiteLLM Enterprise 代理未授权泄露 master key（CVE-2026-145672，CVSS 10.0）
  - 📝 技术摘要: 12 月 5–6 日公开编号。带 Enterprise 许可且可被访问的代理，未登录条件下可因日志/回调相关配置被滥用，读出进程环境中的 master key 与模型供应商 API key；master key 等于代理管理员。部分配置下公开说明称影响还可能扩大。修复版本包括 1.103.10、1.104.8、1.105.6、1.106.5 及之后。暴露实例应轮换 master key 与下游模型密钥，并限制代理出站。厂商 GHSA 在 2026-10-27［历史参考］；与 10 月供应链投毒不是同一事件［历史参考］。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://hol.org/blog/litellm-cve-2026-145672-enterprise-proxy-file-read | 📅 2026-12-06

**🔥 社区热议的技术话题或新手法**
- Microsoft Exchange CVE-2026-145693（本地 OWA，CVSS 9.3，在野利用，暂无正式补丁）
  - 💬 讨论核心: 微软 12 月 6 日确认已有利用。未认证攻击者发送特制邮件，收件人在 OWA 打开且满足交互条件后，可在该浏览器会话执行脚本，进而读取或代发邮件。Exchange Online 不受影响；Exchange SE 全部更新级别受影响；2016/2019 已停止支持，视为永久暴露。当前缓解是重新启用 5 月 CVE-2026-42897 的同一套 CSP（EM Service 或 EOMT），不是永久补丁。若 7 月已按旧指引移除该缓解，现在重新暴露，须核对 Emergency Mitigation 是否实际生效，而不是只看补丁日期。IE 及 Edge 的 IE 模式不吃这套 CSP。高互动讨论停留在影响与缓解，未见可靠公开利用细节。 | 👍 424 | 🔄 152 | 👀 未披露
  - 🔗 代表性推文: https://x.com/TheHackersNews/status/2129822818145837459 | 📅 2026-12-07
  - 补充: https://www.securityweek.com/microsoft-warns-of-exploited-exchange-zero-day/ | 📅 2026-12-07

- FBI：ARTEX 一类自主攻击框架已打政府与关键基础设施
  - 💬 讨论核心: 12 月 5–6 日 PSA，媒体报道持续到 12 月 7 日。至少自 2026 年 10 月起，威胁方用当局所称的 SI 驱动代理，把侦察到窃密串成少人介入的战役，政府与执法亦在目标内。ARTEX 被当作这一类工具的例子，而非唯一工具。局方公布 102 个关联 IP，并建议把“吊销失陷凭据、隔离主机”做成自动动作，用短生命周期、窄权限令牌替换长期机器凭据。讨论焦点是攻防速度差，不是新 payload。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性来源: https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/ | 📅 2026-12-06

- 云上 AI 推理的长效 key 正在变成默认攻击面
  - 💬 讨论核心: Datadog《State of Cloud Security 2026》本身发布于 11 月 10 日［历史参考］，12 月 7 日报道再次传播，不把报告原发布计入本期热度。抽样云工作负载 High/Critical 漏洞中位数由 2 月约 4 个升至 11 月约 16 个。超过两成组织使用云托管 AI 推理；Gemini 用户近半数使用长效 API key，Bedrock 约 17%，Azure 侧约 97% 组织仍保留 Azure Foundry 长效密钥默认可用。与 LiteLLM master key、APIM 中的 OIDC client secret 是同一类教训：平台补丁不会自动轮换已泄露密钥。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性来源: https://atmarkit.itmedia.co.jp/ait/articles/2612/07/news027.html | 📅 2026-12-07

- TeamCity 构建代理接管：披露后迅速出现尝试
  - 💬 讨论核心: JetBrains 于 12 月 2 日披露 CVE-2026-136858［历史参考，不计入本期热度］：无需账号即可接管已授权的本地构建代理。窗口内新事实是尝试已经出现——watchTowr 称 12 月 3 日蜜罐可见尝试，媒体于 12 月 4–5 日报道。TeamCity Cloud 已修，厂商称未见 Cloud 被利用的证据。CI 代理等于供应链入口。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性来源: https://www.rescana.com/post/jetbrains-teamcity-cve-2026-136858-agent-authentication-bypass-exploitation-attempts-update-now | 📅 2026-12-05

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Aleo 加入 Immunefi
  - 📝 更新点: 12 月 4 日公开项目，最高奖励 30,000（USDCx），自约 $5,000 起。范围覆盖 snarkOS、snarkVM 与 Leo 编译器。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/immunefi/status/2128821703820406976 | 📅 2026-12-04

- Beefy Finance（Immunefi）补齐分级，Critical 最高 $75,000
  - 📝 更新点: 跟踪站记 12 月 4 日新增 Low $2,000 / Medium $4,000 / High $15,000 / Critical $75,000。来自程序变更汇总，非平台官推。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=7 | 📅 2026-12-04

- Gearbox（Immunefi）补齐分级，Critical 最高 $150,000
  - 📝 更新点: 跟踪站 12 月 5 日记录新增 Low $1,000 / Medium $3,000 / High $6,000 / Critical $150,000。项目页 “Last Updated” 仍显示 11 月 24 日，下单前须再对 Immunefi 页面。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=7 | 📅 2026-12-05

- Airlock IAM Pentest 在 GoBugfree 上线
  - 📝 更新点: 跟踪站记 12 月 4 日新公开项目；赏金上限本次未单独核实。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?dir=new&since=1 | 📅 2026-12-04

**📢 平台动态 & 政策变化**
- 公开项目状态（互动未披露，来自程序变更汇总，非平台官推）：Intigriti 上 Coolblue 于 12 月 7 日暂停收报告；Altera 于 12 月 4 日重新开放；HackerOne 上 Northern.tech 于 12 月 4 日暂停。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes | 📅 2026-12-04 至 2026-12-07
- HackerOne / Bugcrowd / Intigriti / YesWeHack / Immunefi 官方账号在窗口内未核到高互动政策帖。微软 Azure/Identity 赏金表改为按根因分类的公告在 11 月 30 日［历史参考］，不计入本期。

**🏆 猎人里程碑 / 大额奖励**
本期无高互动/突破性情报

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 有营销向帖把 APIM 与 PingIDM 串成同一条挪威能源攻击链。独立报道只坐实 APIM 被用于能源目标，PingIDM 是同期另两条 KEV。不要把控制面连环接管当成已核实事实。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.bleepingcomputer.com/news/security/cisa-warns-of-actively-exploited-microsoft-azure-vulnerability/ | 📅 2026-12-07
- Intigriti 12 月 5 日线程是归档 writeup 重温（含 .to 注册局 SQLi 接管、Guacamole 链），不是本窗口新漏洞。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2129155578266067317 | 📅 2026-12-05
- 处置优先级（防守向）: 先确认是否还有 APIM Classic，按 Service Health MZK9-GH0 轮换已暴露 secret；并行核对 PingIDM 与本地 Exchange 的 5 月 OWA CSP 缓解是否仍在；AI 网关与云推理密钥按“可能已泄露”处理，改为短生命周期凭据。
