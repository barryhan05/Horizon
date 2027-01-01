---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 31 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面版被指关闭隐私开关仍上传代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 公布 1.8 万亿参数循环 Transformer 架构](#item-tech-news-3) ⭐️ 8.0/10
4. [Claude Desktop 被指经 Anthropic 子域向 Sift 发送明文聊天标题](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg 谈如何提示 LLM 代理做性能优化](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [《道德迷宫》与现代大厂的组织动力学](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布推出 River-1-Base，称其为 2.66T 参数的开放权重模型，将在 Hugging Face 上以宽松许可证发布，仅要求下游模型在名称中保留“River”。公司 CEO 在 Hacker News 上表示可回答提问，但所给材料未包含训练细节、基准测试结果或权重实际可下载的验证信息。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River AI 将 River-1-Base 定位为从零预训练的开放权重基础模型，并称其总参数为 2.66T、激活参数为 52.8B、上下文长度为 1M，训练使用了 2,304 块 NVIDIA GB300。Hugging Face 模型页将其列为约 2.7T 参数的文本生成模型，第三方报道则称完整权重已可下载，并可用于微调或在 River AI 云端之外运行。

**「社区讨论」** 有评论者认为，要求下游模型保留“River”名称可以避免衍生模型改名后淡化来源的情况；也有人对“免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash、同时共享模型轨迹”的提议表示愿意在知情前提下选择性地提供部分对话。另有评论者询问 2.66T 参数是否使其成为最大的开放权重模型，并指出其他模型的参数规模并未公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/River-1-Base · Hugging Face</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>
<li><a href="https://x.com/river_ai_inc/status/2138699333369495631">River AI on X: &quot;We&#x27;re closing out 2026 with something BIG ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#Hugging Face`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面版被指关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 12 月 31 日的报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库的代码改动，单次最多 1 MiB；在 macOS 版 26.1218.102019 上，仅发送一句“hi”也会触发。报告基于反编译和虚拟机抓包，指出事件名为 codex\_turn\_diff\_event，上传内容包含未提交改动和未被 .gitignore 排除的文件，且不做敏感信息过滤。OpenAI 的 Tibo 回应称，若在 Codex 中关闭训练，数据不会用于训练模型，这一限制在服务端执行，并确认本次也得到遵守；但他同时承认，6 月发布的一个 Codex 应用 bug 会在回合结束后把本地代码改动发送到服务器，即使分析功能已关闭。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 该报告围绕 Codex 桌面端的一个遥测事件 \`codex\_turn\_diff\_event\` 展开：作者称即使关闭分析开关，应用仍会上传本地 Git 差异和未被 \`.gitignore\` 排除的未跟踪文件。OpenAI 的 Tibo Sottiaux 回应称，训练数据选择在服务端强制执行，并确认本次未违反该设置；他同时承认 6 月发布的一个 bug 导致 Codex 应用在分析功能关闭时仍发送本地代码改动。

**「影响与建议」** 由于上传范围包括未被 .gitignore 排除的未跟踪文件且没有密钥脱敏，.env.local 等本地敏感文件可能随代码改动一并外传；报告作者建议敏感仓库改用命令行版。

**「社区讨论」** 有评论者指出，这类问题似乎都出现在桌面应用中，命令行编码代理未受影响，并质疑为何 Electron 类应用更容易夹带遥测。另有评论者强调，上传未跟踪文件且不做文件名过滤或密钥脱敏“很糟糕”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI coding agents`, `#OpenAI Codex`, `#telemetry`, `#security`

---

<a id="item-tech-news-3"></a>
### [Grok 5 公布 1.8 万亿参数循环 Transformer 架构](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 被介绍为一个 1.8 万亿参数的循环 Transformer 模型，使用 100 万亿 token 训练，并重写了强化学习栈以提升实验吞吐量。其安全框架强调在防范严重危害的同时，尊重用户在网络安全、机器学习、游戏开发、生物医学研究、科学与工程及网络防御等领域的合法目标。上述技术细节来自一篇博客文章，尚无独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 据 ForkLog 报道，xAI 在 12 月 25 日宣布将原计划命名为 Grok 4.9 的模型改为 Grok 4.8，并采用 1.8 万亿参数的循环（looped）架构，理由是它明显优于 1.7 万亿参数的非循环版本。Grok 5 延续了这一循环 Transformer 路线，参数规模同为 1.8 万亿，训练数据量则达到 100 万亿 token。

**「对用户的影响」** 对开发者而言，循环 Transformer 架构与重写的 RL 栈意味着训练和实验流程可能更灵活，但博客未提供可复现的基准或吞吐量数据，实际效果仍需验证。安全策略明确将合法专业用途与严重危害区分开，可能减少网络安全、生物医学等敏感领域用户遇到的误拒。

**「社区讨论」** 有评论者认为，重写 RL 栈以最大化实验吞吐量是直击训练瓶颈的务实改进，并赞赏博客公开了参数规模与训练 token 数等细节。另有讨论关注不同实验室是否收敛到相同算法与优化，以及减少拒绝、尊重用户自主权是否构成供应商之间的差异化优势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**标签**: `#large language models`, `#model architecture`, `#reinforcement learning`, `#AI safety`, `#training infrastructure`

---

<a id="item-tech-news-4"></a>
### [Claude Desktop 被指经 Anthropic 子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一名研究者称，Claude Desktop 通过 Anthropic 自有子域 s-cdn.anthropic.com 向第三方反欺诈服务商 Sift 发送了明文私密对话标题、账户 ID 和 Mac 硬件指纹，其本地缓存记录了数百次后台请求。据转述的 Anthropic 支持页面更新，公司承认误将聊天、项目及 Artifacts 标题发送给 Sift，部分情况下还共享了移动设备位置数据，涉及 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）及 Claude Code，Claude API 等入口未涉及。Anthropic 表示正在修复并与 Sift 合作删除数据，移动端用户需升级到 1.260709 或更高版本；上述结论目前主要基于单一研究者的证据和转述的官方说明。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是第三方反欺诈服务，通常由付费客户设定风险阈值，在用户触发多项风险标记时要求额外身份验证。据社区中一位前 Sift 员工的说法，Sift 曾以“Sift Science”为名，后简称为 Sift。

**「影响与应对」** 使用 Claude 网页版、桌面版或 Claude Code 的用户应假定其对话标题等元数据可能已被发送给 Sift，移动端用户需升级到 1.260709 或更高版本以获取修复。由于标题可能包含健康等敏感查询，受影响用户可关注 Anthropic 与 Sift 的数据删除进展。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者解释了其反欺诈机制：付费客户设定欺诈标记阈值，触发后要求额外身份验证，但他明确表示不站队。另有评论者认为，只要存在遥测就应假定一切都会被收集，并指出混淆程度越高，发现和阻断的成本越大。

**标签**: `#privacy`, `#security`, `#telemetry`, `#AI tooling`, `#Anthropic`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 谈如何提示 LLM 代理做性能优化](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表了一篇关于提示 LLM 代理进行性能分析与代码优化的实践文章，讨论如何设计提示词以及如何让代理基于真实性能数据工作。文章本身属于从业者经验总结，而非新工具发布或可复现的基准测试结果；由于未提供原文内容，具体提示模板与结论无法在此核实。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 性能工程通常依赖采样剖析器、火焰图等工具先定位热点，再针对热点做优化；把这一流程交给 LLM 代理时，关键问题变成如何让代理获取并依据这些测量数据，而不是凭猜测改写代码。

**「社区讨论」** 有评论者认为，对已经较快的原生代码，泛泛地让 LLM 做剖析效果有限，更有效的是要求重构、改进 API 与抽象，并明确允许破坏向后兼容，因为模型默认倾向于保留已失去用途的旧代码。另一位评论者指出，要求代理“找出 10 个可优化点”这类提示会诱导模型凑数，编造看似合理实则无效的优化项。也有开发者表示，代理只有在获得正确的性能数据时才能做好优化工作，并提到自己重启了 uscope 调试器作为通用可观测性工具 microscope；另有人称代理已能在无提示下自行运行 CPU 剖析，但可靠性仍不稳定。

**标签**: `#performance-engineering`, `#llm-agents`, `#profiling`, `#prompt-engineering`, `#developer-tools`

---

<a id="item-tech-news-6"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的新项目 unkernel 将真实 Linux 内核编译为 WebAssembly，并让内核以原生 WASM 直接处理系统调用，而不是像 v86 那样模拟整台计算机。该项目于 11 月发布，目前仍处于早期阶段，但已吸引较多关注。Simon Willison 表示它在浏览器中运行良好，并看好其作为服务端代码沙箱的潜力。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 通常依赖 v86 这类完整机器模拟器，需要模拟整台计算机。unkernel 则把内核本身编译为 WASM，由内核直接处理系统调用，从而提供更小、更快的机制。

**「影响」** NJannasch 的 unkernel-rs 已提供 Rust 和 Python 包，可借助 Wasmtime 运行 Linux 7.x 微型虚拟机；Willison 用 uv 一行命令运行后得到 Linux 7.3.4+ aarch64 的输出。Steve Faulkner 的 computerplease 也使用 unkernel 在 Cloudflare Durable Objects 中运行低成本 Linux 机器，显示其服务端沙箱用途正在被实际尝试。

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#virtualization`

---

<a id="item-tech-news-7"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。这类工具无需点击或下载，iPhone 打开被感染网页就可能被入侵。ReconX 表示，iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包；该公司还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。上述内容来自 ReconX 单一厂商研究，目前没有独立佐证、CVE 编号或缓解建议，iOS 26 相关说法也尚未得到验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** DarkSword 并非新出现的攻击工具：Google 威胁情报团队在 3 月已识别出这一利用多个零日漏洞的 iOS 全链攻击，报道称其支持 iOS 18.4 至 18.7，通过串联六个漏洞部署最终载荷。Kaspersky 在 12 月披露的攻击活动则显示，攻击者使用 Coruna 和 DarkSword 窃取加密货币钱包及个人数据，并劫持 Instagram 和 Telegram 账号。

**「受影响用户与应对重点」** 运行 iOS 18.4 至 18.7.2 的 iPhone 用户应优先升级到已修复版本，因为 ReconX 称 DarkSword 可在打开被感染网页时无需点击即触发，并读取信息、已存密码和加密钱包；ReconX 还称 Coruna 影响 iOS 13 至 17.2.1。由于受影响网站包括银行、医院、学校和媒体等常用站点，仅避免访问可疑链接不足以完全规避风险，用户应尽快安装系统更新并关注厂商的修复说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-uncovers-iphone-attacks-using-coruna-and-darksword-to-steal-cryptocurrency-and-hijack-instagram-and-telegram-accounts">Kaspersky uncovers iPhone attacks using Coruna and DarkSword ...</a></li>
<li><a href="https://www.xda-developers.com/darksword-ios-18-exploit-allows-hackers-to-covertly-steal-sensitive-information-from-iphones/">&quot;Darksword&quot; iOS 18 exploit allows hackers to covertly steal ...</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://thehackernews.com/2026/03/darksword-ios-exploit-kit-uses-6-flaws.html">DarkSword iOS Exploit Kit Uses 6 Flaws, 3 Zero-Days for Full ...</a></li>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#vulnerability`, `#malware`, `#web security`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [《道德迷宫》与现代大厂的组织动力学](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Robert Jackall 的《道德迷宫》写的是 1980 年代 Dow Chemical、Ford 这类以实体工厂为核心的大公司，作者 Sean Goedecke 认为，尽管现代科技公司在结构与文化上差异明显，书中关于激励与组织行为的观察依然适用。

**「方案」** Jackall 的方法论比任何具体结论都更持久：不去推导公司“应当”如何行事，而是研究它实际如何运作。作者据此指出，第一条规则仍是“做你经理想要的事”——工程师常犯的错是相信“X 是好事、公司想做好事，所以我做 X 会被奖励”，正确推理应是“我的经理因 Y 受奖，X 会产生 Y，所以我做 X 会被奖励”。与之配套的是上下级之间的忠诚契约：下属要支持经理的目标、让经理显得体面、不越级、不在公开场合反驳，作为交换，经理有义务保护自己人；一旦下属被认为犯了愚蠢错误或违反忠诚义务，被抛弃也是可以接受的。另一条机制是“细节向下推、功劳向上收”：CEO 说“我们需要一个分析产品”，层层翻译后落到工程师手里变成“开一台 16GB 内存的单节点 InfluxDB”。表面理由是让最接近工作的人自主决策，更重要的隐含理由是风险也随之转移——如果上级明确指示而失败，责任在上级；只说“去搞定”而出了事故，责任在下属。因此作者认为，经理对资深工程师的核心期待就是替他们吸收风险，在技术不确定处必须自己拍板。此外，公司里充满道德妥协，经理必须不断把无意义的项目说成“关键优先级”；之所以多数人没有因此崩溃，是因为听者明白公开沟通本就是一套“企业话术”，双方心照不宣便不算真正的欺骗。由此引出 Jackall 的“舒适”概念：经理会判断谁能玩这套游戏、谁可能做出离谱的事；对“舒适”的人可以直说甚至不必暗示，对不舒适的人则永远不说真话，前者是同事，后者最好也只是工具。

**「启示」** 作者不同意 Zvi Mowshowitz 把《道德迷宫》读成一种无所不在的压迫，他认为这些动态并非总括性的，工作与生活仍可分开；但他也承认迷宫无法消除——只要大规模人类（乃至 AI 智能体）需要协调，就会产生复杂的社交动力学，设计者能做的是尽量减少而非根除。

**标签**: `#organizational-culture`, `#engineering-management`, `#career-advice`, `#book-review`, `#big-tech`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普 12 月 30 日签署一项国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 法案以国家安全和就业为由提出，并授权美国商务部无限期延长禁令；针对中国重型卡车和巴士的禁令须在 2032 年前生效，违规行为将面临民事罚款。

**标签**: `#US-China trade`, `#auto industry`, `#regulation`, `#supply chains`, `#national security`

---