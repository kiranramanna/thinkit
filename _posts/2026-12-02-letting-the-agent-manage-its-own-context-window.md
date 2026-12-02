---
layout: post
title: "Letting the Agent Manage Its Own Context Window"
date: 2026-12-02 14:05:44 +0000
categories: [agentic-ai, rag, knowledge-graphs, research]
source: hf-papers
source_id: "2612.01681"
discussion_url: https://huggingface.co/papers/2612.01681
source_url: https://arxiv.org/abs/2612.01681
---

Context management for long-horizon agents usually collapses to one move: compact when you approach the window. [Self-Context](https://arxiv.org/abs/2612.01681) argues that is the wrong primitive, because compaction is irreversible — the detail you summarized away at step 10 is often exactly the finding you need at step 50, and by then it is gone.

The proposal is a graph-based layer that sits between the model and its native harness and hands context management back to the model. Two pieces do the work. A working graph records exploration attempts and their findings and stays editable, so the agent can revise its own map instead of replaying a linear transcript. And a fold/unfold operation swaps raw interaction history for summary notes but can restore the original history when it is actually needed. That second property is the one I care about in production: it makes compaction reversible. The costly failures in RAG-backed agents are rarely token-limit crashes — they are the agent acting confidently on a stale summary because the underlying detail was compacted and never came back. A fold you can unfold is a genuinely different safety property than a fold you cannot.

The working-graph idea also rhymes with KG-enhanced retrieval: structure the agent's own trace, not just the corpus. The [HF paper page](https://huggingface.co/papers/2612.01681) has the three-task eval. The thing I would want measured before trusting this on a live workload is the per-step overhead of maintaining and querying that graph — and what happens when a native harness is also trying to manage context underneath it. If both layers decide to compact, which one wins?
