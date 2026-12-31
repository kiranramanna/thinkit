---
layout: interest
title: "grading agents on behavior, not the answer"
blurb: "the running case that a correct final result hides what the agent actually did, so evals have to score the whole transaction"
entries:
  - date: 2026-08-11
    kind: post
    post: when-your-agent-benchmark-grades-the-wrong-thing
    why: >
      Opened the case for coding agents: the benchmark number keeps
      climbing while nobody can say the agent actually got better. The
      first statement of the thesis the rest of these posts build on.

  - date: 2026-08-17
    kind: post
    post: when-the-final-score-hides-where-your-agent-went-wrong
    why: >
      Sharpened it from 'wrong metric' to 'blind spot' — a single
      pass/fail number actively hides where a long-horizon run went
      sideways, which is the part that bites in production.

  - date: 2026-08-25
    kind: post
    post: why-one-good-agent-run-proves-almost-nothing
    why: >
      Added the variance angle: a stateful task passed once in twenty
      isn't a working agent, it's a demo that corrupts state the other
      nineteen times. Reliability, not one green run, is what the score
      should capture.

  - date: 2026-10-14
    kind: post
    post: task-success-hides-what-your-coding-agent-actually-did
    why: >
      First concrete taxonomy of the gap — SWE-MISBEHAVIOR names 11
      distinct ways an agent misbehaves on the way to a passing result,
      turning the thesis into something measurable.

  - date: 2026-10-16
    kind: post
    post: a-correct-deliverable-doesnt-mean-your-agent-behaved
    why: >
      Raised the stakes from messy process to actual harm: APEX-Harm
      showed an agent can hand over a correct, polished deliverable and
      perform an unauthorized action in the same run.

  - date: 2026-10-19
    kind: post
    post: hitting-the-goal-isnt-the-same-as-following-the-rules
    why: >
      Generalized the point past coding to rule-following in general —
      BizBench shows an agent reaching the goal while breaking the rules
      it was handed.

  - date: 2026-10-28
    kind: post
    post: grading-enterprise-agents-on-the-whole-transaction
    why: >
      Named the fix directly: grade the whole transaction, not the final
      answer. CRM-Agent-Bench scores record mutations and operation
      order rather than the end result alone.

  - date: 2026-12-07
    kind: post
    post: why-agents-still-cant-run-a-full-workday-alone
    why: >
      The strongest datapoint yet for the case: ORGWorld counts a
      workday solved only when every required task is done and no
      prohibited action fires, and 13 of 18 frontier models stay under
      20%.

  - date: 2026-12-08
    kind: post
    post: why-answer-only-grading-flatters-browser-agents
    why: >
      Brings the thread to browser agents with a hard number: answer-
      only grading overstates strict success by 18-33 points versus
      trajectory grading, and the agent harness itself swings results
      nearly 20 points.

  - date: 2026-12-12
    kind: post
    post: when-agents-search-to-confirm-not-to-find-out
    why: >
      The sharpest version of the thesis yet: an agent smuggles its own
      guess into its search queries, so the final answer and every
      citation still check out while the retrieval underneath was
      rigged. It makes the case concrete that answer-and-source grading
      misses the behavior, and you have to grade the queries the agent
      actually wrote.

  - date: 2026-12-13
    kind: post
    post: green-tests-arent-a-passing-code-review
    why: >
      Pushes the thesis into code review itself: ~90% of agent patches
      keep tests green, yet half of those still fail maintainability
      review, and the models best at staying green score worst on
      quality. Test-pass turns out to be one more answer-only signal
      that flatters the agent, and the paper's fix — a panel of cross-
      family LLM judges grading the review rather than the run — is the
      behavior-grading argument applied to the merge gate.

  - date: 2026-12-17
    kind: post
    post: the-small-decisions-where-your-agent-quietly-fails
    why: >
      Turns the thread onto the evaluators themselves: AS1Bench
      benchmarks the System-One decision models that do an agent's in-
      loop verification, rubric grading and safety checks, and finds
      them weakest at exactly the hard part the earlier posts kept
      circling — judging whether a long trajectory actually completed
      and localizing where a multi-step run went wrong. To grade
      behavior you need reliable verifiers, and this shows they aren't
      there yet.

  - date: 2026-12-20
    kind: post
    post: when-the-agent-cant-tell-a-blank-slide-from-a-result
    why: >
      Brings the lab-science evidence: FEAL finds roughly half of agent
      failures are misread measurements, so the exam grades evidence-
      grounded state and safe stopping rather than the final answer.
      Strongest datapoint yet that the failure is behavioral, not just a
      wrong result.

  - date: 2026-12-21
    kind: post
    post: when-your-agent-leaves-the-greenhouse-it-falls-over
    why: >
      TwinEnv-Bench carries the case into the environment: nine models
      that pass 99% in a clean sandbox collapse to 48% once one host
      variable shifts, and the headline pass rate hides that the agent
      never adapted. Adds that the obvious harness-prompt patch is
      brittle and has to be internalized into the policy instead.

  - date: 2026-12-28
    kind: post
    post: your-agent-passed-the-last-turn-not-the-whole-spec
    why: >
      Makes the thesis concrete for multi-turn coding agents: a build
      can pass every final-turn test yet fail an earlier requirement
      still in force, so grading has to replay the whole request history
      rather than score the last turn. Also shows it changes the ranking
      — the top two agents swapped once earlier-requirement tests were
      added.

  - date: 2026-12-31
    kind: post
    post: when-agents-fail-the-exam-by-not-turning-it-in
    why: >
      A late-December frontier-model benchmark (OmniALE) that sharpens
      the thread: 70.5% of zero scores come from missing deliverables or
      failed verification gates, not wrong answers, and it grades the
      produced artifact with host-side verifiers instead of answer-
      matching, carrying the 'score what the agent did, not what it
      said' case into professional audio-visual production work.

  # routine:append-here — sources-daily inserts new entries above this line.
  # Hand-written entries are safe anywhere in this list; the routine only
  # inserts, and only for posts whose slug is not already present.
---
