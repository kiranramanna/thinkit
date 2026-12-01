---
layout: post
title: "Why a 98% LLM Search Cost Cut Is a Pipeline Story"
date: 2026-12-01 14:05:36 +0000
categories: [llm-ops, rag, industry]
source: hn
source_id: "50703563"
discussion_url: https://news.ycombinator.com/item?id=50703563
source_url: https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/
---

A 98% cost cut usually means someone stopped paying a frontier model to do work that didn't need one. That's the part of [DoorDash's writeup](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) worth reading for — not that search got cheaper, but where the savings have to come from.

The expensive pattern in LLM-powered search is calling a model in the request path on every query: you pay full token cost and latency on traffic that is mostly head queries and repeats. A number like 50x almost always comes from one move — getting the model off the hot path. Precompute query understanding where you can, lean on retrieval and cached structure for the common case, and spend live inference only on the tail where it actually changes the ranking. Accuracy holding flat while cost drops that far is the tell that most queries never needed the big model to begin with.

That's the LLM Ops lesson the headline buries: the win is rarely a better model, it's a better decision about *when* to spend a model call. In production AI search the cost curve is set by how much traffic you can answer with retrieval before the LLM is consulted at all. The [HN discussion](https://news.ycombinator.com/item?id=50703563) splits predictably between "this is just caching" and people who've run an eval harness against a two-tier setup and know the hard part isn't the savings — it's proving accuracy didn't quietly regress.

If your LLM search bill still scales linearly with QPS, the model is still in the request path. What's keeping it there?
