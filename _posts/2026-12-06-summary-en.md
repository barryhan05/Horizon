---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 33 items, 13 important content pieces were selected

---

**Technology News**
1. [Anthropic and OpenAI Report Cryptography Weaknesses Found by AI Models](#item-tech-news-1) ⭐️ 9.0/10
2. [OpenAI claims AI found exotic four-spheres, challenging smooth Poincaré conjecture](#item-tech-news-2) ⭐️ 9.0/10
3. [P-256 weakening claim sparks debate on scope and risk](#item-tech-news-3) ⭐️ 8.0/10
4. [NIST to Accelerate Retirement of Quantum-Vulnerable Encryption](#item-tech-news-4) ⭐️ 8.0/10
5. [Essay Argues Agent Memory Should Learn, Not Be Engineered](#item-tech-news-5) ⭐️ 7.0/10
6. [DKIM&\#x27;s 2007 Debut Coincided With Debian&\#x27;s Weak-Key Bug](#item-tech-news-6) ⭐️ 7.0/10
7. [ESLint Maintainers Explain Why They Aren&\#x27;t Rewriting in Rust](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenSSH changes default generated key type to ECDSA NISTP384](#item-tech-news-8) ⭐️ 7.0/10
9. [Musk admits Tesla HW3 chip defect affecting about 4 million cars](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Trump Signs BAAJA Permitting Overhaul Into Law](#item-finance-news-1) ⭐️ 8.0/10
2. [US House panel releases Huang deposition; Nvidia delays quarterly report over internal control weaknesses](#item-finance-news-2) ⭐️ 8.0/10
3. [黄仁勋称特朗普最初要求英伟达在华芯片销售分成50%，最终定为25%](#item-finance-news-3) ⭐️ 8.0/10
4. [OpenAI Shifts Focus to Revenue Ahead of 2027 IPO](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic and OpenAI Report Cryptography Weaknesses Found by AI Models](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 9.0/10

Anthropic and OpenAI issued a joint statement saying researchers at both labs, while testing unreleased models, separately found weaknesses in some of the cryptography protecting the internet. The statement says the flaws are in the underlying mathematics and have always existed, do not affect NIST&\#x27;s post-quantum standards, and are not an immediate threat to the public. The companies say they reported the findings to the U.S. government, are accelerating their own migration to post-quantum cryptography to the first half of 2027 \(with critical systems earlier\), and are not publishing their methods or exact discovery timelines. The statement also says the weaknesses are unrelated to Anthropic&\#x27;s recent lattice cryptography papers.

hackernews · aghuang · Dec 5, 17:22 · [Discussion](https://news.ycombinator.com/item?id=50775641)

**「Background」** The statement points readers to a government call to accelerate migration to post-quantum cryptography, the NIST standards built on different mathematical principles than the affected schemes. A separate industry statement urging adoption of post-quantum encryption was issued by Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle, according to The Guardian&\#x27;s December 3 report.

**「Impact」** The statement says the weaknesses do not affect NIST&\#x27;s post-quantum standards and are not an immediate threat to the public, but Anthropic and OpenAI say they have moved their own post-quantum migration deadline up to the first half of 2027, with critical systems completed earlier. Organizations relying on RSA or elliptic-curve cryptography face a planning question rather than an emergency: the labs did not publish their methods or discovery timelines, so defenders cannot independently assess the specific weakness.

**「Community Debate」** Commenters debated whether withholding the findings is justified: bawolff argued that because both labs found the weakness independently, others with similar resources could likely find it too, and that defenders need details to make risk-management choices. GrantMoyer pointed to an apparent tension between citing Shafi Goldwasser on the harm of slowing legitimate research and the labs&\#x27; decision to restrict access and withhold methods. ollin linked a speculative hypothesis that a new algorithm reduces N-bit elliptic-curve security from N/2 to N/3 bits while leaving RSA unaffected, and bramhaag quoted djb noting that some broken curves can be proven in a tweet without revealing the attack.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances in...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption">‘No longer a drill’: OpenAI , Anthropic and Microsoft... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI safety`, `#security`, `#disclosure policy`, `#industry news`

---

<a id="item-tech-news-2"></a>
### [OpenAI claims AI found exotic four-spheres, challenging smooth Poincaré conjecture](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) ⭐️ 9.0/10

A Telegram post reports that OpenAI claims its internal AI model constructed exotic four-spheres that would serve as counterexamples to the four-dimensional smooth Poincaré conjecture. According to the post, these spaces can be continuously deformed into the standard four-sphere but cannot be transformed to and from it smoothly, and the paper uses knot-theory tools to detect the difference, noting that even after removing a small piece each counterexample cannot be smoothly embedded in the standard four-sphere. The claim is unverified: the only supplied evidence is the Telegram post and a linked preprint URL, with no independent verification, peer review, or corroborating sources. If confirmed, it would resolve a long-standing open problem in four-dimensional topology.

telegram · zaihuapd · Dec 5, 05:50

**「Background」** The smooth four-dimensional Poincaré conjecture holds that any smooth 4-manifold homotopy equivalent to the standard 4-sphere is diffeomorphic to it—that is, it can be smoothly deformed into the standard sphere, not merely continuously. The claim rests on a manuscript titled &quot;Exotic four-spheres detected by Khovanov homology,&quot; dated December 4, 2026 and hosted in OpenAI&\#x27;s GitHub math repository; an alphaXiv listing describes it as disproving the conjecture. A MathOverflow thread discussing which open problems an exotic S⁴ would settle also references the same December 4, 2026 manuscript, but the supplied material provides no independent verification or peer review.

**「Impact」** Because the result is unverified, its practical consequences remain uncertain; readers should treat the claim as an announced preprint rather than an established theorem until independent mathematicians check the construction and the Khovanov-homology argument. If the counterexamples hold up, they would overturn the expectation that smooth four-dimensional topology matches the standard four-sphere, a question distinct from the higher-dimensional cases settled by earlier work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alphaxiv.org/abs/2612.exotic-four-spheres-khovanov-homology">Exotic four - spheres detected by Khovanov homology | alphaXiv</a></li>
<li><a href="https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf">math/ preprints / Exotic - four - spheres -detected-by...</a></li>
<li><a href="https://mathoverflow.net/questions/518459/which-open-problems-are-settled-by-an-exotic-s4">gt.geometric topology - Which open problems are settled by an exotic ...</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#topology`, `#OpenAI`, `#research preprint`, `#unverified claim`

---

<a id="item-tech-news-3"></a>
### [P-256 weakening claim sparks debate on scope and risk](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

A Hacker News discussion centers on a post arguing that P-256 elliptic-curve cryptography &quot;is probably cooked,&quot; but the supplied material contains only the post&\#x27;s title and reader comments, not the underlying technical claims or evidence. Commenters describe the apparent result as an elliptic-curve-specific &quot;little-b&quot; break, noting that RSA-2048 and P-384 are reportedly treated as still acceptable, and debate whether this reflects a confirmed attack or a theoretical weakening that still requires undiscovered optimizations to become practical. The evidence quality and whether the break is confirmed or speculative cannot be verified from the item alone.

hackernews · int08h · Dec 5, 17:37 · [Discussion](https://news.ycombinator.com/item?id=50775795)

**「Background」** P-256 is a 256-bit elliptic-curve curve widely used in TLS certificates, signing, and key exchange, so claims about its weakening touch a large installed base. The discussion follows a broader shift in trust policy: Chrome plans to stop trusting P-256 CA keys on 15 March 2027, and such CAs signed 27.5% of new TLS certificates in November 2026, while Mozilla has described P-256 and RSA-2048 as weaker, noting 90.1% of certificates had one of those keys and none used a post-quantum key. Commenters also point to the practical task of locating P-256, Ed25519, and Curve25519 keys in SSH agents and PGP setups when assessing exposure.

**「Impact」** Commenters argue the practical concern extends beyond future signatures: data encrypted today under P-256 could be captured now and decrypted later, so secrets such as API keys or credentials sent over HTTPS would effectively become plaintext. That framing implies migration to stronger curves or algorithms is a data-retention question, not only a future-proofing one, though the source does not establish that any break is practical today.

**「Community discussion」** Commenters disagree on what the claim implies: dragontamer calls it a &quot;little-b&quot; break because RSA-2048 and P-384 are reportedly unaffected, and finds an ECC-specific break that spares RSA-2048 surprising. TheBlight speculates the result may be a theoretical weakening requiring yet-to-be-discovered intermediate optimizations, while SkyPuncher focuses on harvest-now-decrypt-later risk and charlieyu1 questions relying on 128-bit security at all.

<details><summary>References</summary>
<ul>
<li><a href="https://ctlogs.dev/blog/post-quantum-tls-certificates">Chrome P - 256 CA distrust: which CAs, 27.5% of certs | ctlogs.dev</a></li>
<li><a href="https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys">How to find and upgrade SSH and PGP keys using P ‑ 256 , ED25519...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#elliptic-curves`, `#P-256`, `#security`, `#post-quantum`

---

<a id="item-tech-news-4"></a>
### [NIST to Accelerate Retirement of Quantum-Vulnerable Encryption](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) ⭐️ 8.0/10

NIST said on December 3, 2026 that it will soon publish a revised schedule to accelerate the retirement of current encryption standards vulnerable to quantum attack, without giving a release date. After evaluating the findings of an Anthropic report, NIST said it remains confident in the security of its post-quantum cryptography standards. The agency urged organizations to speed up migration to post-quantum cryptography, prioritizing high-risk and critical applications and systems. The revised timeline itself has not yet been published, so the specific retirement dates remain unknown.

telegram · zaihuapd · Dec 5, 14:16

**「Background」** NIST&\#x27;s existing migration guidance, published as NIST IR 8547, sets a deprecation window in which quantum-vulnerable public-key algorithms such as RSA and elliptic-curve cryptography are deprecated after 2030 and disallowed under NIST standards and guidelines after 2035. The new statement says that schedule will be revised and accelerated, but the replacement dates have not yet been published.

**「Impact」** Organizations running quantum-vulnerable cryptography now face a shorter migration window than previously expected, though NIST has not yet published the revised retirement dates. NIST&\#x27;s guidance to prioritize high-risk and critical applications means operators should identify which systems depend on the affected standards first, rather than planning a uniform, organization-wide migration. NIST also reaffirmed confidence in its post-quantum standards after assessing Anthropic&\#x27;s research, so the recommended destination for migration remains unchanged.

<details><summary>References</summary>
<ul>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>
<li><a href="https://brlikhon.engineer/blog/post-quantum-cryptography-readiness-preparing-your-ai-systems-for-quantum-threats-in-2026">Post - Quantum Cryptography Readiness: Preparing Your AI Systems...</a></li>
<li><a href="https://pqc101.com/">Post - Quantum Cryptography , Explained</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">NIST Statement on Implications of Recent Research on... | NIST</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#security standards`, `#cryptographic migration`

---

<a id="item-tech-news-5"></a>
### [Essay Argues Agent Memory Should Learn, Not Be Engineered](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

A blog post on hatchery.build argues that agent memory systems should follow the &quot;bitter lesson&quot; and favor general learning over hand-engineered memory structures. The piece is an opinion and analysis essay rather than a product release or measured result, and it prompted detailed Hacker News discussion from practitioners. Commenters described failures in naive memory systems, including agents generalizing incorrectly when statements lack temporality or scope, and several reported building hand-rolled alternatives.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**「Background」** The post borrows the &quot;bitter lesson,&quot; Rich Sutton&\#x27;s observation that general methods which scale with computation tend to outperform approaches that bake in domain-specific human knowledge, even though the latter help in the short term. The essay applies that argument to agent memory, contending that hand-engineered memory structures should give way to more general learning. Commenters describe the practical failure modes of naive memory, such as agents misgeneralizing statements because temporality and scope are rarely specified.

**「Impact」** For engineers building LLM agents, the discussion highlights a concrete design concern: memory that stores statements without scope or time context can cause agents to treat past statements as binding constraints and push back on later, conflicting requests. Commenters who reported this behavior said they addressed it with custom pipelines rather than relying on built-in memory features.

**「Community Discussion」** Commenters largely agreed that naive memory systems underperform. One described abandoning built-in Claude Code memory after about a week and building a hand-rolled system of dated, slug-named directories kept off the agent&\#x27;s hot path; another argued real learning needs a pipeline that classifies claims, an ontology, and human review to resolve conflicts. A dissenting commenter urged readers not to over-constrain themselves and listed a multi-file memory layout \(CLAUDE.md, MEMORY\_INDEX.md, and related files\) as an alternative.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bitter_lesson">Bitter lesson - Wikipedia</a></li>
<li><a href="https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf">The Bitter Lesson - University of Texas at Austin</a></li>

</ul>
</details>

**Tags**: `#agent-memory`, `#LLM-agents`, `#AI-systems-design`, `#bitter-lesson`, `#software-engineering`

---

<a id="item-tech-news-6"></a>
### [DKIM&\#x27;s 2007 Debut Coincided With Debian&\#x27;s Weak-Key Bug](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

An analysis argues that DKIM&\#x27;s 2007 standardization, published as RFC 4871, landed in the middle of the Debian OpenSSL weak-key bug window: the flaw was introduced in 2006 and fixed in 2008 as CVE-2008-0166. Because DKIM public keys are published in DNS, keys generated on affected Debian systems during that period could remain discoverable and in use long after the fix. Hanno Böck, author of the badkeys scanning tool, says his latest scans still find a significant number of affected hosts even after his 2024 disclosures. The post is historical analysis rather than a new measurement or fix.

hackernews · robinpie · Dec 5, 19:12 · [Discussion](https://news.ycombinator.com/item?id=50776787)

**「Background」** CVE-2008-0166 stems from a Debian-specific patch to OpenSSL that broke the random number generator, making generated cryptographic keys predictable; the flaw was introduced in 2006 and formally disclosed in Debian advisory DSA-1571 in May 2008. DKIM was standardized as RFC 4871 in 2007, within that window, so keys generated on affected Debian and Ubuntu systems during that period could be weak. The article&\#x27;s argument is that this timing left such keys published in DNS long after the bug was fixed.

**「Operational consequence」** Because the badkeys project publishes the vulnerable private keys for standard sizes from 1024 to 4096 bits, any DKIM public key matching a known vulnerable fingerprint can be forged with a simple lookup, so affected domains cannot rely on DKIM to authenticate their mail. Hanno Böck&\#x27;s scans found affected hosts still present after his 2024 disclosures, and his 2024 talk reported hundreds of DKIM setups using the 2008 Debian OpenSSL keys, including Cisco, Oracle, Skype, and GitHub. Operators should check their published DKIM keys against badkeys and rotate any match.

**「Community Discussion」** Böck confirmed in comments that he raised the DKIM timing connection in 2024 and that affected hosts persist after his disclosures, while another commenter linked his earlier conference talk on breaking DKIM. A mail-hosting practitioner described choosing 1024-bit DKIM keys in 2019 because some legacy DNS providers could not accept TXT values over 255 characters, and said they finally moved to 2048-bit keys this year. One commenter proposed that the spec simply ignore DKIM when a key is known to be bad.

<details><summary>References</summary>
<ul>
<li><a href="https://ubuntu.com/security/CVE-2008-0166">CVE-2008-0166 | Ubuntu Debian DSA-1571-1 : openssl - predictable random number ... Debian and Ubuntu OpenSSL packages contain a predictable ... A 2008 Debian Bug Still Signs Corporate Email | Panke CVE-2008-0166 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.tenable.com/plugins/nessus/32305">Debian DSA-1571-1 : openssl - predictable random number ...</a></li>
<li><a href="https://www.kb.cert.org/vuls/id/925211/">Debian and Ubuntu OpenSSL packages contain a predictable ... A 2008 Debian Bug Still Signs Corporate Email | Panke CVE-2008-0166 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://badkeys.info/">badkeys</a></li>
<li><a href="https://media.ccc.de/v/god2024-56276-the-debian-openssl-bug-and">The Debian OpenSSL bug and other Public Private Keys The Debian OpenSSL bug and other Public Private Keys - Hanno ... Playlist for &quot;German OWASP Day 2024&quot; - media.ccc.de A 2008 Debian Bug Still Signs Corporate Email | Panke Breaking DKIM and BIMI with the 2008 Debian OpenSSL Bug</a></li>

</ul>
</details>

**Tags**: `#dkim`, `#email-security`, `#openssl`, `#vulnerability-history`, `#cryptography`

---

<a id="item-tech-news-7"></a>
### [ESLint Maintainers Explain Why They Aren&\#x27;t Rewriting in Rust](https://github.com/eslint/eslint/discussions/21626) ⭐️ 7.0/10

An ESLint maintainer discussion thread on GitHub addressed why the project is not being rewritten in Rust, prompting debate over performance, maintainer burden, and language choice. Commenters pointed to Oxlint, a high-performance JavaScript and TypeScript linter built on the Rust-based Oxc compiler stack, as an existing alternative. The thread drew substantial community engagement, with 245 points and 221 comments noted in the analysis. No source content was available, so the maintainers&\#x27; specific arguments are not detailed here.

hackernews · ksec · Dec 5, 13:19 · [Discussion](https://news.ycombinator.com/item?id=50773224)

**「Background」** ESLint is a JavaScript-based linter, and Rust alternatives have emerged as a performance-focused option: Oxlint, built on the Oxc compiler stack, is described in its documentation as removing structural bottlenecks that limit ESLint and as 50 to 100 times faster in its own benchmarks. Oxc has also discussed letting Oxlint depend on ESLint, running supported rules in Rust and unsupported rules in Node.js, an approach tied to an earlier &quot;complete rewrite of ESLint&quot; discussion. The maintainer discussion at issue is framed against that backdrop of existing Rust linters rather than a shipped rewrite.

**「What It Means」** Users concerned about ESLint&\#x27;s speed and memory use on large codebases can evaluate Oxlint as a Rust-based alternative rather than waiting for an ESLint rewrite, which the discussion indicates is not planned. Commenters described ESLint as slow and memory-heavy at scale, particularly when run across many users or on every CI pull request.

**「Community Reaction」** A commenter identifying as a Rust project member, JoshTriplett, asked users not to pressure maintainers of other projects to rewrite in Rust unless they are colleagues or paying for support. Others argued that &quot;fast enough&quot; is not a sufficient defense, with manlymuppet contending a faster program is simply a better one, while dabinat said building servers and developer tools in JavaScript was a mistake given how inefficiency compounds in CI and at multi-user scale.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/oxc-project/oxc/discussions/10342">Oxlint Plugins Written In JavaScript · oxc -project oxc · Discussion ...</a></li>
<li><a href="https://oxc.rs/docs/guide/usage/linter.html">A collection of high-performance JavaScript tools written in Rust</a></li>

</ul>
</details>

**Tags**: `#eslint`, `#rust`, `#javascript`, `#open-source`, `#performance`

---

<a id="item-tech-news-8"></a>
### [OpenSSH changes default generated key type to ECDSA NISTP384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 7.0/10

An OpenSSH commit changes the default key type produced by key generation from the previous default to ECDSA NISTP384. The change affects newly generated keys only; existing keys are not converted. Community discussion points to a follow-up commit adding support for composite ML-DSA 87 / ECDSA P384 signatures, tied to an IETF SSH composite-signature draft, though the source does not establish that this support has shipped in a release.

hackernews · throw0101d · Dec 5, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50772977)

**「Background」** OpenSSH&\#x27;s ssh-keygen previously generated Ed25519 keys by default; the new commit changes that default to ECDSA and raises the default ECDSA size from 256 to 384 bits, while explicit options such as -t ed25519 still work. The change is limited to the default key type and size in ssh-keygen.c, so existing keys are unaffected unless regenerated.

**「Migration impact」** Users generating new keys with the updated default will get ECDSA NISTP384 keys, so older servers and clients that lack P-384 support may reject them. A commenter advises backing up existing keys, appending the new key to authorized\_keys, and testing against the oldest servers before removing the old entry. The change also aligns with an IETF draft specifying composite ML-DSA/ECDSA signatures for SSH, which the source discussion says a follow-up commit adds support for.

**「Community discussion」** Commenters debated curve choice, with one arguing Curve448 offers a larger security margin than P-384 \(224 bits versus 192 bits\) and avoids NSA affiliation, but is less widely supported in internet standards. Another commenter advised backing up existing keys and appending new keys to authorized\_keys before removing old entries, testing against the oldest servers of each distribution first.

<details><summary>References</summary>
<ul>
<li><a href="https://techaiwire.com/articles/openssh-ssh-keygen-default-ecdsa-p384-ed25519/">OpenSSH ssh-keygen default key: Ed25519 to ECDSA P-384</a></li>
<li><a href="https://www.pk-sharma.com/briefing/openssh-switches-default-ssh-keygen-key-type-to-ecdsa-p384">OpenSSH commit switches the default ssh-keygen key to ECDSA P ...</a></li>
<li><a href="https://www.inyourgeek.com/en/articles/2026-12-05-openssh-ssh-keygen-troque-ed25519-contre-ecdsa-384-bits">OpenSSH: ssh-keygen swaps Ed25519 for 384-bit ECDSA as its ...</a></li>
<li><a href="https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/">draft-ietf-sshm-composite-sigs-01 - Post-Quantum Composite ...</a></li>
<li><a href="https://datatracker.ietf.org/doc/html/draft-ietf-sshm-composite-sigs-01">draft-ietf-sshm-composite-sigs-01</a></li>
<li><a href="https://www.ietf.org/archive/id/draft-miller-sshm-composite-sigs-01.html">Post-Quantum Composite Signatures in SSH - ietf.org</a></li>

</ul>
</details>

**Tags**: `#openssh`, `#cryptography`, `#security`, `#post-quantum`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [Musk admits Tesla HW3 chip defect affecting about 4 million cars](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/?utm_source=chatgpt.com) ⭐️ 7.0/10

At Tesla&\#x27;s annual shareholder meeting, Elon Musk acknowledged a hardware defect in the HW3 self-driving chip used in roughly 4 million vehicles. He said a third-party design problem in the chip&\#x27;s network controller leaves effective memory bandwidth at about one-eighth that of AI4, below the roughly one-third originally intended. Tesla had promised that HW3-equipped cars had the hardware needed for full self-driving, but Musk has previously said HW3 cannot support unsupervised FSD. He also said HW3 owners who already bought FSD can transfer it to a new HW4 vehicle and receive a purchase discount, though details were not published.

telegram · zaihuapd · Dec 5, 09:48

**「Background」** Tesla&\#x27;s HW3 \(also called AI3\) is the Autopilot/FSD computer that preceded the current AI4/HW4 hardware, and Tesla had marketed HW3-equipped cars as having the hardware needed for full self-driving. Reports on Musk&\#x27;s shareholder-meeting remarks describe the defect as a third-party IP issue in the network controller that capped memory bandwidth, which is why HW3 vehicles face a computational ceiling relative to AI4. Tesla has not published detailed remediation terms beyond Musk&\#x27;s statement about FSD transfers and a discount for HW3 owners buying a new HW4 vehicle.

**「Impact」** The admission affects owners of roughly 4 million HW3 vehicles who bought FSD on the promise that the hardware was sufficient. The only remedy described so far is a transfer of the FSD purchase to a new HW4 car plus a discount, with no terms announced, so affected owners have no published path to full capability on their existing vehicles.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Tesla_Autopilot_hardware">Tesla Autopilot hardware - Wikipedia</a></li>
<li><a href="https://www.notateslaapp.com/news/5139/musk-reveals-hw3-bug-that-crippled-performance-whats-next-for-hw3-fsd-owners">Musk Reveals HW 3 Bug That Crippled Performance... - Not a Tesla App</a></li>
<li><a href="https://wccftech.com/tesla-ai3-hardware-bug-third-party-ip-memory-bandwidth/">Tesla CEO Elon Musk Revealed That A “Hardware Bug” Inside...</a></li>

</ul>
</details>

**Tags**: `#tesla`, `#autonomous driving`, `#hardware defect`, `#ai chips`, `#fsd`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Signs BAAJA Permitting Overhaul Into Law](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 8.0/10

President Donald Trump signed the Bipartisan American Affordability and Jobs Act \(BAAJA\) on Thursday, the most extensive overhaul of federal permitting rules in decades, aimed at shortening environmental reviews and the window for lawsuits that block energy and infrastructure projects. The White House projects the law will cut average household electricity bills by $178 to $251 a year, while Rhodium Group estimates savings of $50 to $78 a year by 2040.

rss · CNBC Finance · Dec 5, 16:58

**「Background」** Supporters point to long delays under current rules, such as the Resolution Copper mine&\#x27;s 13-year approval and the Mountain Valley Pipeline&\#x27;s cost rise from $3.5 billion to $9.6 billion, while critics including the Sierra Club and the National Congress of American Indians warn of more pollution and reduced Tribal input.

**「Impact」** Transmission developers and miners stand to benefit most, with Bernstein estimating $170 billion of grid-scale projects could be built over the next decade, though Columbia University&\#x27;s Center on Global Energy Policy notes faster permitting alone does not guarantee mines are developed.

**Tags**: `#energy permitting reform`, `#US energy policy`, `#grid infrastructure`, `#critical minerals`, `#data center power demand`

---

<a id="item-finance-news-2"></a>
### [US House panel releases Huang deposition; Nvidia delays quarterly report over internal control weaknesses](https://apnews.com/article/nvidia-jensen-huang-trump-congress-03fc40c64c91eb145d892ad6d4fe299f) ⭐️ 8.0/10

A US House committee released a deposition transcript in which Nvidia CEO Jensen Huang reportedly said &quot;don&\#x27;t remember&quot; 138 times and &quot;don&\#x27;t know&quot; 122 times, while Nvidia disclosed the same day that it could not file its quarterly report for the period ended October 25 on time because of material weaknesses in its financial reporting controls. The company said the weaknesses did not cause misstatements in its already published consolidated financial statements, and its board is still investigating Huang&\#x27;s relationship with a former Megaspeed executive.

telegram · zaihuapd · Dec 5, 05:02

**「Background」** The transcript released Friday came from Huang&\#x27;s closed-door interview with House committees earlier in the week, held amid reports of extramarital affairs, including one involving a suspected Chinese spy, that raised questions about exports of Nvidia&\#x27;s advanced AI chips to China. Nvidia&\#x27;s board opened an independent investigation on November 8, 2026, into Huang&\#x27;s relationship with a former executive, and the company said the filing delay stems from that probe.

**「Impact」** Nvidia investors face added uncertainty because the delayed quarterly filing and disclosed material weaknesses in financial reporting controls mean the company&\#x27;s results for the quarter ended Oct. 25 will not be formally reported on schedule.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/04/jensen-huang-transcript-congressional-testimony-released">Jensen Huang said ‘I don ’ t recall’ 138 times during... | The Guardian</a></li>
<li><a href="https://edition.cnn.com/2026/12/04/politics/jensen-huang-transcript-takeaways">Takeaways from Jensen Huang ’s closed-door interview | CNN Politics</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/nvidia-delays-quarterly-filing-amid-222736785.html?fr=sycsrp_catchall">NVIDIA delays quarterly filing amid Huang probe and control ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#corporate governance`, `#financial reporting`, `#congressional oversight`, `#semiconductors`

---

<a id="item-finance-news-3"></a>
### [黄仁勋称特朗普最初要求英伟达在华芯片销售分成50%，最终定为25%](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 8.0/10

英伟达CEO黄仁勋在12月1日美国国会闭门听证中称，特朗普最初要求从英伟达在华芯片销售中分成50%，黄仁勋还价15%，最终同意特朗普提出的25%。美国众议院外交委员会和中国问题特别委员会12月4日晚公布了这份253页的听证记录。

telegram · zaihuapd · Dec 5, 07:04

**「Background」** Nvidia and rival AMD had already agreed to share 15% of revenue from certain China chip sales with the U.S. government, according to a search result summary. The 253-page transcript of Huang&\#x27;s closed-door testimony was released December 4 by two House committees.

**「Impact」** If the 25% arrangement is confirmed as policy, Nvidia&\#x27;s China chip sales would carry a direct U.S. government cut, reducing the revenue Nvidia retains from that market; the account comes from Huang&\#x27;s closed-door testimony rather than a formal policy announcement.

<details><summary>References</summary>
<ul>
<li>Trump Initially Demanded 50% of Nvidia&#x27;s China Chip Sales, CEO Says</li>

</ul>
</details>

**Tags**: `#Nvidia`, `#US-China tech policy`, `#semiconductors`, `#export controls`, `#Trump administration`

---

<a id="item-finance-news-4"></a>
### [OpenAI Shifts Focus to Revenue Ahead of 2027 IPO](https://news.bloomberglaw.com/antitrust/openai-tells-staff-to-target-revenue-as-north-star-before-ipo) ⭐️ 7.0/10

OpenAI President Greg Brockman told staff in an internal memo to prioritize work that boosts near-term revenue rather than user growth, and the company will use a &quot;time-discounted revenue&quot; metric—future revenue converted to present value—as its next-stage target to improve its finances before a planned 2027 IPO, according to Bloomberg Law.

telegram · zaihuapd · Dec 5, 08:54

**「Background」** The memo, viewed by Bloomberg, replaces weekly user numbers as OpenAI&\#x27;s top metric and asks projects to show revenue payoffs in roughly six months rather than two years, according to a report on the memo.

**「Impact」** The shift signals that OpenAI, a major private AI company, will weigh paying customers and revenue-generating products more heavily than free-user expansion, a change that could affect how AI products are priced and packaged ahead of its listing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-04/openai-tells-staff-to-target-revenue-as-north-star-before-ipo">OpenAI Tells Staff to Target Revenue Before IPO - Bloomberg</a></li>
<li><a href="https://aiweekly.co/alerts/brockman-makes-time-discounted-revenue-openais-north-star">Brockman Makes &#x27;Time-Discounted Revenue&#x27; OpenAI&#x27;s North Star</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#IPO`, `#AI industry`, `#corporate strategy`, `#revenue metrics`

---