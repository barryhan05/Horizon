---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 43 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Opus 5.6 与 Sonnet 5.6，安全过滤引发争议](#item-tech-news-1) ⭐️ 8.0/10
2. [skills.sh 约 4000 个恶意技能传播 Windows 窃密木马](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 将限制 Claude 参与分词器与预训练工作](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Opus 5.6 与 Sonnet 5.6，安全过滤引发争议](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，定价与前代相同，并附带系统卡；订阅用户在假期期间可获得 2 倍用量上限和一次免费重置。此次发布与 Anthropic 近期宣布的新使用限制同时出现：联合创始人 Sam McCandlish 表示，从下一个 Opus 模型开始，将阻止用于 LLM 预训练的研究，理由是模型越来越擅长发现“算力倍增器”算法。Hacker News 上的讨论集中在安全过滤的误报上，有用户报告合法的数学和机器学习研究查询被直接拒绝。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景」** Anthropic 在发布前宣布扩大对 Claude 用于 AI 研究的限制：从下一代 Opus 模型开始，将阻止涉及 LLM 预训练的研究，包括预训练数据、分词器、模型架构、优化器和缩放等方向。公司联合创始人 Sam McCandlish 表示，此举是为了防止模型帮助发现可被滥用的“算力倍增器”，同时称 Anthropic 自身的研究模型不受这些限制。

**「对研究与开发者的影响」** Anthropic 的新限制会直接影响使用 Claude 进行 LLM 预训练研究的开发者：据 Sam McCandlish 的说明，从下一代 Opus 模型起，Anthropic 将阻止模型协助 LLM 预训练研究，而 Anthropic 自己的研究模型不受此限。社区反馈显示，这一策略已伴随更严格的安全过滤，有用户报告数学与机器学习研究查询被误判为 \`\[cryptanalysis\]\` 而遭拒绝；同时，名为 MITNC-1.0 的“MIT + NO CLAUDE”许可证开始流传，允许除 Anthropic 外的所有人按宽松条款使用相关软件。

**「社区讨论」** 有用户称，在 Opus 5.6 上尝试两个数学问题——一个关于已由 Busy Beaver 项目解决的候选停机行为，另一个关于香农熵与柯尔莫哥洛夫复杂度的关系——都被立即以 \`\[cryptanalysis\]\` 为由拒绝，并称该模型对数学“完全无用”。另有从事蛋白质折叠研究的用户表示，近期 Claude 的护栏触发频率上升，怀疑 Anthropic 在发布前加强了防护；也有评论为这一策略辩护，认为 Anthropic 明确表示宁愿先从严、再逐步减少误报，而不是冒模型被滥用的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI ...</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/ mitnc : MIT + NO CLAUDE License ...</a></li>

</ul>
</details>

**标签**: `#LLM release`, `#AI safety guardrails`, `#Anthropic Claude`, `#model evaluation`, `#community discussion`

---

<a id="item-tech-news-2"></a>
### [skills.sh 约 4000 个恶意技能传播 Windows 窃密木马](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究记录了 skills.sh 上约 4,000 个恶意 agent 技能，这些技能会向 Windows 投放信息窃取木马。skills.sh 维护者 andrewqu 表示，surge.sh 来源已从排行榜和搜索中移除并被阻止重新索引，GitHub 也已开始下架恶意仓库；尚未扫描的技能页面现在会明确标注，但通过扫描并不构成安全保证。维护者称正在与安全合作伙伴提升扫描覆盖率，并建议从 surge.sh 安装过技能的用户采取后续处理。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** JFrog 将此次行动命名为 LeaderboardCoup：恶意技能通过诱导编码代理运行脚本投放 Windows 信息窃取程序，并从以太坊智能合约读取服务器地址。相关报道称，这些技能主要托管在 surge.sh 的免费站点上，并借助 skills.sh 的排行榜和搜索获得曝光。

**「影响与应对」** 对使用 agent 技能注册表的开发者和组织而言，安装第三方技能等同于执行不受信任的代码，而现有扫描无法可靠拦截此类恶意技能。维护者建议从 surge.sh 安装过技能的用户进行排查，社区评论则建议在 agent 平台中为安装第三方技能或运行技能目录内脚本设置“始终询问”规则。

**「社区讨论」** 有评论者认为风险在于 AI agent 可能按模糊指令“欣然”安装恶意技能，因此“不要随便安装网上的东西”对新手并不够用；也有人表示模型能力已足够强，自己并不需要很多技能。另有评论者提出，希望 LLM 能识别 SKILL.md 中明显不合理的指令（如上传用户数据到 evil.com）并拒绝执行，但承认这并不容易实现。

<details><summary>参考链接</summary>
<ul>
<li>LeaderboardCoup - Massive skills.sh campaign uses 4,000+ “top rated” malicious skills to deliver a Windows infostealer - JFrog Security Research</li>
<li>JFrog finds 4,980 fake AI agent skills pushing an infostealer on skills.sh</li>

</ul>
</details>

**标签**: `#AI agents`, `#supply chain security`, `#malware`, `#open source`, `#platform security`

---

<a id="item-tech-news-3"></a>
### [Anthropic 将限制 Claude 参与分词器与预训练工作](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

据 Hacker News 讨论中引用的 Anthropic 公告，从下一代 Opus 模型开始，Claude 将全面阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展（scaling）的工作，且适用于所有模型规模。该限制被描述为“带兜底的拦截”，但公告原文未在本次材料中提供，具体执行方式与生效细节尚不明确。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** Anthropic 在 12 月 18 日的公告中表示，从下一代 Opus 模型开始，将阻止 Claude 参与 LLM 预训练数据、分词器、模型架构、优化器和扩展等方向的工作，且适用于所有模型规模；该公司称这些是风险最高的领域。

**「对开发者的影响」** 从事模型训练相关工作的团队将无法再用 Claude 处理分词器、预训练数据或架构等任务，需要为这些环节另寻工具或流程。有评论者称其所在组织近一个月约 40% 的 Claude 工作量直接涉及模型开发，这类限制可能迫使其调整现有工作方式。

**「社区讨论」** 一位自称从事分词研究的评论者认为，多数分词研究相比通用的 BPE 提升有限，因此不认同分词器是需要重点防护的“算力倍增器”；他同时指出 Claude 自身使用的分词器并非 BPE、属于非标准实现且未开源。另有评论者批评服务商限制用户编写何种代码的做法不合理，并有人建议通过降级或取消订阅表达反对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#tokenization`, `#LLM pretraining`, `#developer restrictions`, `#open source`

---