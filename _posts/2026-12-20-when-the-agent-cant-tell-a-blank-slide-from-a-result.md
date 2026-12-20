---
layout: post
title: "When the Agent Can't Tell a Blank Slide From a Result"
date: 2026-12-20 03:09:28 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.25628"
discussion_url: https://huggingface.co/papers/2612.25628
source_url: https://arxiv.org/abs/2612.25628
---

Most agent benchmarks score whether the agent reached the right answer. FEAL scores something I find far more operationally useful: whether the agent noticed its evidence was garbage before it answered.

The setup in [FEAL: The First Exam for Agentic Laboratories](https://arxiv.org/abs/2612.25628) is a lab agent that picks measurements within a fixed budget, reads the instruments, and then decides whether to report a result, investigate further, or stop and ask for help. The experiments are built from real recorded instrument data contributed by working labs, and scientists who ran the originals define what a successful run even looks like (the writeup and discussion live on the [HF paper page](https://huggingface.co/papers/2612.25628)). The canonical failure the authors open with is an agent counting cells that reports zero from a blank microscope image — never checking whether the stain worked.

That example is the whole point. Across 90 experiments, roughly half of the classified model failures weren't wrong reasoning — they were agents misreading their own measurements: mistaking artefacts for signal, drawing conclusions from too little evidence. A separate audit found 6.4% of runs committed outright safety violations. Even the strongest model aced only 15 of 90 task families.

This is the gap every agent eval harness I've built eventually slams into. We over-index on task success and barely measure evidence hygiene — does the agent know when its own tool output is unreliable? A retrieval agent that answers confidently from an empty result set is the cell-counter in a different costume. FEAL is wet-lab-specific, but the axis it measures — evidence-grounded state, informative-measurement selection, safe stopping — ports straight to any tool-using agent.

If half your agent's failures are it trusting bad inputs, the fix isn't a smarter model — it's an eval that rewards knowing when to stop. How many of your agent's wins would survive that test?
