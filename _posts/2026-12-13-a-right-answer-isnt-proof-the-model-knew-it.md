---
layout: post
title: "A Right Answer Isn't Proof the Model Knew It"
date: 2026-12-13 03:10:00 +0000
categories: [rag, llm-ops, research]
source: hf-papers
source_id: "2612.17246"
discussion_url: https://huggingface.co/papers/2612.17246
source_url: https://arxiv.org/abs/2612.17246
---

For anyone shipping RAG and eval harnesses, the useful part of this [survey on latent knowledge](https://arxiv.org/abs/2612.17246) isn't the taxonomy — it's the warning that behavioral tests quietly lie about what a model actually knows.

- 🔍 Latent knowledge is what the model learned but won't reliably express. Rephrase a question and factual recall drops; a vision model answers correctly without using the image. If your eval only grades the final answer, you're measuring elicitation, not knowledge.
- 🎯 The sharpest point: when accuracy goes up, ask where the information came from. A prompt can cue knowledge the model already had, a supervised probe can learn part of the task itself, and a distillation donor can leak an item-specific clue. "It got better" is not "it knew more."
- 📊 That's the exact trap I keep seeing in RAG eval — retrieval lifts a benchmark and we credit the retriever, when the reworded prompt alone would have surfaced the answer. Ablate the context, not just the pipeline.
- ⚡ Probes can recover information missing from the answer; targeted interventions on components test whether the model actually used it to decide. Those are two different claims, and conflating them is how "the model knows X" hardens into folklore.
- 💡 For agents and world models their bar is the right one: do inferred regularities survive independent tests and guide action in new settings, or do they just fit the one eval you happened to run?

The [HF paper page](https://huggingface.co/papers/2612.17246) collects the threads. The practical takeaway for your next eval review: the moment a number moves, the honest question isn't "did it improve" — it's "what supplied the answer?"
