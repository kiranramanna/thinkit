---
layout: post
title: "A 95B Model on a 3090 Is a Cache-Hit Problem"
date: 2026-12-19 14:08:30 +0000
categories: [llm-ops, ai-infrastructure]
source: hn
source_id: "50956530"
discussion_url: https://news.ycombinator.com/item?id=50956530
source_url: https://github.com/V3sr/chonk.cpp
---

A 95B model decoding at ~108 tok/s on one 24GB RTX 3090 shouldn't fit the mental model most of us carry: 95B of weights do not live in 24GB of VRAM. [chonk.cpp](https://github.com/V3sr/chonk.cpp) gets there by treating the card as a cache, not as the model's home.

- 🎯 **Experts as a working set** — it's a sparse MoE, so the hot experts stay resident in VRAM and the cold ones stream from host RAM over PCIe, per token
- ⚡ **Transfer/compute overlap** — expert fetches ride the PCIe bus concurrently with the matmuls already running, so most of the copy hides behind compute
- 🔍 **Speculative decoding with cheap rollback** — an MTP-2 draft model proposes tokens and a compact recurrent-state rollback absorbs the rejected ones
- 📊 **Quant that holds up** — the Q8_0-MXFP4 build lands ~0.17% off the BF16 reference on WikiText-2 perplexity, so this isn't a lobotomized model trading quality for speed
- 🚀 **Batching pays twice** — 8 concurrent requests reach ~209 tok/s aggregate, because PCIe traffic per token falls as expert reuse climbs

The claim I'd verify first is the 2.3–2.5× over stock llama.cpp — these are the author's own benchmark receipts, not independent runs, and the [HN discussion](https://news.ycombinator.com/item?id=50956530) is already poking at the methodology. But the architectural bet is the right one for anyone serving MoE models on hardware they actually own: the moment your model is sparse, VRAM stops being a hard ceiling and turns into a cache-hit-rate problem. I expect that reframing — inference economics as expert locality — to matter more every time an open MoE release lands bigger than the cards most teams can buy.
