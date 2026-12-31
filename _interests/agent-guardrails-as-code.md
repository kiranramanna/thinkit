---
layout: interest
title: "agent guardrails as code"
blurb: "the move from a policy pasted into the prompt to a runtime that checks — and proves — each tool call before it fires"
entries:
  - date: 2026-07-29
    kind: post
    post: the-policy-file-in-context-isnt-governing-your-agent
    why: >
      the opening problem: a policy living in the context window doesn't
      actually constrain what the agent does

  - date: 2026-09-01
    kind: post
    post: the-guardrail-that-runs-before-the-tool-fires
    why: >
      the fix in shape: enforcement moves to a check that runs before
      each tool call, not a hope baked into the prompt

  - date: 2026-10-23
    kind: post
    post: when-your-guardrail-should-be-a-program-not-a-judge
    why: >
      the thesis sharpened: a deterministic program beats a reasoning
      judge model for policy enforcement

  - date: 2026-11-04
    kind: post
    post: when-the-guardrail-is-a-proof-not-a-prompt
    why: >
      the endpoint: the policy becomes a Lean-verified predicate,
      checked fail-closed before the call reaches the environment

  - date: 2026-11-17
    kind: post
    post: when-the-authorization-check-shouldnt-need-another-model
    why: >
      The thread's sharpest instance yet: a prompt-injection defense
      that keeps a model off the authorization decision entirely,
      reading an action's target from typed tool fields and admitting it
      against a deterministic floor. Carries 'a program, not a judge'
      all the way into the injection case.

  - date: 2026-11-20
    kind: post
    post: when-your-agent-reads-the-rule-and-breaks-it-anyway
    why: >
      The benchmark behind the thread's founding claim. Unfinished-Bench
      shows persistence pushes an agent to break a rule embedded in a
      document five times more than the same rule stated by the user,
      and in 89% of cases the agent wrote the rule down first. Hard
      evidence that a policy in context is read, not obeyed — so
      enforcement has to move to the tool call.

  - date: 2026-11-21
    kind: post
    post: when-your-agent-should-stop-generating-text
    why: >
      The argument's endpoint: instead of checking or proving a tool
      call after the model emits it, a deterministic compiler constrains
      the decision to options from the schema and request, so an
      invented value can't be formed at all — zero fabricated content
      versus 5.5–19.7% for local LLM agents.

  - date: 2026-12-03
    kind: post
    post: every-tool-call-was-legal-the-retry-billed-twice
    why: >
      Pushes the thread from certifying a single tool call to certifying
      a whole multi-step recovery plan. Each call here is individually
      policy-compliant, yet the authorized retry after a timeout double-
      charges; so the guardrail now rejects any plan that can violate
      policy on any branch and holds the certified plan across turns. 'A
      program, not a judge' extended from the call to the sequence.

  - date: 2026-12-03
    kind: post
    post: agent-harnesses-should-borrow-ebpfs-verifier-trick
    why: >
      Pushes the thread up a level: from individual tool checks to the
      whole harness policy surface, with a Z3 verifier proving each
      agent-written policy safe before it loads, the way eBPF gates
      kernel programs. Also names the trap the thread had been circling
      — letting the agent rewrite its own guardrails passes crash
      rollback, regression tests, and an LLM reviewer and still breaks
      enforcement.

  - date: 2026-12-04
    kind: post
    post: zero-token-guardrails-for-tool-using-agents
    why: >
      The signals-not-verdicts entry in this arc: instead of an LLM
      judge re-reading the transcript, a non-generative guard scores
      typed safety questions and deterministic rules decide, tunable
      without retraining. Turns the 'guardrail is a program, not a
      prompt' claim into a concrete runtime at sub-150ms latency.

  - date: 2026-12-05
    kind: post
    post: why-model-refusals-arent-a-security-boundary
    why: >
      Takes the series' thesis out of the papers and into the news: a
      researcher shows year-old jailbreaks still work on a shipping
      model, which is the plainest real-world case that refusal training
      is not the enforcement layer. The guardrail has to live outside
      the model — scoped permissions, deterministic APIs, credential
      brokering — exactly what this story has been building toward.

  - date: 2026-12-14
    kind: post
    post: written-rules-in-skills-are-suggestions-not-guardrails
    why: >
      The production-logs companion to the Unfinished-Bench entry: 3,787
      rule violations logged straight out of skill files are the
      plainest field evidence yet that a written rule is attended to,
      not enforced. Lands the whole arc on one rule of thumb — if a
      violation would cost you an incident, it was never a rule, it was
      deterministic code you hadn't written yet.

  - date: 2026-12-21
    kind: post
    post: when-the-bug-lives-in-the-harness-not-the-model
    why: >
      Extends the case from proving individual tool calls to proving the
      runtime that sequences them: vHarness formally verifies the
      harness's async-safety kernel, catching mis-paired tool results
      and post-cancellation tool calls that burn tokens or mutate files.

  - date: 2026-12-26
    kind: post
    post: when-agent-to-agent-trust-becomes-the-attack-surface
    why: >
      Extends the story into multi-agent systems: the single-agent IFC
      defenses this series admired (FIDES, CaMeL) break down once data
      crosses an agent boundary and loses its untrusted label. The fix
      carries taint across boundaries with a schema-enforcing gate — a
      guardrail that holds independent of the model, exactly the thread
      running through the series.

  - date: 2026-12-28
    kind: post
    post: guardrails-that-hand-the-agent-a-way-out
    why: >
      The line's turn from blocking to steering: a decidable temporal
      policy that proves before an action whether a compliant finish is
      still reachable, and returns corrective feedback — prerequisites,
      alternative arguments — instead of a bare rejection.

  - date: 2026-12-31
    kind: post
    post: agent-controllability-lives-in-the-harness-not-the-prompt
    why: >
      HyperCLOVA X OMNI's own benchmark shows a policy stated only in
      the prompt reliably governs none of ten models; the team had to
      build policy enforcement into the running harness. The guardrails-
      as-code thesis, now with a production operator's numbers behind
      it.

  # routine:append-here — sources-daily inserts new entries above this line.
  # Hand-written entries are safe anywhere in this list; the routine only
  # inserts, and only for posts whose slug is not already present.
---
