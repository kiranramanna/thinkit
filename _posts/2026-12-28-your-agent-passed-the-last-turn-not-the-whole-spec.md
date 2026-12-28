---
layout: post
title: "Your Agent Passed the Last Turn, Not the Whole Spec"
date: 2026-12-28 15:10:45 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.41291"
discussion_url: https://huggingface.co/papers/2612.41291
source_url: https://arxiv.org/abs/2612.41291
---

The number that should bother anyone shipping agents is buried near the end of [3DGameAgentBench](https://arxiv.org/abs/2612.41291): of 53 builds that passed every final-turn test, 25 still failed at least one earlier requirement that was supposed to still hold. The agents didn't regress on the task you just asked for — they regressed on the task you asked for three turns ago and never retracted. If your eval only checks the latest request, you'd have scored all 53 as green and shipped a quarter of them broken.

This is the multi-turn evaluation gap, and it's not specific to building 3D games. Any agentic system that edits a living artifact across a conversation — a config, a retrieval pipeline, a service — accumulates a spec that is the sum of every request still in force, minus the ones explicitly withdrawn. Testing only the newest instruction misses silent breakage; replaying every old test penalizes the agent for changes the user actually wanted. The benchmark's answer is to let the request history decide which behaviors are live for each saved build and what each test should expect. That's exactly the bookkeeping most of us skip because it's tedious, and it's exactly where regressions hide.

The leaderboard consequence is the part I'd put in front of anyone picking an agent off a benchmark: among 25 configurations, the top two swapped places once earlier-requirement tests were added. Single-turn eval doesn't just under-measure — it can rank the wrong system first. Across 529 requests over 65 games, the [HF paper page](https://huggingface.co/papers/2612.41291) frames this as game-dev tooling, but the real deliverable is a harness design: derive the active spec from the dialogue, then test against that, not against the last thing said.

So how many of our "the agent fixed it" demos would survive a replay of everything we asked for before?
