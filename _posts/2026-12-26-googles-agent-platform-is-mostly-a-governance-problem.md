---
layout: post
title: "Google's Agent Platform Is Mostly a Governance Problem"
date: 2026-12-26 04:05:44 +0000
categories: [agentic-ai, enterprise-ai, llm-ops]
source: hn
source_id: "51051727"
discussion_url: https://news.ycombinator.com/item?id=51051727
source_url: https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/
---

The headline says "ADK and MCP," but
[Google's writeup](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)
is really a governance story wearing an architecture costume — and the
governance is the part worth copying.

- 🎯 **One entry boundary, not per-agent auth.** 100+ data sources, a dozen
  systems, and a single IAM guardrail at the front door. Teams that bolt auth
  onto each agent separately end up with a mesh nobody can reason about.
- 🔍 **Concept-first routing beats text-to-SQL.** The orchestrator is made to
  call a business-concept tool *before* it generates any SQL. That ordering is
  the line between an agent that answers and one that confidently invents a
  join.
- 📊 **Auditability is a first-class output.** Every insight ships with its
  source table, snapshot date, and the exact document clause. In enterprise
  AI, that provenance isn't a nice-to-have — it's whether anyone is allowed to
  act on the answer at all.
- ⚡ **One semantic layer for humans and coding agents.** The same MCP surface
  feeds operations teams and IDE coding agents. Build two and they drift
  within a quarter.
- ⚠️ **The payoff was boring and real.** Weeks in, it caught a multi-unit
  chiller shortfall before a campus build. With 9-to-12-month lead times on
  heavy gear, catching that early is the whole point, not a demo.

The [HN thread](https://news.ycombinator.com/item?id=51051727) argues over
whether any of this needed agents at all. Fair question — but I'd flip it: if
your retrieval layer can't name the table and the snapshot date behind an
answer, does bolting an agent on top make it more correct, or just faster to
be wrong?
