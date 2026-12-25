---
layout: interest
title: "agent memory is overrated"
blurb: "the mounting paper-by-paper case that retained experience rarely improves an agent the way teams assume"
entries:
  - date: 2026-10-01
    kind: post
    post: your-agents-memory-is-a-claim-not-a-record
    why: >
      Opens the case on trust: a stored memory is a derivation the agent
      could have gotten wrong, not a logged fact. The reliability doubt
      everything after builds on.

  - date: 2026-10-02
    kind: post
    post: your-agents-memory-problem-is-a-belief-problem
    why: >
      Sharpened the framing a day later off the PoS paper. The failure
      isn't lossy compression but the agent believing what it stored,
      which reframes memory as a belief problem.

  - date: 2026-10-28
    kind: post
    post: your-agents-memory-might-be-losing-to-naive-rag
    why: >
      First hard benchmark evidence, from Memory Tax: dedicated memory
      systems lose to plain retrieval across backbones, turning the
      suspicion into a measured result.

  - date: 2026-11-11
    kind: post
    post: when-your-agents-memory-starts-working-against-it
    why: >
      WikiTrace flips the failure mode. Not too little recall but stale
      retained memory actively dragging the agent down, the version that
      bites production hardest.

  - date: 2026-11-29
    kind: post
    post: judge-agent-memory-by-what-it-does-not-what-it-recalls
    why: >
      States the thesis the earlier posts circled: DolphinBench shows
      recall-style benchmarks test the wrong skill, so memory should be
      graded by behavior on real work.

  - date: 2026-12-08
    kind: post
    post: external-memory-wont-save-your-long-horizon-agent
    why: >
      The strongest evidence yet. DejaVuBench finds external memory
      doesn't reliably raise success and self-improvement isn't
      guaranteed over ultra-long horizons, closing the loop on
      'experience compounds'.

  - date: 2026-12-12
    kind: post
    post: your-agents-skill-memory-needs-a-belief-state
    why: >
      Latest turn: procedural skill memory retrieved like naive RAG
      misleads agents, and B-MEM grounds each skill's use in an explicit
      belief state, fusing the thread's earlier belief and naive-RAG
      arguments into one fix.

  - date: 2026-12-12
    kind: post
    post: the-benchmark-that-grades-memory-not-the-model
    why: >
      A benchmark that measures the gap head-on: across 54 LLMs on real
      long-horizon user traces, lifelong memory and scale both help yet
      frontier models stay far from robust personal intelligence. It
      quantifies what earlier posts argued qualitatively — retained
      memory does not deliver the personalization teams assume.

  - date: 2026-12-16
    kind: post
    post: when-agent-memory-should-refuse-to-answer
    why: >
      The constructive turn in the thread: after posts arguing memory
      stores confident claims it cannot back, CertMem borrows 'certain
      answers' from inconsistent-database theory so memory abstains,
      with a reason, instead of inventing a winner under stale or
      partially ordered evidence.

  - date: 2026-12-24
    kind: post
    post: your-agents-memory-writer-shouldnt-be-a-prompt
    why: >
      The constructive turn in the skeptical thread: if you keep memory
      at all, the writing step is a trainable component with a
      measurable token cost. MemoraX W1's dedicated writer and its
      quality-versus-efficiency modes make 'do memory better' an ops
      decision rather than a prompt you tune by feel.

  - date: 2026-12-25
    kind: post
    post: when-agent-memory-should-be-code-not-context
    why: >
      Carries the thread's prescriptive turn further: MemAP agrees
      context-pasted memory stays merely advisory, then shows executing
      stored experience as a program beats contextual reuse, reaching
      twice A-MEM's Hit@5 at the largest scale tested. The 'memory as
      code' answer to the running case against context-dumped memory.

  # routine:append-here — sources-daily inserts new entries above this line.
  # Hand-written entries are safe anywhere in this list; the routine only
  # inserts, and only for posts whose slug is not already present.
---
