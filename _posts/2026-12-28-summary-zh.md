---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-1) ⭐️ 8.0/10
2. [Asahi Linux 7.4 进展报告：触控板与音频驱动逆向工程](#item-tech-news-2) ⭐️ 7.0/10
3. [SHA-512 缩减轮碰撞攻击推进至 38 步](#item-tech-news-3) ⭐️ 7.0/10
4. [GPU 上解析 JSON 的算法与 pleasant 库](#item-tech-news-4) ⭐️ 7.0/10
5. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-5) ⭐️ 7.0/10
6. [特朗普拒签芯片出口管制法案，法案仍将自动生效](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润同比增长 14.8%，电子设备利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 称其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，该猜想是七大千禧年大奖难题之一。相关结果已发布在 GitHub 上，距其 12 月 19 日提出较弱形式的证明仅隔 6 天。这两份证明仍需独立审查和验证；据称该模型在过程中提出两个新数学理论，其中一个横跨 4 篇配套长文。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是千禧年大奖难题之一，此前 OpenAI 于 12 月 19 日在 GitHub 发布了针对椭圆曲线较弱形式的证明预印本。此次更强形式的证明距该预印本仅 6 天，但两份证明均尚未经过独立审查。

**「影响与待验证之处」** 在独立审查完成前，这一结果只能视为未经证实的声明，数学界尚不能据此认定 BSD 猜想或其更强形式已被证明。伦敦数学教授 Abhishek Saha 称，该过程显示出类似递归自我改进的迹象，但这属于个人评价，而非对证明正确性的确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf">math/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture ...</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#OpenAI`, `#BSD conjecture`, `#research verification`, `#automated theorem proving`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 7.4 进展报告：触控板与音频驱动逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布 7.4 进展报告，记录了针对 Apple Silicon 的持续逆向工程与驱动开发工作，重点包括 Apple 触控板与 Taptic Engine 的工作机制，以及音频采样率相关问题的处理。报告未提供可核实的性能数据或具体版本兼容性细节，属于阶段性进展更新。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是面向 Apple Silicon Mac 的 Linux 移植项目，其进展报告通常随 Linux 内核版本发布，记录驱动开发与向主线内核提交补丁的工作。本期报告对应 Linux 7.4，延续了此前周期向上游提交补丁的做法，并介绍了触控板与音频采样率等方面的逆向工程细节。

**「社区讨论」** Hacker News 评论普遍赞赏报告的技术深度，有读者称其对 Apple 触控板的拆解比此前见过的任何资料都更深入，也有人特别提到音频采样率部分所需的逆向工程知识。另有用户表示在 Touch ID 支持前暂不安装，并希望 M1 Pro 不会过早退出支持；还有人询问 Asahi 与其他“Linux on ARM Mac”项目相比的现状。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>

</ul>
</details>

**标签**: `#linux`, `#apple-silicon`, `#reverse-engineering`, `#drivers`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [SHA-512 缩减轮碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新论文报告了对 38 步 SHA-512 的实际碰撞攻击，工作量约为 2^53.58，较此前结果有明显改进。但 SHA-512 完整算法为 80 步，该攻击仅覆盖不到一半的轮数，因此并不构成对已部署算法的破解。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 的压缩函数共执行 80 步，而密码分析中的碰撞攻击通常先在缩减步数的版本上验证方法，再逐步向完整算法推进。该论文报告的 38 步碰撞攻击成本约为 2^53.58 次压缩，仍远低于攻击完整 80 步 SHA-512 所需的代价。

**「实际影响」** 对使用完整 80 步 SHA-512 的系统而言，这一结果不改变当前的安全评估；其意义在于缩减轮数密码分析的进展，以及论文称相关方法可延伸至 38–39 步 SHA-256。

**「社区讨论」** 评论者普遍认为标题夸大了实际影响，强调 38 步远未触及 80 步的完整算法。有评论指出，从 38 步到 39 步的工作量从 2^53.58 跃升至 2^93.01，显示出明显的难度断崖；也有人主张应优先选择更大的安全参数。

**标签**: `#cryptography`, `#hash functions`, `#SHA-512`, `#cryptanalysis`, `#security`

---

<a id="item-tech-news-4"></a>
### [GPU 上解析 JSON 的算法与 pleasant 库](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

一篇技术博客介绍了在 GPU 上解析 JSON 的算法，并附带作者开发的 \`pleasant\` 库。作者表示，该系列文章的目的是分享底层算法并展示 \`pleasant\`，目前正在本地优化，目标是让解析器在原始吞吐量和能效上超过 simdjson，但尚未公布与 simdjson 的基准测试结果。作者还提到使用 \`graph.profile\(\)\` 查看计算图各阶段的 GPU 耗时来指导优化。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** GPU 上的 JSON 解析并非全新方向：cuJSON 已提供面向 GPU 的并行 JSON 解析器，并配有用于遍历解析结果的迭代器。当前文章的重点是介绍其并行扫描与状态机算法，以及配套的 \`pleasant\` 库；作者表示与 simdjson 的基准测试仍在进行中。

**「实际影响」** 对需要解析 JSON 的开发者而言，是否采用 GPU 解析取决于文档大小、批处理规模以及数据是否已驻留 GPU：评论指出，小文档的传输与启动开销可能抵消并行收益，而作者也承认与 simdjson 的基准测试尚未完成。若工作负载涉及大批量或 GPU 常驻数据，可关注 \`pleasant\` 及 StringZilla v6 候选版中已有的 NVIDIA、AMD、Apple GPU 后端，但当前证据尚不足以确认其相对 CPU 解析器的吞吐或能效优势。

**「社区讨论」** 有评论者指出 cuJSON 已在 ASPLOS 发表论文并开源，质疑该工作是否在重复已有研究；另一位评论者认为小文档上 GPU 的传输开销会抵消收益，更有意义的是确定大文件或批处理的阈值，尤其是在结果留在 GPU 上的情况下，并指出缺少计入数据传输的测量。还有评论者提到 StringZilla v6 候选版本已提供 NVIDIA、AMD、Apple 的 GPU 后端，用于其 UStore 数据库引擎中衔接 OLTP 与 OLAP。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON Parser for...</a></li>
<li><a href="https://pypi.org/project/cujson/">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>
<li><a href="https://news.ycombinator.com/item?id=51075712">JSON Huang: an algorithm for parsing JSON on GPUs | Hacker News</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance engineering`, `#SIMD`

---

<a id="item-tech-news-5"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士 12 月 27 日宣布已完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产，先行投产八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。SK 海力士 6 月已开始 12 层 48 GB 版本的送样，彭博称此次提前量产正值其与三星电子竞争加剧之际。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM4E 是 SK 海力士面向 AI 加速器的高带宽内存下一代产品，其上一代 HBM4 已用于供应英伟达等 AI 芯片厂商。SK 海力士 6 月已开始 12 层 48 GB 版本送样，此次则提前启动八层 32 GB 版本量产，以应对客户需求变化。

**「影响」** 对 AI 加速器与内存供应链而言，八层 32 GB 版本先行量产意味着 HBM4E 的供货节奏提前，但 12 层 48 GB 版本目前仍处于送样阶段，更高容量配置的可用时间尚未公布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.morningstar.com/news/pr-newswire/20261226cn26747/sk-hynix-completes-development-and-begins-mass-production-of-hbm4e">SK hynix Completes Development and Begins Mass Production of ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry">SK Hynix Starts Mass Output of HBM4E Early Amid Samsung ...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#DRAM`

---

<a id="item-tech-news-6"></a>
### [特朗普拒签芯片出口管制法案，法案仍将自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但明确不会行使否决权，法案将于 2027 年 1 月 1 日自动生效。该法案把此前依赖商务部行政规则的芯片性能门槛（如总处理性能 TPP、DRAM 带宽）写入联邦法律，并新增受控芯片位置验证、远程云算力访问许可、代工产能与对华出货比例限制，以及将设备维护服务纳入许可的域外条款。法案还首次把“模型蒸馏”类模型提取行为纳入实体清单与资产冻结范围，并将单次违规民事罚款上限从 30 万美元提高到 120 万美元或交易金额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华 AI 芯片出口限制主要依据商务部的行政规则，总统和行政部门在调整门槛与放行许可上拥有较大裁量权。据 CNN 报道，该法案在国会两院获得一致通过，是本届国会年末最后一批立法之一，当时正值英伟达先进芯片被走私进入中国的争议持续发酵。

**「对产业的影响」** 由于性能门槛由行政规则变为法律，行政部门今后若要放松对华芯片管制需经国会修法，企业不能再指望单方面放行。出口受控芯片的厂商需满足位置验证要求，通过境外云数据中心向受关注国家提供受控 AI 芯片算力的服务商需申请许可，晶圆代工厂对华及澳门累计出货量不得超过其在美国境内交付量的 50%，且已售设备的维护与技术服务也需许可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/27/politics/trump-ai-chip-bill">Trump says he won’t sign chip export bill, but will allow it to take effect</a></li>

</ul>
</details>

**标签**: `#export controls`, `#AI chips`, `#semiconductors`, `#Nvidia`, `#US-China policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润同比增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月中国工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元人民币；其中电子设备制造商利润同比增长 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局称，人工智能相关设备的持续需求带动了工业利润增长；11 月当月，工业企业利润同比增长 4.9%。

**标签**: `#China economy`, `#industrial profits`, `#electronics`, `#economic data`, `#National Bureau of Statistics`

---