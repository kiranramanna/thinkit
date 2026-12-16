---
layout: post
title: "When Agentic RL Plateaus, Rewrite the Tasks"
date: 2026-12-16 03:09:53 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.21970"
discussion_url: https://huggingface.co/papers/2612.21970
source_url: https://arxiv.org/abs/2612.21970
---

Most agentic RL setups quietly waste half their training budget, and the cause is boring: a fixed task pool. [ArtRL](https://arxiv.org/abs/2612.21970) names the failure mode precisely — as the policy gets better, the tasks it already solves go trivial and the ones out of reach stay unsolved. A task that returns the same reward every rollout, whether that's always-1 or always-0, carries no gradient worth the compute. The pool decays into dead weight while the loss curve flattens and everyone blames the reward model.

ArtRL's move is to adapt each task's difficulty online instead of treating the task set as a constant. Mastered tasks get rewritten harder; unreachable ones get softened toward the policy's actual frontier, so every item keeps sitting in the band where the rollouts still disagree. That's curriculum learning, except the curriculum is regenerated from the current policy's behavior rather than hand-ordered up front — which is the only version that survives contact with a model that's changing under you.

The production lens is what makes this interesting to me, not the benchmark line. If you're running agentic RL on tool-use or long-horizon coding traces, your real bottleneck is rarely the algorithm — it's that you can't author enough well-calibrated tasks to keep a 100B-parameter policy challenged for a full run. A system that edits task difficulty from live rollouts is effectively a data-generation loop, and it needs the same scaffolding any data loop needs: a verifier that confirms a rewritten task is still solvable and still correct, plus enough logging to catch the rewrite drifting into nonsense. The [HF paper page](https://huggingface.co/papers/2612.21970) has the method breakdown.

The open question is whether the rewriter stays honest under its own optimization pressure. The moment "make this harder" is itself a learned signal, you've built a second policy that can reward-hack the first — and nobody's eval harness is watching that one yet.
