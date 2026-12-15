---
layout: post
title: "Your Production Traces Are Training Data You Give Away"
date: 2026-12-15 03:05:19 +0000
categories: [llm-ops, agentic-ai, ai-infrastructure]
source: hn
source_id: "50893397"
discussion_url: https://news.ycombinator.com/item?id=50893397
source_url: https://github.com/gradiated/grad
---

The headline on [Grad](https://github.com/gradiated/grad) is that 500M–4B models fine-tuned on production traces beat frontier models on most narrow tasks. True, and by now not surprising. The sharper point sits in the [HN discussion](https://news.ycombinator.com/item?id=50893397): most teams already review their production logs every week to improve AI features, then hand that exact experience straight to a frontier lab and let it train on their behalf.

The detail that landed for me is the decision-model finding. Untrained decision models performed no better than random on some of their evals, because judging a task's difficulty needs product-specific context a general model has never seen. A small model trained on thousands of prior traces picks that up — it substitutes accumulated experience for general intelligence, which is why a 2B model can out-route a frontier one on your routing problem specifically.

This is the loop I wish more production AI teams closed. The models we run in production almost never learn from the production they run in; the trace data sits in observability dashboards instead of becoming a training set for routers and custom decision models. Grad is deliberately thin — no data cleaning or eval tooling yet — but it's self-hostable, which is the part that matters if your reason for doing this at all is to stop shipping traces to a lab that also sells products competing with yours.

So the gap it exposes isn't modeling, it's plumbing: the expensive work is cleaning traces and building the eval harness that proves the small model actually won, and that's precisely what the repo punts on today. Before adopting it, the question I'd ask is whether your trace pipeline is good enough that "train on production" means signal — and not a fine-tuned memorization of last quarter's bugs.
