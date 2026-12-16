---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 42 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [研究者因未获苹果回应公开 iOS 零日漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Rtings 发现 LG 电视固件针对其测试内容改变行为](#item-tech-news-2) ⭐️ 7.0/10
3. [Anthropic 与 OpenAI Go SDK 致二进制膨胀约 75 MB](#item-tech-news-3) ⭐️ 7.0/10
4. [Go 项目要求贡献者先自审并理解 LLM 辅助代码](#item-tech-news-4) ⭐️ 7.0/10
5. [ZRuby：用 Zig 编写的实验性 Ruby 实现](#item-tech-news-5) ⭐️ 7.0/10
6. [Comma.ai 发布 OpenPilot 1.0 端到端驾驶辅助版本](#item-tech-news-6) ⭐️ 7.0/10
7. [Datasette Agent 新增 Fly Sprites 沙箱代码执行插件](#item-tech-news-7) ⭐️ 7.0/10
8. [iOS 27.3 致 iCloud 私人中继再次泄露 IP 地址](#item-tech-news-8) ⭐️ 7.0/10
9. [谷歌发布 Gemini Decision 2 与 Lyria 4](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [AMD MI355X 多节点分离式推理扩展 Kimi K3.1 Pro](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [纽约联储主席威廉姆斯：明年可能进一步加息，AI 推高通胀](#item-finance-news-1) ⭐️ 8.0/10
2. [英伟达股价 49 个交易日腰斩，市值蒸发约 2.9 万亿美元](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究者因未获苹果回应公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

一名安全研究者公开释放了一个 iOS 零日漏洞，称在向苹果报告后未收到回应。该披露声称，任意应用可能无需权限或授权即可访问其他应用及 Apple Photos、Apple Files 等默认应用的数据，且 Lockdown Mode、卸载快捷指令或禁用 Siri 均无法缓解。研究者表示自己未反复跟进，并认为苹果有足够资源处理漏洞赏金报告。该漏洞的完整影响范围尚未在现有材料中得到独立验证。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景」** 该漏洞名为 hotd0g，研究者 lostfnm 称其利用 iOS 的 NSURL bookmark 数据（一种记录表）解析书签指向并返回带沙盒扩展的 URL，从而让恶意应用访问或修改其他应用的私有数据。据 AppleInsider 报道，研究者称在通知 Apple 近五个月后才公开披露；研究者本人在讨论中表示，他认为 Apple 有足够资源处理漏洞赏金报告，因此没有持续跟进催促。

**「影响与应对」** 若该跨应用数据访问声明成立，受影响用户需注意设备上安装的第三方应用可能读取其他应用数据，而现有隐私权限和 Lockdown Mode 未必提供防护；在苹果确认或发布修复前，避免在设备上存放敏感文件是评论者提出的保守做法。

**「社区讨论」** 评论者质疑苹果为何保持沉默，并认为应支付漏洞赏金并致歉；也有人将此次公开披露类比为历史上通过公开漏洞推动系统安全改进的做法。另有评论将问题归因于苹果在 AI 与 Siri 方面的整体执行不力，但这属于个人观点而非已证实事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm / hotd 0 g · GitHub</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day disclosure`, `#Apple`, `#bug bounty`, `#mobile security`

---

<a id="item-tech-news-2"></a>
### [Rtings 发现 LG 电视固件针对其测试内容改变行为](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings 发现 LG 电视固件中包含检测其测试内容并改变行为的代码，LG 随后发布了固件更新。据社区评论引述的 Rtings 更新，LG 于 12 月 1 日发布 43.22.38 版固件，Rtings 测试后认为该更新修复了真实内容播放时的 judder，且固件中的 judder 功能不再引用 RTINGS；但 SDR 亮度和白平衡功能仍引用 RTINGS，Rtings 将对受影响电视重新测试 judder 并更新评测。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**「背景」** Rtings 的评测长期被电视厂商用作画质与运动处理的参考，其测试内容也因此成为固件优化的目标。外部报道称，Rtings 在 LG、三星、TCL 和海信的电视固件中发现了对自身测试的引用，其中 LG 的代码会识别 Rtings 的 judder 测试并仅在测试中改善表现。

**「影响」** 受影响电视的评测结果需要重新验证，因为固件中仍有 SDR 亮度和白平衡功能引用 RTINGS，Rtings 表示会重测 judder 并更新评测。

**「社区讨论」** 部分评论者质疑相关测试本身是否合理，认为要求电视识别经放大的 480p 内容再降采样并用不同算法重新放大并不现实，也有评论者认为电视在测试中失败反而可能更好。另有评论者追问 LG 电视为何只在识别测试视频时才能实现 25 帧率，并讨论此类行为是否构成欺诈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Busted-LG-TV-knows-when-it-s-being-tested-only-fixes-stuttery-motion-for-Rtings-test.1479829.0.html">Busted: LG TV knows when it&#x27;s being tested, only fixes ...</a></li>
<li><a href="https://videocardz.com/newz/rtings-discovers-tv-firmware-designed-to-recognize-its-review-test-patterns">RTINGS discovers TV firmware designed to recognize its review ...</a></li>
<li><a href="https://cybernews.com/tech/tv-firmware-gaming-rtings-performance-benchmarks/">TV firmware benchmark tweaks found by RTINGS | Cybernews</a></li>

</ul>
</details>

**标签**: `#benchmarking`, `#consumer-hardware`, `#firmware`, `#industry-ethics`, `#display-technology`

---

<a id="item-tech-news-3"></a>
### [Anthropic 与 OpenAI Go SDK 致二进制膨胀约 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

一名开发者分析发现，同时引入 Anthropic 和 OpenAI 的 Go SDK 会让二进制文件增大约 75 MB，根因是死代码裁剪被禁用，具体涉及 html/template、gRPC 的 x/net/trace 以及反射等机制。OpenAI 的一名 API 维护者在评论中确认了该问题，并表示已提交修复，立即将二进制体积削减 20%，同时正在评估进一步缩减方案，包括仅面向 Responses API 的独立包。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景」** Go 编译器通常会通过死代码消除移除未使用的函数，但某些依赖会阻止这一优化，导致最终二进制文件保留大量本可删除的代码。此次分析针对 Anthropic 和 OpenAI 的官方 Go SDK，指出 \`html/template\`、gRPC 的 \`x/net/trace\` 以及反射等机制会禁用方法裁剪，从而造成约 75 MB 的体积膨胀。

**「影响」** 对使用这些 SDK 的 Go 开发者而言，二进制体积膨胀会直接影响分发体积与下载成本；OpenAI 已落地的 20% 缩减可立即受益，但其余裁剪障碍（如 html/template 与 gRPC 依赖）仍需开发者自行排查或等待后续修复。

**「社区讨论」** 有开发者报告在包含多个 SDK 的 Go 桌面应用中，除 html/template 外还有 gRPC 的 x/net/trace 和 GUI 框架的反射等共四处因素阻碍方法裁剪，但通过处理将各平台下载体积控制在约 30 MB。另有观点主张直接调用 REST API 而非使用 SDK，称自建七家提供商的流式调用仅约 4,331 行代码、增加约 0.2 MB，并有人指出 OpenAI 的 Python 与 .NET SDK 也存在安装缓慢或功能滞后的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/openai-go">GitHub - openai/openai-go: The official Go library for the ...</a></li>

</ul>
</details>

**标签**: `#Go`, `#SDK`, `#binary size`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-4"></a>
### [Go 项目要求贡献者先自审并理解 LLM 辅助代码](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 项目在官方博客中表示，今后将要求贡献者在请求维护者审查代码或缺陷报告之前，先自行审查并完全理解自己的贡献，包括借助 LLM 生成的代码。该声明针对 LLM 辅助贡献日益普遍的情况，明确了作者责任，但并未禁止使用 AI 工具。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** Go 项目此前并未就 LLM 辅助贡献给出统一预期，此次官方博客首次明确要求贡献者在请求维护者审查代码或缺陷报告前，先自行审查并完全理解其提交内容。这一表态出现在 LLM 生成代码日益普遍、开源维护者审查负担上升的背景下，也与其他项目（如维基百科对 LLM 生成内容的识别与删除规则）的应对思路形成对照。

**「对贡献者的影响」** 贡献者需要在使用 LLM 后自行验证并理解提交内容，再向 Go 维护者发起审查请求；评论者指出，该政策方向合理，但缺乏明确的执行机制，难以判断贡献者是否真正理解代码。

**「社区讨论」** 有评论者认为这一要求宽松合理，但担心维护者仍需先投入时间审查才能识别低质量提交，因此审查流程可能需要更自上而下。另有观点认为，基础开源基础设施与面向用户的应用在 AI 代码上正出现明显分化，前者更强调审查与谨慎，后者则可能走向“软件工厂”式开发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing">Wikipedia:Signs of AI writing - Wikipedia</a></li>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>

</ul>
</details>

**标签**: `#open source`, `#Go`, `#LLM-assisted coding`, `#code review`, `#developer policy`

---

<a id="item-tech-news-5"></a>
### [ZRuby：用 Zig 编写的实验性 Ruby 实现](https://github.com/tenderlove/zruby) ⭐️ 7.0/10

Aaron Patterson（tenderlove）在 GitHub 上发布了 ZRuby，一个用 Zig 编写的实验性 Ruby 实现。他在讨论中说明这是一个业余项目，并在 Zig 论坛上发布了路线图，计划在假期期间撰写更详细的说明。目前没有公开的性能数据或采用情况，项目仍处于早期阶段。

hackernews · ksec · 12月15日 15:31 · [社区讨论](https://news.ycombinator.com/item?id=50906148)

**「项目背景」** ZRuby 是 Aaron Patterson（tenderlove）发起的实验性 Ruby 实现，作者在讨论中明确称其为业余项目，并已在 Zig 论坛发布路线图。据项目 README 及 Ruby Weekly 的介绍，它基于 Prism 解析器和 MMTk 垃圾回收器，目标对齐 Ruby master（当前为 4.1），目前可运行 Ruby 4.1 的相当一部分子集；作者最初是为了试验编译器技术，之后再用于 ZJIT。

**「社区讨论」** 有评论者指出 ZRuby 的架构是混合语言：解析器用 C 编写，垃圾回收器用 Rust 实现，主体则是 Zig。另一位评论者提出了一种分阶段策略，包括先支持约 95%–99% 的 Ruby 特性、为被排除的慢特性提供更快的替代方案，以及类似 JavaScript 生态中 patch-package 的迁移工具。还有人提到项目仓库中的 VOUCHER 文件，并表示想了解它在实践中如何运作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/tenderlove/zruby">GitHub - tenderlove/zruby: A Ruby implementation in Zig</a></li>
<li><a href="https://www.indiekings.com/2026/12/zruby-tenderlove-explained.html">zruby: Aaron Patterson&#x27;s Ruby Implementation in Zig, Explained</a></li>
<li><a href="https://rubyweekly.com/issues/830">Issue #830: Tenderlove builds a Ruby in Zig — Ruby Weekly</a></li>

</ul>
</details>

**标签**: `#ruby`, `#zig`, `#language-implementations`, `#open-source`, `#compilers`

---

<a id="item-tech-news-6"></a>
### [Comma.ai 发布 OpenPilot 1.0 端到端驾驶辅助版本](https://blog.comma.ai/openpilot1.0/) ⭐️ 7.0/10

Comma.ai 宣布推出 OpenPilot 1.0，这是一个端到端学习的驾驶辅助版本，公司称其模型基于 1000 万分钟人类驾驶数据训练。该消息来自厂商博客，目前没有提供独立验证的性能或安全数据，相关安全记录问题仍未解决。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** OpenPilot 是 comma.ai 的开源驾驶辅助系统，此前已通过多个版本迭代，并支持多代硬件。此次 1.0 版本的关键变化是首次让转向、油门和刹车统一由一个端到端学习的驾驶模型输出，该模型基于 1000 万分钟人类驾驶数据训练。

**「对用户与监管的影响」** 美国国家公路交通安全管理局（NHTSA）已于 2026 年 9 月 24 日对 comma.ai 的后装驾驶辅助设备启动正式初步评估，调查五起车辆撞上同车道静止或慢速车辆的事故，其中两起造成三人死亡。对于使用 OpenPilot 的车主，这意味着该系统的实际安全表现仍处于监管审查之中，在评估结论公布前不宜将其视为可替代人工监控的自动驾驶功能。

**「社区讨论」** 有用户表示，Comma 在走走停停的高速通勤中显著改善了体验，并称自己使用约六年、跨越三代硬件，因此只购买受支持的车型。也有评论者质疑 1000 万分钟训练数据不足以覆盖边缘情况，并援引 NHTSA 文件称相关系统已涉及至少两起事故和三人死亡；另有用户建议先将其作为面向人类驾驶员的驾驶教练，而不是直接用于载有儿童的自动驾驶。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>
<li><a href="https://blog.comma.ai/1.0release/">openpilot 1 . 0 : Release Notes - comma . ai blog</a></li>
<li><a href="https://electrek.co/2026/09/24/comma-ai-openpilot-nhtsa-investigation-crashes/">NHTSA investigates comma . ai &#x27;s openpilot over 5 crashes ... | Electrek</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>
<li><a href="https://cyber-ivy.com/en/articles/nhtsa-comma-ai-openpilot-toedliche-unfaelle-2026">NHTSA investigates Comma . ai after fatal crashes | Cyber Ivy</a></li>

</ul>
</details>

**标签**: `#open-source`, `#autonomous-driving`, `#machine-learning`, `#embedded-systems`, `#safety`

---

<a id="item-tech-news-7"></a>
### [Datasette Agent 新增 Fly Sprites 沙箱代码执行插件](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Simon Willison 发布开源插件 datasette-agent-sandbox-sprites，演示如何用 Fly.io 当天发布的 Sprites 2.0 为 Datasette Agent 提供沙箱化代码执行，以支持仅靠 SQL 无法完成的任意数据导入和清理操作。该插件是作者计划中的通用 datasette-agent-sandbox 抽象的首个后端。作者声明过去曾获 Fly.io 赞助，但本次视频未获报酬。

rss · Simon Willison · 12月15日 23:54

**「背景」** Datasette Agent 此前只能通过 SQL 查询处理数据，而任意数据导入和清理往往需要执行代码。Fly.io 的 Sprites 提供硬件隔离的 Linux 微虚拟机，可持久或一次性使用，并支持整个环境的检查点与恢复；作者在 1 月曾介绍过该产品，此次演示的插件是计划中的通用沙箱抽象的首个后端。

**「影响」** 对需要让 Datasette Agent 执行导入或清理脚本的用户，该插件提供了可替换的沙箱后端；由于通用抽象尚在规划中，目前只有 Sprites 这一种实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fly.io/sprites/">Sprites by Fly.io | Linux computers for agents</a></li>

</ul>
</details>

**标签**: `#sandboxing`, `#Datasette`, `#AI agents`, `#open source`, `#Fly.io`

---

<a id="item-tech-news-8"></a>
### [iOS 27.3 致 iCloud 私人中继再次泄露 IP 地址](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

安全研究团队 Mysk 报告，iOS 27.3 更新使此前已修复的 iCloud 私人中继漏洞重现：WebTransport 会绕过中继直接建立连接，从而泄露用户 IP 地址。苹果此次改动本意是让 WebTransport 遵循代理配置，在没有兼容代理服务器时连接失败而非绕过代理，但同一改动也绕开了私人中继。Mysk 推测，部分原修复提交未进入处理代理配置改动的同一分支。

telegram · zaihuapd · 12月15日 13:39

**「背景」** iCloud 私人中继是苹果为 Safari 浏览流量提供的中继服务，旨在隐藏用户真实 IP 地址。据 CNET 报道，WebTransport 绕过中继的问题此前已在 iOS 26.6.1 中修复，而 iOS 27.3 再次出现该问题。

**「影响」** 使用 iCloud 私人中继的 iOS 27.3 用户，在访问使用 WebTransport 的服务时可能暴露真实 IP 地址，削弱该功能原本提供的隐私保护；在苹果修复前，依赖该功能隐藏来源地址的用户需留意这一风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnet.com/tech/mobile/ios-27-3-icloud-private-relay-leak/">iOS 27.3 Springs a Familiar Leak: iCloud Private Relay Not ...</a></li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#iOS`, `#networking`, `#Apple`

---

<a id="item-tech-news-9"></a>
### [谷歌发布 Gemini Decision 2 与 Lyria 4](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 7.0/10

谷歌发布决策模型 Gemini Decision 2，称其提升了多模态与长文本任务的判断准确率，并缩短批量评估耗时。该模型在 Artificial Analysis 决策指数上的得分从上代的 66 分升至 79 分，API 端到端延迟降至 120 至 170 毫秒；单次请求可针对同一份材料评估数百个问题，共享输入只计费一次，输入价格仍为每百万 Token 0.10 美元，输出免费。同日推出的音乐模型 Lyria 4 支持先按时间轴规划各段的速度、配器和歌词，再生成 45 秒至 5 分钟的歌曲，输出采样率为 48 kHz。

telegram · zaihuapd · 12月16日 05:08

**「背景」** 谷歌此前已推出面向决策任务的 Gemini Decision 系列模型，本次发布的 Gemini Decision 2 是该系列的新一代版本，官方称其在 Artificial Analysis 决策指数上较上一代提升 13 分，并保持每百万输入 Token 0.10 美元的价格。Lyria 4 则针对早期音乐生成模型修改局部内容时需重新生成整首歌的限制，改为先按时间轴规划再生成音频。

**「影响」** Lyria 4 允许用对话指令改写一段歌词、替换单件乐器或保留原唱重编伴奏，也可把 15 秒哼唱扩展成完整歌曲，从而避免早期模型修改局部时需重新生成整首歌的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2 : A frontier decision model</a></li>

</ul>
</details>

**标签**: `#Google`, `#Gemini`, `#AI models`, `#multimodal`, `#music generation`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [AMD MI355X 多节点分离式推理扩展 Kimi K3.1 Pro](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** 多轮智能体工作负载（如 AgentX）需要在 100K+ token 历史中反复回放，同时保持快速流式生成，因此服务成本取决于每 GPU 小时产出的可用 token 与芯片小时成本之比。Kimi K3.1 Pro 是 2.8T 参数、约 104B 激活、1M 上下文的混合 MoE 模型，每个会话同时耦合稀疏注意力 KV 页、线性循环状态和投机解码器滑动窗口 KV；单节点 MI355X 将 prefill 与 decode 绑在同一 8-GPU 节点上，迫使两阶段共享并行布局和 HBM 池，低并发时算力闲置，高并发多轮负载下 KV 容量耗尽。

**「方案」** 作者在 vLLM 中采用多节点分离式推理（DI），把 prefill 与 decode 拆到不同 8-GPU 节点，并按负载区间调整 P:D 比例与并行方式。所有 prefill 节点运行 TP8、DCP8 与 MegaMoE EP8，通过 MoRI-IO 以 RDMA WRITE 推送新 KV；decode 分为两类：低 ITL 区间（c8–c16）用 TP8/DCP1、草稿 K=7 和持久化 FlyDSL MonoKernels，吞吐区间（c48–c264）用 TP8/DCP8、K=4 及融合 FlyDSL、RecoverSSM 与 DCP 多流。DCP8→DCP1 的转换通过同轨 MoRI-IO 传输加节点内 xGMI 广播完成，隔离 A/B 中 decode ITL 从 3.20 ms 降至 2.93 ms，代价是 P90 TTFT 从 1.96 s 升至 2.41 s。吞吐区间把每节点约 1.8 TB 主机 DRAM（2P3D 共约 9 TB）汇成 MoRI-UMBP 共享层，在 c264 供应 62.2% 的 prefill 查询 token；配合最短 prefill 优先（SPF）准入和带 1 s 前缀亲和性的负载感知路由，组件测试中恢复后等待降低 66.6%、P90 TTFT 降低 11.7%。prefill 侧，作者将共享专家与 latent 权重复制到各 GPU 以消除 TP 集合通信，并把 MegaMoE 大 batch 内核升级为 Large-M 4-bit MXFP4，使 128K 1P1D 基准从单独启用 EP8 时的 11% 变慢转为中位墙钟时间降低 14.7%（420.0→358.1 s）；同时通过缓冲区去重、工作区分块和启动分配器调优回收约 20.1 GiB/GPU 的复制开销，在 0.95 显存利用率下保留 44.73 GiB（P）与 72.60 GiB（D）可用 KV/GPU。按 SemiAnalysis InferenceX 的 $1.50/GPU-hr 参考价，2P3D c264 达到 63.08M tokens/$（55.2 tok/s/user），1P2D c64 为 38.01M（104.5 tok/s/user），1P1D c8 为 5.74M（335.3 tok/s/user）；在重叠交互性点上，每 GPU 吞吐与 tokens/$ 比单节点 MI355X 提升 21.9%–48.4%，比 Day-0 单节点峰值高 40.4%。作者也注明这些是单次 3600 秒全栈运行、合成接受率曲线和特定配置下的结果，组件数字来自受控 A/B 或微基准。

**「启示」** 作者的核心结论是：对混合架构大模型，TCO 优化不能只靠单点内核加速，而要把阶段并行度与 P:D 比例、集合通信消除与 HBM 容量回收、主机内存分层与调度策略协同设计，才能同时推高吞吐端和交互端的 tokens/$。

**标签**: `#disaggregated-inference`, `#vLLM`, `#AMD-MI355X`, `#KV-cache`, `#MoE-parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [纽约联储主席威廉姆斯：明年可能进一步加息，AI 推高通胀](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 8.0/10

纽约联储主席约翰·威廉姆斯周二表示，他预计明年可能有必要进一步收紧货币政策，并预计失业率将降至 3.75%、通胀到 2029 年回到美联储 2%的目标。他同时指出，人工智能热潮带来的定价压力已成为持续的通胀驱动因素。

rss · CNBC Finance · 12月15日 20:34

**「背景」** 这些表态发生在美联储联邦公开市场委员会（FOMC）上周批准加息 25 个基点、将关键隔夜借贷利率上调至 4%至 4.25%区间之后；FOMC 官员当时还表示，预计 2027 年至少还有两次加息。

**「影响」** 若美联储如威廉姆斯所暗示的那样在明年继续加息，借贷成本可能进一步上升，影响房贷、企业贷款等对利率敏感的借款人；市场目前预计美联储在 1 月 26 日至 27 日的下次会议上再次加息 25 个基点的概率较高。

**标签**: `#monetary policy`, `#Federal Reserve`, `#interest rates`, `#inflation`, `#artificial intelligence`

---

<a id="item-finance-news-2"></a>
### [英伟达股价 49 个交易日腰斩，市值蒸发约 2.9 万亿美元](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 8.0/10

据道琼斯市场数据，英伟达 12 月 15 日收跌 3.56%至 119.22 美元，较 10 月 6 日 239.24 美元的历史收盘高点下跌 50.17%，仅用 49 个交易日便跌去一半，期间市值累计蒸发约 2.9 万亿美元。

telegram · zaihuapd · 12月16日 01:46

**「背景」** 该股已创 2025 年 5 月 9 日以来新低，2026 年内累计下跌超 36%，跌幅在费城半导体指数成分股中位列第二。

**标签**: `#Nvidia`, `#semiconductors`, `#US equities`, `#market selloff`, `#AI stocks`

---