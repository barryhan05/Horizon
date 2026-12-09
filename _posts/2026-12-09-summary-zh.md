---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 43 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [HashiCorp 披露 CI 系统安全事件，发布密钥疑遭窃取](#item-tech-news-1) ⭐️ 8.0/10
2. [欧盟将 AWS 与 Azure 列为 DMA 守门人，限六个月合规](#item-tech-news-2) ⭐️ 8.0/10
3. [vLLM v0.35.0 发布：新增多款模型支持并升级至 Python 3.14](#item-tech-news-3) ⭐️ 7.0/10
4. [Google 开源 Anneal：用 Lean 4 形式化验证 Rust 程序](#item-tech-news-4) ⭐️ 7.0/10
5. [谷歌发布 Nano Banana 3 图像模型](#item-tech-news-5) ⭐️ 7.0/10
6. [Cloudflare 发布 cf CLI 1.0 正式版](#item-tech-news-6) ⭐️ 7.0/10
7. [加密研究限制 LLM 使用被指有害](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 更新使用政策，限制密码分析用途](#item-tech-news-8) ⭐️ 7.0/10
9. [欧盟被指以替代机制推进“聊天控制”监控方案](#item-tech-news-9) ⭐️ 7.0/10
10. [Niantic Spatial 发布城市级无缝 3D 重建演示 Vega](#item-tech-news-10) ⭐️ 7.0/10
11. [微软呼吁美国明年上半年立法禁止发布危险 AI 能力](#item-tech-news-11) ⭐️ 7.0/10
12. [ChatGPT 推出 dotmail，dot 获得独立邮箱地址](#item-tech-news-12) ⭐️ 7.0/10
13. [Perplexity 智能体落地英伟达本地设备，内部试点超 200 万次会话](#item-tech-news-13) ⭐️ 7.0/10

**财经新闻**
1. [报告：中国工业政策支出五年超 5 万亿美元，为美国五倍](#item-finance-news-1) ⭐️ 7.0/10
2. [国内首个智驾险在北京试点，覆盖 8 家车企 372 款车型](#item-finance-news-2) ⭐️ 7.0/10
3. [消息人士称中国批准 2023 年以来首批对美镓出口，数量不足 1 吨](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [HashiCorp 披露 CI 系统安全事件，发布密钥疑遭窃取](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp 发布安全公告 HCSEC-2026-64，披露其 CI 系统发生安全事件。社区讨论称有发布密钥被窃取，并指向 Aikido 博客的相关报道，但公告本身未在现有材料中给出受影响产品、版本或修复时间表。另一家公司 Gigasheet 在评论中称感恩节期间遭同一攻击者入侵，并列出三个与 HashiCorp 事件重合的 IOC：域名 euploading\[.\]com，以及 IP 147\[.\]161\[.\]246\[.\]254 和 103\[.\]237\[.\]102\[.\]191。上述密钥失窃与 IOC 重合的说法来自社区和第三方报道，尚待 HashiCorp 官方确认。

hackernews · Arqu · 12月8日 12:57 · [社区讨论](https://news.ycombinator.com/item?id=50807594)

**「背景」** HashiCorp 在公告中称，其于 2026 年 12 月 5 日发现持续集成（CI）系统存在可疑活动。据 GitGuardian 的分析，攻击者劫持了 CI 机器人，从 HashiCorp 的 CI 环境中窃取了签名密钥和令牌，涉及 12 个代码仓库的发布与签名凭据。这些细节来自第三方分析，并非 HashiCorp 公告原文，具体影响范围仍以官方披露为准。

**「影响与应对」** 据外部报道，泄露的凭据可能包括 HashiCorp 的发布密钥、签名服务 Signore 的凭据，以及 Artifactory 令牌和 Terraform Registry 同步令牌；但报道同时指出，目前未发现攻击者利用这些材料发布恶意更新，也未在默认分支或已发布版本中发现恶意代码。因此，使用 Terraform 等 HashiCorp 产品的团队应重点核查未来发布物的签名与来源，而不只是检查现有版本。

**「社区讨论」** Gigasheet 的 thegwg 表示其公司在感恩节期间遭同一攻击者入侵，并建议 HashiCorp 排查 northwind-traders\[.\]io、example\[.\]com、i10320-lab\[.\]com 和 acme-logistics\[.\]net 等攻击者注册账号的域名。另有评论者询问小型团队在 Kubernetes 上运行 Web 应用时可用的审计与加固方案，但讨论中未形成具体建议。

<details><summary>参考链接</summary>
<ul>
<li>HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems</li>
<li>HashiCorp Breach: CI Signing Keys and Tokens Exposed - GitGuardian Blog</li>
<li>Security Update Regarding HashiCorp CI Systems - Threads</li>
<li><a href="https://www.infosecurity-magazine.com/news/hashicorp-ci-breach-signing-keys/">HashiCorp CI Breach Exposes Signing Keys for Terraform and ...</a></li>
<li><a href="https://cybersecuritynews.com/steal-hashicorp-release-keys/">Hackers Steal HashiCorp Release Keys That Could Turn Trusted ...</a></li>
<li><a href="https://www.thestack.technology/hashicorp-signing-keys-stolen-repos-tampered-with/">HashiCorp signing keys stolen, repos tampered with</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#ci-cd`, `#hashicorp`, `#incident-response`

---

<a id="item-tech-news-2"></a>
### [欧盟将 AWS 与 Azure 列为 DMA 守门人，限六个月合规](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

欧盟委员会于 12 月 8 日将亚马逊 AWS 和微软 Azure 正式指定为《数字市场法》（DMA）下的“守门人”，要求两家在六个月内完成合规；此前 6 月的初步认定已认为二者应受该法约束。欧盟给出的理由是两家是欧洲最大的云服务商、企业依赖度高且难以转向其他供应商，监管重点涉及迁移壁垒、软件捆绑与互操作性。亚马逊称该认定在事实和法律上均属错误，将向欧盟法院上诉；微软则称监管机构忽视了谷歌云和 Gemini 日益增强的实力。这是正式指定而非初步意见，但合规要求的具体技术细则在报道中未展开。

telegram · zaihuapd · 12月9日 02:53

**「背景」** 欧盟委员会今年 6 月已就 AWS 和 Azure 应被指定为守门人作出初步认定，此次 12 月 8 日的决定将该初步立场转为正式指定。据欧盟委员会公告，这是《数字市场法》首次把云服务纳入守门人范围。

**「影响」** 对使用 AWS 和 Azure 的欧洲企业客户而言，六个月的合规窗口意味着两家需调整云服务迁移成本、软件捆绑和跨平台互操作等做法，相关合同与架构规划可能随之变化。由于两家均表示反对并可能上诉，最终义务范围和生效时间仍存在不确定性。

<details><summary>参考链接</summary>
<ul>
<li>Commission designates Amazon&#x27;s and Microsoft&#x27;s cloud services under the Digital Markets Act - Digital Markets Act (DMA)</li>
<li>Commission reaches preliminary position that Amazon\&#x27;s and Microsoft\&#x27;s market leading cloud services should be designated under the DMA</li>
<li>AWS and Azure become the EU&#x27;s first cloud gatekeepers - MACCUS</li>

</ul>
</details>

**标签**: `#欧盟监管`, `#数字市场法`, `#云计算`, `#AWS`, `#Azure`

---

<a id="item-tech-news-3"></a>
### [vLLM v0.35.0 发布：新增多款模型支持并升级至 Python 3.14](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 7.0/10

vLLM 发布 v0.35.0，包含来自 571 位贡献者的 1709 次提交。该版本新增对 Kimi K3.1 Pro、腾讯 HY4/HY4 Flash、Thinking Machines Inkling 2、NVIDIA Nemotron 系列等多款模型的支持，覆盖 NVIDIA Blackwell/Hopper 与 AMD MI355X 硬件。所有发布 Docker 镜像默认从 Python 3.12 升级到 Python 3.14，默认 CUDA 构建从 13.0 升至 13.2.1（含 FlashInfer 0.7.6.post1），ROCm 镜像与 wheel 升级到 ROCm 10.1。该版本同时包含破坏性变更：移除 Mamba1 模型与内核、lm-format-enforcer 结构化输出后端，以及 DBRX、TeleChat2/3 等模型。

github · khluu · 12月8日 11:07

**「背景」** vLLM 是广泛使用的开源大模型推理与服务框架，其版本发布通常同时涉及新模型适配、硬件后端优化和 API 变更。此次 v0.35.0 延续了该项目的快速迭代节奏，在扩大模型覆盖面的同时推进运行时基础栈升级，并清理旧模型与旧后端。

**「影响与注意事项」** 升级前需检查兼容性：依赖 Mamba1、lm-format-enforcer 后端或 DBRX、TeleChat2/3、TeleFLM、OpenPangu-VL、JinaEmbeddingsV5Model 的部署将无法在 v0.35.0 上运行；embedding/lm\_head LoRA 改为需显式开启。旧版 grpc\_server、api\_server、run\_batch 及 TorchAO 量化后端已被标记为将在 v0.37.0 移除，使用这些组件的团队应提前迁移。

**标签**: `#llm-inference`, `#open-source`, `#model-serving`, `#gpu`, `#release`

---

<a id="item-tech-news-4"></a>
### [Google 开源 Anneal：用 Lean 4 形式化验证 Rust 程序](https://github.com/google/anneal) ⭐️ 7.0/10

Google 在 GitHub 上发布了 Anneal 项目，目标是在 Lean 4 中对 Rust 程序进行形式化验证。该项目目前处于 alpha 阶段，规格说明以 out-of-line 方式写在 Lean 模块中，并依赖 tools/anneal-spec/ 下一个不受信任的 Rust 语法降级工具；项目路线图计划支持内联的 Rust 规格语法。这意味着现阶段使用者需要把规格与 Rust 代码分开维护，且规格转换环节本身不在可信范围内。

hackernews · droidjj · 12月9日 03:30 · [社区讨论](https://news.ycombinator.com/item?id=50818064)

**「背景」** Anneal 是 Google 以开源 alpha 形式发布的工具，目标是把 Rust 程序的形式化验证放到 Lean 4 中完成。社区讨论中，有人把它与同样面向 Lean 的 Rust 验证框架 Aeneas 相提并论，并追问两者差异；也有人指出，这类项目常把“在 unsafe Rust 下保证内存安全”和“验证程序一般正确性”混为一谈，而这两者其实是不同的问题。

**「对使用者的实际影响」** 当前 alpha 阶段，规格需写在 Lean 模块中，并通过 tools/anneal-spec/ 下不受信任的 Rust 语法降级工具处理，因此希望直接在 Rust 代码内联编写规格的开发者暂时无法做到，需等待路线图中的内联规格语法。社区讨论中，有用户以 Aeneas 作为对照，指出后者利用 Rust 所有权规则提取纯模型以简化指针与别名推理，这提示评估 Anneal 时应关注其规格书写方式与可信边界。

**「社区讨论」** 有评论者质疑这类 Lean 与 Rust 形式化项目究竟主要面向 unsafe Rust 的内存安全保证，还是一般的程序正确性，认为两者是不同领域、未必能由同一套库兼顾。也有人询问 Anneal 与另一套 Rust 验证框架 Aeneas 的差异，并指出当前 alpha 缺少内联规格语言定义，程序员究竟要写入口/出口条件、循环不变式还是结构体不变式仍不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li><a href="https://news.sulat.com/2026/12/09/google-anneal/">Google’s Anneal verifies Rust code in Lean 4 - Sulat AI ...</a></li>
<li><a href="https://arxiv.org/html/2609.15648">Scaling Verification of Cryptographic Software with Aeneas , Rust ...</a></li>
<li><a href="https://lean-lang.org/presentations/20260604_DFMD/">Theorem Proving in Industry with Lean</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Rust`, `#Lean 4`, `#program correctness`, `#open source`

---

<a id="item-tech-news-5"></a>
### [谷歌发布 Nano Banana 3 图像模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 7.0/10

谷歌于 12 月 9 日发布图像模型 Nano Banana 3，当天起在 Gemini 应用、谷歌搜索等产品中向全球推送。该模型支持编辑图中单个对象、用十六进制色值改色、指定字体，并支持透明背景和自定义风格；Google AI Pro 和 Ultra 订阅用户还可在 Google Pics、Docs、Slides 和 Drive 中使用。谷歌称其在多轮一致性、主体一致性和文字渲染方面有所改进。

hackernews · ollin · 12月8日 17:03 · [社区讨论](https://news.ycombinator.com/item?id=50810966)

**「背景」** Nano Banana 3 是谷歌图像生成与编辑模型系列的新一代产品，接替 Nano Banana 2.1。据 OpenRouter 的模型页面，该模型接受文本和图像输入，输出图像并可附带文本。谷歌 DeepMind 的模型页面称，Nano Banana 3 与之前的 Nano Banana 模型及领先图像模型进行了对比评估，并沿用了谷歌对所有前沿模型采用的防护措施。

**「影响」** 对订阅用户而言，新模型的使用范围扩展到 Docs、Slides 和 Drive 等办公产品，但配额可能成为实际限制：有评论称在 Pro 订阅下，Antigravity 内置的 Nano Banana 3 配额为每 5 小时 3 张图片。开发者若要在工作流中依赖该模型，需要先确认所在产品的调用额度。

**「社区讨论」** 有用户称，用 Nano Banana 3 生成汽车拉链式合流示意图时结果“说得通”，而此前模型常画出车辆相撞或乱转的场景；另有用户搭建了 2.1 与 3 的并排对比应用，发现新模型仍保留上一代的一些怪癖。还有评论认为，相比纯生成式图像，用 AI 生成 Python/Blender、SVG 或 JS 代码的方式更可复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Introducing Nano Banana 3</a></li>
<li><a href="https://openrouter.ai/google/gemini-nano-banana-3">Nano Banana 3 - Image Generation API Pricing | OpenRouter</a></li>
<li><a href="https://deepmind.google/models/nano-banana/nano-banana-3/">Nano Banana 3 — Google DeepMind</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#image-generation`, `#google`, `#gemini`, `#model-release`

---

<a id="item-tech-news-6"></a>
### [Cloudflare 发布 cf CLI 1.0 正式版](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐️ 7.0/10

Cloudflare 宣布其命令行工具 cf CLI 1.0 正式可用（GA）。据评论中引述的项目经理说法，该工具应能完成用户通常登录 Cloudflare 仪表盘所做的全部操作，即覆盖所有 Cloudflare 功能的配置。目前尚不清楚它是否仅封装公开 API，以及是否与仪表盘功能完全对等，这些说法主要来自评论者而非官方技术细节。

hackernews · qainsights · 12月8日 20:39 · [社区讨论](https://news.ycombinator.com/item?id=50814250)

**「背景」** Cloudflare 的 cf 命令行工具在 2026 年 11 月 17 日先发布了 1.0 候选版本，当时配置、构建输出以及开发和部署项目的命令已进入稳定状态（tool-2-2）。官方文档称，cf 是面向 Cloudflare 公共 API 与 Workers 项目的统一命令行入口，可用于管理区域、DNS、存储和安全设置，并创建、开发和部署 Workers（tool-2-1）。此次正式版在此基础上宣布全面可用。

**「对用户的影响」** 根据 Cloudflare 官方文档，cf 封装的是公开的 Cloudflare API 与 Workers 项目操作，覆盖区域、DNS、存储、安全设置以及 Workers 的创建、开发和部署，编码代理执行的是与用户相同的命令。因此，已有基于 API 或 Terraform、Pulumi 等 IaC 工具的工作流不会因 cf 发布而失效；若团队需要声明式基础设施管理，仍应沿用现有 IaC 方案，而 cf 更适合交互式配置和代理调试场景。

**「社区讨论」** 有评论者认为 cf CLI 很适合让代理（agent）调试，因为可以很方便地创建只读令牌；但也有人指出，若需要基础设施即代码（IaC）及更多能力，应使用 alchemy.run，而 Terraform 模块同样表现良好。另有评论者询问该 CLI 是否只封装公开 API，以及其能力是否都能通过 API 实现，但未获明确答复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.cloudflare.com/cf/">Cloudflare CLI · Cloudflare CLI docs</a></li>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-11-17-release-candidate/">Cloudflare CLI (cf) 1.0 release candidate · Changelog</a></li>
<li><a href="https://developers.cloudflare.com/cf/">Cloudflare CLI · Cloudflare CLI docs</a></li>
<li><a href="https://developers.cloudflare.com/workers/platform/infrastructure-as-code/">Infrastructure as Code (IaC) · Cloudflare Workers docs</a></li>

</ul>
</details>

**标签**: `#cloudflare`, `#cli`, `#developer-tools`, `#agents`, `#infrastructure-as-code`

---

<a id="item-tech-news-7"></a>
### [加密研究限制 LLM 使用被指有害](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 7.0/10

一篇由密歇根大学研究者 Paul Grub 撰写的文章主张，限制大语言模型用于密码学研究是有害的。文章认为这类限制会阻碍合法的安全研究，而是否在法律或实践上可行则是另一个问题。该文在 Hacker News 上引发讨论，焦点集中在限制的可执行性、开放模型的作用，以及保密与安全之间的关系。

hackernews · tptacek · 12月8日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50813672)

**「背景：保密与安全的长期争论」** 这篇随笔的论点建立在密码学与安全工程中一个长期争论之上：以设计或实现保密作为主要防护手段，通常被称为“隐晦式安全”（security through obscurity）。Bruce Schneier 在 2004 年 10 月《Communications of the ACM》的文章《The Non-Security of Secrecy》中指出，保密与安全常被混淆，而保密往往只带来虚假的安全感。

**「社区讨论」** 有评论者认为限制在实践中不可行，理由是任何人都能租用或购买 GPU，运行经过“abliterated”处理的开放模型开展密码研究，而开放模型仅比最好的商业模型落后数月。另有评论者引用 Bruce Schneier 2004 年发表于《Communications of the ACM》的《The Non-Security of Secrecy》，指出保密往往只带来虚假的安全感。也有评论者推测，当前限制可能是暂时的，待相关机构部署更稳健的加密措施后便会解除，但这一说法属于个人猜测，缺乏证据支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://web.archive.org/web/20230309085746/https://en.wikipedia.org/wiki/Security_through_obscurity">Security through obscurity - Wikipedia</a></li>
<li><a href="https://www.schneier.com/essays/archives/2004/10/the_non-security_of.html">The Non - Security of Secrecy - Schneier on Security</a></li>
<li><a href="https://www.schneier.com/essays/communications-of-the-acm/">Essays – Schneier on Security</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#LLM restrictions`, `#security`, `#open models`

---

<a id="item-tech-news-8"></a>
### [Anthropic 更新使用政策，限制密码分析用途](https://claude.com/changelog/cyber-safeguards-cryptanalysis) ⭐️ 7.0/10

Anthropic 宣布更新其使用政策（Usage Policy）以及针对密码分析的网络安全防护措施，限制大语言模型在密码学研究和密码分析中的使用。该公告以变更日志形式发布，但未提供具体条款细节、生效时间或适用范围。社区讨论集中在两点：一是此类限制可能影响密码学研究的实际可用性，二是部分能力正因安全竞争而被“国有化”。

hackernews · meetpateltech · 12月8日 17:19 · [社区讨论](https://news.ycombinator.com/item?id=50811208)

**「背景」** Anthropic 此次更新是在既有 Usage Policy 基础上新增限制：据其官方更新说明，自发布当日起，政策禁止使用 Claude 开发新的或改进的、用于破解广泛使用密码学的方法，相关请求会被标记为“cryptanalysis”。这一限制针对的是密码分析类用途，而非一般性的数学或密码学研究；社区中有用户称，其在椭圆曲线秩、类群、同源图等数论与复杂性话题上的测试未被 Opus 5.5 拦截。

**「影响」** 从事密码学或安全研究的开发者需要留意，相关模型在密码分析类任务上可能受到新的使用限制；有评论者称其测试的椭圆曲线秩、类群、同源图、费马数等数论与复杂度话题未被 Opus 5.5 拦截，但这只是个人测试经验，不能代表政策覆盖范围。由于公告未给出具体条款，实际影响仍需以 Anthropic 正式政策文本为准。

**「社区讨论」** 有评论者认为，连开放的中文模型也在削弱这类研究能力，并以 MiniMax-M4 为例，称部分 AI 能力正因安全竞争而近乎“国有化”。另有评论者指出，Anthropic 对防御性（蓝队）用途的访问较为宽松，并称自己用其保护软件、再搭配一个解除限制的红队模型使用；同时有人质疑这类限制对密码学研究是否合理，并链接了相关讨论帖。

<details><summary>参考链接</summary>
<ul>
<li>Updates to our Usage Policy and cyber safeguards for cryptanalysis | Claude by Anthropic</li>
<li>Anthropic updates usage policy to ban breaking of cryptography – Computerworld</li>

</ul>
</details>

**标签**: `#AI policy`, `#security`, `#cryptography`, `#LLM safeguards`, `#open source`

---

<a id="item-tech-news-9"></a>
### [欧盟被指以替代机制推进“聊天控制”监控方案](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

一篇分析文章指控欧盟正通过替代立法机制推进“聊天控制”（Chat Control）式的大规模监控措施，而非走此前被否决的路径。文章援引欧盟理事会法律服务机构 2023 年的分析，该分析认为针对某项服务全体用户的检测令等同于无差别监控；文章还提到欧洲议会 2023 年的授权立场，即仅在存在司法命令且针对特定对象时才允许检测。社区评论补充称，第七次三方会谈（trilogue）刚刚结束但未达成协议，欧洲议会与理事会立场仍相距甚远，议会各党团均守住了红线。上述进展来自评论者转述的社交媒体消息，尚未见官方确认。

hackernews · iamnothere · 12月8日 16:59 · [社区讨论](https://news.ycombinator.com/item?id=50810882)

**「背景」** 欧盟围绕“聊天控制”（Chat Control）的立法谈判已持续多年：自 2022 年起，欧盟就在磋商一项旨在打击网络儿童性虐待材料的法规，核心争议在于是否强制扫描私人通信。2025 年 11 月 26 日，欧盟成员国常驻代表委员会（COREPER）以微弱票数通过了理事会修订后的授权，使该议题进入与欧洲议会和欧盟委员会的 trilogue 谈判阶段，但成员国之间分歧明显。据外部报道，2026 年 9 月 29 日的第六次 trilogue 仍未就扫描私人信息达成一致。

**「影响」** 若相关机制继续推进，端到端加密通信服务及其用户将面临消息扫描或客户端检测的合规压力；开发者需关注最终文本是否要求对全体用户进行检测，因为理事会法律服务机构已认定这种做法构成无差别监控。目前三方会谈未达成协议，具体义务范围与生效时间仍不确定。

**「社区讨论」** 有评论者认为这是一场“棘轮”，社会系统只会朝一个方向缓慢施压直至剧烈断裂；也有人质疑为何类似提案能反复被提出，并追问哪一方正在占上风。另有评论引用前欧洲议会议员 Patrick Breyer 的说法，称该方案“卖给我们安全，交付的却是全面监控机器”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://factually.co/fact-checks/technology/eu-chat-control-proposal-trilogue-status-december-2025-7f0fde">What is the current status of the EU chat control prop...</a></li>
<li><a href="https://nex.eu.com/en/eu-chat-control-2026-trilogue-status-private-chats">EU Chat Control 2026: Status of the Negotiations</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#EU policy`, `#encryption`, `#digital rights`

---

<a id="item-tech-news-10"></a>
### [Niantic Spatial 发布城市级无缝 3D 重建演示 Vega](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic Spatial 在其博客中展示了名为 Vega 的演示，称其能将整座旧金山重建为一个无缝的 3D 模型。该内容目前以公司博客的演示形式呈现，未披露重建精度、数据来源、更新频率或客户端渲染方案等具体技术指标，因此尚不能视为已交付的可用产品。

hackernews · lnivlac · 12月8日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50813095)

**「背景」** Niantic Spatial 于 2026 年 12 月 8 日发布 Vega，将其定位为面向物理 AI 的基础模型，可把手机、360° 相机、无人机和水下相机拍摄的图像与传感器数据转化为具有公制尺度的 3D 重建和视觉定位地图。据外部报道，公司称其重建速度平均比此前流程快约 15 倍，并在一个周末内用约 150 亿个高斯点重建了旧金山全城。这些性能数字来自厂商说法，尚待独立验证。

**「影响」** 对机器人与空间计算开发者而言，这类城市级重建的实用价值取决于能否持续更新并支持实时流式传输与细节层级（LoD）渲染；在 Niantic 公布这些能力之前，将其用于生产环境的地图或机器人训练仍需自行验证。

**「社区讨论」** 有评论者认为整座旧金山的无缝重建是亮点，但强调只有整合街景与俯视影像、实现实时更新和流式 LoD 后，才可能成为可用的“增强版 Google Earth”。另有评论关注室内场景与机器人自主建图更新共享地图的可行性，也有人批评页面在点击 Cookie 横幅“拒绝”时被当作播放环境音的用户手势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nianticspatial.com/en/vega">Vega, a multimodal, unified model for every kind of spatial ...</a></li>
<li><a href="https://www.youtube.com/watch?v=HvVPLXxZYrw">Introducing Vega: the fastest and most scalable foundation ... Niantic Spatial Introduces Vega for 3D Reconstruction and ... Niantic Vega Turns Small Objects And Whole Cities Into 3D # ... Niantic Spatial unveils Vega 3D mapping model | TLDR Niantic Spatial introduces Vega, a foundation model for 3D… Niantic Spatial, the creator of Pokémon Go, has built an AI ...</a></li>
<li><a href="https://www.unite.ai/niantic-spatial-introduces-vega-for-3d-reconstruction-and-localization/">Niantic Spatial Introduces Vega for 3D Reconstruction and ...</a></li>

</ul>
</details>

**标签**: `#3D reconstruction`, `#spatial computing`, `#robotics`, `#mapping`, `#computer vision`

---

<a id="item-tech-news-11"></a>
### [微软呼吁美国明年上半年立法禁止发布危险 AI 能力](https://www.cnn.com/2026/12/08/tech/microsoft-ai-law) ⭐️ 7.0/10

微软总裁布拉德·史密斯 12 月 8 日发文，呼吁美国在明年上半年通过两党立法，禁止企业发布危险的 AI 能力，他当天将与国会议员会面。微软提出五点方案，包括禁止用于破解加密的 AI、禁止前沿模型在缺乏有效人类监督下自主改进，以及对最先进模型实施政府监管并要求核验用户身份。上述内容属于微软的公开政策主张，并非已生效的法律或已落地的监管措施。

telegram · zaihuapd · 12月8日 14:50

**「背景」** 微软此次表态以总裁布拉德·史密斯 12 月 8 日的公开文章为载体，同日他将与国会议员会面推动相关议程。其五点方案明确划出两类禁区：用于破解加密的 AI，以及前沿模型在缺乏有效人类监督下的自主改进，并对最先进模型提出政府监管与用户身份核验要求。

<details><summary>参考链接</summary>
<ul>
<li>AI safety can&#x27;t wait—We need bold action now to protect the public - The Official Microsoft Blog</li>
<li>Microsoft AI Safety Law: Halt Power, 5-Point Plan</li>
<li>Microsoft urges Congress to bar encryption-breaking AI and allow halts on model releases — AI Chat Daily</li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#policy`, `#Microsoft`, `#frontier models`

---

<a id="item-tech-news-12"></a>
### [ChatGPT 推出 dotmail，dot 获得独立邮箱地址](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 7.0/10

ChatGPT 宣布推出 dotmail，让 dot 拥有自己的邮箱地址。用户可以向该地址发送任务、转发消息，或把 dot 抄送进邮件线程，由 dot 完成工作并从自己的邮箱回复。该功能面向 Pro 和 Business 用户推出，Enterprise 用户处于预览阶段。

telegram · zaihuapd · 12月9日 01:53

**「背景」** dot 是 ChatGPT 中可被消息或语音呼叫、用于讨论工作与调整优先级的个人 AI 助手。此次 dotmail 让每个 dot 获得独立邮箱地址，把交互从 ChatGPT 应用内扩展到邮件。OpenAI 帮助中心说明，该邮箱面向 Pro 和 Business 用户，dot 会向拥有它的 ChatGPT 账户邮箱发送欢迎邮件，地址可在 dot 个人资料的 Customize 中查看。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email">Set up and use your dot ’s email | OpenAI Help Center</a></li>
<li><a href="https://learn.chatgpt.com/docs/dots">Meet dots | ChatGPT Learn</a></li>

</ul>
</details>

**标签**: `#ChatGPT`, `#AI agents`, `#email integration`, `#product launch`, `#OpenAI`

---

<a id="item-tech-news-13"></a>
### [Perplexity 智能体落地英伟达本地设备，内部试点超 200 万次会话](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 7.0/10

英伟达 12 月 8 日表示，Perplexity 正将其智能体从云端扩展到本地设备，Portable Computer 可在 DGX Spark、RTX Spark PC 和 RTX GPU 上运行，由 Nemotron 开放模型承担多模型编排和端侧智能体。英伟达称其内部试点已运行超过 200 万次会话，平均每次会话包含 15 个智能体操作；面向全球内部开放后的启动活动在 4 天内带来数千次注册。上述数字均为英伟达自述的试点数据，尚无独立验证，来源也未披露具体模型版本、可用时间或定价。

telegram · zaihuapd · 12月9日 03:41

**「背景」** Perplexity 此前已推出 Portable Computer，主打本地优先的智能体运行方式：优先在本地处理，仅在用户明确批准后才调用云端模型。据 Perplexity 2026 年 8 月的介绍，该产品最初在 NVIDIA DGX Spark 上运行 Qwen 3.8 27B 或经后训练的 PPLX 27B，并预告将加入 30B 的开放模型 Nemotron 3.5 Lightning。此次英伟达披露的进展是，Portable Computer 的本地智能体栈进一步覆盖 RTX Spark PC 和 RTX GPU，并由 Nemotron 承担多模型编排。

**「影响」** 对拥有 RTX GPU 或 DGX Spark、RTX Spark 设备的用户而言，这意味着智能体工作负载可以在本地而非云端执行，但实际可用性取决于 Portable Computer 在这些硬件上的正式发布范围与 Nemotron 模型的具体配置，目前来源未给出这些细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://quantumzeitgeist.com/portable-computer-nvidia-dgx-spark-perplexitys/">Perplexity’s new AI stack runs on NVIDIA’s DGX Spark computer</a></li>
<li><a href="https://www.perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai">Introducing Portable Computer - perplexity.ai</a></li>

</ul>
</details>

**标签**: `#on-device AI`, `#AI agents`, `#NVIDIA`, `#Perplexity`, `#open models`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [报告：中国工业政策支出五年超 5 万亿美元，为美国五倍](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 7.0/10

据战略与国际研究中心（CSIS）12 月 9 日发布的报告，2019 年至 2024 年中国在工业政策上的支出超过 5 万亿美元，是同期美国 9896 亿美元的五倍以上；该估算涵盖补贴、低于市场的信贷利率及其他形式的国家激励。

rss · CNBC Finance · 12月9日 02:19

**「背景」** 美国战略与国际研究中心（CSIS）12 月 9 日发布的报告估算，2019 至 2024 年中国在产业政策上的支出超过 5 万亿美元，是同期美国 9896 亿美元的五倍多，统计口径包括补贴、低于市场的信贷利率等国家激励措施。该报告作者认为，中国的巨额支出已引发一场全球性的“产业政策支出竞赛”，日本、德国等经济体也在加大投入。

**「影响」** 这一差距意味着，在美中科技竞争中，除芯片出口管制外，两国对本国产业的财政支持力度本身也是关键变量，可能影响半导体、人工智能基础设施等领域企业的投资与选址决策。

<details><summary>参考链接</summary>
<ul>
<li>More Red Ink: The Industrial Policy Spending Arms Race by China and Others - CSIS</li>
<li>Based on meticulous data collection of a wide range of spending tools for the years 2019 ... - Facebook</li>

</ul>
</details>

**标签**: `#industrial policy`, `#US-China tech rivalry`, `#semiconductors`, `#government spending`, `#technology policy`

---

<a id="item-finance-news-2"></a>
### [国内首个智驾险在北京试点，覆盖 8 家车企 372 款车型](https://tech.ifeng.com/c/8yh3zWp9sHw?hl=zh-CN) ⭐️ 7.0/10

国内首个智能网联新能源汽车商业保险在北京试点上线，由人保、平安、太平洋等 15 家险企参与，首批覆盖北汽、理想、小米等 8 家车企的 372 款 L2 级家用车型，并纳入北汽 L3 级及在北京示范区运营的 L4 级车辆。

telegram · zaihuapd · 12月8日 12:22

**「背景」** 此前国内车险条款主要按传统汽车设计，未单独覆盖领航辅助、自动泊车等智能驾驶场景。此次试点由《财经》杂志于 12 月 8 日率先报道，是首个针对智能网联新能源汽车的专属商业保险。

**「影响」** 北京新购置名录内智能网联新能源新车的车主，其领航辅助、自动泊车、充电及 OTA 升级等场景将纳入主险责任，并可选软硬件升级损失险、智驾激活期间保额翻倍险等附加条款；该试点打破品牌壁垒，覆盖不同车企与不同驾驶自动化等级，区别于车企单独推出的智驾增值保障。

<details><summary>参考链接</summary>
<ul>
<li>国内首个智驾险落地：覆盖L2-L4！首批支持小米、理想等八家车企_新浪科技_新浪网</li>
<li>国内首个智驾险在北京试点上线 首批覆盖八家车企372款车型_凤凰网</li>
<li><a href="https://www.ithome.com/1/038/822.htm">ithome.com/1/038/822.htm</a></li>
<li><a href="https://www.locdd.com/t/topic/118210">locdd.com/t/topic/118210</a></li>

</ul>
</details>

**标签**: `#智能驾驶保险`, `#北京试点`, `#新能源汽车`, `#车险政策`, `#自动驾驶`

---

<a id="item-finance-news-3"></a>
### [消息人士称中国批准 2023 年以来首批对美镓出口，数量不足 1 吨](https://www.reuters.com/world/china/china-approves-first-us-gallium-shipment-since-2023-sources-say-2026-12-08/) ⭐️ 7.0/10

路透社援引三名知情人士报道，中国已批准 2023 年实施出口管制以来首批对美镓出口，其中两人称这批货不足 1 公吨，约在上月特朗普与习近平深圳会晤前后获批；目前不清楚是否还有其他批次获批，中国商务部未回应置评请求。

telegram · zaihuapd · 12月8日 13:42

**「背景」** 中国于 2024 年 12 月禁止对美出口镓，2025 年 11 月暂停该禁令，暂停期至 2026 年 11 月 27 日。此次获批的出口是 2023 年 6 月以来首批运往美国的镓金属。

**「影响」** 若消息属实，这将是 2023 年管制以来首次有镓金属运往美国，但不足 1 吨的规模意味着对美国半导体等依赖镓的行业的实际供应影响有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2025/11/09/china-suspends-ban-on-exports-of-gallium-germanium-antimony-to-us.html">China exports gallium, germanium, antimony U.S. - CNBC</a></li>
<li><a href="https://www.fastmarkets.com/insights/china-suspends-export-prohibition-on-superhard-materials-us/">Gallium Export Ban Suspended by China Until 2026 - Fastmarkets</a></li>

</ul>
</details>

**标签**: `#critical minerals`, `#gallium`, `#export controls`, `#US-China trade`, `#semiconductors`

---