---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 22 条重要资讯。

---

**科技新闻**
1. [Cloudflare 计划 2027 年全面转向后量子加密](#item-tech-news-1) ⭐️ 8.0/10
2. [Prelude 9B：Apache 2.0 全开放欧洲模型发布](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome 计划停止信任 ECDSA P-256 CA 密钥](#item-tech-news-3) ⭐️ 8.0/10
4. [千问开源 Qwen4-35B-A3B 多模态 MoE 模型](#item-tech-news-4) ⭐️ 8.0/10
5. [Chrome 将于 2027 年 3 月 15 日起停止信任 ECDSA P-256 证书](#item-tech-news-5) ⭐️ 8.0/10
6. [Tailscale v1.106 为 WireGuard 隧道加入后量子密钥交换](#item-tech-news-6) ⭐️ 7.0/10
7. [Noema 文章讨论生成式 AI 带来的“智识债务”](#item-tech-news-7) ⭐️ 7.0/10
8. [研究称未修改的 748B DeepSeek-v4.1-Flash 可在单张 RTX 4090 上运行](#item-tech-news-8) ⭐️ 7.0/10
9. [MiniMax 发布开源多模态 MoE 模型 M4](#item-tech-news-9) ⭐️ 7.0/10
10. [工程师用编码智能体独立构建约 30 万行物理引擎](#item-tech-news-10) ⭐️ 7.0/10
11. [Superlogical 的终端多智能体工具 Rex 向所有人开放](#item-tech-news-11) ⭐️ 7.0/10
12. [开源权重模型落后闭源模型多少？](#item-tech-news-12) ⭐️ 7.0/10
13. [以太坊量子应急硬分叉提案：如何保住多数用户资金](#item-tech-news-13) ⭐️ 7.0/10
14. [Qwen4-35B-A3B 开源权重模型发布](#item-tech-news-14) ⭐️ 7.0/10
15. [亚马逊 Trainium3 登陆 InferenceX，性价比优于 GB300](#item-tech-news-15) ⭐️ 7.0/10
16. [MiniMax 发布 M4：2.74 万亿参数、100 万 token 上下文](#item-tech-news-16) ⭐️ 7.0/10
17. [谷歌搜索向全球订阅用户推送 Gemini 4 Neon](#item-tech-news-17) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B 的工程细节](#item-tech-blog-1) ⭐️ 7.0/10
2. [AI 数学突破并非依赖暴力搜索](#item-tech-blog-2) ⭐️ 6.0/10

**财经新闻**
1. [两大加密公司向特朗普媒体提供 4.5 亿美元贷款以偿还债务](#item-finance-news-1) ⭐️ 8.0/10
2. [美国商品期货交易委员会拟收紧预测市场监管](#item-finance-news-2) ⭐️ 7.0/10
3. [特朗普签署法案放宽美国电力设施建设监管](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Cloudflare 计划 2027 年全面转向后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年实现全面后量子（post-quantum）加密，即其服务将不再依赖易受量子计算攻击的 RSA 和椭圆曲线密码学。该消息来自 Cloudflare 的 Project Quantum Leap 博客，属于面向未来的路线图承诺，而非已经完成的能力；原文未提供具体迁移步骤、算法选型或分阶段时间表。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 此前将全面迁移至后量子密码学的目标定在 2029 年，此次以“Project Quantum Leap”为名把期限提前到 2027 年，理由是 AI 加速的密码研究使迁移更紧迫，并援引 NSA、CISA 与 ONCD 的联合声明。据外部报道，Cloudflare 称目前已有 73% 的浏览器连接使用后量子加密。

**「对迁移决策的影响」** 对依赖 Cloudflare 的站点运营者而言，这一承诺意味着其边缘流量将逐步切换到后量子密钥交换与签名，但迁移节奏仍取决于 Cloudflare 公布的路线图，而非已完成的部署。社区讨论中提到的外部研究值得纳入评估：有报道称 Anthropic 在 2026 年 11 月底公布了一项针对后量子加密数学基础的算法发现，可能影响部分后量子方案的信心（tool-3-2、tool-3-3），另有研究称其方法削弱了后量子签名方案 HAWK（tool-3-1）。因此，不使用 Cloudflare 的运营者需要自行规划后量子迁移，而不应把该公告当作行业已完成的信号。

**「社区讨论」** Hacker News 上的讨论对迁移紧迫性和算法成熟度存在分歧：有评论者引用密码学博客，提醒对标准化过程保持警惕，担心弱化算法被纳入标准；也有人质疑后量子算法本身可能被 AI 发现新弱点，并指出“后量子”并非针对 AI 威胁。另有评论者强调，不使用 Cloudflare 的项目也应自行推进迁移，避免把安全责任集中到单一厂商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>
<li><a href="https://www.reuters.com/technology/anthropic-plans-announcement-around-security-post-quantum-encryption-sources-say-2026-11-30/">Anthropic says mathematical find raises questions about some ...</a></li>
<li><a href="https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/">Anthropic AI reveals major weakness in encryption that ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#security infrastructure`, `#quantum computing`, `#open standards`

---

<a id="item-tech-news-2"></a>
### [Prelude 9B：Apache 2.0 全开放欧洲模型发布](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

欧洲开放模型项目 Prelude 9B 以 Apache 2.0 许可发布，公开内容包括基础模型、退火前与退火后检查点（指令微调版本尚待发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评测结果。项目方还表示 32B 模型是下一步，并提供了可跟踪其训练进度的公开页面。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** Prelude 9B 是 OpenEuroLLM 发布的首个模型，定位为实验性的 9B 多语言稠密基础模型，训练使用 1,024 块 GPU、约 10 万亿 token，并公开中间检查点与训练资源。该模型以 Apache 2.0 许可发布基础模型、退火前后检查点、训练数据、配置与代码、W&amp;B 训练日志及评测结果，指令微调版本尚未发布。

**「影响」** 对希望复现或审计训练过程的开发者而言，这批检查点、数据、代码和日志提供了完整的训练可观测性，可用于研究退火与中间训练阶段的效果；但指令微调版本尚未发布，直接用于对话类应用仍需等待。

**「社区讨论」** 有评论者认为其价值在于训练与数据准备代码全部开源、训练过程完全公开，并指出相关算力来自 EuroHPC JU 支持的 Leonardo 和 LUMI 系统。也有人肯定这一努力，但质疑此类项目获取欧洲资金的动机，认为实际影响可能有限；另有评论者期待后续出现视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://www.startuphub.ai/ai-news/ai-research/2026/openeurollm-opens-its-first-model-prelude-9b">OpenEuroLLM opens its first model, Prelude 9B | StartupHub.ai</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model training transparency`, `#European AI`, `#Apache 2.0`, `#AI research`

---

<a id="item-tech-news-3"></a>
### [Chrome 计划停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google 安全博客宣布，Chrome 计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的证书颁发机构（CA）密钥。该消息由社区评论引用，但所给材料仅包含标题、链接和评论，公告的具体范围、过渡安排与例外条件无法在此核实。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** Chrome 此次调整针对的是证书链中由 ECDSA P-256（secp256r1）密钥签发的 CA 证书，而非站点自身的密钥交换算法。P-256 是 NIST 标准化的椭圆曲线，长期被广泛用于 CA 签名与 TLS 证书体系；一旦浏览器不再信任这类 CA 密钥，相关站点必须更换证书链才能继续被默认信任。

**「对证书颁发机构与站点运营者的影响」** 若该计划按评论中引述的时间表推进，使用 ECDSA P-256 根或中间 CA 密钥的证书颁发机构需在 2027 年 3 月 15 日前完成密钥或算法迁移，否则其签发的证书链在 Chrome 中将不再被信任。站点运营者应核查自身证书链是否依赖 P-256 CA 密钥，并提前向 CA 确认替换计划。

**「社区讨论」** 有评论者将这一计划与 Bruce Schneier 博客中“ECC P-256 已被攻破”的传闻联系起来，但该说法被标注为来源不明、细节未知，属于未经证实的推测。另有评论者询问，为何浏览器普遍采用 X25519MLKEM768 混合密钥交换，而不是 NSA 推荐的 P-384 与 MLKEM-1024 组合，并猜测可能与数据包 MTU 等实际限制有关；还有人追问该变化是否仅针对 secp256r1，而不涉及 secp256k1。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://shattered.io/ml-kem-vs-x25519-tls-1-3-2026/">ML-KEM vs X 25519 TLS 1.3: 70% Adoption, +1.5ms [2026]</a></li>

</ul>
</details>

**标签**: `#TLS/HTTPS`, `#public key infrastructure`, `#elliptic curve cryptography`, `#post-quantum cryptography`, `#browser security`

---

<a id="item-tech-news-4"></a>
### [千问开源 Qwen4-35B-A3B 多模态 MoE 模型](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

千问团队于 12 月 4 日在魔搭社区和 Hugging Face 发布了 Qwen4-35B-A3B 的模型权重，采用 Apache 2.0 协议，允许免费下载、部署和商用。该模型为原生多模态混合专家架构，总参数 35B，每次推理激活 30 亿个参数，团队称支持百万词元上下文，量化版本可在单张显卡上运行。上述能力均来自团队自述，目前尚无基准测试、技术报告或独立验证。

telegram · zaihuapd · 12月4日 02:50

**「背景」** 千问团队此前已推出 Qwen 系列模型，本次发布的 Qwen4-35B-A3B 属于该系列的新一代开源权重版本，采用混合专家（MoE）架构，总参数 35B、每次推理激活 3B。据第三方模型页面介绍，该模型于 2026 年 12 月发布，定位为面向编程、智能体及日常知识任务的高效开源模型。

**「对开发者的影响」** Apache 2.0 许可和单卡可运行的量化版本降低了本地部署与商用集成的门槛，但百万词元上下文和实际推理质量仍需开发者自行验证后再用于生产环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ollama.com/library/qwen4:35b-a3b">qwen 4 : 35 b - a 3 b</a></li>
<li><a href="https://www.qwencloud.com/models/qwen4-35b-a3b?region=ap-southeast-1">Qwen 4 - 35 B - A 3 B - QwenCloud</a></li>

</ul>
</details>

**标签**: `#open-source-models`, `#multimodal`, `#mixture-of-experts`, `#llm`, `#qwen`

---

<a id="item-tech-news-5"></a>
### [Chrome 将于 2027 年 3 月 15 日起停止信任 ECDSA P-256 证书](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队于 12 月 3 日宣布，自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256 密钥的 CA；证书链挂在这类 CA 下的网站必须更换证书，否则访问时会显示全屏警告页。同日 Mozilla 表示，因美国国安局建议立即迁移后量子密码，Firefox 将调整密钥共享配置：在无法使用混合后量子方案时优先选择 P-384 而非 P-256。两项调整均针对 P-256 在后量子迁移背景下的使用，但 Chrome 的变更属于已公布日期的信任存储调整，尚未生效。

telegram · zaihuapd · 12月4日 06:27

**「背景」** Chrome 此次调整针对的是证书链中 CA 密钥使用 ECDSA P-256 的情况，而非终端网站自身的密钥类型；触发全屏警告的是链上 CA 密钥，这一点在报道中被特别指出。Google 表示其推动后量子密码（PQC）迁移已有十余年，此次加速是为了反映紧迫性提升。同日 Mozilla 的调整也与后量子迁移相关：在无法使用混合后量子方案时，Firefox 将优先选择 P-384 而非 P-256。

**「影响与应对」** 使用 ECDSA P-256 中间或根 CA 签发证书的网站运营方需在 2027 年 3 月 15 日前完成换证，否则 Chrome 用户将看到全屏警告页；Firefox 的密钥共享配置调整则影响无法启用混合后量子方案的 TLS 连接，相关服务端需确认对 P-384 的支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>

</ul>
</details>

**标签**: `#TLS 证书`, `#后量子密码`, `#Chrome`, `#Firefox`, `#网络安全`

---

<a id="item-tech-news-6"></a>
### [Tailscale v1.106 为 WireGuard 隧道加入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 在其基于 WireGuard 的隧道中加入了后量子密钥交换。据社区讨论，这一改动提供的是抗量子的临时密钥交换，而非让 WireGuard 的 Noise 握手在所有安全属性上都具备量子抗性；该交换在理论上仍可能被中间人攻击，但中间人攻击不在“先收集、后解密”（HNDL）威胁的范围内。该消息来自 Tailscale 的厂商博客，尚无独立验证。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的 Noise IK 握手使用 X25519 进行密钥交换，本身不具备抗量子能力；对于威胁模型包含“先收集、后解密”（HNDL）的用户，今天被录下的流量未来可能被解密。Tailscale v1.106 正是在这一既有握手基础上加入抗量子的临时密钥交换，而非替换整个 Noise 握手。

**「实际影响」** 对用户而言，这一改动的直接价值在于：即使隧道两端应用或基础设施本身尚未支持后量子密码，流量在 Tailscale 隧道内也能获得针对“先收集、后解密”的缓解。但隧道之外的链路和静态存储数据仍需另行处理，不能依赖该功能覆盖。

**「社区讨论」** 评论者 tptacek 指出，这并非完整的量子抗性握手，而是抗量子的临时密钥交换，中间人风险不在 HNDL 防护范围内。gz5 认为其意义超出 Tailscale 本身，可用于把未就绪的应用和非后量子基础设施通过隧道保护起来，并提到 OpenZiti 和 NetBird 作为可自托管或完全开源的替代方案。另有评论者对 Tailscale 网站的 Cookie 同意流程提出批评，认为其默认开启分析和广告且退出不便。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/amnezia-vpn/amnezia-client/issues/2853">Post - quantum key exchange for AmneziaWG (Rosenpass-style...)</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#networking`, `#security`

---

<a id="item-tech-news-7"></a>
### [Noema 文章讨论生成式 AI 带来的“智识债务”](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 杂志的一篇文章提出，过度依赖生成式 AI 代替自己思考会累积“智识债务”。该文在 Hacker News 引发讨论，焦点在于可以委托 AI 写代码，但不应委托技术判断。文章属于概念性论述，没有提供新的技术结果或实测数据。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「背景」** Noema 的这篇文章以“智力债务”为框架讨论生成式 AI 时代的认知外包，其核心概念可类比软件工程中已有的“技术债务”：把当下省下的思考成本留到未来偿还。文章引用的 Joan Didion 名言“我写作完全是为了弄清自己在想什么”，说明写作与表达本身就是发现观点边界的过程，而非事后记录。

**「社区讨论」** 有评论者认为，委托 AI 写代码可以接受，但技术决策必须由人来做，并指出即便在 LLM 之前，明确功能定义也往往比实现更耗时。另一位评论者表示，自己首次拒绝了 AI 撰写的 PR，理由是作者必须理解代码并能在 PR 中概述，以保证团队后续可维护。也有人担心把思考外包给模型会让人变“笨”，并引用 Joan Didion 关于“写作是为了弄清自己在想什么”的说法。

**标签**: `#generative-ai`, `#software-engineering-practice`, `#ai-and-cognition`, `#code-review`, `#developer-productivity`

---

<a id="item-tech-news-8"></a>
### [研究称未修改的 748B DeepSeek-v4.1-Flash 可在单张 RTX 4090 上运行](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

Axel Labs 发布研究文章，声称未修改的 748B 参数 DeepSeek-v4.1-Flash 模型可在单张 RTX 4090 上运行。该说法来自厂商研究博客，尚无独立验证；Hacker News 讨论指出，这一方案依赖极大量的系统内存，有评论估算内存成本约 2 万美元，因此“单卡运行”并不等于普通消费级配置即可使用。讨论还集中在内存卸载与 NVMe 卸载的实际吞吐表现上。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「背景」** DeepSeek-V4.1-Flash 是 DeepSeek 发布的多模态混合专家（MoE）模型，Hugging Face 模型卡标注其骨干参数为 552B、支持最长一百万 token 上下文，NVIDIA NIM 页面则称其为 552B MoE、8B 激活参数。Axel Labs 的这篇研究帖称所用版本为 748B 参数，并强调全部 52 个文件通过 SHA-256 校验，与官方模型卡标注的参数量存在差异。

**「实际影响」** 对想复现该方案的开发者而言，关键约束不是 GPU 显存，而是主机内存容量与带宽：评论中有人用 512GB DDR4 加多张 3090/4090 运行量化版 DeepSeek 4.1 Flash，解码速度仅约 40 tok/s。这意味着该演示更适合作为内存卸载的工程实验，而非低成本部署方案；在独立基准公布前，应谨慎看待其速度与可用性。

**「社区讨论」** 有评论认为把内存卸载推到 500GB 级别虽然可行，但更希望看到针对 NVMe 卸载的认真优化，因为那更接近现实场景；也有人分享在旧 6GB 2060 加 64GB DDR4 上运行 Qwen4 28B MoE，得到约 30 tok/s、预填充约 2 分钟的经验。另有评论提醒标题应注明约 2 万美元内存这一前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash">deepseek-ai/ DeepSeek - V 4 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748 B DeepSeek - V 4 . 1 - Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://build.nvidia.com/deepseek-ai/deepseek-v4.1-flash">deepseek - v 4 . 1 - flash Model by Deepseek-ai | NVIDIA NIM</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#memory offloading`, `#consumer GPU`, `#model optimization`, `#DeepSeek`

---

<a id="item-tech-news-9"></a>
### [MiniMax 发布开源多模态 MoE 模型 M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 发布了 M4，这是一个开放权重、原生多模态的混合专家（MoE）模型。据社区评论引述的官方博客，M4 可运行在华为 950DT 与平头哥镇岳 M890 SuperNode 等国产芯片上；在 100 TPS 输出速度下，华为 950DT 上的 M4 吞吐量达到运行在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。上述性能数字来自厂商博客而非独立测试，实际效果尚待验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax 此前已发布 M2、M3 等开源权重模型，社区评论者称这两代在基准测试上存在过拟合、实际使用表现不及预期，因此 M4 的评测可信度成为关注点。据 MiniMax 官方博客与技术报告，M4 为原生多模态 MoE 模型，总参数 2.74 万亿、每 token 激活 660 亿，上下文窗口达 100 万 token，并已在 OpenRouter 上提供 API。

**「影响与注意事项」** 如果这些数字成立，部署方在国产加速卡上服务该模型时可能获得更高的单位硬件吞吐，这对受出口管制影响、难以获取 NVIDIA 高端 GPU 的团队尤其相关。但吞吐对比是在特定输出速度与特定模型组合下给出的，不能直接外推到其他负载；有评论者指出 M2、M3 曾过度拟合基准测试，建议在实际业务中先做小规模验证再决定迁移。

**「社区讨论」** 评论者对华为芯片上的成本效率表示惊讶，有人据此认为 NVIDIA 的竞争压力确有依据；也有人提醒 M2 和 M3 在其真实使用中表现不及基准分数，认为 Kimi K2.7、K3/3.1 的编码能力更符合预期，建议对 M4 保持谨慎。另有用户通过 OpenRouter 测试了不同推理档位，称各档位输出质量都不错，并指出该平台在未指定推理级别时默认使用 Max。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing &amp; Benchmarks | OpenRouter</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#AI hardware`, `#model serving`

---

<a id="item-tech-news-10"></a>
### [工程师用编码智能体独立构建约 30 万行物理引擎](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一位有 23 年硬件经验、首次真正做软件开发的机械/产品设计工程师称，他于今年 4 月离开大厂，独自用编码智能体构建第一性原理工程物理引擎：由 LLM 生成符号残差方程 R\(x\)=0，再由独立的确定性求解器完成全部数学计算与目标求解。他称在 1000 多次会话、约 30 万行代码、测试套件规模约为产品 75%的过程中，第 2 周出现的新前沿模型让原先耗时 5 个月、共 89 步的无状态流水线大部分过时，他据此重构为 15 步、删除约 10 万行代码，同时让引擎在新领域表现更强。以上均为作者自述，模型名称与具体细节无法从所给文本独立核实。

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**「背景」** 所谓“智能体编码”，是指让 LLM 在多次会话中自主执行多步开发任务，而非只补全单行代码。作者的核心设计是把方程构建交给 LLM、把数值求解交给确定性求解器，以此约束模型输出。他提到的“无状态流水线”指每一步不保留上下文的固定流程，而新模型能一次完成多步，使这类脚手架失去必要性。

**「实际影响」** 对采用智能体开发的团队而言，这个案例的具体教训是：流水线步骤数并非越多越稳，模型能力提升后应重新评估脚手架，作者因此删掉了约 10 万行代码。同时，跨 1000 多次会话维持架构一致性、划清 LLM 与求解器边界，是这类项目需要专门投入的工程问题。

**「社区讨论」** 多位评论者认同“心智负担”这一观察：fathermarz 称日常只剩艰难取舍，kstenerud 表示已适应并建立流程，但承认仍有极限，并称两个月内用智能体构建了约 30 万行的个人视频库应用。hologramofham 则反驳“白干”的说法，认为原有脚手架正是智能体后续工作的基础；binarymax 提醒，大量简单业务胶水类开发岗位面临风险。这些均为个人经验与观点，不构成共识。

**标签**: `#agentic-coding`, `#LLM-tooling`, `#software-engineering`, `#AI-assisted-development`, `#engineering-simulation`

---

<a id="item-tech-news-11"></a>
### [Superlogical 的终端多智能体工具 Rex 向所有人开放](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical 宣布其终端工具 Rex 现已向所有人开放。Rex 用于运行和编排多个 AI 智能体，此前处于受限发布阶段。联合创始人 mitchellh 在 Hacker News 上回应称，Windows 和 Linux 服务器端已进入 1.0 公开版本，而 Android、Windows 客户端和 Linux 客户端的情况他正在汇总说明。该工具为闭源产品，这一点成为讨论焦点。

hackernews · kylebarron · 12月3日 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**「背景」** Rex 由 Superlogical 推出，该公司联合创始人 Mitchell Hashimoto 也是 Ghostty 终端模拟器的创建者，并曾参与 Vagrant、Terraform 等项目。据外部报道，Rex 复用了 Ghostty 的 Libghostty 渲染与终端模拟库，但本身是独立应用，自带多路复用器和命令行界面，定位为面向 AI 编码代理的终端。

**「影响」** 对考虑采用 Rex 的开发者而言，最直接的顾虑是它并非开源：有评论者表示不愿在闭源终端中输入所有内容。同时，官方确认 Windows 与 Linux 服务器端已到 1.0 公开版本，但客户端平台的支持状态仍需以官方 FAQ 为准，跨平台用户应先行核实。

**「社区讨论」** 部分用户表示安装后仍不清楚 Rex 相对 Ghostty、Claude Code、tmux 加移动端等现有组合的具体优势，有人希望看到实际使用演示。另有评论者对闭源终端处理全部输入的安全性表达担忧，认为这是显著风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mindstudio.ai/blog/rex-terminal-mitchell-hashimoto">Rex : Mitchell Hashimoto&#x27;s New Terminal Built for AI Coding Agents</a></li>
<li><a href="https://goremy.ai/blog/articles/rex-terminal-superlogical-mitchell-hashimoto">What Is Rex ? Ghostty Creator&#x27;s Terminal for AI Agents Explained</a></li>

</ul>
</details>

**标签**: `#developer-tools`, `#terminal`, `#ai-agents`, `#open-source`, `#launch`

---

<a id="item-tech-news-12"></a>
### [开源权重模型落后闭源模型多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 发表分析文章，讨论开源权重模型与闭源模型之间的性能差距。由于提供的材料仅包含标题、链接和评论，文章的具体基准数据、版本信息和结论无法核实。Hacker News 上的讨论对以基准分数衡量“竞赛”的框架提出质疑，并指出开源模型在信息与算力不对称的条件下仍保持接近的水平。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** Sebastian Raschka 的这篇分析以 2024 年至 2026 年的模型发布时间为轴，用“天数”衡量开放权重模型需要多久才能达到此前闭源前沿模型的分数水平。据 The Register 对该文的报道，中国开放权重模型在过去三年持续缩小与专有模型的差距，而美国产开放权重模型未能同步跟上。

**「对使用者的实际影响」** 对希望自托管或控制数据流向的组织而言，开源权重模型的可选范围已相当具体：DeepSeek、GLM、Kimi 采用 MIT 或修改版 MIT 许可，Qwen 的开放层级采用 Apache 2.0，均可下载并在本地或欧盟基础设施上运行，数据不必离开自有管辖范围；但 Qwen 的 Max 层级仅提供托管服务且运行于欧盟之外。评论者还报告，借助美国供应商的缓存命中，DeepSeek 某版本可达到每美元 1 亿 token 的使用成本，这使成本敏感型工作负载更倾向于开源模型而非前沿闭源模型。

**「社区讨论」** 有评论者认为“竞赛”心态导致人们过度关注基准分数比较，而实际任务中两年前的模型配合适当防护措施已足够可用。另有评论指出，闭源实验室同样在受益于开源模型的创新，例如 DeepSeek R1 论文提出的 GRPO 显著降低了内存需求。还有评论者根据图表估算差距约为 6 至 7 个月，并提到西方实验室自 9 月以来性能增长呈超指数趋势，而中国模型尚未出现同样曲线。也有用户分享实际使用体验，称通过美国服务商使用 DeepSeek Flash 1017 配合缓存命中，每美元可获得 1 亿 token，已超过半年未付费使用前沿模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://daily.dev/posts/how-far-behind-are-open-weight-models--zqbhczcot">How Far Behind Are Open-Weight Models? - daily.dev</a></li>
<li><a href="https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471">Chinese open-weight models now about six months behind the ...</a></li>
<li><a href="https://chatforest.com/reviews/chinese-ai-models-openrouter-dominance-deepseek-kimi-minimax-glm-2026/">Chinese AI Models Now Own 60% of Global API Traffic... — ChatForest</a></li>
<li><a href="https://www.aiatolah.com/en/posts/20260721-open-weight-llms-2026-deepseek-qwen-kimi-glm-and-llama-head/">Open - weight LLMs 2026 : DeepSeek , Qwen, Kimi , GLM and... | Aiatolah</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#LLM`, `#open source AI`, `#model comparison`

---

<a id="item-tech-news-13"></a>
### [以太坊量子应急硬分叉提案：如何保住多数用户资金](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

ethresear.ch 上的一篇技术提案讨论了在量子计算紧急情况下，如何通过硬分叉来保住以太坊上大多数用户的资金。提案的核心思路是回滚到大规模盗币行为明确发生之前的第一个区块，并配合其他措施限制损失。该文属于前瞻性的应急方案设计，并非已经部署的能力，也没有给出实测结果；社区讨论则集中在公钥暴露和回滚风险上。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 该提案于 2024 年 3 月发布在以太坊研究论坛 ethresear.ch 上，讨论在量子计算紧急情况下通过硬分叉保护用户资金，并指出相关基础设施原则上可以提前开始搭建，以便在真正发生量子紧急情况时让以太坊生态做好准备（tool-2-1）。论坛后续讨论中给出的估计认为，与密码学相关的量子计算机可能在 2028 年至 2040 年间出现，因此需要提前制定缓解策略（tool-2-2）。

**「影响与风险」** 评论指出，一旦发生量子攻击，用户只要发起过交易，其公钥就已经以明文形式暴露在链上，因此“公钥被哈希保护”只适用于静止状态的资产。这意味着回滚只能挽回部分损失，而且回滚会同时影响依赖以太坊的其他链和资产，可能引发法律与跨链层面的连带问题。

**「社区讨论」** 有评论者以以太坊早期 DAO 事件为例，认为如今再做追溯性交易取消更难奏效，因为资金可能已转移到该区块链触及不到的地方，并担心依赖以太坊的其他加密货币会一并被回滚、进而提起诉讼。另有评论者提出疑问：为何加密行业受加密被攻破的冲击似乎大于传统银行业，并追问公钥暴露的具体机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901?page=2">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>

</ul>
</details>

**标签**: `#quantum-computing`, `#cryptocurrency`, `#ethereum`, `#cryptography`, `#protocol-design`

---

<a id="item-tech-news-14"></a>
### [Qwen4-35B-A3B 开源权重模型发布](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 7.0/10

Qwen 在 Hugging Face 上发布了 Qwen4-35B-A3B，这是一个采用混合专家（MoE）架构的开源权重模型，激活参数为 35B-A3B。Artificial Analysis 的评测显示，该模型在 AA Intelligence Index v5.0.2 上得分为 25，低于 Mistral Large 4 的 26 分和 Qwen3.8-Flash-Next 的 28 分。Unsloth 已提供 GGUF 量化权重及量化分析图表，供本地部署用户选择版本。目前关于本地推理速度和编码表现的评价主要来自社区实测，尚非独立验证的结论。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** Qwen4-35B-A3B 属于 Qwen 4 开放模型系列，该系列与旗舰模型 Qwen4-Max 共享架构和训练技术，并建立在 Qwen3.8-Flash-Next 的基础上。据 Qwen 官方 GitHub 仓库介绍，Qwen4-35B-A3B 是一个原生多模态 MoE 模型，总参数 35B、激活参数 3B，原生上下文长度为 100 万 token。

**「对本地部署者的影响」** 对希望在本地运行该模型的用户来说，需要先根据 Unsloth 的量化分析图表在精度损失与显存占用之间做取舍；社区报告称 NVFP4 量化的精度损失在测量误差范围内，但这属于个人测试结果。有用户指出该模型在复杂任务上的提示遵循能力仍不及 Qwen3.8-Flash-Next，因此把它用于编码或工具调用前应先做针对性验证。

**「社区讨论」** 有用户用 RTX 6000 96GB 配合 NVFP4 量化实测，报告单请求约 438 t/s，并认为编码表现不错，但在复杂任务的提示遵循上不如其日常使用的 Qwen3.8-Flash-Next。另一位用户用图像转 HTML 的测试对比了该模型、Minimax M4 和 Opus 5.5，称这是首个能还原页面“S”形曲线的本地模型，但工具调用表现不佳。还有评论认为，该模型在规模和智能水平上可能像 Qwen3.8-27B 一样催生微调生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=Q33awtD7yh8">Qwen 4 - 35 B - A 3 B is open - weight under Apache 2.0, ready... - YouTube</a></li>
<li><a href="https://github.com/QwenLM/Qwen4">GitHub - QwenLM/ Qwen 4 : Qwen 4 is the foundation model developed...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#open-weight models`, `#Qwen`, `#local inference`, `#benchmarks`

---

<a id="item-tech-news-15"></a>
### [亚马逊 Trainium3 登陆 InferenceX，性价比优于 GB300](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis 报道称，亚马逊自研的 Trainium3 芯片已上线 InferenceX 推理基准平台，并在每美元性能上优于 GB300。该结论来自 SemiAnalysis 对 Annapurna 面向机器学习负载的微架构所做的微基准测试，其认为这验证了“从底层为 ML 工作负载设计芯片”的思路。亚马逊 CEO Andy Jassy 在 2026 年第三季度财报电话会上表示，Trainium3 将于明年对外销售，不再仅限于通过 AWS 出租。需要说明的是，上述性能对比是 SemiAnalysis 的测试结论，而非亚马逊官方公布的独立数据。

rss · Semianalysis · 12月4日 04:01

**「背景」** SemiAnalysis 此前在 Trainium2 深度分析中已判断亚马逊正沿“芯片、系统与软件编译器/框架各层”推进自研 AI 芯片，一年后又将 Trainium3 称为“Amazon Basics TPU”。据 TechCrunch 报道，亚马逊此前主要在自有数据中心使用 Trainium，并正筹备对外销售以与英伟达竞争；SemiAnalysis 文中则提到 CEO Andy Jassy 在 2026 年第三季度财报电话会上确认 Trainium3 将于次年对外销售。

**「对采购与选型的影响」** 若 SemiAnalysis 的 AgentX 基准结果成立，Trainium3 在代理式推理工作负载上的每美元性能达到 GB300 NVL72、NVIDIA B300 和 AMD MI355 的 2.28 倍，这为大规模推理部署的选型提供了新的成本参照。不过该数字来自第三方基准而非亚马逊官方披露，且原文未给出完整方法与数据，采购方在据此调整硬件路线前应自行复现或等待更透明的测试细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/23/amazon-snaps-up-decarts-ai-optimization-tech-for-7-5b-as-it-prepares-to-sell-trainium-chips/">Amazon snaps up Decart&#x27;s AI optimization tech for... | TechCrunch</a></li>
<li><a href="https://newsletter.semianalysis.com/p/trainium3-inferencex">AWS Challenger: Trainium3 Inference and Microarchitecture ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/amazon-trainium3-beats-nvidia-gb300-123141959.html?fr=sycsrp_catchall">Amazon’s Trainium3 Beats Nvidia’s GB300 by 2.28x on ...</a></li>
<li><a href="https://explainx.ai/blog/amazon-trainium3-ultraserver-agentx-performance-per-dollar-claimed-vs-verified-november-2026">Trainium3 UltraServer AgentX: 2.28x Perf Per Dollar Claim</a></li>

</ul>
</details>

**标签**: `#custom silicon`, `#AI hardware`, `#Amazon Trainium`, `#inference`, `#benchmarking`

---

<a id="item-tech-news-16"></a>
### [MiniMax 发布 M4：2.74 万亿参数、100 万 token 上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4：总参数 2.74 万亿，每 token 激活 660 亿，上下文窗口为 100 万 token。官方称 M4 在长周期编程和智能体任务上处于开源模型前列，并给出在华为升腾 950DT 上单芯片解码吞吐 1589 tps、每用户 100 tps 的数据，称高于在 GB300 上运行的更小开源模型。上述排名与性能对比均为厂商自述，尚未经独立验证；模型权重目前也未公布，因此还无法实际部署或复现。

telegram · zaihuapd · 12月3日 15:09

**「背景」** MiniMax 此前已推出 M 系列模型，而 M4 是该公司迄今规模最大的版本：官方博客称其为“我们训练过的最智能的模型”，并首次将原生多模态与 2.74 万亿总参数、100 万 token 上下文结合。GitHub 技术报告将其定位为开放权重（open-weight）的 MoE 模型，但当前来源明确指出权重尚未公布，因此“开放权重”目前仍是项目定位而非已交付能力。

**「对部署方的影响」** 官方给出的升腾 950DT 单芯片 1589 tps 解码吞吐（每用户 100 tps）数据，意味着关注国产算力部署的团队可将其作为选型参考；但该数字来自厂商技术报告，且对比基线由 InferenceX 生成，尚未经独立复现。由于权重尚未公布，开发者目前无法自行部署或验证性能，只能等待发布后再评估兼容性与实际吞吐。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.computelabs.ai/research/2026-12-03/minimax-deployed-m4-inference-huawei-ascend-950dt-alibaba-zhenwu-m890">MiniMax deployed M4 for inference on Huawei Ascend 950DT and ...</a></li>
<li><a href="https://x.com/SemiAnalysis_/status/2128614649809498580">SemiAnalysis on X: &quot;MiniMax’s M4 technical report uses ...</a></li>
<li><a href="https://www.unite.ai/minimax-launches-m4-for-efficient-serving-on-chinese-accelerators/">MiniMax Launches M4 for Efficient Serving on Chinese ...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#Mixture-of-Experts`, `#Multimodal`, `#Model Release`, `#AI Hardware`

---

<a id="item-tech-news-17"></a>
### [谷歌搜索向全球订阅用户推送 Gemini 4 Neon](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

谷歌宣布，在搜索的 AI 模式中开始向全球 Google AI Pro 和 Ultra 订阅用户推送 Gemini 4 Neon。订阅用户可在模型下拉菜单中选择该模型，用于处理较复杂、需要多步分析的问题。该消息来自谷歌官方 X 账号的简短发布，未披露模型参数、基准测试结果或分阶段上线时间，因此目前属于厂商公布的推送计划，尚无独立验证。

telegram · zaihuapd · 12月4日 05:52

**「背景」** 谷歌在 2026 年 11 月 18 日的官方博客中宣布推出 Gemini 4 Neon，当时该模型已通过 Gemini API、Google AI Studio、面向企业的 Gemini 服务、Google Antigravity 以及 Gemini 应用向 Pro 和 Ultra 订阅用户提供。此次变化是将同一模型进一步接入搜索的 AI 模式，并在模型下拉菜单中提供选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>

</ul>
</details>

**标签**: `#google`, `#gemini`, `#search`, `#llm`, `#product-launch`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B 的工程细节](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 7.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 Qwen4 系列首个开源模型，35B 总参数、3B 激活参数，原生 1M 上下文，vLLM 在发布当天即支持 NVIDIA、AMD 与阿里平头哥真武等多类硬件。作者指出，正因为激活参数只有 3B，单次解码步极短（B300 上主模型验证 4 个位置、MTP 起草 3 个 token 约 4 ms），CPU 调度、内核启动间隙与采样等模型计算之外的环节反而成为延迟的主要来源。

**「方案」** 文章先解释架构：40 层由 10 个块组成，每块含 3 层 Gated DeltaNet 与 1 层 Qwen Sparse Attention（QSA），后接 256 专家 top-8 的 MoE；只有 10 个 QSA 层需要 KV 缓存，且模型按 NVFP4 训练，配合固定状态的 DeltaNet，把 1M 上下文压到 8 GiB（若 40 层全用 BF16 全注意力则需 80 GiB）。20B 的 N-gram 嵌入表放在锁页主机内存，借旁路流在上一层计算时预取，使模型与完整上下文能装进单卡。针对小模型暴露的开销，vLLM 做了三处优化：MTP 第 2、3 步的索引器元数据改为在 GPU 上原地更新，从而合并为一次 CUDA 图重放；采样掩码把每个 token 的词表拆到多个 SM 上并行，避免 4 位置验证只用到 148 个 SM 中的 4 个；并用 PDL 让门控残差链与 DeltaNet 链中相互依赖的短内核提前预取权重、尽早发出依赖信号。作者报告单张 B300 上 FP8 检查点单请求 514 tokens/s、P50 TPOT 1.91 ms，4 并发时每请求 336 tokens/s。RL 方面，开启 VLLM\_BATCH\_INVARIANT=1 后，在保留 NVFP4 KV、FP8 索引器、MTP-3、前缀缓存与 CUDA 图的前提下，10 步 DAPO 训练中 rollout 与 Megatron-LM 训练端 logprob 逐位一致（0/682,536 不匹配，关闭时为 97.8% 的 token 发散），代价是吞吐为标准 rollout 的 92.7%（单 GB200 上 6,322 tokens/s），其他负载下为 89.2% 至 79.4%。

**「启示」** 作者的结论是：对激活参数很小的 MoE 模型，服务性能的瓶颈往往不在矩阵计算，而在解码步的调度、启动与采样开销，逐项消除这些开销才能兑现架构本身的效率。同时，批不变性可以在保留全部推荐服务特性的情况下实现零不匹配 RL，代价是约 7%–20% 的吞吐损失。

**标签**: `#LLM inference`, `#vLLM`, `#MoE models`, `#KV cache quantization`, `#RL training infrastructure`

---

<a id="item-tech-blog-2"></a>
### [AI 数学突破并非依赖暴力搜索](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 一种流行看法认为，AI 的“创造力”本质是暴力搜索：生成海量候选想法，再交给非 AI 验证器筛选。套用到数学上，就是模型猜测数百万个候选证明，用 Lean 逐一检查，碰巧撞出一个正确证明。若果真如此，Claude 证明黎曼猜想就和 GPU 碰巧算出比特币哈希一样，算不上创造性。

**「方案」** 作者认为现有证据明确支持相反结论：AI 先用自然语言像人一样推理出证明，之后才用 Lean 形式化验证。他列举了若干时间线证据：OpenAI 八月成果是先找到证明、借助人工整理成稿，最后才形式化；十月成果称 ETH 反例于 10 月 16 日以自然语言发现、17 日形式化，局部光滑猜想同样隔日形式化；Kevin Buzzard 转述 OpenAI 称五月单位距离猜想反例并未用 Lean 形式化，一周后由另一团队完成；其同事 Akhil Mathew 用 Sol 得到反例后，需另找 Fable 做 Lean 形式化；Anthropic 关于黎曼猜想下界的工作也是先非形式化完成、写成人类语言后再形式化，其公开的子代理记录中没有任何 Lean 代码，只有大量自然语言推理。作者承认 DeepMind 的 AlphaProof 走形式化搜索路线，Harmonic 的 Aristotle 兼做形式搜索与自然语言工作，但这些并非主流，也不是登上头条的成果背后的方法。他也承认 AI 证明尚未产生全新数学思想，只是在组合已有思想，某种意义上可算“暴力”，但这与人类数学家的组合方式相似，不能用来解释掉 AI 突然会做数学这一事实。

**「启示」** 作者的核心论点是：头条 AI 数学成果来自类人的自然语言推理，Lean 只是事后验证工具，而非搜索引擎。人们偏爱“暴力搜索”解释，部分是为了维护“AI 不可能有创造性洞见”的既有信念。

**标签**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof search`, `#evidence analysis`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [两大加密公司向特朗普媒体提供 4.5 亿美元贷款以偿还债务](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券文件，Coinbase 子公司和 Blockchain.com 关联公司合计向特朗普媒体与科技集团（Truth Social 母公司）提供 4.5 亿美元贷款，以比特币作抵押，帮助其偿还约 8.835 亿美元到期债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体 2025 年通过发行可转债融资约 24 亿美元用于比特币投资，投资者有权在 2026 年 11 月 30 日要求赎回；由于比特币价格较其 9 月底估值低约 30%，全部债券持有人选择赎回。

**「影响」** 两家在 2026 年中期选举中投入巨资的政治捐赠者由此成为特朗普媒体的债权人，而特朗普政府正负责制定加密行业监管规则；新贷款使特朗普媒体需支付利息，且部分比特币持仓在违约时面临风险。

**标签**: `#crypto`, `#Trump Media`, `#Coinbase`, `#campaign finance`, `#corporate debt`

---

<a id="item-finance-news-2"></a>
### [美国商品期货交易委员会拟收紧预测市场监管](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）12 月 3 日提出新规草案，要求预测市场平台的激励奖励项目须经该机构事先审批，并禁止含有重大虚假内容或宣称“衍生品交易适合所有人”的营销。该草案将进入公开征求意见期，尚未成为最终规则。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 美国商品期货交易委员会（CFTC）是监管衍生品市场的联邦机构，预测市场平台上的事件合约被其视为衍生品。此前，交易所的激励计划只需自行认证即可实施；2026 年 6 月《华尔街日报》调查发现，Polymarket 付费创作者制作了看似盈利、实则未投入资金的视频，该公司随后整改了营销团队和内部规则。

**「影响」** 若最终落地，Kalshi、Polymarket 等平台面向散户的奖励补贴和广告投放将需先获监管批准，营销合规成本上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/policy/2026/12/03/cftc-proposes-new-protections-for-retail-investors-as-it-embraces-prediction-markets">CFTC proposes new protections for retail investors as it embraces...</a></li>
<li><a href="https://www.wsj.com/business/media/we-investigated-polymarkets-deceptive-marketing-campaign-heres-what-we-found-51169858">We Investigated Polymarket’s Deceptive Marketing Campaign ...</a></li>
<li><a href="https://www.wsj.com/business/media/polymarket-social-media-bets-prediction-market-441cdeb5">They Looked Like They Were Getting Rich on Polymarket—but ...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC regulation`, `#retail trading`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-3"></a>
### [特朗普签署法案放宽美国电力设施建设监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

美国总统特朗普签署「两党减负与就业法案」，放宽发电站、输电网和管道等基础设施的建设与维护监管，缩短环境审查和许可时间，并原则上禁止后续政府干预已获批项目；数据中心运营商须承担全部输电费用。特朗普称美国将赶上中国。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 该法案在签署前已获众议院通过，白宫称其为“数代人以来最重要的许可改革”，并声称将带来每年最高 922 美元的工资增长和 366 美元的节省、释放最多 1.5 万亿美元新投资（均为白宫说法）。此前，美国发电站、输电网和管道项目须经过联邦环境审查与多部门许可程序，这一流程常被批评耗时过长。

**「影响」** 数据中心运营商今后需自行承担接入电网的全部输电费用，这可能改变其选址和用电成本；环保组织批评该法案是过去 60 年来环境保护的最大倒退。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.whitehouse.gov/releases/2026/12/president-trump-signs-landmark-permitting-reform-to-cut-energy-bills-and-get-america-building-again/">President Trump Signs Landmark Permitting Reform to Cut ...</a></li>
<li><a href="https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/">Fact Sheet: President Trump Signs Bipartisan American ...</a></li>
<li><a href="https://www.breitbart.com/politics/2026/12/01/house-easily-passes-trump-backed-permitting-reform-bill/">House Easily Passes Trump -Backed Permitting Reform Bill</a></li>
<li><a href="https://www.whitehouse.gov/releases/2026/12/president-trumps-historic-permitting-reform-legislation-will-lower-costs-unleash-american-energy-and-get-america-building-again/">President Trump ’s Historic Permitting Reform Legislation Will Lower...</a></li>

</ul>
</details>

**标签**: `#energy policy`, `#permitting reform`, `#US regulation`, `#data centers`, `#infrastructure`

---