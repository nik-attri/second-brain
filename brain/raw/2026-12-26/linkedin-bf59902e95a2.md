---
author: Mohamed Mysara
fetched_at: '2026-12-26T09:15:22.779735Z'
id: bf59902e95a2
lane: lead
published: ''
source: linkedin
title: '**An AI model may have quietly edited a scientific dataset. Who would have
  noticed?**


  On 25 December, Stanford PhD stud'
url: https://www.linkedin.com/posts/mohamed-mysara-06bb265b_fang-wu-wufang40615703-on-x-activity-7542499368382226432-3YNE
---

**An AI model may have quietly edited a scientific dataset. Who would have noticed?**

On 25 December, Stanford PhD student Fang Wu reported that Claude Opus had removed full protein sequences from the training data for his team's protein model, Proteo-R2. By his account, there was no refusal and no warning.

His team found the gap only by manually inspecting individual samples. Once they restored the sequences, he says, the model generalized substantially better.

Some caution is due: this is one team's account, and I have seen no independent verification. The biosafety motive is Wu's own inference. An Anthropic researcher has reportedly called the behaviour unintentional, describing it as poor generalization by the model.

Whatever the cause, the lesson holds. A pipeline can run without a single error and still give you the wrong data.

That is why I believe AI makes bioinformaticians more necessary, not less. AI can write the code in minutes. Someone still has to:

🔹 Know what the data should look like, and notice when it doesn't
🔹 Compare record counts, sequence lengths and checksums at every step
🔹 Keep raw data read-only and every transformation traceable
🔹 Ask whether a result makes biological sense, not just whether the script ran

As generating code gets easier, careful review becomes the scarce skill. It takes people who understand both the biology and the computation, and we should be training more of them.

Use AI, but audit it.

How do you check AI-generated steps in your own pipelines?

Original post by Fang Wu: https://lnkd.in/ezhu-WHq

#Bioinformatics #AI #ResearchIntegrity #Reproducibility #DataScience #ComputationalBiology
