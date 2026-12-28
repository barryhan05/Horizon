---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 29 items, 7 important content pieces were selected

---

**Technology News**
1. [OpenAI claims its AI proved a stronger form of the BSD conjecture](#item-tech-news-1) ⭐️ 8.0/10
2. [Asahi Linux 7.4 Progress Report Details Apple Silicon Driver Work](#item-tech-news-2) ⭐️ 7.0/10
3. [New Collision Attacks on Reduced-Round SHA-512](#item-tech-news-3) ⭐️ 7.0/10
4. [JSON Huang: a GPU JSON parsing algorithm and the &\#x27;pleasant&\#x27; library](#item-tech-news-4) ⭐️ 7.0/10
5. [SK Hynix Starts Early Mass Production of HBM4E, 8-Layer 32 GB First](#item-tech-news-5) ⭐️ 7.0/10
6. [Trump Declines to Sign Chip Export Control Bill, Allowing It to Become Law](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s Industrial Profits Rise 14.8% in First 11 Months of 2026](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI claims its AI proved a stronger form of the BSD conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI says its internal AI has proven a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize problems. The result was posted to GitHub six days after the company&\#x27;s December 19 claim of a proof of a weaker form. Both proofs still await independent review and verification; the model also proposed two new mathematical theories during the work, one of which spans four accompanying long papers, according to the report.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The BSD conjecture is one of the seven Millennium Prize problems, and the source says OpenAI posted a weaker-form proof on December 19, 2026, before claiming the stronger form six days later. Both proofs are on GitHub and still await independent review.

**「Verification status」** Because the claims rest on a brief relay of a secondary report and have not been independently checked, mathematicians should treat the GitHub postings as unverified submissions rather than established results until review is complete.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf">math/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture ...</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#OpenAI`, `#BSD conjecture`, `#research verification`, `#automated theorem proving`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 7.4 Progress Report Details Apple Silicon Driver Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux published its 7.4 progress report, documenting continued reverse-engineering and driver development for Apple Silicon hardware. The report covers work on the trackpad and Taptic Engine as well as audio sample-rate handling, according to the discussion. No source text was available, so the specific changes, versions, and availability conditions in the report could not be verified.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is an open-source project that reverse-engineers Apple Silicon hardware to build and upstream Linux kernel support for it. Its progress reports track ongoing driver work, and the 7.4 report follows the project&\#x27;s continued posting of patches to the kernel mailing lists, with further changes described as coming in future cycles.

**「Community Discussion」** Commenters praised the report&\#x27;s technical depth, with one highlighting its explanation of how the Taptic Engine&\#x27;s vibrations can be timed to constructively interfere at points on the trackpad surface, and another citing the sample-rate section as evidence of the reverse-engineering effort involved. One user said they prefer Asahi Linux over another Apple Silicon Linux option for NixOS on an M1 Pro but are waiting for Touch ID support before installing, while another asked for a comparison of the various Linux-on-ARM-Mac projects.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>

</ul>
</details>

**Tags**: `#linux`, `#apple-silicon`, `#reverse-engineering`, `#drivers`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [New Collision Attacks on Reduced-Round SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new paper reports practical collision attacks on 38-step SHA-512 at roughly 2^53.58 work, an advance over earlier reduced-round cryptanalysis but far short of breaking the full 80-step function. The attack applies to only 38 of SHA-512&\#x27;s 80 steps, so it does not affect the deployed algorithm. The paper&\#x27;s authors include Hongbo Yu, a co-author of the 2005 MD5 and SHA-1 collision papers, and the work is reported to extend to 38–39 steps of SHA-256.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Reduced-round SHA-512 cryptanalysis」** SHA-512 processes each message block through 80 compression steps, and cryptanalysis papers often target reduced-round variants to measure how much security margin remains. The reported 38-step collision attack therefore does not break the full 80-step function; the community discussion notes that the work cost rises sharply beyond 38 steps, with a reported jump from about 2^53.58 to 2^93.01 compressions at 39 steps.

**「Impact」** Because the attack covers less than half of SHA-512&\#x27;s 80 steps, users of standard SHA-512 have no immediate action to take; the result matters mainly for tracking the security margin of reduced-round designs.

**「Community Discussion」** Commenters stressed that 38-step collisions are not a break of deployed SHA-512, with one noting that attacks on 57 rounds are already known and that SHA-256/SHA-512 have remained unbroken for about 25 years. Another highlighted a sharp cost cliff between 38 and 39 steps, where work rises from 2^53.58 to 2^93.01, while a third argued for favoring larger security margins as attacks improve.

**Tags**: `#cryptography`, `#hash functions`, `#SHA-512`, `#cryptanalysis`, `#security`

---

<a id="item-tech-news-4"></a>
### [JSON Huang: a GPU JSON parsing algorithm and the &\#x27;pleasant&\#x27; library](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A blog post by matthewmatthew presents an algorithm for parsing JSON on GPUs, built around parallel prefix sums applied to a monadic state machine, and accompanies the &\#x27;pleasant&\#x27; library \(github.com/friendlymatthew/pleasant\). The author says the series is meant to share the underlying algorithm and show off the library, and that benchmarks against simdjson are still pending; he reports working locally to beat simdjson in raw throughput and energy efficiency, using graph.profile\(\) to see how much GPU time each stage of the computation graph takes. No measured results are provided in the supplied material.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Prior GPU JSON parsing work」** cuJSON is an earlier GPU-accelerated JSON parser, published with an ASPLOS paper and available as a library with a GPU-side result structure and iterator for traversing parsed arrays. The post&\#x27;s author frames the work as sharing the underlying algorithm and the accompanying \`pleasant\` library, while noting that benchmarks against simdjson are still pending.

**「Practical impact」** The author says benchmarks against simdjson are still pending, so the post does not yet establish a throughput or energy-efficiency advantage. Commenters note that GPU parsing is most promising for large files or batches, especially when results stay on the GPU, while transfer overhead may erase gains for small documents.

**「Community discussion」** Commenters raised prior art and practical limits: yangrq asked whether the work reinvents cuJSON \(ASPLOS paper, github.com/AutomataLab/cuJSON\), and ashvardanian said StringZilla v6&\#x27;s release candidate on the main branch has had SIMD CPU and GPU \(NVIDIA, AMD, Apple\) backends for months, used in his UStore DBMS to stage row-like JSON documents into GPU-resident buffers. resarytrew argued GPU parsing is unlikely to help small documents because overhead eats the gains, and that the interesting question is the threshold for large files and batches, especially when results stay on the GPU; without measurements that account for data transfer, he called it a nice demonstration of parallel scan. halflife praised the prefix-sum explanation and its application to monads for a state machine.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON Parser for...</a></li>
<li><a href="https://pypi.org/project/cujson/">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>

</ul>
</details>

**Tags**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance engineering`, `#SIMD`

---

<a id="item-tech-news-5"></a>
### [SK Hynix Starts Early Mass Production of HBM4E, 8-Layer 32 GB First](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK Hynix announced on December 27 that it has completed development of HBM4E, its next-generation AI DRAM, and begun mass production ahead of its original schedule. The first version in production is an 8-layer 32 GB stack built from eight vertically stacked 32 Gb DRAM dies. The product uses sixth-generation 10nm-class DRAM, a 12nm base die, and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and more than 20% better energy efficiency than the previous HBM4 generation. SK Hynix began sampling a 12-layer 48 GB version in June, and Bloomberg reports the early production comes amid intensifying competition with Samsung Electronics.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** HBM4E is SK Hynix&\#x27;s next-generation high-bandwidth memory for AI systems, following its HBM4 generation. The source says SK Hynix began sampling a 12-layer, 48 GB HBM4E version in June, while the newly started mass production is for an 8-layer, 32 GB version.

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#DRAM`

---

<a id="item-tech-news-6"></a>
### [Trump Declines to Sign Chip Export Control Bill, Allowing It to Become Law](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

President Trump said he would not sign the Export Control Modernization Act, calling it unnecessary and harmful to U.S.-China relations, but he also declined to veto it, so the bill becomes law automatically on January 1, 2027. The legislation would codify AI chip performance thresholds such as total processing performance and DRAM bandwidth into federal law, add chip location-verification requirements and licensing for remote cloud access to controlled AI chips, cap cumulative shipments to China and Macau at 50% of U.S. deliveries, and extend controls to allied equipment and maintenance services. It would also raise the maximum civil penalty per violation from $300,000 to $1.2 million or four times the transaction value, and require the Commerce Department to submit export license applications to Congress 15 days in advance. The account is a secondary relay of an AP report, and some specifics remain unverified.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** The bill codifies restrictions that had largely been imposed through Commerce Department administrative rules, which the executive branch could adjust more freely. CNN reported that Congress passed the legislation unanimously in both chambers in one of its final acts of the year, amid an ongoing Nvidia scandal over advanced chips smuggled into China.

**「Impact」** Because the thresholds would be written into statute rather than administrative rules, relaxing them would require an act of Congress, removing the executive branch&\#x27;s ability to ease restrictions unilaterally. Chipmakers and cloud providers serving Chinese customers would face per-transaction licensing, location-tracking obligations on exported chips, and limits on remote compute access, while foundries would be barred from shifting U.S.-customer capacity to China exports.

<details><summary>References</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/27/politics/trump-ai-chip-bill">Trump says he won’t sign chip export bill, but will allow it to take effect</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#AI chips`, `#semiconductors`, `#Nvidia`, `#US-China policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Industrial Profits Rise 14.8% in First 11 Months of 2026](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

China&\#x27;s industrial enterprise profits rose 14.8% year-on-year in the first 11 months of 2026 to 7.45 trillion yuan, with electronics equipment manufacturers&\#x27; profits up 103.1%, according to National Bureau of Statistics data released December 27.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The National Bureau of Statistics attributed the growth to continued demand for artificial-intelligence-related equipment, and reported that industrial profits rose 4.9% year-on-year in November alone.

**Tags**: `#China economy`, `#industrial profits`, `#electronics`, `#economic data`, `#National Bureau of Statistics`

---