---
layout: post
title: "The Hidden Tax in Claude's 5-Minute Prompt Cache"
date: 2026-12-02 03:05:19 +0000
categories: [llm-ops, ai-infrastructure]
source: hn
source_id: "50717029"
discussion_url: https://news.ycombinator.com/item?id=50717029
source_url: https://www.requesty.ai/blog/claude-5-minute-prompt-cache
---

The [requesty.ai teardown](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) of prompt-cache economics is the kind of LLM-ops detail that never shows up on a pricing page and quietly owns a slice of your bill. Claude and GPT charge identical cache multipliers — 0.05x to read, 1.25x to write — but Claude's cache expires after 5 minutes while GPT-6.1 Sol's holds for 30. Every pause past that window pays the write premium all over again, and the money hides in the gaps between your turns, not in the tokens themselves.

- 💸 Across 30 days of coding-agent traffic, rebuilding expired caches was 23.1% of the Claude bill versus 9.3% on GPT — and nearly all of that gap is short breaks.
- ⏱️ Minutes five through ten cost more than overnight breaks: a 5-10 minute pause alone is ~8% of the Claude bill, because long gaps expire on both platforms anyway.
- 📊 A single 8-minute break on a 210K-token Opus session flips a $0.04 cache read into a $1.05 rewrite — same list price as GPT, but an 81% miss rate against 2%.
- ⚡ A keep-alive ping only pays off when return probability beats read/(write−read) ≈ 4.2%, so cap pings to deeper threads where people actually come back.
- ⚠️ Don't upgrade a warm 5-minute cache to 1-hour mid-session — in their tests that rewrote the entire prompt at 2.0x, the opposite of what you wanted.

What I like is that it's all measurable from your own logs: count continuing turns past 300 seconds where `cache_read` drops to zero and `cache_creation` spikes, and you have your pause tax in an afternoon.

The [HN thread](https://news.ycombinator.com/item?id=50717029) and the wider dev reaction land in the same place: caching is a real cost lever, but the short default is something you engineer around rather than switch on. One [DEV writeup](https://dev.to/jangwook_kim_e31e7291ad98/llm-prompt-caching-in-production-cut-api-costs-78-with-claude-8dd) calls it a major lever while warning that the 5-minute default forces you to audit hit rates; a ["270s cliff" deep dive](https://dev.to/whoffagents/prompt-caching-deep-dive-when-it-helps-when-it-hurts-and-the-270s-cliff-291j) stresses that spaced-out requests and dynamic prompts quietly kill it; [Eden AI](https://www.edenai.co/post/prompt-caching-claude-vs-gpt-vs-gemini-cost-playbook) takes the contrarian line that the short window is just the price of the 90% read discount, not a defect. The through-line worth putting on a dashboard: stop ranking models on per-token price sheets and start measuring a real workday, coffee breaks included.
