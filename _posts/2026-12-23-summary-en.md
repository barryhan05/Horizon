---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 41 items, 10 important content pieces were selected

---

**Technology News**
1. [Samba patches CVSS 9.8 flaw exposing password hashes](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenWrt 25.12.7 patches 13-year-old uhttpd root execution flaw](#item-tech-news-2) ⭐️ 8.0/10
3. [Kansas Declares Emergency After AI-Linked Attack on Unemployment System](#item-tech-news-3) ⭐️ 8.0/10
4. [SGLang v1.0.1 adds model support and CUDA 13.4](#item-tech-news-4) ⭐️ 7.0/10
5. [Mistral Discovery pairs frontier AI with research institutions](#item-tech-news-5) ⭐️ 7.0/10
6. [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic&\#x27;s crypto-notes: research notes on verifiable lower bounds](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax partners with four Chinese EDA vendors; M4 completes million-gate design flow](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [U.S. Congress passes Death Bets Act banning prediction markets on death and war](#item-finance-news-1) ⭐️ 7.0/10
2. [S&amp;P cuts Nvidia&\#x27;s long-term credit rating to AA- with negative outlook](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Samba patches CVSS 9.8 flaw exposing password hashes](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a CVSS 9.8 vulnerability affecting all versions since 3.4.0. An unauthenticated attacker can read up to 8 KiB of server memory per request, potentially stealing password hashes and taking over a domain controller. Passwords exposed before patching remain valid afterward, so administrators who suspect compromise should change the affected passwords.

telegram · zaihuapd · Dec 22, 06:31

**「Background」** The flaw is reachable without authentication, which is why the advisory rates it critical and why the fix is being issued across three maintained release branches. Setting &quot;restrict anonymous = 2&quot; blocks only anonymous attacks and is not a substitute for updating.

**「Impact」** Administrators running Samba 3.4.0 or later should upgrade to one of the patched releases and rotate any credentials that may have been exposed, since leaked passwords continue to work after the update.

**Tags**: `#security`, `#vulnerability`, `#Samba`, `#CVE`, `#patch management`

---

<a id="item-tech-news-2"></a>
### [OpenWrt 25.12.7 patches 13-year-old uhttpd root execution flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt has released 25.12.7 to fix a CVSS 9.8 vulnerability in uhttpd that lets anyone who can reach the router&\#x27;s web interface execute commands as root without logging in. The project says the flawed code dates to 2013 and that every version shipping uhttpd-mod-ubus is affected. The default firewall blocks internet access to the service, so an attacker must already be on a network that can reach the web interface, and root execution has so far been demonstrated on only one build. The 24.10 branch is end-of-life and receives no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** The flaw is a heap corruption bug in the unauthenticated \`list\` method of uhttpd&\#x27;s ubus JSON-RPC endpoint \(\`/ubus\`\), which is provided by \`uhttpd-mod-ubus\` and used by LuCI. OpenWrt&\#x27;s release notes describe it as critical \(CVSS 9.8\) and say the fix was added to the main branch and the 25.12 branch.

**「Impact」** Administrators of affected routers should upgrade to 25.12.7 rather than rely on the default firewall, since the flaw requires no credentials once the web interface is reachable; users still on 24.10 have no patched release and must move to a supported branch.

<details><summary>References</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv">uhttpd : unauthenticated heap corruption in the ubus list method allows...</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#OpenWrt`, `#router firmware`, `#uhttpd`, `#patch release`

---

<a id="item-tech-news-3"></a>
### [Kansas Declares Emergency After AI-Linked Attack on Unemployment System](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 8.0/10

Kansas Governor Laura Kelly declared a disaster emergency on December 21 and signed an executive order temporarily extending unemployment benefit filing deadlines after an AI-related cyberattack forced the state&\#x27;s unemployment insurance system offline. The state labor department said Social Security numbers, bank account details, and other information of claimants who filed between July 1, 2018, and December 9, 2026, may have been exposed. The attack is described as contained, but no full restoration date has been set, and the executive order states that unemployment systems in more than 30 states have been affected by such attacks.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** Kansas Governor Laura Kelly issued Executive Order 26-08 on December 21, 2026, declaring a disaster emergency and waiving the two-week window for unemployment claimants to certify benefits while the Kansas Department of Labor&\#x27;s system remains offline. The order follows an AI-driven cyberattack that the state says has affected unemployment insurance systems in more than 30 states.

**「Impact」** Claimants whose data may have been exposed should watch for fraudulent activity involving their Social Security numbers and bank accounts, and the extended filing deadlines give affected filers more time while the system remains down.

<details><summary>References</summary>
<ul>
<li><a href="https://amg-news.com/america-under-cyberattack-kansas-disaster-ai-attacks-30-states/">BREAKING! AMERICA UNDER CYBERATTACK — Kansas Declares...</a></li>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States, Sends Kansas Into State Of...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI security`, `#government systems`, `#data breach`, `#incident response`

---

<a id="item-tech-news-4"></a>
### [SGLang v1.0.1 adds model support and CUDA 13.4](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 7.0/10

SGLang v1.0.1 is a release of the open-source LLM serving framework that adds support for a broad set of new LLM, VLM, rerank, diffusion, and VLA models, including Qwen4-35B-A3B, Mistral-Large-4, and NVIDIA Nemotron 3.5 variants. The release notes cite 2,256 PRs from 485 contributors and say SGLang now runs on PyTorch 2.15 for CUDA 13.4. The release also changes the Docker Hub layout so each platform has its own repository and nightly builds are separated from releases.

github · Fridge003 · Dec 22, 05:08

**「Background」** SGLang is an open-source framework for serving large language and multimodal models, and its releases bundle model integrations, inference optimizations, and packaging changes. The v1.0.1 notes describe a large release spanning speculative decoding, quantization, and hardware backends, but the supplied excerpt is a truncated changelog with limited technical detail.

**「Impact」** Users upgrading to v1.0.1 must install PyTorch 2.15 for CUDA 13.4 and pass the CUDA 13.4 extra index URL, and they must update Docker image references because platform images now live in separate repositories such as lmsysorg/sglang-rocm and lmsysorg/sglang-xpu. The release also adds options such as --training-free-loop and --quantization nvfp4\_online, which the notes say can change reasoning accuracy, memory use, and decode speed for supported models.

**Tags**: `#LLM serving`, `#open source`, `#model support`, `#inference infrastructure`, `#release`

---

<a id="item-tech-news-5"></a>
### [Mistral Discovery pairs frontier AI with research institutions](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral announced Mistral Discovery, a science-focused program that pairs its frontier AI models with research institutions and industry partners, including CNRS, INRIA, universities, CERN, ASML and Samsung. The announcement also introduced a compact &quot;nano&quot; model, which drew strong interest in the community discussion. The source provides no model specifications, benchmark results, availability details, or terms for the partnerships, so the program&\#x27;s concrete capabilities remain unverified.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**「Background」** Mistral Discovery is a new research team focused on advancing scientific discovery through open, sovereign, and frontier AI models, according to Mistral&\#x27;s announcement. The program pairs those models with research institutions and industry partners, while the compact Mistral 5 Nano model is an open-weight 95B-parameter mixture-of-experts model with 6.7B active parameters, jointly pretrained with NVIDIA through the Nemotron Coalition and post-trained by Mistral.

**「Impact」** Researchers at the named partner institutions may gain access to Mistral&\#x27;s models for scientific work, and Mistral says their hardest problems will feed back into its own research. Because the announcement gives no access terms, model versions, or timelines, organizations outside the named partners cannot yet determine whether or how they can participate.

**「Community discussion」** Commenters compared the program to OpenAI&\#x27;s Voyager initiative, with one arguing the main difference is public perception and trust rather than structure. Others reported testing the new nano model as an alternative to Qwen 3.8 Flash Next and praised its capability for its size, while framing Mistral as a useful option outside both US and Chinese AI camps.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Mistral`, `#open weights`, `#scientific research`, `#LLM`

---

<a id="item-tech-news-6"></a>
### [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon has announced a beta release that brings Linux to Apple Silicon machines spanning M1 through M6. The project is built on an Omarchy foundation, and the announcement is a beta rather than a claim of complete hardware support. Commenters report running the software on M1, M4, M5, and M6 hardware, with mixed experiences ranging from daily-driver use to issues that required patches.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Aurora Silicon is a project that builds installers for several Linux distributions and adapts the kernel and drivers so Apple Silicon Macs can use their display, speakers, and Wi-Fi; it is also developing Windows drivers for the hardware. The project has now moved from alpha builds to a public beta covering most Macs from M1 through M6, according to AppleInsider.

**「Community Discussion」** One commenter reported running the alphas for a couple of months on an M1 Air, M4 Air, and M5 Max MacBook Pro, saying everything worked, battery life was good, and deep sleep functioned, while noting M3 models are not yet great for gaming. Another reported 1–2 weeks on an M6 Mac Mini, describing it as not painless but improving quickly as display and GPU patches landed, and praised the project&\#x27;s Discord community. A third commenter said they would avoid anything based on Omarchy and wait for other forks with M5 support, while another argued that Asahi Linux&\#x27;s refusal to allow LLM-generated code has left it falling behind.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#ARM`, `#open source`, `#hardware support`

---

<a id="item-tech-news-7"></a>
### [Anthropic&\#x27;s crypto-notes: research notes on verifiable lower bounds](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic&\#x27;s crypto-notes repository collects research notes exploring verifiable lower bounds for cryptographic functions, including a theorem stating that for some c &gt; 0 and all large n, a public-key encryption scheme exists that takes n gates to use and more than n\(log n\)^c gates to break. The notes are research material rather than a breakthrough announcement, and the linked example is explicitly too weak for practical cryptography because of the log\(n\)^c gap between encrypting and breaking. Community members have built searchable indexes and summaries of the collection.

hackernews · madars · Dec 22, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51012335)

**「Background」** The repository is a collection of research notes rather than a single paper or released cryptographic scheme. As one commenter notes, the work explores verifiable lower bounds for cryptographic functions, motivated by the fact that current cryptography lacks verified lower bounds; the linked example is explicitly too weak for practical cryptography.

**「Community discussion」** One commenter said the repository&\#x27;s included index markdown is bare and used Gemini to build a searchable full-text index, while another shared summaries of 187 of the 221 notes. A third commenter asked whether Claude refuses to summarize the material.

**Tags**: `#cryptography`, `#AI research`, `#Anthropic`, `#formal verification`, `#open source`

---

<a id="item-tech-news-8"></a>
### [MiniMax partners with four Chinese EDA vendors; M4 completes million-gate design flow](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax announced strategic partnerships with four Chinese EDA companies: Huada Empyrean for chip-design agents, Primarius and Hongxin Weina for analog and digital chip design respectively, and Xpeedic for packaging exploration. MiniMax claims its M4 model invoked seven domestic EDA tools to take a million-gate accelerator from RTL to a 55 nm layout and pass FPGA validation, but the design has not been taped out or signed off. The announcement is a vendor claim without published technical detail.

telegram · zaihuapd · Dec 22, 10:15

**「Background」** MiniMax&\#x27;s announcement covers four Chinese EDA vendors: Huada Jiutian for chip-design agents, Empyrean and Hongxin Weina for analog and digital design, and Xpeedic for packaging. The company also said it had released a long-horizon analog-circuit benchmark and that M4 had completed a design flow in a domestic EDA environment, according to reports on the announcement.

**「Impact」** The claim is limited to FPGA validation and a 55 nm layout, so it does not establish that the flow is ready for production tape-out or foundry signoff; any evaluation of M4 for real chip projects would need those later stages.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261222A0AP4E00">MiniMax联手四家国产EDA企业 合作覆盖芯片设计等_腾讯新闻</a></li>
<li><a href="https://www.sohu.com/a/1118340594_121948415">MiniMax与四家EDA企业达成战略合作：芯片设计迈向智能化_国产_模拟_团...</a></li>
<li><a href="https://www.jiemian.com/article/15475015.html">MiniMax 与四家国产 EDA 企业达成战略合作，加速推进芯片设计智能化</a></li>

</ul>
</details>

**Tags**: `#AI for EDA`, `#chip design`, `#LLM agents`, `#China semiconductor`, `#MiniMax`

---

## Financial News

<a id="item-finance-news-1"></a>
### [U.S. Congress passes Death Bets Act banning prediction markets on death and war](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

The U.S. Congress passed the Death Bets Act on December 21, barring CFTC-regulated prediction markets such as Kalshi and Polymarket from offering contracts on death, terrorism, assassination, war, and U.S. military actions.

telegram · zaihuapd · Dec 22, 10:32

**「Background」** The U.S. Commodity Futures Trading Commission \(CFTC\) already had the authority to halt prediction-market contracts it deemed contrary to the public interest, and the new law replaces that case-by-case discretion with a direct ban on contracts tied to terrorism, assassination, war, and U.S. military actions.

**「Who is affected」** Platforms such as Kalshi and Polymarket that are regulated by the CFTC would have to stop offering contracts on death, terrorism, assassination, war and U.S. military actions, removing those markets from their product lineups.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c6y88941pj2vo">US passes bill to ban prediction market bets on death and war</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#regulation`, `#CFTC`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-2"></a>
### [S&amp;P cuts Nvidia&\#x27;s long-term credit rating to AA- with negative outlook](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

S&amp;P Global Ratings downgraded Nvidia&\#x27;s long-term issuer credit rating by one notch from AA to AA- on December 22, assigning a negative outlook, citing material weaknesses in internal controls, insufficient executive oversight and ongoing investigations. S&amp;P said Nvidia&\#x27;s business and financial fundamentals remain strong, but potential export-control violations and related investigations pose downside credit risk.

telegram · zaihuapd · Dec 23, 01:43

**「Background」** A negative outlook signals that S&amp;P could lower the rating again if the investigations show serious damage to Nvidia&\#x27;s reputation or business prospects. Nvidia&\#x27;s shares closed down 4.6% that day.

**Tags**: `#Nvidia`, `#credit rating`, `#S&amp;P Global Ratings`, `#corporate governance`, `#export controls`

---