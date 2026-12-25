---
layout: post
title: "When Agent Memory Should Be Code, Not Context"
date: 2026-12-25 04:05:29 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.38570"
discussion_url: https://huggingface.co/papers/2612.38570
source_url: https://arxiv.org/abs/2612.38570
---

Most agent memory today is advisory. You retrieve past traces, paste them into the context window, and trust the model to read them the way you intended. The [Memory as Program paper](https://arxiv.org/abs/2612.38570) argues that's the wrong abstraction — memory used that way only suggests what to do, without ever deciding whether an action is admissible or what it's actually worth.

MemAP's move is to express the control policy as executable programs configured by accumulated experience. Instead of hinting, the programs compute return-grounded action values, enforce admissibility constraints, and lean on novelty to drive exploration when there isn't enough return support to decide. That's a different posture than prompt-stuffing: it's deterministic control you can inspect, not interpretation you hope lands. The detail that matters for anyone running agents at scale is the retrieval behavior — as the memory store grows, contextual reuse degrades, while executing the same experience as a program held up, reaching twice A-MEM's Hit@5 at the largest scale they tested.

The headline WebArena numbers (61.9% with GPT-4o, 68.7% with GPT-5) are fine, but the result I'd actually act on is narrower: program-state adaptation beat dropping retrieved memories into the context. If you've watched an agent ignore a perfectly relevant precedent sitting three paragraphs up in its own prompt, you already know why that's compelling. The [HF paper page](https://huggingface.co/papers/2612.38570) has the ablations worth reading before you believe it. The open problem this hands you: who owns and debugs the symbolic memory layer when it quietly encodes a bad precedent? Context you can eyeball; a program state you have to instrument.
