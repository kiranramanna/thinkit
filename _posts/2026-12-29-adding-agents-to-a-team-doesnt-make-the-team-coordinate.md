---
layout: post
title: "Adding Agents to a Team Doesn't Make the Team Coordinate"
date: 2026-12-29 15:05:49 +0000
categories: [agentic-ai, enterprise-ai, llm-ops, research]
source: hf-papers
source_id: "2612.42483"
discussion_url: https://huggingface.co/papers/2612.42483
source_url: https://arxiv.org/abs/2612.42483
---

Most agent demos are single-user: one human, one agent, one goal. The moment you drop that agent into a real team — distributed knowledge, people who disagree, someone who can approve and someone who can't — the single-user assumptions quietly become bugs. This survey's framing is the useful part: adding an agent to a group doesn't produce teamwork, and without cross-stage governance it actively subtracts it.

The failure modes named in [the arXiv survey](https://arxiv.org/abs/2612.42483) are exactly the ones that bite in enterprise deployments. Agents lose track of who approved what. They leak private context from one channel into another because the permission model lived in a prompt, not in the runtime. And they shift the checking-and-repair burden back onto the humans they were supposed to help — which is how you end up with an "automation" that costs more attention than it saves.

What I find valuable is that the authors trace mechanisms across stages — information sharing, team memory, requirement processing, execution, permission governance, verification — then show how a mechanism that works in isolation fails at the transition between stages. That matches my experience: your retrieval is fine, your planner is fine, and the system still fails at the seam where one agent hands state to the next and the approval status doesn't come with it.

Their open problems read like a backlog: decision-state tracking, permission continuity, commitment stability when the plan gets rewritten mid-flight. The [HF paper page](https://huggingface.co/papers/2612.42483) links the collected resources. My read: multi-user agent governance isn't a model problem at all, it's a distributed-systems problem wearing an LLM costume — and we'll solve it with boring things like audit logs and permission continuity, not better prompts.
