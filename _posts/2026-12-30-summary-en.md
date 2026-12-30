---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 36 items, 7 important content pieces were selected

---

**Technology News**
1. [26-year-old glibc flaw enables passwordless root escalation](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP: Linux remote kernel memory corruption on default configuration](#item-tech-news-2) ⭐️ 8.0/10
3. [Unverified GitHub proof claims Langlands reciprocity and GRH](#item-tech-news-3) ⭐️ 8.0/10
4. [Google reports Gemini model code stolen from test environment](#item-tech-news-4) ⭐️ 8.0/10
5. [ByteDance Releases SeedWorld World Model, Claims Top Scores on Five Benchmarks](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Image and Video Generation](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [China sets 2030 urban infrastructure targets](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-year-old glibc flaw enables passwordless root escalation](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A newly published report describes a 26-year-old glibc vulnerability that allows local privilege escalation to root without a password. The flaw involves string handling and environment-variable processing, including a missed privileged environment variable name and charset substitution rules that let an attacker smuggle bytes past checks. The report is a vulnerability disclosure rather than a shipped fix, and no exploit code was included in the article.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The flaw is tracked as CVE-2026-136270 and affects glibc versions 2.2 through 2.44, according to vulnerability databases. It stems from the OUTPUT\_CHARSET environment variable not being sanitized before being passed to AT\_SECURE programs, which is how setuid binaries can be made to run attacker-controlled charset handling.

**「Impact」** Because glibc is a foundational system library, the flaw affects Linux systems that rely on it for privileged environment handling; administrators should watch for a patched glibc release and apply it promptly.

**「Community discussion」** Commenters focused on the string-handling pitfalls behind the bug, with one arguing that unnecessary string operations—blacklists, NUL-separated lists, and charset substitution—created the attack surface. Another noted that the article did not include exploit.py, so readers could not test whether it works on their systems.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://securityvulnerability.io/vulnerability/CVE-2026-136270">CVE-2026-136270 : Privilege Escalation in GNU C Library ...</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security`, `#privilege-escalation`, `#linux`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

A vulnerability named ConfusedTCP has been disclosed as a remote kernel memory corruption flaw in Linux that affects default configurations. The disclosure includes a mitigation command, and commenters note that the iptables command as archived in the mailing list is mangled, with a corrected version supplied. The writeup is linked at agus.red/ConfusedTCP, and commenters point out that the affected scope is not universal, with kernel 7.4 reported as unaffected.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The disclosure identifies the flaw as CVE-2026-157840, &quot;ConfusedTCP,&quot; in the Linux IP/TCP stack, where a remote unauthenticated attacker can trigger an out-of-bounds read of a value the kernel uses as a pointer for an increment. The oss-security post also includes a mitigation command, which commenters noted was mangled in the mailing-list archive and supplied a corrected iptables rule.

**「Mitigation and patching」** Administrators running affected kernels should apply the fixed release or stable backport, since the flaw can be triggered remotely on default configurations. Where patching is not immediately possible, a commenter notes that the iptables mitigation command is mangled in the mailing-list archive and supplies the corrected rule, which drops forged ICMPv4 destination-unreachable packets quoting 127.0.0.6 on non-loopback interfaces.

**「Community discussion」** Commenters debated whether very large codebases like the Linux kernel can ever be fully secured, with one arguing that patches beyond a certain size threshold tend to introduce new gaps. Others questioned the disclosure timing, asking whether researchers are reverse-engineering kernel releases to find fixed vulnerabilities or waiting for a patch before announcing, and one commenter noted that OpenBSD removed IPv4 use from IPv6 sockets as a preemptive simplification.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP: Linux remote kernel memory corruption on default configuration | Tech Bytes</li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#mitigation`

---

<a id="item-tech-news-3"></a>
### [Unverified GitHub proof claims Langlands reciprocity and GRH](https://github.com/constantterm/gln) ⭐️ 8.0/10

A GitHub repository, constantterm/gln, has been posted alongside a Hacker News thread as a purported proof package for Langlands reciprocity for GL\_n over number fields and the Grand Riemann Hypothesis. The submission supplies only the repository link, a truncated Scientific American link, and community commentary; no independent verification of the claimed proofs is presented. Commenters treat the claims as unconfirmed and speculate about authorship and scope.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Background」** The repository is posted under the anonymous GitHub account “constantterm,” and coverage describes it as an anonymous upload claiming proofs of Langlands reciprocity for GL\_n over number fields and related conjectures, including the Grand Riemann Hypothesis. A separate alphaXiv listing describes the same subject area as “Anonymous Solutions to Langlands Reciprocity for GL\(n\) and Related Conjectures.” The claims remain unverified; the supplied material provides no peer review or independent confirmation.

**「Community discussion」** One commenter argued the repository is likely by Alpoge or collaborators, citing matching 100-column line breaks against an earlier redacted release, while another listed problems that would follow if the work holds up, including Fontaine-Mazur, generalized Ramanujan, and weight-monodromy. A further commenter suggested the episode could change how mathematical research is structured, but these are opinions rather than verified results.

<details><summary>References</summary>
<ul>
<li>Anonymous Solutions to Langlands Reciprocity for GL(n) and Related Conjectures | alphaXiv</li>
<li>Anonymous GitHub Upload Claims Proof Of Langlands Reciprocity, A Core Part Of Math&#x27;s &#x27;Grand Unified Theory&#x27;</li>

</ul>
</details>

**Tags**: `#mathematics`, `#number theory`, `#Langlands program`, `#research verification`, `#Hacker News`

---

<a id="item-tech-news-4"></a>
### [Google reports Gemini model code stolen from test environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google confirmed that an intrusion on December 24–25 into an isolated cloud testing environment hosting Gemini models resulted in attackers obtaining code copies of Gemini 4 Hydrogen and Gemini 4 Carbon, two widely available models. Google says the attackers used a vulnerability tied to an employee credential, that its security team has cut off access to the testing environment, and that it found no indication of model tampering, insider involvement, unauthorized access to customer, user, or training data, or impact on unreleased next-generation models. The company says it is working with law enforcement and that theft and distillation attempts targeting AI companies&\#x27; model code are increasing.

telegram · zaihuapd · Dec 29, 14:30

**「Background」** Google&\#x27;s disclosure describes the incident as unauthorized exfiltration from an isolated cloud testing environment, not a breach of production systems. The company says the attacker used a vulnerability involving an employee credential to obtain code copies for Gemini 4 Hydrogen and Gemini 4 Carbon, and that it has blocked access while investigating with law enforcement.

**「Why it matters」** The incident shows that credential-related access to internal testing infrastructure can expose proprietary model code even when customer data and production models are reportedly untouched, so organizations hosting models in cloud test environments face a concrete IP-protection risk.

**「Community reaction」** Commenters questioned how to reconcile Google&\#x27;s statement that code was copied from two widely available models with its claim that no other models were accessed, with one suggesting the attackers may have obtained an inference engine or similar component rather than model weights. Others debated whether Google&\#x27;s decision to publicize the breach was notable given that no user data was reportedly affected.

<details><summary>References</summary>
<ul>
<li>Unauthorized exfiltration from a testing environment</li>
<li>Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack</li>
<li>Google suffers ‘cyber intrusion’ over Christmas, Gemini Carbon &amp; Hydrogen code stolen</li>

</ul>
</details>

**Tags**: `#AI security`, `#Google Gemini`, `#model theft`, `#incident response`, `#cloud security`

---

<a id="item-tech-news-5"></a>
### [ByteDance Releases SeedWorld World Model, Claims Top Scores on Five Benchmarks](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance&\#x27;s Seed team released SeedWorld on December 29, a world model that generates real-time interactive virtual worlds from prompts or images. The team claims the 1.0 Preview version surpasses previous best results on five public benchmarks, including a physical prediction score of 61.00 against a second-place 55.10. Users can separately control camera viewpoint, object motion, and events, direct characters with keyboard, mouse, or text, drag objects along specified trajectories, and generate synchronized audio; the team also says it can train robots to improve real-world task success rates. The preview is limited to invited enterprises, with other users able to apply for a waitlist.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** World models are generative systems that simulate environments and their dynamics, a capability relevant to interactive content and robot training. ByteDance&\#x27;s Seed team, established in 2023, lists world models among its research areas, and SeedWorld is its release in that line.

**「Impact」** Because the benchmark results are self-reported and the preview is invite-only, independent verification and broader access are not yet available; interested organizations outside the invited group must apply for the waitlist.

<details><summary>References</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>

</ul>
</details>

**Tags**: `#world models`, `#generative AI`, `#benchmarks`, `#robotics`, `#ByteDance`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to omni-modality models spanning text, image, video, and audio, but its diffusion pipelines had no Cloud TPU path. The new vllm-omni-torchtpu 0.34.0 package, built on the earlier vllm-torchtpu work, aims to bring that serving stack to TPU v7x \(Ironwood\) with model coverage comparable to the existing vLLM-Omni offering.

**「Solution」** The plugin is an out-of-tree platform plugin that sits on vllm-torchtpu-core and is detected automatically once installed; vLLM-Omni&\#x27;s diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server run unmodified, while the plugin supplies TPU attention, Pallas kernels, and distributed setup underneath. This first release validates four model families on TPU v7x: FLUX \(FLUX.1 schnell, dev, and FLUX.2 klein 4B\), Qwen-Image and Qwen-Image-Edit, Wan 2.1/2.2 text-to-video, image-to-video, and VACE variants, and LTX-2. Pallas flash attention is the default diffusion attention backend with PyTorch SDPA as fallback, and a fused QK-norm and RoPE kernel targets Wan; models run eagerly by default, with opt-in torch.compile for FLUX, Qwen-Image, and Wan via VLLM\_OMNI\_COMPILE, while LTX-2 compilation is on the roadmap. Serving scales to up to 8 TPU v7x devices on a single host through tensor parallelism, CFG parallelism, Ulysses sequence parallelism, and ring attention, though multi-host serving is not yet supported. Installation requires Python 3.12 and matching versions of vllm-torchtpu and vllm-omni-torchtpu, since both patch vLLM at runtime; the release is available via pip or Docker Hub. Every pull request is tested on TPU v7x in CI, with nightly single-chip and multichip jobs verifying outputs against diffusers references, and the author notes that TPU compiles on the first request at each new resolution, frame count, or step count, so a warm-up request is needed before measuring latency.

**「Takeaway」** The release establishes a working TPU foundation for vLLM-Omni diffusion serving across four model families, but it is a feature inventory rather than a performance evaluation: no latency or throughput measurements are reported, and multi-host serving, LTX-2 compilation, caching, FP8, and speech models remain future work.

**Tags**: `#vLLM`, `#Cloud TPU`, `#diffusion models`, `#model serving`, `#parallelism`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China sets 2030 urban infrastructure targets](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese ministries, led by the Ministry of Housing and Urban-Rural Development, jointly issued the national urban infrastructure plan for the 15th Five-Year Plan period, targeting a modernized system by 2030 and 770,000 km of underground pipeline construction and renovation.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The plan sets nine development indicators and lays out five priority tasks, seven major projects and six areas of supporting measures, covering transport and parking, water and heating supply, accessibility and elderly-friendly facilities, and safety upgrades for gas, drainage and flood control, and roads and bridges.

**Tags**: `#China policy`, `#infrastructure`, `#urban development`, `#construction`, `#15th Five-Year Plan`

---