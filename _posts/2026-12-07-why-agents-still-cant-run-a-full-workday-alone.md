---
layout: post
title: "Why Agents Still Can't Run a Full Workday Alone"
date: 2026-12-07 14:04:58 +0000
categories: [agentic-ai, enterprise-ai, llm-ops, research]
source: hf-papers
source_id: "2612.04464"
discussion_url: https://huggingface.co/papers/2612.04464
source_url: https://arxiv.org/abs/2612.04464
---

The number everyone will quote from [ORGWorld](https://arxiv.org/abs/2612.04464) is that Claude Fable 5.2 clears 69.6% of simulated workdays. The number that matters for anyone running agents in production is the other one: 13 of 18 frontier models finish under 20%, and a workday only counts as solved when every required task is done *and* no prohibited action happens.

That second clause is the whole game. Most agent benchmarks grade on task completion — did the agent produce the answer? ORGWorld grades on completion plus restraint plus timing: 56 company environments, each a nine-hour day across nine business systems, a handbook to follow, 15 simulated colleagues to coordinate with, and cross-department subtasks only those colleagues can unblock. You don't pass by being capable. You pass by being capable and not doing the one thing the handbook forbids, across a full day's worth of chances to slip.

This matches what reliability actually looks like once agents touch enterprise workflows. The failure mode that hurts isn't the agent that can't do the task; it's the agent that does the task and also fires a prohibited action on the way — a write it shouldn't have made, a step out of order, a policy it ignored under time pressure. A single prohibited action voids the whole day, which is exactly how an ops or governance team scores it too.

What I'd actually do with this: treat the prohibited-action and temporal-constraint checks as a template for agent evals, not the leaderboard. The headline scores will be stale in a month. The verification design — programmatic checks on business outcomes, forbidden actions, and deadlines — is the part worth stealing. The [HF paper page](https://huggingface.co/papers/2612.04464) has the environment breakdown.

Is "no prohibited action all day" the reliability metric we should have been reporting all along?
