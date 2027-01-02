---
layout: post
title: "The Real 2026 Unlock Wasn't Tools, It Was Holding the Goal"
date: 2027-01-02 04:05:14 +0000
categories: [agentic-ai, llm-ops, enterprise-ai]
source: hn
source_id: "51154827"
discussion_url: https://news.ycombinator.com/item?id=51154827
source_url: https://simonwillison.net/2027/Jan/1/2026-in-llms/
---

Simon Willison's [2026 year-in-review](https://simonwillison.net/2027/Jan/1/2026-in-llms/) lands on "tools in a loop" as the year's defining pattern, and the framing is right — but the phrase undersells where the hard part actually sits. Calling a tool was solved a long time ago. What separates an agent you can put in front of a user from a slick demo is whether it still knows what it was trying to do on turn 40. Goal persistence, not tool syntax, is where production agents live or die.

His progression from agent-class to goal-class to imagination-class models maps cleanly onto what I watch for in an eval harness. The capability jump that matters operationally isn't the benchmark number — it's how a model degrades when the goal is underspecified. Does it ask a clarifying question, brute-force its way through, or quietly wander off and confidently finish the wrong task? That last failure mode is the expensive one, because nothing throws an error and the run looks successful right up until a human reads the output.

Willison keeps circling the open problem I spend most of my time on: who verifies what the agent produced. A "software factory" where humans neither write nor read the code is a tidy way to ship an unbounded liability. In enterprise AI the eval harness and the guardrails are the actual product; the agent is just the thing they contain. The [HN discussion](https://news.ycombinator.com/item?id=51154827) splits on exactly that axis — people cheering throughput on one side, people asking who signs off on the output on the other.

My bet for 2027: the teams that win won't be the ones with the most capable agents. They'll be the ones whose verification budget grew as fast as their token budget.
