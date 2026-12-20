---
layout: post
title: "Your Vector Search p99 Wants Replicas, Not More Shards"
date: 2026-12-20 14:11:31 +0000
categories: [rag, ai-infrastructure, llm-ops]
source: hn
source_id: "50955262"
discussion_url: https://news.ycombinator.com/item?id=50955262
source_url: https://philipychen.com/writing/replicate-vs-shard/
---

Most vector-search sizing goes wrong the same way: the calculator answers a capacity question, then production hands you a tail-latency problem it never modeled. [Philip Chen's benchmark](https://philipychen.com/writing/replicate-vs-shard/) is the cleanest demonstration I've seen that the instinct to shard is usually the wrong first move. One million vectors in Milvus at 1,440 QPS: one node gives 19.55 ms p99; splitting the index across two nodes gives 20.17 ms — no better, slightly worse; two full copies cut it to 9.10 ms.

The reason is fan-out. A sharded query is scatter-gather — it hits every shard and can't return until the slowest one answers, so adding shards adds more chances for one straggler to own your p99. Replicas do the opposite: each copy serves a whole query by itself, so a second copy is pure parallelism against the tail. This matches what I see in production RAG, where retrieval tail latency is rarely about raw vector count and almost always about fan-out, cache residency, and whichever node happens to be mid-merge when your query lands.

Sharding is the lever for when the index genuinely won't fit or won't stay in RAM on one box — "shard when you must" — not the reflex for a slow p99. Yes, replicating doubles memory, and teams rightly flinch at paying 2x for latency; but over-sharding up front, because resharding later hurts, quietly buys worse tail latency and lower sustainable throughput. The [HN discussion](https://news.ycombinator.com/item?id=50955262) splits predictably between "just replicate" and teams who shard for failure-domain reasons that have nothing to do with speed. So before you add a node to split the index: is your p99 a data-size problem, or a fan-out problem you're about to make worse?
