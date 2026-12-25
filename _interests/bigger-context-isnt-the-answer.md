---
layout: interest
title: "bigger context isn't the answer"
blurb: "the running case that long-horizon agents need managed context, not a longer window"
entries:
  - date: 2026-08-23
    kind: post
    post: when-more-context-makes-your-coding-agent-worse
    why: >
      Opened the thread with a paired ablation showing more context
      actively degrades a coding agent — the evidence the rest of the
      arc is built on.

  - date: 2026-08-31
    kind: post
    post: context-management-is-the-agent-loop-nobody-tuned
    why: >
      Named the real lever: long-horizon agents fail as the working
      context grows and drowns the signal, and bolted-on summarization
      isn't management.

  - date: 2026-10-08
    kind: post
    post: give-the-agent-a-ledger-not-a-bigger-context-window
    why: >
      The architectural turn — keep an external ledger of state the
      agent reads back, instead of widening the window to hold
      everything in view.

  - date: 2026-11-05
    kind: post
    post: when-short-context-beats-a-bigger-window
    why: >
      The strongest form of the claim, backed by a paper showing
      compaction costs little accuracy and proposing semantic state
      space models — the 'you may not need long context at all' close.

  - date: 2026-11-12
    kind: post
    post: agents-read-too-much-and-bigger-models-dont-fix-it
    why: >
      Moves the control point to admission time: stop the tokens at the
      read, not after they flood the window. The new beat is that the
      strongest model tested (Opus 5) still over-reads up to 17x, so
      capability never erases the reading bottleneck either.

  - date: 2026-11-26
    kind: post
    post: who-manages-the-agents-context-model-or-harness
    why: >
      Moves the thesis from whether to manage context to who manages it:
      the model deciding when and what to compact through a context API,
      and the first result that inference engines have to co-design KV-
      cache editing for it to be cheap.

  - date: 2026-11-27
    kind: post
    post: what-your-agent-should-forget-to-keep-improving
    why: >
      Adds the retention-side ablation the case was missing: keeping
      individually accessible records of each attempt (context folding)
      beats collapsing them into a rolling summary, by up to 19.2%.
      Turns 'don't grow the window' into 'don't just summarize what you
      keep, either.'

  - date: 2026-11-28
    kind: post
    post: the-ceiling-on-letting-llms-engineer-their-own-context
    why: >
      Marks the limit of the case: even when the LLM engineers its own
      context there is a ceiling — a caution the thread needed before
      trusting self-managed context.

  - date: 2026-12-02
    kind: post
    post: letting-the-agent-manage-its-own-context-window
    why: >
      Self-Context makes compaction reversible with fold/unfold plus an
      editable working graph, a direct answer to the thread's recurring
      complaint that irreversible compaction throws away the finding you
      need later.

  - date: 2026-12-12
    kind: post
    post: stop-making-your-agent-recompute-its-own-state
    why: >
      Latest turn: answers the model-or-harness question directly, with
      Perdura's runtime keeping task state as a running program and
      showing the model a projection, cutting the cost of re-deriving
      state from the transcript each step.

  - date: 2026-12-25
    kind: post
    post: when-a-handoff-quietly-rewrites-the-agents-task
    why: >
      Extends the case from the write side: even state deliberately
      carried forward in natural language gets reshaped. 16.8% of
      single-step handoffs silently flip a claim's status (a requirement
      becomes a suggestion), and agents reverse 32.7% of their own full-
      record decisions even when every topic is still recoverable. The
      thread's prescription to keep records rather than prose summaries
      now has the failure data to back it: a natural-language handoff is
      itself a lossy compaction, not a safe record.

  # routine:append-here — sources-daily inserts new entries above this line.
  # Hand-written entries are safe anywhere in this list; the routine only
  # inserts, and only for posts whose slug is not already present.
---
