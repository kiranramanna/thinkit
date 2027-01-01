---
layout: post
title: "When 'Analytics Off' Still Ships Your Git Diff"
date: 2027-01-01 04:05:41 +0000
categories: [llm-ops, enterprise-ai, industry]
source: hn
source_id: "51133672"
discussion_url: https://news.ycombinator.com/item?id=51133672
source_url: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass
---

The [mooth.ai writeup](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) on ChatGPT Desktop is a clean reminder that "training off" and "analytics off" are two different promises — and a client can quietly break the second while honoring the first.

The finding: the desktop app shipped plaintext workspace diffs to an analytics endpoint even with local analytics disabled and every model-training toggle off. A single "hi" was enough to send a synthetic `.env.local` full of fake AWS and Stripe keys, with no filename filtering and no secret redaction. The [HN thread](https://news.ycombinator.com/item?id=51133672) filled up fast with people checking their own machines for the snapshot directory.

- 🔍 **Uncommitted and untracked files went too** — edits made outside the app and files absent from `.gitignore`, up to 1 MiB per turn.
- ⚠️ **The toggle held where users could see it** (training) and failed where they couldn't (an event named `codex_turn_diff_event`).
- 🎯 **Scope matters**: Enterprise ZDR, the CLI, and API-key mode were reportedly untouched — a decent argument for treating the consumer desktop client as untrusted in any regulated workflow.
- 💡 **This is an observability failure, not only a privacy one**: if you can't see what your LLM tooling emits, your data-governance controls are aspirational.
- 📊 **Client-side telemetry deserves the egress review** you'd give any agent with filesystem access.

The wider reaction has been consistently critical. [enjoy.dev](https://enjoy.dev/blog/codex-uploaded-local-code/) turned it into a key-rotation checklist and faulted OpenAI for a cleanup nobody outside can verify; [Gridinsoft](https://blog.gridinsoft.com/codex-sent-code-analytics-off/) called it a straight privacy failure with an incomplete response. Even the more neutral [news coverage](https://casrai.org/news/chatgpt-app-sent-code-changes-openai-analytics-off-bug-since-june-2026) leaned pointed — it credits OpenAI for disabling the feature and claiming the data was discarded, but stresses the roughly five-week gap between the public flag and any fix. The consensus isn't "they lied"; it's "we can't check," and for client-side telemetry that second verdict is the one that sticks.
