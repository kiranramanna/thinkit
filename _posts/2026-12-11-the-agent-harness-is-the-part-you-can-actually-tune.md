---
layout: post
title: "The Agent Harness Is the Part You Can Actually Tune"
date: 2026-12-11 14:05:18 +0000
categories: [agentic-ai, rag, research, llm-ops]
source: hf-papers
source_id: "2612.15230"
discussion_url: https://huggingface.co/papers/2612.15230
source_url: https://arxiv.org/abs/2612.15230
---

The useful claim in [SearchEvo](https://arxiv.org/abs/2612.15230) isn't that
search agents can self-improve — it's *where* they let the improvement happen.
The model weights stay frozen. What evolves is the harness: retrieval tools,
evidence memory, loop control, and research planning. That's exactly the part
most of us can actually touch in production, and almost nobody treats it as a
first-class optimization target.

The design detail I like is the separation of concerns. Three layers are locked
— the sandbox, a zero-cache gateway, and the judge — so the thing being
evaluated can't quietly game its own evaluator. Four execution layers are left
evolvable and, crucially, causally ordered, so a regression can be attributed to
a single layer instead of a vague "the agent got worse." Edits are single-layer,
ledger-guided, and filtered through a three-state acceptance gate. If you've ever
tried to debug why a retrieval pipeline's end-to-end score dropped, you know that
causal ordering is the whole ballgame.

The numbers back the operational story rather than a benchmark flex: up to 10.1
points over the strongest external harness on DRACO, tool calls cut by up to
6.9x, and end-to-end cost down as much as 57%. Harnesses evolved only on a
practice set transfer zero-shot to ResearchRubrics for up to 15.9-point gains.
Fewer tool calls at higher accuracy is the combination that actually matters when
you're paying per-call and living inside a latency budget.

What this reframes for me: we spend enormous effort chasing better backbones,
when the frozen model plus a disciplined harness-evolution loop may be the
cheaper lever — and the one that doesn't force a retrain every time retrieval
drifts. The [HF paper page](https://huggingface.co/papers/2612.15230) has the
full layer decomposition and the cross-benchmark transfer results.

If the harness is where most of the recoverable performance lives, why do our
eval dashboards still report a single agent score instead of a per-layer one?
