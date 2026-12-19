---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 48 items, 15 important content pieces were selected

---

**Technology News**
1. [Redis confirms GitHub breach exposed package signing key](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic Releases Rattle, an Early Research Language and Compiler](#item-tech-news-2) ⭐️ 8.0/10
3. [Why AI Benchmarks Fail as Reliable Evaluation Tools](#item-tech-news-3) ⭐️ 8.0/10
4. [Three bugs found in Anthropic&\#x27;s verified Rattle parser](#item-tech-news-4) ⭐️ 7.0/10
5. [Meta Releases Muse Glimmer 1.5, a 30B Dense Open-Weights Model](#item-tech-news-5) ⭐️ 7.0/10
6. [chonk.cpp claims 107.9 tok/s for 95B Mistral on one RTX 3090](#item-tech-news-6) ⭐️ 7.0/10
7. [Cockroach Labs to stop releasing source for new CockroachDB versions](#item-tech-news-7) ⭐️ 7.0/10
8. [LiteRT desktop accelerators speed up Gemma 4 on consumer hardware](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI releases GPT-Live-1.2 with full-duplex video](#item-tech-news-9) ⭐️ 7.0/10
10. [Libjpeg-Turbo Maintainer Questions Project&\#x27;s Future and Funding](#item-tech-news-10) ⭐️ 7.0/10
11. [Immich v4.0 release prompts self-hosting and backup discussion](#item-tech-news-11) ⭐️ 7.0/10
12. [Huawei targets over 2 million AI chips in 2027 amid HBM shortage](#item-tech-news-12) ⭐️ 7.0/10
13. [Google releases Gemini Helium for high-throughput, multi-step tasks](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [New York Fed&\#x27;s Williams says AI-driven demand may require higher rates](#item-finance-news-1) ⭐️ 8.0/10
2. [Fed Weighs Overhaul or Removal of Its Rate &\#x27;Dot Plot&\#x27;](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Redis confirms GitHub breach exposed package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis confirmed that hijacked GitHub accounts were used to access a package signing key, according to a secondary blog report. The report does not detail how the accounts were compromised, which key was affected, or whether any signed packages were published. The incident centers on CI/CD secret handling and supply-chain risk for downstream package consumers.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Background」** Horizon&\#x27;s earlier digest reported that an attacker used two Redis engineers&\#x27; GitHub accounts to target secrets across nine repositories, including a Linux package signing key. The current report confirms the breach and attributes it to stolen GitHub credentials rather than a leaked API key in a repository.

**「Impact」** One commenter reported that a server build script failed this week after the URL used to fetch Redis&\#x27;s public key changed, suggesting downstream builds that hard-code that location may break.

**「Community discussion」** Commenters focused on secrets stored in CI/CD pipelines, with one arguing that a second factor for sensitive read/write secrets should become standard practice, and another noting that GitHub-hosted workflows and tests are a common attack vector. A commenter also questioned why a personal GitHub account appeared to have stronger security than corporate accounts.

<details><summary>References</summary>
<ul>
<li>Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key</li>
<li>Redis Confirms GitHub Breach: Hijacked Accounts Hit Signing Key | KnoxCall Blog</li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#GitHub`, `#CI/CD`, `#package signing`, `#Redis`

---

<a id="item-tech-news-2"></a>
### [Anthropic Releases Rattle, an Early Research Language and Compiler](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic researchers Ben Driscoll, Rohan Yadav, and Sujayakar released Rattle, an early research language and compiler artifact, on GitHub and are seeking feedback on its design. The project centers on a refinement theorem and verification claims, but the authors describe it as a research artifact rather than a production release. No source content was available beyond the repository link and the accompanying discussion.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Background」** Rattle is presented as a Rust-like research language in which programs carry contracts and proofs checked down to the x86 executable, rather than as a production release. Its creators describe it as an early research artifact shared to solicit feedback on the language and its verification approach.

**「Community Discussion」** Commenters pressed on the verification assumptions, with one noting that the refinement theorem documentation offers examples of unsupported cases rather than a clear statement of assumptions such as the fairness notion used. Others described their own contract-based, compile-time-verified language projects, and one argued that human comprehension should be treated as a design pillar alongside the language&\#x27;s other goals.

<details><summary>References</summary>
<ul>
<li><a href="https://cellcog.ai/blog/anthropic-rattle-language/">Anthropic &#x27;s Rattle : A Language for Proven AI Code | CellCog</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#compilers`, `#formal verification`, `#research`, `#Anthropic`

---

<a id="item-tech-news-3"></a>
### [Why AI Benchmarks Fail as Reliable Evaluation Tools](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

A technical analysis argues that AI benchmarks are unreliable because of experimental design flaws, test-gaming, and the difficulty of constructing valid coding evaluations. The critique goes beyond surface complaints to examine experimental rigor, test leakage, and benchmark design pitfalls. It is accompanied by an active discussion in which commenters debate how to identify junk benchmarks and whether current evaluation practice resembles pre-engineering craftwork.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Background」** Benchmark scores are widely used to compare language models, but the analysis contends that many evaluations do not control for what is actually being tested. Commenters note that coding benchmarks are especially hard to build: visible tests can be trivially satisfied, while hidden tests can turn scores into a measure of guessing the test rather than solving the task.

**「Impact」** Readers who build or interpret AI evaluations should treat benchmark rankings as provisional and inspect the underlying test design, leakage controls, and variance before drawing conclusions. One commenter proposes using signal-to-noise ratio from repeated runs of the same model and question as a simpler way to flag junk benchmarks.

**「Community Discussion」** Commenters disagreed on the remedy: one argued that frontier models are too jagged for benchmarks to be useful and that practitioners must learn each model&\#x27;s strengths directly, while another said AI evaluation lacks the experimental rigor of mature sciences and needs careful control of variables rather than more theory. A third focused on coding benchmarks, explaining that both visible and hidden tests can produce misleading scores.

**Tags**: `#ai-benchmarks`, `#evaluation-methodology`, `#llm-evaluation`, `#experimental-rigor`, `#software-engineering`

---

<a id="item-tech-news-4"></a>
### [Three bugs found in Anthropic&\#x27;s verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A technical write-up documents three bugs in Anthropic&\#x27;s Rattle parser, a component of a formally verified compiler project. The post argues that the bugs illustrate how unverified frontends and imprecise specifications can undermine formal verification claims. Commenters note that Rattle&\#x27;s own documentation already states the frontend&\#x27;s compilation to MIR is trusted and lists known frontend bugs, so the parser was not claimed to be verified.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「Background」** Anthropic&\#x27;s Rattle is a research-preview, Rust-like language whose compiler includes a parser verified in Lean. As commenters note, the project&\#x27;s own documentation states that the surface language lacks defined semantics, so the frontend&\#x27;s compilation of Rattle source to MIR is trusted rather than verified, and the threat model README lists known frontend bugs.

**「Impact」** Users relying on Rattle&\#x27;s verification guarantees should treat the parser and other unverified frontend components as part of the trusted computing base, since correctness of the verified core does not extend to how source text is parsed and lowered.

**「Community discussion」** Commenters debated whether the bugs are a flaw in verification claims or an expected limitation: one argued that software specifications are far harder to get right than mathematical theorems, another said specifications generated from code or prompts amount to validation rather than verification, and a third pointed to Rattle&\#x27;s README, which explicitly marks the frontend as trusted and lists known frontend bugs.

<details><summary>References</summary>
<ul>
<li>Anthropic Rattle: Verified Rust-Like Language Explained | explainx.ai Blog</li>
<li>Rattle - Anthropic</li>

</ul>
</details>

**Tags**: `#formal verification`, `#parsers`, `#compilers`, `#software correctness`, `#Lean`

---

<a id="item-tech-news-5"></a>
### [Meta Releases Muse Glimmer 1.5, a 30B Dense Open-Weights Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta has released Muse Glimmer 1.5, a 30B dense open-weights model, with the model card hosted on Hugging Face. Community reports describe improved coding and reasoning performance and a substantial vision/image-to-HTML improvement over v1.0, though the item provides no benchmark details and the evaluations are anecdotal.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** Muse Glimmer 1.5 is a follow-up to Meta&\#x27;s earlier Muse Glimmer open-weights model, which commenters describe as more capable than its reception suggested. The new release keeps the 30B dense format while adding vision and document-reading capabilities, and community evaluations compare it directly with v1.0 and with other recent open models.

**「Impact」** Commenters note that the dense 30B architecture may run slower than smaller activated-parameter models on the same hardware, and one evaluation still rates its image-to-HTML output as only &quot;barely usable&quot; despite the improvement over v1.0.

**「Community Discussion」** One commenter reported that the model produced a custom context-menu solution for a Swift HN client with little prompting, while another said its benchmark performance is comparable to Mistral 5 Nano but likely slower given the dense 30B design. A separate image-to-HTML evaluation called the vision improvement over 1.0 large but the output still lacking finesse.

**Tags**: `#open-weights`, `#LLM release`, `#Meta`, `#vision-language models`, `#benchmarks`

---

<a id="item-tech-news-6"></a>
### [chonk.cpp claims 107.9 tok/s for 95B Mistral on one RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

chonk.cpp is a new open-source inference engine that claims 107.9 tok/s decode for a 95B Mistral model on a single 24GB RTX 3090. The author reports a v1.1 update that raised 32K-context prefill from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s, both runs using Q8\_0 and MTP-2 on a prompt that repeats a paragraph and a Python function with changing record numbers. These are self-reported benchmarks from a single-author project, not independently validated results.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Mistral 5 Nano is an open-weight 95B Mixture-of-Experts model with 6.7B active parameters, jointly pretrained with NVIDIA through the Nemotron Coalition, according to Mistral&\#x27;s documentation. Its architecture includes top-10 expert routing plus a shared expert, shortcut MoE, multi-token prediction, and a GDP linear-attention hybrid, as described on its Hugging Face model card.

**「Impact」** The headline figure depends on offloading MoE weights to system RAM, so users with different GPU and memory configurations should expect different throughput; one commenter reports about 70 tok/s on an RTX 4090 after getting it running.

**「Community discussion」** Commenters asked whether the engine works on Linux and on multi-GPU setups such as two RTX 5060 Ti 16GB cards with 64GB of DDR5, and one user reported success on a 4090. Another questioned whether Mistral 5 Nano is worth trying compared with Qwen3.8 and Inkling-2-Mini, citing its vision support and MoE offloading to system RAM.

<details><summary>References</summary>
<ul>
<li>mistralai/NemoChonk-Nano-95B-A7B-Preview · Hugging Face</li>
<li>Mistral 5 Nano | Mistral documentation</li>

</ul>
</details>

**Tags**: `#llm-inference`, `#local-llm`, `#gpu-optimization`, `#open-source`, `#moe`

---

<a id="item-tech-news-7"></a>
### [Cockroach Labs to stop releasing source for new CockroachDB versions](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs says new versions of CockroachDB will no longer be released as source code, ending the source-available model the database has used since 2019. The company&\#x27;s blog post is dated September, so the change is not new as of this December 18 discussion. Commenters note that 23.1.28 was the last Business Source release and was re-licensed under Apache v2 in April 2026, while Oxide maintains a fork of 22.1 and Cloudflare is hiring engineers for its own fork.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Licensing history」** CockroachDB has been source-available rather than fully open source since 2019, as a commenter notes. Horizon&\#x27;s September 15, 2026 digest reported that Cockroach Labs would begin developing CockroachDB and Pebble in private repositories and stop publishing new source code; the current announcement extends that shift to new releases.

**「Impact on CockroachDB users」** Organizations that depend on CockroachDB for source-level auditing, patching, or independent builds will need to rely on existing forks or the last source-available releases rather than new versions. Commenters point to Oxide&\#x27;s fork of version 22.1 and Cloudflare&\#x27;s fork, which a Cloudflare engineering manager described as a foundational service for products including Durable Objects.

**「Community discussion」** Commenters point to existing forks as the practical fallback for users who want to keep building on open code: Oxide&\#x27;s fork tracks 22.1, and a Cloudflare job posting describes hiring engineers for a fork that supports Durable Objects. One commenter argues the move is simply a business decision, while another contends that closed source is security through obscurity and that AI-assisted reverse engineering makes that protection weaker than before.

<details><summary>References</summary>
<ul>
<li>CockroachDB Moves to Private Source Code Development</li>
<li><a href="https://developers.cloudflare.com/durable-objects/">Overview · Cloudflare Durable Objects docs</a></li>

</ul>
</details>

**Tags**: `#databases`, `#open source licensing`, `#CockroachDB`, `#industry`, `#distributed systems`

---

<a id="item-tech-news-8"></a>
### [LiteRT desktop accelerators speed up Gemma 4 on consumer hardware](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google&\#x27;s LiteRT desktop accelerators let Gemma 4 run faster and more efficiently on consumer hardware, according to a vendor engineering post. The post reports that a portable Gemma 4 E2B model running on the Apple Neural Engine for document summarization finished 1.5x faster with 13.2x less energy than LiteRT&\#x27;s GPU on a MacBook Pro with M4 Pro. The benchmark is prefill-heavy, summarizing 16k tokens to 128, so it exercises the workload where NPUs are strongest rather than decode.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「LiteRT desktop backends」** LiteRT is Google&\#x27;s runtime for running models on-device, and the new desktop accelerators add backends for NVIDIA TensorRT RTX, Apple Core AI, and Intel&\#x27;s OpenVINO toolkit, according to coverage of the Google Developers Blog post. The reported 1.5x speedup and 13.2x energy reduction come from running Gemma 4 E2B on the Apple Neural Engine via the Core AI accelerator, compared with LiteRT&\#x27;s GPU path on an M4 Pro MacBook Pro.

**「Why it matters」** The reported energy reduction matters most for laptop and phone users running local models on battery, where power draw rather than raw throughput often limits sustained use. Because the result covers a prefill-dominated summarization task, developers should not assume the same speedup or efficiency gain for decode-heavy chat workloads.

**「Community discussion」** Commenters praised the prefill and power-oriented benchmark, with one noting that NPUs struggle with decode compared to GPUs and suggesting a hybrid approach that uses the NPU for preprocessing and the GPU for decode on shared-memory devices. Others argued that smaller Gemma models have been underappreciated amid a coding-centric focus on LLMs, and that consumer hardware running moderately capable local models is becoming practically useful rather than a novelty.

<details><summary>References</summary>
<ul>
<li>Run Gemma 4 faster on desktop with new LiteRT accelerators - Google Developers Blog</li>
<li>Google adds LiteRT backends for local Gemma 4 inference | AI.info</li>

</ul>
</details>

**Tags**: `#local LLM inference`, `#LiteRT`, `#Apple Neural Engine`, `#NPU acceleration`, `#Gemma`

---

<a id="item-tech-news-9"></a>
### [OpenAI releases GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI has released GPT-Live-1.2, a voice model that lets ChatGPT listen, speak, and see at the same time, with live camera video and phone screen sharing on iOS and Android. Plus, Pro, Business, and Enterprise users get the model by default, while Free and Go users default to GPT-Live-1.2 Quip; developers can access the model and its video features through the API. ChatGPT also adds 15 new voices, bringing the total to 41. The supplied announcement gives no latency figures or benchmark evidence for the new video capability.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Background」** OpenAI says GPT-Live-1.2 extends its existing full-duplex architecture to video, continuously processing speech and video while deciding when to speak and delegating more complex reasoning to frontier models. The model is available in the OpenAI API with full-duplex video capabilities, and it is the default voice model for Plus, Pro, Business, and Enterprise users in ChatGPT and Codex, while Free and Go users receive GPT-Live-1.2 Quip.

**「Impact」** Developers can now feed a live video stream into the model through the API, and one commenter reports wiring it into an MCP-based PS5 gaming companion that receives a full H.264 stream and can act on the game through a Raspberry Pi Zero.

**「Community discussion」** Commenters debated the release&\#x27;s practical value: one reported that earlier OpenAI audio models felt more natural despite higher latency, while another said the product strategy leaves unclear who the model is for. A separate thread questioned where the model draws safety lines around nudity and intimate-content requests, and one reader noted that &quot;full-duplex video&quot; was easy to misread as an avatar video stream.

<details><summary>References</summary>
<ul>
<li>Introducing GPT-Live-1.2 with full-duplex video | OpenAI</li>
<li>OpenAI on X: &quot;GPT-Live-1.2 extends our full-duplex architecture to video. It continuously processes your speech and video while deciding when to speak, and can delegate more complex reasoning to our frontier models. That makes it perfect for troubleshooting, step-by-step guidance, and translating… / X</li>
<li>OpenAI on X: &quot;For Plus, Pro, Business, and Enterprise users, GPT-Live-1.2 is now the default model for voice conversations in ChatGPT and Codex, and powers voice calls with your dot. Free and Go users get GPT-Live-1.2 Quip in ChatGPT. Live video and screen sharing are available to Plus, Pro, Busin… / X</li>

</ul>
</details>

**Tags**: `#multimodal AI`, `#real-time video`, `#OpenAI`, `#MCP`, `#AI safety`

---

<a id="item-tech-news-10"></a>
### [Libjpeg-Turbo Maintainer Questions Project&\#x27;s Future and Funding](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

A libjpeg-turbo maintainer has opened a GitHub discussion on the project&\#x27;s future, framing it as a call for the companies that depend on the library to decide whether 17 years of experience with the codebase is worth supporting. The writeup describes the difficulty of sustaining critical open source infrastructure and prompted debate over funding and contribution models. No source content was available, so the maintainer&\#x27;s specific proposals and any stated options are not detailed here.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Background」** libjpeg-turbo is a widely used JPEG codec library, and its maintainer&\#x27;s discussion centers on the difficulty of sustaining that critical infrastructure. The maintainer reports that AI has increased the pace of bug reports by at least 10x, with many issues being pedantic and unlikely to affect real-world applications, while funding and labor capacity have not kept pace.

**「Community Discussion」** Commenters debated how to fund and govern the project: one predicted a shift to &quot;one-way open source&quot; with vetted, possibly paid contributors, another suggested a SQLite-style model with paid access to tests and benchmarks, and a third argued that open source importance cannot be measured through donations. One commenter disputed the maintainer&\#x27;s claim that no security reports have arrived in years, saying they filed a report in 2024 that was eventually fixed after a rewrite.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959">The Future of Libjpeg-Turbo - GitHub</a></li>

</ul>
</details>

**Tags**: `#open source`, `#sustainability`, `#libjpeg-turbo`, `#maintainership`, `#software engineering`

---

<a id="item-tech-news-11"></a>
### [Immich v4.0 release prompts self-hosting and backup discussion](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich has announced version 4.0 of its self-hosted photo management software. The supplied material contains no release notes, so the specific technical changes in v4.0 are not evidenced here. Hacker News commenters focused instead on operational concerns around the release, including backup and restore workflows, remote access, and encryption design.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**「Context」** Immich is a self-hosted photo management project, and v4.0 is a major release with breaking changes that require migration from v3. The release notes list passkeys, Apprise notifications, FUTO Backups, and HDR previews among the v4.0.0 changes.

**「Community discussion」** One commenter argued that backing up and restoring Immich currently requires stopping the container and writing a custom shell script to capture the database, media, and other directories, and said a simpler recovery path is needed for non-technical family members. Another user said they chose Immich over Ente partly because Immich does not perform its own encryption, leaving photos visible on disk if the installation fails. A third reported running Immich on a Tailscale network but noted that Tailscale sometimes drops connections and requires manual reconnection, which they see as a barrier to wider family adoption.

<details><summary>References</summary>
<ul>
<li><a href="https://immich.app/blog/v4.0.0-release">Release v4.0.0 | Immich Blog</a></li>
<li><a href="https://github.com/immich-app/immich/releases">Releases · immich-app/immich · GitHub</a></li>
<li><a href="https://immich.app/blog/v4-migration">Migrating to v4 | Immich Blog</a></li>

</ul>
</details>

**Tags**: `#self-hosting`, `#photo-management`, `#open-source`, `#backup`, `#release`

---

<a id="item-tech-news-12"></a>
### [Huawei targets over 2 million AI chips in 2027 amid HBM shortage](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Reuters reported on December 18, citing three people familiar with the matter, that Huawei has issued planning guidance to suppliers targeting shipments of more than 2 million AI chips in 2027, roughly double this year&\#x27;s volume. The figure is a planning target rather than a confirmed delivery forecast; Huawei rotating chairman Xu Zhijun previously said Ascend chip shipments exceeded 1 million in 2026. The sources said high-bandwidth memory \(HBM\) shortages could prevent the target from being met, and that Huawei has asked some customers to supply their own HBM while warning that some products may use older HBM2, HBM2E, or LPDDR5 memory instead.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** Huawei&\#x27;s rotating chairman, Eric Xu, said earlier in December that Ascend AI computing shipments exceeded 1 million in 2026, beating expectations. The reported 2027 guidance of more than 2 million chips would roughly double that 2026 figure, but it remains a planning target rather than a confirmed delivery forecast.

**「Impact」** Customers planning around Huawei&\#x27;s Ascend chips may need to source HBM themselves or accept older HBM2, HBM2E, or LPDDR5 configurations, which would affect system design and performance assumptions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-12/huawei-says-ascend-shipments-topped-1-million-beat-expectations">Huawei Says Ascend Shipments Topped 1 Million, Beat ...</a></li>
<li><a href="https://thenextweb.com/news/huawei-says-it-shipped-more-than-1-million-ascend-ai-products-in-2026">Huawei shipped over 1 million Ascend AI products - TNW</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#Huawei`, `#HBM`, `#semiconductor supply chain`, `#Ascend`

---

<a id="item-tech-news-13"></a>
### [Google releases Gemini Helium for high-throughput, multi-step tasks](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 7.0/10

Google released Gemini Helium, a model aimed at high-throughput workloads, parallel sub-agents, and complex multi-step tasks. Google claims that under default thinking settings Helium matches Hydrogen&\#x27;s highest intelligence level while using more than 40% fewer output tokens, and that internal live coding tests project 20% to 30% lower costs in medium thinking mode. Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens, supports a 1M-token context window, and is available today through the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprise, the Gemini app, and Google AI Pro and Ultra subscriptions. The efficiency and cost figures are vendor-reported and have not been independently benchmarked.

telegram · zaihuapd · Dec 18, 15:49

**「Background」** Gemini Helium is positioned as a faster, more token-efficient alternative to Gemini 4 Hydrogen, which Google introduced in November 2026 for agentic workflows. Google&\#x27;s documentation says Helium matches Hydrogen&\#x27;s top intelligence score at the default thinking level while using more than 40% fewer output tokens.

**「Impact」** Teams running high-volume or multi-step agent workloads can evaluate Helium against Hydrogen on their own tasks, since the claimed token and cost savings are Google&\#x27;s internal estimates rather than measured results.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/">Introducing Gemini 4 Hydrogen for Agentic Workflows</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#Google Gemini`, `#inference efficiency`, `#AI pricing`, `#multi-agent systems`

---

## Financial News

<a id="item-finance-news-1"></a>
### [New York Fed&\#x27;s Williams says AI-driven demand may require higher rates](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 8.0/10

New York Fed President John Williams said Friday that AI-related investment and spending are creating a persistent demand shock that is pushing up consumer and business prices and will likely require somewhat higher interest rates. He did not specify a target rate, and said he expects inflation to cool in the years ahead as Fed policy becomes more restrictive and supply shocks fade.

rss · CNBC Finance · Dec 18, 19:54

**「Background」** Williams, who is also vice chair of the rate-setting Federal Open Market Committee, spoke a little more than a week after the committee voted unanimously to raise its benchmark rate by a quarter percentage point, the second such move since September. His view puts him at odds with the White House, where National Economic Council Director Kevin Hassett said the president believes supply-shock growth should allow rate cuts, noting the six-month CPI inflation rate was 1.9% while the full-year rate was 3.7% in November.

**「Impact」** Markets are pricing an 85% probability of another rate hike at the committee&\#x27;s January meeting, according to CME Group&\#x27;s FedWatch tool, which would raise borrowing costs for households and businesses if realized.

**Tags**: `#monetary policy`, `#Federal Reserve`, `#inflation`, `#artificial intelligence`, `#interest rates`

---

<a id="item-finance-news-2"></a>
### [Fed Weighs Overhaul or Removal of Its Rate &\#x27;Dot Plot&\#x27;](https://www.cnbc.com/2026/12/18/fed-dot-plot-interest-rate-projections-2027.html) ⭐️ 7.0/10

Federal Reserve Chairman Kevin Warsh is considering changes to or elimination of the Fed&\#x27;s dot plot and Summary of Economic Projections, with Warsh saying he expects communication changes in 2027 and task-force findings beginning at January policy meetings. Warsh has declined to submit his own projections since taking office in May, and Governor Michelle Bowman said she would not object to getting rid of the dots entirely.

rss · CNBC Finance · Dec 18, 17:11

**「Background」** The dot plot, introduced under Chairman Ben Bernanke in 2012, shows each Fed official&\#x27;s projected path for interest rates and is widely watched by investors as a guide to future policy; the broader projections also cover growth, inflation and unemployment.

**「Why It Matters」** Removing or reshaping the projections could shift how markets read rate guidance toward individual officials&\#x27; speeches and Warsh&\#x27;s news conferences, though the Fed has not decided on a replacement and former Cleveland Fed President Loretta Mester warned the projections&\#x27; value may not be easily replaced.

**Tags**: `#Federal Reserve`, `#Monetary Policy`, `#Interest Rates`, `#Central Bank Communication`, `#Economic Projections`

---