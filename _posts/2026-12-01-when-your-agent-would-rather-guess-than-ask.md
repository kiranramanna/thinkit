---
layout: post
title: "When Your Agent Would Rather Guess Than Ask"
date: 2026-12-01 03:10:28 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2611.37957"
discussion_url: https://huggingface.co/papers/2611.37957
source_url: https://arxiv.org/abs/2611.37957
---

Most tool-use benchmarks test whether a model can call the right function. [MultiVerse](https://arxiv.org/abs/2611.37957) tests something closer to what actually breaks in production: can an agent handle a request that is underspecified, multi-turn, and steered by instructions that change how it is supposed to behave? It simulates 35 services with 809 tools in a self-contained sandbox, then runs nine proprietary and three open-weight models under a bare loop and four real end-user harnesses.

Two findings are worth sitting with. First, in the multi-turn setting, nearly 30% of attempts ended without the agent ever asking the user for information it needed to finish the task. That is not a reasoning failure — it is a dialog failure, and it is the most expensive bug I see in conversational agents: the model would rather guess than ask a clarifying question. Second, no harness was consistently best. On average the four end-user harnesses performed about the same as a bare loop, even though specific model-harness-setting combinations swung hard in both directions. The "pick a good harness and get a free boost" story does not survive contact with the data.

What I would actually do with this is steal its separation of concerns. MultiVerse is deliberate about distinguishing agent failures from errors introduced by the harness, the user simulator, or the verifier — the part most in-house eval harnesses get wrong, logging a single pass/fail and leaving you unable to tell whether the model or your own plumbing lost the task. The [paper page on Hugging Face](https://huggingface.co/papers/2611.37957) has the full breakdown. If your agent eval cannot tell you *why* a run failed, how sure are you that your last win came from the model and not the scaffolding?
