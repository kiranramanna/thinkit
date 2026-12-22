---
layout: post
title: "When the Benchmark Counts a Right Answer as Wrong"
date: 2026-12-22 14:05:44 +0000
categories: [research, rag, llm-ops]
source: hf-papers
source_id: "2612.33656"
discussion_url: https://huggingface.co/papers/2612.33656
source_url: https://arxiv.org/abs/2612.33656
---

Between 58.9% and 92.6%. That's the share of retrieved code an LLM judge calls relevant but the benchmark's gold labels never marked as positive, across a six-benchmark audit in [Hidden Positives](https://arxiv.org/abs/2612.33656). The problem is structural: code has many valid implementations of the same intent, the benchmark labeled one, and every other correct retrieval gets scored as a miss. Your retriever looks worse than it is — and worse, the penalty lands unevenly across models, so cross-model comparison turns into noise.

This is the eval failure mode I worry about most in RAG, and it isn't specific to code. Any retrieval task where several passages legitimately answer the query — which is most enterprise RAG — has the same sparse-gold problem hiding in it. You tune a reranker, the metric barely moves, and you conclude the reranker is weak when the real issue is that the benchmark can't see the correct chunks it never labeled. The authors' fix is a single LLM judge re-annotating each model's top-10 under one fixed prompt, which at least makes the comparison consistent.

I'd be careful calling that ground truth, though. Swapping a frozen gold set for a judge model's verdict trades label sparsity for judge bias — you've made the eval consistent, not correct, and the judge's own failure modes now sit inside your leaderboard. The payoff that's harder to argue with is the training one: feed the same relabeling idea into data construction, and their 0.5B embedding model beats prior open code embeddings up to 8B, with the 7B model up 4.6 MRR@10 points. The [HF paper page](https://huggingface.co/papers/2612.33656) has the MegaCode details — 193M curated pairs. Before you trust your next retrieval eval, how many of your "misses" are actually correct answers your gold labels forgot?
