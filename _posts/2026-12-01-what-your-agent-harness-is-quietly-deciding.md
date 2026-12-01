---
layout: post
title: "What Your Agent Harness Is Quietly Deciding"
date: 2026-12-01 03:10:28 +0000
categories: [agentic-ai, llm-ops, ai-infrastructure]
source: hn
source_id: "50702171"
discussion_url: https://news.ycombinator.com/item?id=50702171
source_url: https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses
---

The model gets the headline, but [Maarten Grootendorst's visual guide to agent harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) makes the case I keep making at work: the scaffolding around a stateless model moves output quality as much as the model does. It reads real codebases — TinyAgent, Pi, OpenCode, Hermes, OpenClaw — instead of theorizing, and the interesting engineering is never the ReAct loop (TinyAgent's is under 20 lines).

- 🎯 **Context compaction is a budget decision** — Pi summarizing near 184k tokens while keeping the last 20k verbatim is a latency-and-recall tradeoff you measure, not guess.
- 🔧 **Tool design beats tool count** — a surgical `edit` over whole-file rewrites, or spilling a huge log to disk and passing only the last 2k lines, kills failure modes before they ever reach the model.
- 🧵 **Subagents earn their keep by discarding context** — read-only workers that return a summary keep the parent's window clean, which is the whole game at long horizons.
- 📂 **Session storage is architecture** — append-only JSONL with parent pointers (branching) versus SQLite (resume from another client) quietly defines what the product can do.
- ⚡ **Lazy skills mirror lazy retrieval** — Hermes reading only short YAML headers up front and fetching full instructions on demand is the same instinct as deferring the expensive retrieval in RAG until you know you need it.

The contrarian thread in the piece — and in the [HN discussion](https://news.ycombinator.com/item?id=50702171) — is that better models should need *less* scaffolding. I half-buy it: the plumbing shrinks, but the orchestration decisions (what to compact, when to spawn a subagent, which tool surface to expose) just move up a layer. Which part of your harness would survive a model upgrade untouched — and which part are you quietly betting won't change?
