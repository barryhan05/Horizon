---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 35 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Linux man-pages 因缺乏资金停止维护](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库遭入侵，需校验近期集合](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 10.7 发布：大量安全修复并调整经典密码学](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案提请人大常委会初次审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-5) ⭐️ 8.0/10
6. [CCC 演讲披露 Starlink 用户终端漏洞与加固](#item-tech-news-6) ⭐️ 7.0/10
7. [莫里斯蠕虫原始源码在 38 年后被找回并公开](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 MAGI-2：MoE 扩散模型推理优化](#item-tech-blog-1) ⭐️ 7.0/10
2. [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [2026 年市场回顾：AI 热潮、伊朗战争与美联储转向](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux man-pages 因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据邮件列表消息，Linux man-pages 项目因缺乏资金已不再维护。该项目长期提供系统调用和内核接口的参考文档，此次停止维护意味着这些手册页将失去持续更新。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目长期由 Michael Kerrisk 维护，社区评论称其维护期为 2004 年至 2021 年，此后项目交由继任者接手。外部报道指出，现任维护者 Alejandro Colomar 在赞助商数量从五家降至三家、资金不足以覆盖工作后，宣布暂停 man-pages 与 shadow 项目的维护。

**「影响」** 依赖 man-pages 查阅系统调用和接口行为的开发者与系统管理员，今后可能需要转向内核源码、其他文档来源或自行维护相关手册页。

**「社区讨论」** 有评论者回顾了 Michael Kerrisk 在 2004 至 2021 年间维护该项目、随后交接给继任者的历史，认为这是重大损失。另有评论者指出，技术写作岗位受 AI 冲击严重，但用 LLM 生成文档仍需大量人工指导，且容易出现组织混乱和把缺陷写成功能的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://technewsreel.com/software-and-development/linux-man-pages-maintenance-suspended-indefinitely-over-funding-shortfall">Linux man-pages maintenance suspended indefinitely over ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库遭入侵，需校验近期集合](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方内容仓库 Ansible Galaxy 发生安全入侵，攻击发生于 12 月 7 日。自该日期起直接从 Galaxy 或经由镜像、缓存下载过集合的组织，应校验这些内容的完整性。目前公开信息未包含完整的事后技术分析，入侵的具体手法和受影响范围尚不明确。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 的官方内容仓库，用户通过它获取 collections 和 roles，因此其完整性直接关系到自动化配置的供应链安全。据 Lava 的披露，攻击者利用一个零日漏洞于 2026 年 12 月 7 日入侵该仓库，Lava 于 12 月 26 日发现此事，并建议自 12 月 7 日起下载过 collections 的组织（包括经由镜像或缓存获取的）核验其完整性。

**「影响与应对」** 使用 Ansible 进行基础设施自动化的组织需要排查 12 7 日以来获取的集合，包括通过镜像或本地缓存间接获得的内容，因为这类供应链污染可能绕过对官方仓库的信任假设。

**「社区讨论」** 有评论者认为，生成式 AI 可能让攻击者更容易绕过既有防护，并预计类似事件会增多；也有人表示将重新评估自托管服务的暴露面，考虑用 VPN 收窄攻击面。另有评论者指出包管理器仓库当前风险最高，并提到其此前关于如何核查已安装集合与角色来源的说明已失效，相关内容已转贴至 Ansible 论坛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#open-source`, `#infrastructure-automation`, `#security-incident`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 发布：大量安全修复并调整经典密码学](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，发布说明称该版本包含“前所未有数量”的缺陷修复，其中部分具有安全影响；在 10.6 到 10.7 之间的 2.5 个月里，提交的变更数量超过了整个 2025 年。该版本也是 OpenSSH 项目对经典密码学（尤其是有限域密码学和 256 位素数域上的椭圆曲线密码学）日益增长的不确定性的初步回应，并开始在这一层放弃压缩。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.7 的发布说明称，这是项目对经典密码学日益增长的不确定性的初步回应，尤其针对有限域密码学和 256 位素数域上的椭圆曲线密码学。该版本同时移除了这一层的压缩功能，社区评论认为这符合关注点分离，并指出压缩此前已带来密码学隐患。

**「对运维与兼容性的影响」** OpenSSH 10.7 包含大量修复，其中部分具有安全影响，因此依赖 SSH 的服务器和客户端应尽快评估升级。该版本还开始应对经典有限域与椭圆曲线密码学的不确定性，并移除本层压缩，相关部署需留意默认密钥类型和协议行为的变化。

**「社区讨论」** 有评论者认为在这一层放弃压缩是合理的，称其长期来看违背了关注点分离，后来还暴露出密码学上的隐患。另有评论者询问，在转向 ECDSA 后是否需要重新担心 nonce 重用，以及是否存在诸如确保虚拟机使用 virtio-rng 之类的非显而易见运维建议；还有人希望找到只保留现代密码学与认证协议、不追求向后兼容的精简 OpenSSH 能力子集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://9to5linux.com/openssh-10-7-is-out-with-security-fixes-post-quantum-cryptography-enhancements">OpenSSH 10.7 Is Out with Security Fixes, Post-Quantum ...</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>
<li><a href="https://computingforgeeks.com/openssh-10-7-security-fixes-patch-status/">OpenSSH 10.7: Security Fixes, Breaking Changes, Patch Status</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#security`, `#open-source`, `#post-quantum`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系，同时对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 这是中国首部人工智能法草案，目前处于初次审议阶段，尚未通过或生效。草案以统筹发展和安全为原则，在规范治理的同时为行业应用保留制度空间。

**「影响」** 若草案按现有框架通过，在中国开发或部署人工智能的企业将面临覆盖全生命周期的安全风险防治要求、分级分类治理机制以及相应的法律责任，需要据此调整合规安排。

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#policy`, `#risk management`

---

<a id="item-tech-news-5"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被披露存在一个严重漏洞（评分 9.8，以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号）：当 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。受影响版本为 1.2.0 至 1.2.31，目前没有修复版本，概念验证代码已公开。研究人员在实验室复现了该问题，并确认三种配置可阻止攻击；目前尚无已确认的实际攻击。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞的触发条件与 nginx 和 PHP-FPM 的请求处理方式有关：当 nginx 未先确认请求的文件是否存在，就把请求交给 PHP-FPM 时，攻击者可绕过登录创建永久管理员账户。公告以 GHSA-qpc4-4j9q-wc9g 跟踪，目前尚无 CVE 编号和修复版本，概念验证代码已公开。

**「影响与缓解」** 使用受影响版本且采用上述 nginx/PHP-FPM 配置的 Cacti 部署面临未授权管理员账户被创建的风险，管理员应限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-6"></a>
### [CCC 演讲披露 Starlink 用户终端漏洞与加固](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

CCC 大会的一场演讲记录了针对 Starlink 用户终端的安全研究，涉及一个 TFTP 守护进程漏洞。据演讲内容，SpaceX 在收到报告当天修复了该漏洞，随后对终端软件栈进行了加固，包括 PAC、MDWE 和 seccomp。该材料是会议演讲录像，而非新的研究论文，所提供的内容主要是元数据和评论。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 据外部报道，维也纳工业大学的研究人员于 2026 年 3 月向 SpaceX 报告了 Starlink 终端漏洞，SpaceX 当天发布修复，并在 12 月 27 日的混沌通信大会上公开演示。该漏洞被描述为无需物理接触即可远程执行代码的完整利用链。

**「影响」** 对嵌入式与 IoT 安全从业者而言，该案例展示了终端固件漏洞从报告到修复的快速响应，以及通过 PAC、MDWE 和 seccomp 等机制进行纵深加固的具体做法。

**「社区讨论」** 有评论者称 SpaceX 当天完成修复、支付了 10 万美元，并邀请两名学生前往雷德蒙德协助加固其余软件栈，认为这远快于多数 IoT 和路由器厂商的响应；另有评论者质疑为何向 SpaceX 而非乌克兰方面报告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/spacex-patches-starlink-terminal-exploit-months-before-public-demo">SpaceX Patches Starlink Terminal Exploit Months ... - KuCoin</a></li>
<li><a href="https://cryptonews.net/news/security/33958068/">SpaceX patched Starlink terminal exploit months before ...</a></li>
<li><a href="https://www.notebookcheck.net/Starlink-dish-hacked-by-two-students-over-a-network-cable.1490375.0.html">Starlink dish hacked by two students over a network cable</a></li>

</ul>
</details>

**标签**: `#security`, `#embedded systems`, `#Starlink`, `#vulnerability disclosure`, `#IoT`

---

<a id="item-tech-news-7"></a>
### [莫里斯蠕虫原始源码在 38 年后被找回并公开](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一项档案调查称，1988 年莫里斯蠕虫（Morris Worm）的原始源代码在 38 年后被追踪找回，并已公开发布。调查者表示，他先梳理了 1988 年原始报告与论文中涉及的 30 多名相关人员并逐一联系，最终找到了源码。公开的源码存档位于 Internet Archive（archive.org/details/morris\_worm\_source\_code\_release）。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫（Morris Worm）是 1988 年 11 月 2 日出现的自复制程序，影响了运行 4.2 和 4.3 版 Berkeley UNIX 的 VAX 计算机与 SUN-3 工作站。此次调查追溯的是该蠕虫的原始源代码，而非后来通过反编译得到的版本。

**「社区讨论」** 有评论者指出，调查者联系了 30 多名相关人员，却 conspicuously 没有联系蠕虫作者 Robert T. Morris，并质疑是否曾尝试联系他；也有人追问是否向任何“三字母机构”提交过 FOIA 申请。另有评论者质疑调查者为何称自己“无权透露”档案来源，以及究竟是谁保存了这些档案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**标签**: `#security`, `#malware`, `#computer-history`, `#source-code`, `#archival-research`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 MAGI-2：MoE 扩散模型推理优化](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是一个 482B 参数的扩散 Transformer，可同时生成视频与立体声音频，其 36 个 MoE 层包含 463.86B 路由专家参数，单次前向仍激活约 26.72B 参数。vLLM-Omni 团队在八张 B300 上以同一段十秒咖啡馆提示词，评估了路由专家精度、注意力稀疏化、层驻留与卸载等配置对显存、延迟和输出质量的影响。

**「方案」** MAGI-2 将视频与音频 token 打包进同一序列，由 40 层 Transformer 在 16 步去噪中联合更新；中间 36 层采用多头潜在 MoE，每个 token 由 16 个路由头各选 8 个专家，共激活 128 个专家。团队按路由头切分专家，配合八路 Ulysses，使每个 worker 本地完成两个头的专家选择与归约，两次 all-to-all 只交换每头 512 维的激活。将 FlashInfer 路由专家从 BF16 换为 NVFP4 后，峰值显存从 173.42 GiB 降至 89.41 GiB（降幅 48.4%），生成时间从 113.36 秒变为 111.58 秒，但 RGB 平均绝对误差从 1.44 升至 7.23，且每种配置只计时一次，作者不认为 1.78 秒的加速可复现。Sol-Attn 对视频块做稀疏注意力、对音频/文本/参考块保持稠密，在 93,795 token 的算子测试中于 RTX PRO 6000 和 RTX 5090 上分别取得 3.55× 和 3.31× 加速，但 B300 视频基准仍使用稠密注意力。卸载方面，H100 上八层驻留时每步流式传输 32 层（70.79 GiB），四秒片段配合 Sol-Attn 有 6.25% 的预取未按时完成，服务时间从 62.16 秒降至 39.81 秒；B200 上把驻留层从 8 增至 22 使每步传输减少 43.6%，但 40 层耗时仅少 16.9 ms，初始拷贝却多出 608.7 ms。B300 离线端到端测试中，八卡优化版将三次中位数的均值从 131.12 秒降至 120.57 秒，四卡从 306.87 秒降至 246.03 秒，但作者指出解码布局与权重放置随卡数变化，因此不能把加速单独归因于 GPU 数量翻倍。

**「启示」** 作者的核心结论是：对 MAGI-2 这类超大 MoE 扩散模型，按路由头切分专家、量化路由专家并选择性稀疏化视频注意力，可以在可接受的输出误差内显著降低显存与传输开销；但延迟收益高度依赖序列长度、驻留层数与硬件，且多数结论来自单次运行或算子级测试，尚不足以推广为通用性能保证。

**标签**: `#MoE inference`, `#diffusion models`, `#quantization`, `#GPU memory optimization`, `#vLLM`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在强化学习训练中，rollout 生成与策略更新需要并行推进，但随着模型和推理集群扩大，单 worker 调度、每次策略更新后的全量权重同步，以及训练与推理之间的概率不一致，都会成为端到端效率与可靠性的瓶颈。vime v0.4.0 针对这些问题，在 vLLM 集成、异步 rollout、权重同步、在线投机解码和一致性诊断上做了系统改进，并扩展到更多硬件平台。

**「方案」** 在分布式全异步 rollout 方面，vime 将请求调度、打分和样本过滤分散到多个 Ray 节点，由全局调度器从各节点收集的样本组动态组装训练批次，使调度能力随集群扩展；配合 PipelineRL 在权重同步时暂停解码并保留请求状态与 KV cache，避免长序列前缀重算。作者在 2×16 NPU 上运行 GRPO（全局 batch 256、响应上限 16K token），Qwen3.5-35B-A3B 的平均响应约 14.6K token，单步 rollout 时间从 451.65 s 降至 383.24 s（−15.15%），端到端吞吐从 5,576 提升到 6,648 effective response tokens/s（+19.22%）。权重更新方面，vime 接入 vLLM 原生 Weight Transfer 框架，用 HTTP API 协调暂停/恢复、参数元数据和版本，底层传输引擎负责张量搬运；在分离部署中，Megatron worker 在首次同步时保存本地权重分片快照，后续逐位比较并只发送变化值及其索引，rollout 引擎原地应用。Qwen3-30B-A3B 上，Sparse NCCL 将每次更新的平均载荷从 56.87 GiB 降到 0.38 GiB（−99.33%，含索引），在两种方法都关闭打包的条件下，平均同步时间从 31.63 s 降到 12.58 s（−60.2%），测量覆盖首次同步后的三次更新；作者还验证了稀疏同步与同一步全量 checkpoint 产生完全相同的 token 序列、逐 token 对数概率和结束原因，但当前使用未打包传输，打包多个稀疏更新可能进一步降低通信开销。在线投机解码支持在 CUDA 和 Ascend NPU 上在线训练 DSpark 与 EAGLE3 draft 模型，draft 复用 Actor 计算资源，在 Actor 旧对数概率阶段收集的中间特征上用自己的优化器训练，并在发布步将更新后的 draft 权重直接发送给运行中的 vLLM 引擎。Qwen3-30B-A3B 在 8×GPU 上跑 30 轮 GRPO（k=3）时，标准解码的平均 rollout 时间为 93.1 s（总步长 178.3 s），DSpark 降至 46.0 s（2.02×）、EAGLE3 降至 51.0 s（1.83×），端到端步长分别降至 147.0 s（1.21×）和 157.8 s（1.13×）；聚合服务吞吐从 3,952 tokens/s 提升到 DSpark 的 8,221 tokens/s（2.08×）和 EAGLE3 的 7,348 tokens/s（1.86×）。30 轮中 DSpark 的平均接受长度和接受率分别为 3.00 与 66.6%，高于 EAGLE3 的 2.59 与 53.1%；在 Qwen3-4B、4×NPU 的冻结 draft 对照中，在线更新使 EAGLE3 的接受长度和接受率相对冻结模型的优势从首五轮的 0.11 token 和 3.7 个百分点扩大到末五轮的 0.25 token 和 8.3 个百分点。可靠性方面，Weight Checker 在首次同步前记录引擎侧逐参数校验和并将目标权重清零，同步后重新计算比对，测试中定位了不匹配参数并阻止引擎用错误权重生成样本；Trace Replay 固定记录的输入输出序列，在相同前缀下比较对数概率以定位首次分歧，流式与非流式回放均复现了原始逐 token 对数概率；Score Centering 利用 rollout 记录的候选 token 概率减少策略梯度漂移，并与 TIS 配合。此外，vime 支持请求级中止与恢复、故障 rollout 引擎隔离重启，以及同 Ray 集群恢复时复用已保存样本和分数、回滚 checkpoint 时恢复数据游标并丢弃后续结果。硬件层面，更新后的 Accelerator 接口让各后端处理设备管理、资源调度和通信，统一覆盖 NVIDIA CUDA、Ascend NPU 和 AMD ROCm；Ascend NPU 获得原生支持，覆盖 dense、MoE 和多模态模型及 colocated/分离式训练，ROCm 则新增专用 CI 和 ROCm 7.15 镜像构建配方，并修复了 colocated 部署中的进程间通信与 NIXL 加载问题。

**「启示」** vime v0.4.0 的核心结论是：把异步 rollout 调度、稀疏增量权重同步、在线投机解码和可复现的一致性诊断组合起来，可以在多硬件平台上同时提升 RL 训练速度与可靠性；作者也指出，稀疏同步的打包传输、更广泛的 MoE 路由与采样掩码回放等仍是后续优化方向。

**标签**: `#reinforcement-learning`, `#distributed-training`, `#speculative-decoding`, `#weight-synchronization`, `#vllm`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 热潮、伊朗战争与美联储转向](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC 的六张图表回顾显示，2026 年标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的收盘纪录，随后在 11 月回调；美联储在 9 月和 12 月两次加息，将基准利率上调至 4.00%至 4.25%区间。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 伊朗战争于 2 月底爆发，霍尔木兹海峡航运量到 12 月 20 日下降近 96%，美国汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元，圣诞前夜回落至 3.35 美元，仍比一年前高 50 美分。

**「影响」** 美联储在凯文·沃什 5 月接任主席后转向紧缩，并成立生产率与就业工作组评估 AI 的经济影响，投资者将关注 AI 带来的生产率提升能否在不推高通胀的情况下支撑增长。

**标签**: `#US equities`, `#AI investment`, `#oil and energy`, `#Federal Reserve`, `#Nvidia`

---