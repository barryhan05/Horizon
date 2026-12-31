---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 35 items, 7 important content pieces were selected

---

**Technology News**
1. [Ladybird releases Windows alpha for its from-scratch browser engine](#item-tech-news-1) ⭐️ 8.0/10
2. [NIST sets post-quantum migration deadlines for RSA and ECC](#item-tech-news-2) ⭐️ 7.0/10
3. [CCC Talk Shows Terminal Emulators Can Be Fingerprinted via Escape Sequences](#item-tech-news-3) ⭐️ 7.0/10
4. [Xiaomi Releases Xiaomi-Robotics-2 Embodied Model](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [Fed Minutes Signal More Rate Hikes, Some Open to 50-Basis-Point Moves](#item-finance-news-1) ⭐️ 9.0/10
2. [China regulators inspect BYD, Seres and others on supplier payment terms](#item-finance-news-2) ⭐️ 7.0/10
3. [China&\#x27;s market regulator issues ten rules on food-delivery platform subsidies](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ladybird releases Windows alpha for its from-scratch browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, an independent browser engine built from scratch, has released an alpha build for Windows. The project is positioning the engine as a non-Chromium alternative, and the release drew strong community interest for its embedding potential. It remains an alpha, with no adoption or performance evidence beyond user reports.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an open-source browser engine built from scratch rather than derived from Chromium. Its Windows alpha, version 2026.53.0, is a native x64 build using the same engine as the macOS and Linux versions, with Direct3D rendering, GPU video decoding, sandboxed web content, and automatic updates.

**「Community discussion」** Commenters praised Ladybird&\#x27;s embedding suitability, citing its small runtime, APIs, and license, with one reporting use as a render backend for a terminal graphics framework. Others reported mixed performance on macOS, including slower canvas-heavy sites and roughly 50–100ms more delay in an intensive WebAssembly instrument than Chrome, while noting that uBlock Origin is available. One user measured memory use from 112MB on an empty start to about 1.5GB with five or six heavy sites, dropping to 180MB after closing them, and another noted the browser made no immediate outbound requests on first launch.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://xerj.org/science/ladybird-2026-53-0-windows-browser-alpha">Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org</a></li>

</ul>
</details>

**Tags**: `#browser-engine`, `#open-source`, `#windows`, `#web-platform`, `#embedding`

---

<a id="item-tech-news-2"></a>
### [NIST sets post-quantum migration deadlines for RSA and ECC](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST&\#x27;s cryptographic algorithm transition project outlines timelines for moving away from RSA and elliptic-curve cryptography toward post-quantum algorithms. According to the source, elliptic curves smaller than 384 bits are now deprecated and will be disallowed after December 31, 2027, while RSA and P-384-or-larger curves are deprecated after December 31, 2028 and slated for full disallowance after 2032. A joint statement from five U.S. agencies, including the NSA, calls for accelerating the migration and names DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable, requiring immediate mitigation.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** NIST&\#x27;s transition project sets out staged deprecation and disuse dates for current public-key algorithms as part of a move toward post-quantum cryptography. The updated guidance now deprecates elliptic-curve cryptography on curves smaller than 384 bits, including P-256 and Ed25519, and recommends migrating off them now.

**「Migration impact」** Organizations using elliptic-curve cryptography below 384 bits must plan replacements before the December 31, 2027 prohibition, while RSA and larger-curve ECC users face deprecation after 2028 and a proposed full ban after 2032. The guidance also identifies DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most urgent risks, so operators should inventory those dependencies first.

**「Community discussion」** Commenters questioned the practicality of the deadlines: one argued that a 2028 deprecation date is far too long for a risk that may be urgent, while another speculated that the agencies are preparing a more concrete announcement in mid-January and that the notable change is aggressive timelines for full post-quantum adoption rather than merely larger curves. Others doubted the guidance reflects a quantum-computing breakthrough, suggesting a classical attack on 256-bit elliptic curves may be prompting the move, and one commenter asked which algorithms to use now for SSH keys and JWTs.

<details><summary>References</summary>
<ul>
<li>Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li>Transition Timelines - Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li>Cryptographic Algorithm Transition Timelines | CSRC</li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum`, `#NIST`, `#standards`, `#security`

---

<a id="item-tech-news-3"></a>
### [CCC Talk Shows Terminal Emulators Can Be Fingerprinted via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A talk at the 40th Chaos Communication Congress \(40C3\) demonstrates that terminal emulators can be fingerprinted by sending them carefully crafted escape sequences and observing how they respond. The presentation, titled &quot;Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color,&quot; covers how much information a terminal emulator divulges when it receives several kilobytes of such sequences, and the accompanying discussion adds identification techniques and practical applications. No source text for the talk was available, so the specific sequences, measured accuracy, and any released tooling are not established here.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators interpret escape sequences to control cursor movement, colors, and text attributes, and many report a terminal type through the TERM environment variable. Because implementations differ in which sequences they support and how they respond, those responses can serve as identifying signals even when a terminal does not self-identify.

**「Impact」** Applications that probe a terminal to choose capabilities, such as 256-color or 24-bit color support, can leak identifying details about the user&\#x27;s environment to a remote host; one commenter argued that such auto-detection is unreliable and better replaced by asking the user what output they see or want.

**「Community Discussion」** Commenter jquast reported years of work on terminal identification, citing unique Unicode width measurements in ttyscan and the latency of automatic Cursor Position Report responses as strong indicators of which emulator is running. icecheese described a concrete use case: an ASCII art editor \(Durdraw\) could render exported PNG and animated GIF files more accurately if it knew the font in use, while piekvorst argued that a plain textarea-based setup such as 9term and Acme avoids the exposure entirely.

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#security-privacy`, `#escape-sequences`, `#systems`

---

<a id="item-tech-news-4"></a>
### [Xiaomi Releases Xiaomi-Robotics-2 Embodied Model](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied model it describes as China&\#x27;s first &quot;out-of-the-box&quot; model for real-world scenarios. The company reports 78.1% average task progress and 54.2% success across 48 open tasks, and says the model drove two robots for 20 consecutive hours at a Xiaomi EV factory bin-unpacking station, folding 3,294 bins. Xiaomi also claims one-fifth of the fine-tuning data used by the previous generation achieves comparable performance, and says it plans to open-source the model and offer an API. These figures are vendor-reported through a secondary aggregator and have not been independently verified.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Xiaomi-Robotics-2 is presented as a successor to an earlier Xiaomi embodied model, with the company claiming it matches the previous generation&\#x27;s performance using one-fifth of the fine-tuning data. The source does not name that earlier model or provide its benchmark results, so the comparison rests on Xiaomi&\#x27;s own claim.

**「Impact」** Developers and robotics teams evaluating the model will need to wait for the promised open-source release and API, since neither is available yet; until then, the benchmark and deployment results rest on Xiaomi&\#x27;s own claims.

**Tags**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#open source`, `#benchmarks`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Minutes Signal More Rate Hikes, Some Open to 50-Basis-Point Moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve officials at their Dec. 8-9 meeting broadly judged that further increases in the federal funds rate would likely be appropriate, with a couple of participants saying a 50-basis-point move could become appropriate if inflation failed to show convincing progress toward 2%, according to minutes released Wednesday. The committee unanimously raised the key overnight borrowing rate to a range of 4%-4.25% at that meeting, and its updated projections pointed to at least two additional increases in 2027.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** Officials also raised their collective estimate of the neutral rate — the level that neither restricts nor boosts growth — to 3.4%, up 0.2 percentage point from September and 0.4 percentage point from a year earlier, citing strong investment demand and productivity growth. A majority said inflation was broad based and that progress toward the 2% goal had stalled, attributing persistence to data center buildout demand, elevated energy prices and tariff pass-through costs.

**「Impact」** Markets are pricing a high probability of another quarter-point move at the Jan. 26-27 meeting and a strong likelihood of a final hike later in 2027, a path that would keep borrowing costs elevated for households and businesses.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [China regulators inspect BYD, Seres and others on supplier payment terms](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology and the State Administration for Market Regulation sent third-party experts to inspect payment terms at BYD, Seres, SAIC, Sunwoda and CALB, urging them to pay suppliers on time under the regulation on timely payment of SME receivables. The ministry said it will set up a regular supervision mechanism that assesses and publicly releases automakers&\#x27; and battery makers&\#x27; payment practices.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The inspections follow the regulation on ensuring timely payment of small and medium-sized enterprise receivables, which requires companies to settle supplier bills promptly; the ministry described this round as an on-site supervision and research visit.

**Tags**: `#China regulation`, `#auto industry`, `#supply chain finance`, `#SME payments`, `#industrial policy`

---

<a id="item-finance-news-3"></a>
### [China&\#x27;s market regulator issues ten rules on food-delivery platform subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation issued ten rules on December 30 barring food-delivery platforms from forcing merchants or riders to bear subsidy costs, and requiring at least seven days&\#x27; advance public disclosure of subsidy terms, including amounts, types and start and end dates.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator said platforms&\#x27; competition through subsidies, prices and traffic control harms merchants, riders and consumers and intensifies irrational competition; the rules also bar long-term, large subsidies that exclude or restrict competition and the use of capital advantages for monopoly or unfair competition.

**Tags**: `#regulation`, `#food delivery`, `#platform economy`, `#antitrust`, `#China`

---