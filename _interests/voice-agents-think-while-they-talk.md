---
layout: interest
title: "voice agents that think while they talk"
blurb: "the running case that a voice agent's real problem is the silence while it reasons, and the fix is to overlap speaking with thinking and tool calls"
entries:
  - date: 2026-09-17
    kind: post
    post: voice-agents-that-think-while-theyre-still-talking
    why: >
      The opening framing: named the dead air while the model reasons as
      the thing that actually kills a voice agent, and argued the agent
      should start speaking before the reasoning is finished.

  - date: 2026-10-23
    kind: post
    post: what-voice-agents-should-do-while-youre-still-talking
    why: >
      Recast that latency as a scheduling problem via Heartbeat
      Thinking: the agent reasons on a clock during the user's turn
      rather than only after it, turning 'speak early' into a concrete
      loop.

  - date: 2026-12-09
    kind: post
    post: a-voice-agent-that-keeps-talking-while-the-tools-run
    why: >
      The full-duplex, open-source turn. AmphionLive makes the overlap
      architectural with async delegation and 80ms barge-in, extending
      the idea from reasoning latency to tool-call latency.

  - date: 2026-12-17
    kind: post
    post: full-duplex-turns-barge-in-into-the-main-loop
    why: >
      First flagship product to ship the thesis: Google's full-duplex
      Duplex 1 makes simultaneous listen-and-talk and barge-in the
      default, moving the argument from research technique to a shipped
      (beta) model and exposing where the stack breaks.

  - date: 2026-12-19
    kind: post
    post: a-voice-agent-that-watches-while-it-listens
    why: >
      GPT-Live-1.2 extends the full-duplex thesis from voice to video:
      listening, speaking, and watching camera or screen frames at once
      while delegating hard reasoning to a frontier model. The same
      overlap-while-thinking loop, now multimodal and shipped in a
      flagship, with a tunable speech_eagerness knob exposing barge-in
      timing as an API parameter.

  # routine:append-here — sources-daily inserts new entries above this line.
  # Hand-written entries are safe anywhere in this list; the routine only
  # inserts, and only for posts whose slug is not already present.
---
