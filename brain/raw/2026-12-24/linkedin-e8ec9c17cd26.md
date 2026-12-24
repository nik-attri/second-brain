---
author: Shahaf G.
fetched_at: '2026-12-24T09:38:33.878855Z'
id: e8ec9c17cd26
lane: lead
published: ''
source: linkedin
title: For the past several weeks, we've been in a constant fight with threat actors
  using agentic offensive frameworks (AOFs)
url: https://www.linkedin.com/posts/shahaf-g-9b3470224_aof-artex-activity-7541790146841587712-fOn-
---

For the past several weeks, we've been in a constant fight with threat actors using agentic offensive frameworks (AOFs) like ARTEX, detecting and containing them with the Mars platform.
Are they easy to detect? yes, if you have a solid program, custom detection rules and an active SOC (good luck to anyone using an MSSP or a tier2 MDR). 
But that's not enough - every alert fires, everyone feels great, and you still lose, because now a human has to do something about it.

HOW THEY GET IN
If there's a hole in your perimeter - and there is, they'll likely find it. They'll happily probe you for weeks. They don't get bored. We are seeing this, this is not a marketing fluff vendor talk. This is going on now for more then a month. 
No, they're not breaking quantum cryptography. It's exposed APIs with no WAF, basic SQLi, SSRF and misconfigurations. You know, the stuff from that pentest report you were definitely going to get to. Yes, we also saw NemesIIS, but an RCE that easy to weaponize is a rare gift. You can go on the prevention route - good luck with that, we have not seen one organization what could hold his ground.. not one. 

WHERE YOU LOSE
Once inside, they gain ground fast. Not "in minutes or seconds", that's bullshit - Just faster than your SOC, which is all they need.
Every token, password or secret they find in a backup or a repo gets used, quickly, to go deeper. Each step gives them more access, and gives you more credentials to rotate. Manually. Good luck. The lateral movement that we have seen was 98% based on credentials not CVEs. 

So ask yourself:
Would my SOC catch initial access in a low severity alert and tie it to the full attack chain? You do read the low severity alerts, right?
It's 2 AM. The only person who can take down the web-shelled server is the WordPress admin. Does anyone even have his number?
Your K8s cluster is compromised. Does your SOC have the rights to cycle its tokens, or do they open a ticket?

WHAT HAS TO CHANGE
Autonomous first response. Let platforms block IPs, domains, users and services on their own. If it's easy to roll back, automate it. Yes, it might break stuff. You know what else breaks stuff? The attacker. And before you say SOAR: no. Nobody is writing another playbook at 2 AM. Investigation → conclusion → reaction. That's it. CISOs - be leaders, talk to your board and let them know that they need to except that you might break stuff if they want to keep their business.    
 
Machine-speed credential cycling. Track every secret the attacker could have touched, assume they're all compromised (they are), and rotate them fast.
Clear ownership. Who owns this system, and who can rotate its secrets? If the answer is "let me check", you have your answer.

TL;DR: solid detections, machine-speed investigation, autonomous initial action, and machine-speed containment and credential cycling. Those are your priorities for the next 3 months.
Or keep the human in the loop. The attackers love him.

Stay tuned.

Mars Security

#AOF #ARTEX
