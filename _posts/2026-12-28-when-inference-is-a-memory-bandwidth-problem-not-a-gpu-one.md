---
layout: post
title: "When Inference Is a Memory-Bandwidth Problem, Not a GPU One"
date: 2026-12-28 04:05:53 +0000
categories: [llm-ops, ai-infrastructure]
source: hn
source_id: "51079145"
discussion_url: https://news.ycombinator.com/item?id=51079145
source_url: https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/
---

The headline number in this [Runtime Notes writeup](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/) — 37 tok/s for a 510GB model on one 128GB GB10 — is less instructive than the order the author got there in. The single biggest win wasn't a kernel trick. It was dropping routed experts to 2-bit so 66–71% of them fit in fast memory instead of 30%, which cut per-pass SSD waits from 170ms to 30ms and roughly tripled throughput. Every io_uring, prefetch, and overlap optimization after that, combined, added less than that one change.

That's the lesson I keep relearning on LLM serving: account for the bytes-per-token budget before you touch code. Here the GPU reads memory about 20x faster than the SSD, so the whole problem is how many of each token's experts you can keep off the slow path. Caching alone with the original weights capped out around 17 tok/s — a ceiling the author computed up front, then used to decide what was worth building. Precision isn't a quality knob in this setup; it's the memory-footprint knob that governs everything downstream.

The quieter finding is the one I'd put on a checklist: a silent fallback in the attention head split was running six code paths on a slow route, and nobody catches that without a layer-by-layer diff against a reference implementation. The [HN discussion](https://news.ycombinator.com/item?id=51079145) carries the usual argument about whether 2-bit experts hold up on hard evals — and the post's own numbers do show a few points lost on the toughest sets. If your inference stack has no known-good reference to diff against, how would you ever know which of your "optimizations" quietly cost you accuracy?
