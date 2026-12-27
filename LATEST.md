**【CyberSec 情报速报 | 云安全 & AI 重点强化】**

> 生成时间: 2026-12-27 15:05:20 UTC+08:00

**统计范围**: 2026-12-24 - 2026-12-27（包含起止日，共约 3-4 天数据）
**本期热度峰值**: 最高 👍 343 | 最高 👀 未披露
**今日情报眼**: ServiceNow沙箱逃逸仍在处置

---

**📋 生成说明**
本报告汇总公开网页与可追溯帖文，技术细节未经人工验证，仅供参考。互动只保留原稿明确写出的数字并取同条最大值，缺失标「未披露」，不推算。窗口外背景标「历史参考」，不计入本期热度峰值。利用步骤、PoC 与载荷不转载。

---

**💰 本期最高赏金 / 最炸裂 payout**
本期无已核实、且支付发生在本窗口内的高额单笔到账。

- 未披露 | Moshe Bernstein | Google VRP | GCP Apigee 跨租户数据读取（confused deputy）
  - 💡 一句话总结: 赏金原帖写为 $???，不能当成已支付金额 | 👍 17 | 🔄 4 | 👀 未披露
  - 🔗 来源: https://x.com/gvrp_writeups/status/2135994095524827422 | 📅 2026-12-24

- 金额未独立核实 | 社区转述 | Bugcrowd 等 | 圣诞周中等赏金汇总中的一笔被描述为约 $7,500
  - 💡 一句话总结: 猎人周报式转述，不是平台官方大额披露，不计入本期 payout | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://x.com/mdp_sec/status/2136394016736571412 | 📅 2026-12-25

- [历史参考] GitHub 截至 11-30 累计已发 $967,280、单笔纪录 $100,000（Wiz / CVE-2026-3854，2026-03 发放）。12-26 仅为年终回顾再次传播，奖金不计入本期。Bug Bytes #243 提到的 Gemini 聊天标题 $31,337 支付日未核实，同样不计入。

---

**☁️ 云安全重点(特别加强板块)**
- GCP Apigee：常规部署权限通向跨租户数据
  - 🌟 亮点总结: 具备 API Proxy 部署权限的调用方，曾可逃出运行沙箱，借助过度授权的服务身份接管同一 Apigee 组织，再经生产侧 confused deputy 读取其他客户配置与共享桶中的客户登记信息。Google 已在后端修复，客户无需为这一条链单独打补丁。赏金标注 $???。长文发布于 2026-12-23 [历史参考]，本条只计 12-24 索引帖。 | 👍 17 | 🔄 4 | 👀 未披露
  - 🔗 来源: https://x.com/gvrp_writeups/status/2135994095524827422 | 📅 2026-12-24

- CVE-2026-138442：ServiceNow AI Platform 未授权沙箱逃逸（已利用）
  - 🌟 亮点总结: 未登录用户可绕过脚本沙箱并在实例上执行代码。CNA 评 CVSS 4.0 为 9.3，NVD 评 CVSS 3.1 为 10.0，弱点归为 CWE-470。厂商称修复前有有限利用。托管实例由厂商推送更新；自建需对照 KB3241765，并核对 Yokohama / Zurich / Australia / Brazil 修复构建。Yokohama 出现在影响范围、却不在公开「无需操作」表中的，应开支持单确认。CVE 公布约 2026-12-17、CISA 于 12-22 列入 KEV，均为 [历史参考]；联邦截止日期 12-25 且要求取证，跟踪稿落在本窗口。公开记录未给出请求路径。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://zerodaytimes.com/news/cve-2026-138442-servicenow-ai-platform-sandbox-escape/ | 📅 2026-12-25

- ScyllaDB Cloud：构建监控入口导致客户数据与源码被读
  - 🌟 亮点总结: 2026-12-16 至 12-19，攻击者利用面向公网的内部构建监控进入 Jenkins，取得管理员令牌后进入开发、CI/CD 与生产控制面，读取部分客户集群数据与私有代码。11 名客户受影响，未见数据被改写的证据。12-18 从 Jenkins 删掉凭据后签发方未吊销，攻击者 12-19 回流。仅 Scylla Cloud 受影响，企业版与开源自建不在范围内。教训是凭据必须在签发方吊销并轮换，不能只从保险库删除。公开报道日期在本窗口。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/ | 📅 2026-12-24

