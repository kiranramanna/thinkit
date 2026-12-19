---
layout: post
title: "When Test-Time Search Has to Meet a Deadline"
date: 2026-12-19 03:05:34 +0000
categories: [llm-ops, ai-infrastructure, research]
source: hf-papers
source_id: "2612.28028"
discussion_url: https://huggingface.co/papers/2612.28028
source_url: https://arxiv.org/abs/2612.28028
---

Every team that bolts best-of-N or tree search onto an LLM to buy accuracy hits the same wall eventually: the search budget that wins on a quiet afternoon misses the deadline at peak. The useful reframe in [Weir](https://arxiv.org/abs/2612.28028) is that the budget is a serving decision, not a model decision — and most systems set it once and hope the load cooperates.

What makes it practical is that it adapts each search's budget as load changes without rewriting the search program or swapping the serving engine. Under pressure it trims units by the program's own ranking of them — not by judge scores, not by offline-calibrated labels — and scores each trim by "fidelity": how much the served answer distribution overlaps the one the program would produce running unconstrained. The clean consequence is that a served answer can only turn wrong where it diverges from that unconstrained run, so the accuracy you give up is bounded by the share of answers that actually changed.

The numbers back it: up to twice the SLO attainment of existing systems under load, and roughly 1.7 to 2.2 points over the best fixed budget chosen in hindsight when traffic or per-request work shifts. For anyone running test-time compute behind a latency budget, that's the lesson worth internalizing — your eval harness reports accuracy at a fixed budget, but production serves it at a budget that moves. The per-program breakdowns on the [HF paper page](https://huggingface.co/papers/2612.28028) are where that tradeoff gets concrete.

If test-time search is going to sit behind an SLA, "how big should the budget be" is the wrong question. "How much accuracy is this much load costing me right now" is the one Weir makes answerable — how many serving stacks can report that number today?
