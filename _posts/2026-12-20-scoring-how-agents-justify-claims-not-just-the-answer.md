---
layout: post
title: "Scoring How Agents Justify Claims, Not Just the Answer"
date: 2026-12-20 14:11:31 +0000
categories: [research, agentic-ai, llm-ops]
source: hf-papers
source_id: "2612.25928"
discussion_url: https://huggingface.co/papers/2612.25928
source_url: https://arxiv.org/abs/2612.25928
---

The hard part of evaluating an autonomous agent isn't scoring the answer — it's that in real open-ended work there often isn't a single right answer, only conclusions an analysis does or doesn't entitle you to. [Codar-Bio-Bench](https://arxiv.org/abs/2612.25928) leans into that directly: 20 bioinformatics studies where agents pick and run an analysis in a sandbox, then submit a report, figures, and source tables, and a multimodal judge grades the work against 347 research criteria, checks the plots against their underlying data, and verifies quotations from the execution logs.

The result that should bother anyone running agent evals: aggregate scores alone can't tell you whether the agent actually did the validation it claimed. Of 160 runs, 120 scored at least 70, but only 95 also met the strict-pass validation bar. Reproducibility trailed question framing by nearly 47 points; figure legibility trailed chart selection by almost 30. In other words, agents are much better at looking rigorous than at being reproducible — and a single headline number launders that gap away.

This is the same wall I keep hitting with production eval harnesses. An LLM-as-judge that grades the final answer rewards confident, well-framed output and silently passes work that wouldn't survive a rerun. What this benchmark does right is split process from outcome from resource use, and check the receipts — figures against sources, quotes against logs — instead of trusting the agent's own summary. That's expensive, and it's a lot closer to a real review than any single-score leaderboard. The [HF paper page](https://huggingface.co/papers/2612.25928) has the full breakdown. If your agent eval can't distinguish "got the right answer" from "did the work to earn it," what exactly is a high score telling you?
