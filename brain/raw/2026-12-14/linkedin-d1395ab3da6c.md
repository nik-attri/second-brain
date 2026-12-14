---
author: Ash Zade
fetched_at: '2026-12-14T18:11:11.525049Z'
id: d1395ab3da6c
lane: lead
published: ''
source: linkedin
title: "Great question from this interview with The Verge: \n“How do we produce trustworthy,\
  \ accurate context for agents to use a"
url: https://www.linkedin.com/posts/ash-zade-19579a1a_stack-overflows-boss-insists-it-isnt-dying-activity-7538298671973580800-kym8
---

Great question from this interview with The Verge: 
“How do we produce trustworthy, accurate context for agents to use and humans to use inside companies in this new world that we’re entering into?” 

After years of researching and building for trust and AI, I’ve found that we actually judge trust using three simple criteria:
1. Is the author an expert?
2. Is the information recent?
3. Does it come from a reliable source?

Judging that manually is easy. Building a system that evaluates all existing and new company knowledge against those criteria is not. Here’s the gist of how we did it:

First, we built a system that generates a ranked list of subject matter experts (SMEs) by topic across an organization—a list that evolves over time as new data comes in.

Next, we use that list to score all knowledge based on source trustworthiness and SME authorship or endorsement.

If the score clears a high threshold, the knowledge is labelled "Verified." If it falls below, it’s flagged as "Needs Verification," and the system connects the user or agent directly to the right SME to review it.

It turns trust into a continuous loop: every time an agent or human hits a low-trust answer, the right expert gets pulled in, and the company's knowledge base gets stronger.

https://lnkd.in/gGm-8d_J
