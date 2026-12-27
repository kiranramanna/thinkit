---
layout: post
title: "Scale Only Wins Where the Data Already Does"
date: 2026-12-27 15:10:53 +0000
categories: [industry, research]
source: hn
source_id: "51061657"
discussion_url: https://news.ycombinator.com/item?id=51061657
source_url: https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology
---

The sharpest claim in [Aaron Feller's essay](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) is that in biology, domain priors like thermodynamics and stereochemistry "are not human crutches to be discarded" — they're what keeps a model tied to reality. That's the bitter lesson turned on its head. Sutton's rule that compute beats hand-engineered knowledge holds in chess and NLP because the rules are exact, self-play is cheap, and text is abundant. Biology has none of those: data is scarce, noisy, and every data point costs a wet-lab run.

This maps onto something I hit constantly outside biology. The bitter lesson gets quoted as license to throw scale at everything and delete structure. But in low-data, high-cost-of-error settings — which describes most enterprise retrieval work — priors aren't legacy baggage, they're your only defense against memorizing noise. Feller's example that AlphaFold 3 swapped equivariant machinery for a more general diffusion model and still worked is real, but he's careful to note it worked where a massive dataset already existed. Scale generalizes where the data already does.

The line that should land for anyone building AI systems is that he calls the wet lab "the only true oracle." Swap that for an eval harness grounded in real production traffic and the argument transfers wholesale. The [HN discussion](https://news.ycombinator.com/item?id=51061657) splits predictably — one camp says this is just an analogy, another says scaling laws don't hold everywhere. I lean toward Feller: the teams that win in 2027 won't be the ones with the most compute, they'll be the ones who worked out where their domain has enough clean data to let scale run — and where it doesn't, and priors still have to carry the weight.
