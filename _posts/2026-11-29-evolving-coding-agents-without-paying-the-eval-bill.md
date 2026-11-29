---
layout: post
title: "Evolving Coding Agents Without Paying the Eval Bill"
date: 2026-11-29 03:05:36 +0000
categories: [agentic-ai, llm-ops, research]
source: hf-papers
source_id: "2611.21056"
discussion_url: https://huggingface.co/papers/2611.21056
source_url: https://arxiv.org/abs/2611.21056
---

The interesting claim in [ELITE](https://arxiv.org/abs/2611.21056) isn't the SWE-bench Pro number — it's that the number arrived with *zero* candidate task evaluations inside the evolution loop. Self-improving coding agents normally run evaluate-and-select: mutate the agent, re-run it against downstream tasks, keep the winners. That re-running is the expensive part, and it's also where you quietly overfit to whatever benchmark you're scoring against.

ELITE (Explore-then-Integrate) swaps selection for integration. Each generation proposes several focused changes, implements them independently from the same parent, then inspects the resulting programs to find which mechanisms are complementary, redundant, or conflicting — and reimplements a compatible subset as one coherent descendant. The only signal used inside the loop is deterministic structural and operational validity, never task outcomes. It reports 60.0% → 85.6% on SWE-bench Pro, within a point or two of the Darwin Godel Machine and Huxley-Godel Machine, while cutting observed wall-clock evolution time 8.8x and 3.2x.

In any agentic system I've operated, the eval harness is the bottleneck and the budget line nobody wants to defend. If improvement can be driven by reading the diffs and merging non-conflicting mechanisms instead of re-scoring every candidate, that's a different cost curve — and it sidesteps the benchmark-specific adaptation that makes most self-improvement results hard to trust. The catch is that "structural validity" is carrying a lot of weight here; merging two changes that each pass validity checks can still yield an agent that's worse at the actual task. The [HF paper page](https://huggingface.co/papers/2611.21056) has the generation-by-generation detail worth reading before you believe the cross-benchmark transfer numbers.

Would you trust an agent that improved itself without ever being scored on the task you care about, or is the eval loop the one thing keeping it honest?