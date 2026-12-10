---
layout: post
title: "Steering LLM Outputs Without Breaking the Good Ones"
date: 2026-12-10 03:05:06 +0000
categories: [research, llm-ops, rag]
source: hf-papers
source_id: "2612.11172"
discussion_url: https://huggingface.co/papers/2612.11172
source_url: https://arxiv.org/abs/2612.11172
---

Every guardrail you bolt onto a production LLM has a hidden tax: it also changes
answers that were already right. Refuse a few more unsafe prompts and you
quietly start refusing safe ones too; tighten faithfulness and you garble
responses that were already grounded.
[Q-Filtered Decoding](https://arxiv.org/abs/2612.11172) is interesting because
it treats that collateral damage as the thing to minimize, not an afterthought.

The framing is clean. You want to raise the rate of "successful" responses —
safe, faithful, correctly reasoned — but changing a response that would already
succeed can't raise that rate and only risks properties your criterion never
measured. So QFD, at each decoding step, drops candidate tokens whose
probability of leading to a successful generation falls below a threshold, and
that threshold is a knob on how much of the base model's already-good behavior
you promise to leave alone. It estimates those probabilities for every token at
once with a single matrix on the final hidden state — under 0.25% extra
parameters, base weights frozen, 99.7% of the base model's throughput. For
anyone running latency budgets, that last number matters as much as the quality
one.

The results are honest about the tradeoff: across math reasoning, contextual
faithfulness, and harmful-compliance tasks, QFD lifts success rates while
leaving 17-41% of already-successful generations untouched, where the baselines
that reach the same success rate leave under 4%. The
[HF paper page](https://huggingface.co/papers/2612.11172) has the per-task
breakdown. The contextual-faithfulness result is the one I'd watch for RAG — a
decode-time filter that improves grounding without retraining the generator is
exactly the kind of guardrail you can actually ship.

Most alignment work reports the win and buries the regression. What would our
eval dashboards look like if "responses we broke that were already fine" sat as
a first-class metric right next to the success rate?
