---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 31 items, 7 important content pieces were selected

---

**Technology News**
1. [Backdoor Found in Upstream Anacron Versions 2.3-46 to 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Zero-click AirDrop exploit chain combines TLS bug and iOS PDF flaw](#item-tech-news-2) ⭐️ 8.0/10
3. [Dutch court orders Meta to halt smart glasses sales](#item-tech-news-3) ⭐️ 7.0/10
4. [Arm Hackintosh Runs macOS with Custom AMD RDNA3 Metal Driver](#item-tech-news-4) ⭐️ 7.0/10
5. [Jensen Huang says Nvidia will become a frontier AI model company](#item-tech-news-5) ⭐️ 7.0/10
6. [Janus-bead blood test detects four diseases in about an hour](#item-tech-news-6) ⭐️ 7.0/10
7. [Tencent Hunyuan releases and open-sources Hy4.1 flash](#item-tech-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor Found in Upstream Anacron Versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

An upstream backdoor in anacron affecting versions 2.3-46 through 2.3-53 was disclosed on the oss-security mailing list. The compromise is limited to a narrow version window: Debian stable \(trixie\) ships 2.3-43 and is unaffected, but Ubuntu 26.10 and Kali Linux shipped the affected package. The payload is read from /tmp and provides local privilege escalation, and commenters noted that the change was merged into an old, stable package despite adding no apparent value.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a cron-like scheduler that runs periodic jobs on systems that are not continuously powered on. The oss-security disclosure reports that an audit of Debian packages found a backdoor in upstream anacron versions 2.3-46 through 2.3-53, allowing an attacker to run a 4KB payload matching a specific SHA-256 hash as root.

**「Impact」** Debian users on stable releases are unaffected, while Ubuntu 26.10 and Kali Linux users should check whether they run an affected version. Commenters reported that Ubuntu 26.10 desktop, 27.04 dailies, and Debian testing live images install anacron by default, and that a post-run payload file in /tmp grows to roughly 4300 bytes as anacron adds mail headers, so a 4096-byte search may miss it.

**「Community Discussion」** Commenters questioned why a large change to an old, stable package was merged without apparent value, suggesting it may have been rubber-stamped. Others debated the attacker&\#x27;s motive for limiting the backdoor to local privilege escalation, noting the payload requires write access to /tmp and that the target may be desktop and laptop systems where anacron is installed by default.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#backdoor`, `#linux-packaging`, `#vulnerability-disclosure`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Zero-click AirDrop exploit chain combines TLS bug and iOS PDF flaw](https://calif.io/research/airdrop) ⭐️ 8.0/10

Researchers have published a technical write-up of a full zero-click AirDrop exploit chain that pairs a TLS bug with an iOS PDF viewer vulnerability, including forged-identity delivery so the request can appear to come from the victim&\#x27;s own device or a contact. The write-up is a research disclosure rather than a shipped or independently verified attack, and it includes mitigation notes. Lockdown Mode is described as helping because it stops automatic file acceptance and prompts the user first, though the forged identity still works.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** The research describes a five-stage chain in which a TLS flaw lets an attacker impersonate the phone’s owner so AirDrop accepts and opens a PDF, after which a PDF viewer vulnerability, a sandbox escape, and a kernel exploit are used to reach code execution. The write-up also notes that Lockdown Mode prevents automatic file acceptance but does not stop the forged-identity request from appearing to come from the user’s own device or a contact.

**「Impact」** Because the chain requires no user interaction until a file is accepted, iOS users who rely on AirDrop&\#x27;s default automatic acceptance are the exposed group; enabling Lockdown Mode adds a confirmation prompt but does not defeat the forged-identity delivery, so the request can still look like it comes from a trusted device or contact.

**「Community discussion」** Commenters questioned why iOS appears repeatedly susceptible to PDF viewer exploits and whether the viewer is properly sandboxed, with one noting that PDF flaws are not unique to iOS but that combining one with the AirDrop bug is especially dangerous. Another commenter asked whether the researchers disclosed three additional critical iOS exploits, including a sandbox escape, to Apple or are holding them.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [Dutch court orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has reportedly ordered Meta to stop selling its smart glasses in the Netherlands, citing bystander privacy concerns. The ruling, reported by Reuters, is described in the supplied material only through a headline and a partial quote, so its scope, duration, and any appeal are not established. The court&\#x27;s reasoning, as quoted in community discussion, focuses on the burden placed on bystanders to determine whether ordinary-looking glasses are recording them.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Meta has sold camera-equipped smart glasses in partnership with Ray-Ban since 2021 and also produces them with Oakley; more than seven million pairs of its AI-powered glasses were sold last year, according to The Associated Press as cited by Al Jazeera. The Dutch court&\#x27;s ruling targets that product line, finding that use of the glasses&\#x27; built-in cameras can lead to &quot;large-scale and structural&quot; privacy breaches.

**「Impact」** The order affects Meta&\#x27;s ability to sell the glasses in the Dutch market, and the quoted reasoning suggests the concern is the difficulty bystanders face in identifying recording devices rather than the hardware&\#x27;s technical capabilities. Because the supplied source is thin, it is not clear whether the halt is temporary, applies to all models, or is subject to appeal.

**「Community discussion」** Commenters debated whether the ruling is consistent with existing surveillance practices: one argued that storefront cameras and concealed phone cameras are already common, while another said Dutch law already criminalizes secretly filming or recording strangers in public under Articles 139a–b and 441b. A further commenter noted that Luxottica, the eyewear company behind the Ray-Ban brand used for Meta&\#x27;s glasses, was also sued, and argued that the brand association is underemphasized in coverage.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over privacy ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#regulation`, `#smart glasses`, `#Meta`, `#consumer hardware`

---

<a id="item-tech-news-4"></a>
### [Arm Hackintosh Runs macOS with Custom AMD RDNA3 Metal Driver](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling has documented an Arm-based Hackintosh build that runs macOS using a custom Metal GPU driver for AMD RDNA3 graphics cards. The report describes writing the driver without public Metal specifications, a difficult engineering effort that the community discussion treats as the project&\#x27;s central technical achievement. No source content was supplied, so details such as the specific Arm hardware, macOS version, and driver performance are not available here.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Hackintosh builds traditionally relied on Intel-based Macs, and the shift to Apple silicon and the eventual end of Intel Mac support raised doubts about whether the practice could continue. Jeff Geerling&\#x27;s project extends it to Arm hardware by pairing macOS with a custom Metal driver for discrete AMD GPUs, a task complicated by Metal&\#x27;s lack of public specifications for driver authors.

**「Impact」** Because Metal lacks public specifications for GPU driver authors, the project&\#x27;s value to other developers depends on how well the driver behaves under conformance testing; a commenter offered to run an existing Metal conformance suite against it.

**「Community Discussion」** Commenters praised the work and noted that Metal is complicated and undocumented for driver authors, with one offering to test the driver against a conformance suite in metal2vulkan. Others said they had assumed the end of Intel Mac support would end Hackintosh efforts, and one argued that Apple&\#x27;s hardware is strong while its OS is the limiting factor.

**Tags**: `#hackintosh`, `#GPU drivers`, `#Metal`, `#Arm`, `#macOS`

---

<a id="item-tech-news-5"></a>
### [Jensen Huang says Nvidia will become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Jensen Huang reportedly said Nvidia will become a frontier AI model company, according to a short news report with no source content available. Comments quote Huang describing a shift toward retaining ownership of Nvidia technology across the supply chain and renting chips rather than selling them where end-use questions exist. The report provides no timeline, product names, or technical details, so the scope and status of the plan remain unclear.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Nvidia has built its business on selling GPUs and systems to AI developers, including companies that train frontier models. Huang&\#x27;s reported remarks signal a shift toward competing in that model layer while also retaining ownership of chips in some cases, which the community discussion frames as a move toward hardware-as-a-service.

**「Impact」** If Nvidia moves into frontier model development, it would compete directly with customers such as OpenAI and Anthropic while also changing how some chips are sold, potentially moving buyers from outright purchase to subscription-style access. Commenters also expect on-premise inference to matter for robotics, where latency, safety, and continuity argue against relying on remote cloud inference.

**「Community discussion」** Commenters were divided: some welcomed more competition for OpenAI and Anthropic, while others warned that competing with existing customers has historically backfired and that Nvidia may be responding to customers building their own GPUs and ASICs. Several argued that talent, not hardware, is the main obstacle to becoming a frontier model company, and that Nvidia&\#x27;s culture may not attract researchers motivated by AI safety and alignment.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI industry`, `#hardware-as-a-service`, `#frontier models`, `#robotics`

---

<a id="item-tech-news-6"></a>
### [Janus-bead blood test detects four diseases in about an hour](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

Researchers at the University of Notre Dame describe a diagnostic technique that uses metal-coated Janus beads and exosome binding to identify four diseases from a small blood sample in roughly an hour. The method tracks how fast the micron-size beads rotate: once they bind to exosomes, they slow down, and the resulting signal is analyzed with machine learning. This is a research result rather than a validated, widely deployed test, and the source provides no independent performance data.

hackernews · giuliomagnifico · Dec 24, 10:20 · [Discussion](https://news.ycombinator.com/item?id=51035653)

**「How the assay works」** The technique relies on micron-size Janus beads—fluorescent beads coated with metal on one side, so they are visible only when the metal faces away from the detector. When the beads bind to exosomes, small lipid vesicles used in cell signaling, they rotate more slowly, and that change in Brownian motion is the signal the assay measures.

**「Impact」** If the approach holds up in further testing, it could offer a faster, lower-volume alternative to conventional assays for the four targeted conditions, but clinicians and labs would need validation data before relying on it.

**「Community discussion」** Commenters pointed to the underlying study and described the mechanism as a legitimate use of Brownian motion, while one questioned whether the small blood volume is a meaningful advantage and another asked how far the technique generalizes beyond the initial four diseases. A separate comment compared the promise to Theranos, reflecting skepticism about rapid blood-based diagnostics.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51035653">New technology can diagnose four deadly diseases in... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#biotech`, `#diagnostics`, `#research`, `#biosensors`, `#machine learning`

---

<a id="item-tech-news-7"></a>
### [Tencent Hunyuan releases and open-sources Hy4.1 flash](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hunyuan team released and open-sourced Hy4.1 flash, a mixture-of-experts model with 220 billion total parameters and 12 billion active per token, supporting image-text input and a 1-million-token context. The team reports a 74.9% success rate on OSWorld 2.1, a 6.8-point gain over Hy4 flash, at the same price. The flagship Hy4 was also updated to reduce overthinking and token use at unchanged pricing. These figures are vendor-reported and have not been independently verified.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Tencent&\#x27;s Hy4 flash was a 220B-parameter MoE model with 12B active parameters and a 1M-token context window, according to a third-party report. Hy4.1 flash retains that architecture while adding native text-and-image input and reporting a higher OSWorld 2.1 score.

**「Impact」** Developers evaluating computer-use agents can compare Hy4.1 flash against Hy4 flash on OSWorld 2.1 without a price increase, though the benchmark result is self-reported and should be validated on their own tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent / Hy 4 . 1 - flash · Hugging Face</a></li>
<li><a href="https://tpsreport.news/news/tencent-hy4-flash-220b-moe-1m-context">Tencent Hy 4 flash : 220 B MoE , 12B Active, 1 M Context | TPS</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#Tencent Hunyuan`, `#computer-use agents`, `#MoE models`, `#model release`

---