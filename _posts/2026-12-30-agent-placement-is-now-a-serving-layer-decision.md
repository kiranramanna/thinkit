---
layout: post
title: "Agent Placement Is Now a Serving-Layer Decision"
date: 2026-12-30 15:05:26 +0000
categories: [agentic-ai, ai-infrastructure, llm-ops, research]
source: hf-papers
source_id: "2612.46239"
discussion_url: https://huggingface.co/papers/2612.46239
source_url: https://arxiv.org/abs/2612.46239
---

Most multi-agent latency gets blamed on the model, but a surprising share of it is a scheduling problem hiding in plain sight. [Cast](https://arxiv.org/abs/2612.46239) makes the case cleanly: when the same identifiable agents get invoked over and over against growing contexts, there's enormous prefix-KV reuse sitting on the table — and whether that reuse becomes a cache hit depends entirely on which agents happen to share a serving instance. Co-locate the wrong set and prefixes get evicted, so the next call pays prefill it shouldn't, and that prefill stalls the decoding of everything else on the box.

What makes this more than a caching tweak is that Cast treats placement as a cost decision with a model behind it. It predicts prefix retention, missed-prefill demand, and shared step time from reusable agent profiles, then groups agents to minimize the total. On Mixture-of-Experts models the same grouping also decides which agents share expert weights, so placement moves both the work the serving system has to do and the price of doing it. The runtime re-groups as the workload shifts instead of pinning agents once and hoping.

The headline numbers — up to 44% lower mean call latency and 42% lower job completion time against Agentix across four workflows, per the [HF paper page](https://huggingface.co/papers/2612.46239) — matter less to me than the reframing. In most production stacks the orchestration layer picks which agent handles a step, and a generic serving layer underneath has no idea two of those agents share a 30k-token system prefix. That seam is where the latency leaks.

My bet: the router that decides *which* agent runs and the scheduler that decides *where* it runs stop being separate systems within a year. Once placement is profile-driven, who still thinks agent orchestration and inference serving are different teams' problems?
