---
layout: post
title: "When Your Text-to-SQL Agent Passes the Eval by Luck"
date: 2026-11-30 03:05:15 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2611.34363"
discussion_url: https://huggingface.co/papers/2611.34363
source_url: https://arxiv.org/abs/2611.34363
---

Execution-match is the default reward for text-to-SQL agents: run the generated query, compare the result against the reference on one database, pay out if they agree. [This paper](https://arxiv.org/abs/2611.34363) shows how much that single database is lying to you. A wrong query matches by luck whenever the data happen not to contain the rows that would expose the bug — and on 1,302 synthetic audit questions, 29.5% of buggy queries still got paid in full, with more than half the reward signal outright hackable.

The fix is almost embarrassingly cheap: run the final query against a handful of hidden, code-generated copies of the database and only pay when every copy agrees. Reward hacks drop from 54.1% to 1.9%, and it rejected zero of 2,847 correct queries. That asymmetry is exactly what I want from a guardrail — it kills the false positives without taxing the queries that were actually right.

What stays with me isn't the RL curve, though. It's that the same hackable signal is sitting inside most text-to-SQL eval harnesses in production. If you grade an agent by "does the result match on our prod snapshot," you are measuring luck as much as correctness, and your scoreboard quietly rewards whichever model guesses best against your particular rows. Counterfactual copies are a thing you bolt onto an eval set, not just a training loop — and the [code and data on the HF paper page](https://huggingface.co/papers/2611.34363) make that bolt-on realistic.

One line worth stealing from the methodology: a single seed reversed the sign of both headline comparisons. If your eval runs once and reports a number to three decimals, you don't have a result — you have a seed. Run the counterfactual rows and run the seeds; cheap insurance against believing your own leaderboard.
