---
layout: post
title: "The Benchmark That Grades Memory, Not the Model"
date: 2026-12-12 14:04:51 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2611.40844"
discussion_url: https://huggingface.co/papers/2611.40844
source_url: https://arxiv.org/abs/2611.40844
---

Most "personalization" benchmarks test whether a model can recommend or recall. [JARVIS-Bench](https://arxiv.org/abs/2611.40844) tests something harder and more honest: whether an agent can infer what you never said, from weeks of your actual daily traces.

- 🎯 **It's a memory eval, not a model eval.** The five-condition ladder from no-memory to lifelong-memory is the real contribution — it isolates how much of "personalization" is the model versus the context you feed it.
- 📊 **Scale helps but doesn't close the gap.** Across 54 LLMs from 11 families, bigger models and longer memory both improved personalization, yet frontier models stayed far from robust personal intelligence.
- 🔍 **The task surfaces carry the weight**: implicit-preference reasoning, proactive-help prediction, emotion-aware modeling, and cross-domain transfer — none of which a retrieval-accuracy metric captures.
- ⚠️ **Grounded in real traces**, 28 to 44 days per participant rather than synthetic personas alone. That's expensive to collect and the reason the benchmark is hard to game.
- 💡 **The production read**: if memory and scale both help but still fall short, the bottleneck is probably the retrieval and context-engineering layer feeding the agent, not the base model. That's where I'd spend the next quarter.

The [HF paper page](https://huggingface.co/papers/2611.40844) has the full task breakdown and the per-condition results. The uncomfortable implication for anyone shipping "agents that learn you" is that we can now measure that most of them don't — so what's your eval for a preference the user never actually articulated?
