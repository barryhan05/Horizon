---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [匿名 Lean 证明宣称解决奇点消解问题](#item-tech-news-1) ⭐️ 8.0/10
2. [腾讯 Hy4 与 HyProver 宣称解出 140 道开放数学题中的 65 道](#item-tech-news-2) ⭐️ 8.0/10
3. [天问二号完成小行星 2016HO3 首次采样](#item-tech-news-3) ⭐️ 8.0/10
4. [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化语料](#item-tech-news-4) ⭐️ 8.0/10
5. [NSA 拟限制 AI 密码学研究，三家 AI 公司暂停相关工作](#item-tech-news-5) ⭐️ 8.0/10
6. [椭圆曲线离散对数挑战网站引发破解成本讨论](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [奔驰与劳方初步协议：保留德国全部工厂，员工每周无偿多干 2.5 小时](#item-finance-news-1) ⭐️ 7.0/10
2. [纳斯达克启动每周 5 天、每天 23 小时交易模式](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [匿名 Lean 证明宣称解决奇点消解问题](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

一份匿名发布的 Lean 形式化证明声称解决了代数几何中长期悬而未决的奇点消解问题，页面托管在 IAS 相关网址上，并在 Hacker News 引发讨论。该声明目前未经同行验证，来源仅为单一页面，缺少技术细节。评论者指出，Hironaka 曾因证明该问题的受限版本获得菲尔兹奖，而完整问题已开放约 60 年。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**「背景」** 代数几何中的“奇点消解”问题问的是：是否每个代数簇都存在一个非奇异的消解。据维基百科条目，这一问题在一般情形下长期未获完整解决；评论者提到，Hironaka 曾因证明该问题的一个受限版本获得菲尔兹奖，而完整问题此后约 60 年仍未解决。此次匿名 Lean 证明声称解决了这一问题，但该声明目前尚未经过验证。

**「对形式化验证社区的影响」** 该 Lean 4 项目（工具链 leanprover/lean4:v4.33.1，基于 Mathlib 固定版本）声称覆盖正特征与混合特征下的奇点消解及半稳定约化，若成立，将把此前 Cossart 与 Piltant 在 2008–2009 年对三维情形分特征完成的证明推进到更一般设定。但公告本身说明结果由匿名发送者提供，Bhatt 与 Kollár 不主张对结果有数学贡献，且约 450 万行代码仅在托管方机器上编译数日，因此读者应将其视为待独立核验的声明，而非已确认的定理。

**「社区讨论」** 有评论者认为，若成果来自非知名机构或匿名个人，这本身可能比结果更值得关注，并推测其推理成本可能高达数百万美元。另有评论者提供了 Lean Prover Zulip 上的相关讨论链接，也有人询问该纯数学结果是否适用于广义相对论与量子力学方程合并时出现的奇点。

<details><summary>参考链接</summary>
<ul>
<li>Resolution of singularities - Wikipedia</li>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>
<li><a href="https://www.math.ias.edu/~bhatt/resolutions/overview.pdf">An overview of the Resolution Lean project: statements and ...</a></li>
<li><a href="https://github.com/CBirkbeck/resolutionOfSingularities">GitHub - CBirkbeck/resolutionOfSingularities</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#Lean`, `#algebraic-geometry`, `#mathematics`, `#anonymous-research`

---

<a id="item-tech-news-2"></a>
### [腾讯 Hy4 与 HyProver 宣称解出 140 道开放数学题中的 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯研究页面介绍了 Hy4 模型与多智能体定理证明系统 HyProver，并称二者在 140 道开放数学基准题中合计解出 65 道：其中 52 道由 Hy4 单独解出，另有 13 道在 Hy4 与 HyProver 配合时解出。Hy4 为 800B 总参数、50B 激活参数的模型。上述结果来自腾讯自述，尚无独立复现或第三方评测确认。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景」** 腾讯此前已发布 Hy4 系列开放权重模型，Hugging Face 上的 tencent/Hy4-preview 页面提供了模型卡、基准测试附录与已知局限说明。此次 HyProver 是在 Hy4 之上叠加的多智能体定理证明系统，社区讨论中引用的数据称，140 道基准题中有 52 道由 Hy4 单独解出，另有 13 道在接入 HyProver 后解出。

**「影响与限制」** 对关注开源模型数学推理能力的开发者而言，这一结果的关键在于模型规模与成绩的对比：社区评论指出 Hy4 在 Artificial Analysis 智能指数上仅约 35 分，而对比对象中有参数量约为其三倍的模型。不过，由于成绩是厂商报告且未公开完整评测条件，使用前应等待可复现的基准结果。

**「社区讨论」** 有评论者认为，真正的关键是 Lean 提供的试错反馈循环，模型只是执行者，解题本质上是投入时间和 token 的问题；也有人强调 Hy4 以较小激活参数取得这些结果值得注意。另有开发者用自建的 Lean 形式化基准 AutoFormBench 测试后称，Hy4-Flash 在其 74 题子集上得分 32%，低于 Astra 6.2 的 74%，但高于其测试的多个其他模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight models...</a></li>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>

</ul>
</details>

**标签**: `#LLM`, `#theorem-proving`, `#Lean`, `#open-source-models`, `#AI-research`

---

<a id="item-tech-news-3"></a>
### [天问二号完成小行星 2016HO3 首次采样](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 8.0/10

国家航天局确认，天问二号探测器于周六首次对小行星 2016HO3 完成采样并成功获取样本。探测器从距小行星表面 30 米处自主对准采样区，随后垂直下降，于 11 时 59 分触地，采样后顺利升空。2016HO3 是迄今最小的采样目标天体；自 2026 年 7 月 1 日交会以来，天问二号已获取高分辨率图像、光谱和热辐射数据。探测器计划在 2027 年 4 月启程返回地球前继续开展采样和科学探测。上述信息来自单一媒体报道，具体样本量等细节尚未披露。

telegram · zaihuapd · 12月6日 07:39

**「任务背景」** 天问二号是中国首次小行星采样返回任务，于 2025 年 5 月 29 日发射，计划在十年任务期内完成近地小行星 2016HO3 采样，并进一步探测距离比火星更远的主带彗星 311P。据新华社报道，该探测器自 2026 年 7 月 1 日与 2016HO3 交会以来，已获取高分辨率图像、光谱和热辐射数据，本次采样是这一既定任务流程中的首次实际取样操作。

**「影响与关注点」** 此次任务验证了在微小天体上以 30 米悬停距离进行自主瞄准和垂直触地采样的操作流程，对后续小行星采样任务的自主导航与着陆设计具有参考价值。关注点在于样本是否已妥善封装、后续是否追加采样，以及 2027 年 4 月返回窗口前的科学观测安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://english.news.cn/20261205/75c8a0333aaa432285c2a2266ddd135a/c.html">China Focus: China&#x27;s Tianwen - 2 probe conducts first asteroid sampling</a></li>
<li><a href="https://www.bastillepost.com/global/article/4886897-launch-of-tianwen-2-asteroid-mission-marks-new-phase-in-chinas-planetary-exploration-expert">Launch of Tianwen - 2 asteroid mission marks new phase in...</a></li>

</ul>
</details>

**标签**: `#space exploration`, `#autonomous systems`, `#robotics`, `#asteroid sampling`, `#Tianwen-2`

---

<a id="item-tech-news-4"></a>
### [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化语料](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

谷歌 DeepMind 在 GitHub 开源了 Formal Papers，收录由 AI 自主生成、并经 Lean 4 内核检查的数学与计算机科学论文形式化版本，分布在 43 个仓库中。初始版本覆盖近 2.8 万篇论文的 Lean 4 形式化代码。其中 1,109 篇被标注为“关键结论被证伪”，DeepMind 预计这些标注中存在错误，定理表述可能偏离原论文。上述规模与标注数字来自一条 Telegram 帖子，尚未见独立核实。

telegram · zaihuapd · 12月7日 00:19

**「背景」** 该语料库建立在 PaperLib 之上，后者是一个共享库，用于存放可复用的定义、结构和定理；由于形式化一篇研究论文常需先补齐 Mathlib 等共享库中尚不存在的背景理论，PaperLib 承担了这一层基础。据第三方介绍，PaperLib 位于 Mathlib、TauCeti、cslib 与 cslib-frontier 之上，且项目 README 明确说明内容由 AI 生成、提醒读者预期存在错误，并记录了在理论缺失时使用“未证明但陈述可见”的公理（megatheorems）的做法。

**「使用注意」** 使用者应把“关键结论被证伪”的标注视为待复核线索而非定论：DeepMind 自己预计其中存在误报，且形式化定理的表述可能与原论文不一致。因此引用该语料做研究或评估时，需要回到原论文核对定理陈述，不能直接以标注结果判断论文对错。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://www.explainx.ai/blog/google-deepmind-formal-papers-paperlib-lean-december-2026">DeepMind formal-papers: Open Lean 4 Formalizations | explainx ...</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#Lean 4`, `#AI for mathematics`, `#open source`, `#DeepMind`

---

<a id="item-tech-news-5"></a>
### [NSA 拟限制 AI 密码学研究，三家 AI 公司暂停相关工作](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

路透社援引两名知情人士报道，美国国家安全局（NSA）正考虑限制 AI 公司的密码学研究，措施可能包括要求研究人员持有安全许可，并让 NSA 优先查看 AI 破解密码的重大发现。谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究。若安全许可要求落地，这将是 1990 年代以来美国最严格的密码技术限制；OpenAI 和 Anthropic 周六表示，放缓正当研究无法阻止对手取得类似发现。上述内容均来自匿名信源，尚属考虑中的方案，并非已生效的政策。

telegram · zaihuapd · 12月7日 01:24

**「背景」** 路透社的报道称，若 NSA 要求密码学研究人员持有安全许可，这将是自 1990 年代以来美国最严格的密码技术限制。据 Axios 报道，Anthropic、OpenAI 以及程度较轻的谷歌曾告知 NSA，它们在破解加密所需的数学研究上进展快于预期，随后政府要求它们暂停相关工作。

**「潜在影响」** 若安全许可要求实施，相关 AI 公司的密码学研究人员可能需先获得许可才能继续工作，研究进度和成果披露节奏将受 NSA 审查安排影响；目前三家公司已暂停相关工作，说明影响已经发生。

**「社区讨论」** Hacker News 评论中，有人将此与 1990 年代的加密出口管制相提并论，也有人推测 NSA 可能已掌握主流密码方案的重大弱点，或只是被近期 AI 实验室的研究吓到。另有评论质疑 NSA 限制此类研究的法律权限，并担忧政府借此在 AI 领域挑选赢家。这些均为评论者个人推测，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#NSA`, `#AI research`, `#industry news`

---

<a id="item-tech-news-6"></a>
### [椭圆曲线离散对数挑战网站引发破解成本讨论](https://ecdlp.live/) ⭐️ 7.0/10

Hacker News 上出现了一个名为 ecdlp.live 的交互式椭圆曲线离散对数挑战网站，讨论围绕破解不同安全强度曲线的成本与可行性展开。评论者 tptacek 推测，该站点由 Nick Sullivan 推出，意在展示用 Python 代码在玩具/模型曲线上演示一种新攻击，并给出从模型曲线到 P-256 的成本梯度；他估计即便有 AI 辅助，破解约 80 位安全强度的 P-256 仍需七位数美元量级。上述说法均为评论者的推测与估算，站点本身未提供可核实的攻击细节。

hackernews · grittygrease · 12月6日 17:44 · [社区讨论](https://news.ycombinator.com/item?id=50785772)

**「背景」** 椭圆曲线离散对数问题（ECDLP）是椭圆曲线密码学的安全基础：给定曲线上的点 P 和 Q=kP，求出私钥 k 在计算上应当不可行。该站点的讨论与同日以太坊基金会发布的 BN254 安全警告相互呼应——该警告称 BN254 应被视为对经典（非量子）攻击者也不再安全，而 BN254 被 Tornado Cash 等 SNARK 系统广泛依赖。

**「实际影响」** 对密码学开发者和安全评估者而言，讨论的焦点是不同曲线安全等级对应的破解成本差异，而非某个已确认的生产系统被攻破。NelsonMinar 提到 BN254 在生产中以约 2^100 的工作因子使用，并引用以太坊基金会 2026 年 12 月 6 日的博客称其已不再安全；该说法来自评论引用，需以原始博客为准。

**「社区讨论」** 评论者对站点定位看法不一：tptacek 认为其价值在于用模型曲线展示攻击成本梯度，而 cillian64 表示原以为可以手算破解。angry\_octet 则批评站点排版让 2^126 看起来像 2^1 26。int32\_64 提出一个假设性场景：若有资金雄厚的机构破解 80 位安全强度的旧 PGP 密钥并用于期权交易，可能获利巨大，但这只是设想而非已发生的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum ...</a></li>
<li><a href="https://thecybersecguru.com/advisory/bn254-insecure-ethereum-warning-tornado-cash/">BN254 Is Insecure: Ethereum&#x27;s Warning for Tornado Cash | The ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curves`, `#security`, `#discrete-log`, `#hacker-news`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [奔驰与劳方初步协议：保留德国全部工厂，员工每周无偿多干 2.5 小时](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

梅赛德斯-奔驰与劳方代表达成初步协议，将保留德国全部工厂，员工放弃每周 35 小时工作制，每周多工作 2.5 小时且不加薪；双方联合声明称，奔驰将向德国整车组装和零部件工厂投资超过 70 亿欧元（约 76 亿美元）。

telegram · zaihuapd · 12月6日 13:46

**「背景」** 此前奔驰管理层曾提出关闭两家德国本土工厂，并在 2026 年 11 月冻结德国新增投资，双方围绕本土生产前景陷入僵局；此次协议以员工在工时上的让步，换取了工厂保留和投资承诺。

**「影响」** 对奔驰德国工厂的员工而言，这意味着工作量增加而薪酬不变；对德国汽车制造业而言，这暂时避免了关厂和大规模裁员，但协议仍属初步性质。

**标签**: `#automotive`, `#labor relations`, `#Mercedes-Benz`, `#Germany`, `#manufacturing investment`

---

<a id="item-finance-news-2"></a>
### [纳斯达克启动每周 5 天、每天 23 小时交易模式](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

纳斯达克于当地时间 2026 年 12 月 6 日（北京时间 12 月 7 日 10:00）正式启动每周 5 天、每天 23 小时的延长交易模式，其中常规交易时段为北京时间 22:30 至次日 05:00，每日 09:00 至 10:00 暂停维护。

telegram · zaihuapd · 12月7日 02:41

**「背景」** 纳斯达克此前已宣布，自 2026 年 12 月 6 日美东时间晚 9 点起将美股交易时段扩展为每周 5 天、每天 23 小时，即业界所称的“23/5”模式。

**「影响」** 延长后的交易时段使美股与 A 股出现数小时重叠，两地投资者在对方市场交易时段内即可对彼此的市场事件作出反应，跨市场联动因此更直接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading">Nasdaq Explains: What is 23/5 Trading?</a></li>
<li><a href="https://www.nasdaq.com/23-5-trading">23/5 Trading Information Hub - Nasdaq</a></li>

</ul>
</details>

**标签**: `#纳斯达克`, `#交易制度`, `#市场基础设施`, `#跨市场联动`, `#美股`

---