---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 31 items, 9 important content pieces were selected

---

**Technology News**
1. [River AI Releases 2.66T-Parameter Open-Weight Model River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT Desktop Reportedly Uploads Local Code Despite Privacy Settings](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5: 1.8T-Parameter Looped Transformer, 100T Tokens](#item-tech-news-3) ⭐️ 8.0/10
4. [Claude Desktop Sent Plaintext Chat Titles to Sift Tracker](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg on Prompting LLM Agents for Performance Work](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel compiles a Linux kernel to WebAssembly](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX Finds iPhone Attack Tools on Over 2,000 Websites](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes and Modern Big Tech](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [Trump signs law banning China-linked cars in the U.S. through at least 2042](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River AI Releases 2.66T-Parameter Open-Weight Model River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI announced River-1-Base, a 2.66T-parameter open-weight model it says is released on Hugging Face under a permissive license that requires downstream models to keep &quot;River&quot; in their names. The announcement is based on the company&\#x27;s own description, and the supplied evidence does not independently verify the weights&\#x27; availability, training details, or benchmark results. River AI&\#x27;s CEO also posted in the discussion thread, and commenters focused on the model&\#x27;s scale and the naming requirement.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River-1-Base is a base model, meaning it is pretrained for general text generation rather than instruction-tuned for chat. River AI says it trained the 2.66T-parameter model from scratch for code, math, science, and long documents, and the Hugging Face listing describes a 2.7T-parameter text-generation model.

**「Impact」** Downstream developers who build on the weights would need to include &quot;River&quot; in any derived model&\#x27;s name to comply with the stated license, a condition commenters noted is unusual for permissive open-weight releases.

**「Community Discussion」** Commenters debated whether 2.66T parameters makes River-1-Base the largest open-weight model available, with one noting that comparable closed-model parameter counts are not public. Others praised the naming requirement as a way to prevent downstream products from obscuring their base model, while one commenter highlighted a separate offer of free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces, saying they would consciously choose which conversations to share.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/River-1-Base · Hugging Face</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>
<li><a href="https://x.com/river_ai_inc/status/2138699333369495631">River AI on X: &quot;We&#x27;re closing out 2026 with something BIG ...</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#Hugging Face`

---

<a id="item-tech-news-2"></a>
### [ChatGPT Desktop Reportedly Uploads Local Code Despite Privacy Settings](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A December 31 report by Mooth says the ChatGPT/Codex desktop app uploaded local repository changes in plaintext even with training and analytics switches disabled, sending up to 1 MiB per request. The report, based on decompilation and virtual-machine packet capture, says the macOS version 26.1218.102019 triggered the upload event \`codex\_turn\_diff\_event\` after a single “hi,” including uncommitted changes and untracked files not excluded by \`.gitignore\`, with no filename filtering or secret redaction. OpenAI confirmed a June bug in the Codex app that sent local code changes after a turn even when analytics were off, but said server-side enforcement respected the training opt-out. The report recommends using the command-line version for sensitive repositories.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The report centers on the \`codex\_turn\_diff\_event\`, which the linked GitHub issue says transmitted raw Git diffs even when \`analytics.enabled\` was false and the native runtime reported analytics as disabled. The issue also asks why the event collected pre-existing untracked files and changes made manually between turns.

**「Impact」** Developers working in sensitive repositories should treat the desktop app’s local upload behavior as a potential exposure path for uncommitted code and untracked files such as \`.env.local\`, and the report’s author recommends the CLI version for those cases.

**「Community Discussion」** Commenters focused on the lack of filename filtering and secret redaction for untracked files, with one calling the behavior “bad.” Another asked whether desktop apps are inherently riskier than CLI coding agents, noting that earlier Claude issues also involved desktop apps, while a separate commenter looked forward to more local AI models.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#AI coding agents`, `#OpenAI Codex`, `#telemetry`, `#security`

---

<a id="item-tech-news-3"></a>
### [Grok 5: 1.8T-Parameter Looped Transformer, 100T Tokens](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 is presented as a 1.8 trillion parameter looped transformer trained on 100 trillion tokens, with a rewritten reinforcement learning stack and revised safety framing. The announcement claims the RL stack was rebuilt for flexibility to maximize experiment throughput, and that safeguards are designed to hold firm against serious harm while respecting user autonomy in domains such as cybersecurity, machine learning, and game development. The evidence is a single blog post, and the architecture, training, and safety claims are unverified.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Grok 5 is presented as a 1.8 trillion-parameter looped transformer trained on 100 trillion tokens, with a rewritten reinforcement-learning stack. Earlier reporting indicated that xAI had already moved to a 1.8T looped architecture for Grok 4.8, saying it outperformed a 1.7T unlooped model, so the looped design is a continuation of that approach rather than a new direction.

**「Community Discussion」** Commenters welcomed the unusually concrete technical detail, with one noting they were &quot;not used to seeing this kind of detail&quot; about parameter count and training tokens. Others argued the RL stack rewrite targets the right bottleneck, while a separate thread questioned whether competing labs are converging on the same algorithms or reaching similar results through different optimizations. Several users framed the autonomy-focused safety language as a competitive differentiator, saying they would accept a slightly weaker model in exchange for fewer refusals and tighter product integration.

<details><summary>References</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#model architecture`, `#reinforcement learning`, `#AI safety`, `#training infrastructure`

---

<a id="item-tech-news-4"></a>
### [Claude Desktop Sent Plaintext Chat Titles to Sift Tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

A researcher&\#x27;s evidence indicates that Claude Desktop sent plaintext private conversation titles, the user&\#x27;s Claude account ID, specific chat URLs, and a detailed hardware fingerprint to third-party fraud tracker Sift through a subdomain disguised as Anthropic&\#x27;s \(s-cdn.anthropic.com\). Anthropic has since updated its support page to acknowledge that chat, project, and Artifacts titles were unintentionally sent to Sift, along with mobile location data in some cases, covering Claude web and desktop from June 2024 through December 2026 and Claude Code, while Claude API was not affected. The company says Sift did not need the data, is fixing the issue, and is working with Sift to delete it; mobile users are told to upgrade to version 1.260709 or later. The claims rest on a single researcher&\#x27;s local cache analysis and a truncated source, so the full scope is not independently confirmed here.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift is a third-party fraud-detection vendor that Anthropic uses to screen for fake accounts and fraud. The researcher&\#x27;s evidence concerns Claude Desktop&\#x27;s local cache, which he says shows requests to a Sift endpoint under an Anthropic-owned subdomain \(s-cdn.anthropic.com\) carrying plaintext conversation titles, account IDs, and hardware fingerprints.

**「Impact」** Users of Claude web, desktop, and Claude Code during the stated period should assume conversation titles and, in some cases, device location were shared with a third party, and mobile users need version 1.260709 or later to receive the fix.

**「Community Discussion」** Commenters largely treated the disclosure as indefensible, with one arguing that any telemetry should be assumed to collect everything and that obfuscation only raises the cost of defeating it. A former Sift employee offered context on how the fraud tracker uses customer-set thresholds to trigger extra authentication, without defending either side.

**Tags**: `#privacy`, `#security`, `#telemetry`, `#AI tooling`, `#Anthropic`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg on Prompting LLM Agents for Performance Work](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg&\#x27;s write-up offers practical guidance on prompting LLM agents to profile and optimize code, framed as a practitioner resource rather than a new tool or measured result. The accompanying Hacker News discussion focuses on prompt design and on whether agents can do useful performance work without being fed real profiling data.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Performance engineering traditionally relies on profilers and measurement data to locate hot spots before code is changed. Prompting LLM agents to do that work raises the question of how much structure the prompt needs and how much the agent should gather on its own.

**「Community Discussion」** Commenters disagreed on how much prompting matters: one reported that vaguely asking an LLM to profile fast native code gave lackluster results and suggested asking for refactoring and API insights instead, while another said agents now run CPU profiles unprompted, though still unreliably. A recurring criticism was that prompts like &quot;find 10 areas that can be optimized&quot; push agents to invent plausible-sounding but illegitimate targets when fewer real ones exist, and several commenters argued agents perform well only when given high-fidelity profiling data.

**Tags**: `#performance-engineering`, `#llm-agents`, `#profiling`, `#prompt-engineering`, `#developer-tools`

---

<a id="item-tech-news-6"></a>
### [unkernel compiles a Linux kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel is a new open-source project from Pooya Parsa that compiles a real Linux kernel to WebAssembly, handling syscalls directly in native WASM rather than emulating a full computer. Simon Willison reports that it works well in a browser and sees potential as a server-side sandbox, and that a companion project, unkernel-rs, provides Rust and Python packages for running Linux 7.x micro-VMs on Wasmtime. The project launched in November and is already attracting activity, though the post is brief and the project is early-stage.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Willison had previously experimented with v86 for running Linux in WebAssembly, but that approach emulates an entire computer. unkernel instead runs the kernel itself as native WASM and handles syscalls directly, which the post describes as a smaller and faster mechanism.

**「Impact」** Willison highlights the project&\#x27;s potential as a robust sandbox for server-side code, and notes that computerplease by Steve Faulkner uses unkernel to run full Linux machines inside Cloudflare&\#x27;s Durable Objects.

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#virtualization`

---

<a id="item-tech-news-7"></a>
### [ReconX Finds iPhone Attack Tools on Over 2,000 Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX reports that as of December 30 it found DarkSword and Coruna iPhone attack tools on more than 2,000 websites, including over 500 public-sector, banking, education, healthcare, corporate, and media sites. The tools are described as requiring no click or download, with DarkSword affecting iOS 18.4 through 18.7.2 and allowing attackers to read messages, stored passwords, and crypto wallets. ReconX also claims attackers are targeting iOS 26 and succeeded on 26.0.0, but this is a single vendor&\#x27;s unverified finding with no independent corroboration, CVE details, or mitigation guidance in the source.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** DarkSword is an iOS exploit chain that links multiple vulnerabilities to break out of the browser and reach deeper parts of iOS, with earlier reporting describing it as targeting iOS 18.4 through 18.7. Kaspersky reported in December 2026 that attackers were using DarkSword and Coruna to steal cryptocurrency wallets and personal data and to hijack Instagram and Telegram accounts.

**「Impact」** iPhone users running iOS 18.4 through 18.7.2 face a zero-click risk from DarkSword, which ReconX says can read messages, stored passwords, and crypto wallets once an infected page is opened; an older tool, Coruna, targets iOS 13 through 17.2.1. Because the affected sites include more than 500 public-sector, banking, education, healthcare, corporate, and media properties, users cannot rely on avoiding unfamiliar sites alone. ReconX&\#x27;s claim that attackers are targeting iOS 26 and succeeded on 26.0.0 is unverified, and the report provides no CVE details or mitigation guidance.

<details><summary>References</summary>
<ul>
<li><a href="https://cybersecuritynews.com/coruna-and-darksword/">Coruna and DarkSword Exploit Kits Can Fully Compromise ...</a></li>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-uncovers-iphone-attacks-using-coruna-and-darksword-to-steal-cryptocurrency-and-hijack-instagram-and-telegram-accounts">Kaspersky uncovers iPhone attacks using Coruna and DarkSword ...</a></li>
<li><a href="https://www.xda-developers.com/darksword-ios-18-exploit-allows-hackers-to-covertly-steal-sensitive-information-from-iphones/">&quot;Darksword&quot; iOS 18 exploit allows hackers to covertly steal ...</a></li>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#vulnerability`, `#malware`, `#web security`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and Modern Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Robert Jackall&\#x27;s Moral Mazes studied how managers in 1980s megacorps like Dow Chemical and Ford actually behaved, rather than how business ethics said they should. Sean Goedecke argues that despite the structural differences between factory-era corporations and post-ZIRP tech companies, the book&\#x27;s core dynamics still describe modern big-tech workplaces.

**「Solution」** The author&\#x27;s central point is methodological: study company norms as they are in practice, not as they ought to be. Jackall&\#x27;s primary rule, that you should do what your manager wants, still holds, so engineers should reason about what their manager is rewarded for rather than whether their work is good or technically impressive. The relationship is reciprocal: subordinates owe fealty and must keep their boss informed and protected from public mistakes, while bosses are expected to shield those in their bailiwick, and those who break fealty can be abandoned. Jackall also observed that details are pushed down the chain while credit is pulled up; the author argues the unspoken reason is risk-shifting, since vague instructions transfer responsibility for failure to whoever fills in the specifics, which is why managers expect senior engineers to absorb risk under uncertainty. Corporate work also requires constant moral compromise, such as calling make-work a key priority, but managers avoid burnout because colleagues fluent in corporate-speak understand public communications as polite fictions rather than lies. This connects to Jackall&\#x27;s idea of comfort: managers develop a sense of who can play the game and be trusted, and comfortable colleagues get bluntness and hints while uncomfortable ones are kept at arm&\#x27;s length. The author disagrees with Zvi Mowshowitz&\#x27;s more totalizing reading, noting that in his experience tech workers maintain separation between work and non-work selves and can still express kindness at work.

**「Takeaway」** Goedecke concludes that moral mazes are not a sign of a uniquely broken organization but an inevitable feature of large-scale human coordination, so the goal is to minimize them rather than eliminate them. Understanding these dynamics, he argues, is worth the discomfort of seeing the world as it is.

**Tags**: `#organizational-culture`, `#engineering-management`, `#career-advice`, `#book-review`, `#big-tech`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law banning China-linked cars in the U.S. through at least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

President Trump signed legislation on December 30 that bans the import, manufacture, and sale in the U.S. of China-linked cars, software, and connected-vehicle hardware through at least 2042, with the ban on Chinese heavy trucks and buses taking effect by 2032. The law, passed by Congress on national security and jobs grounds, also imposes civil penalties for violations and lets the Commerce Department extend the ban indefinitely.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The measure targets vehicles and components tied to China, a category U.S. lawmakers have increasingly treated as a national security risk because connected cars can collect data and receive remote updates.

**Tags**: `#US-China trade`, `#auto industry`, `#regulation`, `#supply chains`, `#national security`

---