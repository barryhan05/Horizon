---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 41 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [堪萨斯州因 AI 网络攻击宣布紧急状态](#item-tech-news-3) ⭐️ 8.0/10
4. [SGLang v1.0.1 发布：新增多类模型支持与推理优化](#item-tech-news-4) ⭐️ 7.0/10
5. [Mistral 推出科学发现计划与紧凑型 nano 模型](#item-tech-news-5) ⭐️ 7.0/10
6. [Aurora Silicon 测试版将 Linux 带到 M1–M6 苹果芯片](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 开源密码学笔记，探索可验证下界](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax 与四家国产 EDA 企业合作，M4 完成百万门级芯片设计](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](#item-finance-news-1) ⭐️ 7.0/10
2. [标普将英伟达长期信用评级下调至 AA-，展望负面](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15 版，修复影响 3.4.0 以来所有版本的 CVE-2026-125632。该漏洞 CVSS 评分为 9.8，攻击者无需认证，每次请求最多可读取 8 KiB 服务器内存，可能窃取密码哈希，甚至接管域控制器。

telegram · zaihuapd · 12月22日 06:31

**「背景」** 该漏洞影响自 3.4.0 起的所有 Samba 版本，属于未认证即可触发的内存泄露问题。Samba 已为三个维护分支分别发布修复版本。

**「影响与处置」** 已泄露的密码在更新后仍然有效，疑遭攻击的管理员应更换相关密码。设置“restrict anonymous = 2”只能阻止匿名攻击，不能替代升级。

**标签**: `#security`, `#vulnerability`, `#Samba`, `#CVE`, `#patch management`

---

<a id="item-tech-news-2"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 发布 25.12.7，修复 uhttpd 中一个 CVSS 评分 9.8 的漏洞：能访问路由器网页界面的人无需登录即可用 root 身份执行命令。项目称相关代码可追溯到 2013 年，所有带 uhttpd-mod-ubus 的版本都受影响。默认防火墙不允许从互联网访问该服务，攻击者需处于可访问网页界面的网络；目前只在一个构建上演示了 root 执行。24.10 已停止支持，没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** 该漏洞位于 uhttpd 的 ubus JSON-RPC 端点（/ubus），由 uhttpd-mod-ubus 提供，LuCI 网页界面依赖它。安全公告指出，该端点的 list 方法在未认证的情况下即可响应，并存在堆损坏问题；修复已加入 OpenWrt 主分支和 25.12 分支。

**「影响」** 运行带 uhttpd-mod-ubus 的 OpenWrt 且网页界面可被局域网或已接入网络访问的设备，应升级到 25.12.7；仍在使用已停止支持的 24.10 的用户无法获得专门修复，需要迁移到受支持版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv">uhttpd : unauthenticated heap corruption in the ubus list method allows...</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#OpenWrt`, `#router firmware`, `#uhttpd`, `#patch release`

---

<a id="item-tech-news-3"></a>
### [堪萨斯州因 AI 网络攻击宣布紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 8.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态，并签署行政令，临时放宽失业金补报期限，以应对迫使失业保险系统下线的 AI 网络攻击。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日申领者的社会安全号码、银行账户等信息可能外泄。攻击已得到控制，但系统全面恢复时间尚未确定；行政令还称，30 多个州的失业保险系统受到此类攻击影响。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 堪萨斯州劳工部（KDOL）的失业保险系统负责处理失业金申领与资格认证，此次攻击迫使其下线，州长凯利在 12 月 21 日签署第 26-08 号行政令，临时豁免两周的补报期限，以便居民仍能领取应得福利。行政令同时称，30 多个州的失业保险系统受到此类攻击影响，但来源未说明攻击的具体技术手段或各州受影响程度。

**「影响」** 在 2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领过堪萨斯州失业金的个人，其社会安全号码和银行账户信息可能已外泄，需要关注后续通知并防范身份盗用与账户风险。由于系统仍处于下线状态且恢复时间未定，申领人应留意州劳工部发布的补报期限调整安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://amg-news.com/america-under-cyberattack-kansas-disaster-ai-attacks-30-states/">BREAKING! AMERICA UNDER CYBERATTACK — Kansas Declares...</a></li>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States, Sends Kansas Into State Of...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI security`, `#government systems`, `#data breach`, `#incident response`

---

<a id="item-tech-news-4"></a>
### [SGLang v1.0.1 发布：新增多类模型支持与推理优化](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 7.0/10

SGLang v1.0.1 已发布，包含来自 485 位贡献者的 2,256 个 PR，新增对 Qwen4-35B-A3B、Mistral-Large-4、Nemotron 3.5 系列、Vidu S3、Ideogram 4.6 等 LLM、VLM、重排、扩散和 VLA 模型的支持。该版本要求 PyTorch 2.15 与 CUDA 13.4，并调整了 Docker Hub 仓库布局：各平台使用独立仓库，nightly 构建不再与正式版本混放。发布说明还列出了多项推理优化，包括无需重训练的 \`--training-free-loop\`、NVFP4 在线量化、CUDA graph 预填充以及多款模型在特定硬件上的吞吐提升。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 是开源的大语言模型服务框架，v1.0.1 延续了其通过版本更新扩展模型覆盖面和推理后端能力的做法。此次发布同时改变了安装与部署方式：升级命令需指定 CUDA 13.4 的 PyTorch 索引，Docker 镜像也按 NVIDIA、AMD、Intel GPU、Intel CPU 和 Arm CPU 分仓库提供。

**「影响」** 使用旧 Docker 仓库或未指定 CUDA 13.4 索引的部署脚本需要更新，否则可能拉取不到对应镜像或安装失败。运行新模型或启用 \`--training-free-loop\`、\`--quantization nvfp4\_online\` 等功能的用户，也需按发布说明核对 PyTorch 与 CUDA 版本要求。

**标签**: `#LLM serving`, `#open source`, `#model support`, `#inference infrastructure`, `#release`

---

<a id="item-tech-news-5"></a>
### [Mistral 推出科学发现计划与紧凑型 nano 模型](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出面向科学研究的 Discovery 计划，将前沿 AI 模型与 CNRS、INRIA、CERN、ASML 和 Samsung 等研究机构及产业伙伴配对，并让这些机构最难的问题反馈到 Mistral 的研究中。该计划同时包含一个新发布的紧凑型“nano”模型，社区评论者对其在较小规模下表现出的能力表示关注。现有材料未提供该模型的参数规模、基准测试结果或开放权重许可的具体细节，因此这些能力目前主要来自社区使用者的主观评价。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral 此前已推出 Mistral 5 Nano 与 Flash 两款开放权重模型，其中 Nano 是与 NVIDIA 及 Nemotron Coalition 合作开发的 95B 参数（6.7B 激活）混合专家模型，面向高吞吐、低延迟和成本敏感场景。此次 Discovery 计划则把这类前沿模型与 CNRS、INRIA、CERN、ASML、Samsung 等机构的研究需求对接，社区讨论也将其与 OpenAI 的 Voyager 计划作比较。

**「影响」** 参与该计划的科研机构将获得 Mistral 前沿模型的合作接入，而 Mistral 则把科学和工业场景中的难题纳入自身研究反馈循环；对于希望采用非美国、非中国阵营模型的开发者，新 nano 模型提供了一个可测试的替代选项，但其实际性能与许可条件仍需以官方发布信息为准。

**「社区讨论」** 有评论者表示正在测试 nano 作为 Qwen 3.8 Flash Next 的替代方案，并认为 Mistral 的价值在于提供美国和中国两大阵营之外的开放权重选择；也有人称 nano 在相对小的规模下表现突出，并期待更大的 Mistral 5 模型。另有评论者指出该计划与 OpenAI 的 Voyager 项目相似，认为主要差异可能在于公众信任，但两者成效尚待观察。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>

</ul>
</details>

**标签**: `#AI`, `#Mistral`, `#open weights`, `#scientific research`, `#LLM`

---

<a id="item-tech-news-6"></a>
### [Aurora Silicon 测试版将 Linux 带到 M1–M6 苹果芯片](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 发布了测试版，为苹果 M1 至 M6 芯片的 Mac 提供 Linux 支持。该项目以 Omarchy 为基础，目前仍处于测试阶段，官方博客未披露具体的内核版本、驱动覆盖范围或性能数据。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Aurora Silicon 是一个为 Apple Silicon Mac 提供原生 Linux 支持的项目，其工作包括构建多个 Linux 发行版的安装器，并适配内核与驱动，使 Mac 的显示屏、扬声器和 Wi-Fi 可用。据 AppleInsider 报道，该项目于 12 月 22 日发布公开测试版，覆盖从 M1 到 M6 的多数 Apple Silicon Mac。

**「社区反馈」** 有评论者称已在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行 alpha 版本数月，认为日常使用可行、电池表现良好且深度睡眠可用，但 M3 机型的游戏表现仍有待优化；另一位在 M6 Mac Mini 上运行一两周的评论者表示过程并非毫无波折，但修复推进很快。也有评论者明确表示不会使用以 Omarchy 为基础的系统，并质疑 Asahi Linux 的发展前景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#ARM`, `#open source`, `#hardware support`

---

<a id="item-tech-news-7"></a>
### [Anthropic 开源密码学笔记，探索可验证下界](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 上发布了 crypto-notes 仓库，收录其研究笔记，主题是探索密码学函数的可验证下界。仓库中的示例定理指出，存在某个 c &gt; 0，使得对所有足够大的 n，存在一种公钥加密方案，使用需要 n 个门、破解需要超过 n\(log n\)^c 个门。评论者指出，这一示例的差距仅为 log\(n\)^c 因子，对实际密码学而言过弱；这些内容是研究笔记，而非突破性成果。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** 该仓库汇集的是密码学与复杂性理论研究笔记，重点在于探索密码函数的可验证下界，而非发布可直接使用的密码方案。评论中引用的示例定理只给出加密与破解之间相差 log\(n\)^c 因子的下界，并明确指出这一差距对实际密码学而言过弱。

**「社区讨论」** 评论者 madars 表示仓库自带的索引 Markdown 较为简陋，因此用 Gemini 生成了一个包含全文的可搜索索引；alexcarterhq 则用 6.3 Astra 为 221 篇笔记中的 187 篇生成了摘要。另有评论者 htrp 询问 Claude 是否会拒绝总结该仓库内容。

**标签**: `#cryptography`, `#AI research`, `#Anthropic`, `#formal verification`, `#open source`

---

<a id="item-tech-news-8"></a>
### [MiniMax 与四家国产 EDA 企业合作，M4 完成百万门级芯片设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 于 12 月 22 日宣布与四家国产 EDA 企业达成战略合作：与华大九天研发芯片设计智能体，与概伦电子、鸿芯微纳分别推进模拟和数字芯片设计，与芯和半导体探索封装方案。MiniMax 同时称，M4 模型已调用七款国产 EDA 工具，完成百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。该成果尚未流片签核，属于厂商公告，未提供具体技术细节。

telegram · zaihuapd · 12月22日 10:15

**「背景」** 电子设计自动化（EDA）工具是芯片从 RTL 设计到版图实现所依赖的工业软件，而大模型智能体要进入这一流程，需要能调用多款工具并完成长程设计任务。MiniMax 此次宣布的合作覆盖华大九天、概伦电子、鸿芯微纳和芯和半导体，分别对应芯片设计智能体、模拟与数字芯片设计以及封装方案等方向。

**「对设计流程的影响」** 若该流程可复现，芯片设计团队有望用大模型串联多家国产 EDA 工具完成从 RTL 到版图的早期设计；但公告未披露流片签核结果，实际可用性仍需后续验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261222A0AP4E00">MiniMax联手四家国产EDA企业 合作覆盖芯片设计等_腾讯新闻</a></li>
<li><a href="https://www.sohu.com/a/1118340594_121948415">MiniMax与四家EDA企业达成战略合作：芯片设计迈向智能化_国产_模拟_团...</a></li>
<li><a href="https://www.jiemian.com/article/15475015.html">MiniMax 与四家国产 EDA 企业达成战略合作，加速推进芯片设计智能化</a></li>

</ul>
</details>

**标签**: `#AI for EDA`, `#chip design`, `#LLM agents`, `#China semiconductor`, `#MiniMax`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

美国国会于 12 月 21 日通过《死亡押注法案》，禁止 Kalshi、Polymarket 等受美国商品期货交易委员会（CFTC）监管的预测市场提供涉及死亡、恐怖主义、暗杀、战争和美军行动的押注合约。

telegram · zaihuapd · 12月22日 10:32

**「背景」** 美国商品期货交易委员会（CFTC）此前已有权叫停违背公共利益的押注，新法将直接禁止涉及恐怖主义、暗杀、战争和美军行动的合约。

**「影响」** 受美国商品期货交易委员会（CFTC）监管的预测市场平台将不能再上架涉及死亡、恐怖主义、暗杀、战争和美军行动的合约，Kalshi、Polymarket 等平台的相关业务需相应调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c6y88941pj2vo">US passes bill to ban prediction market bets on death and war</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#regulation`, `#CFTC`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-2"></a>
### [标普将英伟达长期信用评级下调至 AA-，展望负面](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

标普全球评级 12 月 22 日将英伟达长期发行人信用评级从 AA 下调一档至 AA-，展望为负面，理由是内部控制存在重大缺陷、高管监督不足以及持续进行的调查。

telegram · zaihuapd · 12月23日 01:43

**「背景」** 标普表示，英伟达的业务和财务基本面依然强劲，但潜在的出口管制违规及相关调查带来信用下行风险；若调查结果显示公司声誉或业务前景严重受损，评级可能再次下调。

**标签**: `#Nvidia`, `#credit rating`, `#S&amp;P Global Ratings`, `#corporate governance`, `#export controls`

---