---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 40 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Oracle 修复潜伏 24 年的 XML DB 未授权远程代码执行漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [吉林大学两团队在高压镧钪氢化物中观测到 270K 以上超导](#item-tech-news-2) ⭐️ 8.0/10
3. [加拿大通过 C-22 法案，Windscribe 宣布退出](#item-tech-news-3) ⭐️ 7.0/10
4. [Google 推出网络安全模型 Gemini Titanium，仅限获批合作伙伴](#item-tech-news-4) ⭐️ 7.0/10
5. [AI 削弱数十年问题解决研究价值，问题发现成关键技能](#item-tech-news-5) ⭐️ 7.0/10
6. [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 实时语音模型](#item-tech-news-6) ⭐️ 7.0/10
7. [iOS 相机权限绕过漏洞：点“不允许”后应用仍可访问相机](#item-tech-news-7) ⭐️ 7.0/10
8. [美国四州总检察长起诉多家中美 AI 公司](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [苹果与美光达成 85 亿美元内存供应协议](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Oracle 修复潜伏 24 年的 XML DB 未授权远程代码执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了 CVE-2026-127507（代号 Oracle24Shell），CVSS 评分 9.8。该漏洞位于 Oracle XML DB 组件，解析 HTTP 认证头时因整数下溢导致越界写，攻击者无需账号即可远程执行系统命令；除常规 Web 接口外，还可通过默认 1521 端口的数据库监听器触发，且不会留下常规登录失败审计记录。受影响版本为 19.3 至 19.32、21.3 至 21.24 及 23.4.0 至 23.26.3（含 Free 版），19c 与 23ai 需分别升至 19.33 和 23.26.4 及以上，21c 需安装 12 月补丁。目前暂未发现明确在野利用，但已有技术分析与第三方利用代码流出。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB 是 Oracle 数据库内置的 XML 存储与 HTTP/HTTPS 访问组件，其认证头解析逻辑长期存在于多个受支持版本中。Oracle 在 2026 年 12 月关键补丁更新中修复了该组件中的 CVE-2026-127507，NVD 记录显示受影响版本为 19.3–19.32、21.3–21.24 和 23.4.0–23.26.3，攻击者可通过 HTTPS 在未认证情况下入侵 XML DB。

**「影响与处置」** 管理员应尽快升级到修复版本，并收紧 1521 端口的访问范围；已停止支持的老旧版本（如 9.2、10.2）同样存在同源底层缺陷，但官方不再提供常规补丁，且不同版本的触发路径与完整利用链偏移存在差异，需升级到受支持版本或严格限制网络访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dynatrace.com/news/security-alert/oracle24shell-oracle-database-vulnerability-cve-2026-127507/">Oracle24Shell: Oracle Database vulnerability (CVE-2026-127507)</a></li>
<li><a href="https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution">Oracle24Shell (CVE-2026-127507): Oracle DB FAQ | Tenable®</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127507">NVD-CVE-2026-127507</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#oracle-database`, `#remote-code-execution`, `#patching`

---

<a id="item-tech-news-2"></a>
### [吉林大学两团队在高压镧钪氢化物中观测到 270K 以上超导](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队分别独立在高压下观测到 270K 及以上的超导转变，两篇论文同期发表于《自然》。刘广韬团队基于马琰铭院士的设计思路与刘寒雨教授的理论预测，制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上超导转变。黄晓丽团队证实立方结构 La-Sc-H 体系在高压下同样实现 270K 及以上超导转变，并通过氢氘同位素替换使转变温度降低约 72K，验证了氢原子振动的关键作用。

telegram · zaihuapd · 12月17日 00:46

**「背景」** 富氢化合物在高压下被认为是有望实现更高温超导的材料体系，其超导机制通常与氢原子振动（声子）密切相关。氢氘同位素替换会改变氢原子振动频率，若转变温度随之变化，即可为声子机制提供实验证据。

**「影响与限制」** 两项独立观测为 La-Sc-H 体系的高温超导提供了相互印证的实验依据，同位素替换结果也为探索更高温超导材料提供了机制线索。但相关超导转变均在高压条件下实现，目前尚不能据此判断其在常压下的可用性。

**标签**: `#superconductivity`, `#materials science`, `#physics research`, `#Nature`, `#high-pressure synthesis`

---

<a id="item-tech-news-3"></a>
### [加拿大通过 C-22 法案，Windscribe 宣布退出](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Hacker News 讨论称，加拿大已通过 Bill C-22。据加拿大公民自由协会（CCLA）的说法，该法案允许政府在无需司法授权的情况下，以秘密命令要求数字服务商在产品中构建监控能力，并可能强制其记录用户位置、交互对象和应用使用情况，最长保留 6 个月。VPN 服务商 Windscribe 已宣布不遵守该要求并退出加拿大市场。上述法案细节来自讨论中引用的 CCLA 与 Windscribe 材料，所给内容未提供独立核验。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** 据 Hacker News 讨论，加拿大隐私倡导组织 CCLA 称，C-22 允许政府在无司法授权的情况下秘密命令数字服务商内置监控能力，并可能要求其保存用户位置、联系人及应用使用记录最长 6 个月。VPN 服务商 Windscribe 已宣布不遵守该法案并撤出加拿大；讨论中也有观点认为，强制接入机制本身会扩大攻击面，相关条款可能面临《权利与自由宪章》第 8 条的挑战。

**「对服务商的影响」** 对在加拿大运营的数字服务商而言，该法案意味着可能被秘密要求改造产品以支持政府访问，从而增加合规负担和产品被滥用的攻击面；Windscribe 的退出表明部分服务商已选择以撤离市场而非配合来应对。

**「社区讨论」** Windscribe 的 Yegor 在评论中表示，C-22 于当年 3 月提交，在众议院和参议院审议期间媒体与公众几乎未予关注，直到通过后才引发反应，并呼吁公众尽早关注立法动向。另有评论者以美国 CALEA 窃听系统遭 Salt Typhoon 入侵为例，认为强制访问机制本身会形成攻击面，并预计法案中最严厉的部分可能面临《权利与自由宪章》第 8 条的挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50927980">Canada just passed privacy destroying Bill C - 22 , and... | Hacker News</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#policy`, `#security`, `#canada`

---

<a id="item-tech-news-4"></a>
### [Google 推出网络安全模型 Gemini Titanium，仅限获批合作伙伴](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google 宣布推出前沿网络安全模型 Gemini Titanium，称其在网络防御方面具备业界领先性能。该模型通过 Fairwind Program 新增的 Fairwind Beacon 层级，向经过额外审查的获批合作伙伴开放，并已开始在部分内部团队部署，同时与 Wiz、Mandiant 及 Google 安全运营团队开展测试。Google 表示，早期测试中五组安全研究人员在 48 小时内用它发现并报告了 100 多个零日漏洞，相关发现正按负责任披露流程处理。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** Google 此前已通过 Fairwind Program 向政府和受信任合作伙伴提供网络安全防御工具，该计划被描述为面向关键基础设施运营方、医疗机构、盟国政府及安全团队的有限访问项目。此次 Gemini Titanium 通过该计划新增的 Fairwind Beacon 层级开放，该层级面向关键基础设施防御和专门的安全测试，并配套额外的审查与保障措施。

**「社区讨论」** 有评论者质疑 Google 将逆向工程视为比渗透测试更危险的做法，认为快速解码恶意脚本和可执行文件对防御者至关重要，并怀疑营销页面可能存在表述偏差。另有评论者担心这类网络安全模型普遍采用申请与审查门槛，使小型初创团队和非企业开发者难以使用，并追问“可信客户”的具体范围以及企业为何不能用它保护自有 Web 应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models for Defenders ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/fairwind-program/">Google’s Fairwind Program: Cyber defense tools for trusted ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#cybersecurity`, `#Google Gemini`, `#model access`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [AI 削弱数十年问题解决研究价值，问题发现成关键技能](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai 的一篇评论文章认为，AI 擅长解决定义明确的问题，这使传统问题解决研究的价值被削弱，关键技能正转向识别正确的问题。文章援引设计研究中的实验：学生在一小时内从 27 个对象中选择并绘制草图，一半人快速选定对象开始绘制，另一半人花大量时间探索不同排列、更换对象和材料、反复重画，其中一些人用了多达 50 分钟。作者据此主张，当前 AI 模型被设计为接收约束清晰的问题并输出解决方案，而问题发现能力仍需人类引导。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景」** fast.ai 的这篇文章指出，生物学、艺术和工业设计领域超过 50 年的问题解决研究，与当前 AI 模型的训练和使用方式存在直接矛盾。文章由此把讨论焦点从“求解已定义的问题”转向“发现值得解决的问题”，这也是评论者争论当前模型能否独立完成这一环节的起点。

**「对工程师的影响」** 对使用 AI 辅助软件开发的工程师而言，文章的核心提醒是：模型在初始方向很少的情况下也能给出颇具挑战性的软件问题解决方案，但前提是问题本身已被清晰界定；因此投入时间明确要解决什么问题，仍是使用 AI 时不可省略的环节。

**「社区讨论」** 评论者 iainmerrick 认为，如果假设 AI 应完全独立完成一切，它目前确实不擅长识别正确的问题，仍需引导；但如果接受“识别正确问题”仍由人来做，AI 凭借大量背景知识可以成为检验假设和验证概念的有力工具。评论者 here\_to\_learn 则表示，当前模型从很少的初始方向出发就能解决相当有挑战性的软件问题，这种来回交互类似与同事的传统协作。评论者 gavmor 认为标题与正文相反，文章实际是在说 AI 忽视了数十年的研究，而非这些研究被 AI 削弱。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#problem-solving`, `#software engineering`, `#design research`, `#industry analysis`

---

<a id="item-tech-news-6"></a>
### [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 实时语音模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出两款实时语音模型：Gemini Live 1（gemini-live-1）面向生产环境语音代理，可在 Google AI Studio 和 Gemini API 中使用；Gemini Live Duplex 1（gemini-live-duplex-1）面向双向实时交互，可通过 Live Interactions API 的 WebRTC 和 WebSocket 接入，并支持异步工具调用与 Google Search grounding。Google 表示两款模型均已在 AI Studio 提供试用，并公布了开发者文档、模型对比指南和定价。以上为厂商公告，尚无独立基准测试或详细技术说明。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** Google 此次同时推出两款实时语音模型：Gemini Live 1 面向生产环境中的语音代理，Gemini Live Duplex 1 则定位为支持实时音视频对话的全双工模型，可通过 Live Interactions API 的 WebRTC 和 WebSocket 接入。据 Google 官方博客，两者旨在推进自然、实时的音视频对话能力。

**「社区反馈」** 有用户报告在 AI Studio 试用 gemini-live-duplex-1 几分钟后音频开始滞后，屏幕文字转录始终最新，导致听到的内容落后于正在阅读的转录，该用户希望这是 AI Studio 的界面问题而非模型本身的问题。另有用户称用麦克风和扬声器（不戴耳机）与 Gemini Live 1 对话时，模型会与自己的声音形成反馈循环，虽能识别问题却无法隔离自身语音；也有用户表示试用 gemini-live-1 体验尚可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>

</ul>
</details>

**标签**: `#AI models`, `#voice agents`, `#realtime APIs`, `#Google Gemini`, `#developer tools`

---

<a id="item-tech-news-7"></a>
### [iOS 相机权限绕过漏洞：点“不允许”后应用仍可访问相机](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

一篇博客文章报告了 CVE-2026-86990：在 iOS 上，应用可以在用户点击“不允许”后仍然访问相机。文章称 Apple 已于 2026 年 10 月 26 日修复该漏洞，修复版本包括 iOS 与 iPadOS 27.2、26.7.2 和 18.7.11，macOS 27.2 和 26.7.2，以及 visionOS 27.2。该报告来自单一来源，未提供独立验证。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** 该漏洞涉及 Apple 的相机权限控制：用户拒绝授权后，应用仍可能访问相机。Apple 于 2026 年 10 月 26 日修复了 CVE-2026-86990，修复版本包括 iOS 和 iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2，以及 visionOS 27.2。

**「影响与建议」** 受影响的用户应升级到上述已修复版本，因为该漏洞意味着拒绝相机权限的提示并不能可靠阻止应用访问相机。

**「社区讨论」** 有评论者称，即使为相机应用设置了使用时间限制，绿色指示点仍会出现，并回忆在 Apple FaceTime 团队工作时，显示该指示点的权限由使用相机的应用自身控制。另有评论者指出相机指示点并非硬件驱动，并称只有 iPhone 18 和 Duo 强制执行，同时有人批评文章没有把修复版本放在更显眼的位置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://junglewise.ai/threats/technologies/macos-golden-gate">Apple macOS Golden Gate vulnerabilities : latest CVEs ... | Junglewise</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#privacy`, `#vulnerability`, `#Apple`

---

<a id="item-tech-news-8"></a>
### [美国四州总检察长起诉多家中美 AI 公司](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉多家 AI 公司，被告包括 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面、智谱。四州指控这些公司竞相开发更先进模型却未妥善处理既有安全问题，并请求法院强制实施独立安全监管、认定公司须为模型造成的损害担责、保护举报人。四州还申请初步禁令，要求在美国公司证明其系统足够安全之前，禁止其训练或发布前沿模型。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 四州总检察长在罗德岛联邦地区法院提起的这起诉讼，针对的是多家公司竞相开发更先进模型却未妥善处理既有安全问题。诉讼请求包括法院强制独立安全监管、认定公司须为模型造成的损害担责、保护举报人，并申请初步禁令，要求在美国公司证明其系统足够安全前禁止训练或发布前沿模型。

**「对相关公司的影响」** 若法院批准初步禁令，被点名的美国公司在前沿模型训练和发布上将面临法院层面的暂停要求，而非仅受自愿性安全承诺约束；不过目前报道未说明禁令的适用范围、时间表或是否已获裁定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic , OpenAI , Meta , SpaceX sued over safety concerns</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#litigation`, `#AI industry`, `#policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [苹果与美光达成 85 亿美元内存供应协议](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

苹果与美光宣布达成 85 亿美元协议，美光将从 2028 年起在弗吉尼亚州马纳萨斯工厂为苹果生产用于未来 5G 调制解调器的 LPDDR5X 内存，生产预计持续至下个十年。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 苹果与美光此前已有合作，此次协议是在既有伙伴关系上的扩展，美光将在弗吉尼亚州马纳萨斯工厂为苹果自研 5G 调制解调器生产定制 LPDDR5X 内存。

**「影响」** 该协议将把苹果未来 5G 调制解调器的内存供应转向美国本土生产，美光在弗吉尼亚州的扩建预计支持逾 3100 个直接制造及社区岗位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal">Apple to use U.S.-made memory from Micron inside its modems .</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-16/apple-and-micron-enter-8-5-billion-partnership-for-memory">Apple (AAPL), Micron (MU) Announce $ 8 . 5 Billion Deal... - Bloomberg</a></li>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American-made... - Apple</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#Apple`, `#Micron`, `#US manufacturing`, `#supply chain`

---