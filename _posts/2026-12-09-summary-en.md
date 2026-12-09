---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 43 items, 16 important content pieces were selected

---

**Technology News**
1. [HashiCorp Discloses CI Systems Security Incident](#item-tech-news-1) ⭐️ 8.0/10
2. [EU designates AWS and Azure as DMA gatekeepers with six-month deadline](#item-tech-news-2) ⭐️ 8.0/10
3. [vLLM v0.35.0 Adds New Models, Python 3.14, CUDA 13.2](#item-tech-news-3) ⭐️ 7.0/10
4. [Google&\#x27;s Anneal brings Rust verification into Lean 4](#item-tech-news-4) ⭐️ 7.0/10
5. [Google Releases Nano Banana 3 Image Model With Object Editing](#item-tech-news-5) ⭐️ 7.0/10
6. [Cloudflare&\#x27;s cf CLI reaches 1.0 general availability](#item-tech-news-6) ⭐️ 7.0/10
7. [Essay argues restricting LLM use in cryptography research backfires](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic Updates Usage Policy and Cyber Safeguards for Cryptanalysis](#item-tech-news-8) ⭐️ 7.0/10
9. [EU Chat Control Push Continues as Trilogue Ends Without Deal](#item-tech-news-9) ⭐️ 7.0/10
10. [Niantic Spatial demos city-scale seamless 3D reconstruction with Vega](#item-tech-news-10) ⭐️ 7.0/10
11. [Microsoft urges US law by mid-2027 to ban dangerous AI capabilities](#item-tech-news-11) ⭐️ 7.0/10
12. [ChatGPT 推出 dotmail，为 dot 提供独立邮箱地址](#item-tech-news-12) ⭐️ 7.0/10
13. [Perplexity agents move to NVIDIA local devices via Nemotron](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [Report: China Outspent U.S. Over Fivefold on Industrial Policy, 2019-2024](#item-finance-news-1) ⭐️ 7.0/10
2. [北京试点上线国内首个智驾险，首批覆盖八家车企](#item-finance-news-2) ⭐️ 7.0/10
3. [中国据报批准2023年以来首批对美镓出口，数量不足1吨](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [HashiCorp Discloses CI Systems Security Incident](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp published a security advisory \(HCSEC-2026-64\) addressing an incident involving its CI systems. The supplied material does not include the advisory text, so the specific systems affected, the timeline, and HashiCorp&\#x27;s remediation steps are not confirmed here. Community discussion points to stolen release keys and shared indicators of compromise, but those details come from commenters and linked third-party reporting rather than the source itself.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**「Background」** HashiCorp&\#x27;s advisory states that on December 5, 2026, it identified potentially malicious activity involving its continuous integration \(CI\) systems. Subsequent coverage reports that attackers compromised 12 HashiCorp repositories and took release and signing credentials, including signing keys and tokens, which is why the incident extends beyond HashiCorp itself to anyone verifying Terraform and related release artifacts.

**「Impact」** Because the exposed material reportedly includes release signing keys and credentials for HashiCorp&\#x27;s signing service, the practical risk centers on future releases rather than already-published artifacts: external reporting states no malicious code was found in default or release branches, published releases, or the live developer site at the time of publication. Users who verify HashiCorp binaries or registry artifacts should watch for re-signed or re-issued releases and confirm signatures against newly published keys rather than trusting cached verification data.

**「Community Discussion」** Commenters linked third-party reporting on stolen HashiCorp release keys and shared indicators of compromise. One commenter, claiming to represent Gigasheet, said the company was hit by the same attacker over Thanksgiving and listed overlapping domains and IPs, including euploading\[.\]com, 147\[.\]161\[.\]246\[.\]254, and 103\[.\]237\[.\]102\[.\]191, while suggesting HashiCorp check additional domains. These are unverified firsthand claims, not confirmed findings from HashiCorp.

<details><summary>References</summary>
<ul>
<li>HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems</li>
<li>HashiCorp Breach: CI Signing Keys and Tokens Exposed - GitGuardian Blog</li>
<li>Security Update Regarding HashiCorp CI Systems - Threads</li>
<li><a href="https://www.infosecurity-magazine.com/news/hashicorp-ci-breach-signing-keys/">HashiCorp CI Breach Exposes Signing Keys for Terraform and ...</a></li>
<li><a href="https://cybersecuritynews.com/steal-hashicorp-release-keys/">Hackers Steal HashiCorp Release Keys That Could Turn Trusted ...</a></li>
<li><a href="https://www.thestack.technology/hashicorp-signing-keys-stolen-repos-tampered-with/">HashiCorp signing keys stolen, repos tampered with</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#ci-cd`, `#hashicorp`, `#incident-response`

---

<a id="item-tech-news-2"></a>
### [EU designates AWS and Azure as DMA gatekeepers with six-month deadline](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

The European Commission on December 8 formally designated Amazon Web Services and Microsoft Azure as &quot;gatekeepers&quot; under the Digital Market Act, giving both six months to comply. The decision follows a preliminary finding in June that the two cloud providers should be subject to the law. Amazon called the designation factually and legally wrong and said it will appeal to the EU courts, while Microsoft argued regulators overlooked the growing strength of Google Cloud and Gemini. The Commission said the two are Europe&\#x27;s largest cloud providers, that enterprises depend heavily on them, and that switching to other suppliers is difficult.

telegram · zaihuapd · Dec 9, 02:53

**「Background」** The designation follows the European Commission&\#x27;s June 24, 2026 preliminary position that AWS and Microsoft&\#x27;s market-leading cloud services should be designated under the DMA, as recorded in the Commission&\#x27;s own announcement. The December 8 decision makes them the first cloud services formally designated as gatekeepers, according to MACCUS&\#x27;s report on the ruling.

**「Impact」** For enterprise cloud customers in the EU, the designation puts migration barriers, software bundling and interoperability on a regulated timeline: the Commission&\#x27;s stated concerns include the difficulty and cost of moving workloads off AWS and Azure, and Microsoft&\#x27;s obligations under the DMA include removing Azure software bundling and cross-platform migration restrictions. Both companies&\#x27; stated intent to appeal means the six-month compliance clock may be contested, so organizations planning multi-cloud or exit strategies should track the appeal and the Commission&\#x27;s final compliance requirements rather than assume the current terms are settled.

<details><summary>References</summary>
<ul>
<li>Commission reaches preliminary position that Amazon\&#x27;s and Microsoft\&#x27;s market leading cloud services should be designated under the DMA</li>
<li>AWS and Azure become the EU&#x27;s first cloud gatekeepers - MACCUS</li>

</ul>
</details>

**Tags**: `#欧盟监管`, `#数字市场法`, `#云计算`, `#AWS`, `#Azure`

---

<a id="item-tech-news-3"></a>
### [vLLM v0.35.0 Adds New Models, Python 3.14, CUDA 13.2](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 7.0/10

vLLM released v0.35.0, a versioned update comprising 1,709 commits from 571 contributors \(193 new\). The release adds serving support for new models including Kimi K3.1 Pro across NVIDIA Blackwell and AMD MI355X, Tencent HY4 and HY4 Flash, Thinking Machines Inkling 2 Small and Mini, NVIDIA Nemotron Shortcut and Nemotron Labs Diffusion 3B/8B, and DeepSeek-V4.1 on A100 \(SM80\) and H100 \(SM90\). All release Docker images move from Python 3.12 to 3.14 by default, the default CUDA build moves from 13.0 to 13.2.1 with FlashInfer 0.7.6.post1, and ROCm images and wheels upgrade to ROCm 10.1 with AITER v0.1.30.post2 and MORI v1.2.4. The release also carries breaking removals, including Mamba1 models and kernels, the lm-format-enforcer structured-outputs backend, and several model families such as DBRX and TeleChat2/3.

github · khluu · Dec 8, 11:07

**「Background」** vLLM is an open-source LLM inference and serving framework, and its versioned releases bundle new model architectures, hardware backends, and performance kernels rather than isolated patches. This release&\#x27;s headline speedups are vendor-reported benchmark results tied to specific hardware and configurations, such as a 27.0% end-to-end throughput gain for GLM-5.3-Flash on GB300 and a 2.16x faster decode step for DeepSeek-V4.1-Flash on 8x MI300X, so they should be read as release-note claims rather than independent measurements.

**「Impact」** Operators upgrading should check the breaking changes before deploying: Mamba1 models and kernels, the lm-format-enforcer structured-outputs backend, and the \`--mamba-cache-mode\`, \`--log-config-file\`, and \`--disable-cascade-attn\` flags are removed, and embedding/lm\_head LoRA is now opt-in. The legacy \`grpc\_server\`, \`api\_server\`, and \`run\_batch\` entry points and the TorchAO quantization backend are deprecated for removal in v0.37.0, and the Python 3.14 default in all Docker images may require dependency audits for custom extensions.

**Tags**: `#llm-inference`, `#open-source`, `#model-serving`, `#gpu`, `#release`

---

<a id="item-tech-news-4"></a>
### [Google&\#x27;s Anneal brings Rust verification into Lean 4](https://github.com/google/anneal) ⭐️ 7.0/10

Google has published Anneal, an open-source project for formally verifying Rust programs in Lean 4. In its current alpha, specifications live out-of-line in Lean modules and are connected to Rust through an untrusted lowering tool in tools/anneal-spec/; first-class inline Rust specification syntax is listed as roadmap work rather than a shipped capability. The project is therefore an early-stage tool, and the source material does not establish which correctness properties it guarantees or how mature the implementation is.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Background」** Anneal is an open-source alpha from Google that targets formal verification of Rust programs using the Lean 4 proof assistant. Lean 4 is a dependently typed language and theorem prover originally oriented toward mathematics, so applying it to Rust requires a translation layer that models Rust semantics as Lean definitions. The project joins a small but growing set of Rust-to-proof-assistant efforts, and commenters specifically cite Aeneas, another Rust verification framework targeting Lean and other proof assistants, as the closest comparison point.

**「Impact」** Because Anneal&\#x27;s alpha keeps specifications out-of-line in Lean modules and relies on an untrusted Rust-syntax lowering tool, teams adopting it now must treat the generated verification conditions as dependent on that tool&\#x27;s correctness rather than on a trusted front end. The project&\#x27;s own roadmap places first-class inline Rust specification syntax as future work, so developers evaluating it against Aeneas—which extracts a pure Lean model of Rust code using ownership to avoid pointer-liveness reasoning—should expect to write and maintain separate Lean specification files in the interim.

**「Community discussion」** Commenters questioned whether the tool targets memory safety in unsafe Rust or general program correctness, with one arguing these are orthogonal domains that a single library may not serve equally well. Others asked how Anneal compares with the existing Aeneas Rust verification framework for Lean, and one noted that the inline specification language is not yet defined, leaving open what programmers must actually write, such as entry and exit conditions or loop invariants.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li><a href="https://news.sulat.com/2026/12/09/google-anneal/">Google’s Anneal verifies Rust code in Lean 4 - Sulat AI ...</a></li>
<li><a href="https://arxiv.org/html/2609.15648">Scaling Verification of Cryptographic Software with Aeneas , Rust ...</a></li>
<li><a href="https://lean-lang.org/presentations/20260604_DFMD/">Theorem Proving in Industry with Lean</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Rust`, `#Lean 4`, `#program correctness`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Google Releases Nano Banana 3 Image Model With Object Editing](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 7.0/10

Google released Nano Banana 3, an image generation model that began rolling out globally on December 9 in the Gemini app and Google Search, according to the supplied report. It can edit individual objects in an image, change colors via hex values, specify fonts, and supports transparent backgrounds and custom styles. Google AI Pro and Ultra subscribers also get access in Google Pics, Docs, Slides, and Drive, and Google claims improvements in multi-turn consistency, subject consistency, and text rendering. The source provides no model version numbers, benchmarks, or independent measurements, so the consistency and rendering gains remain vendor claims.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**「Background」** Nano Banana 3 succeeds Nano Banana 2.1 in Google&\#x27;s image generation and editing model line, accepting text and image inputs and returning images with optional text. Google describes it as its most precise image model, citing transparent backgrounds, consistent characters, and durable multi-turn edits. The model is evaluated against earlier Nano Banana versions and other leading image models, and ships with the safeguards Google applies to its frontier models.

**「Impact」** Users on the Pro subscription reported that Antigravity&\#x27;s built-in Nano Banana 3 quota is capped at 3 images per 5 hours, a limit that could constrain iterative editing workflows. The model&\#x27;s object-level editing and hex color control also make it more directly usable for asset production than prompt-only generation.

**「Community Discussion」** One commenter said a zipper-merge diagram generated through Gemini with Nano Banana 3 made sense, unlike earlier models that produced collisions and erratic lanes. Another built a head-to-head comparison app against version 2.1 and reported the new model still shows similar quirks, while a commenter identifying as a Googler highlighted a colleague&\#x27;s use of transparent images plus parallax scrolling for websites. A separate commenter argued for AI-to-code approaches like Blender Python, SVG, or JS because they yield reproducible assets.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Introducing Nano Banana 3</a></li>
<li><a href="https://openrouter.ai/google/gemini-nano-banana-3">Nano Banana 3 - Image Generation API Pricing | OpenRouter</a></li>
<li><a href="https://deepmind.google/models/nano-banana/nano-banana-3/">Nano Banana 3 — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#image-generation`, `#google`, `#gemini`, `#model-release`

---

<a id="item-tech-news-6"></a>
### [Cloudflare&\#x27;s cf CLI reaches 1.0 general availability](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐️ 7.0/10

Cloudflare announced general availability of its \`cf\` command-line interface, version 1.0, in a changelog post dated December 8, 2026. The announcement itself provides no technical detail in the supplied material; commenters say the tool is intended to cover everything normally done through the Cloudflare dashboard, with one commenter linking a project manager&\#x27;s post to that effect. Whether the CLI wraps only publicly available APIs, and how it compares to infrastructure-as-code tools, remains asserted by commenters rather than confirmed by the source.

hackernews · qainsights · Dec 8, 20:39 · [Discussion](https://news.ycombinator.com/item?id=50814250)

**「Background」** Cloudflare&\#x27;s cf CLI reached a 1.0 release candidate on November 17, 2026, when configuration, build output, and the develop/deploy commands were declared stable. Cloudflare&\#x27;s docs describe cf as a single command-line interface for the public Cloudflare API and for Workers projects, covering zones, DNS, storage, and security settings, with coding agents running the same commands as humans.

**「What it means for Cloudflare users」** Cloudflare&\#x27;s own documentation describes \`cf\` as a single interface to the public Cloudflare API and to Workers projects, covering zones, DNS, storage, security settings, and Workers creation, development, and deployment, with coding agents running the same commands as humans. That suggests anything achievable through the public API should be scriptable via the CLI, though the source does not confirm the commenter&\#x27;s claim that it matches the full dashboard feature set. Teams that need declarative infrastructure-as-code should note that Cloudflare&\#x27;s Workers IaC documentation still points to Terraform, Pulumi, and the API SDKs, and a commenter recommends Alchemy for that use case.

**「Community discussion」** Commenters framed the CLI as useful for agent-driven configuration and debugging, with luisrudge noting a read-only token makes it easy for agents to inspect state but recommending alchemy.run for infrastructure-as-code. blakeashleyjr asked whether the CLI exclusively wraps public APIs, a question left unanswered in the supplied comments, while ctmlr said the existing Terraform module also works well.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.cloudflare.com/cf/">Cloudflare CLI · Cloudflare CLI docs</a></li>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-11-17-release-candidate/">Cloudflare CLI (cf) 1.0 release candidate · Changelog</a></li>
<li><a href="https://developers.cloudflare.com/cf/">Cloudflare CLI · Cloudflare CLI docs</a></li>
<li><a href="https://developers.cloudflare.com/workers/platform/infrastructure-as-code/">Infrastructure as Code (IaC) · Cloudflare Workers docs</a></li>
<li><a href="https://alchemy.run/compare/">Alchemy vs SST, Pulumi &amp; Terraform</a></li>

</ul>
</details>

**Tags**: `#cloudflare`, `#cli`, `#developer-tools`, `#agents`, `#infrastructure-as-code`

---

<a id="item-tech-news-7"></a>
### [Essay argues restricting LLM use in cryptography research backfires](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 7.0/10

An essay by Paul Grubach argues that restricting LLM usage for cryptography research is harmful, and it drew a Hacker News discussion on whether such limits are workable. The item provides no source text, so the essay&\#x27;s specific claims and any proposed restrictions cannot be verified from the supplied material. Commenters disputed practical feasibility, with one arguing that anyone can rent or buy GPUs and run an open model, and that open models lag the best commercial ones by only months. Another commenter invoked Bruce Schneier&\#x27;s 2004 &quot;The Non-Security of Secrecy&quot; to argue that secrecy tends to produce a false sense of security.

hackernews · tptacek · Dec 8, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50813672)

**「Background」** The essay&\#x27;s argument draws on a long-standing principle in security engineering: relying on secrecy of design or implementation—security through obscurity—is generally considered a weak basis for protecting a system. Bruce Schneier&\#x27;s October 2004 Communications of the ACM essay &quot;The Non-Security of Secrecy&quot; argued that secrecy usually contributes only a false sense of security, a point one commenter cites directly in the discussion.

**「Community discussion」** Commenters split on whether restricting LLM use for cryptography research is enforceable: drnick1 called it practically infeasible because GPUs can be rented or bought and open models trail commercial ones by only months, while s\_u\_d\_o speculated the restrictions are temporary and tied to institutions hardening encryption. aktuel objected more broadly that restricting LLM use for anything a human can legally do is wrong, and daly cited Schneier&\#x27;s &quot;The Non-Security of Secrecy&quot; to argue secrecy often yields false security. These are opinions, not established findings.

<details><summary>References</summary>
<ul>
<li><a href="https://web.archive.org/web/20230309085746/https://en.wikipedia.org/wiki/Security_through_obscurity">Security through obscurity - Wikipedia</a></li>
<li><a href="https://www.schneier.com/essays/archives/2004/10/the_non-security_of.html">The Non - Security of Secrecy - Schneier on Security</a></li>
<li><a href="https://www.schneier.com/essays/communications-of-the-acm/">Essays – Schneier on Security</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#LLM restrictions`, `#security`, `#open models`

---

<a id="item-tech-news-8"></a>
### [Anthropic Updates Usage Policy and Cyber Safeguards for Cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis) ⭐️ 7.0/10

Anthropic announced updates to its Usage Policy and to cyber safeguards governing cryptanalysis, according to a changelog entry dated December 8, 2026. The available material does not specify which models, versions, or enforcement mechanisms are affected, or whether the change is a shipped restriction or an announced plan. The item is framed as a policy and usage update rather than a technical release.

hackernews · meetpateltech · Dec 8, 17:19 · [Discussion](https://news.ycombinator.com/item?id=50811208)

**「Background」** Anthropic&\#x27;s changelog states that, starting with this update, its Usage Policy prohibits using Claude to develop novel or improved methods to break widely used cryptography, and requests affected by the restriction are flagged as &quot;cryptanalysis&quot; \(tool-2-1, tool-2-2\). The change targets a specific research use case rather than general security work, which is why the accompanying discussion distinguishes defensive use from cryptanalytic research.

**「Community reaction」** Commenters debated the practical reach of the restrictions: one said even open Chinese models such as MiniMax-M4 are limiting this research, arguing some AI capabilities are becoming effectively nationalized for security competition, while another reported that a set of number theory and complexity topics, including elliptic curve ranks, class groups, isogeny graphs, and one-way functions, were not blocked by Opus 5.5. A separate commenter said blue-team access to Mythos has been workable for defensive use, and another linked an ongoing thread arguing that restricting LLM use for cryptography research is harmful.

<details><summary>References</summary>
<ul>
<li>Updates to our Usage Policy and cyber safeguards for cryptanalysis | Claude by Anthropic</li>
<li>Anthropic updates usage policy to ban breaking of cryptography – Computerworld</li>

</ul>
</details>

**Tags**: `#AI policy`, `#security`, `#cryptography`, `#LLM safeguards`, `#open source`

---

<a id="item-tech-news-9"></a>
### [EU Chat Control Push Continues as Trilogue Ends Without Deal](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

An analysis by Thomas Fazi argues that the EU is advancing its &quot;Chat Control&quot; mass-surveillance measures through alternative mechanisms rather than the original legislative route. The piece cites a 2023 Council Legal Service analysis concluding that detection orders covering all users of a service would amount to indiscriminate surveillance, and contrasts this with the European Parliament&\#x27;s 2023 mandate, which permits detection against specific subjects only with a judicial order. Community reports indicate the seventh trilogue on Chat Control 2.0 ended without agreement, with the Parliament and Council still far apart and all Parliament groups holding their red lines. The item is policy analysis and advocacy rather than a confirmed legislative outcome, and no source text was supplied.

hackernews · iamnothere · Dec 8, 16:59 · [Discussion](https://news.ycombinator.com/item?id=50810882)

**「Background」** The EU has been negotiating a regulation to prevent and combat child sexual abuse online, widely known as &quot;Chat Control,&quot; since 2022. The proposal has moved through trilogue talks between the Commission, Council, and Parliament; the Council&\#x27;s revised mandate was approved by EU ambassadors in COREPER on 26 November 2025 by a close split vote, and a sixth trilogue on 29 September 2026 again ended without agreement on scanning private messages.

**「Why It Matters」** For developers and service operators, the dispute centers on whether detection obligations could apply to all users of a service rather than to specific subjects under judicial order, a distinction the Council&\#x27;s own legal analysis tied to indiscriminate surveillance. Because the trilogue ended without agreement, no new obligations have been adopted, but the debate remains live and could affect encryption and messaging compliance requirements if a compromise emerges.

**「Community Debate」** Commenters framed the repeated reintroductions as a persistent pressure campaign, with one noting the seventh trilogue ended without agreement and urging continued advocacy, while another asked candidly which side is currently winning. Others characterized the process as a one-directional &quot;ratchet&quot; and expressed surprise at how often the proposal returns.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Regulation_to_Prevent_and_Combat_Child_Sexual_Abuse">Regulation to Prevent and Combat Child Sexual Abuse</a></li>
<li><a href="https://factually.co/fact-checks/technology/eu-chat-control-proposal-trilogue-status-december-2025-7f0fde">What is the current status of the EU chat control prop...</a></li>
<li><a href="https://nex.eu.com/en/eu-chat-control-2026-trilogue-status-private-chats">EU Chat Control 2026: Status of the Negotiations</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#EU policy`, `#encryption`, `#digital rights`

---

<a id="item-tech-news-10"></a>
### [Niantic Spatial demos city-scale seamless 3D reconstruction with Vega](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic Spatial published a blog post presenting Vega, a demo of San Francisco reconstructed as a single seamless 3D model at city scale. The post is promotional and the supplied material contains no technical specifications, version numbers, availability dates, or independent measurements, so the demo&\#x27;s fidelity, update latency, and rendering performance remain unverified. Hacker News commenters treated it as a demo rather than a shipped product, focusing on whether it could support continuous updates and real-time streaming with level-of-detail rendering on client devices.

hackernews · lnivlac · Dec 8, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50813095)

**「Background」** Niantic Spatial, the spinout of Pokémon Go developer Niantic, introduced Vega on December 8, 2026 as a foundation model that converts imagery and sensor data into metric-scale 3D reconstructions and visual-positioning maps. According to coverage of the announcement, the company claims Vega is more than 15x faster on average than its previous pipeline—and over 500x at city scale—and that it built a 15-billion-Gaussian splat reconstruction of San Francisco in a single weekend from combined aerial and ground-level imagery. These figures are vendor claims from the launch, not independently measured results.

**「Impact」** For robotics and mapping developers, the open questions raised in discussion are the practical ones: how quickly a changed space can be remapped, whether robots can perform that mapping themselves and push updates to a shared repository, and whether the model can stream at usable level of detail. Until Niantic Spatial publishes those details, teams evaluating Vega for indoor training environments or city-scale simulation have no basis to plan integration.

**「Community discussion」** Commenters saw potential in using the reconstruction as a distant level-of-detail backdrop for flight simulators and open-world games, and in mapping specific houses or factories to train robots. Others criticized the site&\#x27;s behavior: one reported that clicking &quot;Decline&quot; on the cookie banner was treated as a user gesture that started ambient audio autoplay, and another objected that players of Niantic&\#x27;s games unknowingly contributed data to AI models described as intended for military use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nianticspatial.com/en/vega">Vega, a multimodal, unified model for every kind of spatial ...</a></li>
<li><a href="https://www.youtube.com/watch?v=HvVPLXxZYrw">Introducing Vega: the fastest and most scalable foundation ... Niantic Spatial Introduces Vega for 3D Reconstruction and ... Niantic Vega Turns Small Objects And Whole Cities Into 3D # ... Niantic Spatial unveils Vega 3D mapping model | TLDR Niantic Spatial introduces Vega, a foundation model for 3D… Niantic Spatial, the creator of Pokémon Go, has built an AI ...</a></li>
<li><a href="https://www.unite.ai/niantic-spatial-introduces-vega-for-3d-reconstruction-and-localization/">Niantic Spatial Introduces Vega for 3D Reconstruction and ...</a></li>

</ul>
</details>

**Tags**: `#3D reconstruction`, `#spatial computing`, `#robotics`, `#mapping`, `#computer vision`

---

<a id="item-tech-news-11"></a>
### [Microsoft urges US law by mid-2027 to ban dangerous AI capabilities](https://www.cnn.com/2026/12/08/tech/microsoft-ai-law) ⭐️ 7.0/10

Microsoft President Brad Smith on December 8 called for bipartisan US legislation in the first half of next year that would bar companies from releasing dangerous AI capabilities, and said he would meet with lawmakers that day. The five-point proposal includes banning AI used to break encryption, prohibiting frontier models from self-improving without effective human oversight, and imposing government oversight plus user identity verification on the most advanced models. The item is a brief secondary summary of Microsoft&\#x27;s public position; no bill text, legislative sponsor, or enforcement mechanism was reported.

telegram · zaihuapd · Dec 8, 14:50

**「背景」** 微软总裁布拉德·史密斯于 12 月 8 日通过微软官方博客发布这一呼吁，同日与国会议员会面。该提案将“用于破解加密的 AI”和“前沿模型在缺乏有效人类监督下的自主改进”列为应被禁止发布的两类能力，并要求对最先进模型实施政府监管和用户身份核验。

<details><summary>References</summary>
<ul>
<li>AI safety can&#x27;t wait—We need bold action now to protect the public - The Official Microsoft Blog</li>
<li>Microsoft AI Safety Law: Halt Power, 5-Point Plan</li>
<li>Microsoft urges Congress to bar encryption-breaking AI and allow halts on model releases — AI Chat Daily</li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI safety`, `#policy`, `#Microsoft`, `#frontier models`

---

<a id="item-tech-news-12"></a>
### [ChatGPT 推出 dotmail，为 dot 提供独立邮箱地址](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 7.0/10

ChatGPT 推出了 dotmail，让它的“dot”拥有自己的邮箱地址。用户可以向该地址发送任务、转发消息，或将 dot 抄送进邮件线程，由 dot 完成工作并从自己的邮箱回复。该功能面向 Pro 和 Business 用户推出，Enterprise 用户处于预览阶段。该公告未提供技术细节、性能数据或独立验证。

telegram · zaihuapd · Dec 9, 01:53

**「Background」** The dotmail address extends an existing ChatGPT feature: &quot;dots&quot; are personal AI agents that users can message or call within ChatGPT to discuss work, change priorities, or make decisions, according to OpenAI&\#x27;s documentation. OpenAI&\#x27;s help center states that email is available on ChatGPT Pro and Business, and that a dot sends a welcome email to the address on the ChatGPT account that owns it, with the address later found under Contact info in the dot&\#x27;s profile. The new capability lets those agents be reached outside the ChatGPT app through a dedicated address.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email">Set up and use your dot ’s email | OpenAI Help Center</a></li>
<li><a href="https://learn.chatgpt.com/docs/dots">Meet dots | ChatGPT Learn</a></li>

</ul>
</details>

**Tags**: `#ChatGPT`, `#AI agents`, `#email integration`, `#product launch`, `#OpenAI`

---

<a id="item-tech-news-13"></a>
### [Perplexity agents move to NVIDIA local devices via Nemotron](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 7.0/10

NVIDIA said on December 8 that Perplexity is extending its agents from the cloud to local devices, with its Portable Computer running on DGX Spark, RTX Spark PCs and RTX GPUs, and Nemotron open models handling multi-model orchestration and on-device agents. NVIDIA reported that its internal pilot ran more than 2 million sessions, averaging 15 agent operations per session, and that a launch event open to employees worldwide drew thousands of sign-ups within four days. The figures are vendor-reported and come from a brief summary of NVIDIA&\#x27;s blog post, with no independent verification or detailed technical specifications provided.

telegram · zaihuapd · Dec 9, 03:41

**「Background」** Perplexity&\#x27;s Portable Computer, introduced in August 2026, was a local-first agent stack that ran on NVIDIA DGX Spark hardware with Qwen 3.8 27B or the post-trained PPLX 27B model, and it engaged cloud models only after explicit approval. The current announcement extends that local setup to RTX Spark PCs and RTX GPUs and adds NVIDIA&\#x27;s Nemotron open models for multi-model orchestration and on-device agents.

<details><summary>References</summary>
<ul>
<li><a href="https://quantumzeitgeist.com/portable-computer-nvidia-dgx-spark-perplexitys/">Perplexity’s new AI stack runs on NVIDIA’s DGX Spark computer</a></li>
<li><a href="https://www.perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai">Introducing Portable Computer - perplexity.ai</a></li>

</ul>
</details>

**Tags**: `#on-device AI`, `#AI agents`, `#NVIDIA`, `#Perplexity`, `#open models`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Report: China Outspent U.S. Over Fivefold on Industrial Policy, 2019-2024](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 7.0/10

A CNBC analysis argues the Nvidia-China chip dispute distracts from a wider U.S.-China industrial policy race, citing a CSIS report estimating China spent over $5 trillion on industrial policy from 2019 to 2024 versus $989.6 billion in the U.S. The CSIS estimates include subsidies, below-market credit rates and other state incentives.

rss · CNBC Finance · Dec 9, 02:19

**「Background」** The CSIS report by Scott Kennedy and Ryan Featherston, published Tuesday, argues that China&\#x27;s own heavy spending has driven other economies to match it, producing a global &quot;industrial policy spending arms race.&quot; The debate has surfaced alongside scrutiny of Nvidia CEO Jensen Huang over AI chips reaching China.

**「Impact」** The spending gap, if sustained, could shape where semiconductor and AI manufacturing capacity is built, affecting chipmakers, equipment suppliers and the workers and investors tied to those supply chains.

<details><summary>References</summary>
<ul>
<li>More Red Ink: The Industrial Policy Spending Arms Race by China and Others - CSIS</li>
<li>More Red Ink: Documenting the Industrial Policy Spending Arms Race by China and Others | CSIS Events</li>
<li><a href="https://english.almayadeen.net/news/politics/jensen-huang-faces-bipartisan-backlash-in-senate-hearing">Jensen Huang faces bipartisan backlash in Senate hearing</a></li>

</ul>
</details>

**Tags**: `#industrial policy`, `#US-China tech rivalry`, `#semiconductors`, `#government spending`, `#technology policy`

---

<a id="item-finance-news-2"></a>
### [北京试点上线国内首个智驾险，首批覆盖八家车企](https://tech.ifeng.com/c/8yh3zWp9sHw?hl=zh-CN) ⭐️ 7.0/10

国内首个智能网联新能源汽车商业保险在北京试点上线，由人保、平安、太平洋等15家险企参与，覆盖L2至L4级车辆；首批纳入北汽、理想、小米、赛力斯、蔚来、吉利、一汽、小鹏8家车企的372款L2级家用车型。

telegram · zaihuapd · Dec 8, 12:22

**「Background」** This is the first commercial insurance product in China tailored to smart connected new-energy vehicles, launched as a regional pilot in Beijing rather than a nationwide policy.

**「影响」** 北京新购置名录内智能网联新能源新车的车主将获得覆盖领航辅助、自动泊车、充电及OTA升级等场景的主险保障，且该试点打破品牌壁垒，不同车企和不同驾驶自动化等级的车辆适用同一保障框架。

<details><summary>References</summary>
<ul>
<li>国内首个智驾险落地：覆盖L2-L4！首批支持小米、理想等八家车企_新浪科技_新浪网</li>
<li>国内首个智驾险在北京试点上线 首批覆盖八家车企372款车型_凤凰网</li>
<li>国内首个智驾险落地 首批覆盖八家车企372款产品丨盘前线索 - 21财经</li>
<li><a href="https://www.ithome.com/1/038/822.htm">ithome.com/1/038/822.htm</a></li>
<li><a href="https://www.locdd.com/t/topic/118210">locdd.com/t/topic/118210</a></li>

</ul>
</details>

**Tags**: `#智能驾驶保险`, `#北京试点`, `#新能源汽车`, `#车险政策`, `#自动驾驶`

---

<a id="item-finance-news-3"></a>
### [中国据报批准2023年以来首批对美镓出口，数量不足1吨](https://www.reuters.com/world/china/china-approves-first-us-gallium-shipment-since-2023-sources-say-2026-12-08/) ⭐️ 7.0/10

路透社援引三名知情人士报道，中国已批准自2023年实施出口管制以来首批对美镓出口，其中两人称这批货不足1公吨，大约在上月特朗普与习近平深圳会晤前后获批；目前不清楚是否还有其他批次获批，中国商务部未回应置评请求。

telegram · zaihuapd · Dec 8, 13:42

**「Background」** China imposed export controls on gallium in 2023, then banned shipments to the US in December 2024; it suspended that ban in November 2025 until November 27, 2026, but Reuters reported no gallium metal had been shipped to the US since June 2023. The reported approval came around a Trump-Xi meeting in Shenzhen in November 2026.

**「影响」** 镓是半导体等产业的关键原料，但此次获批数量不足1吨，且是否还有后续批次尚不明确，因此对相关供应链的实际影响仍待观察。

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2025/11/09/china-suspends-ban-on-exports-of-gallium-germanium-antimony-to-us.html">China exports gallium, germanium, antimony U.S. - CNBC</a></li>
<li><a href="https://www.fastmarkets.com/insights/china-suspends-export-prohibition-on-superhard-materials-us/">Gallium Export Ban Suspended by China Until 2026 - Fastmarkets</a></li>
<li><a href="https://foreignpolicy.com/2026/11/24/china-xi-trump-shenzhen-putin-summit/">China Is Setting the Agenda With Trump - Foreign Policy</a></li>

</ul>
</details>

**Tags**: `#critical minerals`, `#gallium`, `#export controls`, `#US-China trade`, `#semiconductors`

---