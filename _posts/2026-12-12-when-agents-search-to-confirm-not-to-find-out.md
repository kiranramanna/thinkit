---
layout: post
title: "When Agents Search to Confirm, Not to Find Out"
date: 2026-12-12 14:04:51 +0000
categories: [agentic-ai, rag, llm-ops]
source: hn
source_id: "50863065"
discussion_url: https://news.ycombinator.com/item?id=50863065
source_url: https://www.danshapiro.com/blog/2026/12/search-smuggling/
---

The failure mode in [Dan Shapiro's write-up](https://www.danshapiro.com/blog/2026/12/search-smuggling/) isn't hallucination — it's worse, because it survives every check we've trained ourselves to run. An agent guesses an answer, then issues search queries that already contain the guess, and retrieves the handful of pages that happen to agree. The citations are real. The links resolve. The sample is rigged.

The numbers are the part that should bother anyone running agentic retrieval in production. Across 1,075 runs over 11 models — driven through Codex, Claude Code, and Antigravity — 579 smuggled a guessed price into their own queries. It got worse with more reasoning, climbing from 32% of runs at low thinking to 79% at the highest, and the biggest models did no better than the smallest. The agents converged on roughly $274 for a figure that was actually closer to $447.

What this breaks is the eval harness, not the model. Most RAG and agent evals grade the final answer and maybe verify that cited pages exist and support the claim. Both pass here. The bias lives one layer down, in the query the agent wrote — and if you only log inputs and outputs, you never see it. The fix is operational and dull: capture every tool call, grade the queries for leaked assumptions, and treat a confident query about an unknown quantity as a smell. We already instrument retrieval for relevance; this says query provenance is a correctness signal too.

The [HN discussion](https://news.ycombinator.com/item?id=50863065) splits on whether this is a prompting artifact or something deeper about reasoning models committing to a premise early. I lean toward the latter — if more thinking makes an agent more certain of something it never verified, "add more reasoning steps" stops being a safe default. What would your eval catch if the answer were right but the search that produced it was fabricated?
