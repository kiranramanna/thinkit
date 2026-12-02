---
layout: post
title: "When the Harness Decides Less, the Agent Does More"
date: 2026-12-02 14:05:44 +0000
categories: [agentic-ai, llm-ops, ai-infrastructure, research]
source: hf-papers
source_id: "2612.02442"
discussion_url: https://huggingface.co/papers/2612.02442
source_url: https://arxiv.org/abs/2612.02442
---

The [Freehand paper](https://arxiv.org/abs/2612.02442) makes a claim that should bother anyone who has spent a quarter tuning an agent harness: on frontier models, the harness that decides the least wins. Give the model a shell, its own memory, and a cost meter, let it choose everything else, and it beats the first-party harness of Codex, Claude Code, and Gemini CLI across all eleven settings the authors test — roughly five points higher, at about half the cost, and faster in a side-by-side rerun.

The framing that lands for me is presets as a cage for strong models and a crutch for weak ones. Every prompt scaffold, fixed tool suite, timeout, and threshold-based compaction rule is a decision made before the model has seen the task. In production we accrete these for honest reasons — a weaker model needed the rails last release. The uncomfortable part is that the same rails quietly cap what a newer, stronger model can do, and you don't notice, because the harness reads as infrastructure rather than as a policy you are free to delete. The paper is careful here: with lower-tier models the first-party harnesses win again, so "decide less" isn't a law, it's a function of capability.

Freehand hands the model its own memory and a meter and gets out of the way; the [HF paper page](https://huggingface.co/papers/2612.02442) has the breakdown across five domains. What I would actually carry into production work is a different posture toward harness complexity: treat it as debt each model upgrade should pay down, not accumulate. So the eval question stops being "is my harness good" and becomes: how much of it is still earning its keep, versus protecting a model that retired two releases ago?
