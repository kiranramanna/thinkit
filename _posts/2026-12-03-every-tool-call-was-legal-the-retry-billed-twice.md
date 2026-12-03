---
layout: post
title: "Every Tool Call Was Legal; the Retry Billed Twice"
date: 2026-12-03 03:10:19 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.00565"
discussion_url: https://huggingface.co/papers/2612.00565
source_url: https://arxiv.org/abs/2612.00565
---

Most agent guardrails check one tool call at a time: is this action, in isolation, allowed? The [Policy-Constrained Causal Repair paper](https://arxiv.org/abs/2612.00565) starts from the case that breaks that model — a payment times out, the agent issues an authorized retry, and the customer gets charged twice. Every individual call was compliant. The harm lives in the sequence.

So the unit of enforcement moves from the call to the recovery plan. The guardrail reasons over the whole multi-step plan, throws out any plan that could violate policy on any branch, and then — the part I find genuinely useful — bounds the risk of every candidate plan at once from randomized logs, so the guarantee still holds after you have selected the best one. It then sticks to the closest certified plan across later turns instead of re-deciding each step in a vacuum. The numbers back the framing: a 0% false-certification rate, 3.7x-7x fewer risk violations than approving single calls, and on 600 telecom episodes with ambiguous timeouts it erases all 56 duplicate-write harms the nearest naive repair left behind, lifting safe completion from 72.8% to 80.7%. The [HF paper page](https://huggingface.co/papers/2612.00565) has the per-agent breakdown.

This matches a pattern I keep hitting in production agent work: the dangerous failures are rarely the ones a per-action policy catches, they are the legal-but-compounding ones — the retry, the compensating write, the re-send after a flaky read. We review tool permissions obsessively and almost never certify the recovery path. So the question this raises for anyone running tool-using agents: do you actually know which of your "safe" retries are idempotent, or are you trusting that the timeout never fires mid-write?