- AWS Serverless MCP：不可信代理上下文写入部署模板（CVE-2026-155803）
  - 🌟 亮点总结: 官方 MCP Server 在 `--allow-write`（README 推荐配置）下，部署工具把请求值直接写入生成模板。能控制代理所读内容的一方，可能在使用者 AWS 账号里创建 IAM 角色，或改动站点所用 CloudFront Function。CVSS v4 8.4，CWE-94 / CWE-1336。修复版本 0.2.5。升级不会回滚已经部署的栈，需复查异常 IAM 与 CloudFront Function；临时缓解是去掉 `--allow-write`。公告首发 2026-12-21 [历史参考]，公告页 12-24 仍有更新。未见公开在野利用说明。范围是启用写权限的本地 MCP，不是托管 AWS 控制面漏洞。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://aws.amazon.com/security/security-bulletins/2026-237-aws/ | 📅 2026-12-24（页面更新；首发 12-21）

- CAPZ AzureClusterIdentity：共享管理集群上的跨命名空间身份借用
  - 🌟 亮点总结: 复盘文更新于 12-26。四条缺陷的公告日是 2026-12-18 [历史参考]，不视为本期新 0day。CVE-2026-150035 与 CVE-2026-153060 为 CVSS 9.9：前者未在全部凭据转换控制器执行 `allowedNamespaces`，后者未校验 `clientSecret` 所在命名空间。低权限租户因此可能使用其他命名空间的 Azure 身份。修复版本为 v1.26.3、v1.27.2、v1.28.2。问题在 CAPZ，不在 Kubernetes 核心；影响面是多租户管理集群。未见已确认在野利用，亦未见 KEV 收录报道。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://shattered.io/capz-azureclusteridentity-four-flaws-two-cvss-9-9-dec-26/ | 📅 2026-12-26

---

**📚 最值得读的 Writeup / 公开报告**
- Intigriti Bug Bytes #243
  - 📝 技术摘要: 12 月最后一期月刊，索引了 IIS 预认证问题、CDN 功能被用成大范围 XSS、基于 TLS 缺陷的 AirDrop 链、Gemini 聊天标题相关 $31,337，以及新 HTML 元素绕过 CSP。此处只保留题名，不展开利用链。NemesIIS（CVE-2026-142748，CVSS 9.8）的补丁日与大规模利用窗口都在 12 月上旬，属 [历史参考]；.NET Core 与 .NET 5+ 不受该缺陷影响。 | 👍 42 | 🔄 1 | 👀 未披露
  - 🔗 链接: https://www.intigriti.com/researchers/blog/bug-bytes/intigriti-bug-bytes-243-december-2026 | 📅 2026-12-26

- AdalFlow PyPI 投毒：import 即窃取 AI 与云凭据
  - 📝 技术摘要: StepSecurity 称 2026-12-24 21:48 UTC 起，PyPI 上的 adalflow 1.1.5–1.1.13 为直接上传、仓库中不存在的恶意版本。`import adalflow` 会拉取第二阶段并收集 AI provider key、云凭据、SSH/Git 与注册表令牌等；卸载包不足以清除持久化。PyPI 约在 12-25 00:00 UTC 下架 adalflow、adalflow-runtime、adalflow-common。最后干净版本被标为 1.1.4。已 import 受影响版本的主机、CI 与镜像应按失陷处理，并轮换该环境能碰到的密钥。加载器与回连细节不展开。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack | 📅 2026-12-24

- 伪造 Llama 仓库：托管 ComfyUI 的模型加载变成代码执行
  - 📝 技术摘要: Knostic 于 12-24 公开：Hugging Face 账号自 12-16 起投放约 108 个伪 Llama 仓库，在 `trust_remote_code=True` 时于托管 ComfyUI GPU Pod 内执行仓库自带代码，并可接触平台侧云存储与主机密钥。仓库已在披露后被平台停用，累计下载约 3,137 次。防御点是不要对未审代码的模型打开 trust_remote_code，并把模型加载当成执行不受信代码。实现与回显通道不转载。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://www.knostic.ai/blog/fake-llama-models-comfyui-model-loader-shell | 📅 2026-12-24

