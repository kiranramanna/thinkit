---
layout: post
title: "Agent Memory Is a Search Problem, Not a Schema Problem"
date: 2026-12-06 03:05:15 +0000
categories: [agentic-ai, rag, llm-ops]
source: hn
source_id: "50779419"
discussion_url: https://news.ycombinator.com/item?id=50779419
source_url: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
---

The sharpest claim in [this piece on agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) is one I keep relearning in production: every memory system that compresses experience at write time is guessing which future questions matter, and it guesses wrong. Consolidation, summarization, entity extraction into a graph — they all discard the detail some later query needs, before that query exists.

The argument is that letting an agent run search (SQL, full-text) over its own immutable event log beats the specialized memory stacks, and the gap widens as models get smarter. That tracks with what I see: stronger models write better queries, so recall improves for free when you defer compression to read time instead of baking it into an ingestion pipeline. A write-time-heavy design is optimizing for the model you have today.

Where I'd push back is latency. Agentic search over raw logs is slower and burns tokens per turn, which is exactly the budget a user-facing assistant doesn't have. The piece concedes this and lands on treating memory as a cache and index over the log — hot cache, pointer index, lossless event log underneath — rather than as the source of truth. That's the right framing. The log is canonical; everything above it is a disposable optimization you rebuild when the next model is better at rebuilding it.

The uncomfortable implication for anyone who shipped a bespoke memory layer this year: if deleting your consolidation step doesn't move your eval numbers, it was scaffolding for a weaker model. The [HN discussion](https://news.ycombinator.com/item?id=50779419) has the predictable split — teams who productionized Mem0-style retrieval versus teams who watched it drop context.

So here's the test I'd run before building more memory machinery: does your consolidation survive an ablation against raw-log search on your own eval set?
