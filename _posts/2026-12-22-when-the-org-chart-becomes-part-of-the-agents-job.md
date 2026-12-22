---
layout: post
title: "When the Org Chart Becomes Part of the Agent's Job"
date: 2026-12-22 14:05:44 +0000
categories: [research, agentic-ai, llm-ops]
source: hf-papers
source_id: "2612.34628"
discussion_url: https://huggingface.co/papers/2612.34628
source_url: https://arxiv.org/abs/2612.34628
---

The number that reframes the multi-agent cost debate: on ProgramBench, [Self-Managing Agent Teams](https://arxiv.org/abs/2612.34628) beats a fixed 32-agent team by 8.9 points at 43% lower cost. SMAT takes the part most systems freeze at design time — who joins, who pauses, who leaves, what the shared context holds — and hands it to the team itself. Every member has equal authority to reshape the team and curate what it knows, instead of a single designer fixing roles up front or an orchestrator deciding for everyone.

That split between doing the work and organizing the work is the thing I keep running into. Most production multi-agent setups I've built or reviewed put all the intelligence into task execution and leave the topology static: fixed roles, fixed fan-out, an orchestrator that can't see far enough ahead on a long-horizon task to know the right shape. The paper's claim is that on anything long-horizon, organizing outgrows a single mind exactly the way the work does — so the org chart has to be dynamic, and dynamic by the agents, not by you.

The result that will get quoted is the SMT solver: three hours, up to 147 active agents, outscoring all five SMT-COMP 2026 track winners from scratch. I'm more interested in the cost line. Multi-agent almost always means paying in tokens for accuracy you could have bought more cheaply, and "better than a 32-agent team for 43% less" is the rare result that cuts the other way — the team stops spending agents it doesn't need. The [HF paper page](https://huggingface.co/papers/2612.34628) has the full spread across SWE-sweep and Terminal-Bench. The open question for anyone running this in production: who owns the audit trail when 147 agents each hold authority to reorganize the team mid-task?
