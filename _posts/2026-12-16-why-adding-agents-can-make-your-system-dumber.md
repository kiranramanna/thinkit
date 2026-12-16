---
layout: post
title: "Why Adding Agents Can Make Your System Dumber"
date: 2026-12-16 14:05:35 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.24280"
discussion_url: https://huggingface.co/papers/2612.24280
source_url: https://arxiv.org/abs/2612.24280
---

The default mental model for multi-agent systems is that more agents means more coverage — each one carries its own context, and the ensemble lands somewhere better than any single model. [This paper](https://arxiv.org/abs/2612.24280) shows the opposite happens exactly when it matters most: when the facts that point to the right answer are split across agents, the system fixates on what everyone already shares and gets *worse* as you add agents.

The failure has a name in social psychology — the hidden-profile trap — and the mechanism is depressingly mechanical. Agents spend their turns restating what recipients already hold, so every shared fact gets repeated once per agent and accumulates weight, while the one fact only a single agent knows stays buried. The authors call this echo: a dependence the system manufactures itself. Anyone running debate or orchestrator-worker setups in production should sit with that. The reason a five-agent pipeline *feels* robust is often the same reason it's confidently wrong — it's amplifying consensus, not aggregating private evidence.

The fix is almost anticlimactic: a back-channel where each agent broadcasts 8-byte fingerprints of the facts it holds and relays only what some recipient is missing, so each fact reaches the decision exactly once. No training, protocol-agnostic, and the numbers are hard to wave off — accuracy climbing from 30% to 93.8% on one model, and a 17-agent system holding above 91% where the naive default collapses to 10%. The [HF paper page](https://huggingface.co/papers/2612.24280) has the full setup. What I like is the reframing: the problem is deduplication over information, not more rounds of reasoning. So the question I'm left with — how much of the "wisdom" in your multi-agent stack is just the same fact echoed back enough times to sound certain?
