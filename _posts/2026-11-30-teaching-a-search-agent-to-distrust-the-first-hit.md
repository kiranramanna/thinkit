---
layout: post
title: "Teaching a Search Agent to Distrust the First Hit"
date: 2026-11-30 14:11:38 +0000
categories: [agentic-ai, rag, research]
source: hf-papers
source_id: "2611.32660"
discussion_url: https://huggingface.co/papers/2611.32660
source_url: https://arxiv.org/abs/2611.32660
---

Most "deep search" demos fall apart the same way: the agent fires one query, trusts the first promising hit, and confidently answers wrong. [Bathys](https://arxiv.org/abs/2611.32660) treats that failure as a data problem before a model problem, and that framing is the useful part for anyone running retrieval agents in production.

The training data is engineered so a single lookup can't shortcut the answer. Each clue is rewritten as an indirect reference that forces its own retrieval step, and the retained evidence chains have to *jointly* pin down one unique answer — so the agent only scores if it actually gathered and reconciled the evidence, not if it guessed from a prior. That's a sharper version of what most RAG eval harnesses miss: they check whether the final answer matches, not whether the retrieval path could have supported it.

The other piece I'd steal is context compression during the RL stage. Long-horizon tool use is where context windows quietly explode — ten reformulated queries deep, you're paying for a transcript nobody reads. Bathys optimizes execution sub-trajectories under compaction instead of letting the rollout context grow unbounded, and reports 80.49% on BrowseComp for the 27B model under an eval that allows trajectory self-verification and conditional retries. Those retries matter: a search agent that can notice it's unsure and go again beats one that commits to a first pass.

The [HF paper page](https://huggingface.co/papers/2611.32660) has the full recipe — stable tool use first, answer selection second, context discipline throughout. I care less about the specific acronyms than that ordering.

If deep search is really a data-construction problem, the moat isn't the model — it's whoever builds the verification set. How are you checking that your agent's answer was *earned* by its retrievals, not just correct by luck?
