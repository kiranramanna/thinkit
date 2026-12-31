---
layout: post
title: "Agent Controllability Lives in the Harness, Not the Prompt"
date: 2026-12-31 04:05:02 +0000
categories: [agentic-ai, llm-ops, enterprise-ai, research]
source: hf-papers
source_id: "2612.43893"
discussion_url: https://huggingface.co/papers/2612.43893
source_url: https://arxiv.org/abs/2612.43893
---

The number worth staring at in [HyperCLOVA X OMNI](https://arxiv.org/abs/2612.43893) isn't the 88.3% web-agent completion rate — it's 47.2%. That's how often the model honors the operator's policy once a request's facts are stated first, up from 34.4% when they aren't. The authors' own companion benchmark shows that a policy pasted into the prompt is not enough for any of the ten models they tested. If you run agents on services other people depend on, that's the finding that should reshape how you build.

Controllability isn't a prompt property — it's a system property. The team built policy enforcement into the running harness instead of trusting the model to self-regulate, which matches what I see in production: the guardrail that holds is the one outside the model's context window, not the paragraph you hope it reads. The rest of the paper reads like an honest operator's log. Cost lands at 0.46 cents per task on rented GPUs thanks to a mixture-of-experts design, and a decision-only edge variant skips text generation to answer several times faster — exactly the latency and unit-economics calls that decide whether an agent ships or just demos.

The three "what scores don't show" lessons are the part I'd pin above my desk: in-context examples have to be trained for, not assumed; long inputs are better searched than read; and once a model can ground, grounding scores stop predicting task completion. That last one quietly invalidates a lot of eval dashboards. The [HF paper page](https://huggingface.co/papers/2612.43893) has the full benchmark breakdown. If grounding accuracy no longer tracks whether the task actually got done, what's the metric you'd still trust to tell you your agent works in production?