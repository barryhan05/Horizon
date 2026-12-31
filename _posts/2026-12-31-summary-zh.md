---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 35 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Ladybird 浏览器引擎发布 Windows Alpha 版](#item-tech-news-1) ⭐️ 8.0/10
2. [NIST 更新后量子密码迁移时间表](#item-tech-news-2) ⭐️ 7.0/10
3. [CCC 演讲演示终端模拟器指纹识别](#item-tech-news-3) ⭐️ 7.0/10
4. [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：多数官员支持继续加息，部分不排除 50 个基点](#item-finance-news-1) ⭐️ 9.0/10
2. [工信部、市场监管总局赴比亚迪等企业督导优化账期管理](#item-finance-news-2) ⭐️ 7.0/10
3. [市场监管总局发布外卖补贴规范十条](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 是一个从零开始编写的独立浏览器引擎，现已发布 Windows Alpha 版。该版本仍处于早期阶段，尚无来源内容说明其具体功能范围、系统要求或正式发布时间。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零编写的独立开源浏览器引擎，此前已提供 macOS 和 Linux 的 alpha 版本。此次 Windows alpha 使用同一引擎，并采用 Direct3D 渲染、GPU 视频解码和沙箱运行网页内容；据外部报道，该版本为 2026.53.0，面向 x64 Windows，并支持自动更新。

**「社区讨论」** 有评论者认为 Ladybird 是首个适合嵌入的非 Chromium 引擎，并看好其用于 Electron、Tauri 等框架；也有人报告在 macOS 上部分高强度 canvas 和 WebAssembly 场景比 Chrome 略慢，但认为从零编写引擎本身令人印象深刻。另有用户实测内存占用从空载约 112MB 到打开多个重站点约 1.5GB，并称关闭页面后内存会迅速回落。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://xerj.org/science/ladybird-2026-53-0-windows-browser-alpha">Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org</a></li>

</ul>
</details>

**标签**: `#browser-engine`, `#open-source`, `#windows`, `#web-platform`, `#embedding`

---

<a id="item-tech-news-2"></a>
### [NIST 更新后量子密码迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速迁往后量子密码；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519 等椭圆曲线算法，称前三类最脆弱、需立即缓解。指南还称 RSA 等算法将在 2028 年底后弃用，并拟于 2032 年底后全面禁用。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 的密码算法迁移项目此前已给出从 RSA 和椭圆曲线密码转向后量子算法的路线图；此次更新把小于 384 位的椭圆曲线（包括 P-256 和 Ed25519）列为现已弃用，并建议立即迁移，同时将 2027 年 12 月 31 日设为禁用期限。

**「对系统运营者的直接影响」** 使用小于 384 位椭圆曲线算法的系统运营者需要把迁移排期提前到 2027 年 12 月 31 日之前，因为该日期之后这些算法将被禁用；RSA 等算法则需在 2028 年底后完成弃用，并在 2032 年底前全面替换。声明将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱的三类，要求立即缓解，因此依赖这些算法的现有部署应优先排查。

**「社区讨论」** 有评论者认为，2028 年底才弃用 RSA 和 P-384 及以上曲线的时间表过于漫长，在风险变化很快的当下难以接受；也有人推测五机构可能在 1 月中旬公布更具体的内容，并认为此次唯一显著变化是给出了全面转向后量子算法的激进时间表。另有评论者怀疑 256 位椭圆曲线的突破来自经典攻击而非量子计算机，并借此推动迁移；也有非密码学背景的用户询问当前生成 SSH 密钥和 JWT 应使用哪些算法。

<details><summary>参考链接</summary>
<ul>
<li>Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li>Transition Timelines - Cryptographic Algorithm Transitions | CSRC | CSRC</li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#standards`, `#security`

---

<a id="item-tech-news-3"></a>
### [CCC 演讲演示终端模拟器指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 大会上，一场题为《Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color》的演讲演示了如何通过精心构造的转义序列对终端模拟器进行指纹识别。演讲探讨了终端在接收数 KB 精心构造的转义序列时会泄露多少信息，并展示了识别技术及客户端信息泄露演示。该演讲属于技术会议分享，目前没有公开的源码或独立测量结果。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常通过环境变量（如 TERM）向程序声明自身类型，但许多终端并不主动自报身份，或声明值过于笼统（如 xterm-256color）。程序因此可以发送特定的转义序列并观察终端的响应，从而推断其具体实现。

**「实际影响」** 对终端用户而言，这意味着远程程序或 SSH 服务端可能通过转义序列探测识别本地终端软件，构成隐私泄露面；对开发者而言，识别结果可用于适配字体渲染或终端能力，但依赖启发式自动检测可能不可靠。

**「社区讨论」** 评论者 jquast 表示自己多年从事该领域，指出可通过独特的 Unicode 宽度测量识别不自报身份的终端，并称光标位置报告（CPR）的自动响应延迟也是很好的终端软件指标。icecheese 提到 ASCII 艺术编辑器 Durdraw 若知道用户所用字体，可更准确地导出 PNG/GIF，是识别字体的具体用例。nuc1e0n 则认为依赖不可靠启发式自动检测 256 色或 24 位 ANSI 支持是一种隐私侵犯，主张直接询问用户。Bender 询问指纹识别代码是否会公开。

**标签**: `#terminal-emulators`, `#fingerprinting`, `#security-privacy`, `#escape-sequences`, `#systems`

---

<a id="item-tech-news-4"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型。小米报告该模型在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率，并在小米汽车工厂拆料箱工位驱动两台机器人连续 20 小时自主作业、折叠 3,294 个料箱。小米还称该模型用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务。上述数据均为厂商自报，经二手聚合来源转述，尚待独立验证。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 小米称 Xiaomi-Robotics-2 用五分之一微调数据即可达到上一代使用全量数据的表现，但来源未给出上一代模型的名称、发布时间或具体评测条件。该模型在 48 项开放任务评测中的成绩，以及小米汽车工厂拆料箱工位连续 20 小时、折叠 3,294 个料箱的部署结果，均为小米自行报告，尚无独立复现。

**「对使用者的影响」** 若小米按计划开源模型并提供 API，开发者可在不自行训练的情况下接入该具身模型；但开源与 API 目前仍是计划，尚未公布发布时间、许可条款或接口细节。

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#open source`, `#benchmarks`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：多数官员支持继续加息，部分不排除 50 个基点](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都认为，在基准情景下进一步上调联邦基金利率目标区间可能是合适的；少数官员表示，若通胀未能令人信服地向 2%目标取得进展，加息 50 个基点也可能变得合适。该次会议已一致决定加息 25 个基点，将利率目标区间上调至 4%-4.25%。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 会议纪要还显示，官员们将既不刺激也不抑制增长的“中性利率”集体估计上调至 3.4%，比 9 月预测高 0.2 个百分点，比一年前高 0.4 个百分点；多数官员认为通胀向 2%目标取得的进展已经停滞，并将通胀持续归因于数据中心建设带来的投入需求、能源价格高企以及关税传导成本。

**「影响」** 若美联储按纪要所示继续加息，家庭和企业的借贷成本可能进一步上升，而市场目前预计 1 月 26 日至 27 日会议再加息 25 个基点的概率较高。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [工信部、市场监管总局赴比亚迪等企业督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织第三方机构专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导调研货款支付方式、管理机制和实际付款周期，督促企业落实《保障中小企业款项支付条例》、及时支付供应商账款。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 工信部表示，下一步将会同有关部门建立监督检查机制，常态化推动优化账期，按“企业报送、专班核查、专家评议、公开发布”的思路，对汽车、动力电池企业账款支付情况开展调研评估。

**标签**: `#China regulation`, `#auto industry`, `#supply chain finance`, `#SME payments`, `#industrial policy`

---

<a id="item-finance-news-3"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制平台内经营者参加补贴活动，也不得要求经营者、外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则信息。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，平台“拼补贴、拼价格、控流量”损害经营者、骑手和消费者利益，加剧非理性竞争，因此出台该规范；规范还要求平台不得以长期、大额补贴排除、限制竞争，不得利用资本优势实施垄断或不正当竞争。

**标签**: `#regulation`, `#food delivery`, `#platform economy`, `#antitrust`, `#China`

---