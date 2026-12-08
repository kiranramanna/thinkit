---
layout: post
title: "Why Answer-Only Grading Flatters Browser Agents"
date: 2026-12-08 03:10:03 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2612.02298"
discussion_url: https://huggingface.co/papers/2612.02298
source_url: https://arxiv.org/abs/2612.02298
---

The number worth internalizing from [WebRelay](https://arxiv.org/abs/2612.02298) isn't the fine-tuning gains — it's that grading browser agents on the final answer alone overstates their success by 18 to 33 points versus grading what they actually did. Its fix is structural: lock the cross-site route, the deliverables, and trajectory-checkable requirements over a 517-site typed information-flow graph before a model fills in the entities, yielding 3,549 tasks where "did it visit the right pages and carry the right values forward" is checkable instead of inferred.

- 🎯 **Process grading is the real eval**: frontier models land at 45–70% strict success — respectable until you remember answer-only scoring was quietly inflating it by 20-odd points.
- 🔍 **The failure it catches**: an agent answering from parametric memory instead of the page produces a confident hallucination that looks identical to a grounded result, and answer-only grading waves it through.
- ⚡ **The harness is a variable, not a constant**: swapping agent harnesses across the same five models moved results nearly 20 points, so a benchmark that doesn't pin the harness is measuring plumbing.
- 📊 **Grounding gates carry into training**: filtering covert shortcuts out of teacher trajectories is why a 27B model fine-tuned on 733 verified traces jumped from 15% strict success into the frontier range.
- ✅ **Transfer is the tell**: those gains carried to three external web benchmarks — the line between a useful synthetic pipeline and benchmark overfitting.

The [HF paper page](https://huggingface.co/papers/2612.02298) has the task breakdown. My takeaway: if your agent eval reports a single answer-accuracy number, you probably don't know how your agent is doing. Do we standardize on trajectory-grounded grading, or keep shipping agents whose benchmarks flatter them?
