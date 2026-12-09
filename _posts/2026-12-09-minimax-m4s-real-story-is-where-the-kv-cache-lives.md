---
layout: post
title: "MiniMax-M4's Real Story Is Where the KV Cache Lives"
date: 2026-12-09 03:05:14 +0000
categories: [ai-infrastructure, llm-ops, research]
source: hf-papers
source_id: "2612.11484"
discussion_url: https://huggingface.co/papers/2612.11484
source_url: https://arxiv.org/abs/2612.11484
---

A 2.74T-parameter open-weight MoE makes the headline; the engineering I
actually care about in [MiniMax-M4](https://arxiv.org/abs/2612.11484) is where
it parks the KV cache. With MiniMax Sparse Attention 2 and a system they call
MFlashKV, the runtime offloads KV caches straight to SSD "without compromising
latency." That's aimed squarely at the constraint that actually bounds
long-context serving in production — HBM capacity — and it's why they claim
higher throughput and lower latency on a Huawei Ascend 950DT than smaller open
models get on a GB300.

The rest reads as a compute-constrained playbook. 66B active parameters out of
2.74T total, a 1M-token window, and an explicit "scale-out-then-scale-in" RL
recipe: train specialists across clusters, then consolidate them into one model
through multi-teacher on-policy distillation. The through-line is doing more
with the accelerators that aren't scarce. For anyone running agentic or
long-horizon coding workloads, the claim worth testing isn't the leaderboard
rank — it's efficiency per token at long context. A model that serves a 1M
window cheaply changes which agent designs are affordable in the first place.

What I'd actually do with it today: nothing yet, because the weights aren't out.
The [HF paper page](https://huggingface.co/papers/2612.11484) lists it as
open-weight, but "open-weight" here is a promise rather than a download, and the
benchmarks are self-reported. The transferable idea is the SSD offload itself —
it reframes the KV cache as a storage-tiering problem, which is a lever most of
us haven't tried to pull.

Early coverage splits along that same line. VentureBeat calls it a frontier
model optimized for non-Nvidia silicon and likes the pricing, but
[holds back endorsement](https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come)
until the weights ship and someone verifies the vendor-reported numbers;
[TechNode](https://technode.com/2026/12/04/minimax-launches-m4-flagship-model-with-million-token-context-and-domestic-chip-support/)
plays it straighter, treating the Ascend and T-Head chip support and the 1M
context as strengths worth noting but not yet independently tested. The common
thread isn't the parameter count — it's that the real bet is running a frontier
model off the Nvidia path, and nobody's willing to call it until the weights are
in hand.
