---
layout: post
title: "The Gap Between a Human Preference and a Usable Eval"
date: 2026-12-03 03:10:19 +0000
categories: [llm-ops, research]
source: hf-papers
source_id: "2612.02431"
discussion_url: https://huggingface.co/papers/2612.02431
source_url: https://arxiv.org/abs/2612.02431
---

The quiet problem with LLM evaluation is not collecting human judgments — it is that a pile of "A is better than B" calls does not hand you an evaluator you can run tomorrow on new outputs. The [EvalOpt paper](https://arxiv.org/abs/2612.02431) is about closing exactly that gap: it evolves an evaluator from human feedback while leaving the base model's weights frozen, so what improves is the evaluation procedure, not another round of fine-tuning.

Two choices stand out to me. First, disagreement-based preference mining — instead of sampling feedback at random, it spends the human's limited labels where the current evaluator is most likely to be wrong, and that alone beats random sampling by 1.8 points at the same budget. Second, depth-first evolution: it keeps pushing a promising revision direction until diagnostics say to stop, while failed candidates still inform the next revision rather than getting discarded. Across 19 domains it reaches 69.6% held-out decisive-pair accuracy, 8.0 points over the seed evaluator and 5.5 over GEPA under matched feedback and search budgets. Blinded judges preferred EvalOpt-guided outputs about 60% of the time, whether the evaluator drove critique-based refinement or reward-based training. The [HF paper page](https://huggingface.co/papers/2612.02431) has the domain-level splits.

What makes this land for me is that it treats the evaluator as a first-class artifact with its own optimization loop — which is how eval already works in practice, except by hand. Your judge drifts, your criteria sharpen as you grade, and you patch the rubric manually. EvalOpt automates that patching and, more usefully, spends scarce feedback where the evaluator is weakest. If your eval harness is still a static LLM-as-judge prompt you wrote six months ago, how would you even know it has gone stale?
