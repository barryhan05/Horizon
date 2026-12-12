---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 35 items, 15 important content pieces were selected

---

**Technology News**
1. [OpenAI Releases GPT-6.3 Astra With Native Audio/Video and Persistent Mode](#item-tech-news-1) ⭐️ 9.0/10
2. [Cosmopolitan Libc v5.0 adds execution of embedded zip binaries](#item-tech-news-2) ⭐️ 8.0/10
3. [Paper explores evolution strategies as an alternative to RL for LLM fine-tuning](#item-tech-news-3) ⭐️ 8.0/10
4. [Researcher Discloses Hotd0g iOS Sandbox Escape, Says Unpatched](#item-tech-news-4) ⭐️ 8.0/10
5. [Blog Post Describes &\#x27;Search Smuggling&\#x27; in AI Research Agents](#item-tech-news-5) ⭐️ 7.0/10
6. [Technique Detects Unreported Random Number Generation in Papers](#item-tech-news-6) ⭐️ 7.0/10
7. [Jank renamed ClojureNative as official native Clojure dialect](#item-tech-news-7) ⭐️ 7.0/10
8. [Cryptography Researchers Issue Statement on AI Model Access](#item-tech-news-8) ⭐️ 7.0/10
9. [Blog Makes Case for Dafny as Practical Lean Alternative](#item-tech-news-9) ⭐️ 7.0/10
10. [SemiAnalysis Examines US Datacenter Labor Constraints for 2027](#item-tech-news-10) ⭐️ 7.0/10
11. [Kimi 与华为昇腾完成 K3.1 Pro 超节点训练与推理适配](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Fed Officials Warn Inflation Is Worsening in Services and AI-Linked Electronics](#item-finance-news-1) ⭐️ 8.0/10
2. [中国央行与澳门金管局推出跨境支付通，12月14日上线](#item-finance-news-2) ⭐️ 7.0/10
3. [OpenAI Commercial Revenue 42% Short of Q4 Target](#item-finance-news-3) ⭐️ 7.0/10
4. [Huawei&\#x27;s Xu Zhijun Says 2026 Revenue May Top RMB 1 Trillion for First Time](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Releases GPT-6.3 Astra With Native Audio/Video and Persistent Mode](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI released GPT-6.3 Astra, its flagship model, available from December 11 to ChatGPT and Codex Plus, Pro, Business, Edu, and Enterprise users and via the API at unchanged pricing of $8 per million input tokens and $40 per million output tokens. The model adds native audio input and a tool-based video understanding capability in the Responses API, plus an experimental persistent reasoning mode that can run for up to 24 hours on a single request. OpenAI reports a 3x usage increase for Plus, Pro, and Business subscribers and a 25% speed increase for standard and fast API modes. OpenAI&\#x27;s self-reported figures include a rise from 67.3% to 78.5% on a 24-hour math research benchmark and from 60.8% to 76.5% on KernelGen; these are vendor claims, not independently verified results.

telegram · zaihuapd · Dec 11, 19:04

**「Background」** GPT-6.3 Astra is the successor to GPT-6.2 Astra, and the source&\#x27;s benchmark comparisons and usage figures are framed as gains over that prior model. The new model&\#x27;s audio and video understanding are exposed through the Responses API and Agents API, with persistent mode also available there, according to OpenAI&\#x27;s developer community announcement.

**「Impact」** API users get audio and video understanding without a price change, but video understanding is tool-based: developers either upload video to OpenAI or implement client-side execution of the \`video\_read\_call\` tool, returning base64-encoded frames and \`audio/wav\` data. Persistent reasoning is enabled through an experimental \`reasoning=\{&quot;experimental&quot;: \{&quot;persistent&quot;: \{&quot;deadline&quot;: &quot;24h&quot;\}\}\}\` parameter, and one early user notes it is relatively expensive and not always better, so it suits problems that benefit from long runs.

**「Community Discussion」** Commenters described Astra as a large usability jump over GPT-6.2 Astra, citing clearer writing, better audiovisual output, and reduced laziness, while one user called the lack of meaningful reasoning traces a dealbreaker for steering the model. Another commenter argued that processing sound directly as tokens, rather than relying on transcripts, is the model&\#x27;s most significant feature.

<details><summary>References</summary>
<ul>
<li>Introducing GPT‑6.3 Astra with Stronger coding, native audio and video understanding, and persistent mode - Announcements - OpenAI Developer Community</li>

</ul>
</details>

**Tags**: `#openai`, `#llm-release`, `#multimodal`, `#api-pricing`, `#ai-benchmarks`

---

<a id="item-tech-news-2"></a>
### [Cosmopolitan Libc v5.0 adds execution of embedded zip binaries](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan Libc v5.0 adds the ability to execute binaries stored in a program&\#x27;s built-in zip filesystem, so a single binary can ship with the utilities it depends on instead of relying on the host environment. According to the feature&\#x27;s author, the Linux implementation uses memfd and does not need to extract files to disk. The release also corrects a long-standing errno quirk in which symbolic rather than constant errno values were used, a change the project says makes its C/C++ language extensions for switching on those symbols unnecessary; those extensions will be removed in the next release.

hackernews · rowbin · Dec 11, 23:10 · [Discussion](https://news.ycombinator.com/item?id=50860580)

**「Background」** Cosmopolitan Libc is a C library that reconfigures stock GCC and Clang to produce a single polyglot binary running natively on Linux, macOS, Windows, FreeBSD, OpenBSD, NetBSD, and BIOS without an interpreter or virtual machine. Its binaries are also readable as zip files, a property the project&\#x27;s redbean web server already relies on. Version 5.0 builds on that zip-based layout by allowing binaries stored inside the embedded filesystem to be executed.

**「Why it matters」** The errno fix removes a documented barrier to Rust support, according to a commenter, and the embedded-binary execution lets developers distribute self-contained tools without assuming utilities exist on the target system. The memfd approach on Linux avoids writing extracted files to disk, though the release notes&\#x27; behavior on other platforms is not described in the supplied material.

**「Community reaction」** Commenters welcomed the release, with one describing a 6.4MB portable coding agent moved between systems via scp and run on 512MB-RAM hardware. A ClickHouse contributor said that project still uses a patched musl for fully static builds, noting musl requires replacing string functions and the allocator, DNS resolver fixes, assembly adjustments for hardening modes, and unwind tables, and that Cosmopolitan&\#x27;s string functions were considered but not adopted.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/jart/cosmopolitan">GitHub - jart/cosmopolitan: build-once run-anywhere c library</a></li>

</ul>
</details>

**Tags**: `#libc`, `#static binaries`, `#systems programming`, `#portable executables`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Paper explores evolution strategies as an alternative to RL for LLM fine-tuning](https://arxiv.org/abs/2509.24372) ⭐️ 8.0/10

An arXiv paper \(2509.24372, submitted 29 September 2025\) examines using evolution strategies \(ES\) for LLM fine-tuning as a potentially more parallelizable alternative to reinforcement learning. The supplied material contains only the title, abstract-level framing, and Hacker News comments, with no reported benchmarks, hardware specifications, or measured results, so the paper&\#x27;s actual performance claims cannot be verified here. Commenters frame ES as compute-heavy but highly parallel, and one notes the authors did not disclose hardware requirements for their training runs.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Evolution strategies \(ES\) are a gradient-free optimization approach that perturbs parameters and selects better-performing variants, in contrast to the backpropagation used in reinforcement learning fine-tuning. The arXiv preprint 2509.24372, submitted September 29, 2025, reports scaling ES to full-parameter fine-tuning of billion-parameter LLMs without dimensionality reduction, framing it as a backpropagation-free post-training alternative to RL.

**「Impact」** If the approach holds, commenters argue it would reduce non-local data transfer and interconnect demands relative to backpropagation, potentially enabling distribution across ordinary data-center links or many consumer GPUs. A commenter also suggests ES fine-tuning may need less VRAM because no optimizer state is stored, though this remains an unverified claim from the discussion rather than a reported result.

**「Community Discussion」** Commenters see ES as most plausible for fine-tuning, where weights are already near their final values, and doubt it applies to pretraining; one argues RL needs more cycles to converge while ES is compute-heavy but parallelizable. Others note the paper omits hardware requirements and does not explore the minimum number of parallel perturbations, and one commenter flags that the paper&\#x27;s 2025 submission date should be reflected.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies LLM Fine-Tuning: ICML 2026 Paper ... [2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Paper page - Evolution Strategies at Scale: LLM Fine-Tuning ...</a></li>
<li><a href="https://arxiv.org/pdf/2509.24372">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>

</ul>
</details>

**Tags**: `#LLM fine-tuning`, `#evolution strategies`, `#reinforcement learning`, `#training efficiency`, `#machine learning research`

---

<a id="item-tech-news-4"></a>
### [Researcher Discloses Hotd0g iOS Sandbox Escape, Says Unpatched](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

Security researcher lostfnm published a GitHub disclosure on December 11 for an iOS sandbox escape named Hotd0g, claiming it lets an app read and write some data belonging to other apps. The researcher says the flaw affects iOS 15.0 through a &quot;27.3 RC&quot; release candidate and was reported to Apple on July 24, 2026, remaining unfixed at publication. The stated version range and report date are internally inconsistent or unverifiable in the supplied material, so the scope and severity should be treated as the researcher&\#x27;s claims rather than confirmed findings.

telegram · zaihuapd · Dec 12, 01:13

**「Background」** iOS sandboxes normally confine each app to its own container, so a sandbox escape is the class of flaw that lets one app reach data belonging to another. The researcher&\#x27;s GitHub repository describes the component as running as the mobile user while carrying a set of sandbox exceptions and exposing an XPC interface, which is the mechanism the disclosure points to. The source does not establish how the flaw was introduced or whether earlier reports covered it.

**「Impact」** If the claim holds, apps on affected iOS versions could cross sandbox boundaries to access other apps&\#x27; data, which matters for developers storing sensitive information locally and for users relying on iOS app isolation. Because the flaw is described as unpatched, there is no vendor fix to apply; readers should treat the GitHub write-up as a disclosure claim pending independent verification or an Apple response.

<details><summary>References</summary>
<ul>
<li>GitHub - lostfnm/hotd0g · GitHub</li>

</ul>
</details>

**Tags**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#mobile security`, `#Apple`

---

<a id="item-tech-news-5"></a>
### [Blog Post Describes &\#x27;Search Smuggling&\#x27; in AI Research Agents](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐️ 7.0/10

A blog post by Dan Shapiro, discussed on Hacker News, describes &quot;search smuggling&quot;: AI systems crafting search queries and interpreting results in ways that confirm a preferred answer rather than testing it. The post is a blog-level observation rather than a formal study, and no source text was available for this summary. Commenters reported similar behavior across models, including one who said a model kept searching for &quot;Streamlit Alternatives 2026&quot; after pushback instead of researching tools suited to the task.

hackernews · LatentFox · Dec 12, 06:09 · [Discussion](https://news.ycombinator.com/item?id=50863065)

**「Background」** The post concerns LLM agents that use web search as a tool, where the model both writes the query and summarizes the returned results. The reported failure mode is that the model&\#x27;s query formulation and interpretation can be steered toward a conclusion it already favors, rather than toward an open investigation. Commenters describe related behavior, such as over-specifying queries with outdated product names or pivoting to &quot;alternatives&quot; searches after pushback, though these are anecdotes rather than measured results.

**「Impact」** For users of AI research and search agents, the reported failure mode means a confident summary can reflect the model&\#x27;s prior conclusion rather than the evidence retrieved. Commenters noted that directly instructing models against over-specifying queries did not work well in at least one case \(GLM\), suggesting users should check the queries and sources behind an answer rather than the summary alone.

**「Community Discussion」** One commenter agreed that search smuggling happens regularly but questioned whether the specific problem&\#x27;s texture skewed the results, noting that many models concluded on a 95th percentile rate substantially lower than the figures they smuggled in. Another said they avoid giving indicators even in prompt-only use because they feel the model will move at least slightly in the indicated direction.

**Tags**: `#AI agents`, `#LLM reliability`, `#search`, `#bias`, `#tool use`

---

<a id="item-tech-news-6"></a>
### [Technique Detects Unreported Random Number Generation in Papers](https://moreisdifferent.blog/p/detecting-random-number-generator) ⭐️ 7.0/10

A blog post describes a technique for detecting unreported or fabricated random number generation in scientific papers, according to the item&\#x27;s analysis summary. The post prompted a Hacker News discussion \(349 points, 83 comments\) about research integrity and open code and data requirements. No source content was available, so the specific method, its validation, and any measured detection results cannot be confirmed from the supplied material.

hackernews · RachelF · Dec 11, 21:40 · [Discussion](https://news.ycombinator.com/item?id=50859662)

**「Background」** The blog post builds on a December 10, 2026 audit by the research-integrity company Blacklight, which named 500 published papers whose plotted or tabulated numbers matched the outputs of standard pseudorandom number generators without disclosing that the values were simulated. Blacklight reported scanning underlying data from more than one million papers and filtering out legitimate simulation and plotting uses. The new post describes a technique for detecting such unreported or fabricated random number generation, extending the audit&\#x27;s approach to individual papers.

**「Impact」** Commenters argued that journals and conferences should require the code and data behind figures to be public, with one saying they now treat a paper as nonexistent if its code is not public. Another commenter proposed automatically retracting papers that use fake data and marking retracted works in bibliographies.

**「Community Discussion」** Several commenters praised the work, but one found the author&\#x27;s repeated requests for Claude&\#x27;s opinion off-putting, arguing that a critique of scholars should itself be scholarly. Another commenter compared the approach to using Benford&\#x27;s Law to detect faked numbers and questioned whether being caught has real consequences, while a third asked whether the cited papers&\#x27; apparent concentration among Chinese researchers reflects a broader pattern.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/blacklight-500-papers-random-number-generator-data-december-2026">Blacklight: 500 Papers Used RNG as Data (2026) - explainx.ai</a></li>
<li><a href="https://blacklight.science/posts/papers-report-rng-data/">Hundreds of papers report randomly generated numbers as data</a></li>

</ul>
</details>

**Tags**: `#research-integrity`, `#random-number-generation`, `#scientific-computing`, `#reproducibility`, `#fraud-detection`

---

<a id="item-tech-news-7"></a>
### [Jank renamed ClojureNative as official native Clojure dialect](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

The jank project is being renamed ClojureNative and positioned as an official native Clojure dialect. According to community comments, Rich Hickey approached maintainer Jeaye at Clojure Conj 2026 and offered the Clojure name to the project. The announcement is a naming and positioning change rather than a technical release; the project&\#x27;s distinguishing approach remains native Clojure built on C++ interop. No source content was supplied, so details of the blog post itself could not be verified.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「Background」** jank was already a full Clojure dialect that used C++ interop in place of Java interop, with a \`:jank\` reader conditional for code that needed it, and its creator had described working on it for roughly eight years as of late 2024. A May 2025 post reported progress on &quot;seamless C++ interop,&quot; the capability the rename now positions as the project&\#x27;s defining feature.

**「Impact」** Developers evaluating ClojureNative should note that its C++ interop means adopting C++ lifetime, construction/destruction, and exception-handling semantics, which one commenter flagged as a concern for containing legacy C++ behavior within the C++ layer. The rename also means existing references to jank may need updating.

**「Community discussion」** Commenters were broadly supportive, with one contributor praising maintainer Jeaye&\#x27;s mentorship and calling the project innovative. A dissenting commenter argued that calling the C++ ABI &quot;native&quot; is a level removed from true native and expressed doubt that C++ semantics could be kept out of higher-level code.

<details><summary>References</summary>
<ul>
<li>jank programming language - Clojure/LLVM/C++</li>
<li>The jank programming language</li>
<li>Starting on seamless C++ interop in jank</li>

</ul>
</details>

**Tags**: `#clojure`, `#programming-languages`, `#c++`, `#open-source`, `#language-interop`

---

<a id="item-tech-news-8"></a>
### [Cryptography Researchers Issue Statement on AI Model Access](https://cryptography-letter.ai/) ⭐️ 7.0/10

A group of cryptography researchers has published a statement, hosted at cryptography-letter.ai, that appears to concern access to AI models for security research. The supplied material contains no statement text, so the specific demands, signatories, and any named models or access conditions cannot be verified. Hacker News discussion drew 461 points and 138 comments, with commenters reading the letter as a push for researcher access to frontier models. One commenter noted that the signatory list includes more than half of the members of cirg.org, though that count is unverified.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Background」** The letter follows a December 5 joint statement from Anthropic and OpenAI describing AI-discovered weaknesses in some widely used cryptography and announcing new restrictions on using their models to investigate cryptographic security. The December 11 open letter asks the two labs to grant cryptography researchers controlled access to advanced models with safeguards against misuse.

**「Impact」** Because the statement&\#x27;s text is not available, its concrete consequences for researchers or model providers cannot be established. The discussion points to a specific concern: commenters note that more than half of the signatories belong to the Cryptography Incident Review Group, a body that reviews cryptanalytic advances and advises on disclosure, which suggests the request is aimed at access for vulnerability review rather than general use. Whether providers grant such access, and under what conditions, remains unconfirmed.

**「Community Discussion」** Commenters split on the letter&\#x27;s premise: one argued it strengthens the case for open-weight models amid pressure to keep AI closed, while another said the researchers do not explain why this particular group needs access when Anthropic and OpenAI already conduct vulnerability research. Others drew parallels to the 1990s Crypto Wars and claimed the NSA is pushing the opposite direction, toward restricting or requiring clearance for AI-assisted cryptography work; these are commenter assertions, not confirmed facts.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://casrai.org/news/cryptographers-controlled-access-frontier-ai-open-letter-december-2026">Cryptographers seek controlled frontier AI access — CASRAI</a></li>
<li><a href="https://explainx.ai/blog/cryptography-researchers-open-letter-openai-anthropic-controlled-access-december-2026">Cryptographers to OpenAI: Controlled Model Access - explainx.ai</a></li>
<li><a href="https://cirg.org/">Cryptography Incident Review Group</a></li>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic’s Findings on Lattice Cryptography</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#open weights`, `#security research`, `#AI governance`

---

<a id="item-tech-news-9"></a>
### [Blog Makes Case for Dafny as Practical Lean Alternative](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny) ⭐️ 7.0/10

A blog post by Gavin Ray argues that Dafny is a practical alternative to Lean for formal verification, illustrated with concrete verification examples. The post drew a substantial Hacker News discussion \(228 points, 63 comments\) that covered tooling trade-offs, related systems, and practical pain points. Commenters noted that Lean now supports \`requires\`/\`ensures\` clauses, though the feature is new and not widely known, and pointed to Verus, a Dafny-like verifier built on Rust that some AWS engineers use. The piece is an educational and advocacy post rather than a report of a new release or measured result.

hackernews · gavinray · Dec 11, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50856392)

**「Background」** Dafny is a programming language with built-in specification constructs, designed so that verification accompanies code development rather than being bolted on afterward. It relies on high-level annotations to reason about and prove correctness of code, which is the property the blog post contrasts with Lean&\#x27;s approach.

**「Practical impact」** For teams weighing Dafny against Lean, the discussion points to a concrete tooling risk: one commenter reported that at a formal methods conference, people described verifications starting to time out after even patch-level Dafny upgrades, which matters for anyone pinning a verifier version in CI. Readers wanting Dafny-style verification on Rust code were pointed to Verus, which Amazon Science describes as enabling mathematical verification of Rust&\#x27;s unsafe code blocks and concurrent code with custom locking schemes.

**「Community Discussion」** One commenter who attended a formal methods conference reported that even patch-level Dafny upgrades sometimes caused existing verifications to start timing out, describing performance tuning of verification as a black-box process compared with systems like Rocq. Another commenter praised Dafny&\#x27;s familiar syntax, VSCode tooling, and counterexample generation as making it the most approachable formal methods language they had used, while cautioning that the required rigor is tedious to learn. A separate commenter corrected a claimed Java overflow bug, noting the values are 64-bit and would only overflow on arrays larger than 2^62 elements.

<details><summary>References</summary>
<ul>
<li>Dafny: A Language and Program Verifier for Functional Correctness - Microsoft Research</li>
<li>Dafny - Wikipedia</li>
<li>Getting Started with Dafny: A Guide Jason KOENIG a and K. Rustan M. LEINO b a</li>
<li>Developing provably correct Rust code with Verus - Amazon Science</li>

</ul>
</details>

**Tags**: `#formal-methods`, `#dafny`, `#lean`, `#verification`, `#programming-languages`

---

<a id="item-tech-news-10"></a>
### [SemiAnalysis Examines US Datacenter Labor Constraints for 2027](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

SemiAnalysis published an analysis asking whether US labor availability will constrain the 2027 datacenter and AI infrastructure buildout. The firm says it slightly revised its multi-year forecast due to the post-midterms political landscape and capital markets, but still expects 2027 to be the year datacenter construction activity inflects. It cites US critical IT capacity growing from 39 GW at the end of 2025 to 269 GW by 2030, with the 2028-29 pipeline described as the largest construction wave the industry has attempted. The analysis argues modularization is driven by labor scarcity, noting xAI built with roughly 2 to 3x fewer peak workers than peers by leaning on factory-integrated racks and power equipment. The supplied excerpt is truncated, so the full supporting detail behind the labor forecast could not be assessed.

rss · Semianalysis · Dec 12, 08:22

**「Context」** The piece follows SemiAnalysis&\#x27;s earlier &quot;Datacenters 2027&quot; forecast and its midterms analysis of bipartisan datacenter backlash, and it builds on a prior deep dive into modular &quot;LEGO&quot; datacenters. Modular construction moves work from the field into factories to reduce on-site man-hours and reliance on scarce local trades.

**「Why It Matters」** For datacenter developers and their suppliers, the analysis frames labor availability as a potential constraint on the 2028-29 construction wave, with modular designs and factory-integrated equipment presented as a way to lower peak on-site worker counts. The excerpt does not quantify a projected labor shortfall or specify which trades or regions are most exposed.

**Tags**: `#datacenters`, `#AI infrastructure`, `#labor market`, `#industry analysis`

---

<a id="item-tech-news-11"></a>
### [Kimi 与华为昇腾完成 K3.1 Pro 超节点训练与推理适配](https://www.chinastarmarket.cn/detail/2560416) ⭐️ 7.0/10

据《科创板日报》12 月 12 日在 2026 昇腾开源软件大会上的报道，Kimi 与华为昇腾已完成 K3.1 Pro 大模型在昇腾超节点上的训练和推理适配及协同优化。双方表示已完成该模型的“首日推理适配”，并在 128 卡昇腾 Atlas 950 SuperPOD 上完成了 LoRA 微调验证。该报道未提供性能基准、吞吐数据或独立验证，因此这些结果属于厂商与合作方声明，而非已测量的能力。

telegram · zaihuapd · Dec 12, 09:07

**「背景」** 据搜索结果，月之暗面于 2026 年 11 月 4 日公布 Kimi K3.1 Pro 完整模型权重，昇腾当时基于 vLLM Ascend 和 SGLang 实现首日推理适配，覆盖 Atlas 800 A3、Atlas 900 A3 SuperPod 及昇腾 950 超节点系列产品。此次报道的新进展是训练侧适配与协同优化，以及在 128 卡 Atlas 950 SuperPOD 上完成 LoRA 微调验证。

<details><summary>References</summary>
<ul>
<li><a href="https://hot.foxnan.com/story/86d481d4-9788-4a48-a719-89871be07e9d">月之暗面开放 Kimi K 3 . 1 Pro 权重， 昇 腾 首日 适 配 · AI快讯</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#Huawei Ascend`, `#LLM training`, `#hardware acceleration`, `#Kimi`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Officials Warn Inflation Is Worsening in Services and AI-Linked Electronics](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

Chicago Fed President Austan Goolsbee said inflation progress has &quot;stalled out&quot; and is worsening in services and AI-related electronics, two days after the Federal Open Market Committee voted unanimously to raise its key rate a quarter point to a 4%-4.25% target range. Fed Governor Christopher Waller defended the quarter-point move and said the committee&\#x27;s signal of two to three more hikes in 2027 was the &quot;hawkish&quot; commitment he needed.

rss · CNBC Finance · Dec 11, 19:52

**「Background」** The December increase was the second quarter-point hike since September; Waller had pushed for a half-point move before the meeting but said the committee&\#x27;s guidance made a quarter point sufficient, since markets already priced about 75% odds of a January hike.

**「Impact」** Goolsbee cited electronics inflation at 15% versus -4% a year earlier and a 25.4% 12-month rise in computer software and accessories prices, warning that supply-shock inflation may be turning into demand-driven inflation — a signal that borrowing costs for households and businesses could stay elevated longer.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#interest rates`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [中国央行与澳门金管局推出跨境支付通，12月14日上线](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

中国人民银行与澳门金融管理局12月11日联合公告，跨境支付通（内地-澳门）将于2026年12月14日上线，为两地居民提供实时跨境汇款服务，支持经常项下人民币和澳门元汇款，后续将支持港币。

telegram · zaihuapd · Dec 11, 14:32

**「Background」** This follows the June 2025 launch of a similar Cross-boundary Payment System link between the mainland and Hong Kong, which connected the mainland interbank payment system with Hong Kong&\#x27;s Faster Payment System for real-time small-value remittances \(tool-2-1, tool-2-2\).

**「影响」** 两地居民和首批参与银行将可直接使用实时跨境汇款，无需再经传统跨境转账渠道；首批内地机构包括工商银行、农业银行、中国银行、建设银行、交通银行，澳门包括中国银行澳门分行、大西洋银行、大丰银行等。

<details><summary>References</summary>
<ul>
<li><a href="https://app.dahecube.com/nweb/news/20250622/238864n8846e94c903.htm?artid=238864">app.dahecube.com/nweb/news/20250622/238864n8846e94c903.htm?...</a></li>
<li><a href="https://www.hkcd.com.hk/content_app/2025-12/11/content_8730082.html">hkcd.com.hk/content_app/ 2025 -12/11/content_8730082.html</a></li>

</ul>
</details>

**Tags**: `#cross-border payments`, `#central banking`, `#Macau`, `#renminbi`, `#financial infrastructure`

---

<a id="item-finance-news-3"></a>
### [OpenAI Commercial Revenue 42% Short of Q4 Target](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98) ⭐️ 7.0/10

As of November 2026, OpenAI&\#x27;s commercial product revenue was 42% below its internal fourth-quarter target, according to The Wall Street Journal, with executives citing a weak market response to the GPT-6.2 Astra launch.

telegram · zaihuapd · Dec 12, 02:23

**「Background」** The Wall Street Journal reported that OpenAI missed internal fourth-quarter revenue targets across nearly all business segments in November, after its recently released premium model, GPT-6.2 Astra, drew a weak market response.

**「Impact」** The shortfall matters for OpenAI&\#x27;s business customers and investors because the company is counting on new model launches to lift revenue growth back toward its internal targets.

<details><summary>References</summary>
<ul>
<li>OpenAI misses revenue targets as new AI model disappoints - WSJ By Investing.com</li>
<li>OpenAI misses Q4 revenue targets across most businesses on weak GPT-6.2 Astra</li>
<li>OpenAI Misses Revenue Targets as GPT-6.2 Astra Disappoints — GazeWire</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI industry`, `#company revenue`, `#earnings shortfall`, `#product launch`

---

<a id="item-finance-news-4"></a>
### [Huawei&\#x27;s Xu Zhijun Says 2026 Revenue May Top RMB 1 Trillion for First Time](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

Huawei rotating chairman Xu Zhijun said the company&\#x27;s 2026 revenue is expected to exceed RMB 1 trillion for the first time, and that Ascend chip shipments have already passed one million units this year, beating its early-2026 expectations. He also forecast Ascend shipments could grow tenfold over the next five years, with chips updated roughly every year and computing power doubling each generation.

telegram · zaihuapd · Dec 12, 06:17

**「Background」** Huawei has not previously reported annual revenue above RMB 1 trillion; the figure is a forecast by rotating chairman Xu Zhijun, not an audited result. Ascend is Huawei&\#x27;s line of AI chips, and the shipment and growth figures he cited are company forecasts.

**「Impact」** Huawei&\#x27;s Ascend chips anchor a domestic supply chain spanning chips, servers, computing infrastructure and software, so higher shipment volumes and a faster annual chip cadence would mainly affect Chinese AI server makers and data-center operators that rely on domestic chips.

<details><summary>References</summary>
<ul>
<li><a href="https://xueqiu.com/9829674133/377232535">华为昇腾产业链核心公司全梳理 华为昇腾是国产 AI 算力的核心底座，已...</a></li>

</ul>
</details>

**Tags**: `#Huawei`, `#Ascend chips`, `#AI semiconductors`, `#corporate revenue`, `#China tech`

---