---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 31 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-1) ⭐️ 8.0/10
2. [研究人员披露基于 TLS 漏洞的零点击 AirDrop 攻击链](#item-tech-news-2) ⭐️ 8.0/10
3. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10
4. [Arm Hackintosh 项目为 AMD RDNA3 显卡编写 Metal 驱动](#item-tech-news-4) ⭐️ 7.0/10
5. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-5) ⭐️ 7.0/10
6. [金属涂层 Janus 微珠技术一小时诊断四种疾病](#item-tech-news-6) ⭐️ 7.0/10
7. [腾讯混元开源 Hy4.1 flash，电脑操作能力提升](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

oss-security 披露，上游 anacron 自 2025 年 12 月起被植入后门，受影响版本为 2.3-46 至 2.3-53。该后门从 /tmp 读取载荷，属于本地权限提升范围，攻击者至少需要具备向 /tmp 写入文件的能力。据社区评论，Debian 稳定版未受影响（trixie 为 2.3-43），但 Ubuntu 26.10 和 Kali Linux 曾发布受影响版本。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于在系统休眠或关机后补跑定时任务的 cron 变体，常随桌面和笔记本任务包默认安装。oss-security 披露称，审计 Debian 软件包时发现上游 anacron 2.3-46 至 2.3-53 存在后门，可让攻击者以 root 身份运行匹配特定 SHA-256 哈希的 4KB 载荷。

**「影响与排查」** 使用受影响版本的用户应检查 anacron 版本并排查 /tmp 中残留的 anacron 文件；有评论者指出，后门运行后 anacron 会向文件添加邮件头，使其大小从 4096 字节增至约 4300 字节，因此按 4096 字节搜索可能漏检。Ubuntu 26.10 桌面版默认安装 anacron，27.04 每日构建和 Debian testing 的 live 镜像也包含该软件包。

**「社区讨论」** 有评论者质疑这一大幅改动为何能被合并进一个老旧稳定的软件包，怀疑审核流于形式；也有人不解为何投入社会工程攻击却只实现本地权限提升。另有评论者实测确认了后门运行后文件大小变化，并给出了基于邮件头字符串的 grep 排查方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#backdoor`, `#linux-packaging`, `#vulnerability-disclosure`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [研究人员披露基于 TLS 漏洞的零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

研究人员描述了一条完整的零点击 AirDrop 攻击链，将 TLS 漏洞与 iOS PDF 查看器漏洞结合，并包含伪造身份投递机制。该研究还讨论了缓解措施，例如开启 Lockdown Mode 后设备不会自动接收文件，而是先询问用户，但伪造身份仍可生效，请求可能看起来来自用户自己的设备或联系人。这是研究披露，而非已确认的野外利用或独立验证结果。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 该研究将一条五阶段利用链串联起来：TLS 缺陷使攻击设备能够冒充手机所有者，AirDrop 因此接受并打开 PDF，随后再经 PDF 查看器漏洞、沙箱逃逸和内核利用实现代码执行。研究同时提到 Lockdown Mode 可阻止文件被自动接受，但伪造身份仍可生效。

**「影响与缓解」** 对 iOS 用户而言，Lockdown Mode 可阻止文件被自动接收，但无法消除伪造身份带来的欺骗风险，因此仍需对看似来自自己设备或联系人的 AirDrop 请求保持警惕。

**「社区讨论」** 有评论者质疑 iOS 为何频繁受到此类 PDF 查看器漏洞影响，并认为该组件应被沙箱隔离；另一名评论者指出 PDF 漏洞并非 iOS 独有，但 AirDrop 漏洞与 PDF 漏洞的组合尤其危险。还有评论者询问研究人员是否已向 Apple 披露其持有的另外三个关键 iOS 漏洞（包括一个沙箱逃逸），以及是否在等待国家行为体获取这些漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

据路透社报道，荷兰一家法院以旁观者隐私为由，下令 Meta 停止在荷兰销售其智能眼镜。法院在裁决中认为，消费者日常佩戴 Meta 眼镜会使他人不得不留意任何“看起来正常的眼镜”是否实为 Meta 眼镜，并自行判断是否正被拍摄。该报道未提供裁决的生效时间、适用范围或 Meta 的回应，相关细节尚待核实。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 自 2021 年起与 Ray-Ban 合作销售智能眼镜，并另与 Oakley 推出产品；据美联社数据，其 AI 眼镜去年销量超过 700 万副。荷兰法院此次裁定，这类内置摄像头的眼镜可能造成“大规模、结构性”的隐私侵害，因此下令立即停止在荷兰销售。

**「影响」** 若该裁决维持，Meta 在荷兰的智能眼镜销售将受到直接限制，而其他市场是否面临类似要求仍不明确。

**「社区讨论」** 有评论者认为，商店监控和口袋里的手机摄像头同样在拍摄，质疑为何只针对智能眼镜；另一名评论者则指出，荷兰刑法第 139a–b 条和第 441b 条已禁止秘密拍摄陌生人及录制音频，并称此类行为在公共场所本就违法。还有评论提到，诉讼对象除 Meta 外还包括眼镜制造商 Luxottica，而涉事产品为 Ray-Ban 品牌。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over privacy ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#regulation`, `#smart glasses`, `#Meta`, `#consumer hardware`

---

<a id="item-tech-news-4"></a>
### [Arm Hackintosh 项目为 AMD RDNA3 显卡编写 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 记录了一台基于 Arm 的 Hackintosh 构建，其中使用了他为 AMD RDNA3 显卡编写的自定义 Metal 驱动，使 macOS 能在该 Arm 硬件上驱动这类 GPU。由于 Metal 没有面向 GPU 驱动作者的公开规范，这项工作属于逆向工程性质的实现；报道未给出性能数据或兼容性测试结果。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 通常指在非 Apple 硬件上运行 macOS，而 Apple 转向自研 Arm 芯片并逐步放弃 Intel Mac 支持后，这一做法被认为更难延续。Jeff Geerling 此次展示的 Thelio Astra 方案则是在 Arm 硬件上运行 macOS，并配合为 AMD RDNA3 显卡编写的 Metal 驱动；相关报道还提到，该方案不受 Apple 支持。

**「对开发者的影响」** 对希望在不使用 Apple 芯片的 Arm 硬件上运行 macOS 并搭配 AMD 显卡的开发者而言，这类驱动是可行性的关键前提，但缺少公开规范意味着兼容性需要逐项验证。

**「社区讨论」** 评论者 steelbrain 指出 Metal 复杂且不提供驱动作者所需的规范，并提出可用其 metal2vulkan 项目中的一致性测试套件来验证该驱动。另有评论者认为，Apple 芯片和 Intel 支持终止曾让人以为 Hackintosh 会消失，而这一项目显示相关尝试仍在继续，尽管成本可能更高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://tldr.tech/story/83d2e3af-6922-44c4-a731-9175986872bf">Jeff Geerling runs macOS 27 on Arm hardware via native Metal ...</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#GPU drivers`, `#Metal`, `#Arm`, `#macOS`

---

<a id="item-tech-news-5"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据报道，英伟达 CEO 黄仁勋表示，英伟达将成为一家前沿 AI 模型公司，并称在存在终端用途疑问的场景下，公司将保留芯片所有权、以类似租赁的方式提供硬件，而非直接出售。报道未给出具体模型、发布时间或技术细节，因此这目前是公司层面的战略表态，而非已交付的能力。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 黄仁勋此前已称 Nvidia 在物理 AI、机器人和生物学领域处于前沿，并表示公司正推动进入语言模型前沿。此次表态进一步提出，在存在终端用途疑问的芯片上，Nvidia 将保留技术所有权，从销售产品转向“出租”产品，即硬件即服务模式。

**「对客户与部署的影响」** 若该方向落地，英伟达将从现有模型公司的供应商变为潜在竞争者，同时芯片的租赁模式会改变客户对算力资产的持有方式。评论者还指出，机器人等场景对延迟、安全和断网连续性有要求，可能推动推理硬件部署在工厂本地而非云端。

**「社区讨论」** 有评论者认为，英伟达转向订阅式硬件是在芯片追踪与监管需求下把不利局面转化为增长点；也有人担心它与 OpenAI、Anthropic 等现有客户竞争，而这些客户可能自研 GPU 或 ASIC。另有观点认为，训练前沿模型所需的人才集中在少数机构，且不少研究者受 AI 安全与规模化理念影响，英伟达能否吸引这类人才仍是最大障碍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI industry`, `#hardware-as-a-service`, `#frontier models`, `#robotics`

---

<a id="item-tech-news-6"></a>
### [金属涂层 Janus 微珠技术一小时诊断四种疾病](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

圣母大学研究人员描述了一种诊断技术：利用金属涂层 Janus 微珠与血液中的外泌体结合，通过微珠布朗运动的变化检测生物标志物，从而在约一小时内从少量血液样本中诊断四种疾病。该技术目前是研究结果，尚未成为广泛部署的临床产品。

hackernews · giuliomagnifico · 12月24日 10:20 · [社区讨论](https://news.ycombinator.com/item?id=51035653)

**「技术背景」** 该技术利用外泌体作为疾病标志物：外泌体是细胞释放的微小脂质囊泡，携带可反映其来源细胞的分子信息。据社区评论转述的研究，检测依靠微米级“Janus”珠的布朗运动——珠子一侧镀有金属，只有金属背向检测方向时才可见；珠子与外泌体结合后旋转变慢，从而产生可测量的信号。

**「社区讨论」** 有评论者指出，该技术利用微珠结合外泌体后旋转变慢的原理，并认为这是一种可靠的方法；也有人质疑“一滴血”的表述，认为更大的血样量若能提高准确性反而更可取。另有评论者将其与 Theranos 类比，并询问该技术能否扩展到最初四种疾病之外。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51035653">New technology can diagnose four deadly diseases in... | Hacker News</a></li>

</ul>
</details>

**标签**: `#biotech`, `#diagnostics`, `#research`, `#biosensors`, `#machine learning`

---

<a id="item-tech-news-7"></a>
### [腾讯混元开源 Hy4.1 flash，电脑操作能力提升](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

腾讯 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash，主打办公、前端开发和电脑操作能力。该模型为 2200 亿总参数、每 token 激活 120 亿参数的 MoE 架构，支持图文输入和 100 万 token 上下文。官方称其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点，定价与 Hy4 flash 持平；旗舰 Hy4 同步更新，减少过度思考、更省 token，价格不变。上述数据来自腾讯方面，尚无独立验证。

telegram · zaihuapd · 12月24日 07:34

**「背景」** 腾讯混元此前已推出 Hy4 flash，采用 220B 总参数、12B 激活参数的 MoE 架构，支持 1M token 上下文，并公布了包括 OSWorld 2.1 在内的多项智能体基准成绩。此次 Hy4.1 flash 沿用这一参数与上下文规格，重点提升办公、前端开发和电脑操作能力，同时保持与 Hy4 flash 相同的定价。

**「对使用者的影响」** 对需要电脑操作智能体的开发者而言，Hy4.1 flash 以与上一代相同的价格提供更高的 OSWorld 2.1 成绩，并已开源，可直接用于评估和部署；但 74.9% 为厂商自报结果，实际表现仍需自行测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tpsreport.news/news/tencent-hy4-flash-220b-moe-1m-context">Tencent Hy 4 flash : 220 B MoE , 12B Active, 1 M Context | TPS</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#Tencent Hunyuan`, `#computer-use agents`, `#MoE models`, `#model release`

---