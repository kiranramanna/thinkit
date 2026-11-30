---
layout: post
title: "Your Leaderboard Can't Tell Its Top Ten Apart"
date: 2026-11-30 03:05:15 +0000
categories: [llm-ops, research]
source: hf-papers
source_id: "2611.31619"
discussion_url: https://huggingface.co/papers/2611.31619
source_url: https://arxiv.org/abs/2611.31619
---

A leaderboard that orders 130 models to two decimal places is making a promise it can't keep, and [this paper](https://arxiv.org/abs/2611.31619) gives that promise a name: resolution — the smallest gap a board can actually detect.

- 📏 **Resolution is measurable** — their tool, Vernier, computes it from the per-dataset score files a board already publishes. No reruns, no new evals.
- 🎯 **GIFT-Eval resolves ~6.8 rank places**, while displayed neighbours sit 0.91 apart. Its entire top ten holds fewer than two resolvable steps — the ranking inside it is noise dressed as order.
- 🔀 **Below resolution, order depends on who else showed up.** Across four boards, pool-relative ranking flipped 43 top-ten pairs without rerunning either model — one update in seven.
- ⚠️ **Boards don't record context length.** Shortening the history a model receives raised error on three of four open models, two of them by 15% — a variable the scoreboard never shows you.
- 🔍 **Same pattern everywhere**: fev-bench, Chronos Benchmark II, and TIME all run 3.6–19× coarser than their neighbour gaps. Only BOOM, treating each of its 2,554 series as an independent source, resolves its own top ten.

I don't train time-series foundation models, but I run eval harnesses, and this is the question I now want every one of mine to answer about itself: how big a gap between two models is real, versus inside the noise of my own test set? Picking model A over B because it's 0.3 points ahead on an internal eval is the exact mistake, one abstraction up. The [HF paper page](https://huggingface.co/papers/2611.31619) has the tool — so what's the resolution of the leaderboard you shipped a decision on last week?
