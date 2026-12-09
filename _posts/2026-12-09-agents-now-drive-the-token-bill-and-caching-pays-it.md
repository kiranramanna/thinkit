---
layout: post
title: "Agents Now Drive the Token Bill, and Caching Pays It"
date: 2026-12-09 03:05:14 +0000
categories: [industry, llm-ops, agentic-ai]
source: hn
source_id: "50810899"
discussion_url: https://news.ycombinator.com/item?id=50810899
source_url: https://openrouter.ai/state-of-ai/2026
---

The headline number in OpenRouter's [State of AI, 2026](https://openrouter.ai/state-of-ai/2026)
isn't the 25x jump in token volume — it's who's spending it. Agentic API keys
went from roughly 19% of tokens last December to about 79% by November, and
somewhere in early February agents quietly passed humans as the platform's
biggest consumer and never looked back. If your capacity planning still models
"users," you're planning against the wrong workload.

The cost story is the one I'd carry into a budget review. Blended price per
million paid tokens fell about 84% over the year, and the report credits prompt
caching, the shift to open-weight models, and an input-heavy traffic mix — not
list-price cuts. That tracks with the agent numbers: agentic keys were reading
over 90% of their input from cache by November, because an agent re-sends the
same long context on every step. Meanwhile open-weight models reached ~78% of
tokens but still only about a quarter of dollars spent; the expensive calls
stayed on closed models. Usage share and spend share are different levers, and
conflating them is how you misread your own invoice.

The detail I keep coming back to: 82% of October's tokens went to models less
than three months old. Model turnover is now faster than most eval harnesses
can track, which means your routing layer and your regression suites are the
real moat, not any single model choice. The
[HN thread](https://news.ycombinator.com/item?id=50810899) argues about whether
one platform's data generalizes — fair, and OpenRouter says as much itself. But
if agentic requests are ~24x larger than human ones and your cache hit rate is
the thing actually setting your bill, then the next year of LLM ops is a
context-and-caching problem wearing a model-selection costume.
