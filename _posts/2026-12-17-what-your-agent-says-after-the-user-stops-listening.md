---
layout: post
title: "What Your Agent Says After the User Stops Listening"
date: 2026-12-17 14:05:10 +0000
categories: [research, conversational-ai, llm-ops]
source: hf-papers
source_id: "2612.11568"
discussion_url: https://huggingface.co/papers/2612.11568
source_url: https://arxiv.org/abs/2612.11568
---

Most of the work on multi-turn agents goes into making the model say more — richer context, longer memory, more tools. This paper argues the expensive failure is the opposite: the model says plenty, but the part the user actually needs is buried, and in nearly half of all turns it shows up before the reply even ends.

The authors frame it as a User Attention Prediction task and back it with a 40,375-turn benchmark drawn from real workflows. Two numbers are worth sitting with. Content that lands after the user's focus point gets under 1% proactive uptake — tokens nobody reads. And every LLM they tested scores below 46% top-1 at guessing where that focus is, with accuracy that doesn't track general capability. Bigger model, same blind spot.

What makes this a production problem rather than a curiosity is the intervention. Front-loading the predicted focus — same answer, reordered — cuts the number of dialogue turns and restores task completion. Capping how much a model dumps per turn, by contrast, degrades success and can collapse the collaboration outright. So the lever isn't brevity; it's ordering by relevance to *this* turn.

The fixes you'd reach for first don't move the needle much: user profiling, long-term memory, and personal-agent scaffolding all yield limited gains, and supervised fine-tuning buys partial signal at the cost of position shortcuts and catastrophic forgetting. For anyone running a virtual agent, that's a pointed reminder that an eval harness scoring answer correctness is measuring the wrong thing — a "correct" answer whose payload sits past the user's attention is still a failed turn.

The [arXiv paper](https://arxiv.org/abs/2612.11568) has the full task setup, and the [HF paper page](https://huggingface.co/papers/2612.11568) is collecting discussion.

Would front-loading predicted focus survive contact with a reranker-style latency budget, or does predicting attention every turn just move the bottleneck upstream?
