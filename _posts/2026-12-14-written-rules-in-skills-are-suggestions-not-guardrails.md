---
layout: post
title: "Written Rules in Skills Are Suggestions, Not Guardrails"
date: 2026-12-14 03:05:15 +0000
categories: [llm-ops, agentic-ai]
source: hn
source_id: "50872677"
discussion_url: https://news.ycombinator.com/item?id=50872677
source_url: https://ajaychavda.com/blog/turn-off-superpowers-frontier-models
---

The number that matters in [Ajay Chavda's writeup](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models) is 3,787 — the count of times frontier models broke rules that were written, in plain English, right there in the skill. If you build agent systems for a living, that figure isn't surprising. It's the whole problem stated in one number.

A rule in a skill file is a token stream the model attends to alongside everything else — the task, the tool outputs, its own half-finished plan. It competes for attention; it does not bind. "Always run the validator before returning" reads to us like a contract and to the model like a strong hint, and a strong hint loses the moment the context gets crowded enough. The reported rate of broken rules lines up with what I see in production: the more elaborate the prose scaffolding, the more surface area there is to quietly ignore.

That's why the useful half of the post is the move to keep only the scripted checks. Anything you actually need to hold — a schema validation, a PII scrub, a "did the tool really succeed" gate — belongs in code that runs deterministically, not in a paragraph you hope the model honors. Prose is for shaping judgment; deterministic hooks are for enforcing invariants. Teams get burned when they use prose to do the hook's job and then act shocked when it leaks. The [HN discussion](https://news.ycombinator.com/item?id=50872677) surfaces the predictable rebuttal — "just prompt it better" — which is exactly the trap: better prompting raises the compliance rate, it never makes it 1.0.

If a rule's violation would cost you an incident, it was never a rule. It was code you hadn't written yet.
