---
layout: post
title: "Retrieval Wants Propositions, Not Sentences"
date: 2026-12-05 14:04:55 +0000
categories: [rag, research]
source: hf-papers
source_id: "2612.04123"
discussion_url: https://huggingface.co/papers/2612.04123
source_url: https://arxiv.org/abs/2612.04123
---

Anyone who has built proposition-level chunking into a RAG pipeline already knows the problem this paper names: a single sentence often carries three or four distinct claims, and collapsing all of them into one fixed-size embedding throws away structure the retriever later needs.

[Atomic Proposition Embeddings (APE)](https://arxiv.org/abs/2612.04123) goes at that directly. Instead of one vector per sentence, it discovers the atomic propositions inside a sentence and encodes them as a variable-size bag of vectors, using a slot mechanism borrowed from object detection. The numbers that matter for production: it matches or beats sentence encoders up to 15x larger on PAWS-Wiki and SNLI with no task-specific fine-tuning, and it ships PropSearch, a retrieval benchmark where you hand the system a proposition and ask it to find the source sentence. APE's lead there grows as sentences get more complex — precisely where single-vector retrieval falls apart.

For a production RAG stack, the interesting move is skipping the usual preprocessing tax. The common way to get proposition-level retrieval today is an LLM pass that decomposes every chunk into standalone propositions before indexing — more tokens, more latency, more drift from the source text. If one encoder produces proposition-aware embeddings natively, that whole stage gets cheaper and the index stays closer to the original. The open question is whether variable-size bags play nicely with the ANN infrastructure most of us actually run — multi-vector retrieval is still awkward at scale, as anyone who has operated ColBERT-style indexes can tell you.

Read the [arXiv page](https://arxiv.org/abs/2612.04123) for the method and the [HF paper page](https://huggingface.co/papers/2612.04123) for the discussion. I'd want recall numbers on messy enterprise documents, not just clean Wikipedia splits, before trusting it — but if proposition-level retrieval without an LLM decomposition step holds up on real corpora, a lot of RAG preprocessing pipelines get a lot shorter.
