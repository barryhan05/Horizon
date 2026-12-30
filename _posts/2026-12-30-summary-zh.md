---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 36 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [glibc 26 年旧漏洞可无密码提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](#item-tech-news-4) ⭐️ 8.0/10
5. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 图像与视频生成后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年旧漏洞可无密码提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一项研究披露，glibc 中存在一个延续约 26 年的本地权限提升漏洞，攻击者可在无需密码的情况下获得 root 权限。该问题源于字符串处理与环境变量解析：glibc 的特权环境变量黑名单遗漏了 OUTPUT\_CHARSET，而字符集名称可携带可编程替换规则，未知选项被忽略，攻击者借此夹带字节；以 NUL 分隔的字符串列表在 UTF-7 编码下 NUL 变为 +AA，从而改变 strlen 等函数计算的长度。目前该报告未提供 exploit.py，因此尚无法验证其在具体系统上是否可利用。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞编号为 CVE-2026-136270，影响 glibc 2.2 至 2.44，根源是 OUTPUT\_CHARSET 环境变量在传入 AT\_SECURE 程序前未被清理，攻击者可借此通过 setuid 程序实现本地提权。据 Wakefield 的研究，该问题可追溯至 2020 年引入的改动，研究者在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现了漏洞，并协助 glibc 完成修复；Ubuntu 和 Debian 已提供补丁。

**「影响与应对」** 由于 glibc 是 Linux 桌面与服务器栈的基础库，该漏洞影响面广，使用特权环境变量处理路径的程序尤其需要关注。在补丁和可复现的利用代码出现前，管理员应限制本地不受信任用户的访问，并关注发行版的安全更新。

**「社区讨论」** 有评论者将问题归因于过度复杂的字符串操作，并逐条列举了黑名单遗漏、字符集替换规则和 NUL 编码改变长度等环节。另有评论者认为 AI 辅助漏洞发现印证了 GrapheneOS 对桌面 Linux 栈的批评，也有人指出文章未附 exploit.py，无法自行测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://securityvulnerability.io/vulnerability/CVE-2026-136270">CVE-2026-136270 : Privilege Escalation in GNU C Library ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security`, `#privilege-escalation`, `#linux`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

安全研究人员披露了名为 ConfusedTCP 的 Linux 远程内核内存破坏漏洞，称其影响默认配置。公告同时给出了一条 iptables 缓解命令，但社区指出邮件列表归档中的命令因部分内容被识别为邮箱地址而损坏，并提供了修正版本。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞被编号为 CVE-2026-157840，代号“ConfusedTCP”，位于 Linux 的 IP/TCP 协议栈中：远程未认证攻击者可触发一次越界读取，而内核会把读到的值当作指针用于递增操作。

**「影响与应对」** 运行受影响内核版本的管理员应尽快升级到已修复版本，或按公告在非回环接口上丢弃引用 127.0.0.6 的伪造 ICMPv4 destination-unreachable 报文。社区指出邮件列表归档中的 iptables 命令被破坏，并给出了修正后的规则；同时提醒并非所有版本都受影响，例如 7.4 不受影响。

**「社区讨论」** 有评论者提醒，归档中损坏的 iptables 命令应替换为修正后的版本，即对非 lo 接口的 ICMP destination-unreachable 报文按 u32 匹配 0x7f000006 后丢弃。另有讨论质疑内核代码规模增长后补丁可能引入新缺陷，并询问此类漏洞为何常在补丁发布后才公开；也有人指出该漏洞并非影响所有版本，7.4 不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP: Linux remote kernel memory corruption on default configuration | Tech Bytes</li>
<li>ConfusedTCP CVE-2026-157840: Linux Kernel Bug Fix and Block | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#mitigation`

---

<a id="item-tech-news-3"></a>
### [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 8.0/10

一个 GitHub 仓库（constantterm/gln）发布了一份声称证明数域上 GL\_n 朗兰兹互反律与广义黎曼猜想的数学手稿，相关 Hacker News 讨论获得 302 分、207 条评论。该证明尚未经过同行评审或独立验证，目前仅有仓库链接、一篇被截断的《科学美国人》文章链接以及社区推测，不能视为已确认的突破。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹互反律是朗兰兹纲领的核心猜想之一，试图在数域上一般线性群 GL\_n 的自守表示与伽罗瓦表示之间建立对应；大黎曼猜想则是对黎曼 ζ 函数零点分布的推广。据工具结果，匿名 GitHub 账号“constantterm”发布的 gln 仓库声称证明了数域上 GL\_n 的朗兰兹互反律，并涉及拉马努金猜想、塞尔伯格猜想和大黎曼猜想，但该结果尚未经过同行评审或独立验证。

**「社区讨论」** 评论者 QuesnayJr 认为，如果该证明成立，将解决 ProofAtlas 百大开放数学问题中的多项，包括朗兰兹互反律、数域上椭圆曲线的模性、Fontaine-Mazur、广义 Ramanujan 猜想和 weight-monodromy 猜想等。另有评论者 xcodevn 根据 100 列换行特征推测作者可能是 Alpoge 或其合作者，并称仓库包含此前被涂黑版本的未涂黑内容；这些均为社区推测，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li>Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis | Hacker News</li>
<li>Anonymous Solutions to Langlands Reciprocity for GL(n) and Related Conjectures | alphaXiv</li>
<li>Anonymous GitHub Upload Claims Proof Of Langlands Reciprocity, A Core Part Of Math&#x27;s &#x27;Grand Unified Theory&#x27;</li>

</ul>
</details>

**标签**: `#mathematics`, `#number theory`, `#Langlands program`, `#research verification`, `#Hacker News`

---

<a id="item-tech-news-4"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款广泛提供模型的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，并称没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取、蒸馏尝试持续增多。

telegram · zaihuapd · 12月29日 14:30

**「背景」** 谷歌称，攻击者利用与员工凭据相关的漏洞进入托管 Gemini 模型的独立云测试环境，并取得 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本。谷歌表示已阻断访问，且没有迹象显示模型被篡改、存在内部人员参与，或客户、用户及训练数据遭到未授权访问。

**「影响与关注点」** 此次事件暴露的是模型代码副本而非用户数据，谷歌称两款受影响模型仍广泛提供且未被篡改，因此现有用户的使用不受直接影响；但专有模型代码外流可能为模型窃取或蒸馏提供素材，谷歌也承认此类尝试正在增多。

**「社区讨论」** 有评论者认为谷歌安全团队过往记录良好，此次未泄露用户数据是万幸，但专有模型代码流失仍是重大损失，并质疑在零信任等措施下为何仍会发生入侵。另有评论者指出谷歌的表述难以厘清，博客先说员工凭据被用于获取两款广泛提供模型的“代码”副本，随后又称未发现攻击者访问其他“模型”，因此推测被窃取的可能是推理引擎等组件。

<details><summary>参考链接</summary>
<ul>
<li>Unauthorized exfiltration from a testing environment</li>
<li>Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack</li>
<li>Google suffers ‘cyber intrusion’ over Christmas, Gemini Carbon &amp; Hydrogen code stolen</li>

</ul>
</details>

**标签**: `#AI security`, `#Google Gemini`, `#model theft`, `#incident response`, `#cloud security`

---

<a id="item-tech-news-5"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，可根据提示词或图片生成可实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10。用户可分别控制视角、物体运动和事件，用键鼠或文字指挥角色，也可拖动物体指定轨迹，声音同步生成；团队还称该模型可用于训练机器人、提高真机任务成功率。预览版目前仅向受邀企业开放，其他用户可申请候补，上述成绩均为团队自报，尚无独立验证。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 字节跳动 Seed 团队成立于 2023 年，研究方向包括大语言模型、语音、视觉、世界模型和下一代 AI 交互等。此次发布的 SeedWorld 属于该团队的世界模型方向，但来源未说明其与此前具体模型或版本的承接关系。

**「影响」** 由于预览版仅限受邀企业，普通开发者和研究者暂时无法直接使用该模型，只能申请候补；团队所称的机器人训练效果也尚未有公开的独立复现结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>

</ul>
</details>

**标签**: `#world models`, `#generative AI`, `#benchmarks`, `#robotics`, `#ByteDance`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 图像与视频生成后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，而此前其服务栈尚未覆盖 Cloud TPU。Google 与 Inferact 团队基于 2026 年 10 月发布的 vllm-torchtpu，推出 vllm-omni-torchtpu 0.34.0，目标是让 TPU 上的模型覆盖范围与 vLLM-Omni 保持一致。

**「方案」** 该插件作为 vLLM-Omni 的树外平台插件，位于 vllm-torchtpu-core 之上，安装后会被自动检测；vLLM-Omni 的扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 服务器均无需修改即可在 TPU v7x（Ironwood）上运行，插件只提供 TPU 注意力、Pallas 内核和分布式配置等底层能力。首个版本验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族的图像与视频任务，其中 FLUX.1 schnell、Qwen-Image-Edit 和 Wan 2.1 T2V 1.3B 进入 PR CI，其余模型在夜间任务中验证，输出与 diffusers 参考结果比对。加速依赖默认启用的 Pallas flash attention（PyTorch SDPA 为回退）以及 Wan 的融合 QK-norm 与 RoPE 内核；模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image 和 Wan 启用 torch.compile，LTX-2 的编译支持仍在路线图中。单台 TPU v7x 主机最多可扩展到 8 个设备，支持张量并行、CFG 并行、Ulysses 序列并行和 Ring attention，但尚不支持多主机服务。安装要求 Python 3.12，且 vllm-torchtpu 与 vllm-omni-torchtpu 必须同版本并针对同一 vLLM 发布构建；由于 TPU 会在首次遇到新分辨率、帧数或步数时编译模型，作者建议先发送预热请求再测量延迟。

**「启示」** 这次发布为 vLLM-Omni 的扩散模型服务建立了可用的 TPU 基础层，但作者尚未给出性能数据或工程权衡分析，其价值主要在于让已在 TPU 上部署 vLLM-Omni 的团队获得明确的模型覆盖、安装约束和并行配置参考。

**标签**: `#vLLM`, `#Cloud TPU`, `#diffusion models`, `#model serving`, `#parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 该规划部署了 9 项发展指标、5 个重点任务、7 个重大工程和 6 方面保障措施，除地下管网外还涉及综合交通和停车设施、供水供热、无障碍适老化设施，以及燃气、排水防涝和道路桥梁等领域的安全韧性建设。

**标签**: `#China policy`, `#infrastructure`, `#urban development`, `#construction`, `#15th Five-Year Plan`

---