---
layout: post
title: "When Your Agent Meets an API It Has Never Seen"
date: 2026-12-14 14:05:02 +0000
categories: [agentic-ai, research, llm-ops]
source: hf-papers
source_id: "2612.12533"
discussion_url: https://huggingface.co/papers/2612.12533
source_url: https://arxiv.org/abs/2612.12533
---

Most tool-use agent work quietly assumes you already have trajectories to learn from. [AnyTool-Agent](https://arxiv.org/abs/2612.12533) is worth reading because it starts from the opposite premise: you have just been handed an unfamiliar API ecosystem, you have almost no demonstrations, and your base policy cannot produce a single successful rollout. That is the case that actually shows up when you onboard an agent onto a toolset it has never touched, and it is the case most benchmarks skip.

The failure mode they name is one I have hit directly. Under binary outcome rewards, GRPO hands out zero advantage when every rollout in a group fails — no signal, nothing to learn from. Their answer is two-sided. API-Guided Compositional Synthesis builds tasks bottom-up from target API combinations, manufacturing the demonstrations you don't have; they report 2.4x the distinct API coverage of random exploration at the same task budget. Then Execution-Grounded Policy Optimization stops treating a trajectory as one undifferentiated blob of reward, scoring individual actions from reference matching and deterministic sandbox feedback so a necessary call and a redundant one don't earn the same credit.

The numbers that matter to me are the unglamorous ones: +10.26 points on SFT avg@4 under matched budgets, and EGPO beating vanilla GRPO by roughly 2.5–7 points across AppWorld and BFCL multi-turn. Not a headline leap, but exactly the delta that decides whether an agent is shippable on APIs it saw for the first time last week. What I like most is that the action scores come from execution, not a judge model — if you have ever watched an LLM-judge reward loop silently double your training bill, that detail in the [HF paper page](https://huggingface.co/papers/2612.12533) is the part to read closely.

The open question: how much of this survives when the APIs are stateful and side-effecting, not the clean, replayable sandbox calls a benchmark hands you?
