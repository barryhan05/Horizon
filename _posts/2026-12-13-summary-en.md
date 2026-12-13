---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 25 items, 5 important content pieces were selected

---

**Technology News**
1. [OpenAI Posts Preprints Claiming abc and Extended Riemann Hypothesis Proofs](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek Wi-Fi driver flaws allow WPA2/WPA3 bypass, researcher says](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant 2026.12.2 Ships Critical Security Fix](#item-tech-news-3) ⭐️ 7.0/10
4. [Researcher uses GPU image matching to find re-used Alzheimer&\#x27;s figures](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [Software Bugs as Socially Constructed Relationships](#item-tech-blog-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Posts Preprints Claiming abc and Extended Riemann Hypothesis Proofs](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

On December 12, OpenAI added 12 model-generated mathematics preprints to its public math repository, including papers claiming proofs of the abc conjecture, Schanuel&\#x27;s conjecture, and an extended Riemann hypothesis that encompasses the classical RH. OpenAI says it produced Lean formalizations of all three propositions; MIT and Waterloo researchers have reportedly published independent checks that the core formal proofs pass, while some extended results and the full codebase remain unverified. The evidence available here is a PDF link plus comment claims, so the proofs have not been independently confirmed by this account.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture is a long-standing open problem in number theory relating the additive and multiplicative structure of integers, and a proof of it would be a major result. The source says OpenAI published 12 model-generated manuscripts in its public math repository on December 12, claiming proofs of the abc conjecture, the Schanuel conjecture, and an extended Riemann Hypothesis, with Lean formalizations; it also says MIT and Waterloo researchers have published independent checks that the core formal proofs pass, while some extended conclusions and the full codebase remain unverified. Community comments point to a separate, earlier claim: a commenter cites a note in the repository stating that on December 7, 2026, Levent Alpöge announced he and a colleague had used Claude to obtain results on related problems \(families 383 and 384\) by sharing Lean formal problem statements.

**「Verification burden」** Because the claimed proofs are machine-checked in Lean rather than peer-reviewed on paper, the practical next step is independent reproduction of the build: reviewers must compile the roughly 100kloc of Lean code \(about 27kloc for abc and 70kloc for transcendence, excluding Mathlib\) and confirm the stated axioms and imports. The source says MIT and Waterloo researchers have reported that the core formalizations pass checks, but it also says some extended conclusions and the full codebase remain unverified, so downstream users should treat the abc and Extended Riemann Hypothesis results as pending until that remaining verification is complete.

**「Community discussion」** Commenters focused on scale and provenance: one cited roughly 100kloc of Lean code excluding mathlib, split about 27kloc for abc and 70kloc for transcendence, while another noted the repository&\#x27;s history file credits Levent Alpöge with December 7, 2026 results on related problem families obtained using Claude. Others questioned why Alpöge pre-announced results without releasing them, and one commenter framed the batch as yielding a second, apparently distinct RH proof within three weeks.

**Tags**: `#formal-verification`, `#Lean`, `#number-theory`, `#AI-for-mathematics`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [MediaTek Wi-Fi driver flaws allow WPA2/WPA3 bypass, researcher says](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany reported on December 12 that flaws in MediaTek&\#x27;s mt\_wifi access point driver let an attacker join WPA2 or WPA3 networks without a password, recover WPA3 session keys, or trigger a router reboot before authentication. He said he tested the issues on a GL.iNet GL-MT6000 router and that every firmware he checked remained unpatched. The disclosure was posted to the oss-security mailing list; no CVE identifiers, affected driver versions, or vendor fix timeline were given in the supplied material.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** MediaTek&\#x27;s mt\_wifi driver differs from the open-source mt76 driver in that it performs authentication, the 4-way handshake, SAE and WPS inside the kernel rather than delegating them to hostapd, so flaws in that code sit below the userspace supplicant. The researcher tested the issues over the air against his own GL.iNet GL-MT6000 running firmware 4.11.4 with mt\_wifi 7.6.7.1, the latest stable release at publication, from a device that did not know the Wi-Fi password.

**「Impact」** Because MediaTek chips are widely used in routers and access points, including hardware supported by OpenWrt, the flaws could affect many deployments beyond the tested GL-MT6000. Until MediaTek or router vendors publish fixed firmware, administrators of MediaTek-based access points should treat WPA2/WPA3 password protection on those devices as potentially unreliable and watch for vendor advisories.

**「Community discussion」** Commenters noted that a similar flaw was found in Broadcom&\#x27;s home router Wi-Fi stack, which one said allowed unauthenticated remote code execution and received no CVE because Broadcom considered it unnecessary. Another commenter recalled an older WPS authentication bypass that worked even when WPS was disabled in the router configuration, and one GL-MT6000 owner reported finding SSH exposed on all interfaces with password authentication enabled by default.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>

</ul>
</details>

**Tags**: `#wireless-security`, `#MediaTek`, `#WPA3`, `#router-firmware`, `#vulnerability-disclosure`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 2026.12.2 Ships Critical Security Fix](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant released version 2026.12.2 as a critical security update, announced in a blog post dated December 11. The advisory is tied in community discussion to an underlying orjson bug, with commenters linking to a related Hacker News thread and to a Trail of Bits post about an unpatched critical vulnerability. The source material does not specify the affected versions, the exact flaw, or whether exploitation has been observed, so those details remain unconfirmed here. Users running earlier releases should treat upgrading as time-sensitive.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** Home Assistant relies on orjson, a Python library for handling JSON, and on December 10, 2026, security researchers at Trail of Bits publicly disclosed critical vulnerabilities in it. Home Assistant then released version 2026.12.2 to address the flaws, which per LWN could let a remote attacker bypass authentication and access a system. The patch replaces the unpatched orjson with meteorjson, and Nabu Casa also cut Link remote access for 2026.12.1 and older.

**「Impact」** Users who expose Home Assistant beyond a private network, such as through remote access, face the most direct exposure until they upgrade; one commenter noted they were largely protected because they reach the instance only over WireGuard. Commenter wumms reported losing all device names after upgrading from 2026.9 on Docker with an external config directory, suggesting some setups may not match the migration path described in Home Assistant&\#x27;s November naming-change post, so backing up before upgrading is prudent.

**「Community Discussion」** Commenters pointed to a separate Hacker News thread on the underlying orjson bug and to a Trail of Bits post about an unpatched critical vulnerability, framing the patch as a response to a known flaw. Views on upgrading diverged: calpaterson called Home Assistant among the easiest software to upgrade, citing one-click updates with automatic backups, while wumms reported losing device names after jumping from 2026.9.

<details><summary>References</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026 . 12 . 2 - Home Assistant</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>

</ul>
</details>

**Tags**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`, `#orjson`

---

<a id="item-tech-news-4"></a>
### [Researcher uses GPU image matching to find re-used Alzheimer&\#x27;s figures](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

A researcher applied GPU-based image matching to compare every image region against every other region from the same author across Alzheimer&\#x27;s papers, detecting identical pixels despite cropping, rescaling, rotation, mirroring, recolouring and contrast inversion. The reported cost was under $100 and a few days on a single GPU. The work is a methodological demonstration of automated figure-reuse screening rather than a formal audit with published retraction counts, and commenters noted that retracted papers often lose their figure files and many NIH author manuscripts never included them.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** The investigation builds on earlier scrutiny of image duplication in Alzheimer&\#x27;s research, which commenters linked to prior Hacker News discussions of the topic. Handmer&\#x27;s post describes the method as a direct test: a GPU compared every image region from the same researcher against every other region, allowing for cropping, rescaling, rotation, mirroring, recolouring and contrast inversion, and screened 86,000 open-access figures from the top 200 Alzheimer&\#x27;s research groups. The post also notes that a general model found image problems in only 1 of 46 retracted papers, whereas GPU image detectors found a repeated panel in 59% of random papers.

**「Impact」** The low reported cost and short runtime raise a concrete question for publishers: if one person can run this screening on a weekend, journals could plausibly apply it to every submission rather than only to flagged cases. The main practical obstacle raised is data availability, since missing figure files in retracted papers and NIH manuscripts limit what can be checked after the fact.

**「Community discussion」** Commenters debated whether the matching could be extended to all images rather than filtered by authorship, and questioned why journals do not already run such checks given the reported cost. An Alzheimer&\#x27;s researcher \(self-described h-index 35\) pushed back on the common claim that a few falsified papers sent the field down a failed amyloid path, arguing amyloid&\#x27;s role is among the most replicated findings in medicine; others criticised the write-up&\#x27;s AI-assisted prose as hard to read despite the work&\#x27;s value.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://aicrier.com/post/nwv6nj28586yc9870r9t">Casey Handmer&#x27;s AI audit finds Alzheimer&#x27;s image reuse</a></li>

</ul>
</details>

**Tags**: `#research-integrity`, `#image-analysis`, `#gpu-computing`, `#alzheimers-research`, `#scientific-publishing`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs as Socially Constructed Relationships](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Sean Goedecke argues that software bugs are not brute facts like speed or memory usage, but judgments about the relationship between a program and the people who use and maintain it. The essay responds to the common intuition that bugs are obviously real, using engineering anecdotes to show that what counts as a bug depends on who is doing the counting.

**「Solution」** Goedecke illustrates the claim with &\#x27;bug features&\#x27;: he spent days making an onboarding flow &\#x27;smart&\#x27; by hiding settings users could not interact with, only to receive bug reports that settings were missing. Showing users what they could not set up mattered as much as showing what they could, so the change was reverted and the &\#x27;bug&\#x27; was &\#x27;fixed.&\#x27; He extends this to absent features, which users experience as bugs regardless of whether the developer tried and failed or never got around to implementing them, and to &\#x27;you&\#x27;re holding it wrong&\#x27; cases like Linux installation, where only sufficiently skilled users get to decide whether something is a bug. He acknowledges obvious bugs such as crashes, 500 errors, and compilers rejecting valid code, but argues these are the uncontested end of a socially constructed spectrum, not evidence that bugs are intrinsic. The taxonomy of who defines bugs runs from small projects, where the developer&\#x27;s intent governs, to larger projects, where users&\#x27; expectations govern, to large companies, where owners and managers decide, sometimes privileging enterprise customers over free users. Because users are not monolithic, deciding whose expectations matter is itself a hard balancing act. Goedecke concludes that bug-free code is a conceptual impossibility, since it would require developers, bosses, and users to agree perfectly on what the program ought to be, though reducing obvious bugs remains worthwhile.

**「Takeaway」** Goedecke&\#x27;s core thesis is that bugs are relational judgments rather than intrinsic properties, so no amount of engineering skill or AI capability can eliminate them entirely. Understanding this, he argues, keeps expectations reasonable and prevents engineers from beating themselves up over an irreducible social problem.

**Tags**: `#software-engineering`, `#requirements-and-expectations`, `#product-management`, `#conceptual-framing`, `#engineering-culture`

---