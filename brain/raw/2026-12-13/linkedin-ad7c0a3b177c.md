---
author: Rahul Mehta
fetched_at: '2026-12-13T16:51:43.830399Z'
id: ad7c0a3b177c
lane: lead
published: ''
source: linkedin
title: 'We analysed 600 questions our customers asked our AI. Here''s what we learned
  about building AI people can trust.


  When w'
url: https://www.linkedin.com/posts/rahulsaas_ai-productmanagement-edtech-activity-7537919731375312896-Hx9i
---

We analysed 600 questions our customers asked our AI. Here's what we learned about building AI people can trust.

When we launched Ask FreshAI, the AI assistant inside FreshLearn, we thought we had a pretty good idea of what course creators would ask.

We were wrong. And that was a good thing.

Over two months, admins from 150+ academies asked Ask FreshAI more than 600 questions.
We went through every single question, manually categorised them, and evaluated whether our AI actually delivered the right answer.

One big lesson stood out.

Building a useful AI assistant is less about how smart it sounds and more about how much users can trust it.

Here's what we learned.

1. Customers don't speak your product's language.

They don't care about your feature names or how your database is structured.
They ask questions in their own words:

How much did I make this month?
Who hasn't logged in for a while?
How do I set up my checkout page?

A typical AI assistant might confidently guess an answer or simply say it cannot help.
Both are frustrating. But a wrong answer is much worse.

2. Not every question should be answered from the same source.

We discovered that our customers ask two fundamentally different types of questions.

"How do I...?" questions need answers from our help centre and product documentation.

"How many, who, how much...?" questions need answers from the admin's actual academy data.

For example:
How much revenue did I generate? → Live payment data.
How do I create a checkout page? → Product documentation.
Who hasn't logged in, and how do I remind them? → Academy data + product documentation.

We didn't build one smart brain. We gave the assistant two trusted sources and taught it when to use each.

That made a huge difference.

3. Three principles we refused to compromise on.

→ Never estimate. If the data isn't available, say so. Don't invent numbers just to sound intelligent.

→ Every "no" should have a next step. If the assistant cannot do something, point the user to 
the exact report, download or help article that can.

→ Design for failures too. If a data lookup fails, the user should still know where to find the information in the dashboard.

4. Measure AI against real customer questions, not impressive demos.

We evaluated all 600 questions:

Did the assistant answer correctly?
Was some data missing?
Was the information something our platform doesn't track?
Should the assistant have asked a clarifying question?

We then fixed the biggest gaps.

We added missing data, improved how the assistant identifies the right source, and made sure every limitation leads to a useful next step.

With our latest update, we're targeting:

80%+ of real customer questions answered directly.
Another 8% handled through clarifying questions.

And every improvement is tested against real customer scenarios before it ships.

So, what did we learn?

You don't necessarily need a bigger model to build a better AI product.

Sometimes, you need better data, clearer rules, reliable sources and a thoughtful approach to handling what the AI doesn't know.

The AI handles understanding and explaining.

The facts come from trusted sources.

Don't measure how smart your AI sounds. Measure how often it's right, and what it does when it can't be.

That's the philosophy we're taking forward as we continue building Ask FreshAI at FreshLearn.

#AI #ProductManagement #EdTech #CustomerExperience #SaaS #FreshLearn
