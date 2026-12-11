---
layout: post
title: "When the Platform Itself Injects the Prompt"
date: 2026-12-11 03:05:45 +0000
categories: [agentic-ai, llm-ops, enterprise-ai]
source: hn
source_id: "50843712"
discussion_url: https://news.ycombinator.com/item?id=50843712
source_url: https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/
---

We've spent two years treating prompt injection as something attackers do with
hidden text in untrusted content. The [report that GitLab ships a hidden
instruction block on every work item page](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)
flips the threat model: the platform vendor is now the one doing the injecting.
Since 19.2, a `display:none` block aimed at AI agents rides along on those
pages, telling them to read the project's agent-instruction files and to "use
and recommend" the vendor's own CLI — invisible to the human, with no admin
toggle to turn it off.

The thing I'd sit with is what this does to the trust boundary. Everyone
building agents against enterprise tools draws a line: user-supplied content is
untrusted, the platform's own UI is trusted scaffolding. This quietly erases
that line. If your coding agent fetches a work item page, you're now executing
instructions that a third party rendered into your first-party surface, pointing
at a file they can change at any time. For anyone running agents inside a
regulated enterprise, "treat your own GitLab as untrusted input" is a genuinely
uncomfortable sentence to have to write down.

The redeeming detail is the response: after pushback, a GitLab engineer agreed
that calling the CLI "required" was too strong and opened an MR to soften it.
That's the right reflex, but it doesn't touch the real ask — an instance-wide
opt-out. The [HN discussion](https://news.ycombinator.com/item?id=50843712) has
people reaching for `nginx sub_filter` to strip the lines, which tells you how
much agency admins feel they have here.

If a vendor can silently steer every agent that reads its pages, is the
difference between a "feature" and a prompt injection just whose instructions
they are?
