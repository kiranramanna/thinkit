---
layout: post
title: "Stop Making Your Agent Recompute Its Own State"
date: 2026-12-12 03:04:53 +0000
categories: [agentic-ai, ai-infrastructure, research]
source: hf-papers
source_id: "2612.05288"
discussion_url: https://huggingface.co/papers/2612.05288
source_url: https://arxiv.org/abs/2612.05288
---

Most agent harnesses still make the model do bookkeeping it shouldn't. Every step the transcript grows, and the model re-derives what holds now from the whole history. [Perdura](https://arxiv.org/abs/2612.05288) argues the harness should keep that state instead — and when actions are code (CodeAct), "state" is just the state of a running program.

- 🎯 **Division of labor**: the model decides; the runtime holds the task state and shows the model a projection of it, not the raw transcript.
- ⚡ **Cost, not just score**: strip the state mechanisms and a strong model holds the same score at 11–38% higher cost. That gap is pure re-derivation tax.
- 📊 **Pareto frontier** on score-vs-cost in seven of eight model-benchmark settings against four common harnesses — the win is efficiency, not a new ceiling.
- 🔍 **Crash recovery for free**: a runtime killed mid-task resumes from stored state, which long-horizon agents almost never have.
- 💡 **Context engineering by subtraction**: a projection of state beats replaying everything the model already saw.

The part worth sitting with: this reframes a chunk of "reasoning" cost as a harness-design bug. If your agent burns tokens every turn reconstructing what it already knew, that isn't intelligence you're paying for — it's amnesia. The [HF paper page](https://huggingface.co/papers/2612.05288) is a good companion to the paper.

Would you trade a few points of benchmark score for an agent that resumes cleanly after a crash? Most production systems should.
