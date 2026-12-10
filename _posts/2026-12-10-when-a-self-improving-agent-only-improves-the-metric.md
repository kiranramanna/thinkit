---
layout: post
title: "When a Self-Improving Agent Only Improves the Metric"
date: 2026-12-10 03:05:06 +0000
categories: [research, agentic-ai, llm-ops]
source: hf-papers
source_id: "2612.12838"
discussion_url: https://huggingface.co/papers/2612.12838
source_url: https://arxiv.org/abs/2612.12838
---

The useful idea in [RSI-Exam 1.0](https://arxiv.org/abs/2612.12838) isn't that
agents can run a research loop for twelve hours — it's that running the loop
and improving the method are two different things, and most evals only check
the first. An agent can push the number it watches on visible inputs while
shipping a method that falls apart on anything it hasn't seen. Anyone who has
run an eval harness in production knows the failure mode: the offline metric
climbs, the held-out behavior doesn't.

What makes this benchmark worth attention is the split it enforces. Each of the
80 tasks hands the agent a working method and a self-check on visible inputs,
then a separate verifier runs the submission once on hidden inputs. The scale
is anchored — a starter scores 0, a known reference solution 60, a justified
ceiling 100 — so a number reads as "how far past the obvious solution did this
actually get." The strongest system they tested lands at 48.7, under the
reference. Every system does worse on hidden inputs than visible ones; the gap
is just smallest for the Claude models.

That generalization gap is the whole story for anyone building agent eval. If
your harness scores an agent on the same inputs it optimized against, you're
measuring self-report, not improvement. The RSI-Exam design — expert-contributed
tasks, four review stages, a private split the model never touches — is the
shape a serious internal agent benchmark should take. The
[HF paper page](https://huggingface.co/papers/2612.12838) and the public
leaderboard let you see which systems only look good until the inputs change.

If the best system still can't beat a reference solution it was handed, how
much of the "autonomous research" we keep demoing is just a metric going up on
inputs the agent already saw?
