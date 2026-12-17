---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 40 items, 9 important content pieces were selected

---

**Technology News**
1. [Oracle fixes 24-year-old XML DB flaw allowing unauthenticated command execution](#item-tech-news-1) ⭐️ 8.0/10
2. [Jilin University teams report superconductivity above 270K in La-Sc-H hydrides](#item-tech-news-2) ⭐️ 8.0/10
3. [Canada passes Bill C-22; Windscribe announces exit](#item-tech-news-3) ⭐️ 7.0/10
4. [Google launches Gemini Titanium for cybersecurity defense](#item-tech-news-4) ⭐️ 7.0/10
5. [AI shifts focus from problem solving to problem finding](#item-tech-news-5) ⭐️ 7.0/10
6. [Google launches Gemini Live 1 and Gemini Live Duplex 1 voice models](#item-tech-news-6) ⭐️ 7.0/10
7. [iOS camera permission bypass patched across Apple OS versions](#item-tech-news-7) ⭐️ 7.0/10
8. [Four US states sue AI firms over safety oversight](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Apple and Micron sign $8.5 billion US memory deal](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Oracle fixes 24-year-old XML DB flaw allowing unauthenticated command execution](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle&\#x27;s December Critical Patch Update fixes CVE-2026-127507, nicknamed Oracle24Shell, a roughly 24-year-old integer-underflow flaw in Oracle XML DB that allows an unauthenticated attacker to execute system commands over the network, rated CVSS 9.8. The bug is an out-of-bounds write triggered while parsing HTTP authentication headers, and it can be reached not only through the usual web interface but also through the default 1521 database listener, without leaving normal failed-login audit records. Affected releases are 19.3 through 19.32, 21.3 through 21.24, and 23.4.0 through 23.26.3, including Free; Oracle directs 19c and 23ai users to 19.33 and 23.26.4 or later, and 21c users to the December patch. No confirmed in-the-wild exploitation has been reported, but technical analysis and third-party exploit code are said to be circulating, and unsupported versions such as 9.2 and 10.2 share the underlying defect with no regular patches available.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle XML DB is the database component that exposes XML data over HTTP/HTTPS, and the flaw sits in its parsing of HTTP authentication headers, where an integer underflow leads to an out-of-bounds write. Because the same code path can be reached through the default 1521 database listener rather than only the web interface, the trigger does not generate the usual failed-login audit records.

**「Impact」** Administrators running affected versions should patch to the fixed releases and restrict network access to port 1521, since the listener path bypasses the failed-login auditing that would otherwise surface attempts.

**Tags**: `#security`, `#vulnerability`, `#oracle-database`, `#remote-code-execution`, `#patching`

---

<a id="item-tech-news-2"></a>
### [Jilin University teams report superconductivity above 270K in La-Sc-H hydrides](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two Jilin University physics teams independently observed superconducting transitions at or above 270K in high-pressure lanthanum-scandium hydrides, with both papers published back-to-back in Nature. The team led by Liu Guangtao prepared the clathrate hydride LaSc₂H₂₄ under high pressure and reproduced transitions above 270K across more than ten sample batches. The team led by Huang Xiaoli confirmed 270K-plus superconductivity in a cubic La-Sc-H system and reported that substituting deuterium for hydrogen lowered the transition temperature by about 72K, evidence that hydrogen vibrations play a key role.

telegram · zaihuapd · Dec 17, 00:46

**「Background」** The work builds on a design concept from academician Ma Yanming and theoretical predictions by professor Liu Hanyu, and it raises the previously reported superconducting transition temperature record. The isotope-substitution result is presented as support for a phonon-mediated mechanism in these hydrogen-rich compounds.

**「Impact」** The reported transitions require high-pressure synthesis, so the results do not establish ambient-pressure superconductivity; the isotope shift instead offers a design clue for researchers pursuing higher-temperature hydride superconductors.

**Tags**: `#superconductivity`, `#materials science`, `#physics research`, `#Nature`, `#high-pressure synthesis`

---

<a id="item-tech-news-3"></a>
### [Canada passes Bill C-22; Windscribe announces exit](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

A Hacker News post reports that Canada has passed Bill C-22, which the Canadian Civil Liberties Association says lets the government impose secret, warrantless orders on digital services to build surveillance capabilities, including location, contact, and app-usage tracking retained for up to six months. Canadian VPN provider Windscribe announced it will not comply and is leaving Canada. The post also notes that all opposition parties voted against the bill; the bill&\#x27;s specifics are not independently verified in the supplied content.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Before the bill passed, Signal warned that it might exit Canada if Bill C-22 advanced in its current form, and Windscribe said it could follow if the proposal forced VPN services to log identifying user data, according to a May 2026 report. The current item reports that Windscribe has now announced it will not comply and is pulling out of Canada.

**「Why it matters」** Service providers operating in Canada could face orders to add surveillance functionality to their products without judicial authorization, and Windscribe&\#x27;s exit shows at least one provider is treating compliance as unacceptable. Commenters raised the risk that mandated access creates an attack surface, citing the Salt Typhoon compromise of US wiretap systems, and noted that Section 8 of the Charter of Rights and Freedoms may prompt legal challenges.

**「Community discussion」** A Windscribe representative said the bill was tabled in March and moved through the House and Senate with little media or public attention, urging people to follow legislation early. Other commenters said they contacted their MPs, with one reporting no response, and one worried about losing Signal if it also withdrew from Canada.

<details><summary>References</summary>
<ul>
<li><a href="https://www.binance.com/en/square/post/323332426375026">Signal Warns Canada Exit May Follow Lawful Access Bill</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#policy`, `#security`, `#canada`

---

<a id="item-tech-news-4"></a>
### [Google launches Gemini Titanium for cybersecurity defense](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google announced Gemini Titanium, a frontier cybersecurity-focused Gemini model that it says delivers industry-leading performance in cyber defense. Access is limited to vetted partners through a new Fairwind Beacon tier of the Fairwind Program. Google says Titanium is already being deployed with some internal teams and tested with Wiz, Mandiant, and Google&\#x27;s security operations teams; in early testing, five groups of security researchers used it to find and report more than 100 zero-day vulnerabilities within 48 hours, with the findings being handled through responsible disclosure.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Background」** Google&\#x27;s Fairwind Program is a limited-access initiative that gives governments and vetted partners early access to its dedicated Gemini cyber-defense models. Gemini Titanium is being released through Fairwind Beacon, a new tier of that program built for critical infrastructure defense and specialized security testing, which pairs the model&\#x27;s frontier cybersecurity capabilities with additional vetting and safeguards.

**「Community discussion」** Commenters questioned why reverse engineering appears to be treated as more dangerous than penetration testing, arguing that quickly decoding malicious scripts and executables is valuable for defenders. Others worried that gated access and vetting requirements leave smaller teams and non-enterprise developers unable to use these models, and asked who exactly qualifies as a trusted customer.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models for Defenders ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/fairwind-program/">Google’s Fairwind Program: Cyber defense tools for trusted ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#cybersecurity`, `#Google Gemini`, `#model access`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [AI shifts focus from problem solving to problem finding](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

A fast.ai essay argues that AI&\#x27;s strength at solving well-defined problems devalues decades of research on problem-solving and moves the critical skill toward identifying the right problems. Commenters debated whether current models can find problems unaided, with several arguing they work well when a person still frames the problem and guides the process. The piece is an opinion-driven analysis rather than a primary research result.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Background」** The essay draws on more than 50 years of research in biology, art, and industrial design, which the author says found that effective problem solving depends heavily on exploring and reframing the problem before committing to a solution. That research tradition contrasts with the current AI trajectory, in which models are trained and used to take a well-defined problem with clear constraints and produce a solution.

**「Community discussion」** One commenter argued that AI is a strong tool for problem finding if the user accepts that identifying the right problem remains their job, while another said current models are very good at solving challenging software problems from little initial direction, resembling back-and-forth with colleagues. A third commenter contended the title is backwards, since the essay&\#x27;s actual claim is that AI neglects decades of research on problem finding.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#problem-solving`, `#software engineering`, `#design research`, `#industry analysis`

---

<a id="item-tech-news-6"></a>
### [Google launches Gemini Live 1 and Gemini Live Duplex 1 voice models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced Gemini Live 1 and Gemini Live Duplex 1, two real-time voice models available in AI Studio and through the Gemini API. Gemini Live Duplex 1 \(gemini-live-duplex-1\) is offered via the Live Interactions API over WebRTC and WebSocket with async tool calling and Google Search grounding, while Gemini Live 1 \(gemini-live-1\) is positioned for upgrading production voice agents. The announcement is a vendor claim without independent benchmarks or detailed technical specifications.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Google&\#x27;s announcement introduces two real-time voice models: Gemini Live 1 for production voice agents and Gemini Live Duplex 1 for full-duplex audio-visual interaction. The Duplex model is available through the Live Interactions API over WebRTC and WebSocket, with async tool calling and Google Search grounding.

**「Community discussion」** One commenter reported that after a couple of minutes in an AI Studio conversation with Gemini Live Duplex 1, audio lagged behind the on-screen transcript by a couple of sentences, and hoped it was a UI issue rather than a model problem. Another described Gemini Live 1 talking to itself when a microphone and speakers were used without headphones, noting the model identified the problem but could not isolate its own voice; a third commenter said a brief test seemed good.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://www.unite.ai/google-launches-gemini-live-duplex-1-for-real-time-ai-conversation/">Google Launches Gemini Live Duplex 1 for Real-Time AI ...</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#voice agents`, `#realtime APIs`, `#Google Gemini`, `#developer tools`

---

<a id="item-tech-news-7"></a>
### [iOS camera permission bypass patched across Apple OS versions](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

A blog post reports CVE-2026-86990, a flaw in which an app could access the camera even after the user tapped &quot;Don&\#x27;t Allow&quot; on the permission prompt. According to the post, Apple fixed the issue on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. The report is a single researcher write-up, and the supplied material does not include independent confirmation of the flaw&\#x27;s mechanism or scope.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** Apple&\#x27;s camera permission model normally requires an app to obtain user authorization before accessing the camera, with the system displaying an indicator while the camera is active. The reported CVE-2026-86990 concerns a bypass of that authorization flow, and Apple&\#x27;s fixes were released on 26 October 2026 across iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. Separately, Apple has described Secure Exclaves as isolated runtimes for camera and microphone processing, with on-screen camera and microphone indicators protected on newer devices such as the iPhone 18 Pro, iPhone 18 Pro Max and iPhone Duo.

**「Impact」** Users on affected versions should update to the listed releases, since the bypass means a denied camera prompt did not reliably prevent camera access.

**「Community discussion」** Commenters raised related concerns about the camera indicator: one former Apple FaceTime engineer said the green dot was controlled by the app using the camera rather than enforced independently, and another noted that hardware-enforced indicators appear limited to newer devices. Others reported apps appearing to infer location or open other apps despite denied permissions, though these are anecdotal and not established as part of this CVE.

<details><summary>References</summary>
<ul>
<li><a href="https://junglewise.ai/threats/technologies/macos-golden-gate">Apple macOS Golden Gate vulnerabilities : latest CVEs ... | Junglewise</a></li>
<li><a href="https://www.securityweek.com/apple-reveals-how-secure-exclaves-shield-camera-and-microphone-data/">Apple Reveals How Secure Exclaves Shield Camera and ...</a></li>
<li><a href="https://security.apple.com/blog/secure-exclaves">Secure Exclaves and Ambient Sensing - Apple Security Research</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#privacy`, `#vulnerability`, `#Apple`

---

<a id="item-tech-news-8"></a>
### [Four US states sue AI firms over safety oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

The attorneys general of Rhode Island, Kentucky, New Mexico and New Hampshire filed suit Wednesday in the US District Court for Rhode Island against Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot and Zhipu. The suit alleges the companies raced to build more advanced models without adequately addressing existing safety problems. The states seek court-mandated independent safety oversight, liability for harms caused by models, and whistleblower protections, and they have applied for a preliminary injunction barring US companies from training or releasing frontier models until they prove their systems are safe enough. The source is a brief secondary summary with no filings or case details, so the claims and requested remedies are as reported rather than independently verified.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** The suit was filed in federal court in Rhode Island by the attorneys general of Rhode Island, Kentucky, New Mexico, and New Hampshire. It targets both US developers—Anthropic, OpenAI, Meta, SpaceX, and Alphabet—and Chinese companies Alibaba, DeepSeek, Moonshot, and Zhipu, alleging they are racing to build more advanced models without addressing existing safety problems.

**「Impact」** If granted, the requested injunction would halt frontier model training and releases by the named US companies until they demonstrate safety, a condition that could affect development timelines and deployment plans. The suit also targets Chinese firms including Alibaba, DeepSeek, Moonshot and Zhipu, though the reported injunction request is framed around US companies.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic , OpenAI , Meta , SpaceX sued over safety concerns</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI safety`, `#litigation`, `#AI industry`, `#policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Apple and Micron sign $8.5 billion US memory deal](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

Apple and Micron announced an $8.5 billion agreement under which Micron will make LPDDR5X memory for Apple&\#x27;s future 5G modems at its Manassas, Virginia plant starting in 2028, with production expected to continue into the next decade. Micron will also invest at least $1 billion more in the plant, bringing its total Virginia investment above $3.5 billion, in a project expected to support more than 3,100 jobs.

telegram · zaihuapd · Dec 16, 15:15

**「Background」** The agreement expands an existing partnership between Apple and Micron, with the memory to be developed at Micron&\#x27;s Manassas, Virginia, facility, the companies said Wednesday \[tool-1-3\]. The deal supports Apple&\#x27;s goal of building an end-to-end domestic semiconductor supply chain \[tool-1-2\].

**「Impact」** The expansion is expected to support more than 3,100 direct manufacturing and community jobs in Virginia, according to Apple.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fool.com/investing/2026/12/16/why-apples-8-5-billion-deal-matters-for-micron/">Why Apple &#x27;s $ 8 . 5 Billion Deal Matters for Micron | The Motley Fool</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-16/apple-and-micron-enter-8-5-billion-partnership-for-memory">Apple (AAPL), Micron (MU) Announce $ 8 . 5 Billion Deal... - Bloomberg</a></li>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American-made... - Apple</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#Apple`, `#Micron`, `#US manufacturing`, `#supply chain`

---