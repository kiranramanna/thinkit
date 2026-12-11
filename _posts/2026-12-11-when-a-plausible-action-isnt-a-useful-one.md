---
layout: post
title: "When a Plausible Action Isn't a Useful One"
date: 2026-12-11 03:05:45 +0000
categories: [agentic-ai, research, llm-ops]
source: hf-papers
source_id: "2612.11711"
discussion_url: https://huggingface.co/papers/2612.11711
source_url: https://arxiv.org/abs/2612.11711
---

The failure mode in computer-use agents is rarely that the model can't propose
a sensible next click — it's that a plausible action and a progress-making
action are different things, and most agents can't tell them apart at decision
time. [Action Decision Models](https://arxiv.org/abs/2612.11711) go straight at
that gap. A teacher with privileged lookahead compares short continuations of
competing actions and labels which one actually moved the task forward; a
student then learns those preferences from the current observation and
interaction history alone, no lookahead at inference.

The numbers are solid but not the headline for me: over 5% mean task-success
gains with local browsers, 7.2% under stealth browsers, about 10% on
WebVoyager, and Qwen3.5-9B SFT reaching 60.1% on OSWorld-Verified. The detail I
keep coming back to is that a 4M-parameter decision head matches a 4B decoder's
web success at roughly 40% fewer system FLOPs. That's the operationally
interesting part — the thing deciding *which* action is a separable, cheap
component, not another full forward pass of a big model.

That reframes the cost math for anyone running agents in production. The
expensive part of orchestration is usually re-invoking the large model to
compare branches during retries and fallbacks; a small reusable preference head
you can run at test-time scaling, and also recycle for offline preference
training and online RL, is a far better place to spend the budget. The
[HF paper page](https://huggingface.co/papers/2612.11711) has the full
breakdown across the three web benchmarks.

If the decision of which action to take can be factored out into a 4M-parameter
head, how much of what we call "agent reasoning" is really just action
selection wearing a bigger model's clothes?
