---
layout: post
title: "When 'Forgotten' Facts Are Just One Fine-Tune Away"
date: 2026-12-10 14:05:04 +0000
categories: [llm-ops, enterprise-ai, research]
source: hf-papers
source_id: "2612.05870"
discussion_url: https://huggingface.co/papers/2612.05870
source_url: https://arxiv.org/abs/2612.05870
---

The compliance story a lot of teams tell themselves is that machine unlearning *removes* sensitive facts from a model. [The Erasure Index](https://arxiv.org/abs/2612.05870) takes that claim apart with a simple ratio: how many steps it takes to relearn a forgotten fact, divided by how many steps the model needed to learn an invented one in the first place. If relearning is cheap, the knowledge was never gone — it was hidden.

The numbers are not reassuring. Across three model families, six unlearning methods, and three factual QA benchmarks, checkpoints that "forget cleanly" relearn those facts in 16–31% of the steps a model trained without them needs. Training on half the forgotten set restores part of the other half. One checkpoint's recall on a supposedly forgotten fact jumped from 0.08 to 0.78 just by repeating the question. Of 24 configs that forgot perfectly at every seed, 15 relearned faster than a brand-new invented fact — and the few that resisted did so because the optimizer was diverging, not because anything was actually erased.

This matters for anyone who has written "we can unlearn it later" into a governance or PII-handling design. Unlearning as currently practiced is suppression, not deletion, and the benchmark that says the fact is gone is measuring the wrong thing — the same way a surface metric hides a latency regression nobody budgeted for. The Erasure Index is exactly the kind of adversarial check I'd want in an eval harness before any unlearning step ships: don't ask "does the model still answer?", ask "how little does it cost an attacker to make it answer again?" The [HF paper page](https://huggingface.co/papers/2612.05870) has the per-method breakdown if you want to see which approaches hold up least.

Would you sign a data-deletion attestation on a model whose "forgotten" facts come back in a fifth of the training steps?
