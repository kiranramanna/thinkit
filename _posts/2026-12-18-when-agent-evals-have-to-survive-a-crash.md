---
layout: post
title: "When Agent Evals Have to Survive a Crash"
date: 2026-12-18 14:05:00 +0000
categories: [research, llm-ops, agentic-ai]
source: hf-papers
source_id: "2612.28044"
discussion_url: https://huggingface.co/papers/2612.28044
source_url: https://arxiv.org/abs/2612.28044
---

Most agent eval harnesses I've worked with quietly assume the happy path: the run finishes. [Ageval](https://arxiv.org/abs/2612.28044) is built on the opposite assumption — that when a single agent task stretches over hours, something will crash, and your evaluation infrastructure has to survive it without throwing away the trajectory.

Two design choices stand out. First, it decouples the pieces that production teams always end up tangling together: task logic, the harness, the execution environment, and model config live in separate programmable scripts and declarative plugin slots, with component contracts validated and configs locked before a run starts. That's the gap between an eval you can trust across model swaps and one where you're never sure whether the harness or the model changed under you. Second, it pairs activity logs with file snapshots so a run can recover from an interruption, branch from the same progress point, or replay a terminal action — instead of restarting from zero.

The numbers make the case. At a 10% request-fault rate, task completion hit 75.6% versus 33.3% and 37.8% for the two from-scratch rerun baselines, and paired token usage dropped 14.6–42.8% under fixed crash depths. Their run across seven frontier models and five benchmark categories also found that rankings and resource efficiency flip depending on task type — the quiet argument against any single-number agent leaderboard.

If you operate long-horizon agents, the durability story is worth stealing even if you never adopt the framework. Re-running a two-hour agent task from zero because one tool call timed out isn't just slow — it wrecks your eval economics and tempts you to shrink the test set until it stops being honest. The [HF paper page](https://huggingface.co/papers/2612.28044) has the full breakdown.

The real question this raises for me: once evals checkpoint and resume like this, do we stop reporting a single pass rate and start reporting cost-to-complete under a fault budget instead?
