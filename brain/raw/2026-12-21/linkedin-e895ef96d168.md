---
author: Andrey Mozheyko
fetched_at: '2026-12-21T09:55:47.779015Z'
id: e895ef96d168
lane: lead
published: ''
source: linkedin
title: 'One of the best decisions we made on a recent AI underwriting project was
  to leave AI until the end.


  Our client, a supp'
url: https://www.linkedin.com/posts/mozheyko_one-of-the-best-decisions-we-made-on-a-recent-activity-7540705877301989376-66NJ
---

One of the best decisions we made on a recent AI underwriting project was to leave AI until the end.

Our client, a supply chain finance provider, wanted to speed up underwriting. Preparing a credit memo took around two weeks. Analysts were working with emailed spreadsheets, manually entering data and reviewing documents.

It was an obvious candidate for AI automation.

But I was more interested in what would happen around the model. How would we protect applicant identities? How would an underwriter explain a credit decision six months later? What would happen if the model got something wrong?

We built the operational workflows and portals first. We designed a separate mechanism for anonymizing documents before they reached the model and kept credit decision-making within a deterministic rules engine.

By the time we introduced the LLM, its responsibilities were clearly defined. It would prepare the credit memo, while borderline cases would remain with the underwriter.

Seven months into the project, credit memo preparation was down from two weeks to around four hours.

What I particularly like about this project is that the client ended up with a platform they could potentially license to other funders.

I think there's a lesson here for fintech teams planning AI adoption. It's worth spending more time designing the environment in which AI will operate. In regulated industries, those architectural decisions can have a much longer-lasting impact than the choice of the model itself.

I'd be curious to hear how other engineering teams approach this. At what stage of product development do you introduce AI?

Full case study: https://lnkd.in/d_7-Mg_X
