---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 42 items, 14 important content pieces were selected

---

**Technology News**
1. [Mistral Announces Mistral 5 Nano and Flash Models](#item-tech-news-1) ⭐️ 8.0/10
2. [Keycloak authentication bypass and account takeover vulnerability](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux kTLS “Dirty Wrap” flaw enables local root escalation](#item-tech-news-3) ⭐️ 8.0/10
4. [PHP shell-escaping bypass enables command injection with legacy charsets](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic Offers Grants to Test Claude-Generated Conjectures](#item-tech-news-5) ⭐️ 7.0/10
6. [1Password autofill reportedly leaked names, emails, and partial card numbers](#item-tech-news-6) ⭐️ 7.0/10
7. [Magnolia launches free post-quantum CA in Europe](#item-tech-news-7) ⭐️ 7.0/10
8. [Go 1.28 Release Candidate Adds vetfiles and Doc-Comment Changes](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenCode v2.6.0 moves desktop app from Electron to Rust Rune](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [Internet Nostalgia Is Really Teenage Nostalgia](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [欧盟委员会因成瘾性设计对 TikTok 罚款 19.1 亿欧元](#item-finance-news-1) ⭐️ 8.0/10
2. [Chicago Fed&\#x27;s Goolsbee flags AI data-center buildout as inflation risk](#item-finance-news-2) ⭐️ 7.0/10
3. [美参议院通过网联汽车安全法案，拟禁中国车企在美销售至2042年](#item-finance-news-3) ⭐️ 7.0/10
4. [Kuaishou fined 417 million yuan over unverified food-delivery merchants](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Mistral Announces Mistral 5 Nano and Flash Models](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral has announced its Mistral 5 Nano and Flash models, with the release drawing substantial Hacker News discussion about benchmark performance, parameter efficiency, and competitiveness against rival models. Commenters report that Nano scores 64 on the AA cyber index, matching Kimi K3.1, and that Flash reached a Pareto frontier in one commenter&\#x27;s data analytics exam with 41 of 43 questions correct. These are community-reported results and vendor claims rather than independently verified measurements, and the announcement itself was not available in the supplied source content.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「Background」** Mistral&\#x27;s earlier Large 4 model was rated a &quot;C&quot; on a commenter&\#x27;s data-analytics exam, and the same commenter describes Mistral as having lagged behind rivals before this release. The new Nano and Flash models are being compared against that earlier generation and against competing models such as DeepSeek V4.1 Flash and Qwen 3.8, with commenters citing Artificial Analysis benchmark scores.

**「Practical implications」** Commenters report that Nano&\#x27;s cybersecurity benchmark scores make it a candidate for cheap, always-on scanning on every commit, and that it can run locally in 5- or 6-bit quantization on hardware such as a DGX Spark or Strix Halo, though with some expected quality loss. Flash&\#x27;s price-class competitiveness is less clear-cut: one commenter notes that GPT-6.2 Sol uses roughly 65% fewer output tokens on the same benchmark suites, so despite charging 16.7 times as much per output token, Sol at maximum reasoning effort costs only about 22% more per benchmark.

**「Community Discussion」** Commenters debated how much the benchmarks reflect real-world use, with one noting that Nano&\#x27;s cybersecurity scores make it attractive for cheap, always-on scanning and that it can run locally on modest hardware such as a DGX Spark or Strix Halo at 5-bit or 6-bit quantization. Others argued that Mistral has made a significant parameter-efficiency breakthrough but remains far from the Pareto frontier, citing Artificial Analysis figures that gpt-6.2-sol uses roughly 65% fewer output tokens and costs only about 22% more per benchmark despite charging 16.7 times as much per output token.

**Tags**: `#LLM release`, `#Mistral`, `#model efficiency`, `#benchmarks`, `#open source AI`

---

<a id="item-tech-news-2"></a>
### [Keycloak authentication bypass and account takeover vulnerability](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

A critical Keycloak vulnerability allows authentication bypass and account takeover, reportedly affecting both passkeys and federated login. The linked NVD entry provides limited technical detail, and commenters noted that the affected version range was not immediately clear from the source.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Background」** Keycloak&\#x27;s identity brokering lets users sign in through external identity providers such as Apple or Google and be mapped to local accounts. According to Red Hat&\#x27;s advisory, the flaw arises because Keycloak records that a brokered login flow finished without tracking which user completed it, letting an attacker with a valid brokered account manipulate the active user in the session and log in as any local user, including realm administrators.

**「Impact」** Organizations running Keycloak should identify whether their deployments use passkeys or federated identity providers, since commenters report those paths are affected. One commenter who had just rolled out passkeys in their organization described the issue as severe, while another noted that internal-only deployments may be less exposed.

**「Community discussion」** Commenters debated whether Keycloak&\#x27;s large feature set creates too much attack surface, with one self-hosting developer saying repeated security issues make the product harder to sell. Another shared a practical upgrade pitfall: migrating from an old version can trigger a long-running index creation on a large EVENT\_ENTITY table that locks the database, so truncating the table and setting an event expiration before upgrading may help.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>
<li><a href="https://cert.europa.eu/publications/security-advisories/2026-029/pdf">Critical Vulnerability in Keycloak 2026-12-17 - cert.europa.eu</a></li>

</ul>
</details>

**Tags**: `#security`, `#keycloak`, `#authentication`, `#open-source`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Linux kTLS “Dirty Wrap” flaw enables local root escalation](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

Security researcher Juan Agustin Niccolini has published exploit code for “Dirty Wrap” \(CVE-2026-145930\), a Linux kernel TLS \(kTLS\) flaw that lets a local user modify read-only files in the page cache and escalate to root. The flaw affects unpatched Linux v4.20 through v7.4-rc6 and some backported kernels such as RHEL 8.10, and exploitation was verified under default configurations on six major distribution families, including RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8–10, Debian 12/13, and Ubuntu 24.04. It is not remotely exploitable: an attacker needs local code execution and the tls module loaded, though the source notes a possible escape from a default Docker container if the host has loaded that module. RHEL/CentOS 6 and 7 are unaffected, and Ubuntu 26.04 is described as generally difficult to exploit because it restricts loading the tls module by default.

telegram · zaihuapd · Dec 17, 03:32

**「Background」** The flaw is in kTLS, the Linux kernel&\#x27;s TLS module, and lets an unprivileged user overwrite the page cache of files they can only read, which is the mechanism behind the root escalation. The researcher&\#x27;s write-up traces the root cause to an unchecked agreement in the splice code path that handles kTLS records.

**「Impact」** Administrators running affected kernels should treat local access as a potential root compromise and check whether the tls module is loaded, since the published exploit targets that configuration. Container operators should also consider the reported escape path when the host kernel has kTLS enabled.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE - 2026 - 145930 &quot; Dirty Wrap &quot;: Linux privilege...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#privilege escalation`, `#kTLS`, `#container escape`

---

<a id="item-tech-news-4"></a>
### [PHP shell-escaping bypass enables command injection with legacy charsets](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 7.0/10

PHP disclosed CVE-2026-128988, a critical command-injection vulnerability in which shell escaping can be bypassed when legacy character sets are in use. The advisory affects multiple PHP branches, and the linked PHP changelogs list fixes for PHP 8.6, 8.5, 8.4, 8.3, and 8.2. Exploitation requires a non-UTF-8 locale, which limits real-world exposure.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「How the bypass works」** PHP&\#x27;s shell-escaping functions can fail to escape shell metacharacters whose byte value is part of a valid multibyte character in the current locale, according to the advisory. An attacker who controls data passed through such escaping can then execute arbitrary commands with the privileges of the PHP process.

**「Impact」** Operators running PHP in non-UTF-8 locales should treat shell-escaping calls as potentially unsafe until they apply the patched releases for their branch.

**「Community discussion」** Commenters noted that non-UTF-8 locales remain in use because older CJK applications and binaries can mangle or crash on UTF-8 input, and one commenter said updating six servers took about five minutes. Another observed that seven apparently unrelated reporters were credited on the bug, speculating that automated tooling may have helped find it.

<details><summary>References</summary>
<ul>
<li>Shell escaping bypass with legacy charsets can lead to command injection · Advisory · php/php-src · GitHub</li>
<li>Shell escaping bypass with legacy charsets can lead to command injection (CVE-2026-128988) | HOL Guard CVE</li>

</ul>
</details>

**Tags**: `#PHP`, `#security vulnerability`, `#command injection`, `#character encoding`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Anthropic Offers Grants to Test Claude-Generated Conjectures](https://www.anthropic.com/conjectures) ⭐️ 7.0/10

Anthropic has published a collection of scientific conjectures generated by Claude and is offering researchers grants to test them experimentally. Each grant includes $120,000 in cash and $100,000 in Claude credits per conjecture. The conjectures are an announcement rather than a peer-reviewed result, and their novelty and validity have not been independently verified here.

hackernews · acossta · Dec 17, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50938868)

**「Background」** Anthropic&\#x27;s Claude Conjectures is an open catalog of candidate biological discoveries generated by its molecular biology team and teams of Claude agents searching public scientific data. The catalog&\#x27;s own description says the entries are evidence-supported and refined by Anthropic scientists but have not been peer reviewed or confirmed by experiment, which is why the accompanying grants are intended for researchers to test them.

**「Impact」** Researchers who take up the grants must validate the conjectures in wet labs, where consumables and experimental capacity may constrain how many ideas can be tested; commenters questioned whether the per-conjecture award is sufficient for that work.

**「Community Discussion」** Commenters argued that AI-generated ideas still depend on outside organizations or automated laboratories to run experiments, and one raised concern that Anthropic&\#x27;s funding could serve to legitimize its models&\#x27; capabilities. A lab-experienced commenter said the grant amount may be too small for wet-lab consumables.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://conjectures.claude.com/about">About Claude Conjectures</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#LLM research`, `#scientific discovery`, `#research funding`, `#Anthropic`

---

<a id="item-tech-news-6"></a>
### [1Password autofill reportedly leaked names, emails, and partial card numbers](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

A Terra Security report says 1Password&\#x27;s browser extension autofill leaked personal data including names, emails, and partial card numbers. The report&\#x27;s scope is unclear: its demo page reportedly runs checks only in Chromium browsers \(Chrome, Edge, or Brave\), and the source provides no details on affected versions, other browsers, or whether a fix has shipped.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Background」** Terra Security&\#x27;s report describes a demonstration in which web pages could infer names, email addresses, and partial card numbers from 1Password&\#x27;s autofill menu. The report says the name and card-number leaks were fixed, while email addresses still leak by default. The demo page&\#x27;s checks reportedly run only in Chromium browsers, leaving the scope for other browsers and password managers unclear.

**「Impact」** Users who rely on the 1Password browser extension for autofill should treat the reported leak as a reason to check whether their browser and extension version are affected, since the disclosure does not establish whether other browsers or password managers share the behavior.

**「Community discussion」** Commenters debated whether the flaw is specific to 1Password or reflects a broader browser security model problem, with one arguing that injecting a password manager into the browser&\#x27;s untrusted sandbox is inherently risky and another saying the issue feels like a browser-model failure rather than a 1Password-specific one. A commenter noted that 1Password moved the full password manager into the extension after Manifest V2 deprecation, and others asked whether the leak applies to all browsers and whether vault locking or clipboard clearing could mitigate it.

<details><summary>References</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1Password Autofill Leaked Name, Email &amp; Card Digits</a></li>

</ul>
</details>

**Tags**: `#security`, `#password-managers`, `#browser-extensions`, `#privacy`, `#autofill`

---

<a id="item-tech-news-7"></a>
### [Magnolia launches free post-quantum CA in Europe](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia has announced a free, European-operated post-quantum certificate authority. The announcement points to Merkle Tree Certificates and ACME issuance as part of the service, but the supplied material provides no technical documentation, certificate profiles, availability dates, or evidence of adoption. The underlying cryptography is not new, and the source does not establish which post-quantum algorithms or trust-store arrangements Magnolia will use.

hackernews · toomuchtodo · Dec 17, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50942178)

**「Background」** Merkle Tree Certificates \(MTCs\) are an IETF PLANTS draft specification for compact, efficient post-quantum certificates, with issuance requests made over ACME. Cloudflare and Let&\#x27;s Encrypt have both described plans to use MTCs for post-quantum web authentication, so Magnolia&\#x27;s announcement follows an emerging approach rather than introducing a new certificate format.

**「Community discussion」** Commenters raised two practical questions: whether ACME issuance with batched Merkle Tree Certificates would require clients to poll until the next tree head is published, and whether Magnolia might issue intermediate certificates to ccTLD operators to distribute load and improve resilience. One commenter also cautioned that a “post-quantum” label generally means no publicly disclosed classical or quantum attack is known, not that a proof rules out quantum advantage.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/pq-ca-with-mtcs/">Building a post - quantum certificate authority with Merkle Tree ...</a></li>
<li>A Post-Quantum Future for Let&#x27;s Encrypt - Let&#x27;s Encrypt</li>
<li>draft-ietf-plants-merkle-tree-certs-09 - Merkle Tree Certificates</li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#PKI`, `#certificate authority`, `#Merkle Tree Certificates`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Go 1.28 Release Candidate Adds vetfiles and Doc-Comment Changes](https://go.dev/doc/go1.28) ⭐️ 7.0/10

Go 1.28 has reached release candidate status, a pre-release stage rather than a final release. The release notes highlight tooling changes including vetfiles, which extend the analysis framework for library authors, and a change in which cmd/gofmt and go fmt no longer rewrite ASCII quote sequences in doc comments into Unicode.

hackernews · typical182 · Dec 17, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50938897)

**「Background」** Go 1.28 is still a release candidate, not a final release; the official release notes state that Go 1.28 is not yet released. The candidate includes tooling changes such as vetfiles and a change to how gofmt and go fmt handle ASCII quote sequences in doc comments.

**「Community Discussion」** Commenters focused on vetfiles, with one arguing it closes a library-usability gap by making the analysis framework shareable rather than requiring separate binaries and repeated linting steps. Another commenter questioned new composite-literal initialization syntax, comparing it to C++ initialization complexity.

<details><summary>References</summary>
<ul>
<li>Go 1.28 Release Notes - The Go Programming Language</li>

</ul>
</details>

**Tags**: `#Go`, `#programming languages`, `#release candidate`, `#static analysis`, `#tooling`

---

<a id="item-tech-news-9"></a>
### [OpenCode v2.6.0 moves desktop app from Electron to Rust Rune](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

OpenCode&\#x27;s v2.6.0 changelog describes replacing the desktop app&\#x27;s Electron shell with a native Rust stack called Rune. The linked benchmarks cited in discussion measure Windows warm startup at 556 ms to first paint and 597 ms to input-ready for Electron, versus 38.1 ms and 40.0 ms for Rune, roughly 15x faster rather than the headline&\#x27;s 100x claim. The changelog is the primary account of the migration; no source content was supplied beyond the item description and comments.

hackernews · wondersky · Dec 17, 15:01 · [Discussion](https://news.ycombinator.com/item?id=50936753)

**「Why it matters」** Electron desktop apps bundle a full browser engine, which simplifies cross-platform UI development at the cost of memory and startup overhead. Rune is presented as a native Rust alternative for the same desktop and web surface, so the comparison is between a bundled Chromium runtime and a Rust-built shell.

**「Tradeoffs for builders」** The measured gains are limited to Windows warm startup, so cold-start and cross-platform behavior are not established by the cited numbers. Commenters also flag Rust build costs: one developer reports that compilation requires substantial disk space and is slow, with caching to speed it up increasing disk use further.

**「Community discussion」** A commenter who checked the linked PRs found the roughly 15x first-paint and input-ready figures and judged them reasonable, while noting the 100x headline is unsupported. Others argued that rising RAM prices have renewed interest in memory-efficient native stacks, and one Rust user said compile time and disk usage pushed them toward Go for some projects.

**Tags**: `#electron`, `#rust`, `#desktop-apps`, `#performance`, `#open-source`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Internet Nostalgia Is Really Teenage Nostalgia](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 18, 00:00

**「Background」** A wave of nostalgia for the pre-2005 internet—forums, IRC, and the feeling of making friends by chatting with strangers—has been triggered by Randall Munroe&\#x27;s xkcd comic &quot;Internet Friends.&quot; Sean Goedecke, who came of age on that text-heavy, dial-up-era web, argues that the longing for it misdiagnoses what was actually lost.

**「Solution」** Goedecke contends that the qualities people romanticize—giddy excitement at novelty, endless free time for niche communities, and an obsession with inside jokes as proof of authenticity—were traits of being a teenager, not of the medium. The nostalgic testimonials he cites are all ordinary childhood experiences: first girlfriends, lasting friend groups, minds opened to new ideas. Each generation has had them through whatever platform was current, from phpBB and IRC to Reddit and YouTube to Discord and Twitch, and the demand for niche communities will persist. He also warns that nostalgia whitewashes the old web&\#x27;s genuine hostility: the &quot;there are no girls on the internet&quot; refrain, contempt culture, and gatekeeping that kept communities niche but punished anyone on the wrong side of it. If someone truly wants that experience, he notes, 4chan has run largely unchanged since 2003—but most people don&\#x27;t, because it comes with proximity to regressive trends and worse discussion than better-moderated spaces. He rejects the claim that niche, feed-free spaces are harder to find now, pointing to Discord, small subreddits, and Bluesky, and attributes his own reduced participation to having other things going on in life rather than higher barriers.

**「Takeaway」** What people miss is not the old internet but the experience of encountering friends, ideas, and subcultures for the first time—and that feeling can&\#x27;t be rebuilt with a better platform.

**Tags**: `#internet culture`, `#nostalgia`, `#online communities`, `#opinion essay`

---

## Financial News

<a id="item-finance-news-1"></a>
### [欧盟委员会因成瘾性设计对 TikTok 罚款 19.1 亿欧元](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 8.0/10

欧盟委员会依据《数字服务法案》对 TikTok 处以 19.1 亿欧元罚款，称其无限滚动、自动播放和个性化推荐等设计对用户尤其是未成年人的身心健康构成严重风险，并要求其在 2027 年 5 月底前提交整改计划。TikTok 表示强烈反对，称该决定出于政治原因而非客观证据，并将向欧盟法院上诉。

telegram · zaihuapd · Dec 17, 14:32

**「Background」** The Digital Services Act is the EU&\#x27;s rulebook requiring large online platforms to assess and reduce risks their services pose to users, including minors. The Commission&\#x27;s fine is the largest imposed under the law since it took effect, and TikTok says it will challenge the decision in EU courts.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act">Commission fines TikTok €1.91 billion for breaching the ...</a></li>
<li>TikTok Fined $2B by European Union for ‘Addictive Design’ That’s Proven ‘Harmful’ to Young Users</li>

</ul>
</details>

**Tags**: `#regulation`, `#Digital Services Act`, `#TikTok`, `#EU`, `#platform liability`

---

<a id="item-finance-news-2"></a>
### [Chicago Fed&\#x27;s Goolsbee flags AI data-center buildout as inflation risk](https://www.cnbc.com/2026/12/17/ai-inflation-goolsbee-fed.html) ⭐️ 7.0/10

Chicago Fed President Austan Goolsbee said Thursday that inflation from the AI data-center buildout is shifting toward persistent, demand-driven overheating, and he declined to commit to the Fed&\#x27;s next rate move. His comments came eight days after the Fed raised its benchmark rate by a quarter point to a range of 4%-4.25%.

rss · CNBC Finance · Dec 17, 19:40

**「Background」** Inflation has run above the Fed&\#x27;s 2% target for nearly six years, and economists generally expect the November core personal consumption expenditures price index, due next week, to rise to 3.4%. Goolsbee is not a voting member of the rate-setting Federal Open Market Committee this year but will be in 2027.

**「Impact」** Goolsbee said he will watch prices for items such as consumer electronics to judge the AI impact, noting that in the past six months cost pressure has been &quot;jumping out of its lane&quot; beyond AI-focused sectors.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#inflation`, `#artificial intelligence`, `#interest rates`

---

<a id="item-finance-news-3"></a>
### [美参议院通过网联汽车安全法案，拟禁中国车企在美销售至2042年](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

美国参议院于12月16日一致通过《2026年网联汽车安全法案》修正版，拟禁止中国、俄罗斯、伊朗和朝鲜车企的整车在美国进口、销售或制造，期限至少到2042年。该法案目前退回众议院重新表决，尚需总统签署才能成为法律。

telegram · zaihuapd · Dec 17, 07:50

**「背景」** 修正版对网联汽车通信软硬件分阶段设限，并将中资持股的适用门槛上调为2029年前25%、2030年起20%。中国外交部发言人郭嘉昆12月17日回应称，中方敦促美方停止泛化国家安全概念、停止将经贸问题政治化，并表示将密切关注事态发展、维护中国企业正当权益。

**Tags**: `#US-China trade`, `#automotive industry`, `#connected vehicles`, `#legislation`, `#national security`

---

<a id="item-finance-news-4"></a>
### [Kuaishou fined 417 million yuan over unverified food-delivery merchants](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation said Kuaishou failed to verify the qualifications of 3,740 food-delivery merchants on its platform, and ordered it to pay 417 million yuan in fines and confiscated proceeds and to suspend new food-delivery merchant onboarding for three months. The regulator also fined the platform&\#x27;s legal representative and food-safety director a combined 3.2729 million yuan, and said all the restaurants involved have been removed.

telegram · zaihuapd · Dec 17, 10:30

**「Background」** &quot;Ghost restaurants&quot; are unlicensed or falsely registered food-delivery outlets that platforms are required to screen out before allowing them to take orders.

**「Impact」** The penalty is a direct cost to Kuaishou and blocks it from signing up new food-delivery merchants for three months, while the regulator said it will step up its nationwide campaign against ghost restaurants.

**Tags**: `#regulation`, `#food-delivery`, `#Kuaishou`, `#China`, `#enforcement`

---