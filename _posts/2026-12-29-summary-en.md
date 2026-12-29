---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 35 items, 10 important content pieces were selected

---

**Technology News**
1. [Linux man-pages project reportedly unmaintained over funding](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy registry breach requires collection integrity checks](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 10.7 ships large fix set and begins classical crypto response](#item-tech-news-3) ⭐️ 8.0/10
4. [China&\#x27;s First AI Law Draft Submitted for Initial Review](#item-tech-news-4) ⭐️ 8.0/10
5. [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](#item-tech-news-5) ⭐️ 8.0/10
6. [CCC Talk Details Starlink Terminal Hack and SpaceX&\#x27;s Same-Day Fix](#item-tech-news-6) ⭐️ 7.0/10
7. [Morris Worm source code recovered and released after 38 years](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Day-0 MoE Diffusion Support](#item-tech-blog-1) ⭐️ 7.0/10
2. [vime v0.4.0: Faster, More Reliable RL Training](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [2026 Markets: AI Swings, Oil Shock and a Fed Pivot](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux man-pages project reportedly unmaintained over funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project is reportedly no longer maintained because of a lack of funding, according to a mailing-list post discussed on Hacker News. The project supplies the manual pages that serve as a core reference for Linux system calls and interfaces, so its unmaintained status affects anyone relying on that documentation. The item is based on a mailing-list post rather than a technical deep-dive, and no source content was available to confirm further details.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project documents Linux system calls and interfaces, and community comments note that Michael Kerrisk maintained it from 2004 to 2021 before handing it over. External reports identify Alejandro Colomar as the recent maintainer and say he suspended work on the project and the shadow project because sponsorship funding had fallen below sustainable levels.

**「Impact」** Users and developers who depend on man pages for authoritative descriptions of system calls and interfaces may need to look to other sources or contribute fixes themselves, since the project is reportedly no longer being maintained.

**「Community discussion」** Commenters debated the loss of the resource and the role of AI in documentation: one argued that documentation engineering roles have been hit hard by layoffs, while another reported that using an LLM for a large documentation project produced a mix of useful and poor material that needed more human guidance than the features it documented. Others recalled the project&\#x27;s long stewardship under Michael Kerrisk from 2004 to 2021 and described the handover and its successor&\#x27;s departure as a significant loss.

<details><summary>References</summary>
<ul>
<li><a href="https://technewsreel.com/software-and-development/linux-man-pages-maintenance-suspended-indefinitely-over-funding-shortfall">Linux man-pages maintenance suspended indefinitely over ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**Tags**: `#linux`, `#open-source`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy registry breach requires collection integrity checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy, the official registry for Ansible content, suffered a breach that requires users to verify the integrity of collections obtained since December 7. The guidance covers collections downloaded directly from Galaxy as well as those pulled through a mirror or cache. The supplied excerpt does not include the full technical postmortem, so the scope and root cause of the compromise remain unclear.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry from which Ansible users download collections and roles, making it a supply-chain dependency for infrastructure automation. Lava reports that the registry was compromised through an exploited zero-day on December 7, 2026, and that the intrusion was discovered on December 26; the registry is reported to be offline while the incident is investigated.

**「Impact」** Organizations that pulled collections from Galaxy, a mirror, or a cache since December 7 should check the integrity of what they installed, since a tampered collection could affect automation running on managed hosts.

**「Community discussion」** One commenter cross-posted a method for listing installed collections and roles with their versions, paths, sources, and dates to the Ansible forum, after an earlier version of the comment was lost. Another argued that package manager repositories are currently the highest-risk target, while a separate commenter said the incident prompted them to move self-hosted services behind a VPN.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#ansible`, `#open-source`, `#infrastructure-automation`, `#security-incident`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 ships large fix set and begins classical crypto response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 contains what the project calls an unprecedented number of bug fixes, including some with security impact; the release notes say more changes were committed in the 2.5 months since 10.6 than in all of 2025. The release also represents the project&\#x27;s initial response to growing uncertainty about classical cryptography, particularly finite-field and elliptic-curve cryptography in 256-bit prime fields, and it drops compression at this layer.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH 10.7 follows the 10.6 release, with the project reporting more changes committed in the 2.5 months between them than in all of 2025. The release notes describe 10.7 as OpenSSH&\#x27;s initial response to growing uncertainty about classical cryptography, particularly finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields.

**「Impact」** Administrators and developers should review the release&\#x27;s security fixes and compatibility changes before upgrading, since OpenSSH 10.7 includes security-impacting bugs and drops compression at this layer. The release also changes default key generation and adds a post-quantum signature type, so existing key and client configurations may need review.

**「Community discussion」** Commenters welcomed removing compression from this layer, with one arguing it had long violated separation of concerns and later acquired cryptographic implications. Others raised practical questions about ECDSA nonce reuse and entropy sources such as virtio-rng, and asked whether a minimal modern OpenSSH subset could be maintained to reduce attack surface.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>
<li><a href="https://computingforgeeks.com/openssh-10-7-security-fixes-patch-status/">OpenSSH 10.7: Security Fixes, Breaking Changes, Patch Status</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#security`, `#open-source`, `#post-quantum`

---

<a id="item-tech-news-4"></a>
### [China&\#x27;s First AI Law Draft Submitted for Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s first draft AI law, the Artificial Intelligence Law of the People&\#x27;s Republic of China \(Draft\), was submitted on December 28 for initial review by the 26th session of the 14th NPC Standing Committee. The draft contains 6 chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional room for sector-specific applications. It calls for a coordination mechanism, a full-lifecycle safety risk prevention system, tiered and classified governance, and a dynamically adaptive regulatory system, and it specifies legal liability for failing to meet safety obligations that cause safety risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** The submission is the first time a national-level AI law has reached the NPC Standing Committee for review, following earlier Chinese governance measures aimed at specific AI applications and services. The draft&\#x27;s stated approach is to balance development and security, with the full text still subject to legislative review.

**「Impact」** AI developers and deployers in China would face obligations tied to a full-lifecycle risk framework and tiered, classified governance, with legal liability for safety failures that cause risks or serious consequences. Because the text is only entering initial review, the specific obligations and their scope are not yet final.

**Tags**: `#AI regulation`, `#China`, `#AI governance`, `#policy`, `#risk management`

---

<a id="item-tech-news-5"></a>
### [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical \(CVSS 9.8\) flaw that lets an attacker create a permanent administrator account without logging in, when nginx passes requests to PHP-FPM without first checking whether the file exists. The advisory, tracked as GHSA-qpc4-4j9q-wc9g, has no CVE number and no fixed release yet, and proof-of-concept code is public. Researchers reproduced the issue in a lab and identified three configurations that block it; no exploitation has been confirmed.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** The flaw is tied to how nginx passes requests to PHP-FPM: when nginx forwards a request without first checking that the requested file exists, an unauthenticated attacker can create a permanent administrator account. The advisory, tracked as GHSA-qpc4-4j9q-wc9g, lists Cacti 1.2.0 through 1.2.31 as affected and assigns a CVSS score of 9.8; no CVE number or fixed release is available yet.

**「Impact and mitigations」** Administrators running affected versions should restrict access to the Cacti interface, add a file-existence check to the PHP location block, or set cgi.fix\_pathinfo=0, and should review existing accounts and SNMP strings for signs of tampering.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-6"></a>
### [CCC Talk Details Starlink Terminal Hack and SpaceX&\#x27;s Same-Day Fix](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A Chaos Computer Club talk documents security research on the Starlink user terminal, including a reported vulnerability in a TFTP daemon that SpaceX fixed on the same calendar day the researchers submitted their report. The talk also covers subsequent hardening of the terminal&\#x27;s software stack using PAC, MDWE, and seccomp. The supplied material is largely event metadata and comments, so the technical specifics come from the talk&\#x27;s description rather than an independent write-up.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The talk documents a full-chain exploit of a Starlink user terminal that, according to external coverage, required only a direct network connection and no physical disassembly. The researchers reported the flaw to SpaceX in March 2026, and the company shipped a fix the same day, months before the December 2026 public demo.

**「Impact」** For embedded and IoT security practitioners, the case illustrates a disclosure path in which a vendor patches a widely deployed device within hours and then applies memory-protection and syscall-filtering mitigations to the broader stack.

**「Community Discussion」** Commenters praised the speed of SpaceX&\#x27;s response, with one noting the same-day TFTP daemon fix at roughly 34:30 in the recording and another saying the company paid $100k and flew two students to Redmond to help harden the stack, contrasting this with typical IoT and router vendors. One commenter questioned why the researchers reported to SpaceX rather than to Ukrainian authorities, and another noted the recording link was hard to find on the event page.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/spacex-patches-starlink-terminal-exploit-months-before-public-demo">SpaceX Patches Starlink Terminal Exploit Months ... - KuCoin</a></li>
<li><a href="https://cryptonews.net/news/security/33958068/">SpaceX patched Starlink terminal exploit months before ...</a></li>
<li><a href="https://www.notebookcheck.net/Starlink-dish-hacked-by-two-students-over-a-network-cable.1490375.0.html">Starlink dish hacked by two students over a network cable</a></li>

</ul>
</details>

**Tags**: `#security`, `#embedded systems`, `#Starlink`, `#vulnerability disclosure`, `#IoT`

---

<a id="item-tech-news-7"></a>
### [Morris Worm source code recovered and released after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

An archival investigation published by Stratosphere IPS describes how the original source code of the 1988 Morris Worm was tracked down and released after 38 years. The author reports contacting more than 30 people involved in analyzing the worm, and a commenter links to the released code on the Internet Archive. The account is retrospective rather than a new security development, and the source material available here does not detail the recovery method or the conditions of release.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm was a self-replicating program released on November 2, 1988, that affected VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX. The archival investigation describes tracking down and publicly releasing its original source code 38 years later.

**「Community discussion」** Commenters pressed on gaps in the research, asking whether the author contacted Robert Morris, who is named for the worm, and whether a FOIA request was made to any U.S. agencies. One commenter also questioned who held the archives the code came from and why the author said he was not authorized to identify them, while another criticized the article as AI-heavy.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#security`, `#malware`, `#computer-history`, `#source-code`, `#archival-research`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Day-0 MoE Diffusion Support](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is Sand.ai&\#x27;s 482B-parameter diffusion transformer that denoises video and stereo audio jointly, with 463.86B of those parameters in routed experts spread across 36 MoE layers. Serving it means fitting a model whose routed weights alone total 864 GiB in BF16, while keeping attention over up to 226,800 video tokens tractable.

**「Solution」** vLLM-Omni&\#x27;s day-zero support shards MAGI-2&\#x27;s multi-head latent MoE by routing head: each of 16 heads owns a bank of 256 experts and picks top-8 per token, so with eight-way Ulysses each worker holds two heads and all 512 of their experts, selecting and reducing locally. Activations are exchanged before expert selection and returned after reduction, keeping the all-to-all payload to one 512-element vector per head per token in each direction. On eight B300s, switching FlashInfer&\#x27;s routed experts from BF16 to NVFP4 cut peak GPU memory from 173.42 to 89.41 GiB \(48.4%\) while generation time moved only from 113.36 to 111.58 seconds; MXFP8 landed at 114.73 GiB. The author is candid that each configuration was timed once, so the 1.78-second difference is not a repeatable speedup, and that RGB error against native BF16 rose from 1.44 \(FlashInfer BF16\) to 2.37 \(MXFP8\) and 7.23 \(NVFP4\), with audio quality and lip sync unscored. Because quantization leaves attention untouched, the post also covers Sol-Attn, which summarizes blocks of 64 tokens and keeps any block containing audio, text or reference tokens dense; at 93,795 tokens it measured 3.55× and 3.31× speedups over dense FlashAttention-2 on RTX PRO 6000 and RTX 5090, though B300 video benchmarks used dense attention. Offload experiments on H100 and B200 show the tradeoff: with Sol-Attn, 6.25% of prefetches were still in flight at the wait on a four-second clip, yet server time fell from 62.16 to 39.81 seconds, while raising resident layers from 8 to 22 cut per-step traffic 43.6% but saved only 0.9% of the 40-layer pass. Optimized builds brought the mean of three ten-second medians from 131.12 to 120.57 seconds on eight B300s and from 306.87 to 246.03 seconds on four, with bit-identical outputs in the dense BF16 comparisons, though the author notes the GPU-count comparison does not isolate the effect of doubling GPUs.

**「Takeaway」** The author&\#x27;s conclusion is that MAGI-2&\#x27;s head-sharded MoE layout makes aggressive expert quantization and sparse attention practical on current GPUs, but the real gains come from matching precision, attention sparsity and offload to the hardware, and the reported numbers are single-run, hardware-specific measurements rather than general guarantees.

**Tags**: `#MoE inference`, `#diffusion models`, `#quantization`, `#GPU memory optimization`, `#vLLM`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Reinforcement learning training loops couple a policy trainer with rollout engines that must stay synchronized with the latest weights, and as models and clusters grow, request scheduling, weight synchronization, and train-rollout mismatches become bottlenecks. vime v0.4.0 addresses these by extending asynchronous rollout across nodes, reducing the data transferred after policy updates, and adding tools to diagnose divergence.

**「Solution」** Distributed fully async rollout spreads request scheduling, scoring, and filtering across Ray nodes while a global scheduler assembles training batches from completed sample groups; with PipelineRL retaining request state and KV cache across weight syncs, a 2×16 NPU GRPO run on Qwen3.5-35B-A3B cut rollout time per step by 15.15% and raised end-to-end throughput by 19.22% over a single-worker baseline. Weight updates now use vLLM&\#x27;s native Weight Transfer framework, and sparse delta synchronization compares each Megatron worker&\#x27;s shards bit for bit against a saved snapshot, sending only changed values and indices; on Qwen3-30B-A3B this reduced average payload per update by 99.33% \(56.87 GiB to 0.38 GiB\) and synchronization time by 60.2% \(31.63 s to 12.58 s\) across the three updates after the initial sync, with identical token sequences and log probabilities verified against a full checkpoint, though transfers remain unpacked. Online speculative decoding trains DSpark and EAGLE3 draft models on intermediate features during the Actor&\#x27;s old-logprob pass and publishes updated draft weights to running vLLM engines; on 8 GPUs with Qwen3-30B-A3B, DSpark at k=3 cut mean rollout time from 93.1 s to 46.0 s \(2.02×\) and full step time from 178.3 s to 147.0 s \(1.21×\), while a frozen-draft comparison on 4 NPUs showed the online EAGLE3 draft&\#x27;s acceptance advantage over the frozen model more than doubling as training progressed. For reliability, Weight Checker records per-parameter checksums and zeros target weights before the first sync to catch missed transfers, Trace Replay holds recorded sequences fixed to pinpoint the first probability divergence, and Score Centering reduces policy gradient drift; fault tolerance adds request-level abort and resumption, rollout engine recovery, and checkpoint rollback. Native Ascend NPU support and ROCm fixes extend the same workflow across CUDA, Ascend, and AMD hardware.

**「Takeaway」** The release shows that decoupling weight coordination from tensor transport, exploiting sparse policy deltas, and adapting draft models online can substantially speed up RL training loops while consistency tooling makes the resulting distributed system diagnosable.

**Tags**: `#reinforcement-learning`, `#distributed-training`, `#speculative-decoding`, `#weight-synchronization`, `#vllm`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 Markets: AI Swings, Oil Shock and a Fed Pivot](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC&\#x27;s year-in-review charts show the S&amp;P 500 rallying more than 20% from its March lows to a record close of 7,818.93 on Oct. 6 before a November correction, while the Federal Reserve raised its benchmark rate to a range of 4.00% to 4.25% after two hikes in September and December.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The year&\#x27;s swings also reflected an Iran war that began in late February and cut shipping traffic through the Strait of Hormuz by nearly 96% through Dec. 20, pushing U.S. gasoline to $3.98 a gallon by late March from $2.98 in late February, and a Fed leadership change to Kevin Warsh in May.

**「Impact」** Higher energy costs and tighter Fed policy fed through to households and borrowers, while AI-related stocks such as Nvidia, down 24% for the year through Dec. 24, and Oracle, down more than 38%, showed how quickly investor conviction in the AI trade could reverse.

**Tags**: `#US equities`, `#AI investment`, `#oil and energy`, `#Federal Reserve`, `#Nvidia`

---