---
layout: post
title: "The Bottleneck Hiding in Your Agent Trajectory Data"
date: 2026-12-24 15:10:56 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.38896"
discussion_url: https://huggingface.co/papers/2612.38896
source_url: https://arxiv.org/abs/2612.38896
---

Every agent you put in production leaves a trail of trajectories, and the obvious move is to learn from them: relabel each step with what a teacher would have done and train the agent to match. [CDUP](https://arxiv.org/abs/2612.38896) points at why that recipe quietly underperforms — and the reason is uncomfortable if you've ever tried it.

The trajectories come from a weak agent. On a shopping task, few episodes ever reach the product page, so almost no training steps cover the part that actually matters: choosing options and placing the order. You get plenty of supervision for the easy early steps and almost none for the hard late ones. The authors call the first stage that few episodes reach the *bottleneck*, and it's exactly where your agent most needs to improve and where your data is thinnest.

CDUP's fix is refreshingly unclever. An LM agent segments each trajectory into task stages, measures the share of episodes reaching each stage to find the bottleneck, then upsamples the steps from that stage onward at a fixed ratio. No new objective, no reward model. On WebShop it adds 16.4 points of success over plain context distillation with Llama-3.2-3B, and 16.9 on ScienceWorld, and the gains hold under on-policy distillation and with an external expert teacher too.

What makes this production-relevant is the constraint it accepts rather than fights. Rebuilding the environment for RL is often a non-starter — it's proprietary, it involves real users, or it's just too expensive to run again. Environment-free learning from logs you already have is the realistic path for most enterprise agents, and CDUP reframes the shortfall as a data-distribution problem you fix by reweighting, not a modeling problem that needs a bigger model. The [HF paper page](https://huggingface.co/papers/2612.38896) has the stage-segmentation and upsampling-ratio details.

If you're distilling an agent from its own traces, the question isn't whether you have enough data — it's whether any of it covers the step your agent keeps failing on.
