---
layout: post
title: "A Safety Judge Cheap Enough to Run on Every Agent Step"
date: 2026-12-02 03:05:19 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2611.41434"
discussion_url: https://huggingface.co/papers/2611.41434
source_url: https://arxiv.org/abs/2611.41434
---

The interesting claim in [AgentDoG2](https://arxiv.org/abs/2611.41434) isn't the taxonomy update — it's the price tag. The authors train a family of small safety evaluators (0.8B to 9B) for trajectory- and step-level checks, and report roughly 100x speedup over their own 1.5 release while beating closed models like GPT-6.1-Sol at the task. In production, that ratio is the whole story.

Here's why. Anyone running long-horizon agents knows the dangerous failures aren't the obvious jailbreaks — they're the covert ones: an agent whose goal quietly drifts twenty steps into a task, or gets nudged off-objective by something it read mid-trajectory. The paper calls these goal manipulation attacks and builds a ManipulationArena to provoke them. Catching that kind of drift means grading the trajectory as it unfolds, not scoring the final answer. And you can't put a frontier model in that inner loop — the latency and cost make inline safety eval a non-starter, so most of us settle for an offline audit and hope.

A 0.8B step-level judge changes the calculus. Cheap enough to run on every step, it turns safety evaluation from a post-hoc audit into a guardrail you can keep in the hot path — which is exactly where long-horizon risk actually lives. The models and datasets are [openly released](https://huggingface.co/papers/2611.41434), so the honest test is whether ATBench-Pro's risk taxonomy matches the failure modes your own agents produce, or whether it's measuring a different animal entirely.

The thread I'd watch warily is the "recursive self-improvement for auto-alignment" angle — an agent family grading and realigning itself is a clean benchmark result and a governance headache at once. Would you let a 0.8B model gate your production agent's actions without a human-reviewed eval set standing behind it?
