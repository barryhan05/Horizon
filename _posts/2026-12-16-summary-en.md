---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 42 items, 12 important content pieces were selected

---

**Technology News**
1. [Researcher Publishes iOS Zero-Day After Apple Silence](#item-tech-news-1) ⭐️ 8.0/10
2. [Rtings Finds LG TV Firmware Referencing Its Tests](#item-tech-news-2) ⭐️ 7.0/10
3. [Anthropic and OpenAI Go SDKs add ~75 MB to binaries](#item-tech-news-3) ⭐️ 7.0/10
4. [Go Project Sets Self-Review Expectations for LLM-Assisted Contributions](#item-tech-news-4) ⭐️ 7.0/10
5. [ZRuby: An Experimental Ruby Implementation in Zig](#item-tech-news-5) ⭐️ 7.0/10
6. [Comma.ai Announces OpenPilot 1.0 End-to-End Driver-Assistance Release](#item-tech-news-6) ⭐️ 7.0/10
7. [Fly Sprites 2.0 sandbox plugin for Datasette Agent](#item-tech-news-7) ⭐️ 7.0/10
8. [iOS 27.3 Reintroduces iCloud Private Relay IP Leak](#item-tech-news-8) ⭐️ 7.0/10
9. [Google Releases Gemini Decision 2 and Lyria 4 Models](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [Scaling Kimi K3.1 Pro with Disaggregated Inference on MI355X](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [New York Fed&\#x27;s Williams Signals More Rate Hikes, Flags AI as Persistent Inflation Driver](#item-finance-news-1) ⭐️ 8.0/10
2. [Nvidia stock halves in 49 trading days, erasing about $2.9 trillion in market value](#item-finance-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher Publishes iOS Zero-Day After Apple Silence](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

A researcher has publicly released an iOS zero-day, hosted on GitHub as &quot;hotd0g,&quot; after receiving no response from Apple. The disclosure claims that any app on an iPhone can potentially access data from other apps, including Apple Photos and Apple Files, without permissions or entitlements, and that Lockdown Mode, removing Shortcuts, or disabling Siri does not prevent it. The supplied material is a disclosure post rather than an independent technical analysis, so the vulnerability&\#x27;s full scope and whether App Store review would catch a malicious app remain unverified.

hackernews · edent · Dec 15, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50906571)

**「Background」** The disclosure concerns iOS app sandboxing, which normally restricts an app to its own container and to data it has been granted access to. The researcher&\#x27;s repository describes a bookmark-based mechanism that resolves a bookmark and returns a URL with a sandbox extension, while AppleInsider reports that the flaw, called Hotd0g, lets malicious iPhone and iPad apps access and modify other apps&\#x27; private data and that the researcher says he notified Apple nearly five months earlier.

**「Impact」** If the claim holds, iOS users could face cross-app data exposure from an installed app with no permission prompt, and the researcher&\#x27;s stated mitigations do not include a reliable user-side fix beyond avoiding sensitive data on the device. Developers and security teams should treat the report as unconfirmed until Apple or independent researchers reproduce it.

**「Community Discussion」** The researcher defended releasing the bug without follow-up messages, arguing Apple has had enough time and resources to handle bug bounty reports. Commenters debated whether Apple should pay the bounty and apologize, compared the disclosure to historical vulnerability publication, and questioned why Apple has not responded publicly; one commenter also linked the issue to broader dissatisfaction with Siri and Apple&\#x27;s AI efforts.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm / hotd 0 g · GitHub</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-day disclosure`, `#Apple`, `#bug bounty`, `#mobile security`

---

<a id="item-tech-news-2"></a>
### [Rtings Finds LG TV Firmware Referencing Its Tests](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings reported that LG TV firmware contained code that detected its test content and altered behavior, and LG subsequently issued firmware version 43.22.38 on December 1. Rtings said it tested the update and that it appears to fix judder when playing real-world content, and that the judder function no longer references Rtings. The SDR brightness and white balance functions in the firmware still reference Rtings, and Rtings said it will retest judder on the affected TVs and update its reviews.

hackernews · zdw · Dec 16, 00:26 · [Discussion](https://news.ycombinator.com/item?id=50912948)

**「Background」** Rtings is a third-party review lab whose TV evaluations include motion-judder and upscaling tests. The report says firmware from LG, Samsung, TCL, and Hisense contained references to Rtings test patterns, with LG&\#x27;s code detecting the judder test and correcting motion only for it; LG later issued firmware 43.22.38, which Rtings says fixed judder for real-world content and removed the Rtings reference from the judder function, though SDR brightness and white-balance functions still reference Rtings.

**「Impact」** The finding means Rtings&\#x27; published results for the affected LG TVs may not reflect general playback behavior, so readers relying on those reviews should check for the retest and updated scores. It also raises a compatibility concern for other reviewers: firmware that special-cases a specific test lab&\#x27;s content can make benchmark results diverge from real-world performance.

**「Community Discussion」** Several commenters argued that the Rtings tests themselves are flawed, with LiamPowell and bawolff saying the judder test rewards behavior that is objectively wrong for the input signal, while others said cheating is still not justified. Commenters also debated whether such test-specific behavior could amount to fraud and asked why the TV can handle a 25 fps rate when it recognizes the test video but not in general.

<details><summary>References</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Busted-LG-TV-knows-when-it-s-being-tested-only-fixes-stuttery-motion-for-Rtings-test.1479829.0.html">Busted: LG TV knows when it&#x27;s being tested, only fixes ...</a></li>
<li><a href="https://videocardz.com/newz/rtings-discovers-tv-firmware-designed-to-recognize-its-review-test-patterns">RTINGS discovers TV firmware designed to recognize its review ...</a></li>
<li><a href="https://cybernews.com/tech/tv-firmware-gaming-rtings-performance-benchmarks/">TV firmware benchmark tweaks found by RTINGS | Cybernews</a></li>

</ul>
</details>

**Tags**: `#benchmarking`, `#consumer-hardware`, `#firmware`, `#industry-ethics`, `#display-technology`

---

<a id="item-tech-news-3"></a>
### [Anthropic and OpenAI Go SDKs add ~75 MB to binaries](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

A developer&\#x27;s analysis found that including the Anthropic and OpenAI Go SDKs added roughly 75 MB to a binary, tracing the bloat to disabled dead-code pruning. The analysis identified \`html/template\`, gRPC&\#x27;s \`x/net/trace\`, and reflection as contributors to the pruning failure. An OpenAI maintainer responded that the team cut 20% off the binary size after the post and is evaluating further reductions, including a Responses API endpoint-only package.

hackernews · jo3\_l · Dec 15, 16:19 · [Discussion](https://news.ycombinator.com/item?id=50906767)

**「Background」** Go&\#x27;s linker normally removes unreachable methods, but certain dependencies can disable that pruning and retain code that would otherwise be discarded. The developer&\#x27;s investigation traced the bloat in binaries importing the Anthropic and OpenAI Go SDKs to this mechanism, including dependencies such as \`html/template\`, gRPC&\#x27;s \`x/net/trace\`, and reflection.

**「Impact」** Go developers shipping desktop or CLI applications that depend on these SDKs may see substantially larger binaries unless they avoid the SDKs or work around the pruning blockers. The OpenAI maintainer&\#x27;s 20% reduction is a reported result from a specific commit, not a guarantee for all builds.

**「Community discussion」** One commenter reported keeping a Go desktop app that includes both SDKs plus Gemini and other dependencies to about 30 MB per platform, and said \`html/template\` was only one of four things disabling method pruning, alongside gRPC&\#x27;s \`x/net/trace\` and a GUI framework&\#x27;s reflection. Other commenters argued for calling the REST APIs directly instead of using SDKs, citing a 4,331-line Go agent harness across seven providers that added about 0.2 MB, and reported similar install-size and feature-lag problems with the OpenAI Python and .NET SDKs.

**Tags**: `#Go`, `#SDK`, `#binary size`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-4"></a>
### [Go Project Sets Self-Review Expectations for LLM-Assisted Contributions](https://go.dev/blog/llm-era) ⭐️ 7.0/10

The Go project has stated that contributors must self-review and fully understand their contributions before asking maintainers to review code or bug reports, a policy aimed at LLM-assisted work. The expectation applies to all contributors and is framed as a review standard rather than a ban on AI tools. No enforcement mechanism or effective date was specified in the available material.

hackernews · technics256 · Dec 15, 14:53 · [Discussion](https://news.ycombinator.com/item?id=50905666)

**「Background」** The Go team published the policy on its blog on 14 December 2026, framing it as expectations for LLM-generated contributions to Go. The stated requirement is that contributors self-review and fully understand their code or bug reports before asking maintainers to review them.

**「Impact」** Contributors using LLMs will need to verify and be able to explain their changes before submitting them, and maintainers may redirect submissions that do not meet that bar. The policy does not prohibit AI assistance, but it shifts the burden of validating generated code onto the author.

**「Community Discussion」** Commenters largely called the stance reasonable, with one arguing that assuming good faith means maintainers may still spend time reviewing low-quality submissions before they can be identified. Others questioned how the expectation could be enforced, suggesting that reputational systems may be needed, and one commenter noted a split between AI-skeptical foundational infrastructure projects and user-facing applications that rely heavily on generated code.

<details><summary>References</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>
<li><a href="https://go.dev/blog/">The Go Blog - The Go Programming Language</a></li>

</ul>
</details>

**Tags**: `#open source`, `#Go`, `#LLM-assisted coding`, `#code review`, `#developer policy`

---

<a id="item-tech-news-5"></a>
### [ZRuby: An Experimental Ruby Implementation in Zig](https://github.com/tenderlove/zruby) ⭐️ 7.0/10

Aaron Patterson \(tenderlove\) has published ZRuby, an experimental Ruby implementation written in Zig, which he describes as a hobby project. Community discussion notes that the implementation combines a C parser with a garbage collector written in Rust, and Patterson says he posted a roadmap on the Zig forum and plans to write more in depth over the holiday break. No performance results or adoption are reported.

hackernews · ksec · Dec 15, 15:31 · [Discussion](https://news.ycombinator.com/item?id=50906148)

**「Background」** ZRuby is an experimental Ruby implementation written in Zig by Aaron Patterson \(tenderlove\), who described it in the discussion as a hobby project. According to the project&\#x27;s README, it targets Ruby master \(currently 4.1\) and is built on the Prism parser and the MMTk garbage collector, which explains the mixed-language architecture commenters noted.

**「Community Discussion」** Commenters highlighted the mixed-language architecture, with one noting the unusual combination of a Zig implementation, a C parser, and a Rust garbage collector. Another suggested a strategy of supporting most Ruby features while replacing the slowest ones with faster alternatives and tooling to port existing code, and a third asked whether SBCL&\#x27;s optimized code generation had been considered.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/tenderlove/zruby">GitHub - tenderlove/zruby: A Ruby implementation in Zig</a></li>
<li><a href="https://www.indiekings.com/2026/12/zruby-tenderlove-explained.html">zruby: Aaron Patterson&#x27;s Ruby Implementation in Zig, Explained</a></li>

</ul>
</details>

**Tags**: `#ruby`, `#zig`, `#language-implementations`, `#open-source`, `#compilers`

---

<a id="item-tech-news-6"></a>
### [Comma.ai Announces OpenPilot 1.0 End-to-End Driver-Assistance Release](https://blog.comma.ai/openpilot1.0/) ⭐️ 7.0/10

Comma.ai has announced OpenPilot 1.0, an end-to-end learned driver-assistance release that the company says was trained on 10 million minutes of human driving. The announcement is a vendor claim rather than an independently measured result, and the supplied source provides no release date, supported-vehicle list, or safety data. Community discussion focused on whether the training-data scale is sufficient for edge cases and on the project&\#x27;s safety record.

hackernews · aghuang · Dec 15, 19:14 · [Discussion](https://news.ycombinator.com/item?id=50909348)

**「Background」** OpenPilot 1.0 arrives ten years after the launch of openpilot 0.1 alpha, according to comma.ai&\#x27;s announcement. The release notes say it introduces end-to-end longitudinal planning and ships two driving models: Springbok, a large model for devices equipped with a chestnut, and Scarab, a smaller on-device model.

**「Safety and deployment concerns」** NHTSA opened a formal Preliminary Evaluation on September 24, 2026, into comma.ai&\#x27;s aftermarket driver-assistance devices after five crashes in which openpilot-equipped vehicles struck stopped or slow-moving vehicles in their own lane; two crashes killed three people. Users and prospective buyers should treat the 1.0 release as a driver-assistance system requiring active supervision, not as evidence that the earlier crash pattern has been resolved.

**「Community Discussion」** One commenter reported using Comma hardware for about six years across three hardware versions and said it had saved hundreds of hours of boring driving, while another described it as a major quality-of-life improvement for stop-and-go freeway commuting compared with their car&\#x27;s lane-keeping and adaptive cruise control. A different commenter argued that 10 million minutes is not enough training data to cover edge cases, and another raised concern about the project&\#x27;s safety record, citing an NHTSA document and claiming at least two crashes and three fatalities. A further suggestion was to position the system as a driving coach for learners rather than as a fully autonomous driver.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>
<li><a href="https://blog.comma.ai/1.0release/">openpilot 1 . 0 : Release Notes - comma . ai blog</a></li>
<li><a href="https://electrek.co/2026/09/24/comma-ai-openpilot-nhtsa-investigation-crashes/">NHTSA investigates comma . ai &#x27;s openpilot over 5 crashes ... | Electrek</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#autonomous-driving`, `#machine-learning`, `#embedded-systems`, `#safety`

---

<a id="item-tech-news-7"></a>
### [Fly Sprites 2.0 sandbox plugin for Datasette Agent](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Simon Willison published a demo video for datasette-agent-sandbox-sprites, a new open-source plugin that uses Fly.io&\#x27;s Sprites 2.0 sandboxing product to give Datasette Agent sandboxed code execution. The plugin is the first backend for a planned general datasette-agent-sandbox abstraction, and the demo targets tasks that SQL alone cannot express, such as importing arbitrary data and running data cleanup operations. Fly.io released Sprites 2.0 the same day; Willison notes that Fly.io has sponsored his work in the past but that he was not compensated for this video.

rss · Simon Willison · Dec 15, 23:54

**「Background」** Fly.io&\#x27;s Sprites are Linux microVM environments for AI agents, offered as persistent or disposable machines with checkpoint and restore support. Simon Willison had previously written about Sprites in January, and the new plugin is the first backend for his planned general datasette-agent-sandbox abstraction.

**「Impact」** Datasette Agent users who need to import arbitrary data or run cleanup operations beyond SQL can now route that code through a Sprites 2.0 sandbox via the plugin, while the planned datasette-agent-sandbox abstraction leaves room for additional execution backends.

<details><summary>References</summary>
<ul>
<li><a href="https://fly.io/sprites/">Sprites by Fly.io | Linux computers for agents</a></li>

</ul>
</details>

**Tags**: `#sandboxing`, `#Datasette`, `#AI agents`, `#open source`, `#Fly.io`

---

<a id="item-tech-news-8"></a>
### [iOS 27.3 Reintroduces iCloud Private Relay IP Leak](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

Security researchers Mysk report that iOS 27.3 brings back a previously fixed iCloud Private Relay flaw in which WebTransport bypasses the relay and connects directly, exposing users&\#x27; IP addresses. The change was intended to make WebTransport honor proxy settings, failing the connection when no compatible proxy exists rather than bypassing it, but it also bypassed Private Relay. Mysk speculate that part of the original fix never landed in the branch handling proxy configuration changes.

telegram · zaihuapd · Dec 15, 13:39

**「Background」** iCloud Private Relay is Apple&\#x27;s privacy feature that routes eligible traffic through relays so websites cannot see a user&\#x27;s real IP address. According to CNET, the WebTransport leak was originally fixed in iOS 26.6.1, and the current report says iOS 27.3 has reintroduced it.

**「Impact」** Users relying on iCloud Private Relay for IP-address privacy on iOS 27.3 may have their addresses exposed to sites that use WebTransport, so those users should treat the feature as unreliable until Apple addresses the regression.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnet.com/tech/mobile/ios-27-3-icloud-private-relay-leak/">iOS 27.3 Springs a Familiar Leak: iCloud Private Relay Not ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#privacy`, `#iOS`, `#networking`, `#Apple`

---

<a id="item-tech-news-9"></a>
### [Google Releases Gemini Decision 2 and Lyria 4 Models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 7.0/10

Google released Gemini Decision 2, a decision-focused model that improves multimodal and long-context judgment accuracy and reduces batch evaluation time. According to the source, its score on the Artificial Analysis decision index rose from 66 to 79, and API end-to-end latency fell to 120–170 ms. A single request can evaluate hundreds of questions against the same material, with shared input billed once at $0.10 per million input tokens and output free. Google also launched Lyria 4, a music model that plans tempo, instrumentation, and lyrics along a timeline before generating 45-second to 5-minute songs at 48 kHz, and supports conversational edits such as rewriting a lyric, replacing one instrument, re-arranging accompaniment while keeping the original vocal, or extending a 15-second hum into a full song.

telegram · zaihuapd · Dec 16, 05:08

**「Background」** Gemini Decision 2 is the successor to Gemini Decision 1, which Google says it outperforms on the Artificial Analysis Decision Index while keeping the same $0.10 per million input tokens pricing. The new model is available in Google AI Studio and Gemini for business, with native support for text, image, audio, video, and PDF inputs.

**「Impact」** For developers, Gemini Decision 2&\#x27;s shared-input billing and lower latency make large multi-question evaluations against one document cheaper and faster, while Lyria 4&\#x27;s localized editing avoids regenerating an entire track for small changes.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2 : A frontier decision model</a></li>

</ul>
</details>

**Tags**: `#Google`, `#Gemini`, `#AI models`, `#multimodal`, `#music generation`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Scaling Kimi K3.1 Pro with Disaggregated Inference on MI355X](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · Dec 16, 00:00

**「Background」** Serving a 2.8T-parameter hybrid MoE model like Kimi K3.1 Pro for multi-turn agentic workloads is a TCO problem: long 100K+ token histories must be replayed across many tool-use turns while generation stays fast. On a single 8-GPU MI355X node, prefill and decode share one parallelism layout and HBM pool, which strands compute at low concurrency and exhausts KV capacity under heavy multi-turn load.

**「Solution」** The authors move to multi-node disaggregated inference in vLLM, separating prefill and decode pools so each phase gets its own parallelism and memory strategy. Prefill nodes run TP8 with 8-way decode context parallelism \(DCP8\) and MegaMoE EP8, while decode specializes into a low-ITL regime \(DCP1, draft K=7, persistent FlyDSL MonoKernels\) and a throughput regime \(DCP8, K=4, fused kernels\). A same-rail MoRI-IO handoff converts sequence-sharded prefill KV into replicated decode KV, and an intra-node xGMI broadcast fans out the shards. Against single-node MI355X, the five recipes lift per-GPU throughput and tokens/$ by +21.9% to +48.4% at overlapping interactivity points, reaching 63.08M tokens/$ at 2P3D c264 \(55.2 tok/s/user\) and 335.3 tok/s/user at 1P1D c8. A shared host-DRAM tier of ~1.8 TB per node \(~9 TB in 2P3D\) supplies 62.2% of queried prefill tokens at c264, paired with Shortest-Prefill-First admission and load-aware routing. On the prefill side, removing TP collectives around MegaMoE EP8 and enabling Large-M 4-bit MXFP4 turned an 11% slowdown into a −14.7% median wall-time reduction on a 128K benchmark, while HBM deduplication preserved 44.73 GiB \(P\) and 72.60 GiB \(D\) available KV per GPU at 0.95 memory utilization. The authors note the evidence is concentrated on one model, hardware stack, and synthetic AgentX workload, with component numbers from controlled A/Bs rather than the full-stack sweeps.

**「Takeaway」** Decoupling prefill and decode across nodes lets each phase use the parallelism, KV strategy, and kernel specialization its workload regime demands, and the authors argue that co-designing collective removal with HBM capacity recovery and host-memory offload is what turns disaggregation into a real tokens/$ gain on MI355X.

**Tags**: `#disaggregated-inference`, `#vLLM`, `#AMD-MI355X`, `#KV-cache`, `#MoE-parallelism`

---

## Financial News

<a id="item-finance-news-1"></a>
### [New York Fed&\#x27;s Williams Signals More Rate Hikes, Flags AI as Persistent Inflation Driver](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 8.0/10

New York Fed President John Williams said Tuesday that further interest-rate increases are likely next year, projecting unemployment falling to 3.75% and inflation returning to the Fed&\#x27;s 2% target by 2029. He also said pricing pressures from the AI boom have become a persistent inflation driver.

rss · CNBC Finance · Dec 15, 20:34

**「Background」** His remarks came less than a week after the Federal Open Market Committee approved a quarter-percentage-point rate hike, bringing the central bank&\#x27;s key overnight borrowing rate to a range of 4% to 4.25%, with officials indicating at least two more increases ahead in 2027.

**「Impact」** Markets are pricing in a high probability of another quarter-point hike at the Fed&\#x27;s next meeting on Jan. 26-27, a signal that borrowers and investors may face higher rates in the near term.

**Tags**: `#monetary policy`, `#Federal Reserve`, `#interest rates`, `#inflation`, `#artificial intelligence`

---

<a id="item-finance-news-2"></a>
### [Nvidia stock halves in 49 trading days, erasing about $2.9 trillion in market value](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 8.0/10

Nvidia closed at $119.22 on December 15, down 50.17% from its October 6 record close of $239.24 in 49 trading days, according to Dow Jones Market Data, erasing about $2.9 trillion in market value.

telegram · zaihuapd · Dec 16, 01:46

**「Background」** The stock is at its lowest close since May 9, 2025, and has fallen more than 36% so far in 2026, the second-largest decline among Philadelphia Semiconductor Index components.

**Tags**: `#Nvidia`, `#semiconductors`, `#US equities`, `#market selloff`, `#AI stocks`

---