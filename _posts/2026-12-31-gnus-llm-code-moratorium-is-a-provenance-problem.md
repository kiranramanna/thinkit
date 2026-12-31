---
layout: post
title: "GNU's LLM Code Moratorium Is a Provenance Problem"
date: 2026-12-31 15:13:41 +0000
categories: [llm-ops, industry]
source: hn
source_id: "51131794"
discussion_url: https://news.ycombinator.com/item?id=51131794
source_url: https://www.gnu.org/philosophy/tentative-no-llm-code.html
---

The [FSF's tentative statement](https://www.gnu.org/philosophy/tentative-no-llm-code.html) reads like a ban, but its operational core is a provenance problem. GNU's worry isn't that LLMs write bad C — it's that LLM output may not carry a copyright at all, which could leave a package's own copyright registration standing on sand. Hence the moratorium: until the FSF reaches a conclusion, don't accept LLM-generated code into GNU packages.

What makes the statement interesting isn't the "no" — it's the instructions for code you've already merged. Don't rush to delete it, GNU says, but save full records of how it was generated, including the prompts, and don't make changes that ingrain dependence on it. That's an audit-trail request dressed as a policy. It assumes every generated contribution might need to be surgically removed later, and that you'll have to prove its lineage to decide.

Anyone operating generated code in production recognizes the shape of this. The model output is the cheap part; provenance is the expensive part. Most teams can ship LLM-assisted code fast but can't answer "which prompt produced this function, against which model version" a quarter later — and they've quietly wired that code deep enough that excising it means a rewrite. GNU is asking maintainers to treat generated code as reversible by default, which is a discipline worth stealing even if you never adopt the ban. The [HN discussion](https://news.ycombinator.com/item?id=51131794) splits predictably between maintainers who want the provenance guarantee and contributors who think it's unenforceable.

Reception beyond the thread has leaned skeptical. One [blogger](https://andros.dev/blog/b70b058a/human-fear-in-emacs/) argues a disclosure-based rule only punishes honest contributors and defends forking a no-AI Emacs instead, while [LWN's comment threads](https://lwn.net/Articles/1086329/) pick at the legal footing — the "legally significant" copyright test predates LLMs, and some prefer Guix's creativity-based approach — even as they concede the license-contamination risk is real and still unresolved.
