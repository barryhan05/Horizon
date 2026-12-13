---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 25 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布模型生成的 abc 猜想等数学文稿及 Lean 形式化证明](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 Wi-Fi 驱动曝多重漏洞：可绕过 WPA2/WPA3 认证](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant 2026.12.2 发布关键安全更新](#item-tech-news-3) ⭐️ 7.0/10
4. [研究者用 GPU 比对发现阿尔茨海默病论文重复图像](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的：程序与人的关系判断](#item-tech-blog-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布模型生成的 abc 猜想等数学文稿及 Lean 形式化证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

12 月 12 日，OpenAI 在其公开数学仓库新增 12 篇由内部模型生成的文稿，声称证明了 abc 猜想、沙纽尔猜想以及涵盖经典黎曼假设的扩展黎曼假设，并称已用 Lean 给出这三项命题的形式化证明。据来源转述，麻省理工学院和滑铁卢大学的研究人员已公布独立核验结果，三项猜想的核心形式化证明均通过检查，但部分扩展结论及完整代码库仍有待进一步核验。目前可获得的证据仅为 PDF 链接与社区转述，尚无独立第三方对全部结论的确认。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中长期未解的猜想，研究整数加法与质因数分解之间的关系；扩展黎曼假设则蕴含经典黎曼假设，涉及素数分布。OpenAI 此次在公开数学仓库发布由内部模型生成的文稿，并称已用 Lean 给出 abc 猜想、沙纽尔猜想和扩展黎曼假设的形式化证明，但完整代码库与部分扩展结论仍待核验。

**「对验证与复现的影响」** 若独立核验成立，数学界将首次面对一个由模型生成、经 Lean 机器检查的 abc 猜想证明，研究者可直接在约 10 万行形式化代码（其中 ABC 部分约 2.7 万行、超越数部分约 7 万行，不含 mathlib）上复跑检查，而不必依赖人工审阅长篇自然语言论证。但来源同时指出，部分扩展结论与完整代码库仍待进一步核验，因此在核验完成前，这些结果应被视为待确认的声明而非已确立的定理。

**「社区讨论」** 有评论者指出，这批文稿中的扩展黎曼假设证明可能独立于 Levent Alpöge 此前发表的 GRH 证明，意味着三周内出现两个不同的黎曼假设证明；也有人质疑 Alpöge 为何预先宣布结果却迟迟未公开。另有评论者称完整 Lean 证明约 10 万行代码，其中 abc 部分约 2.7 万行、超越数部分约 7 万行，不含 mathlib。这些均为社区说法，未经独立核实。

**标签**: `#formal-verification`, `#Lean`, `#number-theory`, `#AI-for-mathematics`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [联发科 Wi-Fi 驱动曝多重漏洞：可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 邮件列表披露，联发科 mt\_wifi 接入点驱动存在多个严重漏洞，攻击者无需密码即可接入 WPA2 或 WPA3 网络。他称还可恢复 WPA3 会话密钥，或在认证前触发路由器重启（预认证拒绝服务）。上述结论来自其在 GL.iNet GL-MT6000 路由器上的测试，他检查过的固件均未修复这些漏洞。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** 此次披露针对的是 MediaTek 的 mt\_wifi 驱动，而非开源社区更熟悉的 mt76 驱动。据 oss-security 原文，mt\_wifi 不依赖 hostapd，而是在内核中自行完成认证、四次握手、SAE 与 WPS 流程，因此这些协议实现中的缺陷会直接影响接入点本身。研究人员是在自有的 GL.iNet GL-MT6000 上、以固件 4.11.4（mt\_wifi 7.6.7.1）通过空口测试复现的，测试设备事先并不知道 Wi-Fi 密码。

**「影响与应对」** 漏洞位于接入点驱动层，因此影响范围取决于厂商固件是否采用受影响的 mt\_wifi 版本，而非单一型号；在厂商发布修复前，用户难以通过修改 Wi-Fi 密码或关闭 WPS 等方式规避。评论者指出联发科芯片在路由器与接入点中出货量很大，OpenWrt 也广泛支持相关平台，相关设备需要关注固件更新。

**「社区讨论」** 有评论者提到，此前也出现过在 WPS“已关闭”状态下仍可被利用的认证绕过漏洞，说明配置项关闭不等于攻击面消失。另有评论者指出博通家用路由器 Wi-Fi 协议栈曾出现类似问题，且因博通认为无必要而未分配 CVE；还有用户报告其 GL-MT6000 的 SSH 默认监听所有接口且防火墙默认放行，提醒同型号用户检查暴露面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>

</ul>
</details>

**标签**: `#wireless-security`, `#MediaTek`, `#WPA3`, `#router-firmware`, `#vulnerability-disclosure`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 2026.12.2 发布关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布了 2026.12.2 版本，被官方定性为关键安全更新。社区讨论指向一个底层 orjson 缺陷，并附有 LWN 与 Trail of Bits 的相关链接，但所给材料未说明漏洞的具体技术细节、受影响版本范围或利用条件。该更新面向 Home Assistant 用户，属于厂商补丁通告；实际修复效果尚无独立验证。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 2026 年 12 月 10 日，安全研究机构 Trail of Bits 公开披露了 Home Assistant 用于处理 JSON 的 Python 库 orjson 中的严重漏洞，Home Assistant 随即发布 2026.12.2 版本应对。据 LWN.net 报道，该漏洞可让远程攻击者绕过身份验证并访问系统。2026.12.2 版本以 meteorjson 替换了未修复的 orjson，同时 Nabu Casa 已对 2026.12.1 及更早版本关闭 Link 远程访问。

**「升级影响」** 有用户报告从 2026.9 升级到该版本后（Docker、外部配置目录）丢失了全部设备名称，并怀疑自己的配置不在官方“现有名称将被迁移”说明复盖的场景内。使用外部配置目录或长期未升级的实例在升级前应做好备份，并核对设备命名是否保留。另有用户表示仅通过 WireGuard 访问实例，认为自身暴露面较小。

**「社区讨论」** 评论对升级体验看法不一：一位用户称 Home Assistant 升级流程简单、会自动备份且从未出问题；另一位用户则报告了上述设备名称丢失的回归问题。关于漏洞本身，讨论主要指向底层 orjson 缺陷，但评论未给出经确认的根因结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026 . 12 . 2 - Home Assistant</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**标签**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`, `#orjson`

---

<a id="item-tech-news-4"></a>
### [研究者用 GPU 比对发现阿尔茨海默病论文重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 在个人博客中报告，他用 GPU 对同一研究者的论文图像区域进行两两匹配，寻找在不同论文中重复出现的相同像素，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换。据社区评论转述，这项工作的成本不到 100 美元、在单块 GPU 上耗时数天。该结果属于个人调查，并非期刊或机构发布的正式调查结论。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 此前已有针对阿尔茨海默病论文图像重复使用的报道，例如社区评论中引用的两篇 Hacker News 讨论帖。此次 Casey Handmer 的筛查覆盖了 200 个高被引阿尔茨海默病研究组中的 86,000 张开放获取图片，报告在 17 个研究组中发现图像重复使用，并称成本低于 100 美元、使用消费级 GPU 完成。

**「影响与限制」** 评论者指出，如果单人用一块 GPU 在数天内就能完成这类筛查，期刊在每篇投稿上运行同样检查的门槛并不高，这直接指向同行评审流程中的图像筛查缺位。但同一讨论也提到，被撤稿论文的图片文件常已丢失，许多 NIH 作者手稿从未附带图片，因此全库回溯比对在数据可得性上存在实际障碍。

**「社区讨论」** 有评论者质疑为何不把比对范围扩大到所有图像而非按作者过滤，并追问期刊为何不普遍部署此类检查；也有人批评文章疑似借助 AI 写作，读起来吃力。一位自称 h-index 为 35 的阿尔茨海默病研究者则强调，少数造假论文并未导致该领域误入“淀粉样蛋白路径”，淀粉样蛋白作为病因的证据是医学中被重复验证最多的发现之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aicrier.com/post/nwv6nj28586yc9870r9t">Casey Handmer&#x27;s AI audit finds Alzheimer&#x27;s image reuse</a></li>
<li><a href="https://science.caseyhandmer.com/">Science — Casey Handmer</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#image-analysis`, `#gpu-computing`, `#alzheimers-research`, `#scientific-publishing`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的：程序与人的关系判断](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 作者提出一个概念性判断：软件缺陷不像速度或内存占用那样是程序的客观事实，而是程序与其使用者、维护者之间关系的产物。这一视角挑战了“缺陷是代码固有属性”的直觉，也解释了为何开发者与用户对同一行为是否算缺陷常有分歧。

**「方案」** 作者用亲身经历说明“功能即缺陷”：他曾花数天让引导流程更“智能”，隐藏用户无权操作的设置，结果用户报告“间歇性视觉缺陷，看不到同事能看到的设置 Y”，最终只能回滚，把“修复缺陷”变成恢复原状。由此他提出，缺失功能也可以是缺陷——用户只关心事情能不能做成，不关心开发者是没实现还是实现失败，所以任何软件一开始都是“有缺陷”的。对于面向专业人员的软件（如 Linux），只有足够熟练的用户才有资格判定缺陷；而崩溃、500 错误、编译器拒绝合法代码这类“明显缺陷”之所以明显，是因为所有人一致同意它们是缺陷，而非因为它们独立于人的判断。作者进一步按项目规模划分判定权：小项目里缺陷是程序与开发者的关系；项目变大后，缺陷是程序与用户的关系，开发者说“这不是缺陷是功能”几乎不会让用户信服；在大公司里，缺陷是程序与所有者的关系，经理像定义“已发布”一样定义什么算缺陷，公司还会按用户重要性取舍，免费用户与企业客户冲突时后者往往胜出。作者也承认“用户”并非铁板一块，多组用户需求冲突时如何取舍本身就是难题。

**「启示」** 作者的核心论点是：不存在无缺陷的代码，因为那要求开发者、老板和用户对程序应该做什么、怎么用完全一致，而这本质上是让人群完美达成共识的不可约困难。减少“明显缺陷”仍然值得做，但缺陷不会消失；理解这一点既能避免开发者因写出缺陷而自责，也能对超级 AI 智能体改变软件世界的能力保持合理预期。

**标签**: `#software-engineering`, `#requirements-and-expectations`, `#product-management`, `#conceptual-framing`, `#engineering-culture`

---