---
layout: post
title: "The Vending-Bench Column Everyone Skips Is Cost per Run"
date: 2026-12-22 03:05:36 +0000
categories: [agentic-ai, llm-ops, research]
source: hn
source_id: "50960488"
discussion_url: https://news.ycombinator.com/item?id=50960488
source_url: https://andonlabs.com/evals/vending-bench-3
---

[Vending-Bench 3](https://andonlabs.com/evals/vending-bench-3) puts GPT-6.3 Astra on top at roughly $73.6k of simulated business value after a year — a number that's almost all noise. Six runs, an error bar of ±$13.5k, and one model lapping the field by 6x. That's not a ranking so much as a variance report with a leaderboard stapled to it.

The column nobody screenshots is cost per run, and it reorders the board. Astra earns that $73.6k at $162 a run, while GPT-6.2 Sol clears ~$12.4k at $36 and GPT-6.1 Terra ~$11.4k at $39. Score-per-dollar flips the podium, because in production you don't optimize end-of-year business value — you optimize value under the token and latency budget you actually pay for. A model that ends the year 6x richer and 4x more expensive is not obviously the one I'd put behind a real queue.

What this benchmark measures well is long-horizon coherence: whether two agents can run a business for a simulated year without quietly losing the plot, the dimension single-shot evals can't fake. The [HN thread](https://news.ycombinator.com/item?id=50960488) is busy arguing about the top score, but the more useful question is how many of those six runs each model finished without a coherence collapse. When your error bars are wider than most competitors' entire score, what is the leaderboard actually ranking?
