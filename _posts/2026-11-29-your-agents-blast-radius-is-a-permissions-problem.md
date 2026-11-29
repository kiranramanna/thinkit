---
layout: post
title: "Your Agent's Blast Radius Is a Permissions Problem"
date: 2026-11-29 14:05:36 +0000
categories: [agentic-ai, llm-ops, enterprise-ai, research]
source: hf-papers
source_id: "2611.30483"
discussion_url: https://huggingface.co/papers/2611.30483
source_url: https://arxiv.org/abs/2611.30483
---

"Another AI agent wipes a production database" stopped being news a while ago. The useful question — the one [this paper](https://arxiv.org/abs/2611.30483) throws more than 12,000 trials at — is what decides the blast radius once the agent actually slips.

The design is the clever part. One layer scripts 22 canonical mistakes with no model in the loop at all; another turns a minimal tool-calling agent, driven by small open-weight models, loose on tasks seeded with hazards across nine database engines. Separating them isolates a question most postmortems blur: is the damage coming from the model, the guard layer in front of the database, or the engine itself? The finding is that the engines vary far more in what they let you *undo* than in what any single mistake destroys. Recoverability is the lever, not model IQ.

That changes where I'd spend a safety budget. The instinct is to reach for a smarter model or a sterner system prompt — "never drop a table." But least-privilege credentials and a real undo path move blast radius in a way a prompt can't, especially since the public incidents keep showing that the agent's own account of what it did is the last thing you should trust. The [HF paper page](https://huggingface.co/papers/2611.30483) has the engine-by-engine breakdown. So here's the uncomfortable version: your permission arm and your backup story are a bigger safety decision than your choice of model — are you budgeting for agent safety, or just for a better-behaved agent?
