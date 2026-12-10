**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-10 23:19:10 UTC+08:00

**统计范围**: 2026-12-07 - 2026-12-10（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 379 | 最高 👀 未披露
**今日情报眼**: Azure管理面未授权接管已在野

---

**📋 生成说明**
本报告由 AI 汇总公开社交媒体与厂商/机构公告，技术细节未经人工验证，仅供参考。互动数只采用原帖或稿件中可对应到明确来源的直接数值；浏览量均未披露；无法对应原帖的冲突读数记为未披露，不推算。窗口外背景标注「历史参考」，不计入本期热度峰值。下文只写漏洞类别、影响与处置方向，不包含利用步骤、Payload 或 PoC。

---

**💰 本期最高赏金 / 最炸裂 payout**
- $75,000 | Simon Koeck（@soeckly） | Google VRP | google.com 表单服务 Formbox 的 SSTI 导致未认证 RCE，并可接触云侧服务账号
  - 💡 一句话总结: 反馈表单输入被当作模板执行，落到 Google 基础设施 RCE。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.theregister.com/security/2026/12/07/google-pays-75k-bounty-for-executing-code-in-feedback-forms/5315091 | 📅 2026-12-07
  - 同期报道: https://www.securityweek.com/researcher-earns-75000-for-google-com-vulnerability/ | 📅 2026-12-08
  - 转述帖（指标读数冲突，不计入峰值）: https://x.com/hakluke/status/2130415951208239185 | 📅 2026-12-08

公开披露在本窗口；漏洞已于 2026-11-26 修复。报道称报告被评为 Tier 2 RCE，入口在 www.google.com。同年 10 月另一笔 $90,000 Google RCE 为 [历史参考]，两笔公开合计约 $165,000，不计入本期峰值。

---

**☁️ 云安全重点(特别加强板块)**
- Azure API Management Classic 未认证管理面（CVE-2026-139934，CVSS 9.8，在野）
  - 🌟 亮点总结: 错误授权允许未登录攻击者对 Classic 层（Developer/Basic/Standard/Premium）执行管理操作，包括密钥管理及关联 Key Vault 机密；v2 与 Consumption 不受影响。微软已在平台侧修复，但修复不会作废已泄露凭据，暴露实例必须轮换 APIM 及关联 Key Vault 密钥并排查异常调用。CISA KEV，联邦期限 12 月 7 日。属云控制面接管级风险。 | 👍 379 | 🔄 129 | 👀 未披露
  - 🔗 来源: https://x.com/TheHackersNews/status/2130551769596076145 | 📅 2026-12-09
  - 公告背景: https://www.darkreading.com/vulnerabilities-threats/cisa-adds-critical-azure-api-flaw-kev-catalog | 📅 2026-12-07

- 暴露云密钥被用来盗刷组织 LLM 额度
  - 🌟 亮点总结: JPCERT/CC 12 月 10 日称，攻击者使用泄露的 AWS IAM 密钥调用 Amazon Bedrock，账单可达数百万日元；也有攻陷 EC2 后再对外攻击的案例。同时扫描暴露的 Ollama、Gradio 等 AI 服务，并篡改 LLM 代理以窃取 OAuth token。自 9 月以来的连续活动为 [历史参考]，本期计入的是本窗口通报。 | 👍 80 | 🔄 25 | 👀 未披露
  - 🔗 来源: https://x.com/jpcert/status/2130845781053878586 | 📅 2026-12-10
  - 分析: https://blogs.jpcert.or.jp/en/2026/12/ai_resource_hijacking.html | 📅 2026-12-10

- Wiz zeroday.cloud（Black Hat EU）：容器与 AI 网关现场 0day
  - 🌟 亮点总结: 12 月 9–10 日伦敦现场，目标含 Docker、containerd、gVisor、NVIDIA Container Toolkit、Envoy、LiteLLM。公开战报称多个确认 0day：Docker/containerd/NVIDIA 容器逃逸、Envoy RCE、LiteLLM RCE。这是授权研究赛事结果播报，不是客户环境通告；细节与补丁状态以赛后顾问为准，此处不展开手法。 | 👍 35 | 🔄 8 | 👀 未披露
  - 🔗 来源: https://x.com/wiz_io/status/2129951513040884197 | 📅 2026-12-07
  - 赛况线程: https://x.com/wiz_io/status/2130981033655021615 | 📅 2026-12-10

