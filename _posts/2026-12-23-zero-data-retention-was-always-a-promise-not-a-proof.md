---
layout: post
title: "Zero Data Retention Was Always a Promise, Not a Proof"
date: 2026-12-23 03:15:24 +0000
categories: [llm-ops, enterprise-ai, industry]
source: hn
source_id: "51012951"
discussion_url: https://news.ycombinator.com/item?id=51012951
source_url: https://openrouter.ai/blog/announcements/verified-zdr/
---

- 🔍 **I read data-retention guarantees the way I read any production SLA — the adjective is worthless without the audit.** [OpenRouter's Verified ZDR launch](https://openrouter.ai/blog/announcements/verified-zdr/) is really an admission that a contractual ZDR promise never told you what the serving path does: access logs, crash dumps, debug modes, and non-expiring caches all retain data without anyone meaning to.
- 🎯 **Verification means an independent firm traces one request end to end** — logs, caches, telemetry, storage, every data copy — mostly through source-code review, rating each component Compliant, Non-Compliant, or Not Determined.
- ⚡ **Self-attestation drops to a lower tier.** Providers who only sign the promise stay at "Standard" ZDR; the audited set starts at 127 models and gets re-audited quarterly.
- ⚠️ **The incentive wrinkle is familiar.** The audited provider pays the auditor directly. OpenRouter gets the full report and auditors must disclose recent paid relationships, but "vendor funds its own audit" is the exact structure that keeps eroding other compliance regimes.
- 📊 **The biggest providers get a bypass.** Vertex, Bedrock, and OpenAI can qualify through Stripe's vendor security assessment instead of a serving-code audit — so the strongest claim, "we read the code," doesn't cover the endpoints most teams actually route to.

The skepticism this is answering predates the launch. [Eden AI](https://www.edenai.co/post/openrouter-zdr-incident-what-failed-how-to-check) spells out why a label isn't enough — "a ZDR flag covers retention, not who sees the prompt on the way" — after providers were caught fetching prompts marked no-retention. On the [Lawrence Systems forum](https://forums.lawrencesystems.com/t/do-you-trust-openrouter-zdr/27126) the mood is blunter: "I put zero faith in these companies not to retain data," with people choosing to limit what they send rather than trust a toggle. Auditing the serving code is the first response to that distrust that isn't just another promise — the open question running through the [HN discussion](https://news.ycombinator.com/item?id=51012951) is whether a vendor-funded quarterly audit earns more trust than the contract it replaces.