---
layout: post
title: "When Agent-to-Agent Trust Becomes the Attack Surface"
date: 2026-12-26 04:05:44 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.37946"
discussion_url: https://huggingface.co/papers/2612.37946
source_url: https://arxiv.org/abs/2612.37946
---

The sharp claim in [this paper](https://arxiv.org/abs/2612.37946) isn't that
prompt injection is dangerous — we knew that. It's that the per-agent defenses
we've been leaning on, FIDES and CaMeL, quietly stop working the moment you
wire two agents together. A payload that FIDES blocks inside a single agent
sails straight through when it crosses an agent boundary, because the
"untrusted" label doesn't survive the handoff. Anyone running a multi-agent
orchestration in production should sit with that for a second.

The failure is structural, not a bug. Inter-agent messages are trusted by
default, and that default trust is exactly what prompt infection exploits to
exfiltrate data or trigger tool calls nobody authorized. The obvious fix —
treat every inter-agent message as untrusted — does block the attack, but it
also kneecaps the collaboration that made you reach for a multi-agent design
in the first place. That tension is the actual problem, and most of our
orchestration frameworks haven't named it yet.

MASIF's answer is to carry taint across boundaries instead of dropping it: a
global variable store where untrusted content moves as opaque references,
attribute-based access control over those references, and trust-differentiated
routing so untrusted agents only ever reach a trusted one through a
schema-enforcing boundary. On their Massette benchmark — AgentDojo rebuilt for
propagation across up to four agents, clinical decision-support suite included
— attack-success falls to 0.6%, and to zero with a per-tool argument rule. The
[HF paper page](https://huggingface.co/papers/2612.37946) has the
model-by-model numbers.

The part I'd stress-test first: schema-enforcing boundaries are also a latency
and expressiveness tax. How much agent collaboration are we actually willing
to trade away to keep a trusted agent's context clean — and does any eval
harness we run today even measure that cost?
