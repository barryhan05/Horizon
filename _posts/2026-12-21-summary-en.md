---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 23 items, 7 important content pieces were selected

---

**Technology News**
1. [OpenAI claims BSD rank conjecture proof with Lean formalization](#item-tech-news-1) ⭐️ 9.0/10
2. [SemiAnalysis estimates 34GW committed datacenter capacity in Inner Mongolia](#item-tech-news-2) ⭐️ 8.0/10
3. [Emby Server subtitle endpoint flaw enables unauthenticated RCE](#item-tech-news-3) ⭐️ 8.0/10
4. [Gemini chat titles exposed in live feed, researcher reports](#item-tech-news-4) ⭐️ 7.0/10
5. [TypeScript&\#x27;s Content Mapper API and Non-TypeScript Content](#item-tech-news-5) ⭐️ 7.0/10
6. [DeepSeek&\#x27;s 3FS Distributed Filesystem Draws Technical Scrutiny](#item-tech-news-6) ⭐️ 7.0/10
7. [A 17-year-old macOS compression flag bug](#item-tech-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI claims BSD rank conjecture proof with Lean formalization](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

A Telegram post reports that OpenAI released a paper on December 19 claiming to prove the Birch–Swinnerton-Dyer rank conjecture for all elliptic curves over Q: the rank of E\(Q\) equals the order of vanishing of L\(E,s\) at s=1. The post says the same batch of results covers finiteness of Tate–Shafarevich groups for abelian varieties over number fields, the Riemann hypothesis for elliptic curve L-functions over Q, and the full BSD formula over global function fields, with a companion Lean formalization published on GitHub. The post states that the Lean coverage includes these results but excludes generalizations to higher symmetric powers. The item is a brief Telegram post with no independent verification, so the claims should be treated as unconfirmed.

telegram · zaihuapd · Dec 20, 01:54

**「Background」** The Birch–Swinnerton–Dyer conjecture links the rank of an elliptic curve&\#x27;s rational points to the order of vanishing of its L-function at s=1; the rank case is the specific equality claimed here. External reports describe the release as a model-generated preprint with an accompanying Lean formalization, and note that independent checking was still pending at the time of those reports.

<details><summary>References</summary>
<ul>
<li>OpenAI Releases Model-Generated Proof of BSD Rank Conjecture – Unite.AI</li>
<li>OpenAI says its model proved the BSD rank conjecture, and no one has checked it yet - Startup Fortune</li>
<li>OpenAI claims Birch and Swinnerton-Dyer rank proof, still unchecked</li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#formal verification`, `#Lean`, `#number theory`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [SemiAnalysis estimates 34GW committed datacenter capacity in Inner Mongolia](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 8.0/10

SemiAnalysis reports from Inner Mongolia&\#x27;s Ulanqab and Horinger datacenter hubs, estimating roughly 34GW of committed capacity across the region as of November, with Ulanqab alone at about 25GW. The firm&\#x27;s bottom-up China Datacenter Model puts only about 4GW delivered and about 4GW under construction, with roughly 7GW on an announced construction timeline and the remainder still in early land or power-quota stages. These are the author&\#x27;s own estimates rather than independently verified figures, and they exceed the previously cited 12.5GW for Ulanqab as of June. SemiAnalysis expects live capacity to triple between 2026 and 2028, while warning that power delivery to campuses, not generation, is the emerging constraint: Inner Mongolia&\#x27;s dedicated power infrastructure is designed to support 7.6GW of datacenter load at full buildout, and the firm expects 2027 to be a tight year.

rss · Semianalysis · Dec 20, 05:34

**「Background」** SemiAnalysis’s earlier report covered Envision’s 800MW campus during the same trip through Inner Mongolia. The new report expands that site-level view into a bottom-up model of the Ulanqab and Horinger hubs, revising the previously cited 12.5GW figure for Ulanqab alone to roughly 25GW committed there and about 34GW across Inner Mongolia.

**「Impact」** Because most of the 34GW is not yet built, the estimate matters mainly as a pipeline signal: operators and power planners should treat the gap between committed and delivered capacity as the key variable, since SemiAnalysis expects 2027 to be constrained by campus power delivery and says further expansion is needed to serve the full commitment.

**Tags**: `#datacenters`, `#AI infrastructure`, `#China tech`, `#energy and power`, `#capacity modeling`

---

<a id="item-tech-news-3"></a>
### [Emby Server subtitle endpoint flaw enables unauthenticated RCE](http://4.10.2.0/) ⭐️ 8.0/10

A GitHub security advisory reports that Emby Server&\#x27;s unauthenticated subtitle conversion endpoint allows attackers to inject parameters into ffmpeg through crafted requests. The issue can affect the built-in AC-4 decoder, causing a heap out-of-bounds write that enables arbitrary file writes or control-flow hijacking. The advisory says a deterministic, credential-free exploit chain was verified on Emby Server 4.10.2.0: it can create or truncate files in paths writable by the service user, reset configuration to enter the setup wizard, gain administrator privileges, and execute code as the service user. Any deployment with an accessible HTTP port is affected.

telegram · zaihuapd · Dec 20, 11:18

**「Background」** Emby Server exposes a subtitle conversion endpoint that invokes ffmpeg to process media requests. The GitHub security advisory reports that this endpoint can be reached without authentication, allowing crafted requests to inject ffmpeg parameters; the same advisory says the chain was verified on Emby Server 4.10.2.0 and affects deployments whose HTTP port is reachable.

**「Impact」** Administrators running Emby Server with an exposed HTTP port should treat the service as potentially compromised until patched, since the reported chain requires no credentials and ends in code execution as the service user.

**Tags**: `#security`, `#vulnerability`, `#ffmpeg`, `#Emby`, `#remote-code-execution`

---

<a id="item-tech-news-4"></a>
### [Gemini chat titles exposed in live feed, researcher reports](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 7.0/10

A researcher&\#x27;s writeup describes a live feed that exposed Gemini chat titles, according to the item&\#x27;s analysis summary. The report cites a $31,337 bug bounty and a reported 70-day window before the issue was fixed. No source content was available to verify the technical details, the affected account types, or the disclosure timeline.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**「Background」** The writeup concerns a reported production flaw that exposed Gemini chat titles, with the researcher receiving a $31,337 bounty and a reported 70-day remediation window. Commenters questioned whether the exposure was limited to consumer Gemini accounts or also affected corporate accounts in separate Cloud organizations.

**「Why it matters」** Chat titles can reveal sensitive topics even without message contents, so exposure of titles alone is a privacy concern for affected users. Commenters questioned whether the feed covered only consumer Gemini accounts or also corporate accounts in separate Cloud organizations, a scope question the available material does not resolve.

**「Community reaction」** Commenters expressed surprise that a simple flaw reached production at a large vendor and criticized the reported 70-day fix window as excessive. Others debated whether the $31,337 bounty was proportionate to the potential reputational damage, with one commenter calling it relatively low for a consequential issue.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50980867">I got a live feed of everyone&#x27;s Gemini chat titles | Hacker News</a></li>

</ul>
</details>

**Tags**: `#security`, `#privacy`, `#Google Gemini`, `#vulnerability disclosure`, `#bug bounty`

---

<a id="item-tech-news-5"></a>
### [TypeScript&\#x27;s Content Mapper API and Non-TypeScript Content](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

An essay by Colin Hacks argues that TypeScript&\#x27;s new Content Mapper API is a significant capability for bridging TypeScript&\#x27;s type system to non-TypeScript content such as SQL and other formats. The piece is an opinion essay rather than a formal release announcement, and its claims about the API&\#x27;s significance in the AI era are speculative. No source content was supplied, so the API&\#x27;s concrete names, versions, and availability are not established here.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**「Background」** Horizon&\#x27;s December 11 digest reported that TypeScript 7.1 adds Content Mappers, a first-party plugin system built into tsc for typing non-TypeScript files such as SQL, CSS Modules, Vue, and GraphQL. Once configured, a content-mapped file can participate in a TypeScript program through the same mechanisms as regular TypeScript files, though tsc only type-checks the mapped module and never emits JavaScript for it, so each runtime and bundler still needs its own loader plugin.

**「Community discussion」** Commenters noted prior art in Manifold, a Java tool offering similar mapping for SQL, GraphQL, JSON, and XML, and suggested that a SQL mapper could reduce the need for some ORMs or simplify them. Others pushed back on shared typing, arguing that global shared types become an anti-pattern when different contexts need different shapes, and one commenter framed the API mainly as something an AI assistant might use rather than a personal craft improvement.

<details><summary>References</summary>
<ul>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript&#x27;s new Content Mapper API is a big deal</a></li>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html">TypeScript: Documentation - Content mappers</a></li>
<li><a href="https://github.com/colinhacks/content-mapper-starter">GitHub - colinhacks/content-mapper-starter: A starter kit for ...</a></li>

</ul>
</details>

**Tags**: `#TypeScript`, `#type systems`, `#ORMs`, `#SQL`, `#developer tooling`

---

<a id="item-tech-news-6"></a>
### [DeepSeek&\#x27;s 3FS Distributed Filesystem Draws Technical Scrutiny](https://github.com/deepseek-ai/3fs) ⭐️ 7.0/10

DeepSeek&\#x27;s 3FS is an open-source, high-performance distributed filesystem that uses FoundationDB extensively for distributed metadata storage. The project is drawing renewed attention on Hacker News, though commenters note it was published about two years ago and question why its commit history was cleared. Commenters also argue that its performance claims are hard to assess without comparison to the theoretical throughput of the underlying storage.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**「Background」** 3FS, the Fire-Flyer File System, is DeepSeek&\#x27;s distributed filesystem designed for AI training and inference workloads, using modern SSDs and RDMA networks to provide a shared storage layer. Its metadata is stored in FoundationDB, a detail commenters highlighted as central to its architecture.

**「Community Discussion」** One commenter pointed to an earlier Hacker News discussion from two years ago and questioned the cleared commit history, while another said the key question is how 3FS performance compares with the theoretical total throughput of the underlying storage, judging the figures to look low. A third commenter, who has written a distributed filesystem called FiberFS built on S3, emphasized that operating such systems at scale is complex and often requires a dedicated team of experts.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/3FS">GitHub - deepseek-ai/3FS: A high-performance distributed file ...</a></li>

</ul>
</details>

**Tags**: `#distributed filesystems`, `#open source`, `#FoundationDB`, `#storage systems`, `#DeepSeek`

---

<a id="item-tech-news-7"></a>
### [A 17-year-old macOS compression flag bug](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A technical write-up examines a 17-year-old macOS bug in how compressed file flags are handled across HFS and APFS. The investigation traces the problem to filesystem behavior around the compressed flag, including cases where the flag can be cleared without the file being decompressed. The post is a narrow systems-programming deep dive rather than a report of a shipped fix or a measured impact on users.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**「Background」** macOS has long implemented transparent file compression using HFS resource-fork-style storage, a design that predates APFS. Commenters note that this approach was kept during the transition to APFS, which is why the same flag-handling behavior can surface on modern systems.

**「Community discussion」** One commenter argues the fault lies less with install\(1\) setting the flag on an unmodified file than with the filesystem allowing the compressed flag to be cleared without decompressing the file or refusing the change. Others question why Apple retained the resource-fork compression design through APFS, with one suggesting it was an intentional compatibility tradeoff that only breaks compressed files on older systems, and another reporting similar HFS compressed-file behavior that was described as working as intended.

**Tags**: `#macOS`, `#filesystems`, `#APFS`, `#HFS`, `#systems programming`

---