---
author: Akram Zaytar
fetched_at: '2026-12-16T13:50:37.532849Z'
id: fe9802f05045
lane: lead
published: ''
source: linkedin
title: 'We''re sharing DIRA, an agentic AI feedback loop for autonomous mapping! 🤖


  💻 Code: github.com/microsoft/DIRA

  📃 Paper: ar'
url: https://www.linkedin.com/posts/akramz_geoai-earthobservation-aiagents-activity-7538958544432369664-t-fa
---

We're sharing DIRA, an agentic AI feedback loop for autonomous mapping! 🤖

💻 Code: github.com/microsoft/DIRA
📃 Paper: arxiv.org/abs/2612.19155
🖊️ Article: opendata.aiforgood.ai/dira

We've long been interested in building simple tools that help AI agents work with geospatial data (https://lnkd.in/dJTTX-4E, https://lnkd.in/das5ZH4u). DIRA grew out of two observations:

1️⃣ Frontier AI agents are great at exploring and reasoning about remote sensing data. We built a general 𝚁𝙴𝙰𝙳 function that lets them zoom in/out, select bands, compute indices, overlay datasets, explore time series, and more. The agents decide what to look at and how.
2️⃣ They're also good at drawing on imagery. We built a 𝙳𝚁𝙰𝚆 function that lets agents label individual points or create polygons around objects of interest using pixel coordinates.

Once we know that agents can explore imagery, reason about what they see, and create labels, the challenge becomes scaling up.

We want to map large regions, sometimes entire countries. Launching a swarm of AI agents to label every pixel would be prohibitively expensive. So how do we make the most of a limited number of agent-generated labels?

We can train an ML model on those labels to produce a map of the entire region. But we can go further. Drawing on ideas from active learning, we can use the resulting map to guide the next round of labeling.

Where is the model uncertain? Which regions look wrong? Which parts of the landscape haven't we seen enough of?

We send agents back to investigate, collect new labels, retrain the model, and repeat.

This is the idea behind DIRA. The exciting part is that we don't need any ground-truth labels to get started.

For example, we used DIRA to map maize cultivation across Kenya during the 2026 long rains at 20-meter resolution, in about a day, using just 2,306 agent-generated labels. Our estimated maize areas correlated strongly with official agricultural statistics (r = 0.89 on a log scale).

As data scientists, we'd like to spend less time manually labeling imagery and iterating on models, and more time verifying the resulting maps, understanding their limitations, and providing targeted feedback.

More broadly, we want to address the scarcity of up-to-date maps in the developing world. We already collect an incredible amount of satellite imagery. What we're often missing is the capacity to turn that imagery into useful, timely maps.

We hope DIRA is a step toward changing that.

#GeoAI #EarthObservation #AIAgents #RemoteSensing #AIForGood