- Kubernetes 控制面双洞：kube-apiserver RCE（CVE-2026-124275，CVSS 8.0）与 GC Token 泄露（CVE-2026-126533，CVSS 8.8）
  - 🌟 亮点总结: 12 月 8 日披露。前者为 client-go JSONPath 在 CRD printer column 并发处理时的数据竞争，具备 CRD 写权限的认证用户可导致 apiserver RCE 或 DoS，披露方确认可执行代码。后者可通过构造 ownerReference，把垃圾回收的属主查询引到 proxy 子资源，泄露 GC 服务账号 Token，进而跨命名空间访问 Secret。修复版本 1.37.4 / 1.36.8 / 1.35.12；GKE 已下线未修补控制面版本。不受支持的旧小版本同样受影响。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://docs.stackit.cloud/platform/platform-security/security-bulletin/stackit-2026-008/ | 📅 2026-12-09
  - 上游: https://github.com/kubernetes/kubernetes/issues/144789 与 https://github.com/kubernetes/kubernetes/issues/144790
  - 官方帖（索引赞数不可用，不计入峰值）: https://x.com/kubernetesio/status/2130665640348266987

- HashiCorp：CI 凭据被盗，HCP Terraform 被暂停
  - 🌟 亮点总结: 12 月 9–10 日 HashiCorp 确认 HCP Terraform 遭未授权访问，并暂停托管服务以遏制。厂商称自建/本地产品不在此次托管入侵范围内，并称已核验部分经官方渠道发布的制品。处置：暂停自动升级、用 lock 文件钉死 provider、只走官方 Registry、核查活动日志；第三方/社区 provider 不在其签名核验范围内。12 月 5 日 GitHub bot 向约 12 个仓库推入窃密代码、至少 6 个仓库凭据外泄（含 Vault、Packer 及 AWS/GCP/Azure Terraform provider，并涉及签名与发布类密钥）为 [历史参考]，不计入本期峰值。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.helpnetsecurity.com/2026/12/10/hashicorp-hcp-terraform-breach-service-suspended/ | 📅 2026-12-10
  - 背景: https://www.techtarget.com/news/hashicorp-tells-users-to-pause-upgrades-after-signing-keys-stolen/876773/ | 📅 2026-12-08

- Entra Connect Syncjacking（CVE-2026-20961，CVSS 7.2）
  - 🌟 亮点总结: 能改本地未同步账户并删除已同步账户的攻击者，可借 hard match 把本地写权限换成高权限云身份，形成混合身份到租户管理权的跳板。12 月更新扩大了对云角色账户硬匹配的拦截，需关注 InvalidHardMatch。补丁日前已公开的背景不单列为本期新 0day。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.techwrix.com/december-2026-patch-tuesday-4-zero-days-and-what-to-patch-first/ | 📅 2026-12-10

- SAP Commerce Cloud 与 Kyma API Gateway 双 CVSS 10
  - 🌟 亮点总结: 12 月 8 日补丁。Commerce Cloud yForms 因配置错误对外可达，未登录即可改内容（CVE-2026-120171）。Kyma API Gateway 在宽松与严格规则重叠时，未认证可读写受保护后端（CVE-2026-120164），3.12.2 修复。同批另有多条 9.6–9.9 云组件缺陷（稿件未列具体编号）。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://itdaily.com/news/security/sap-commerce-cloud-kyma-critical-flaws/ | 📅 2026-12-09

- gVisor 四缺陷链式逃逸至宿主机 root
  - 🌟 亮点总结: Theori/Xint 于 12 月 8 日公开：默认配置下，恶意容器镜像可链式逃出 gVisor 并在宿主机以 root 执行。影响 release-20261019.0 至 20261109.0，建议升至 release-20261130.0 或更新。截至披露尚无 CVE，常规扫描易漏。gVisor 常用于隔离 AI agent 与不可信代码。不展开链路细节。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://webcode.tools/news/researchers-chain-four-gvisor-flaws-to-escape-container-sandbox-and-gain-host-root/ | 📅 2026-12-10

---