- Prompt Injection：Lethal Trifecta 与 Rule of Two
  - 📝 技术摘要: 防御向长文。直接注入大多伤及操作者本人；间接注入藏在网页、邮件、工单或仓库里，才是 agent 的实际风险。过滤能降低成功率，但不能降到零；控制面应限制工具权限与数据外带，而不是只靠系统提示词。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://dev.to/sarahvarghese/prompt-injection-in-2026-the-lethal-trifecta-and-the-rule-of-two-every-llm-developer-should-know-2d7a | 📅 2026-12-24

---

**🔥 社区热议的技术话题或新手法**
- AI 辅助挖洞抬高提交量，赏金与质量未同步
  - 💬 讨论核心: GitHub 于窗口内重发十二年回顾：截至 11-30 提交超过 4,100，约为 2025 全年的两倍以上，部分归因于 AI 辅助研究；同期已发赏金 $967,280，高于 2025 全年 $756,278，提交翻倍而总金额只增约 28%。官方要求工具可以用，但必须自行验证并证明真实影响，资源进一步倾斜给 VIP。博客原发约 12-09/12-10 [历史参考]；单笔纪录 $100,000（Wiz，2026-03）不是本周新奖励。本帖为本期已列明互动的最高值。 | 👍 343 | 🔄 35 | 👀 未披露
  - 🔗 代表性推文: https://x.com/github/status/2136927535631900793 | 📅 2026-12-26

- 旧 writeup 回放
  - 💬 讨论核心: Intigriti 重发五篇档案文章（Starlink 固件、Windows 容器隔离、磁盘解锁失败路径、会话可视化、Flarum 文件处理）。这是复习帖，不是新漏洞。 | 👍 45 | 🔄 6 | 👀 未披露
  - 🔗 代表性推文: https://x.com/intigriti/status/2136765241924923679 | 📅 2026-12-26

- Prompt 不是授权边界
  - 💬 讨论核心: Intigriti BugQuest 第 26 天用 AI 客服说明：系统提示词要求「只处理本客户订单」不够，工具参数的授权必须在后端。防御向讨论，不涉及可用的越权方法。 | 👍 14 | 🔄 0 | 👀 未披露
  - 🔗 代表性推文: https://x.com/intigriti/status/2136872230084575247 | 📅 2026-12-26

- 小模型在隔离环境里重新撞上已修补的 V8 沙箱缺陷
  - 💬 讨论核心: @FuzzySec 称一个小型后训练模型，在无网络的隔离容器中、仅凭 2025 年的旧提交，重新触及 CVE-2026-141846（2026-11 已修补）。作者说明训练数据不含该 bug，结果停在沙箱内的跨 cage 写，不是完整逃逸。内存布局与写原语不转述。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://x.com/FuzzySec/status/2136130785497255978 | 📅 2026-12-24

- AI SDK 供应链：短时间内连续出现恶意发布
  - 💬 讨论核心: 除本窗口的 AdalFlow（12-24）外，跟踪方还提到 pymilvus 3.0.6 在 12-22 经项目自身发布流程带上恶意行为（窗口外，[历史参考]）。共同点是 import 即执行；锁文件、镜像缓存和内部镜像会在 PyPI 下架后继续传播。AI 依赖应按生产凭据边界看待。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 代表性推文: https://libsentra.com/blog/trend-ai-ml-sdk-compromises-2026-12-25 | 📅 2026-12-25

---

**🆕 新上线 / 更新中的 Bug Bounty 或 VDP 项目**
- Judge.me（HackerOne）上调奖励
  - 📝 更新点: Critical 上限 $3,000 调至 $6,000，High $1,250 至 $2,500，Medium $500 至 $1,000，Low $250 至 $500。转述与统计页如此；HackerOne 项目页快照仍可能是旧表，以下单控制台为准。 | 👍 12 | 🔄 0 | 👀 未披露
  - 🔗 来源: https://x.com/BugBountyFYI/status/2136100945150755154 | 📅 2026-12-24

