---
layout: post
title: "When a Search Agent Writes Its Own Curriculum"
date: 2026-12-19 14:08:30 +0000
categories: [agentic-ai, rag, research]
source: hf-papers
source_id: "2612.28290"
discussion_url: https://huggingface.co/papers/2612.28290
source_url: https://arxiv.org/abs/2612.28290
---

The interesting thing in [Cirrus-Search-35B](https://arxiv.org/abs/2612.28290) isn't the benchmark line — a 35B model hitting 85.6% on BrowseComp is nice, but the leaderboard will move again next week. It's how they got the training data: the agent writes its own curriculum.

The loop is the part worth stealing. They build a local corpus of 645M documents that approximates live web search, then synthesize questions from evidence graphs over hyperlinked Wikipedia articles — using the agent's own searches to gauge difficulty and keep the questions hard as the policy improves. Easy questions from a high-throughput screening pass seed the SFT cold start; a verification loop that checks each clue against its source feeds the harder RL rounds. Accuracy climbs 46.8% → 69.6% → 73.1% as the policy and the question generator take turns improving each other.

What actually transfers to production isn't the training run — most of us aren't doing asynchronous RL on a 35B base. It's the reward design. Their outcome-gated reward credits only correct answers, then scores them on how fully the final report covers graph-derived claims and how well context compression preserved the supporting evidence. That's a direct answer to a problem every RAG-agent team has: how do you score an agent that gathered the right evidence and then threw half of it away during compression? Most eval harnesses only diff the final answer string. Rewarding claim coverage and compression fidelity as separate signals is exactly what I'd want in my own harness, independent of whether I ever train against it.

The [HF paper page](https://huggingface.co/papers/2612.28290) has the multi-agent variant numbers too. If your search agent's evals still bottom out at exact-match on the final answer, this is a sharper lens to borrow.