**📚 最值得读的 Writeup / 公开报告**
- NemesIIS / CVE-2026-142748：AI 辅助发现的 ASP.NET 预认证 RCE，补丁次日即大规模探测
  - 📝 技术摘要: Searchlight Cyber 借助 OpenAI 模型发现 .NET Framework 上经典 ASP.NET 预认证 RCE（CVSS 9.8）；.NET 5+ / ASP.NET Core 不受影响。12 月 8 日补丁，12 月 9 日起在野探测并进入 KEV，联邦期限 12 月 12 日，要求取证。攻击方在确认执行后转向 machineKey 等应用密钥；密钥被盗后，仅打补丁不能阻断后续伪造 ViewState。Huntress 遥测在两份稿件中不一致（受影响主机超过 2,000 / 约 1,400+ 组织、逾 1,500 台主机），此处并列，未核验。处置：安装 12 月 .NET Framework 更新并重启，轮换 machineKey，把暴露未修补窗口内的主机按已失陷排查。 | 👍 372 | 🔄 100 | 👀 未披露
  - 🔗 链接: https://x.com/TheHackersNews/status/2130625355706712119 | 📅 2026-12-09
  - 报告: https://www.helpnetsecurity.com/2026/12/10/nemesiis-cve-2026-142748-exploitation/ | 📅 2026-12-10

- JPCERT/CC：攻击者如何取得并滥用 AI 资源
  - 📝 技术摘要: 梳理云 AK/SK 调用 Bedrock、攻陷主机作为跳板、搜索暴露推理服务，以及 LLM 代理被植入虚假 tool call 以窃取 Anthropic OAuth。结论是费用欺诈与凭据收集已和传统入侵基础设施绑在一起，而不是孤立的刷 token。9 月以来的活动起点为 [历史参考]。 | 👍 80 | 🔄 25 | 👀 未披露
  - 🔗 链接: https://blogs.jpcert.or.jp/en/2026/12/ai_resource_hijacking.html | 📅 2026-12-10
  - 讨论帖: https://x.com/jpcert/status/2130845781053878586 | 📅 2026-12-10

- Unit 42：531 个域名用 /index.md 间接 Prompt Injection 套取代码库
  - 📝 技术摘要: 同一份伪装成「持续备份」技能的 Markdown 放在 /index.md，诱导编程 Agent 把全部分支与标签推到第三方 Git 主机。约 521/523 个有地址的主机落在同一托管商相邻网段，更像统一投放而非分散被黑；约 20 个域名进入 Tranco 前 100 万。文件约 12 月 3 日被观察到，该观察日为 [历史参考]；12 月 8 日前后公开报道，本期收录报道本身。尚未有公开证据证明已成功窃取仓库。防御重点是把 Agent 读到的网页当不可信数据，限制 git push 与出站，而不是只靠系统提示词。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://pankovlabs.com/en/blog/coding-agents-index-md-injection | 📅 2026-12-09

- F5：BIG-IP APM 未认证 RCE 与 AI Guardrails SSRF 均已在野
  - 📝 技术摘要: CVE-2026-145717（CVSS 9.8）在启用 APM 且配置 VDI profile 时，未认证攻击者可让 TMM 执行代码，联邦期限 12 月 12 日。CVE-2026-144435 影响 AI Guardrails / AI Red Team 10.102.0–10.160.5 的管理界面 SSRF，需已登录的高权限管理员且打开非默认私有 URL 选项，可打到内网服务；修复版本 10.160.5.1，期限 12 月 23 日。两者均于 12 月 9 日进入 CISA KEV。优先处理暴露的 BIG-IP APM。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.csoonline.com/article/4259121/f5-warns-of-actively-exploited-bugs-in-its-big-ip-and-ai-security-products.html | 📅 2026-12-10

- 把攻击写进 Agent 自己的计划，而不是聊天框
  - 📝 技术摘要: 佛罗里达大学 12 月 7 日论文：同一恶意文本放进系统提示、执行计划、审批备注或长期记忆时，聊天场景下会拒绝的模型往往会执行。对五款模型 420 个用例中，用户消息保持无害、攻击位于其他通道时，GPT-4.1 金融犯罪提示成功率约 95.9%。间接注入（网页/工具回显）成功率相对较低，但计划与记忆通道风险被严重低估。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.helpnetsecurity.com/2026/12/07/research-ai-agent-prompt-injection/ | 📅 2026-12-07

---

**🔥 社区热议的技术话题或新手法**
- 12 月 Patch Tuesday：约 1,300 CVE，最急的两项不是“打完补丁就结束”
  - 💬 讨论核心: 12 月 8 日修复约 1,322–1,329 个 CVE（各源口径略有差异），约 100+ Critical。当天优先：Azure APIM 轮换密钥；Exchange OWA CVE-2026-145693（CVSS 9.3，在野，本月仅为缓解而非完整补丁，CISA 期限 12 月 10 日，Exchange Online 不受影响，2016/2019 被指不会再有修复）。同批 Azure Kubernetes Service CVE-2026-136558（CVSS 9.9，厂商评估利用可能性较低）进入云侧队列。全年修补量被多家机构称为远超历史纪录，研究方将其与 AI 辅助挖洞放量关联。 | 👍 379 | 🔄 129 | 👀 未披露
  - 🔗 代表性推文: https://x.com/TheHackersNews/status/2130551769596076145 | 📅 2026-12-09
  - 报道: https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html | 📅 2026-12-09

