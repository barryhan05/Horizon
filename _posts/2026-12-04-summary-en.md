---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 48 items, 22 important content pieces were selected

---

**Technology News**
1. [Cloudflare plans full post-quantum cryptography by 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Prelude 9B Releases Fully Open European LLM Under Apache 2.0](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome plans to stop trusting ECDSA P-256 CA keys](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen Team Open-Sources Qwen4-35B-A3B Multimodal MoE Model](#item-tech-news-4) ⭐️ 8.0/10
5. [Chrome to stop trusting ECDSA P-256 CA certificates from March 15, 2027](#item-tech-news-5) ⭐️ 8.0/10
6. [Tailscale v1.106 adds post-quantum key exchange to WireGuard tunnels](#item-tech-news-6) ⭐️ 7.0/10
7. [Noema Essay Warns of &\#x27;Intellectual Debt&\#x27; From Generative AI](#item-tech-news-7) ⭐️ 7.0/10
8. [Claimed 748B DeepSeek-v4.1-Flash run on one RTX 4090 relies on massive RAM](#item-tech-news-8) ⭐️ 7.0/10
9. [MiniMax Releases M4 Open-Weight Multimodal MoE Model](#item-tech-news-9) ⭐️ 7.0/10
10. [Engineer builds 300k-LOC physics engine solo with coding agents](#item-tech-news-10) ⭐️ 7.0/10
11. [Superlogical&\#x27;s Rex terminal agent orchestrator opens to all](#item-tech-news-11) ⭐️ 7.0/10
12. [Analysis asks how far open-weight AI models lag closed ones](#item-tech-news-12) ⭐️ 7.0/10
13. [Ethereum quantum-emergency hard-fork proposal draws debate](#item-tech-news-13) ⭐️ 7.0/10
14. [Qwen4-35B-A3B open-weight MoE model draws local-inference interest](#item-tech-news-14) ⭐️ 7.0/10
15. [SemiAnalysis: Trainium3 Beats GB300 on Performance per Dollar](#item-tech-news-15) ⭐️ 7.0/10
16. [MiniMax M4: 2.74T-parameter multimodal MoE with 1M-token context](#item-tech-news-16) ⭐️ 7.0/10
17. [Google pushes Gemini 4 Neon to Search AI Mode subscribers](#item-tech-news-17) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM Day-0 Support for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 7.0/10
2. [AI Mathematics Reasons in Natural Language, Not Brute Force](#item-tech-blog-2) ⭐️ 6.0/10

**Financial News**
1. [Crypto Firms Lend Trump Media $450 Million to Help Repay Debt](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC Proposes Rules on Prediction Market Incentives and Marketing](#item-finance-news-2) ⭐️ 7.0/10
3. [特朗普签署法案放宽美国电力设施监管](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cloudflare plans full post-quantum cryptography by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced a plan to become fully post-quantum by 2027, according to its Project Quantum Leap blog post. The announcement is a forward-looking commitment rather than a shipped capability, and the supplied material does not detail which algorithms, protocols, or services will be covered or how completion will be verified. The post drew a large Hacker News discussion \(866 points, 429 comments\) that questioned migration urgency and algorithm maturity.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Cloudflare had previously targeted 2029 for full post-quantum migration; the December 3, 2026 announcement moves that deadline to 2027 under the name Project Quantum Leap. The company cites AI-accelerated research and the NSA–CISA–ONCD joint statement as reasons for pulling the date forward, and says 73 percent of browser connections to it are already post-quantum.

**「Migration implications」** Organizations that rely on Cloudflare for TLS termination will have their edge-facing key exchange and signatures transitioned to post-quantum algorithms on Cloudflare&\#x27;s schedule, so clients and origin servers that don&\#x27;t yet support the chosen schemes may need updates to avoid compatibility problems. The community discussion also points to a caveat worth tracking: Anthropic researchers reported in 2026 that they had found improved attacks weakening HAWK, a post-quantum signature scheme, which underscores that algorithm choices and agility matter during migration.

**「Community discussion」** Commenters debated the framing rather than the timeline: one asked why post-quantum systems, designed against Shor&\#x27;s algorithm, would resist AI-driven cryptanalysis, while another cited Anthropic research suggesting some post-quantum algorithms are weaker than previously thought. Others argued the effort should not become a marketing point and that non-Cloudflare users need independent migration paths to keep decentralization compatible with security; one commenter linked a critical post on cryptography standardization, and another relayed a Cloudflare CEO claim that anything using RSA or elliptic-curve cryptography should be considered compromised.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>
<li><a href="https://www.reuters.com/technology/anthropic-plans-announcement-around-security-post-quantum-encryption-sources-say-2026-11-30/">Anthropic says mathematical find raises questions about some ...</a></li>
<li><a href="https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/">Anthropic AI reveals major weakness in encryption that ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security infrastructure`, `#quantum computing`, `#open standards`

---

<a id="item-tech-news-2"></a>
### [Prelude 9B Releases Fully Open European LLM Under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B is a European LLM release that publishes the base model, pre-anneal and post-anneal checkpoints \(with instruct pending\), intermediate checkpoints, training data, training configuration and code, W&amp;B training logs, and evaluation results, all under Apache 2.0. A forthcoming 32B model is described as next, with a public progress page for monitoring its training. The release emphasizes full training observability rather than only final weights.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** Prelude 9B is OpenEuroLLM&\#x27;s first released model, described by the project as an experimental 9B multilingual dense base model published with intermediate checkpoints and training resources. A secondary report says it is a text-only dense model trained on 1,024 GPUs over 10 trillion tokens, with data, code, and logs under Apache 2.0. The release is positioned as fully open end to end, with the instruct variant still pending.

**「Impact」** Because the training data, data-prep code, configuration, and logs are released alongside checkpoints, researchers can reproduce or audit the training pipeline rather than only fine-tune a finished model. The Apache 2.0 license permits commercial and derivative use, though the instruct variant is still pending.

**「Community Discussion」** Commenters welcomed the release as a genuinely open model with public training observability, and one noted that the Leonardo and LUMI systems behind it are backed by the EuroHPC JU initiative driven by the European Commission. Others were more skeptical, with one arguing such initiatives tend to have limited impact and questioning whether access to European funding is a motive, while another said the signal of Europe catching up may matter more than the result and hoped vision models follow.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://www.startuphub.ai/ai-news/ai-research/2026/openeurollm-opens-its-first-model-prelude-9b">OpenEuroLLM opens its first model, Prelude 9B | StartupHub.ai</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model training transparency`, `#European AI`, `#Apache 2.0`, `#AI research`

---

<a id="item-tech-news-3"></a>
### [Chrome plans to stop trusting ECDSA P-256 CA keys](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

According to a quoted excerpt in the discussion, Chrome intends to stop trusting Certification Authority \(CA\) keys that use ECDSA P-256 \(secp256r1\) as of March 15, 2027. The supplied material contains only the post title, URL, and comments, so the announcement&\#x27;s full scope, exceptions, and enforcement details cannot be verified here. Commenters connect the move to speculation about a weakening of ECC and to browsers&\#x27; post-quantum transition plans, but those claims are unconfirmed in the available evidence.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** Chrome&\#x27;s announcement sets a March 15, 2027 deadline after which sites whose certificate chains pass through a CA key using ECDSA P-256 \(secp256r1\) will need a new certificate to remain trusted by default. P-256 is a NIST-standardized elliptic curve widely used in TLS certificate chains, so the change affects certificate authorities and site operators rather than only end users. The community discussion links the move to unverified speculation that ECC P-256 has been weakened, a claim the supplied material does not substantiate.

**「Impact」** Certificate authorities and site operators that issue or rely on ECDSA P-256 CA keys will need to plan for Chrome no longer trusting those keys after March 15, 2027, the date cited in the quoted announcement. The community discussion points to hybrid post-quantum key exchange as the likely replacement direction, with commenters noting browsers are converging on X25519MLKEM768 rather than the NSA-recommended SecP384r1MLKEM1024. Claims that P-256 is &quot;broken&quot; remain unverified speculation in the supplied material, so operators should treat the transition timeline as the concrete planning constraint rather than the security rationale.

**「Community discussion」** One commenter cites a Bruce Schneier post reporting, via an unnamed source, that ECC P-256 was &quot;broken,&quot; while noting the details are unknown and that cryptographers use a different definition of &quot;broken&quot;; another reads this as evidence of a material weakening of ECC. Others point to Mozilla&\#x27;s comparable post-quantum transition post and ask why browsers are converging on the hybrid X25519MLKEM768 rather than a P-384/MLKEM-1024 hybrid, and whether secp256k1 is affected or only the NIST-approved secp256r1.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://www.comss.ru/page.php?id=23235">Chrome с 15 марта 2027 года перестанет доверять...</a></li>

</ul>
</details>

**Tags**: `#TLS/HTTPS`, `#public key infrastructure`, `#elliptic curve cryptography`, `#post-quantum cryptography`, `#browser security`

---

<a id="item-tech-news-4"></a>
### [Qwen Team Open-Sources Qwen4-35B-A3B Multimodal MoE Model](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

On December 4, the Qwen team released the weights of Qwen4-35B-A3B on ModelScope and Hugging Face under the Apache 2.0 license, allowing free download, deployment, and commercial use. The native multimodal model uses a mixture-of-experts architecture with 35B total parameters, activates 3B parameters per inference, and is claimed to support a million-token context. The team also says a quantized version can run on a single GPU. These are vendor claims; the announcement includes no benchmarks, technical report, or independent verification.

telegram · zaihuapd · Dec 4, 02:50

**「Background」** Qwen4-35B-A3B is the open-weight release from the Qwen \(Tongyi Qianwen\) flagship series, published in December 2026, according to a model listing on QwenCloud. Third-party listings describe it as a native multimodal mixture-of-experts model with 35B total and 3B activated parameters and a 1M-token native context, and one listing claims it outperforms the dense Qwen3.8-27B while matching Qwen3.8-Flash-Next at roughly one-third the size; these are external descriptions, not benchmarks verified in the source item.

**「Impact」** Because the release is Apache 2.0, developers can deploy and commercialize the model without additional licensing terms, and the claimed 3B active parameters per inference plus a single-GPU quantized variant lower the hardware bar for local use. Practitioners should treat the million-token context and single-GPU claims as unverified until benchmarks or independent tests appear.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=Q33awtD7yh8">Qwen 4 - 35 B - A 3 B is open -weight under Apache 2 . 0 , ready... - YouTube</a></li>
<li><a href="https://ollama.com/library/qwen4:35b-a3b">qwen 4 : 35 b - a 3 b</a></li>
<li><a href="https://www.qwencloud.com/models/qwen4-35b-a3b?region=ap-southeast-1">Qwen 4 - 35 B - A 3 B - QwenCloud</a></li>

</ul>
</details>

**Tags**: `#open-source-models`, `#multimodal`, `#mixture-of-experts`, `#llm`, `#qwen`

---

<a id="item-tech-news-5"></a>
### [Chrome to stop trusting ECDSA P-256 CA certificates from March 15, 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome&\#x27;s security team said on December 3 that Chrome will stop trusting certificate authorities using ECDSA P-256 keys starting March 15, 2027; sites whose certificate chains anchor to such CAs must obtain new certificates or Chrome will show a full-screen warning page. On the same day, Mozilla said Firefox will change its key-share configuration because the U.S. National Security Agency recommended immediate migration to post-quantum cryptography, preferring P-384 over P-256 when a hybrid post-quantum option is unavailable. Both are announced policy changes rather than shipped behavior, and the source does not specify which CAs or sites are affected.

telegram · zaihuapd · Dec 4, 06:27

**「Background」** Chrome&\#x27;s move is part of a broader push toward post-quantum cryptography \(PQC\) across the web, which Google says it has been advancing for over a decade and is now accelerating. The trigger for the distrust is the CA key in the certificate chain, not the leaf certificate&\#x27;s key type. Mozilla&\#x27;s simultaneous Firefox change reflects the same migration pressure: when a hybrid post-quantum scheme is unavailable, Firefox will prefer P-384 over P-256.

**「Impact」** Site operators whose chains terminate at an ECDSA P-256 CA need to reissue certificates with a different key type before the March 2027 cutoff to avoid Chrome&\#x27;s interstitial warning; the source does not list affected CAs, so operators must check their own chains. Firefox users on connections lacking a hybrid post-quantum key exchange will see P-384 preferred over P-256 under the new configuration.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>

</ul>
</details>

**Tags**: `#TLS 证书`, `#后量子密码`, `#Chrome`, `#Firefox`, `#网络安全`

---

<a id="item-tech-news-6"></a>
### [Tailscale v1.106 adds post-quantum key exchange to WireGuard tunnels](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 introduces post-quantum key exchange for its WireGuard-based tunnels, aimed at protecting traffic against &quot;harvest now, decrypt later&quot; attacks. According to community discussion of the release, the change provides a quantum-resistant ephemeral key exchange rather than quantum resistance across all properties of WireGuard&\#x27;s Noise handshake; that exchange is described as theoretically MITM-vulnerable, though MITM falls outside the scope of HNDL attacks. The item is a vendor blog post, and no independent verification of the implementation was supplied.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** WireGuard&\#x27;s Noise IK handshake uses X25519 for key exchange, which is not post-quantum secure, so traffic recorded today could be decrypted later under a harvest-now-decrypt-later threat model. Tailscale&\#x27;s v1.106 change adds a quantum-resistant ephemeral key exchange on top of that existing handshake rather than replacing all of its security properties.

**「Impact」** Users can tunnel applications and infrastructure that are not themselves post-quantum ready through Tailscale and gain HNDL protection for traffic inside the tunnel, but data outside the tunnel and data at rest still require separate handling, as one commenter noted. Commenters also pointed to OpenZiti and NetBird as alternatives for those needing fully self-hostable or fully open-source options.

**「Community discussion」** Commenters focused on scope: tptacek said the release delivers a quantum-resistant ephemeral key exchange, not full quantum resistance for the Noise handshake, and that the theoretical MITM exposure is outside HNDL&\#x27;s threat model. gz5 argued the benefit extends beyond Tailscale itself, since it lets non-PQC-ready apps traverse non-PQC-ready infrastructure with HNDL protection inside the tunnel.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/amnezia-vpn/amnezia-client/issues/2853">Post - quantum key exchange for AmneziaWG (Rosenpass-style...)</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#networking`, `#security`

---

<a id="item-tech-news-7"></a>
### [Noema Essay Warns of &\#x27;Intellectual Debt&\#x27; From Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

A Noema essay argues that over-relying on generative AI to do our thinking accrues &quot;intellectual debt,&quot; a concept illustrated by a Hacker News discussion on delegating coding but not technical judgment. The piece is conceptual analysis rather than new technical results, and no source text was available beyond the analysis summary. Commenters debated where delegation is acceptable, with one drawing a line between delegating implementation and delegating technical decision-making.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Background」** The essay&\#x27;s framing draws on the long-running concern that offloading cognitive work carries hidden costs, a theme the Hacker News thread connects to writing as a way to discover what one thinks. Commenters also tie the debate to existing software-engineering practice, notably code review: one developer describes rejecting an AI-written pull request because the author could not explain the code and the team would have to maintain it.

**「Community Discussion」** One commenter argued it is acceptable to delegate coding but not technical decision-making, noting that even before LLMs, defining a feature could take weeks while implementation took days once the thinking was crisp. Another reported rejecting a first AI-written pull request because the author could not explain the code and its maintenance implications, while a separate commenter said agents had sped up CI/CD, monitoring, and debugging at their company and asked whether a period of &quot;technical dividends&quot; had arrived.

**Tags**: `#generative-ai`, `#software-engineering-practice`, `#ai-and-cognition`, `#code-review`, `#developer-productivity`

---

<a id="item-tech-news-8"></a>
### [Claimed 748B DeepSeek-v4.1-Flash run on one RTX 4090 relies on massive RAM](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A research post from Axel Labs claims an unmodified 748B DeepSeek-v4.1-Flash model runs on a single RTX 4090, with the work relying on heavy RAM offloading. The headline omits that the setup requires a very large memory pool; commenters estimate roughly $20k of RAM. The source is a vendor research post with no independent verification, and no measured throughput figures are provided in the supplied material.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「Background」** DeepSeek-V4.1-Flash is a Mixture-of-Experts model; its Hugging Face listing describes a 552B-parameter backbone with up to one-million-token context and native image and text input, while NVIDIA&\#x27;s NIM page cites 8B active parameters. The Axel Labs post instead names a 748B-parameter release, deepseek-ai/DeepSeek-V4.1-Flash-1017, and says all 52 files in the pinned manifest passed SHA-256 verification. The discrepancy between the 552B and 748B figures is not resolved in the supplied material.

**「Practical takeaway」** The result is a memory-offloading demonstration rather than a path to cheap local inference: anyone attempting to reproduce it should budget for a large RAM configuration, not just a consumer GPU. Commenters report that NVMe offloading, which would suit more typical hardware, remains the more practical target for optimization.

**「Community reaction」** Commenters pushed back on the framing, with one noting the run depends on &quot;~$20k worth of RAM&quot; and another asking for serious NVMe offloading work instead. Several shared their own setups: one reported 40 tok/s decode on a 32-core Epyc with 512GB DDR4 and four GPUs using a quantized model, while another reported 30 tok/s on a 6GB RTX 2060 with 64GB DDR4 running a smaller MoE model.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash">deepseek-ai/ DeepSeek - V 4 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748 B DeepSeek - V 4 . 1 - Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://build.nvidia.com/deepseek-ai/deepseek-v4.1-flash">deepseek - v 4 . 1 - flash Model by Deepseek-ai | NVIDIA NIM</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#memory offloading`, `#consumer GPU`, `#model optimization`, `#DeepSeek`

---

<a id="item-tech-news-9"></a>
### [MiniMax Releases M4 Open-Weight Multimodal MoE Model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax has published MiniMax-M4 as an open-weight, natively multimodal Mixture-of-Experts model. According to a blog quote relayed in the discussion, M4 is tuned for domestic Chinese chips including Huawei&\#x27;s 950DT and T-Head&\#x27;s Zhenwu M890 SuperNode, and at 100 output tokens per second on the 950DT it is claimed to deliver 3× the throughput of Kimi K3.1 on NVIDIA&\#x27;s GB300, despite the 950DT having 50% of the GB300&\#x27;s HBM capacity and 13% of its compute. These are vendor claims from MiniMax&\#x27;s blog rather than independently measured results, and the item provides no benchmark methodology or full specification details.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax-M4 is described in its technical report and blog as an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The release follows earlier MiniMax generations, which one commenter says were heavily tuned to benchmarks and did not hold up in real-world use. The vendor&\#x27;s blog also compares M4 throughput on Huawei&\#x27;s 950DT against NVIDIA&\#x27;s GB300, the serving claim that drives much of the discussion.

**「Impact」** If the serving claims hold, teams evaluating open-weight models would have a domestic-chip deployment path that trades raw compute and memory capacity for throughput, which matters for cost-sensitive inference. Commenters also report that M4 is accessible through OpenRouter, where the reasoning level defaults to Max unless specified, so users should set the level explicitly to control token use.

**「Community Discussion」** Commenters reacted strongly to the Huawei-chip efficiency claim, with one calling the cost efficiency &quot;insane&quot; relative to GB300. Another commenter cautioned that, in their anecdotal experience, MiniMax&\#x27;s M2 and M3 were heavily overfit to benchmarks and underperformed in real-world use, and advised proceeding with caution on M4.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#AI hardware`, `#model serving`

---

<a id="item-tech-news-10"></a>
### [Engineer builds 300k-LOC physics engine solo with coding agents](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

A mechanical and product-design engineer with 23 years of hardware experience says he left Big Tech in April to build a first-principles engineering physics engine solo using coding agents. In the architecture he describes, LLMs formulate symbolic residual equations R\(x\) = 0 while an independent deterministic solver handles the math and goal-seeking. Across 1,000+ sessions and roughly 300k lines of code, with a test suite about 75% the size of the product, he reports that newer frontier models made most of his five-month, 89-step stateless pipeline obsolete, allowing a refactor to 15 steps and the deletion of about 100k lines of code. These are the author&\#x27;s own first-hand claims, not independently verified results, and the model names he cites are not verifiable from the supplied text.

hackernews · James\_Stryker\_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**「Context」** Agentic coding tools let a model plan and execute multi-step changes across a codebase rather than complete single prompts. The author&\#x27;s account is notable because he is a hardware engineer on his first real software build, and he separates the LLM&\#x27;s role \(writing equations\) from the solver&\#x27;s role \(computing answers\), a boundary he offers to discuss.

**「Practical takeaway」** The reported 89-to-15 step refactor suggests that pipelines built around earlier model limits can become dead weight when models improve, so teams using agents may need to periodically re-test whether scaffolding still earns its place. The author also flags architectural drift across 1,000+ sessions as a concrete risk to manage.

**「Community reaction」** Commenters largely agreed with the mental-load warning: fathermarz described agentic work as an onslaught of hard trade-offs, and kstenerud said a year of this workflow is far more mentally demanding but also more rewarding. hologramofham pushed back on the idea that the original scaffolding was wasted, arguing it likely provided the context the agents needed, while binarymax noted that many less complex software jobs remain exposed.

**Tags**: `#agentic-coding`, `#LLM-tooling`, `#software-engineering`, `#AI-assisted-development`, `#engineering-simulation`

---

<a id="item-tech-news-11"></a>
### [Superlogical&\#x27;s Rex terminal agent orchestrator opens to all](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical&\#x27;s Rex, a terminal-based tool for running and orchestrating multiple AI agents, is now publicly available, according to the company&\#x27;s launch announcement. Co-founder mitchellh said in the Hacker News thread that Windows and Linux servers are at 1.0 public, while Android and Windows/Linux clients are noted separately in his FAQ reply. The announcement page itself carries little technical detail, and the thread shows users still asking what Rex does that tmux, Ghostty, or existing agent CLIs do not. Rex is closed source, a point commenters raised as a trust concern.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**「Background」** Rex is a terminal and multiplexer built by Superlogical, the company co-founded by Mitchell Hashimoto, who created Ghostty and earlier tools such as Vagrant and Terraform. It shares Libghostty, the rendering and terminal-emulation library behind Ghostty, but is a distinct application with its own multiplexer and CLI, aimed at running and orchestrating multiple AI coding agents. The launch discussion reflects that positioning: commenters compared it to tmux and asked how it differs from using Ghostty with Claude Code, Codex, and other agents.

**「Impact」** Developers evaluating Rex will need to weigh a closed-source terminal against the orchestration features it adds, since commenters noted that everything typed into it passes through vendor-controlled software. The launch also leaves platform coverage uneven: the co-founder described Windows and Linux servers as 1.0 public while listing Android and Windows/Linux clients as separate items.

**「Community discussion」** Several commenters said they still did not understand Rex&\#x27;s use case after installing it; hi\_hi asked how it differs from using Ghostty with Claude Code, Codex, and omp, and wiradikusuma asked whether it is essentially tmux with a mobile app. naveensrini said he is uncomfortable running a non-open-source terminal because of the risk of trusting a vendor with everything he types, while parkersweb, a week-long user new to multi-agent work, said a demo video of effective use would help it click.

<details><summary>References</summary>
<ul>
<li><a href="https://axel.md/">Axel: agent orchestration , designed for Rex</a></li>
<li><a href="https://www.mindstudio.ai/blog/rex-terminal-mitchell-hashimoto">Rex : Mitchell Hashimoto&#x27;s New Terminal Built for AI Coding Agents</a></li>
<li><a href="https://goremy.ai/blog/articles/rex-terminal-superlogical-mitchell-hashimoto">What Is Rex ? Ghostty Creator&#x27;s Terminal for AI Agents Explained</a></li>

</ul>
</details>

**Tags**: `#developer-tools`, `#terminal`, `#ai-agents`, `#open-source`, `#launch`

---

<a id="item-tech-news-12"></a>
### [Analysis asks how far open-weight AI models lag closed ones](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka published an analysis asking how far open-weight AI models lag behind closed models, drawing a large Hacker News discussion. The supplied material contains only the title, URL, and comments, not the article body or its benchmark data, so the specific gap figures and methodology cannot be verified here. Commenters disputed the benchmark-centric &quot;race&quot; framing and offered their own estimates, including one claim that the top Chinese model is roughly 6-7 months behind a named closed model. The discussion is opinion and anecdote rather than independently measured evidence.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Context」** Sebastian Raschka&\#x27;s post measures the lag by plotting, from May 2024 to December 2026, how many days open-weight models took to match earlier proprietary frontier benchmark scores. External coverage of the post reports that several flagship open-weight models launched roughly two to six months behind the proprietary frontier, and that Chinese open-weight models have closed the gap while US-made open-weight models have not kept pace. The Hacker News discussion pushes back on this benchmark-based framing, with commenters arguing that benchmark scores are a weak proxy because models optimize for them.

**「Practical implications」** For teams choosing models, the practical consequence is that self-hosting is a viable option for many workloads: DeepSeek, GLM, and Kimi ship under MIT or modified MIT licenses, and Qwen&\#x27;s open levels use Apache 2.0, allowing deployment on in-house or EU infrastructure so data stays in-jurisdiction. Qwen&\#x27;s Max level, however, is hosted-only and runs outside the EU, so organizations with data-residency requirements must check which tier they are using before assuming an open-weight deployment.

**「Community discussion」** Several commenters argued that benchmark scores are a poor proxy because models &quot;benchmax,&quot; and one said two-year-old models remain adequate for many tasks with proper guardrails. Others pushed back on the framing from the other direction: agnosticmantis said open models keep pace despite asymmetric information and hardware disadvantages, citing DeepSeek&\#x27;s GRPO as an open innovation adopted more broadly, while gpt5 estimated a 6-7 month gap and noted closed labs&\#x27; performance curve may be accelerating faster than Chinese open models. syntaxing reported using DeepSeek Flash 1017 with cache hits at about 100M tokens per dollar and not paying for frontier models in over six months.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://daily.dev/posts/how-far-behind-are-open-weight-models--zqbhczcot">How Far Behind Are Open-Weight Models? - daily.dev</a></li>
<li><a href="https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471">Chinese open-weight models now about six months behind the ...</a></li>
<li><a href="https://www.aiatolah.com/en/posts/20260721-open-weight-llms-2026-deepseek-qwen-kimi-glm-and-llama-head/">Open - weight LLMs 2026 : DeepSeek , Qwen, Kimi , GLM and... | Aiatolah</a></li>
<li><a href="https://wavect.io/blog/open-weight-llm-comparison-2026/">Open - Weight LLMs 2026 : DeepSeek , Qwen, Kimi , GLM ... | Wavect</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarks`, `#LLM`, `#open source AI`, `#model comparison`

---

<a id="item-tech-news-13"></a>
### [Ethereum quantum-emergency hard-fork proposal draws debate](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

A proposal posted on ethresear.ch outlines how Ethereum could hard-fork to preserve most user funds in a quantum-computing emergency, and the accompanying Hacker News thread debates its assumptions. Commenters focus on the fact that a user&\#x27;s public key is exposed once they transact, so a break that lets an attacker derive private keys from public keys would threaten active wallets, not just coins at rest. The discussion also weighs the precedent of Ethereum&\#x27;s early DAO rollback and the practical and legal fallout of reverting blocks, including for other chains that depend on Ethereum. The item is a forward-looking contingency proposal rather than a deployed capability, and the thread is partly speculative.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**「Background」** The proposal appeared on ethresear.ch in March 2024, where its author argued that infrastructure for such a hard fork could in principle begin being built immediately so Ethereum would be ready if a quantum emergency arrived. A later thread discussion estimated that cryptographically relevant quantum computers could appear between 2028 and 2040, framing the work as proactive mitigation. Ethereum protocol ideas typically begin as discussions on forums such as ethresear.ch before any implementation.

**「Impact」** The debate highlights a compatibility concern for anyone building on Ethereum: a recovery fork would affect dependent chains and contracts, and commenters argue that reverted parties could pursue legal action. Commenters also note that a retroactive rollback would be harder now than Ethereum&\#x27;s early DAO reversal because the funds involved would likely have moved beyond the reach of that blockchain.

**「Community discussion」** Commenters pressed on the mechanics of public-key exposure, with one noting that hashing protects only coins at rest and that a transaction reveals the public key as-is, so a break enabling private-key derivation would expose active wallets. Others questioned why crypto specifically faces this risk compared with banking, and one commenter linked a report of dormant wallets moving BTC after an NSA quantum alert.

<details><summary>References</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901?page=2">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>
<li><a href="https://ethereum.org/roadmap/">Ethereum roadmap</a></li>

</ul>
</details>

**Tags**: `#quantum-computing`, `#cryptocurrency`, `#ethereum`, `#cryptography`, `#protocol-design`

---

<a id="item-tech-news-14"></a>
### [Qwen4-35B-A3B open-weight MoE model draws local-inference interest](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 7.0/10

Qwen released Qwen4-35B-A3B, an open-weight mixture-of-experts model with 35B total parameters and 3B active parameters, published on Hugging Face. Artificial Analysis lists it at 25 on its Intelligence Index v5.0.2, below Mistral Large 4 \(26\) and Qwen3.8-Flash-Next \(28\) per commenter-cited figures. Quantized GGUF weights are available from Unsloth, and community reports describe running it locally on an RTX 6000 at roughly 100 to 438 tokens per second depending on precision and setup. These local performance and coding-quality reports are anecdotal rather than independently measured.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** Qwen4-35B-A3B belongs to the Qwen 4 open model series, which Qwen describes as sharing the architecture and training techniques of its Qwen4-Max flagship and building on Qwen3.8-Flash-Next. The model is a native multimodal mixture-of-experts design with 35B total and 3B activated parameters and a 1M-token native context, positioned as outperforming dense Qwen3.8-27B while matching Qwen3.8-Flash-Next at roughly one-third the size. Community comparisons in the discussion also reference Qwen3.8-Flash-Next and Qwen3.8-27B as the prior models practitioners are measuring it against.

**「Impact」** Practitioners evaluating open-weight models can run Qwen4-35B-A3B locally, with Unsloth&\#x27;s GGUF releases and quantization analysis charts available to choose a precision. Commenters report accuracy loss under NVFP4 quantization within measurement error, but also weaker prompt adherence and tool use than Qwen3.8-Flash-Next on complex tasks, so users should validate it on their own workloads before replacing an existing model.

**「Community discussion」** Commenters were impressed that a local model of this size handled an image-to-HTML build test, with one noting it was the first local model to capture the page&\#x27;s &quot;S&quot; curve, though tool usage was described as not great. Others compared it unfavorably to Qwen3.8-Flash-Next for prompt adherence on complex tasks, while one predicted a finetuning ecosystem similar to the one around Qwen3.8-27B.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=Q33awtD7yh8">Qwen 4 - 35 B - A 3 B is open - weight under Apache 2.0, ready... - YouTube</a></li>
<li><a href="https://github.com/QwenLM/Qwen4">GitHub - QwenLM/ Qwen 4 : Qwen 4 is the foundation model developed...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#open-weight models`, `#Qwen`, `#local inference`, `#benchmarks`

---

<a id="item-tech-news-15"></a>
### [SemiAnalysis: Trainium3 Beats GB300 on Performance per Dollar](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis reports that Amazon&\#x27;s Trainium3 custom silicon is now listed on InferenceX and shows better performance per dollar than Nvidia&\#x27;s GB300, based on the outlet&\#x27;s own micro-benchmarking of Annapurna&\#x27;s ML-focused microarchitecture. The article also describes hardware announced at Re:Invent 2026, including Trainium3SR, an SRAM-based low-latency decode chip that puts Amazon alongside Cerebras and Groq in fast inference, plus details on Trainium4, system and network architecture, and Graviton5. Amazon CEO Andy Jassy said on the Q3 2026 earnings call that external sales of Trainium3 will begin next year, following a December 2025 reorganization that placed Annapurna under Peter DeSantis as a separate organization reporting to Jassy rather than the AWS CEO. The supplied excerpt is a truncated teaser with embedded post links and no visible benchmark methodology or figures, so the performance-per-dollar claim cannot be independently verified from the item alone.

rss · Semianalysis · Dec 4, 04:01

**「Background」** SemiAnalysis had previously assessed Trainium2 as Amazon&\#x27;s step toward competitive custom silicon and later described Trainium3 as an &quot;Amazon Basics TPU.&quot; The current report follows Amazon&\#x27;s December 2025 reorganization, which placed Annapurna under a separate organization led by Peter DeSantis reporting directly to CEO Andy Jassy rather than the AWS CEO, and CEO Andy Jassy&\#x27;s statement on the Q3 2026 earnings call that Trainium3 would be sold externally next year.

**「Impact」** The performance-per-dollar claim rests on SemiAnalysis&\#x27;s AgentX agentic inference benchmark, which replays real coding-agent sessions against a Trainium3 server; SemiAnalysis reported Trainium3 at 2.28x the performance per dollar of Nvidia&\#x27;s GB300 NVL72 and B300 and AMD&\#x27;s MI355. Because this is a vendor-adjacent third-party benchmark rather than an independent reproduction, buyers comparing Trainium3 against Nvidia and AMD hardware should treat the 2.28x figure as workload-specific to agentic inference and validate it against their own models and serving stacks. Amazon&\#x27;s stated plan to sell Trainium3 externally, confirmed by CEO Andy Jassy on the Q3 2026 earnings call for next year, means procurement decisions may soon extend beyond AWS rental to merchant purchase.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/trainium3-inferencex">AWS Challenger: Trainium3 Inference and Microarchitecture ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/amazon-trainium3-beats-nvidia-gb300-123141959.html?fr=sycsrp_catchall">Amazon’s Trainium3 Beats Nvidia’s GB300 by 2.28x on ...</a></li>
<li><a href="https://explainx.ai/blog/amazon-trainium3-ultraserver-agentx-performance-per-dollar-claimed-vs-verified-november-2026">Trainium3 UltraServer AgentX: 2.28x Perf Per Dollar Claim</a></li>

</ul>
</details>

**Tags**: `#custom silicon`, `#AI hardware`, `#Amazon Trainium`, `#inference`, `#benchmarking`

---

<a id="item-tech-news-16"></a>
### [MiniMax M4: 2.74T-parameter multimodal MoE with 1M-token context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax published a technical report on December 3 for M4, a native multimodal mixture-of-experts model with 2.74 trillion total parameters, 66 billion active per token, and a 1-million-token context window. The company claims the model leads open models on long-horizon coding and agent tasks, and reports 1,589 tokens-per-second single-chip decoding throughput and 100 tokens per second per user on Huawei&\#x27;s Ascend 950DT, which it says exceeds smaller open models running on GB300. The model weights have not been released, and the &quot;top domestic model&quot; ranking and performance comparisons are vendor claims that have not been independently verified.

telegram · zaihuapd · Dec 3, 15:09

**「背景」** MiniMax 将 M4 描述为开放权重模型，但截至 12 月 3 日的公告，权重尚未发布，因此其“开源模型领先”的说法目前只是厂商声明，而非可复现的结果。该模型延续了 MiniMax 的 MoE 路线，每个 token 仅激活 2.74 万亿总参数中的 660 亿，从而在 100 万 token 上下文下控制推理成本。

**「Deployment impact」** MiniMax&\#x27;s reported 1,589 tokens per second per chip on Huawei Ascend 950DT at 100 tokens per second per user is a serving-throughput claim, not an independently measured benchmark, and it matters most for teams evaluating Chinese accelerators as an alternative to Nvidia hardware. SemiAnalysis noted the comparison uses InferenceX for every Nvidia baseline and that the Ascend chip has roughly half of GB300&\#x27;s HBM, so the figures should be treated as vendor-reported until weights and reproducible benchmarks are available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.computelabs.ai/research/2026-12-03/minimax-deployed-m4-inference-huawei-ascend-950dt-alibaba-zhenwu-m890">MiniMax deployed M4 for inference on Huawei Ascend 950DT and ...</a></li>
<li><a href="https://x.com/SemiAnalysis_/status/2128614649809498580">SemiAnalysis on X: &quot;MiniMax’s M4 technical report uses ...</a></li>
<li><a href="https://www.unite.ai/minimax-launches-m4-for-efficient-serving-on-chinese-accelerators/">MiniMax Launches M4 for Efficient Serving on Chinese ...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#Mixture-of-Experts`, `#Multimodal`, `#Model Release`, `#AI Hardware`

---

<a id="item-tech-news-17"></a>
### [Google pushes Gemini 4 Neon to Search AI Mode subscribers](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

Google announced on December 4 that it is rolling out the Gemini 4 Neon model in Search&\#x27;s AI Mode to Google AI Pro and Ultra subscribers worldwide. Subscribers can select the model from a model dropdown menu and use it for more complex queries that require multi-step analysis. The announcement came as a short post on X with no published benchmarks, technical specifications, or independent verification of the model&\#x27;s performance. The source does not specify a completion date for the global rollout or which regions or languages are covered.

telegram · zaihuapd · Dec 4, 05:52

**「Background」** Google introduced Gemini 4 Neon on November 18, 2026, initially rolling it out through the Gemini API in Google AI Studio, Gemini for business, Google Antigravity, and the Gemini app for paid Google AI Pro and Ultra subscribers. The December 4 announcement extends that same model into Search&\#x27;s AI Mode, where subscribers can select it from a model dropdown for complex, multi-step queries.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>

</ul>
</details>

**Tags**: `#google`, `#gemini`, `#search`, `#llm`, `#product-launch`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM Day-0 Support for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 7.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B is a multimodal MoE with 35B total but only 3B active parameters, a 20B N-gram embedding table, a 2B MTP module, and a native 1M-token context. Because so few parameters are active per token, the decode step is short enough that CPU work, kernel-launch gaps, and sampling become a large share of latency, so day-0 serving required attacking overhead rather than just the model math.

**「Solution」** The architecture interleaves three Gated DeltaNet layers with one Qwen Sparse Attention \(QSA\) layer per block, so only the 10 QSA layers keep a KV cache; the model is trained for an NVFP4 cache, which vLLM serves via FlashInfer kernels, bringing a 1M-token context to 8 GiB instead of 80 GiB with BF16 full attention. The 20B N-gram table stays in pinned host memory and is gathered over a side stream, letting the FP8 checkpoint and full context fit on one GPU. For overhead, vLLM updates MTP draft-step metadata in place on the GPU so draft steps 2 and 3 replay as one CUDA graph, splits top-k/top-p masking across SMs instead of one program per token, and uses programmatic dependent launch to overlap dependent kernels in the gated-residual and Gated DeltaNet chains. On one B300 with the FP8 checkpoint, a single request reaches 514 output tokens/s at 1.91 ms P50 TPOT and 46 ms TTFT, with 2.25 of 3 drafted tokens accepted per step. The authors also report zero-mismatch RL: with VLLM\_BATCH\_INVARIANT=1 on GB200, vLLM rollout and Megatron-LM training produced 0 / 682,536 bit mismatches across 10 DAPO steps while keeping NVFP4 KV, FP8 indexer, MTP-3, prefix caching, and CUDA graphs, at 92.7% of standard rollout throughput \(6,322 tokens/s\); the tradeoff widens to 89.2% at concurrency 64 and 79.4% for uncached 8K-in/1K-out at c=32.

**「Takeaway」** The authors argue that for small-active-parameter MoE models, serving performance is increasingly decided by decode-step overhead and numerical consistency rather than raw FLOPs, and that batch-invariant execution can deliver bitwise-identical RL rollouts at a measurable but bounded throughput cost.

**Tags**: `#LLM inference`, `#vLLM`, `#MoE models`, `#KV cache quantization`, `#RL training infrastructure`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Reasons in Natural Language, Not Brute Force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** A common explanation for AI&\#x27;s recent mathematical successes is brute force: models generate millions of candidate proofs and Lean, a language for formally checking proofs, filters them until one passes. On that view, an AI proving the Riemann Hypothesis would be no more creative than a GPU lucking into a valid Bitcoin hash. Sean Goedecke argues this picture is wrong.

**「Solution」** Goedecke concedes that most evidence comes from behind lab doors, but says what is public points the other way: models reason in natural language first and formalize in Lean afterward. In OpenAI&\#x27;s August proofs drop, proofs were found, written into manuscripts with human help, and only then formalized; had Lean driven discovery, formalization would have come first. OpenAI&\#x27;s October drop says the ETH disproof was found in natural language on October 16 and formalized the next day, with the local smoothing proof following the same pattern. Kevin Buzzard reports being told the May Unit Distance disproof was not formalized in Lean at discovery, and that a colleague&\#x27;s counterexample from Sol needed a separate tool for formalization. Anthropic&\#x27;s Riemann Hypothesis lower-bound work was likewise informal before Lean, and its released subagent transcript contains extensive natural-language reasoning but no Lean code. Some groups do pursue formal search—DeepMind&\#x27;s AlphaProof and Harmonic&\#x27;s Aristotle—but Goedecke says this is not the dominant approach behind headline results. He allows that LLMs may brute-force over kinds of human-like reasoning and have not yet produced genuinely new mathematical ideas, but argues they combine existing ideas as mathematicians do, not as brute-force solvers do. He suggests the brute-force story persists because it protects the belief that AI cannot have creative insight.

**「Takeaway」** Goedecke concludes that headline AI mathematics rests on natural-language reasoning later checked in Lean, not exhaustive proof search, and that the brute-force framing mainly serves to explain away evidence of machine creativity.

**Tags**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof search`, `#evidence analysis`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Crypto Firms Lend Trump Media $450 Million to Help Repay Debt](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Trump Media &amp; Technology Group, the parent of Truth Social, borrowed $450 million — $250 million from a Coinbase subsidiary and $200 million from a Blockchain.com affiliate — to help meet a nearly $900 million debt repayment deadline, according to a securities filing. The loans, secured by bitcoin, came less than a month after the Trump administration granted Coinbase final conditional approval for a national trust bank.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** Trump Media raised about $2.4 billion in May 2025, including $1 billion in convertible debt, to fund a bitcoin strategy; when bitcoin traded near $60,000 — roughly 30% below the value at which the company marked its holdings — all $883.5 million of that debt was put back to the company on Nov. 30, and the new loans were signed the day before. Coinbase gave $57.8 million to candidates in the 2026 midterm cycle and Blockchain.com gave $5 million to Trump&\#x27;s MAGA Inc. super PAC, per FEC records cited by CNBC.

**「Impact」** Trump Media now owes regular interest — 8.15% a year on the Blockchain.com loan and a Fed-linked rate on Coinbase&\#x27;s — and has pledged bitcoin as collateral, putting some holdings at risk if it fails to repay; the company also plans to sell unpledged bitcoin for cash.

**Tags**: `#crypto`, `#Trump Media`, `#Coinbase`, `#campaign finance`, `#corporate debt`

---

<a id="item-finance-news-2"></a>
### [CFTC Proposes Rules on Prediction Market Incentives and Marketing](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The Commodity Futures Trading Commission on Thursday proposed rules requiring its regulated prediction-market exchanges to get CFTC approval before launching trader incentive programs and barring marketing that contains material falsehoods or claims derivatives trading suits everyone; the proposal now enters a public comment period.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** The CFTC is the federal agency that oversees derivatives exchanges, including prediction markets such as Kalshi, which it regulates; Polymarket&\#x27;s international platform says it is not CFTC-regulated. The proposal follows a June Wall Street Journal investigation that found Polymarket paid content creators to post videos of fake trades, after which the company said it had revamped its marketing teams and internal rules.

**「Impact」** If finalized, the rules would affect retail traders on platforms such as Kalshi and Polymarket, whose reward programs and advertising would face pre-approval and new limits.

<details><summary>References</summary>
<ul>
<li><a href="https://kalshi.com/">Kalshi - Prediction Market for Trading the Future</a></li>
<li><a href="https://polymarket.com/">Polymarket | The World’s Largest Prediction Market</a></li>
<li><a href="https://www.wsj.com/business/media/we-investigated-polymarkets-deceptive-marketing-campaign-heres-what-we-found-51169858">We Investigated Polymarket’s Deceptive Marketing Campaign ...</a></li>
<li><a href="https://www.wsj.com/business/media/polymarket-social-media-bets-prediction-market-441cdeb5">They Looked Like They Were Getting Rich on Polymarket—but ...</a></li>
<li><a href="https://www.cbsnews.com/news/polymarket-wall-street-journal-deceptive-marketing/">Polymarket launches probe after Wall Street Journal report ...</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#CFTC regulation`, `#retail trading`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-3"></a>
### [特朗普签署法案放宽美国电力设施监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

美国总统特朗普签署「两党减负与就业法案」，放宽发电站、输电网和管道的建设与维护监管，缩短环境审查和许可时间，并原则上禁止后续政府干预已获批项目；数据中心运营商须承担全部输电费用。特朗普称美国将赶上中国。

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The law follows House passage of the permitting-reform measure earlier in the week, and the White House describes it as the most consequential permitting overhaul in generations.

**「影响」** 数据中心运营商将承担全部输电费用，发电、输电和管道项目开发商则面临更短的审批流程；环保组织批评这是过去60年来环境保护的最大倒退。

<details><summary>References</summary>
<ul>
<li><a href="https://www.whitehouse.gov/releases/2026/12/president-trump-signs-landmark-permitting-reform-to-cut-energy-bills-and-get-america-building-again/">President Trump Signs Landmark Permitting Reform to Cut ...</a></li>
<li><a href="https://www.breitbart.com/politics/2026/12/01/house-easily-passes-trump-backed-permitting-reform-bill/">House Easily Passes Trump -Backed Permitting Reform Bill</a></li>

</ul>
</details>

**Tags**: `#energy policy`, `#permitting reform`, `#US regulation`, `#data centers`, `#infrastructure`

---