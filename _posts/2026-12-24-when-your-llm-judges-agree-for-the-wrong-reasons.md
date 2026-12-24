---
layout: post
title: "When Your LLM Judges Agree for the Wrong Reasons"
date: 2026-12-24 04:05:15 +0000
categories: [llm-ops, research]
source: hf-papers
source_id: "2612.36354"
discussion_url: https://huggingface.co/papers/2612.36354
source_url: https://arxiv.org/abs/2612.36354
---

If you run a panel of LLM judges and read their agreement as a quality signal, this paper is a direct warning: judges agreeing with each other is not evidence they agree with people.

The [arXiv paper](https://arxiv.org/abs/2612.36354) looks at six judges across seven benchmarks — chatbot preferences, summarization, machine translation — and finds the judges correlate more tightly with one another than with human raters. The interesting move is methodological. They borrow Spearman's correction for attenuation, strip out the independent noise between human raters, and define a Shared Judge Divergence Percentage (SDP): how much of the variance judges share is *not* explained by human preference. On five of seven benchmarks, SDP lands between 19% and 48%. That is a large slice of consensus that comes from shared bias, not shared correctness.

The part that should worry anyone shipping evals: they tried five common mitigations — the usual prompt-level and panel-composition fixes — and none reliably cut shared divergence. Some made it worse. A few improved human agreement while leaving the shared bias untouched, which is the real trap. You tune the panel to match humans on a benchmark, your correlation number climbs, and the correlated error is still sitting there, invisible.

In production this reframes what "the judges agreed" means in a regression report. Inter-judge agreement has been quietly doing double duty as a cheap proxy for ground truth. If a fifth to a half of that agreement is shared bias, a panel can wave through a model change that humans would have flagged — and it reads as consensus. The practical takeaway from the [HF paper page](https://huggingface.co/papers/2612.36354) is to track two numbers, not one: agreement with humans *and* shared judge divergence.

So here is the question I am sitting with: if diversifying the panel does not help, is the fix ensembling judges at all, or periodically re-anchoring the whole panel against a small human-rated set you refuse to train on?
