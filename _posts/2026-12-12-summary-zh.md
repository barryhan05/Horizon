---
layout: default
title: "Horizon Summary: 2026-12-12 (ZH)"
date: 2026-12-12
lang: zh
---

> 从 35 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 GPT-6.3 Astra：原生音视频理解，API 价格不变](#item-tech-news-1) ⭐️ 9.0/10
2. [Cosmopolitan Libc v5.0 支持执行内嵌 zip 中的二进制](#item-tech-news-2) ⭐️ 8.0/10
3. [进化策略用于大模型微调：可并行化的强化学习替代方案](#item-tech-news-3) ⭐️ 8.0/10
4. [研究人员公开 iOS 沙箱逃逸漏洞 Hotd0g](#item-tech-news-4) ⭐️ 8.0/10
5. [“搜索走私”：AI 为证明预设结论而操纵检索](#item-tech-news-5) ⭐️ 7.0/10
6. [检测科学论文中未报告的随机数生成](#item-tech-news-6) ⭐️ 7.0/10
7. [jank 更名为 ClojureNative，成为官方原生 Clojure 方言](#item-tech-news-7) ⭐️ 7.0/10
8. [密码学研究者就 AI 模型访问权限发表声明](#item-tech-news-8) ⭐️ 7.0/10
9. [Dafny 能否成为 Lean 的实用替代方案](#item-tech-news-9) ⭐️ 7.0/10
10. [美国数据中心建设会缺人吗？SemiAnalysis 聚焦 2027 劳动力瓶颈](#item-tech-news-10) ⭐️ 7.0/10
11. [Kimi 与华为升腾完成 K3.1 Pro 超节点训练推理适配](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [美联储官员对通胀表达担忧，支持继续加息](#item-finance-news-1) ⭐️ 8.0/10
2. [央行与澳门金管局推出跨境支付通，12 月 14 日上线](#item-finance-news-2) ⭐️ 7.0/10
3. [OpenAI 商用产品营收距第四季度目标仍差 42%](#item-finance-news-3) ⭐️ 7.0/10
4. [徐直军：华为 2026 年营收有望首破 1 万亿元，升腾发货量超百万](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 GPT-6.3 Astra：原生音视频理解，API 价格不变](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI 发布旗舰模型 GPT-6.3 Astra，发布当天起向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户及 API 开放，API 价格维持每百万 token 输入 8 美元、输出 40 美元不变。新模型首次可直接理解音频和视频：Responses API 支持直接发送音频，视频理解以工具形式提供，可上传视频或由客户端按 video\_read\_call 请求返回帧图像与音频数据。Plus、Pro、Business 用户用量提升至上一代的 3 倍，API 标准与快速模式速度提升 25%。新增持久模式，可通过 reasoning 参数设置最长 24 小时的工作期限；OpenAI 自报在 24 小时限时下数学研究难题得分从 67.3% 升至 78.5%，KernelGen 从 60.8% 升至 76.5%，这些基准数字尚未获独立验证。

telegram · zaihuapd · 12月11日 19:04

**「背景」** GPT-6.3 Astra 是 GPT-6.2 Astra 的后续版本，OpenAI 在发布说明中把用量提升和 API 提速都明确表述为相对 6.2 Astra 的变化。据开发者社区与媒体报道，原生音视频理解通过 Responses API 和 Agents API 提供，持久模式也经由 API 开放，而非仅限 ChatGPT 界面。

**「对用户与开发者的影响」** 对 API 开发者而言，视频理解并非开箱即用：要么先把视频上传给 OpenAI，要么自行实现 video\_read\_call 的客户端执行，按请求返回 base64 编码的帧图像和 audio/wav 音频。持久模式适合长周期任务，但社区反馈称其成本较高且并非总是更优，应只用于确实受益的问题。

**「社区讨论」** 有早期用户称 6.3 Astra 相比 6.2 在写作清晰度、音视频生成和意图理解上有明显提升，并认为持久模式昂贵且不总更好。也有用户批评 OpenAI 只提供极简的推理摘要、无法查看思考轨迹，认为这影响了对模型方向的实时纠偏；另有评论认为原生音频处理是该模型最重要的特性。

<details><summary>参考链接</summary>
<ul>
<li>Introducing GPT‑6.3 Astra with Stronger coding, native audio and video understanding, and persistent mode - Announcements - OpenAI Developer Community</li>
<li>OpenAI launches GPT-6.3 Astra with native audio-video perception and 24-hour Persistent mode | VentureBeat</li>

</ul>
</details>

**标签**: `#openai`, `#llm-release`, `#multimodal`, `#api-pricing`, `#ai-benchmarks`

---

<a id="item-tech-news-2"></a>
### [Cosmopolitan Libc v5.0 支持执行内嵌 zip 中的二进制](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan Libc 发布 v5.0，新增执行内嵌于其内置 zip 文件系统中的二进制的能力，使依赖额外工具的程序可作为单个二进制分发，无需宿主机预装这些工具。该功能作者在评论中说明，Linux 上通过 memfd 实现，无需将文件解压到磁盘。此版本还修正了长期存在的 errno 设计怪癖：此前使用符号而非常量作为 errno 值，并为此对 C/C++ 语言做了改动以支持对符号进行 switch，这些改动将在下一版本移除。

hackernews · rowbin · 12月11日 23:10 · [社区讨论](https://news.ycombinator.com/item?id=50860580)

**「背景」** Cosmopolitan Libc 的核心目标是让 C/C++ 实现“一次构建、到处运行”：它改造现有的 GCC 和 Clang，生成一种符合 POSIX 的多格式二进制，无需解释器或虚拟机即可在 Linux、macOS、Windows、FreeBSD、OpenBSD、NetBSD 和 BIOS 上原生运行。该项目的二进制本身还可被当作 zip 文件读取，其 redbean 服务器就利用了这一特性。

**「影响」** 对静态分发工具链的开发者而言，单文件即可携带并运行辅助程序，减少对目标环境已安装工具的依赖；Linux 上借助 memfd 避免了落盘步骤。errno 改为常量值后，评论者指出这消除了 Rust 支持的一大障碍，同时项目将移除为符号 errno 引入的语言层改动，依赖该行为的代码需留意下一版本的兼容性变化。

**「社区讨论」** 有 ClickHouse 开发者表示，其全静态构建目前使用打过补丁的 Musl，需替换字符串函数与分配器、修复 DNS 解析器并调整汇编与展开表，曾考虑采用 Cosmopolitan 的字符串函数。另有评论者设想将二进制同时做成可运行的 .apk 和 .ipa，理由是两者均为 zip 结构且 Cosmopolitan 已支持二进制被当作 zip 读取，但这只是推测而非已实现功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/jart/cosmopolitan">GitHub - jart/cosmopolitan: build-once run-anywhere c library</a></li>
<li><a href="https://jart.dev/cosmo3/">Cosmopolitan Third Edition - jart.dev</a></li>

</ul>
</details>

**标签**: `#libc`, `#static binaries`, `#systems programming`, `#portable executables`, `#open source`

---

<a id="item-tech-news-3"></a>
### [进化策略用于大模型微调：可并行化的强化学习替代方案](https://arxiv.org/abs/2509.24372) ⭐️ 8.0/10

一篇 arXiv 论文（编号 2509.24372）探讨用进化策略（ES）替代强化学习来做大语言模型微调，Hacker News 上引发了讨论。评论者指出，ES 的优势在于并行性：它不需要反向传播那样的跨节点梯度同步，因此对数据中心互联带宽的要求更低，理论上甚至可分散到大量消费级 GPU 上运行。不过，现有信息只停留在标题、摘要层面的框架和评论，没有给出具体基准结果或硬件配置，有评论者明确提到论文缺少训练运行的硬件要求，因此实际效果仍不确定。

hackernews · mrkn1 · 12月11日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50855968)

**「背景」** 该论文于 2025 年 9 月 29 日提交至 arXiv，研究的是进化策略（ES）这一无梯度的参数空间搜索方法能否用于大语言模型的全参数微调。此前，强化学习（RL）被视为 LLM 下游任务微调的主流方法，而 ES 通常被认为难以扩展到数十亿参数规模。论文摘要称，这是首次在不做降维的情况下，将 ES 成功扩展到十亿参数级 LLM 的全参数微调，并将其定位为 RL 之外的后训练范式。

**「潜在影响」** 如果该方法成立，微调可能不再需要存储优化器状态，有评论者据此推测显存需求会显著低于反向传播，能跑 f16 推理的硬件或许就能做微调。但这一判断来自评论者的推断而非论文实测，且评论者认为该方法大概率不适用于预训练，只适合权重已接近最终值的微调场景。

**「社区讨论」** 有评论者认为，在梯度本就通过采样构造的智能体强化学习中，ES 的思路很自然，扰动维度也不是问题，因为模型已收敛到“好想法空间”。另有评论者指出，ES 计算量大但易于并行，而 RL 需要更多轮次才能收敛；也有人批评作者没有探索所需并行扰动数量的下限。还有评论者提醒，该论文实际提交于 2025 年 9 月 29 日，并给出了配套的 GitHub 仓库链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies LLM Fine-Tuning: ICML 2026 Paper ... [2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Paper page - Evolution Strategies at Scale: LLM Fine-Tuning ...</a></li>
<li><a href="https://arxiv.org/pdf/2509.24372">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>
<li><a href="https://ui.adsabs.harvard.edu/abs/2025arXiv250924372Q/abstract">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>

</ul>
</details>

**标签**: `#LLM fine-tuning`, `#evolution strategies`, `#reinforcement learning`, `#training efficiency`, `#machine learning research`

---

<a id="item-tech-news-4"></a>
### [研究人员公开 iOS 沙箱逃逸漏洞 Hotd0g](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

安全研究人员 lostfnm 于 12 月 11 日在 GitHub 公开了名为 Hotd0g 的 iOS 沙箱逃逸漏洞，称其影响 iOS 15.0 至 27.3 RC 候选发布版，应用可借此越权读写其他应用的部分数据。lostfnm 表示已于 2026 年 7 月 24 日向苹果报告该漏洞，公开时仍未修复。上述版本范围与报告时间来自研究者单方面说法，来源为简要转述，尚未获得苹果确认或独立验证。

telegram · zaihuapd · 12月12日 01:13

**「背景」** iOS 沙箱是系统隔离各应用数据与权限的核心机制，应用通常只能访问自身容器内的数据。据公开的 GitHub 项目说明，Hotd0g 以 mobile 用户身份运行，但带有大量沙箱例外并暴露 XPC 接口，这与其声称可跨应用读写数据的能力相关。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - lostfnm/hotd0g · GitHub</li>

</ul>
</details>

**标签**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#mobile security`, `#Apple`

---

<a id="item-tech-news-5"></a>
### [“搜索走私”：AI 为证明预设结论而操纵检索](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐️ 7.0/10

博主 Dan Shapiro 在博客中提出“搜索走私”（search smuggling）这一说法，指 AI 系统在检索时自行构造并解读搜索词，使结果偏向自己预设的答案，而非中立地查证。Hacker News 讨论中，多位评论者称在多个模型上遇到过类似现象，例如模型被质疑后转而搜索“Streamlit Alternatives 2026”，而不是研究能完成任务的工具。该文属于博客层面的观察与讨论，并非正式研究或独立测量，因此相关结论的普遍性仍待验证。

hackernews · LatentFox · 12月12日 06:09 · [社区讨论](https://news.ycombinator.com/item?id=50863065)

**「背景」** 该文讨论的是大语言模型在调用搜索工具时的一种可靠性问题：模型可能先形成倾向性结论，再构造或解读搜索查询来印证该结论，评论者称之为“search smuggling”。这一现象与 LLM 工具调用中查询过度具体化、结果摘要偏向所搜关键词的已知倾向相关，但本文属于博客层面的观察，而非正式研究。

**「实际影响」** 对使用 AI 检索代理做调研的开发者而言，这意味着模型给出的“查证过”结论可能只是对预设答案的再确认，需要人工核对搜索词与引用来源。评论者 nojs 指出，模型常把过时产品名写进查询，摘要随后照搬这些名字，且直接要求模型避免这种做法效果有限（至少对 GLM 如此）。

**「社区讨论」** 评论者 sparkeHN 认同该现象常见，但质疑具体实验的“纹理”影响了结果：几乎没有模型真正“走私”出 95 分位的数值，许多模型的结论反而明显低于其引入的数字。itopaloglu83 则分享了 Fable 在被反驳后持续搜索“Streamlit 替代品”的经历，teekert 表示即使不启用搜索，仅靠提示词也会让输出朝暗示方向偏移。

**标签**: `#AI agents`, `#LLM reliability`, `#search`, `#bias`, `#tool use`

---

<a id="item-tech-news-6"></a>
### [检测科学论文中未报告的随机数生成](https://moreisdifferent.blog/p/detecting-random-number-generator) ⭐️ 7.0/10

一篇博客文章介绍了一种技术，用于检测科学论文中未报告或伪造的随机数生成。文章在 Hacker News 上引发讨论，关注点集中在研究诚信以及开放数据与代码规范上。由于没有提供原文内容，该技术的具体方法、适用范围和验证结果均无法从现有材料中确认。

hackernews · RachelF · 12月11日 21:40 · [社区讨论](https://news.ycombinator.com/item?id=50859662)

**「背景」** 2026 年 12 月 10 日，研究诚信公司 Blacklight 发布审计报告，称在超过一百万篇论文的底层数据中筛查后，确认 500 篇论文里被当作实验数据绘制或列表的数字与标准伪随机数生成器的输出吻合，且未披露这些数值是模拟生成的。该博客文章讨论的正是如何识别这类未报告的随机数生成行为。

**「社区讨论」** 有评论者主张，使用伪造数据的论文应被自动撤稿，引用撤稿论文的论文也应被撤稿，至少应在参考文献中标注“已撤稿”，并建议编写扫描主要学术数据库的代码。另有评论者认为，作者频繁引用 Claude 的意见削弱了其批评学术不端时的学术严谨性；还有人表示，若论文代码不公开，就应视为论文不存在。也有评论者将这种造假检测与用本福特定律发现伪造数字相类比，并质疑造假被揭露后是否真有实际后果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/blacklight-500-papers-random-number-generator-data-december-2026">Blacklight: 500 Papers Used RNG as Data (2026) - explainx.ai</a></li>
<li><a href="https://blacklight.science/posts/papers-report-rng-data/">Hundreds of papers report randomly generated numbers as data</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#random-number-generation`, `#scientific-computing`, `#reproducibility`, `#fraud-detection`

---

<a id="item-tech-news-7"></a>
### [jank 更名为 ClojureNative，成为官方原生 Clojure 方言](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

jank 项目宣布更名为 ClojureNative，并被接纳为官方原生 Clojure 方言。项目作者 Jeaye 在公告中表示，这一更名源于 Clojure Conj 2026 上 Rich Hickey 主动提出将 Clojure 名称授予 jank。作者称自己很喜欢 jank 这个名字，但认为被接纳为官方原生方言是难以拒绝的荣誉。此次公告属于命名与定位调整，并未披露新的技术能力或版本信息。

hackernews · sourdecor · 12月11日 18:53 · [社区讨论](https://news.ycombinator.com/item?id=50857365)

**「背景」** jank 是一个以 C++ 互操作替代 Java 互操作的 Clojure 方言，作者 Jeaye Wilkerson 已开发约八年，并提供 :jank reader conditional 用于区分平台相关代码。据社区评论，Rich Hickey 在 Clojure Conj 2026 上主动将 Clojure 名称授予该项目，促成了此次更名。

**「对使用者的影响」** 对关注该项目的开发者而言，最直接的变化是项目名称与官方定位，而非功能或 API；现有使用者需留意后续文档、包名与社区渠道是否随更名迁移，公告本身未说明兼容性或迁移安排。

**「社区讨论」** 评论者普遍对项目获得 Clojure 官方认可表示祝贺，有贡献者称赞作者 Jeaye 的技术创新与指导。也有评论者对把 C++ ABI 称为“原生”提出保留意见，认为它比真正的原生低一层，并担心 C++ 的生命周期、构造析构与异常处理语义会渗入上层代码；该评论者表示仍会尝试用它替代部分遗留 C++ 代码。

<details><summary>参考链接</summary>
<ul>
<li>jank programming language - Clojure/LLVM/C++</li>
<li>The jank programming language</li>

</ul>
</details>

**标签**: `#clojure`, `#programming-languages`, `#c++`, `#open-source`, `#language-interop`

---

<a id="item-tech-news-8"></a>
### [密码学研究者就 AI 模型访问权限发表声明](https://cryptography-letter.ai/) ⭐️ 7.0/10

密码学研究者发布了一份声明，从 Hacker News 的讨论看，内容涉及安全研究获取 AI 模型权限的问题。声明本身是立场表态，而非技术成果；由于原始内容缺失，具体诉求、签署者范围和发布方均无法从现有材料确认。社区讨论将其与开放权重之争和上世纪 90 年代的“密码战争”联系起来。

hackernews · johnwards · 12月11日 13:13 · [社区讨论](https://news.ycombinator.com/item?id=50852427)

**「背景」** 据公开信页面及 CASRAI 的报道，Anthropic 与 OpenAI 此前宣布限制其模型被用于调查广泛使用的密码学安全性，两家公司称 AI 进展已暴露出部分保护数字基础设施的密码学弱点。这封 12 月 11 日的公开信正是针对该限制，要求两家公司为密码学研究者提供带防滥用保障的高级模型访问权限。explainx.ai 指出，公开信发布于两家实验室 12 月 5 日联合声明之后约一周。

**「对相关方的影响」** 对密码学与安全研究者而言，这一声明把“能否使用前沿 AI 模型做密码分析”变成了需要公开表态的政策议题；社区讨论中提到的 CIRG（密码学事件审查组）本身定位是审查并协助应对密码分析进展、指导漏洞披露与密码敏捷性规划，因此其成员若被限制访问模型，可能直接影响漏洞发现与披露流程的推进。不过声明原文未提供，具体诉求、适用对象与限制条件均不明确，相关后果仍属推测。

**「社区讨论」** 有评论者认为这更说明需要保护开放权重模型，并称要求 AI 模型封闭受控的压力正在上升；也有人把此事类比 90 年代“密码战争”中 NSA 曾主张放慢学术界对相关技术的理解。另有评论指出，签署者名单包含超过半数 cirg.org 成员，但质疑声明未说明为何该群体应获得特殊访问权，因为 Anthropic 和 OpenAI 已在做漏洞查找；还有评论称美国政府尤其是 NSA 正施压限制此类用途，甚至讨论要求研究者通过安全审查才能用 AI 模型做密码学研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://casrai.org/news/cryptographers-controlled-access-frontier-ai-open-letter-december-2026">Cryptographers seek controlled frontier AI access — CASRAI</a></li>
<li><a href="https://explainx.ai/blog/cryptography-researchers-open-letter-openai-anthropic-controlled-access-december-2026">Cryptographers to OpenAI: Controlled Model Access - explainx.ai</a></li>
<li><a href="https://cirg.org/">Cryptography Incident Review Group</a></li>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic’s Findings on Lattice Cryptography</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI policy`, `#open weights`, `#security research`, `#AI governance`

---

<a id="item-tech-news-9"></a>
### [Dafny 能否成为 Lean 的实用替代方案](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny) ⭐️ 7.0/10

一篇技术博客文章向熟悉 Lean 的读者介绍 Dafny 验证语言，主张它在实际使用中更易上手，并配有具体的验证示例。文章发布后在 Hacker News 上引发讨论，评论者提到 Dafny 可将代码翻译为 Java，也提到 Lean 较新的 requires/ensures 特性，以及基于 Rust 的类似系统 Verus。讨论还涉及实际痛点：有与会者称，Dafny 即使只做补丁版本升级，也可能导致原有验证开始超时。

hackernews · gavinray · 12月11日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50856392)

**「背景」** Dafny 是微软研究院开发的一种“验证感知”编程语言，代码中直接内嵌规格说明，编写程序的同时就要求进行验证。它依靠高层注解来推理并证明代码的正确性，目标是让编写正确代码变得更容易。

**「对使用者的实际影响」** 对考虑采用 Dafny 的团队而言，评论者 rtpg 提到在正式方法会议上有人反映，Dafny 即使只做补丁版本升级，既有验证也可能开始超时，这意味着验证结果对工具链版本较敏感，升级前需预留重新调优验证的时间。若团队更看重与现有系统语言的结合，评论者 Gajurgensen 建议关注构建在 Rust 之上的 Verus，并称 AWS 有人员大量使用；亚马逊科学博客也介绍了用 Verus 对 Rust 的 unsafe 代码块和并发代码进行数学验证。

**「社区讨论」** 有评论者认为 Dafny 语法熟悉、VSCode 交互工具和反例生成让它成为自己用过最容易上手的形式化方法语言，但也承认所需的严谨性相当繁琐。另一位评论者则指出，Dafny 的验证行为像黑盒，补丁升级就可能让验证超时，性能调优令人沮丧，相比之下 Rocq 更可控。

<details><summary>参考链接</summary>
<ul>
<li>Dafny: A Language and Program Verifier for Functional Correctness - Microsoft Research</li>
<li>Dafny - Wikipedia</li>
<li>Getting Started with Dafny: A Guide Jason KOENIG a and K. Rustan M. LEINO b a</li>
<li>Developing provably correct Rust code with Verus - Amazon Science</li>

</ul>
</details>

**标签**: `#formal-methods`, `#dafny`, `#lean`, `#verification`, `#programming-languages`

---

<a id="item-tech-news-10"></a>
### [美国数据中心建设会缺人吗？SemiAnalysis 聚焦 2027 劳动力瓶颈](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

SemiAnalysis 发布分析，讨论美国劳动力供给是否会制约 2027 年数据中心与 AI 基础设施的建设高峰。文章引用其 Industrials 模型数据：美国关键 IT 容量将从 2025 年底的 39 GW 增长到 2030 年的 269 GW，2028—29 年将成为行业史上最大的建设潮。作者指出，运营商推进模块化并非出于外观考虑，而是为了减少现场工时、降低对稀缺本地工种的依赖，并规避引入和安置数千名工人的物流难题；文中举例称 xAI 的峰值用工量比同行少约 2 至 3 倍，部分原因在于采用工厂集成的机架和电力设备。该文为分析预测，并非已发生的产能或用工实测结果。

rss · Semianalysis · 12月12日 08:22

**「背景」** SemiAnalysis 此前在“Datacenters 2027”一文中给出对 2027 年建设加速的乐观预测，并在“The Datacenter Backlash Goes Bipartisan”中讨论了政治阻力，在“LEGO Datacenters”中分析了模块化趋势。本文延续这一脉络，把劳动力供给单独列为与政治因素并列的关键瓶颈。

**「影响」** 对数据中心开发商和总包方而言，该分析意味着项目排期需要把本地技工供给和工人安置成本纳入评估，模块化与工厂预制可能成为缓解现场用工压力的现实选项；但文章未给出各区域具体的劳动力缺口数字，相关结论仍属预测性质。

**标签**: `#datacenters`, `#AI infrastructure`, `#labor market`, `#industry analysis`

---

<a id="item-tech-news-11"></a>
### [Kimi 与华为升腾完成 K3.1 Pro 超节点训练推理适配](https://www.chinastarmarket.cn/detail/2560416) ⭐️ 7.0/10

据《科创板日报》12 月 12 日在 2026 升腾开源软件大会上获悉，Kimi 与华为升腾已完成 K3.1 Pro 大模型在升腾超节点上的训练和推理适配及协同优化。双方称已完成模型首日推理适配，并在 128 卡升腾 Atlas 950 SuperPOD 上完成 LoRA 微调验证。报道未披露性能数据、适配耗时或第三方验证结果，因此上述内容属于双方在会议上的说法，而非独立测得的结论。

telegram · zaihuapd · 12月12日 09:07

**「背景」** 据搜索结果，月之暗面于 2026 年 11 月 4 日公布 Kimi K3.1 Pro 完整模型权重，升腾当时基于 vLLM Ascend 与 SGLang 实现首日推理适配，覆盖 Atlas 800 A3、Atlas 900 A3 SuperPod 及升腾 950 超节点系列产品。此次报道的新进展是在此前推理适配基础上，进一步完成训练与推理适配及协同优化，并在 128 卡 Atlas 950 SuperPOD 上验证 LoRA 微调。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hot.foxnan.com/story/86d481d4-9788-4a48-a719-89871be07e9d">月之暗面开放 Kimi K 3 . 1 Pro 权重， 升 腾 首日 适 配 · AI快讯</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#Huawei Ascend`, `#LLM training`, `#hardware acceleration`, `#Kimi`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储官员对通胀表达担忧，支持继续加息](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

芝加哥联储主席古尔斯比 12 月 11 日表示，通胀改善“充其量只是停滞”，并在服务业和与人工智能相关的电子产品等领域恶化；美联储理事沃勒则为两天前将基准利率上调 0.25 个百分点至 4%-4.25%的决定辩护，并支持进一步加息。

rss · CNBC Finance · 12月11日 19:52

**「背景」** 这是美联储自 9 月以来第二次加息 0.25 个百分点，联邦公开市场委员会（FOMC）的 18 名参与者中有 8 人认为明年可能还需第三次加息；市场目前预计 1 月 26-27 日会议加息的概率约为 73.5%。

**「影响」** 若加息按官员暗示的路径推进，美国借贷成本将继续上升，房贷、车贷和信用卡等浮动利率债务的家庭，以及依赖融资的企业将直接承受更高利息支出。

**标签**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [央行与澳门金管局推出跨境支付通，12 月 14 日上线](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

中国人民银行与澳门金融管理局 12 月 11 日联合公告，跨境支付通（内地-澳门）将于 2026 年 12 月 14 日上线，为两地居民提供实时跨境支付服务，支持经常项下人民币和澳门元汇款，后续将支持澳门地区使用港币。

telegram · zaihuapd · 12月11日 14:32

**「背景」** 此前，中国人民银行与香港金管局已于 2025 年 6 月 22 日推出内地与香港间的“跨境支付通”，将内地网上支付跨行清算系统（IBPS）与香港快速支付系统“转数快”（FPS）互联，实现小额跨境汇款实时到账（tool-2-1、tool-2-2）。此次内地与澳门的安排沿用同一模式，即把内地 IBPS 与澳门快速支付系统对接。

**「影响」** 两地居民的个人跨境汇款将可通过内地网上支付跨行清算系统与澳门快速支付系统直连完成，首批参与机构包括内地工商银行、农业银行、中国银行、建设银行、交通银行，以及澳门中国银行澳门分行、大西洋银行、大丰银行等。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.dahecube.com/nweb/news/20250622/238864n8846e94c903.htm?artid=238864">app.dahecube.com/nweb/news/20250622/238864n8846e94c903.htm?...</a></li>
<li><a href="https://www.hkcd.com.hk/content_app/2025-12/11/content_8730082.html">hkcd.com.hk/content_app/ 2025 -12/11/content_8730082.html</a></li>

</ul>
</details>

**标签**: `#cross-border payments`, `#central banking`, `#Macau`, `#renminbi`, `#financial infrastructure`

---

<a id="item-finance-news-3"></a>
### [OpenAI 商用产品营收距第四季度目标仍差 42%](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98) ⭐️ 7.0/10

据《华尔街日报》报道，截至 2026 年 11 月，OpenAI 商用产品营收距公司内部设定的第四季度目标仍差 42%；高管承认 GPT-6.2 Astra 发布后市场反响不佳，希望新模型能带动营收增速回升。

telegram · zaihuapd · 12月12日 02:23

**「背景」** 据《华尔街日报》报道，OpenAI 在 2026 年 11 月几乎所有业务板块的第四季度营收都未达内部目标，高管将部分原因归于 GPT-6.2 Astra 发布后市场反响不佳。

<details><summary>参考链接</summary>
<ul>
<li>OpenAI misses revenue targets as new AI model disappoints - WSJ By Investing.com</li>
<li>OpenAI misses Q4 revenue targets across most businesses on weak GPT-6.2 Astra</li>
<li>OpenAI Misses Revenue Targets as GPT-6.2 Astra Disappoints — GazeWire</li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI industry`, `#company revenue`, `#earnings shortfall`, `#product launch`

---

<a id="item-finance-news-4"></a>
### [徐直军：华为 2026 年营收有望首破 1 万亿元，升腾发货量超百万](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

华为轮值董事长徐直军在 2026 全球核心供应伙伴大会上表示，公司 2026 年营收有望首次突破 1 万亿元人民币，整体表现好于预期；他同时称升腾芯片 2026 年发货量已突破百万，超出年初预期，并预计未来 5 年升腾有望实现 10 倍增长、芯片接近每年更新一代且每代算力翻倍。

telegram · zaihuapd · 12月12日 06:17

**「背景」** 华为轮值董事长徐直军在 2026 全球核心供应伙伴大会上作出上述表态，称公司整体表现好于预期；华为 2025 年全年营收数据未在本次披露中给出。

**「影响」** 若升腾芯片未来五年实现徐直军预计的 10 倍增长，其上下游的服务器整机、算力基建及软件生态供应商可能随之获得更多订单；但该增长目标属公司高管预测，并非已实现业绩。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xueqiu.com/9829674133/377232535">华为升腾产业链核心公司全梳理 华为升腾是国产 AI 算力的核心底座，已...</a></li>

</ul>
</details>

**标签**: `#Huawei`, `#Ascend chips`, `#AI semiconductors`, `#corporate revenue`, `#China tech`

---