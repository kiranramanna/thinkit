---
layout: post
title: "When Your Agent Leaves the Greenhouse, It Falls Over"
date: 2026-12-21 03:05:42 +0000
categories: [research, agentic-ai, llm-ops]
source: hf-papers
source_id: "2612.28863"
discussion_url: https://huggingface.co/papers/2612.28863
source_url: https://arxiv.org/abs/2612.28863
---

The number that should worry anyone shipping agents is 99 to 48. [TwinEnv-Bench](https://arxiv.org/abs/2612.28863) takes nine frontier models that pass 99% of scripting, systems, and data-engineering tasks in a clean "greenhouse" container, then changes one variable about the host — and end-to-end pass rate collapses to 48%, with strict three-run reliability down at 34%. The agents don't adapt; they fail the same way every time, and more than half of probed failures never translate an observed host constraint into code that respects it.

This is the eval gap I actually care about. Most agent harnesses are tuned and measured inside permissive, uniform sandboxes — exactly the environment production never hands you. The uncomfortable finding is that the obvious fix, a task-agnostic pre-flight prompt telling the agent to inspect its environment, is a workaround and not a cure: it buys up to 29.5 points on the hard cases while taxing you 62–149% more tokens and degrading strong models on the easy shifts by nearly 12 points. We've all reached for the prompt band-aid; this quantifies why it ages badly.

The authors argue environment exploration has to be baked into the policy during post-training — they float OS-level domain randomization — rather than bolted on at the harness. That matches what I see operationally: resilience you add in the prompt layer is resilience you pay for on every single call, and it's the first thing to break under a different scaffold. Read the [HF paper page](https://huggingface.co/papers/2612.28863) alongside the [arXiv abstract](https://arxiv.org/abs/2612.28863), then go check whether your own agent evals run anywhere other than the one container they were built in. If they don't, your 99% is a greenhouse number.
