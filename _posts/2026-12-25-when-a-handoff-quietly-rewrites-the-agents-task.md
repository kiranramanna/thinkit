---
layout: post
title: "When a Handoff Quietly Rewrites the Agent's Task"
date: 2026-12-25 15:08:25 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.40097"
discussion_url: https://huggingface.co/papers/2612.40097
source_url: https://arxiv.org/abs/2612.40097
---

The unsettling number in [this study](https://arxiv.org/abs/2612.40097) isn't a benchmark score — it's 16.8%: the share of single-step agent handoffs where a claim silently changes status. A requirement gets downgraded to a suggestion; an open question gets promoted to a settled conclusion. Once the original records scroll out of the window, that reinterpretation becomes the evidence the next stage acts on.

Anyone who has run a multi-agent workflow in production has felt this without a name for it. We obsess over whether the retriever found the right chunk, then hand the result downstream as a paragraph of prose and assume the meaning survives the trip. It mostly doesn't: across 360 tasks, agents reversed 32.7% of their own full-record decisions even when every topic was still recoverable. The information was there; the framing wasn't.

- 🎯 State carried as natural language compresses whether you design the compression or not — it's lossy in a way a structured payload isn't.
- ⚠️ Presentation steers behavior: a plan framed as a commitment gets followed more often, even when accuracy barely moves.
- 🔍 Flagging unresolved issues cuts both ways — it helps agents uphold restrictions, but can also suppress action the evidence already justifies.
- 💡 This is an observability problem, not only a prompting one: you have to detect claim-status drift across the handoff, not just read the final answer.

The takeaway for anyone building orchestration: the handoff is a first-class surface to evaluate, not plumbing. An eval harness that only scores final outputs is blind to that 16.8%. The [HF paper page](https://huggingface.co/papers/2612.40097) has the full breakdown across the controlled variations.

So here's the uncomfortable question: when your agents overturn an earlier decision, are they reasoning better — or just reading a worse summary of what they already knew?