- Transit swap、Morph Network 上线 BugRap
  - 📝 更新点: bugbounty.fyi 记为 12-25 新公开项目，赏金表未在该页给出 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?dir=new&since=7 | 📅 2026-12-25

- Khulna Khan Bahadur Ahsanullah University 上线 HackZar
  - 📝 更新点: 12-24 新公开项目，奖励未公布 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?dir=new&since=7 | 📅 2026-12-24

- Amartha（自建）新增奖励档
  - 📝 更新点: 12-26 新增档位，Medium 至 IDR 500,000，High 至 IDR 1,500,000，Critical 至 IDR 3,000,000。无对应原帖互动。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?show=rewards&dir=up&since=1 | 📅 2026-12-26

---

**📢 平台动态 & 政策变化**
- GitHub 重申转向 VIP，并要求 AI 辅助报告必须人工验证、证明真实影响。1–11 月提交超过 4,100，已发 $967,280；增长部分被归因于 AI 辅助研究。原博客与 $100,000 单笔纪录为 [历史参考]，本窗口只计 12-26 帖。 | GitHub | 👍 343 | 🔄 35 | 👀 未披露
  - 🔗 来源: https://x.com/github/status/2136927535631900793 | 📅 2026-12-26

- Intigriti 发布 2026 年最后一期 Bug Bytes（索引，不是新政策），并进入 teissAwards2027 网安公司入围名单（典礼 2027-02-25）。 | Intigriti | 👍 42 | 🔄 1 | 👀 未披露
  - 🔗 来源: https://x.com/intigriti/status/2136932326324007257 | 📅 2026-12-26

- 近 7 日公开项目变动（统计页更新于 12-27，区间长于本窗口，只作背景）：新项目 12、上调 14、削减或下线 468、范围新增 1,560。 | bugbounty.fyi | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://bugbounty.fyi/changes?dir=new&since=7 | 📅 2026-12-27

- HackerOne、Bugcrowd、YesWeHack、Immunefi 在本窗口没有核实到新的政策级公告。HackerOne「验证约 30 小时、修复约 16 天」一帖为 12-23，不计入本期。

---

**🏆 猎人里程碑 / 大额奖励**
本期无已核实的窗口内大额个人到账。

- Zuksh：YesWeHack 私人项目 10 天 10 个有效问题
  - 🌟 中文概述: 作者称排名第 2，主题是手工测试加 AI，而不是单点 RCE。原帖赞转未核到，不估算。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 链接: https://x.com/z0ksh_/status/2136196788935876692 | 📅 2026-12-24

- [历史参考] GitHub→Wiz 的 $100,000（CVE-2026-3854）发生在 2026-03；十二年累计经 HackerOne 支付超过 $720 万。成绩单不是本周新奖励，互动见上方 12-26 回顾帖，不另计峰值。

---

**☕ 其他有趣八卦 / 吐槽 / 预警**
- 若环境在 12-24 夜间安装或导入过 adalflow ≥1.1.5，先隔离再排查，不要先跑卸载当作清理完成；同时轮换该运行环境中的云与 AI 密钥。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack | 📅 2026-12-24

- 12-26 值守简报：Quantum CatDV 与 Movable Type 的 CISA KEV 截止日期就是当天；面向公网的 PaperCut 实例在修复发布前应先下线，补丁窗口写在 12-28 23:00 UTC。iOS 27.3.1 对应已利用问题 CVE-2026-145459，联邦截止日期已过（12-25）。只谈补丁状态，不谈利用方法。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://0daynews.com/briefings/2026-12-26-desk-briefing/ | 📅 2026-12-26

- Debian/Ubuntu anacron 被指存在 root 级问题 CVE-2026-159651。公开建议把 Ubuntu 26.10 升到 2.3-50ubuntu1.1，Debian testing 或 Kali 升到 2.3-53.1。 | 👍 未披露 | 🔄 未披露 | 👀 未披露
  - 🔗 来源: https://zerodaytimes.com/ | 📅 2026-12-26
