---
layout: post
title: "Open Weights Are Months Behind, Not Generations"
date: 2026-12-04 14:10:14 +0000
categories: [enterprise-ai, industry, llm-ops]
source: hn
source_id: "50748168"
discussion_url: https://news.ycombinator.com/item?id=50748168
source_url: https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html
---

The useful thing in [Sebastian Raschka's look at the open-weight gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) isn't the headline number — it's the measurement choice. He defines the lag as the days between a model's weights going public and the first day a proprietary model matched its score, and runs it on the Artificial Analysis Progress Index v1 specifically because the Intelligence Index swaps its evals between versions. Measuring a moving target against a fixed ruler is the whole game, and most "open is catching up" takes skip that step entirely.

The numbers land where my own deployment instinct already sits: Kimi K3.1 Pro trails the proprietary frontier by about three months, the leading US open-weight model by roughly six, and the two open leaders are about three months apart. Raschka is honest that this probably understates the gap — a public-availability metric can't see the private checkpoint a lab hit months earlier. For capacity planning, that caveat matters more than the point estimate.

For production, a few months of lag is rarely what decides open versus closed. Data residency, fine-tuning control, inference cost, and whether you can even get quota decide it. A model one index-quarter behind the frontier but running in your own VPC on your own terms often wins the actual deployment — which is why I read these gap charts as a roadmap signal, not a procurement verdict. The [HN discussion](https://news.ycombinator.com/item?id=50748168) has the usual fight over whether a single aggregate index means anything at all.

Early write-ups are reading it the same way. A [DEV Community breakdown](https://dev.to/jamilxt/open-weight-models-are-93-days-behind-what-can-they-do-1okf) calls the ~93-day gap real but task-dependent — fine for bounded, checkable work, shakier on long agentic chains — and pushes readers to test on their own backlog rather than trust leaderboards; [Digital Today](https://www.digitaltoday.co.kr/en/view/135369/how-far-open-weight-ai-models-lag-behind-cutting-edge-closed-models) reports the 2–6 month lag straight and frames it through the US–China open-model race. The direction of the commentary isn't "who won" — it's that the month-count is sliding into a footnote behind "does it clear your eval."
