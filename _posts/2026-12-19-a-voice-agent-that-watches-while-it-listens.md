---
layout: post
title: "A Voice Agent That Watches While It Listens"
date: 2026-12-19 03:05:34 +0000
categories: [conversational-ai, industry]
source: hn
source_id: "50953208"
discussion_url: https://news.ycombinator.com/item?id=50953208
source_url: https://openai.com/index/introducing-gpt-live-1-2/
---

- 🎯 The headline is "video," but the real shift is architectural: [GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/) listens, speaks, and watches camera or screen frames at once, then decides when to answer itself and when to hand the hard reasoning to a frontier model. That split — a fast full-duplex front end over a slower deep back end — is the pattern I keep reaching for in production voice agents.
- 👀 Video is opt-in and continuous, not snapshot-on-demand. For conversational AI that changes the grounding problem: the model weighs visual cues while the turn is still open, instead of round-tripping a still image mid-dialog and losing the thread.
- ⚡ There's a new `speech_eagerness` API knob to tune when it interjects. Small thing, big payoff — barge-in timing is where most voice UX dies, and exposing it as a parameter beats hard-coding a VAD threshold and shipping it.
- ⚠️ The stated limitations are the honest part: it can miss quick movements, misread small text, or accept a skipped step as completed. Anyone building task verification on top of live video should read that list twice before trusting it as a checker.
- 🔍 The benchmarks are self-reported — top on 4 of 5 video and 4 of 5 voice evals, with most of the actual numbers left off the page. The [HN discussion](https://news.ycombinator.com/item?id=50953208) is already picking at the missing tables and the cost-per-minute math.
- 💡 My bet: the interesting enterprise use isn't chat, it's screen-share co-pilots that watch a workflow and interrupt before a step goes wrong. Duplex-plus-delegation is built for exactly that, and that's where I'd point an eval harness first.