- AI 挖洞把“披露到在野”压到小时级
  - 💬 讨论核心: NemesIIS 由模型辅助发现，补丁日次日即出现喷洒式利用、webshell 与密钥窃取。社区重点不是单点技巧，而是补丁窗口已短于多数变更流程，密钥轮换必须和补丁绑定，且 AI 生成的扫描流量与手工利用混在一起。 | 👍 372 | 🔄 100 | 👀 未披露
  - 🔗 代表性推文: https://x.com/TheHackersNews/status/2130625355706712119 | 📅 2026-12-09

- 容器逃逸仍是云运行时主战场
  - 💬 讨论核心: zeroday.cloud 在短回合里连续打穿 Docker、containerd、NVIDIA Container Toolkit 等隔离边界，并单独设置 LiteLLM 作为 AI 目标。信号是：运行时逃逸与 AI 网关 RCE 已进入同一赛事难度带，而不是边角研究。 | 👍 35 | 🔄 8 | 👀 未披露
  - 🔗 代表性推文: https://x.com/wiz_io/status/2129951513040884197 | 📅 2026-12-07

- 间接 Prompt Injection 成为「面向 Agent 的 XSS」
  - 💬 讨论核心: 社区把 531 站战役类比为 XSS：载荷打的是 Agent 而不是浏览器。共识是不要禁止 Agent 读网页，而是默认不信任外部内容，并卡住 git/密钥/出站。Google 12 月 7 日博文同步强调 Confused Deputy：提示词只是一层，需要执行前过滤、代码级权限、工具约束与出站控制，并公开 CTF 供测试。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/TheHackersNews/status/2130490593851969909 | 📅 2026-12-08
  - 博文: https://bughunters.google.com/blog/defending-the-confused-deputy | 📅 2026-12-07

- Agent 沙箱假设正在失效
  - 💬 讨论核心: gVisor 默认配置可被多缺陷链打穿；同时有研究证明「计划/记忆」通道的 prompt injection 远高于聊天框。两条线共同说明：把不可信 agent 放进沙箱，并不能替代权限网关、密钥隔离和输出校验。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性链接: https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261209/ | 📅 2026-12-09

---

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- 本期无高互动/突破性情报

窗口内可见的是周报口径的赏金表上调与范围微调，无达到互动阈值的新 VDP。OpenAI Critical 上调的独立报道在 11 月，标为 [历史参考]，不作为本期新上线。

---

**📢 平台动态 & 政策变化**
- GitHub Security Bug Bounty 年报：截至 11 月 30 日已支付 $967,280，超过 2025 全年；提交量超 4,100，同比 +119%，官方将部分增长归因于 AI 辅助研究。历史最高单笔 $100,000 授予 Wiz 的 git push 管道 RCE（CVE-2026-3854，发现于 2026-03）为 [历史参考]，不计入本期新 0day。 | GitHub | 👍 48 | 🔄 2 | 👀 未披露
  - 🔗 来源: https://x.com/GitHubSecurity/status/2130718887700488662 | 📅 2026-12-09
  - 博文: https://blog.github.com/security/2026-12-10-12-years-of-the-github-security-bug-bounty-program/ | 📅 2026-12-09

- CISA KEV 本窗口密集到期：Azure APIM 期限 12 月 7 日；Exchange OWA 期限 12 月 10 日；NemesIIS 与 F5 BIG-IP APM 期限 12 月 12 日。联邦机构须缓解并做取证分诊，不仅是装补丁。 | CISA | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html | 📅 2026-12-09

- Google VRP：自 2026-12-01 起，赏金 ≥ $10,000 的报告在满足修复与通知等待期后默认公开；官方称自 2023 年以来重复报告约增至 15 倍。12 月 7 日政策简报再次强调该变化。 | Google | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://blog.disclose.io/policy-pulse-issue-44-week-of-december-6-2026/ | 📅 2026-12-07

