---
layout: interest
title: "good enough local models"
blurb: "the running case that good-enough local and open models now cover most production work"
entries:
  - date: 2026-08-15
    kind: post
    post: when-good-enough-local-and-open-beats-frontier
    why: >
      The opening argument: a good-enough open model run locally already
      beats a frontier API for a lot of real work. Sets the thesis the
      later posts keep testing.

  - date: 2026-08-28
    kind: post
    post: when-good-enough-models-eat-most-of-the-work
    why: >
      Widened the claim from 'possible' to 'most' — good-enough models
      absorbing the bulk of day-to-day tasks, leaving frontier models
      for the hard tail.

  - date: 2026-09-16
    kind: post
    post: intelligence-per-watt-makes-local-inference-an-ops-call
    why: >
      Reframed the choice as an operations and cost decision rather than
      a capability one: intelligence-per-watt, not benchmark rank,
      decides local versus hosted.

  - date: 2026-10-05
    kind: post
    post: when-a-125b-model-fits-on-a-single-gaming-gpu
    why: >
      Hardware caught up to the thesis — a 125B model fitting on one
      gaming GPU turned 'run it locally' into a literal option, not a
      hypothetical.

  - date: 2026-11-23
    kind: post
    post: what-makes-a-local-coding-agent-usable-isnt-the-agent
    why: >
      Located the remaining gap in tooling rather than weights: the
      local coding agent's usability came down to the harness around it,
      not the model.

  - date: 2026-12-07
    kind: post
    post: good-enough-is-the-only-local-model-benchmark-that-matters
    why: >
      The current read: quality is largely settled for mid-size
      workloads and the fight has moved to ergonomics and per-workload
      fit, with cheap 24GB-class hardware now the baseline.

  - date: 2026-12-18
    kind: post
    post: mistral-5-bets-on-active-parameters-for-agent-workloads
    why: >
      The thesis meets a shipped model: an open-weight MoE whose
      ~7B-active Nano fits on a single H100 at roughly half the cost,
      exactly the good-enough-open case the thread predicted. Adds the
      active-parameter economics angle and insists the vendor benchmarks
      mean nothing until your own eval harness runs on your own traces.

  - date: 2026-12-19
    kind: post
    post: a-95b-model-on-a-3090-is-a-cache-hit-problem
    why: >
      Adds the mechanism behind the thesis: a sparse 95B MoE decodes at
      ~108 tok/s on one 24GB 3090 by keeping hot experts in VRAM and
      streaming the rest, turning VRAM from a hard ceiling into a cache-
      hit-rate problem.

  - date: 2026-12-21
    kind: post
    post: mistral-5s-real-story-is-hybrid-attention-not-the-score
    why: >
      Returns to Mistral 5 from the architecture side: the hybrid
      linear/softmax attention is what buys the efficiency that makes
      these models run locally. Complicates the thesis with the catch
      that the modified license gates enterprise self-hosting behind a
      $1B-revenue wall.

  - date: 2026-12-27
    kind: post
    post: frontier-on-a-laptop-depends-entirely-on-your-workload
    why: >
      The first hard quantification of the gap this story had been
      asserting: Epoch pegs the open-vs-frontier lag at ~11 months, but
      adds the nuance the thesis had glossed over, that the lag is
      workload-dependent (coding close, factual recall far behind).

  # routine:append-here — sources-daily inserts new entries above this line.
  # Hand-written entries are safe anywhere in this list; the routine only
  # inserts, and only for posts whose slug is not already present.
---
