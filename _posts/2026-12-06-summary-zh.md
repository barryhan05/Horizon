---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> 从 33 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Anthropic 与 OpenAI 联合声明：发现互联网加密数学弱点](#item-tech-news-1) ⭐️ 9.0/10
2. [OpenAI 称 AI 构造出四维怪球，反例尚待验证](#item-tech-news-2) ⭐️ 9.0/10
3. [P-256 是否已被攻破？社区激辩影响范围](#item-tech-news-3) ⭐️ 8.0/10
4. [NIST 将加快淘汰易受量子攻击的加密标准](#item-tech-news-4) ⭐️ 8.0/10
5. [“苦涩教训”适用于智能体记忆设计](#item-tech-news-5) ⭐️ 7.0/10
6. [DKIM 标准与 Debian OpenSSL 弱密钥漏洞的二十年纠葛](#item-tech-news-6) ⭐️ 7.0/10
7. [ESLint 维护者回应为何不用 Rust 重写](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenSSH 默认生成密钥改为 ECDSA NISTP384](#item-tech-news-8) ⭐️ 7.0/10
9. [马斯克承认特斯拉 HW3 芯片存在缺陷，涉及约 400 万辆车](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署 BAAJA 法案，加快能源项目审批](#item-finance-news-1) ⭐️ 8.0/10
2. [美众议院公布黄仁勋问询笔录，英伟达因内控缺陷推迟季报](#item-finance-news-2) ⭐️ 8.0/10
3. [黄仁勋称特朗普最初要求英伟达在华芯片销售分成 50%，最终定为 25%](#item-finance-news-3) ⭐️ 8.0/10
4. [OpenAI 上市前调整重心：营收取代用户数成首要指标](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 与 OpenAI 联合声明：发现互联网加密数学弱点](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 9.0/10

Anthropic 与 OpenAI 于 12 月 5 日发表联合声明称，两家研究人员在测试未发布模型时各自发现，保护互联网的部分加密存在一直存在的数学弱点；这些弱点不影响 NIST 后量子标准，对公众也不构成迫在眉睫的威胁。两家公司表示已向美国政府报告，并将自身系统迁移到后量子密码的时间提前至 2027 年上半年，关键系统更早完成，同时不公开发现方法和确切时间表。声明还强调，这些弱点与 Anthropic 近期关于格密码的论文无关。

hackernews · aghuang · 12月5日 17:22 · [社区讨论](https://news.ycombinator.com/item?id=50775641)

**「背景」** 后量子密码是 NIST 已发布的新一代加密标准，其安全性建立在与现有公钥算法不同的数学原理之上。据《卫报》报道，包括亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文在内的多家科技公司此前已联合呼吁加快向后量子密码迁移。此次两家 AI 实验室的联合声明正是在这一迁移讨论的背景下，说明新发现的弱点不影响 NIST 后量子标准。

**「对运维与合规的影响」** 两家公司把自身系统迁移到后量子密码的时间提前至 2027 年上半年，关键系统更早完成，这意味着依赖其服务的组织需要同步评估自身对 RSA 和椭圆曲线密码的依赖。由于两家公司不公开发现方法和时间表，外部团队无法据此判断自身暴露程度，只能参照 NIST 后量子标准推进迁移。

**「社区讨论」** 评论者围绕保密决定展开争论：bawolff 认为，既然两家公司能各自独立发现，且攻击并非脚本小子级别，保密对防御方做风险管理没有好处；GrantMoyer 则指出，声明一边引用 Goldwasser 称限制研究无法阻止对手，一边又限制披露，前后矛盾。ollin 引述一种推测，称新算法可能把 N 位椭圆曲线密钥的安全强度从 N/2 位降至 N/3 位，而 RSA 不受影响；bramhaag 引用 djb 的说法，指出椭圆曲线被攻破后存在无需公开攻击细节即可向科学家证明的方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances in...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption">‘No longer a drill’: OpenAI , Anthropic and Microsoft... | The Guardian</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI safety`, `#security`, `#disclosure policy`, `#industry news`

---

<a id="item-tech-news-2"></a>
### [OpenAI 称 AI 构造出四维怪球，反例尚待验证](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) ⭐️ 9.0/10

一个 Telegram 频道转述称，OpenAI 表示其内部 AI 模型已构造出四维光滑庞加莱猜想的反例，即所谓“四维怪球”：这些空间能像橡皮泥一样连续形变为标准四维球面，却无法按光滑规则完成这种变换。该说法指向一份标注为 2026 年 12 月 4 日的预印本，据称论文用研究绳结的数学工具区分出差异，并指出每个反例即使挖掉一小块，剩余部分仍无法光滑嵌入标准四维球面。目前仅有这一条转述和预印本链接，尚无同行评审或独立验证，结论应视为未确认。

telegram · zaihuapd · 12月5日 05:50

**「背景」** 四维光滑庞加莱猜想断言：任何与标准四维球面同伦等价的光滑四维流形，都必定与标准四维球面微分同胚；若存在“揉得过去却无法光滑变回”的四维怪球，该猜想即被推翻。据检索结果，OpenAI 于 2026 年 12 月 4 日发布题为《Exotic four-spheres detected by Khovanov homology》的预印本，alphaXiv 页面将其摘要记为“我们推翻四维光滑庞加莱猜想”，MathOverflow 上也有讨论指向该手稿。

**「影响与待核实点」** 若该反例经同行评审确认，将直接否定四维光滑庞加莱猜想这一长期悬案，并成为 AI 参与纯数学前沿研究的标志性案例；在此之前，研究者和读者应把该结论当作待验证的预印本主张，而非已确立的数学结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alphaxiv.org/abs/2612.exotic-four-spheres-khovanov-homology">Exotic four - spheres detected by Khovanov homology | alphaXiv</a></li>
<li><a href="https://mathoverflow.net/questions/518459/which-open-problems-are-settled-by-an-exotic-s4">gt.geometric topology - Which open problems are settled by an exotic ...</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#topology`, `#OpenAI`, `#research preprint`, `#unverified claim`

---

<a id="item-tech-news-3"></a>
### [P-256 是否已被攻破？社区激辩影响范围](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

Hacker News 上出现一篇题为《Yes, P-256 is probably cooked》的文章，主张 P-256 椭圆曲线密码学可能已被削弱。由于仅能获取标题与评论、缺少原文技术内容，该说法是已确认结果还是推测无法核实。评论者普遍将其理解为针对椭圆曲线的“小写 b”式削弱，而非全面攻破。

hackernews · int08h · 12月5日 17:37 · [社区讨论](https://news.ycombinator.com/item?id=50775795)

**「背景」** P-256 是广泛部署的 256 位椭圆曲线算法，用于 TLS 证书签名、密钥交换以及 SSH/PGP 密钥等场景。此前已有迹象显示其信任基础在收紧：据 ctlogs.dev 的统计，Chrome 将于 2027 年 3 月 15 日起停止信任使用 P-256 的 CA 密钥，而这类 CA 在 2026 年 11 月签发了 27.5% 的新 TLS 证书；Mozilla 也将 P-256 与 RSA-2048 归为较弱密钥。本次讨论正是在这一背景下，围绕 P-256 是否遭到“小写 b”式削弱展开。

**「实际影响」** 若该削弱成立，今天通过 HTTPS 等加密通道传输的 API 密钥、用户名和密码等秘密，可能在未来可预见的时间内被解密，即所谓“先收集、后解密”风险。评论者因此建议评估并迁移到更强的加密方案，而不是仅依赖 128 位安全强度。

**「社区讨论」** 有评论者指出，若 P-384 仍安全、NSA 仍推荐 RSA 2048 用于遗留系统，那么这次更像是“小写 b”式削弱，并质疑何种新数学能击破 ECC-256 却不影响 RSA-2048。另有评论者推测，这可能是一个理论攻击，最坏情况下把 ECC 安全强度削弱约三分之一，但还需尚未发现的中间优化才能实用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ctlogs.dev/blog/post-quantum-tls-certificates">Chrome P - 256 CA distrust: which CAs, 27.5% of certs | ctlogs.dev</a></li>
<li><a href="https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys">How to find and upgrade SSH and PGP keys using P ‑ 256 , ED25519...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curves`, `#P-256`, `#security`, `#post-quantum`

---

<a id="item-tech-news-4"></a>
### [NIST 将加快淘汰易受量子攻击的加密标准](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) ⭐️ 8.0/10

美国国家标准与技术研究院（NIST）于 2026 年 12 月 3 日表示，将很快发布修订后的时间表，加快淘汰易受量子攻击的现行加密标准，但未公布具体发布日期。NIST 称在评估 Anthropic 报告的研究结果后，仍对本机构制定的后量子密码标准的安全性抱有信心。该机构同时呼吁各机构加快向后量子密码迁移，并优先处理高风险和关键应用及系统。目前修订时间表的具体内容尚未公布，加快淘汰仍属已宣布的计划，而非已生效的规则。

telegram · zaihuapd · 12月5日 14:16

**「背景」** NIST 此前已发布过渡计划，规定易受量子攻击的公钥密码（如 RSA 和 ECC）在 2030 年后弃用、2035 年后在 NIST 标准与指南下禁止使用，这一 2030—2035 窗口用于兼顾低风险系统和受遗留条件约束的应用。此次声明表示将发布修订后的时间表以加快这一进程，但尚未公布具体日期。

**「对迁移工作的影响」** NIST 尚未公布修订后的具体时间表，因此各机构目前无法据此确定确切的淘汰截止日期；但 NIST 已明确要求优先迁移高风险和关键应用及系统，相关运营方应据此排定迁移优先级。NIST 同时表示，在评估 Anthropic 的研究结果后，仍对其后量子密码标准的安全性抱有信心，这意味着现有后量子标准仍是迁移目标，而非需要替换的对象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>
<li><a href="https://brlikhon.engineer/blog/post-quantum-cryptography-readiness-preparing-your-ai-systems-for-quantum-threats-in-2026">Post - Quantum Cryptography Readiness: Preparing Your AI Systems...</a></li>
<li><a href="https://pqc101.com/">Post - Quantum Cryptography , Explained</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">NIST Statement on Implications of Recent Research on... | NIST</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent... | OpenAI</a></li>
<li><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/">Relax, Anthropic Probably Didn’t Break Encryption. | WIRED</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#security standards`, `#cryptographic migration`

---

<a id="item-tech-news-5"></a>
### [“苦涩教训”适用于智能体记忆设计](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

Hatchery 博客文章《The bitter lesson for agent memory》主张，智能体记忆系统应优先采用通用学习，而非手工设计的结构化记忆。文章在 Hacker News 引发讨论，评论者围绕朴素记忆系统的缺陷、记忆的时效与作用域问题，以及自建替代方案展开交流。该文属于观点与分析，并非新系统发布或实测结果。

hackernews · tosh · 12月6日 00:06 · [社区讨论](https://news.ycombinator.com/item?id=50779419)

**「背景」** “苦涩的教训”源自 Rich Sutton 对 AI 研究史的总结：研究者常把领域知识手工写入智能体，这在短期内有效，但长期会趋于停滞；随着算力成本持续下降，能随算力扩展的通用方法最终占优。该文将这一论点套用到 LLM 智能体的记忆设计上，讨论手工设计记忆结构是否同样会被通用学习方式取代。

**「对开发者的影响」** 对正在为 LLM 智能体设计记忆层的工程师而言，这篇文章和讨论提示了一个具体风险：当记忆缺少时效与作用域标注时，智能体可能把旧陈述错误泛化，并在后续任务中据此“讲理”抵触新指令。评论者提出的应对方向包括对陈述做分类、建立数据本体，以及引入人工审核环节来批准或修正拟议事实。

**「社区讨论」** 有评论者称，Claude Code 首次启用记忆功能后，自己的“蜜月期”约持续一周，此后尝试多种自建方案，最终认同作者结论，并主张把规格、研究和想法以日期加 slug 的目录形式存放、不放在智能体热路径上。另有评论者认为朴素记忆系统很糟，因为人们陈述时几乎从不说明时效或作用域，导致智能体错误泛化。也有评论者批评许多人把自己想进限制性的框框，并列出 CLAUDE.md、MEMORY\_INDEX.md 等分层文件方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitter_lesson">Bitter lesson - Wikipedia</a></li>
<li><a href="https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf">The Bitter Lesson - University of Texas at Austin</a></li>
<li><a href="https://cottrell.github.io/notes/2025/08/20/bitter-lesson.html">The Bitter Lesson | Notes</a></li>

</ul>
</details>

**标签**: `#agent-memory`, `#LLM-agents`, `#AI-systems-design`, `#bitter-lesson`, `#software-engineering`

---

<a id="item-tech-news-6"></a>
### [DKIM 标准与 Debian OpenSSL 弱密钥漏洞的二十年纠葛](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

一篇技术分析文章指出，DKIM 于 2007 年以 RFC 4871 发布，恰好与 Debian OpenSSL 伪随机数生成器缺陷（CVE-2008-0166）的时间窗口重叠：该缺陷 2006 年被引入、2008 年才被发现并修复，导致当时生成的弱 DKIM 密钥被写入 DNS 并长期留存。badkeys 项目作者 Hanno Böck 在评论中确认，他在 2024 年披露该问题后，最新扫描仍发现相当数量的受影响主机。文章与讨论均属对既有漏洞历史的回顾性分析，而非新披露的安全事件。

hackernews · robinpie · 12月5日 19:12 · [社区讨论](https://news.ycombinator.com/item?id=50776787)

**「背景」** CVE-2008-0166 源于 Debian 对 OpenSSL 包的一处 Debian 专有改动，使随机数生成器变得可预测；该问题从 2006 年的 0.9.8c-1 版本起存在，直到 2008 年才由 Debian 安全公告 DSA-1571-1 披露并修复。这意味着在此期间于 Debian 及衍生系统上生成的加密密钥可能被暴力猜测。DKIM 规范 RFC 4871 恰在 2007 年发布，因此当时生成的 DKIM 密钥可能落入这一弱密钥集合。

**「实际影响」** 对仍在使用受影响密钥的域名而言，后果是具体的：badkeys 项目已公开托管 1024 至 4096 位等标准长度的脆弱私钥，只要 DKIM 公钥匹配已知的脆弱指纹，攻击者就能直接查到对应私钥并伪造有效签名。Hanno Böck 的扫描显示，即便在 2024 年披露之后，仍有相当数量的主机受影响，2024 年初的受影响名单包括 Cisco、Oracle、Skype 和 GitHub 等知名域名。运维方应使用 badkeys 等工具扫描自家 DNS 中的 DKIM 公钥，并轮换任何命中已知脆弱指纹的密钥。

**「社区讨论」** Hanno Böck 表示他早在 2024 年就指出过这一时间巧合，并称即便在披露之后，扫描仍显示大量受影响主机；AntiRush 补充他曾在 DebConf 做过相关演讲。pavinjoseph 分享了运维经验：2019 年因部分免费 DNS 服务商无法接受超过 255 字符的 TXT 记录，只能妥协使用 1024 位 DKIM 密钥，直到今年才切换到 2048 位。dwheeler 则建议直接修改规范，遇到弱密钥就忽略 DKIM 验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ubuntu.com/security/CVE-2008-0166">CVE-2008-0166 | Ubuntu Debian DSA-1571-1 : openssl - predictable random number ... Debian and Ubuntu OpenSSL packages contain a predictable ... A 2008 Debian Bug Still Signs Corporate Email | Panke CVE-2008-0166 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.tenable.com/plugins/nessus/32305">Debian DSA-1571-1 : openssl - predictable random number ...</a></li>
<li><a href="https://www.kb.cert.org/vuls/id/925211/">Debian and Ubuntu OpenSSL packages contain a predictable ... A 2008 Debian Bug Still Signs Corporate Email | Panke CVE-2008-0166 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://badkeys.info/">badkeys</a></li>
<li><a href="https://slides.hboeck.de/2025-nullcon-badkeys/">badkeys - Finding insecure cryptographic keys in DKIM, DNSSEC ...</a></li>
<li><a href="https://media.ccc.de/v/god2024-56276-the-debian-openssl-bug-and">The Debian OpenSSL bug and other Public Private Keys The Debian OpenSSL bug and other Public Private Keys - Hanno ... Playlist for &quot;German OWASP Day 2024&quot; - media.ccc.de A 2008 Debian Bug Still Signs Corporate Email | Panke Breaking DKIM and BIMI with the 2008 Debian OpenSSL Bug</a></li>

</ul>
</details>

**标签**: `#dkim`, `#email-security`, `#openssl`, `#vulnerability-history`, `#cryptography`

---

<a id="item-tech-news-7"></a>
### [ESLint 维护者回应为何不用 Rust 重写](https://github.com/eslint/eslint/discussions/21626) ⭐️ 7.0/10

ESLint 的 GitHub 讨论区出现一个由维护者参与的讨论，解释该项目为何不进行 Rust 重写。讨论涉及性能取舍、维护者负担以及语言选择，并提到 Oxlint/Oxc 等已有的 Rust 实现作为替代方案。该讨论在 Hacker News 上获得 245 分和 221 条评论，但来源未提供维护者的具体结论或任何重写计划。

hackernews · ksec · 12月5日 13:19 · [社区讨论](https://news.ycombinator.com/item?id=50773224)

**「背景」** ESLint 是用 JavaScript 编写的 JavaScript/TypeScript 代码检查工具，其性能在大型代码库和 CI 环境中长期受到关注。Rust 编写的 Oxc 工具链提供了替代方案 Oxlint：据 Oxc 文档，其架构移除了限制 ESLint 性能的结构性瓶颈，基准测试显示比 ESLint 快 50 到 100 倍。Oxc 项目还讨论过让 Oxlint 依赖 ESLint、在 Rust 中运行已支持的规则、在 Node.js 中运行尚未支持的规则，这与本次讨论中“是否重写 ESLint”的问题直接相关。

**「对用户的影响」** 对关注 ESLint 性能的用户而言，讨论中提到的 Oxlint 是基于 Oxc 编译器栈、用 Rust 编写的 JavaScript/TypeScript 高性能 linter，可作为现有选择之一；但来源未说明其与 ESLint 的规则兼容程度或迁移成本。

**「社区讨论」** 有评论者以 Rust 项目成员身份呼吁，不要纠缠你所使用项目的维护者要求用 Rust 重写，除非是朋友、同事或付费获得相应支持。另有评论者认为“够快就行”不是好理由，更快的程序就是更好的程序；也有人认为用 JavaScript 构建服务器和开发工具是错误，因为在 CI 等规模化场景下 JS 的低效更明显，并称 ESLint 在大代码库上速度慢、内存占用高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/oxc-project/oxc/discussions/10342">Oxlint Plugins Written In JavaScript · oxc -project oxc · Discussion ...</a></li>
<li><a href="https://oxc.rs/docs/guide/usage/linter.html">A collection of high-performance JavaScript tools written in Rust</a></li>

</ul>
</details>

**标签**: `#eslint`, `#rust`, `#javascript`, `#open-source`, `#performance`

---

<a id="item-tech-news-8"></a>
### [OpenSSH 默认生成密钥改为 ECDSA NISTP384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 7.0/10

OpenSSH 将 ssh-keygen 默认生成的密钥类型从原先的默认值改为 ECDSA NISTP384。该改动以提交 5b63da24d393ec5f08ec4371e09b692fc86587a8 的形式出现在 openssh-portable 仓库中，属于代码层面的默认值调整，而非可选的额外算法。紧随其后的提交据社区成员指出为“Add support for composite ML-DSA 87 / ECDSA p384”，对应 IETF 的 SSHM 复合签名草案，但该后续能力与本次默认值变更应分开看待。

hackernews · throw0101d · 12月5日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50772977)

**「背景」** 此前 OpenSSH 的 ssh-keygen 在未指定类型时默认生成 Ed25519 密钥。据外部报道，2026 年 12 月 3 日的提交将默认类型改为 ECDSA，并把 ECDSA 默认位数从 256 位提高到 384 位，改动仅涉及 ssh-keygen.c 中的几行，显式指定 -t ed25519 仍可生成 Ed25519 密钥。

**「对运维与兼容性的影响」** 默认密钥类型变更后，新生成的密钥将与旧服务器和旧客户端产生兼容性差异，运维人员需要按评论建议先备份现有密钥，并将新公钥追加到 authorized\_keys，在确认所有目标系统接受新密钥之前保留旧条目。同时，IETF 的 draft-ietf-sshm-composite-sigs-01 草案正在定义将 ML-DSA 与 Ed25519、ECDSA 组合的 SSH 复合签名方案，这意味着当前的默认值调整可能只是向抗量子签名迁移的过渡步骤。

**「社区讨论」** 有评论者质疑为何不转向 Curve448，认为其参数来源透明、实现更不易出错且安全余量（224 位）高于 P-384（192 位），但指出其互联网标准支持不足。另有评论者提醒，在手动编译或升级 OpenSSH 客户端前应备份现有密钥，并先在各类发行版的最旧服务器上逐一测试，采用追加新公钥到 authorized\_keys、验证通过后再删除旧条目的迁移方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techaiwire.com/articles/openssh-ssh-keygen-default-ecdsa-p384-ed25519/">OpenSSH ssh-keygen default key: Ed25519 to ECDSA P-384</a></li>
<li><a href="https://www.pk-sharma.com/briefing/openssh-switches-default-ssh-keygen-key-type-to-ecdsa-p384">OpenSSH commit switches the default ssh-keygen key to ECDSA P ...</a></li>
<li><a href="https://www.inyourgeek.com/en/articles/2026-12-05-openssh-ssh-keygen-troque-ed25519-contre-ecdsa-384-bits">OpenSSH: ssh-keygen swaps Ed25519 for 384-bit ECDSA as its ...</a></li>
<li><a href="https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/">draft-ietf-sshm-composite-sigs-01 - Post-Quantum Composite ...</a></li>
<li><a href="https://datatracker.ietf.org/doc/html/draft-ietf-sshm-composite-sigs-01">draft-ietf-sshm-composite-sigs-01</a></li>

</ul>
</details>

**标签**: `#openssh`, `#cryptography`, `#security`, `#post-quantum`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [马斯克承认特斯拉 HW3 芯片存在缺陷，涉及约 400 万辆车](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/?utm_source=chatgpt.com) ⭐️ 7.0/10

马斯克在特斯拉年度股东大会上承认，约 400 万辆汽车搭载的 HW3 自动驾驶芯片存在硬件缺陷。他表示，芯片网络控制器的第三方设计问题使有效内存带宽仅为 AI4 的约 1/8，低于原定的约 1/3。特斯拉曾承诺搭载 HW3 的车型具备完全自动驾驶所需的硬件，但马斯克此前称 HW3 无法支持无监督 FSD。他还表示，已购买 FSD 的 HW3 车主换购 HW4 新车时可转移 FSD 并获得购车折扣，但未公布细则。

telegram · zaihuapd · 12月5日 09:48

**「背景」** HW3（亦称 AI3）是特斯拉较早一代的自动驾驶硬件，特斯拉曾承诺搭载该硬件的车辆具备实现完全自动驾驶所需的计算能力。据 Not a Tesla App 报道，马斯克此次披露的第三方芯片缺陷使 HW3 的实际性能远低于原设计，而受影响车主仍在等待特斯拉尚未公布细节的硬件升级方案。

**「影响」** 对约 400 万名 HW3 车主而言，这一承认意味着其车辆无法通过现有硬件实现无监督 FSD，此前随车购买的 FSD 能力承诺面临兑现问题。特斯拉目前仅给出换购 HW4 车辆时转移 FSD 并享受折扣的方向性说法，具体条件、适用范围和费用尚未公布，车主在做出换购决定前需等待正式细则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notateslaapp.com/news/5139/musk-reveals-hw3-bug-that-crippled-performance-whats-next-for-hw3-fsd-owners">Musk Reveals HW 3 Bug That Crippled Performance... - Not a Tesla App</a></li>
<li><a href="https://wccftech.com/tesla-ai3-hardware-bug-third-party-ip-memory-bandwidth/">Tesla CEO Elon Musk Revealed That A “Hardware Bug” Inside...</a></li>

</ul>
</details>

**标签**: `#tesla`, `#autonomous driving`, `#hardware defect`, `#ai chips`, `#fsd`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署 BAAJA 法案，加快能源项目审批](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 8.0/10

美国总统特朗普于周四签署《两党美国可负担性与就业法案》（BAAJA），这是数十年来联邦审批制度最大规模的改革，旨在通过调整环境审查流程和缩短诉讼窗口来加快能源与基础设施项目建设。白宫在 10 月称该法将使普通家庭每年电费减少 178 至 251 美元，但这是政府预测；荣鼎集团估计到 2040 年每年仅减少 50 至 78 美元。

rss · CNBC Finance · 12月5日 16:58

**「背景」** 美国能源项目长期受审批拖累，例如力拓的 Resolution Copper 铜矿从提交文件到获得最终环境批准用了 13 年，SunZia 输电线路建设仅 3 年但审批耗时近 20 年，而全美约 70%的输电线路已使用至少 25 年。

**「影响」** 输电项目可能是最大受益者，因为新法允许联邦能源监管委员会在州政府未能决策时介入；数据中心则需为专供其使用的配套设施支付全额成本，影响好坏参半。

**标签**: `#energy permitting reform`, `#US energy policy`, `#grid infrastructure`, `#critical minerals`, `#data center power demand`

---

<a id="item-finance-news-2"></a>
### [美众议院公布黄仁勋问询笔录，英伟达因内控缺陷推迟季报](https://apnews.com/article/nvidia-jensen-huang-trump-congress-03fc40c64c91eb145d892ad6d4fe299f) ⭐️ 8.0/10

美国众议院外交委员会公布英伟达 CEO 黄仁勋的问询笔录，称他 138 次回答“不记得”、122 次回答“不知道”；英伟达同日披露，因财务报告内部控制存在重大缺陷，无法按时提交截至 10 月 25 日的季报。

telegram · zaihuapd · 12月5日 05:02

**「背景」** 黄仁勋本周二（12 月 1 日）先在众议院相关委员会闭门作证，两天后再出席参议院公开听证；众议院外交委员会于周五（12 月 4 日）公布了这份闭门问询笔录。英伟达董事会则于 11 月 8 日启动独立调查，焦点是黄仁勋与一名前高管的关系，公司称正是这一调查导致季报无法按期提交。

**「影响」** 英伟达推迟提交季报，意味着投资者暂时无法获得截至 10 月 25 日季度的经审计财务数据；公司称内控存在重大缺陷，但已发布的合并财报未因此错报。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/04/politics/jensen-huang-transcript-takeaways">Takeaways from Jensen Huang ’s closed-door interview | CNN Politics</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/nvidia-delays-quarterly-filing-amid-222736785.html?fr=sycsrp_catchall">NVIDIA delays quarterly filing amid Huang probe and control ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#corporate governance`, `#financial reporting`, `#congressional oversight`, `#semiconductors`

---

<a id="item-finance-news-3"></a>
### [黄仁勋称特朗普最初要求英伟达在华芯片销售分成 50%，最终定为 25%](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 8.0/10

英伟达 CEO 黄仁勋 12 月 1 日在美国国会闭门听证中称，特朗普最初要求从英伟达在华芯片销售中分成 50%，他还价 15%，最终同意特朗普提出的 25%。美国众议院外交委员会和中国问题特别委员会 12 月 4 日晚公布了这份 253 页的听证记录。

telegram · zaihuapd · 12月5日 07:04

**「背景」** 此前，英伟达与竞争对手 AMD 已同意就相关对华芯片销售收入向美国政府上缴 15%，而英伟达获准向中国销售其更高端的芯片。黄仁勋的上述说法出自美国众议院外交委员会和中国问题特别委员会 12 月 4 日晚公布的 253 页闭门听证记录。

**「影响」** 若该 25%分成安排属实，英伟达对华芯片销售的收入将按比例上缴美国政府，直接影响其中国业务利润；这一安排的具体适用范围和执行方式尚未由正式政策文件确认。

<details><summary>参考链接</summary>
<ul>
<li>Trump Initially Demanded 50% of Nvidia&#x27;s China Chip Sales, CEO Says</li>

</ul>
</details>

**标签**: `#Nvidia`, `#US-China tech policy`, `#semiconductors`, `#export controls`, `#Trump administration`

---

<a id="item-finance-news-4"></a>
### [OpenAI 上市前调整重心：营收取代用户数成首要指标](https://news.bloomberglaw.com/antitrust/openai-tells-staff-to-target-revenue-as-north-star-before-ipo) ⭐️ 7.0/10

据彭博法律报道，OpenAI 总裁 Greg Brockman 在内部备忘录中要求员工优先做短期内能拉动营收的事，不再把扩大用户规模放在首位，并改用“时间折现收入”作为下一阶段指标，以在 2027 年 IPO 前改善财务数据。

telegram · zaihuapd · 12月5日 08:54

**「背景」** 据彭博查阅的内部备忘录，OpenAI 总裁 Greg Brockman 表示，公司在 IPO 前将不再把用户数量作为最重要的指标。此前 OpenAI 长期以周活跃用户数等用户规模数据作为对外强调的核心指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-04/openai-tells-staff-to-target-revenue-as-north-star-before-ipo">OpenAI Tells Staff to Target Revenue Before IPO - Bloomberg</a></li>
<li><a href="https://aiweekly.co/alerts/brockman-makes-time-discounted-revenue-openais-north-star">Brockman Makes &#x27;Time-Discounted Revenue&#x27; OpenAI&#x27;s North Star</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#IPO`, `#AI industry`, `#corporate strategy`, `#revenue metrics`

---