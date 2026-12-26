---
layout: post
title: "When Agents Tune Their Own Harness, Watch the Held-Out Tasks"
date: 2026-12-26 15:08:41 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.41450"
discussion_url: https://huggingface.co/papers/2612.41450
source_url: https://arxiv.org/abs/2612.41450
---

The harness — how a model gets its context, tools, and feedback — is the part of an agent you can actually change without touching weights. So it's the obvious place to try recursive self-improvement: let the agent read its own task trajectories, rewrite the scaffold, keep the revision if training-task scores go up, repeat. [RSIBench](https://arxiv.org/abs/2612.41450) builds exactly that loop and then does the thing most self-improvement demos skip: it scores the final harness on held-out tasks.

That one decision is the whole paper for me. Measured only on the tasks it trained on, almost any self-tuning loop looks like progress — you're watching it climb a metric it's allowed to overfit. The held-out split is where you find out whether the agent learned a better harness or just memorized the grader. The numbers make the point: Claude Opus 5 posts an RSI lift of +8.33 points on held-out tasks, while GPT-5.5 manages +0.55 overall and actually drops 8.33 points on held-out Science tasks despite improving on that domain's training set. Same loop, opposite generalization.

This maps straight onto how I'd evaluate any auto-tuning in a production agent. If your harness optimizer only reports gains on the trajectories it fed itself, you've measured nothing — you need a frozen held-out set the optimizer never sees, per domain, because cross-domain transfer is uneven enough that a win in one area can quietly cost you in another. The [HF paper page](https://huggingface.co/papers/2612.41450) has the four task families (Terminal, Environment Learning, Software Engineering, Science) and the per-model breakdown.

So before you wire an agent to rewrite its own scaffold on live traffic: where's your held-out set, and would last week's "improvement" still look like one against tasks it never got to practice on?
