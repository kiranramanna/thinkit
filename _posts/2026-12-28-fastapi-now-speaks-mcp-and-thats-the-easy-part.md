---
layout: post
title: "FastAPI Now Speaks MCP, and That's the Easy Part"
date: 2026-12-28 15:10:45 +0000
categories: [agentic-ai, ai-infrastructure, llm-ops]
source: hn
source_id: "51086720"
discussion_url: https://news.ycombinator.com/item?id=51086720
source_url: https://fastapi.tiangolo.com/tutorial/mcp/
---

The headline feature in [FastAPI's new MCP tutorial](https://fastapi.tiangolo.com/tutorial/mcp/) is almost too easy to be interesting: `app.mcp()` spins up a FastMCP server at `/mcp`, you decorate a function with `@mcp.tool`, and the docstring plus type hints become the tool schema an agent reads. Stack `@mcp.tool` on top of `@app.get(...)` and one function serves both a REST route and an agent. That's the right ergonomics — tool definitions shouldn't be a second codebase.

The part worth slowing down on is the security note, because it inverts an assumption every FastAPI team has baked in. The docs are blunt that "anyone who can reach the MCP server can call its tools," and that FastAPI dependencies — including global ones — don't apply to MCP tools. So the `Depends()`-based auth guarding your HTTP routes simply isn't there on the MCP side; a tool is callable unless you protect the server separately with a FastMCP auth provider. Years of middleware and dependency wiring that teams treat as the security perimeter evaporates the moment the same function is exposed as a tool. The `MCPDepends` escape hatch lets a parameter resolve correctly on both sides, but you have to know to reach for it.

This is the real cost of making every API agent-addressable: the threat model changes from "authenticated user hitting a documented endpoint" to "an LLM improvising calls against whatever you exposed." Auto-generating tools from existing routes is convenient and, in enterprise settings, exactly how you leak a privileged operation you forgot was mounted. The [HN discussion](https://news.ycombinator.com/item?id=51086720) is already circling the naming and the auth story more than the feature itself.

My bet: the teams that adopt this fastest will be the ones that re-audit authorization per tool, not per route — and the ones that don't will find out when an agent calls something no human was supposed to.
