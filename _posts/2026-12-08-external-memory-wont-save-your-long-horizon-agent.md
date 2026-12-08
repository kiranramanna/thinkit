---
layout: post
title: "External Memory Won't Save Your Long-Horizon Agent"
date: 2026-12-08 14:09:02 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.10884"
discussion_url: https://huggingface.co/papers/2612.10884
source_url: https://arxiv.org/abs/2612.10884
---

The pitch for agent memory is that experience compounds: let the agent keep
notes, and tomorrow's run starts smarter than today's.
[DejaVuBench](https://arxiv.org/abs/2612.10884) builds six ultra-long-horizon
task suites to test exactly that premise, and the result is one most of us
don't want on a roadmap slide — experience doesn't reliably compound.

The suites span data science, financial and API workflows, operational
ticketing, algorithmic optimization, and software engineering — streams that
burn 6 to 35 million tokens per run, well past any 1M-token context window,
with mid-stream policy changes and irrelevant interruptions mixed in. Across
nine frontier and open-weight models, the authors pit plain in-context
learning against external memory systems. External memory cuts exploration
cost, but it doesn't consistently raise task success. And success rates swing
widely across seeds: whichever lessons an agent happens to retain in one run
leave it persistently ahead of — or behind — itself on the next.

That's the part that should change how you instrument memory. We tend to ship
a memory store and treat accumulation as monotonic progress: more retained
traces, better agent. DejaVuBench's self-improvement result says retaining
experience doesn't consistently beat just sampling the task again
independently, and that the payoff depends on model capability and on how
detailed and frequent your verifier feedback is. Memory without a strong
verifier in the loop is closer to variance than to learning — and if you can't
measure whether a retained lesson actually helped, you're adding
nondeterminism to the system you were trying to make more reliable. The
[HF paper page](https://huggingface.co/papers/2612.10884) has the per-suite
breakdown.

Before you give an agent a memory, can your eval harness tell the difference
between one that learned from last week's runs and one that just drew a luckier
seed?
