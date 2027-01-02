---
layout: post
title: "In an Agent Loop, a Wrong Guess Is Just Search"
date: 2027-01-02 04:05:14 +0000
categories: [agentic-ai, llm-ops]
source: lobsters
source_id: "y8xygr"
discussion_url: https://lobste.rs/s/y8xygr/agents_don_t_hallucinate
source_url: https://lucumr.pocoo.org/2027/1/1/agents-dont-hallucinate/
---

Armin Ronacher's [latest post](https://lucumr.pocoo.org/2027/1/1/agents-dont-hallucinate/) is the clearest articulation I've seen of something my eval data keeps hinting at: inside an agent loop, the behavior we keep calling hallucination is mostly productive guessing that the loop then corrects.

- 🎯 **In-context learning is the whole engine** — the model adapts to tool output from earlier turns, so a wrong guess on turn 2 is just context for turn 3, not a failed answer the way it would be in one-shot use.
- 🔍 **Guessing narrows the search** — his agent reverse-engineered a toy language from nothing but a compiled binary by probing, reading error messages, and retrying. The willingness to make things up is what made it fast, not what made it wrong.
- ⚠️ **Good error messages do the heavy lifting** — interpreters, strict validators, and tools like Lean push back hard enough to correct even a weak model. Your feedback surface matters more than your model tier.
- 💡 **Progressive disclosure beats front-loading** — instead of stuffing a 2,000-token tool description into context, let a bad call teach the agent what's valid. My tool specs have been getting shorter for exactly this reason.
- 📊 **What survives is what nothing tested** — the errors that persist aren't wild inventions; they're the one claim no test exercised. That's an eval-coverage gap, not a model defect.
- ⚡ **The uncomfortable corollary** — the same probe-and-correct ability that reverse-engineers a compiler also makes agents effective at attacking systems they can only observe from the outside.

The [Lobste.rs thread](https://lobste.rs/s/y8xygr/agents_don_t_hallucinate) picks up the obvious follow-on: if capability is something you discover by trying rather than something you assume, every "the model can't do that" from a year ago deserves a rerun. When did you last re-test a task you'd written off as beyond the model?
