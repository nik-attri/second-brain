---
author: Muhammad Zeshan Sarwar
fetched_at: '2026-12-06T11:09:54.999288Z'
id: 4a13a62e95af
lane: lead
published: ''
source: linkedin
title: 'Your leads arrive on 3 channels. Your team reads them on 3 screens. Half of
  them get a reply too late.

  I built an n8n wo'
url: https://www.linkedin.com/posts/muhammad-zeshann_n8n-automation-salesops-activity-7535186134101028864-8UNt
---

Your leads arrive on 3 channels. Your team reads them on 3 screens. Half of them get a reply too late.
I built an n8n workflow that fixes that.
Web form, Gmail and WhatsApp now feed one pipeline:
→ AI reads each message and pulls out name, company, budget and urgency
→ Scores it 0 to 100 and filters spam
→ Sorts it into Hot, Warm or Cold, and Hot leads hit Slack instantly 🔥
→ Logs everything to Google Sheets and spots repeat senders, so nobody gets two replies
→ Drafts a personalised first reply in the sender's language, ready to review or send
How I tested it: a version with mock data pinned runs end to end with no credentials. I ran it on a real n8n engine with 13 messages: hot, warm, cold, spam, repeat, internal sender, WhatsApp image and a prompt-injection attempt. Every route behaved as expected.
✅ Built for Real Operations (Not Just a Demo)
Includes a safe test vs. live switch, flags WhatsApp attachments for manual follow-up, and sends instant Slack alerts with full diagnostics if anything ever fails.
If your sales or ops team is drowning in manual lead routing, inbox triage, or disconnected tools, send me a DM. I'd be happy to show you how a custom n8n workflow like this can fit your stack.
#n8n #Automation #SalesOps #LeadGeneration #AI
