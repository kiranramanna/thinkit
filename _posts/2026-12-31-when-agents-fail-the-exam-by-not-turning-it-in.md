---
layout: post
title: "When Agents Fail the Exam by Not Turning It In"
date: 2026-12-31 15:13:41 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.48994"
discussion_url: https://huggingface.co/papers/2612.48994
source_url: https://arxiv.org/abs/2612.48994
---

[OmniALE](https://arxiv.org/abs/2612.48994) is a benchmark for autonomous agents doing professional audio-visual work — 88 long-horizon tasks across eight domains, run in a unified GPU environment with real media software and two dozen local specialist models. The leaderboard is sobering: the top configuration, Claude Opus 5.6, averages 62.34/100. But the number that matters for anyone building agents isn't the score — it's where the zeros come from.

70.5% of zero scores trace to missing deliverables or failed verification gates, not wrong answers. The agents didn't reason their way into failure; they failed to produce a gradeable artifact at all, or produced something that didn't pass an integrity check or re-render. That's the production failure mode in miniature. The hard part of shipping an agent is rarely the model's raw capability — it's completion: did it actually finish the workflow, write the file, and leave the project in a runnable state.

The design choice I'd steal is the grading. OmniALE's host-side verifiers check deliverables with integrity checks, project re-rendering, and deterministic metrics, with multimodal judging reserved for where it's actually needed. That's the opposite of answer-matching eval, and it's what a real agent eval harness should look like — you grade the artifact the agent produced the way a reviewer would, not a string it emitted. The [HF paper page](https://huggingface.co/papers/2612.48994) has the full per-domain breakdown.

The paper also notes perception and understanding remain the leading error source, which says the bottleneck for omni-modal agents has moved upstream of planning. If the frontier tops out at 62 on verifiable production tasks, how much of your agent's "reasoning" budget is actually being spent recovering from what it misperceived in the first place?
