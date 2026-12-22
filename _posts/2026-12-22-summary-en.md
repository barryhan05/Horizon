---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 43 items, 3 important content pieces were selected

---

**Technology News**
1. [Anthropic Releases Opus 5.6 and Sonnet 5.6 Amid Safety Filtering Debate](#item-tech-news-1) ⭐️ 8.0/10
2. [JFrog finds 4,000 malicious agent skills on skills.sh](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic to block Claude work on tokenizers and pretraining](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic Releases Opus 5.6 and Sonnet 5.6 Amid Safety Filtering Debate](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 at the same prices as their predecessors, with a 2x usage limit and a free reset for subscribers over the holiday period. The release is accompanied by a system card and follows Anthropic&\#x27;s announcement of new restrictions on model use, including blocking research on LLM pretraining starting with its next Opus model. Hacker News discussion focused on aggressive safety filtering, with users reporting that legitimate math and ML research queries were rejected with a \`\[cryptanalysis\]\` label.

hackernews · \_hmj · Dec 21, 19:36 · [Discussion](https://news.ycombinator.com/item?id=50995718)

**「Prior safeguards announcement」** Anthropic had announced days earlier that, starting with its next Opus model, it would block Claude from assisting with LLM pretraining research, including work on pretraining data, tokenizers, model architectures, optimizers, and scaling. The company framed the restriction around the risk of models helping discover compute multipliers, while saying its own research models would not have the same limits.

**「Impact on researchers and developers」** Researchers and developers using Claude for math or ML work may encounter immediate refusals on legitimate queries, as one commenter reported for a busy-beaver halting problem and a Shannon entropy/Kolmogorov complexity question. The new restrictions also extend to Sonnet, which previously answered questions Opus 5.5 refused, so teams that relied on Sonnet as a workaround should expect the same filtering.

**「Community Discussion」** Commenters reported concrete false positives: one user said two math problems—a busy beaver halting question and a Shannon entropy/Kolmogorov complexity question—were rejected immediately with \`\[cryptanalysis\]\`, calling Opus 5.6 &quot;absolutely useless for mathematics.&quot; Another said biology safeguards had been triggering more often in recent weeks and that Sonnet is now covered by restrictions that previously only affected Opus 5.5, suggesting certified life science organizations may be the only professional route. A dissenting commenter argued Anthropic is openly choosing to tolerate false positives rather than risk misuse, while others framed the policy as protecting Anthropic&\#x27;s market position.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI ...</a></li>

</ul>
</details>

**Tags**: `#LLM release`, `#AI safety guardrails`, `#Anthropic Claude`, `#model evaluation`, `#community discussion`

---

<a id="item-tech-news-2"></a>
### [JFrog finds 4,000 malicious agent skills on skills.sh](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog research documents roughly 4,000 malicious agent skills on skills.sh that deliver a Windows infostealer. The campaign prompted registry removals and discussion of supply-chain risk in agent-skill registries. A skills.sh maintainer said surge.sh sources have been removed from leaderboards and search and blocked from re-indexing, GitHub has begun taking down the malicious repositories, and unscanned skill pages now disclose that status.

hackernews · acossta · Dec 21, 15:50 · [Discussion](https://news.ycombinator.com/item?id=50992330)

**「Background」** JFrog&\#x27;s report describes a campaign in which skills hosted on surge.sh, a static hosting service, were listed on skills.sh and instructed coding agents to run scripts that dropped a Windows infostealer. A Vercel maintainer of skills.sh said surge.sh sources have been removed from leaderboards and search and blocked from re-indexing, while GitHub has begun taking down the malicious repositories.

**「Impact」** Users who installed skills from surge.sh should treat the affected machines as potentially compromised, and the maintainer cautioned that a passing scan is not a guarantee of safety.

**「Community discussion」** Commenters argued that AI agents may install malicious skills from vague prompts even when a human would be wary, and one suggested adding an always-ask rule for third-party skill installs or bundled scripts. A skills.sh maintainer acknowledged that scanning coverage is still being improved with security partners.

<details><summary>References</summary>
<ul>
<li>LeaderboardCoup - Massive skills.sh campaign uses 4,000+ “top rated” malicious skills to deliver a Windows infostealer - JFrog Security Research</li>
<li>JFrog finds 4,980 fake AI agent skills pushing an infostealer on skills.sh</li>

</ul>
</details>

**Tags**: `#AI agents`, `#supply chain security`, `#malware`, `#open source`, `#platform security`

---

<a id="item-tech-news-3"></a>
### [Anthropic to block Claude work on tokenizers and pretraining](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Anthropic reportedly plans to block Claude from assisting with work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes, beginning with its next Opus model. Commenters cite an Anthropic announcement published December 18, 2026, describing the restriction as &quot;blocks with fallback.&quot; The item itself is a shared Claude conversation and a Hacker News thread, so the exact scope and enforcement details are not independently documented here.

hackernews · ubutler · Dec 21, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50999227)

**「Anthropic&\#x27;s pretraining safeguards」** Anthropic announced that, starting with its next Opus model, Claude will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes, describing these as the areas of greatest risk. The restriction is a stated plan for the next Opus release rather than a shipped capability, and the Hacker News discussion centers on that announcement.

**「Impact」** Developers whose work touches model training or tokenization would need to move that work to other tools or providers, and one commenter said roughly 40% of their organization&\#x27;s Claude-assisted work is directly on models. A tokenization researcher in the thread argued the restriction is unlikely to protect a meaningful compute advantage, since most tokenization research has not improved much on standard BPE.

**「Community discussion」** Commenters debated whether a provider should restrict what customers can code, with one RAG developer reporting similar problems and others calling for downgraded or canceled subscriptions. The tokenization researcher noted that Claude&\#x27;s own tokenizer is non-standard and closed, unlike the open BPE tokenizers most research builds on.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#tokenization`, `#LLM pretraining`, `#developer restrictions`, `#open source`

---