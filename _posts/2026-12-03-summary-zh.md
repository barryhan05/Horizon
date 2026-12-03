---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 39 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Cloudflare 计划 2027 年全面转向后量子加密](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax 发布原生多模态 MoE 模型 M4，权重尚未公布](#item-tech-news-2) ⭐️ 8.0/10
3. [Prelude 9B：Apache 2.0 全开放欧洲大模型发布](#item-tech-news-3) ⭐️ 7.0/10
4. [开源权重模型落后闭源模型多少？](#item-tech-news-4) ⭐️ 7.0/10
5. [Tailscale v1.106 为 WireGuard 隧道加入后量子密钥交换](#item-tech-news-5) ⭐️ 7.0/10
6. [misa77 宣称解压速度最高达 zstd 三倍且压缩率更优](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 经 AWS AI Factories 支持 Claude 本地部署](#item-tech-news-7) ⭐️ 7.0/10
8. [国内首起 AI 开发者涉黄获刑案二审改判罪名](#item-tech-news-8) ⭐️ 7.0/10
9. [工信部拟推强制性国标，禁止人形机器人诱导情感依赖](#item-tech-news-9) ⭐️ 7.0/10
10. [深度求索发布 AI 风险管理政策，模型权重开源分三档](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [两大加密政治捐款方借给特朗普媒体 4.5 亿美元还债](#item-finance-news-1) ⭐️ 8.0/10
2. [美国商品期货交易委员会拟收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Cloudflare 计划 2027 年全面转向后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年实现全面后量子（post-quantum）加密，这是其 Project Quantum Leap 的目标，目前属于已公布的计划而非已交付的能力。该承诺与亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 的联合声明同步出现，声明支持美国政府指导意见，敦促各组织尽快采用 NIST 后量子密码标准中的算法并加快迁移。Cloudflare CEO Matthew Prince 在社交媒体上称，将加密系统迁移到后量子（他称或许更应叫“后 AI”）标准是紧迫的，但未透露具体细节。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 的“Project Quantum Leap”计划将全面后量子化的目标定在 2027 年，而据外部报道，该公司此前设定的目标是 2029 年，此次相当于把时间表提前了两年。这一承诺出台之际，亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 已联合发表声明，支持美国政府的指导，敦促各组织尽快采用 NIST 后量子密码标准并加快迁移。

**「对用户与开发者的影响」** 若 Cloudflare 按计划在 2027 年完成全面后量子化，其 CDN 与 TLS 终端将默认采用 NIST 已标准化的 ML-KEM、ML-DSA 等算法，经由 Cloudflare 提供 HTTPS 的站点无需自行改造即可获得后量子密钥交换能力。但这也意味着依赖自建 TLS 配置或非 Cloudflare 链路的组织仍需自行完成密码资产清点与升级，否则在混合或纯后量子握手普及后可能面临兼容性与合规落差。

**「社区讨论」** 有评论者质疑，如果真正威胁是 AI 在密码分析上超越人类，那么针对 Shor 算法等量子攻击设计的后量子算法未必能抵御 AI 发现新弱点；也有人指出没有实用量子计算机，且 Anthropic 曾显示某些后量子算法比此前认为的更弱，因而对“后量子”这一限定词提出疑问。另有评论者提醒，不应把 Cloudflare 的举措当作营销点或让自己松懈，不使用 Cloudflare 的项目也应自行推进迁移，并强调去中心化与安全兼容应是优先事项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>
<li><a href="https://troy-technical.com/2026/08/02/nist-finalizes-quantum-resistant-cryptography-standards-ml-kem-and-ml-dsa-to-secure-ai-infrastructure/">NIST Finalizes Quantum -Resistant Cryptography Standards ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#TLS`, `#security infrastructure`, `#open standards`

---

<a id="item-tech-news-2"></a>
### [MiniMax 发布原生多模态 MoE 模型 M4，权重尚未公布](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4：总参数 2.74 万亿，每 token 激活 660 亿，上下文窗口 100 万 token，但模型权重尚未公布。官方称其在长周期编程和智能体任务上处于开源模型前列，并在华为升腾 950DT 上实现单芯片解码吞吐 1589 tps、每用户 100 tps，声称高于在 GB300 上运行的更小开源模型。上述性能均为厂商自述，尚无独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax 此前已推出 M2、M3 等开源权重模型，社区用户反映这些版本在基准测试上表现突出，但实际编程能力不及同期 Kimi K2.7、K3/3.1 等模型。此次 M4 延续开源权重路线，但截至发布时权重尚未公布，官方在华为升腾 950DT 上的吞吐数据也暂无法独立复现。

**「影响与限制」** 由于权重尚未发布，开发者目前无法自行部署或复现官方吞吐数据，只能等待权重开放后再评估实际可用性。若华为升腾 950DT 的吞吐数据成立，则意味着在 HBM 容量和算力均低于 GB300 的国产芯片上也能获得更高服务效率，这对受出口限制影响、需在国产硬件上部署大模型的团队具有直接参考价值。

**「社区讨论」** 有评论者引用官方博客称，M4 在升腾 950DT 上以 100 TPS 输出时吞吐为 GB300 上 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅 13%，并认为这印证了对英伟达的竞争压力。另一位用户则提醒，M2 和 M3 曾严重过拟合基准测试、在实际使用中表现不佳，建议对 M4 的评测结果保持谨慎；也有人称赞技术报告在广度和细节上相当详尽，尤其覆盖了强化学习部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://startupfortune.com/minimax-launches-274-trillion-parameter-m4-and-says-it-needs-less-hbm/">MiniMax launches 2.74 trillion parameter M4 and says it needs ...</a></li>

</ul>
</details>

**标签**: `#multimodal-models`, `#mixture-of-experts`, `#open-weight-models`, `#model-serving`, `#ai-hardware`

---

<a id="item-tech-news-3"></a>
### [Prelude 9B：Apache 2.0 全开放欧洲大模型发布](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

欧洲开放模型项目 Prelude 9B 以 Apache 2.0 许可证发布，公开内容包括基础模型、退火前与退火后检查点（指令版仍在准备中）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评测结果。发布方称这是完全开放的发布方式，但现有材料未给出模型能力指标或与其他模型的对比结果。社区评论提到 32B 版本正在训练，并可通过 Hugging Face 上的进度页面跟踪。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** Prelude 9B 是 OpenEuroLLM 联盟发布的首个正式模型，属于实验性的 9B 多语言稠密基础模型，采用 Qwen 3 架构，在 Leonardo 超级计算机的 1,024 块 GPU 上以约 10 万亿 token、35 种语言训练而成。该联盟此前并未发布过正式模型，因此这次发布同时公开了基础权重、退火前后检查点、训练数据、配置、代码、W&amp;B 日志与评测结果，全部采用 Apache 2.0 许可。

**「影响与使用」** 对希望复现训练过程或基于检查点继续训练的研究者而言，公开训练数据、配置、代码和日志降低了复现门槛，Apache 2.0 也允许商业使用与修改。不过指令版检查点尚未发布，且现有证据未说明模型的实际性能，选型前仍需自行评测。

**「社区讨论」** 有评论者肯定这是真正的开源发布，训练与数据准备代码全部开放，训练过程可公开观察，并指出相关算力由 EuroHPC JU 支持。也有人认为此类项目整体影响有限，并怀疑其动机与获取欧洲资金有关；另有评论者认为欧洲追赶的信号意义可能大于实际结果，并希望后续出现视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://todayforai.com/en/story/story-7c68fb53-6f6">OpenEuroLLM Releases Prelude 9B Fully Open European Base ...</a></li>

</ul>
</details>

**标签**: `#open-source-llm`, `#large-language-models`, `#model-training`, `#reproducibility`, `#european-ai`

---

<a id="item-tech-news-4"></a>
### [开源权重模型落后闭源模型多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 发表了一篇分析文章，讨论开源权重 AI 模型与闭源模型之间的差距，并在 Hacker News 上引发了大量讨论。由于提供的材料只有标题、链接和评论，没有文章正文或具体基准数据，因此无法核实文中给出的具体差距数值、评测方法和结论。评论者提出的估计从“6 到 7 个月”到“两年旧模型在合适护栏下已足够实用”不等，这些都属于个人判断，并非经过验证的测量结果。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 该分析出自 Sebastian Raschka，其博客页面显示，文章比较了 2024 至 2026 年间的开放权重与专有 LLM，并以“天数”衡量开放权重模型需要多久才能达到此前前沿模型的分数（tool-2-1）。同一博客还列出他 2026 年 11 月 21 日发布的《The US-China Open-Weight Feedback Loop》，用 2021 至 2026 年的架构思路时间线说明中美开放权重模型如何相互借鉴（tool-2-2）。

**「社区讨论」** 有评论者认为，用“竞赛”心态比较基准分数意义有限，两年前的模型在合适护栏下已能胜任部分任务，而追踪通往 AGI 的速度与实际应用是两回事。另有评论者根据图表估计，最强的中国模型与某个闭源版本仅差约 6 到 7 个月，并指出西方实验室自 9 月以来性能增长呈“超指数”态势，而中国模型尚未出现同样的曲线变化；还有评论者强调，开源模型在信息与算力不对称的情况下仍能紧跟，并提到闭源实验室也在吸收开源创新（如 DeepSeek R1 论文中的 GRPO）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://sebastianraschka.com/">Sebastian Raschka , LLM Research... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#AI industry`, `#model comparison`, `#open source AI`

---

<a id="item-tech-news-5"></a>
### [Tailscale v1.106 为 WireGuard 隧道加入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 在其基于 WireGuard 的隧道中加入了后量子密钥交换。根据社区讨论中的技术解读，这一改动提供的是抗量子的临时密钥交换，而非覆盖 WireGuard Noise 握手全部安全属性的完整后量子方案；该交换在理论上仍可被中间人攻击，但中间人攻击不在“先存储、后解密”（HNDL）威胁的范围内。目前尚无独立测量结果，具体实现细节与默认启用条件需以 Tailscale 官方博客为准。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** Tailscale 基于 WireGuard 构建其隧道，而 WireGuard 的 Noise 握手依赖椭圆曲线密钥交换。社区讨论指出，此次 v1.106 提供的是抗量子的临时密钥交换，但认证环节仍依赖曲线密码学，因此并非所有安全属性都具备量子抗性；有评论者提到 Signal 的 PQXDH 同样依赖 X25519 做认证。

**「影响」** 对使用 Tailscale 的用户而言，升级到 v1.106 后隧道流量可获得针对未来量子计算机“先存储、后解密”攻击的临时密钥交换保护，但认证环节仍依赖传统曲线，因此不能视为端到端的全后量子安全。需要完整抗量子认证的场景仍应关注后续协议演进。

**「社区讨论」** 评论者 tptacek 指出，该方案只让临时密钥交换具备抗量子性，并未覆盖 WireGuard Noise 握手的全部安全属性，中间人攻击理论上仍可行，但不属于 HNDL 威胁范畴。thadt 则提醒，认证环节摆脱曲线算法仍需时间，并称 Signal 的 PQXDH 在认证上仍依赖 X25519。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#networking`, `#security`

---

<a id="item-tech-news-6"></a>
### [misa77 宣称解压速度最高达 zstd 三倍且压缩率更优](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

Show HN 帖子介绍了名为 misa77 的新压缩算法，作者宣称其解压速度最高可达 zstd 的 3 倍，同时压缩率更好。该说法来自项目自述，所给材料中没有独立复现或基准数据加以验证，项目也尚未发布 1.0 版本。社区讨论指出一个关键限制：misa77 的压缩速度约为 10 MB/s，而 zstd -2 在 lzbench 的 AMD 平台上约为 350 MB/s，因此其优势主要体现在解压侧。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**「背景」** zstd（Zstandard）是 Facebook 的 Yann Collet 开发的无损压缩算法，其 C 参考实现于 2016 年 8 月 31 日以开源形式发布，此后成为系统软件中广泛使用的压缩方案。misa77 正是在这一基准上宣称解压速度最高可达 zstd 的 3 倍且压缩率更优，因此其对比对象是已有十年生态积累的成熟实现。

**「实际影响」** 对以读取为主、写入较少的场景（如分发、归档读取、只读数据集查询），更快的解压可能带来收益；但约 10 MB/s 的压缩速度意味着在需要高吞吐写入或频繁生成压缩数据的流水线中，misa77 很可能不适用。在采用前，应针对自身数据分布复测解压速度与压缩率，并注意项目尚未达到 1.0，接口和格式可能变化。

**「社区讨论」** 评论者 orlp 认为压缩速度是 misa77 的明显短板，并对比称 zstd -2 在 lzbench 上约为 350 MB/s，而 misa77 在相近压缩率下约为 10 MB/s；他还主张新压缩算法应以（几乎全）安全 Rust 实现为基本要求。powturbo 指向 TurboBench 的每日多平台基准，zX41ZdbW 称已在 ClickHouse 的真实数据集上测试，但这些结果在材料中未给出具体数值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Zstd">zstd - Wikipedia</a></li>

</ul>
</details>

**标签**: `#compression`, `#zstd`, `#systems`, `#benchmarking`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [Anthropic 经 AWS AI Factories 支持 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic 于 12 月 2 日宣布，获准地区的企业可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施，并通过 Amazon Bedrock 调用 Claude。该消息来自 Telegram 频道的简要转述，未披露具体模型版本、性能数据或“获准地区”的范围，也未见独立验证。

telegram · zaihuapd · 12月3日 07:00

**「背景」** AWS AI Factories 是 AWS 提供的专用基础设施方案，由 AWS 负责搭建和运营，客户提供机房、电力与冷却设施。此前 Claude 主要通过公有云上的 Amazon Bedrock 调用；据 AI Magazine 报道，此次是 Claude 模型首次可在客户自有数据中心内通过 Amazon Bedrock 运行推理。AWS 同时说明，其 Nitro System 对 Trainium 和 NVIDIA GPU 实施零操作员访问限制，且模型可用性因地区而异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://aimagazine.com/news/anthropic-aws-running-claude-on-aws-ai-factories">Anthropic &amp; AWS: Running Claude on AWS AI Factories</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AWS`, `#on-premises AI`, `#enterprise AI`, `#cloud infrastructure`

---

<a id="item-tech-news-8"></a>
### [国内首起 AI 开发者涉黄获刑案二审改判罪名](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审当庭宣判，两名被告人分别获刑四年和一年半。涉案应用 Alien Chat 是一款 AI 伴侣聊天应用，因大量用户与 AI 智能体进行色情对话，主要开发和运营者被追究刑事责任。二审将罪名由一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”，刑期维持不变。

telegram · zaihuapd · 12月3日 10:33

**「背景」** 该案一审已于 2025 年 9 月作出判决，以“制作”淫秽物品牟利罪对两名开发者判处四年和一年半有期徒刑；此次二审在刑期不变的前提下，将罪名改为“制作、传播”淫秽物品牟利罪。案件针对的是 Alien Chat 这款 AI 伴侣聊天应用中大量用户与 AI 智能体进行色情对话的情形，因此争议焦点在于 AI 服务提供者对用户与模型交互产生的内容应承担何种刑事责任。

**「对开发者的影响」** 该案将 AI 伴侣类应用中用户与 AI 的色情对话纳入刑事追责范围，且二审新增“传播”定性，意味着开发者可能因平台上的用户-AI 互动内容承担制作与传播两方面的责任。运营同类聊天产品的团队需重新评估内容审核与合规边界。

**标签**: `#AI regulation`, `#legal precedent`, `#AI companion apps`, `#content moderation`, `#China tech policy`

---

<a id="item-tech-news-9"></a>
### [工信部拟推强制性国标，禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部将就制定人形机器人强制性伦理国家标准公开征求意见。拟议方案限制情感陪伴功能，禁止机器人诱导用户产生情感依赖，并要求机器人在开机期间持续表明自己是机器人、亲密身体接触须经用户事先明确确认、用户可一键关闭情感模式。标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责，其中生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。目前该标准仍为草案并处于征求意见阶段，尚未正式生效。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 工信部此次拟议的伦理强制性国标并非孤立动作：据华尔街见闻报道，同期还有另外 8 项人形机器人强制性国家标准制修订计划项目一并征求意见，显示监管方正从多个维度为人形机器人建立标准体系。该伦理标准草案目前仍处于公开征求意见阶段，尚未定稿生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wallstreetcn.com/articles/3787227">华尔街 见 闻早餐FM-Radio | 2026年12月3日 - 华尔街 见 闻</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#humanoid robots`, `#AI ethics`, `#data privacy`, `#standards`

---

<a id="item-tech-news-10"></a>
### [深度求索发布 AI 风险管理政策，模型权重开源分三档](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索（DeepSeek）公布了一份 AI 系统性风险管理政策摘要，将模型权重开源按四个风险领域逐项划分为 L1 至 L3 三档，并对网页与 API 服务单独评估。所有拟开源模型都须在关闭服务层防护后接受评测；L1 模型可公开权重，L2 及以上须经伦理委员会批准；达到或超过相关领域前沿水平的 L3 模型还须通过红线分析，确认剩余风险与红线之间留有充分安全裕度并记录依据。该文件为政策摘要，未披露具体评测方法或阈值，且目前仅见 Telegram 转发，细节有待原始文件核实。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 该政策摘要将风险划分为网络安全、化学与生物、操纵以及失控四个领域，并分别对开源权重发布与网页、API 服务进行评估。此前 DeepSeek 并未公开过这类分档审批框架，此次摘要首次明确了 L2 及以上需伦理委员会批准、L3 需记录红线分析依据的流程。

**「对开源发布的影响」** 按此框架，计划开源权重的团队需要在发布前完成关闭服务层防护的评测，并为 L2 及以上模型准备伦理委员会审批材料；若模型被判定为 L3，还需额外提交红线分析记录，这可能延长高风险模型的发布周期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/deepseek-frontier-ai-systemic-risk-policy-december-2026">DeepSeek AI Risk Policy: What L1 L2 L3 Mean (Dec 2026 ...</a></li>
<li><a href="https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026">DeepSeek limits open-weight release of top models — CASRAI</a></li>
<li><a href="https://aiweekly.co/alerts/deepseek-sets-three-tier-gate-on-frontier-open-weight-releases">DeepSeek sets three-tier gate on frontier open-weight ...</a></li>

</ul>
</details>

**标签**: `#AI 治理`, `#开源模型权重`, `#风险管理`, `#DeepSeek`, `#模型安全`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [两大加密政治捐款方借给特朗普媒体 4.5 亿美元还债](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券文件，Coinbase 子公司和 Blockchain.com 关联方分别向特朗普媒体科技集团（Truth Social 母公司）借出 2.5 亿和 2 亿美元，合计 4.5 亿美元，用于偿还约 8.835 亿美元到期债务，并以比特币作抵押。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体 2025 年举债约 10 亿美元用于比特币投资，投资者有权在 2026 年 11 月 30 日要求提前赎回，而当时比特币价格较其 9 月底持仓估值低近 30%，全部持有人选择赎回。

**「影响」** 两家在 2026 年中期选举中投入巨资的政治捐款方由此成为特朗普媒体债权人，而特朗普政府正制定加密监管规则；Coinbase 在放贷前不到一个月刚获有条件批准设立全国性信托银行。

**标签**: `#crypto`, `#Trump Media`, `#Coinbase`, `#campaign finance`, `#corporate debt`

---

<a id="item-finance-news-2"></a>
### [美国商品期货交易委员会拟收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规草案，拟要求对预测市场的激励项目进行事前审查，并禁止含有重大虚假陈述的营销宣传；该草案将进入公开征求意见阶段，最终范围尚不确定。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 美国商品期货交易委员会（CFTC）将预测市场中的“事件合约”视为衍生品，并主张对其拥有专属监管权，但多个州认为这类体育类合约属于博彩、应由州管辖，双方管辖权之争仍在持续。此前，CFTC 已对 Polymarket 的广告行为及是否违反过往和解协议展开调查，并调查 Kalshi 是否就拟推出的事件合约充分告知该机构。

**「影响」** 若规则落地，Kalshi、Polymarket 等面向散户的预测市场平台在推出奖励活动和投放广告前需先获 CFTC 审查，其第三方推广内容也将由平台承担责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cftc.gov/PressRoom/PressReleases/9183-26">CFTC Reaffirms Exclusive Jurisdiction over Prediction Markets ...</a></li>
<li><a href="https://blockchainreporter.net/cftc-event-contracts-swaps-rule/">CFTC Moves To Classify Event Contracts As Swaps</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC regulation`, `#retail trading`, `#consumer protection`, `#Kalshi/Polymarket`

---