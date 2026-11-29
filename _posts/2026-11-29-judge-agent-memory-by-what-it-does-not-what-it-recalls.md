---
layout: post
title: "Judge Agent Memory by What It Does, Not What It Recalls"
date: 2026-11-29 14:05:36 +0000
categories: [agentic-ai, rag, llm-ops, research]
source: hf-papers
source_id: "2611.28231"
discussion_url: https://huggingface.co/papers/2611.28231
source_url: https://arxiv.org/abs/2611.28231
---

Most agent-memory benchmarks quietly test the wrong skill: they hand the agent a question and check whether it recalls the fact. Real work rarely asks so politely. [This evaluation](https://arxiv.org/abs/2611.28231) leans on DolphinBench, which scores whether an agent infers an implicit need — which channel to post an update in, say — from earlier context and then actually uses it in a tool call.

- 🎯 Action over trivia: all 600 tasks are validated as unsolvable without the history, a solvability check most memory benchmarks never bother to run.
- 📊 The memory system under test clears 83.83% of tasks in six iterations or fewer; the benchmark authors' own strongest run landed at 70.67% while being allowed up to sixty.
- ⚡ The Pareto is the real story, not the top-line accuracy — roughly a sixth of the cost and a ~15s median latency. Accuracy you can't afford at QPS isn't accuracy.
- ⚠️ One caveat worth saying out loud: the base model differs between the runs, so this compares whole systems, not memory layers in isolation. I'd want the base held fixed before pinning the gap on memory.
- 💡 "Information-theoretic relevance ranking" over stored memories is reranking wearing a lab coat — the same retrieval discipline we already pour into RAG, pointed at the agent's own history.

The [HF paper page](https://huggingface.co/papers/2611.28231) has the full table. If your agent-memory numbers don't print cost and iteration count right next to accuracy, do you actually know which system is better — or just which one was allowed to try the hardest?
