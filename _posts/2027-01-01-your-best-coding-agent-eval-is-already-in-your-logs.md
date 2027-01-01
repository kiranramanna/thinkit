---
layout: post
title: "Your Best Coding-Agent Eval Is Already in Your Logs"
date: 2027-01-01 04:05:41 +0000
categories: [research, llm-ops, agentic-ai]
source: hf-papers
source_id: "2611.02440"
discussion_url: https://huggingface.co/papers/2611.02440
source_url: https://arxiv.org/abs/2611.02440
---

The useful result in [SessionFarmer](https://arxiv.org/abs/2611.02440) isn't the benchmark — it's the quiet admission that your best eval set is already sitting in your own agent logs, and you're throwing it away.

Every team running coding agents in production hits the same gap: public SWE benchmarks are saturated or contaminated, and hand-built internal evals go stale the moment the codebase moves. SessionFarmer's pitch is to mine the "vibe coding" sessions you already generate — aligning the dialogue with commit history to recover where one task actually started and ended, then pairing code-quality rubrics with unit tests calibrated in a closed loop so the verifier isn't vibes too. Recovering that episode boundary is the hard part, and it's exactly what makes raw interaction logs useless as evals today.

The number that should stop you: across 12 model-harness configurations on their CropChat set (242 tasks, 61 repos), even the strongest setup reaches only 39.3% Pass@1, and it swings with harness choice and rollout variance. If your internal "agent success rate" dashboard looks smoother than that, you're measuring the harness, not the agent. The CropEnterprise half — tasks reconstructed from proprietary logs and then audited by the original authors — is the piece I'd actually replicate, because it's the only version of this that survives contact with a private codebase.

The catch is the verifier. Tests refined by the same class of models you're grading is a short path to an eval that rewards the house style. Read the methodology on the [HF paper page](https://huggingface.co/papers/2611.02440) before you trust any Pass@1 it hands you.

Would you trust an eval harvested from your own team's sessions over a public benchmark — or does the contamination just move somewhere you can no longer see it?
