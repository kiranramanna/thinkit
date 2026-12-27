---
layout: post
title: "Your Agent's Reliability Lives in the Harness, Not the Model"
date: 2026-12-27 04:11:21 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.41368"
discussion_url: https://huggingface.co/papers/2612.41368
source_url: https://arxiv.org/abs/2612.41368
---

Every time a long-horizon agent falls over in production, the instinct is to blame the model. In practice the failure is almost always in the scaffold around it — the prompt, the plan, the tool definitions, the memory, the context you feed back each turn. RSI-Galaxy ([arXiv](https://arxiv.org/abs/2612.41368)) takes that seriously and treats the harness itself as the thing to optimize, rather than reaching for bigger weights.

The framework pins the invariant mechanics in a fixed main loop and evolves five swappable modules — Prompt, Plan, Tool, Memory, and Compact — per task through a bounded generate-analyze-evolve cycle. It runs that against 10,000+ verifiable tasks built from a thousand-plus MCP services, then does the part I find most interesting: it distills the winning traces back into the model with supervised fine-tuning. The harness does the searching, and the gains internalize. Bounded evolution lifts their training-pool coverage from 52% to 80% and cuts median turns from 40 to 24.

For anyone running agents against real tool surfaces, those last two numbers are the actual headline, not the benchmark deltas. Fewer turns to a verified pass is directly fewer tokens, lower latency, and fewer places for an orchestration to wander off the rails. The [HF paper page](https://huggingface.co/papers/2612.41368) has the full module breakdown. What I'm less sure about is how much of a per-task evolved harness survives a task distribution that shifts every week. Evolving offline against a fixed galaxy of tasks is one thing; keeping that harness honest when your tools and your users change under you is the real operations problem. Would you trust a distilled harness in production, or keep the evolution loop running live?
