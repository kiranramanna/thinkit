---
layout: post
title: "The Coding Agent Harness Is a Cost Center, Not a Moat"
date: 2026-12-09 14:09:24 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.05657"
discussion_url: https://huggingface.co/papers/2612.05657
source_url: https://arxiv.org/abs/2612.05657
---

The result I can't stop thinking about from [this study](https://arxiv.org/abs/2612.05657): for a fixed model, which harness you run it in barely moves the success rate, but it swings the bill enormously. The authors call the gap the harness tax, and they measured it across eight models in three production harnesses — Claude Code, Codex, and Pi — on SWE-bench Lite and three Terminal-Bench variants. With one model on Terminal-Bench 4.0, Claude Code cost 2.1x what Pi did, with no statistically detectable difference in whether the task actually got solved.

Where does the money go? Not into capability. Most of the extra cost is the system prompt, tool definitions, and accumulated context that the harness re-sends on every single model call — including definitions for tools the model never calls. Pi, with only four tools, sits on the cost-success Pareto frontier on every benchmark. The ablations are the sharp part: turning on subagents in Codex raised cost 3.0x on Terminal-Bench 2.0 and bought nothing. Success rates differ across harnesses only rarely, and when they do it tends to trace to a system-level feature like handling large image inputs, not the scaffolding everyone argues about. The [HF paper page](https://huggingface.co/papers/2612.05657) has the per-component breakdown.

This inverts something I treat as settled in production agent work: we tune the model and quietly accept the harness as fixed overhead. The paper says the overhead is exactly where the waste lives, and it's measurable one component at a time. If your agent's per-task cost crept up last quarter, the honest first question isn't "which model" — it's how many tokens of tool definitions you re-send every turn for tools the model will never reach for. How much of your harness is paying rent without earning it?
