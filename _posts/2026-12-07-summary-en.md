---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean Proof Claims Resolution of Singularities](#item-tech-news-1) ⭐️ 8.0/10
2. [Tencent&\#x27;s Hy4 and HyProver Solve 65 of 140 Open Math Problems](#item-tech-news-2) ⭐️ 8.0/10
3. [Tianwen-2 completes first sampling of asteroid 2016HO3](#item-tech-news-3) ⭐️ 8.0/10
4. [DeepMind open-sources Formal Papers, a Lean 4 corpus of AI-generated paper formalizations](#item-tech-news-4) ⭐️ 8.0/10
5. [NSA Weighs Limits on AI Cryptography Research as Three Labs Pause Work](#item-tech-news-5) ⭐️ 8.0/10
6. [Interactive elliptic-curve discrete-log challenge draws debate on attack costs](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz, Labor Reach Preliminary Deal to Keep All German Plants](#item-finance-news-1) ⭐️ 7.0/10
2. [Nasdaq Launches 23/5 Trading Schedule](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean Proof Claims Resolution of Singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous Lean formalization claiming a proof of resolution of singularities in algebraic geometry has been posted on an IAS-affiliated page and discussed on Hacker News. The claim is unverified: the source is a single page with limited technical detail, and no independent confirmation or peer review is reported. Resolution of singularities in characteristic zero was proved by Heisuke Hironaka, work that earned him a Fields Medal, while the general problem has remained open for roughly 60 years according to community discussion. The identity of the author or authors is not disclosed.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Background」** Resolution of singularities asks whether every algebraic variety can be transformed into a non-singular variety, a central problem in algebraic geometry. Heisuke Hironaka proved a restricted version of the problem in characteristic zero, work that earned him a Fields Medal, while the general case—particularly in positive characteristic—has remained open. The current item is an anonymous Lean formalization claiming a full resolution, posted on an IAS-affiliated page without independent verification.

**「Verification burden」** Because the claim is unverified and the source is a single page, the practical consequence is that anyone relying on it must independently check the Lean 4 development \(toolchain leanprover/lean4:v4.33.1, Mathlib pinned at revision 0df444a360eaa60ab8c11dca51a86af692955474\) rather than treat the result as established. The GitHub announcement reportedly describes roughly 4.5 million lines compiled over several days and attributes the work to an anonymous sender, with Bhatt and Kollár not claiming mathematical contributions, so the formalization&\#x27;s correctness and provenance remain open questions for reviewers.

**「Community Reaction」** Commenters framed the claim as potentially groundbreaking, with one noting Hironaka&\#x27;s Fields Medal work covered only a restricted version of the problem. Another argued the more notable story would be an anonymous individual or group producing the result outside a major lab, given the likely inference costs, while others asked for context on why the result matters and pointed to an ongoing discussion on the Lean Prover Zulip.

<details><summary>References</summary>
<ul>
<li>Resolution of singularities - Wikipedia</li>
<li>Functoriality of Hironaka&#x27;s resolution of singularities - MathOverflow</li>
<li><a href="https://www.math.ias.edu/~bhatt/resolutions/overview.pdf">An overview of the Resolution Lean project: statements and ...</a></li>
<li><a href="https://github.com/CBirkbeck/resolutionOfSingularities">GitHub - CBirkbeck/resolutionOfSingularities</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#Lean`, `#algebraic-geometry`, `#mathematics`, `#anonymous-research`

---

<a id="item-tech-news-2"></a>
### [Tencent&\#x27;s Hy4 and HyProver Solve 65 of 140 Open Math Problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent reports that its Hy4 model, an 800B-parameter model with 50B active parameters, solved 52 of 140 open mathematical benchmark problems on its own, and that pairing it with HyProver, a multi-agent theorem-proving system, raised the total to 65. The results are vendor-reported and rely on Lean-based verification rather than independent measurement. The company frames the work as making open-source models reliable research assistants for mathematicians.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** Tencent&\#x27;s Hy4 is an open-weight model with 800B total parameters and 50B active, and a preview build is published on Hugging Face. HyProver is Tencent&\#x27;s multi-agent theorem-proving system that pairs with Hy4; per the community summary of the benchmark, 52 of the 140 problems were solved by standalone Hy4 and 13 more once HyProver was added. The approach relies on Lean as a trial-and-error feedback loop, so results depend on how long the system is allowed to iterate.

**「Impact」** Because the approach depends on Lean as a trial-and-error feedback loop, the practical cost of solving a problem scales with the tokens and compute an organization is willing to spend, so reproducing or extending these results requires substantial inference resources rather than only a stronger model.

**「Community Discussion」** Commenters clarified that 65 is the number of problems solved, not the age of a single problem, and one noted Hy4&\#x27;s modest score on the Artificial Analysis Intelligence index relative to larger comparison models. Another commenter argued the real advance is Lean&\#x27;s feedback loop rather than the models, while a third reported that Hy4-Flash scored 32% on a 74-question subset of the AutoFormBench Lean formalization benchmark, well behind Astra 6.2 at 74%.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight models...</a></li>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#theorem-proving`, `#Lean`, `#open-source-models`, `#AI-research`

---

<a id="item-tech-news-3"></a>
### [Tianwen-2 completes first sampling of asteroid 2016HO3](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 8.0/10

China&\#x27;s Tianwen-2 probe reportedly collected its first sample from asteroid 2016HO3 on Saturday, with the national space agency confirming the sample was obtained. According to the report, the probe autonomously aligned with the sampling zone from 30 meters above the surface, descended vertically, touched down at 11:59, and lifted off after sampling. The report describes 2016HO3 as the smallest body yet targeted for sampling and says Tianwen-2 has gathered high-resolution images, spectra, and thermal radiation data since rendezvousing with it on July 1, 2026. The probe plans further sampling and science work before departing for Earth in April 2027; these details rest on a single brief news report rather than an independent technical account.

telegram · zaihuapd · Dec 6, 07:39

**「Background」** Tianwen-2 is China&\#x27;s first asteroid sample-return mission, launched on May 29, 2025, with a decade-long plan to sample near-Earth asteroid 2016HO3 and then explore main-belt comet 311P, which lies farther out than Mars. The probe rendezvoused with 2016HO3 on July 1, 2026, and has since collected high-resolution images, spectra, and thermal-radiation data.

<details><summary>References</summary>
<ul>
<li><a href="https://english.news.cn/20261205/75c8a0333aaa432285c2a2266ddd135a/c.html">China Focus: China&#x27;s Tianwen - 2 probe conducts first asteroid sampling</a></li>
<li><a href="https://www.bastillepost.com/global/article/4886897-launch-of-tianwen-2-asteroid-mission-marks-new-phase-in-chinas-planetary-exploration-expert">Launch of Tianwen - 2 asteroid mission marks new phase in...</a></li>

</ul>
</details>

**Tags**: `#space exploration`, `#autonomous systems`, `#robotics`, `#asteroid sampling`, `#Tianwen-2`

---

<a id="item-tech-news-4"></a>
### [DeepMind open-sources Formal Papers, a Lean 4 corpus of AI-generated paper formalizations](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, a corpus of AI-generated Lean 4 formalizations of math and computer science papers, spread across 43 repositories. The initial release covers nearly 28,000 papers whose formalizations were checked by the Lean 4 kernel. DeepMind flags 1,109 papers as having key claims falsified, and says it expects some of these to contain errors, with theorem statements possibly diverging from the original papers. The item is a short Telegram post, so the repository contents and the falsification flags have not been independently verified.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Formal Papers builds on PaperLib, a shared library of reusable definitions, structures, and theorems, because formalizing a research paper often requires background theory not yet available in Mathlib or other shared libraries. According to a secondary write-up, PaperLib sits atop Mathlib, TauCeti, cslib, and cslib-frontier, and the repository README states the content was AI generated and warns readers to expect mistakes.

**「Impact」** Because the formalizations are AI-generated and kernel-checked rather than human-reviewed, the 1,109 falsification flags should be treated as leads to investigate, not confirmed refutations of the source papers; researchers using the corpus should check each flagged theorem statement against the original text before relying on it.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://www.explainx.ai/blog/google-deepmind-formal-papers-paperlib-lean-december-2026">DeepMind formal-papers: Open Lean 4 Formalizations | explainx ...</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#Lean 4`, `#AI for mathematics`, `#open source`, `#DeepMind`

---

<a id="item-tech-news-5"></a>
### [NSA Weighs Limits on AI Cryptography Research as Three Labs Pause Work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

Reuters reports, citing two unnamed sources, that the U.S. National Security Agency is considering restricting AI companies&\#x27; cryptography research, including requiring researchers to hold security clearances and giving the NSA priority access to major AI findings that break encryption. Google, OpenAI, and Anthropic have paused such research at the NSA&\#x27;s request, according to the report. If clearance requirements are adopted, the report describes them as the strictest U.S. cryptography restrictions since the 1990s. OpenAI and Anthropic said on Saturday that slowing legitimate research would not stop adversaries from making similar discoveries. The item relays a news report with anonymous sourcing and does not detail which specific projects were paused or what restrictions are formally proposed.

telegram · zaihuapd · Dec 7, 01:24

**「背景」** 据 Axios 周日报道，Anthropic、OpenAI 以及程度较轻的谷歌曾告知 NSA，他们在可能有助于破解加密的数学研究上进展快于预期，随后特朗普政府要求他们暂停相关工作。据 The Hacker News 报道，OpenAI 和 Anthropic 表示其研究人员发现了促使 NSA 发出警告的密码学弱点，但 NIST 的后量子标准不受影响。

**「Impact」** If clearance requirements are adopted, AI researchers working on cryptanalysis could face vetting before continuing, and findings that break encryption could be routed to the NSA before broader disclosure. The reported pause by Google, OpenAI, and Anthropic already interrupts work at three named labs, though the source does not specify scope or duration.

**「Community Discussion」** Hacker News commenters drew parallels to 1990s encryption restrictions, with one questioning what legal authority the NSA would use to restrict the work. Others speculated that the move implies the NSA believes major classical weaknesses exist in widely used cryptographic schemes, or that it is reacting to recent AI lab research; these are commenters&\#x27; inferences, not established facts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#NSA`, `#AI research`, `#industry news`

---

<a id="item-tech-news-6"></a>
### [Interactive elliptic-curve discrete-log challenge draws debate on attack costs](https://ecdlp.live/) ⭐️ 7.0/10

A Hacker News discussion centers on ecdlp.live, an interactive site for demonstrating elliptic-curve discrete-log attacks. Commenters frame the site as a way to show a gradient of effort and cost across model curves rather than a practical break of production curves: tptacek estimates a demonstrated exploit against P-256 at roughly 80 bits of security would still cost an eight-figure sum, or seven figures with AI assistance. NelsonMinar notes that BN254 is in production at a work factor of 2^100 and points to an Ethereum Foundation post dated 2026/12/06 warning it is not safe. The item itself is a site link with no supplied source content, so the site&\#x27;s actual capabilities are not independently verified here.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**「Background」** The site appears in the context of a December 6, 2026 Ethereum Foundation security warning that BN254, a curve used by Tornado Cash and other SNARK-based systems, should be treated as insecure against classical, non-quantum attackers. That advisory, attributed in coverage to Justin Drake and Antonio Sanso, gives the challenge site a concrete production reference point beyond toy curves.

**「Impact」** The discussion suggests the site&\#x27;s value is educational and comparative, illustrating how attack cost scales across curve sizes rather than offering a tool that breaks deployed curves. For teams relying on BN254, the cited Ethereum Foundation warning is the concrete concern to check, though the source item does not verify that warning&\#x27;s details.

**「Community discussion」** Commenters debated what the site can realistically demonstrate: tptacek reads it as a leaderboard-style gradient of cost across model curves, while int32\_64 speculated about the incentives to crack an old 80-bit DSA-1024 key. Others raised presentation and scope complaints, including cillian64 hoping for a hand-calculation exercise and angry\_octet criticizing the kerning that makes 2^126 read like 2^1 26.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum ...</a></li>
<li><a href="https://thecybersecguru.com/advisory/bn254-insecure-ethereum-warning-tornado-cash/">BN254 Is Insecure: Ethereum&#x27;s Warning for Tornado Cash | The ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#elliptic-curves`, `#security`, `#discrete-log`, `#hacker-news`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz, Labor Reach Preliminary Deal to Keep All German Plants](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German plants open, with the company pledging over €7 billion \(about $7.6 billion\) in investment and employees giving up the 35-hour week to work 2.5 extra unpaid hours per week, according to a joint statement.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** The deal ends a long standoff over domestic production after Mercedes warned in summer 2026 that German manufacturing was losing competitiveness and froze new German investment in November, with management having floated closing two German plants.

**「Impact」** The agreement gives Mercedes&\#x27; German workforce and its domestic supply chain a stated five-year buffer to adapt to higher costs, in exchange for the unpaid extra hours.

**Tags**: `#automotive`, `#labor relations`, `#Mercedes-Benz`, `#Germany`, `#manufacturing investment`

---

<a id="item-finance-news-2"></a>
### [Nasdaq Launches 23/5 Trading Schedule](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

Nasdaq reportedly began a five-day-a-week, 23-hour trading schedule on December 6, 2026 local time \(10:00 Beijing time on December 7\), with a one-hour daily maintenance pause from 09:00 to 10:00 Beijing time. The schedule splits the day into overnight \(10:00–17:00\), pre-market \(17:00–22:30\), regular \(22:30–05:00 next day\), and after-hours \(05:00–09:00\) sessions, all in Beijing time.

telegram · zaihuapd · Dec 7, 02:41

**「Background」** Nasdaq announced in October 2026 that it would expand U.S. equity trading to 23 hours a day, five days a week, starting Sunday, December 6, 2026, at 9 p.m. ET.

**「Impact」** The extended hours create several hours of overlap between Nasdaq and mainland Chinese trading, meaning U.S. market events can feed into A-share trading the same day and vice versa, according to the source&\#x27;s editorial note.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading">Nasdaq Explains: What is 23/5 Trading?</a></li>
<li><a href="https://www.nasdaq.com/23-5-trading">23/5 Trading Information Hub - Nasdaq</a></li>

</ul>
</details>

**Tags**: `#纳斯达克`, `#交易制度`, `#市场基础设施`, `#跨市场联动`, `#美股`

---