---
layout: post
title: "Stop Using a Chat Model to Route Your Agents"
date: 2026-12-16 03:09:53 +0000
categories: [agentic-ai, llm-ops, industry]
source: hn
source_id: "50911482"
discussion_url: https://news.ycombinator.com/item?id=50911482
source_url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
---

Half the latency in a production agent is spent making a generative model say one word it didn't need to decode. Should I call this tool? Which model handles this turn? Is this document relevant? Those are classification problems, but we route them through a chat LLM, wait on autoregressive decoding, then parse JSON out the back and pray it validated. [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) is Google's argument that the decision itself deserves its own model — one that takes your inputs plus a fixed set of questions and returns calibrated probabilities in a single forward pass, no text generated.

What makes this a real primitive and not a gimmick is the shape of the output. A reranker is a scoring problem. A guardrail triage step is a scoring problem. Tool-selection and "escalate to the deeper model or not" are scoring problems. The honest version of each wants a probability you can threshold and a calibration curve you can trust, not a token stream you regex. Google quotes 120–170 ms end-to-end and a flat input price with free output tokens, and it bills shared context once no matter how many questions you ask it — which maps cleanly onto the real workload, where you score one long document against twenty rubrics at a time.

I'd temper the benchmark enthusiasm. A Decision Index number tells you nothing about whether the model is calibrated on *your* label distribution, and the migration note about re-running calibration is the quiet admission that these scores drift between versions. Before this replaces a hand-rolled classifier in production, I'd want reliability diagrams on my own data, not Google's. The [HN discussion](https://news.ycombinator.com/item?id=50911482) is already circling the same point.

Still, the direction feels right: the orchestration layer has too many decisions pretending to be conversations. How much of your agent's p99 is just a chat model deciding something it could have scored?