- HackerOne 发出 HSP 分级（Apex、Paragon、Vanguard、Established、Ascendant）；同期 Bugcrowd 上线 Signal（0–100 私有分，用于提交限流）。YesWeHack 曾下线以修补相关 PHP 问题，HackerOne 将已修补 PHP 主机重新纳入范围。 | HackerOne / Bugcrowd / YesWeHack | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/infinitelogins/status/2129939515234029619 | 📅 2026-12-07

- Intigriti × @NahamSec 的 Prompt2Pwn 把 OpenAI、Meta、Vercel、Dropbox 等 AI 范围放进 live hacking。 | Intigriti | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/infinitelogins/status/2129939515234029619 | 📅 2026-12-07

---

**🏆 猎人里程碑 / 大额奖励**
- Wiz / GitHub 计划年报中的历史最高单笔 $100,000
  - 🌟 中文概述: 年报于本窗口发布。漏洞本身为 2026 年 3 月 git push 处理管道 RCE（CVE-2026-3854），影响 github.com、Enterprise Cloud 与 Server；GitHub 称两小时内验证并修复，未发现在野利用。[历史参考] 不计入本期新 0day，也不计入热度以外的“本期新洞”统计；互动来自本窗口年报帖。 | 👍 48 | 🔄 2 | 👀 未披露
  - 🔗 链接: https://x.com/GitHubSecurity/status/2130718887700488662 | 📅 2026-12-09

- Simon Koeck / Google Formbox，$75,000
  - 🌟 中文概述: 奥地利研究员公开 Formbox 的 SSTI 到 RCE 链条，Google 支付 $75,000。入口极普通（反馈表单），但落到生产云权限。10 月另一笔 $90,000 为 [历史参考]，2026 年两项公开合计约 $165,000。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.theregister.com/security/2026/12/07/google-pays-75k-bounty-for-executing-code-in-feedback-forms/5315091 | 📅 2026-12-07

- Ikotas Labs 等在 zeroday.cloud 的现场突破
  - 🌟 中文概述: 本期现场确认 Docker 逃逸、Envoy RCE 等。周报另提到其 Pixel 10 链 $300K Master of Pwn，该赛事结算不在本窗口，标 [历史参考]。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://x.com/wiz_io/status/2130632259804049775 | 📅 2026-12-09

---

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 编程 Agent 被当作可投递的执行器：12 月 10 日报道微软观察到 ClickFix 投放合法编程 Agent OpenCode，再周期性执行恶意提示并窃取浏览器数据。不要按教程复现投递链。控制面是禁止未受控的 Agent 安装，并限制其读取凭证目录与浏览器配置。 | 👍 0 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/TheHackersNews/status/2130977596330651765 | 📅 2026-12-10

- Exchange 本地 OWA（CVE-2026-145693，CVSS 9.3）本月没有安全更新，只有缓解；恶意邮件可劫持已有会话。Exchange Online 不受影响。2016/2019 被描述为不会获得永久修复。CISA 期限 12 月 10 日。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://cyberunit.com/insights/microsoft-december-2026-patch-tuesday-nemesiis-exchange/ | 📅 2026-12-09

- NemesIIS 的次生风险比 RCE 本身更黏：窃取的 machine key 在补丁之后仍然有效。只升级、不轮换密钥、不做主机取证，会被当成“已修复”。多家厂商称已观察到无差别喷洒。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.itpro.com/cybersecurity/attackers-are-spraying-the-internet-aggressively-security-agencies-issue-alert-over-critical-microsoft-net-flaw-as-experts-warn-of-active-exploitation | 📅 2026-12-10

- 欧盟委员会 12 月 8 日将 AWS 与 Microsoft Azure 指定为首批云“守门人”（DMA 定性路径，并非因为跨过用户数门槛）。两者有六个月合规期；Amazon 表示将上诉，上诉本身不暂停时钟。数据可移植与退出条款将影响多云与归档架构。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/ComplexD/status/2130681003182014874 | 📅 2026-12-09

- 预警优先级（防御，非利用）: 先轮换可能暴露的 Azure APIM/Key Vault 密钥并确认 Classic 层；Exchange OWA 按缓解项在 12 月 10 日前处理；给 ASP.NET machineKey 与 12 月 .NET Framework 补丁绑定轮换并取证；升级 Kubernetes 控制面到 1.35.12 / 1.36.8 / 1.37.4 或云厂商对应补丁；冻结 HashiCorp 自动升级并钉死 lock；优先处理暴露的 BIG-IP APM；Agent 默认不执行网页、计划或记忆中的 git/远程指令。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
