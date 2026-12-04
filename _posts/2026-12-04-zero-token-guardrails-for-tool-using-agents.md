---
layout: post
title: "Zero-Token Guardrails for Tool-Using Agents"
date: 2026-12-04 14:10:14 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.06137"
discussion_url: https://huggingface.co/papers/2612.06137
source_url: https://arxiv.org/abs/2612.06137
---

Most teams bolt a safety monitor onto an agent the lazy way: feed the whole running transcript to an LLM judge every step and have it decode a verdict. In production that buys you two problems at once — latency that scales with the transcript, and false positives that climb as early constraints fall off the context window. [PrismGuard](https://arxiv.org/abs/2612.06137) is interesting because it refuses that framing.

The split it makes is the part worth stealing:

- 🧩 **State tracking is separated from judgment** — a tracker keeps Task Intent and Execution Environment as verdict-free fields and leaves pending tool arguments literal, instead of summarizing them into mush.
- ⚡ **The guard decodes zero tokens** — it scores typed safety questions against that state and the pending call in one forward pass, so the check isn't an autoregressive generation sitting on your critical path.
- 🔍 **False positives come from compression, not just the classifier** — summarizing confirmed history instead of truncating it cuts false-positive rates by up to 23 points across every benchmark.
- 🎛️ **Blocking strictness is a dial, not a retrain** — deterministic rules combine the signals, and you can append new questions for an unseen domain without touching weights.
- 📊 **It holds under closed-loop replanning** — attack success on AgentDojo drops from 36.6% to 8.3% while keeping ~89% benign utility, at 138.7 ms mean guard wait.

The latency line is the one I'd put in front of anyone running agents at scale: a monitor 5–115x faster than the baselines is the difference between a guardrail you keep on in prod and one you quietly disable the first time P99 spikes. The [HF paper page](https://huggingface.co/papers/2612.06137) has the full benchmark table.

If your agent-safety story is still "another LLM call that reads everything and says yes or no," how much of your tail latency is just the monitor thinking out loud?
