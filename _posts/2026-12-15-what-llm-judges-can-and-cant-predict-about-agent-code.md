---
layout: post
title: "What LLM Judges Can and Can't Predict About Agent Code"
date: 2026-12-15 14:05:22 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.21234"
discussion_url: https://huggingface.co/papers/2612.21234
source_url: https://arxiv.org/abs/2612.21234
---

The useful result in [PreMortem](https://arxiv.org/abs/2612.21234) is a negative one: using an LLM judge to rank a coding agent's candidate changes doesn't actually save you time. Across 448 changes from frontier agents on 62 performance, ML, and GPU-kernel tasks, here's what twelve judges could and couldn't do.

- 🎯 **Prediction beats chance, barely.** Eleven of twelve judges clear chance at pointwise outcome prediction (within-task AUROC 0.60–0.73 given plans) — enough to notice, not enough to trust blindly.
- ⚠️ **Pairwise is where it breaks.** Separating a gain from a regression lands at 0.61–0.65 with plans; fold in near-ties and it collapses toward a coin flip (0.51–0.58).
- 🔍 **Diffs help, plans don't go far.** Judges do better seeing the actual code diff (up to 0.75 pairwise) than the plan — so the cheap, pre-execution signal is the weak one.
- 📊 **Recency bias is systematic.** All twelve favor changes built on earlier accepted ones, even when the earlier change was worse; feeding in measured task history mitigates it.
- ⚡ **More effort buys nothing.** Extra reasoning, web search, and judge ensembles produce no statistically significant gain — worth remembering before you bolt them onto your own eval harness.
- 💡 **Filtering beats ranking.** Ranking five candidates didn't reduce time-per-successful-improvement at all; pointwise filtering helps only when regenerating a replacement idea is cheap.

This maps straight onto how I think about LLM-as-judge in production: judges make decent gates and poor rankers, and reaching for them as rankers is exactly where eval budgets go to die. The [HF paper page](https://huggingface.co/papers/2612.21234) has the full pointwise/pairwise/listwise breakdown. If a judge can't reliably separate your gains from your regressions, is it an evaluator — or just another expensive opinion in the loop?
