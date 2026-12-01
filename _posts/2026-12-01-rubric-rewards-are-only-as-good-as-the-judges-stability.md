---
layout: post
title: "Rubric Rewards Are Only as Good as the Judge's Stability"
date: 2026-12-01 14:05:36 +0000
categories: [research, llm-ops]
source: hf-papers
source_id: "2611.39795"
discussion_url: https://huggingface.co/papers/2611.39795
source_url: https://arxiv.org/abs/2611.39795
---

Most teams bolt an LLM judge onto their RL loop and treat its verdicts as ground truth. [RAR^2](https://arxiv.org/abs/2611.39795) is a reminder that a rubric reward you can't trust is worse than no reward — it drags the policy toward whatever the judge happens to be inconsistent about. The useful framing is to split rubric signals on two axes: can a rubric *discriminate* between responses, and is that judgment *stable* when you re-run it.

- 🎯 Within-response variance measures stability; between-response variance measures discrimination — you want both, not just a confident-looking score.
- 🔍 A Beta-Binomial random-effects model checks whether a rubric's apparent discrimination is actually backed by stable verdicts, then a reliability gate drops the ones that aren't.
- 📊 The gains hold across model sizes and tasks, and raise agreement with expert judgment across different judge models.
- ⚠️ Standard Rubrics-as-Rewards quietly assumes noise-free verdicts — which is exactly where reward hacking slips in.
- 💡 This lands straight on eval harness work: a rubric that flaps between runs isn't a weak signal, it's an actively misleading one.

I build micro-judges for roughly this reason, and the quiet failure mode is always the same — a criterion that looks discriminative in aggregate but is really just the judge being moody. A variance gate before a rubric is allowed to touch the reward is the kind of unglamorous fix that saves a training run. Full method is on the [arXiv page](https://arxiv.org/abs/2611.39795) and the [HF paper page](https://huggingface.co/papers/2611.39795). How many of your eval rubrics would survive being run five times on the same output?
