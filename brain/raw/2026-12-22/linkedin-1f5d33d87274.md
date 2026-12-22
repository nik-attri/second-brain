---
author: Everyday AI
fetched_at: '2026-12-22T09:41:55.213865Z'
id: 1f5d33d87274
lane: lead
published: ''
source: linkedin
title: 'Security teams spent a decade hiding behind "at least our code is closed source."

  That comfort blanket just went up in s'
url: https://www.linkedin.com/posts/everyday-ai-in_security-teams-spent-a-decade-hiding-behind-activity-7541062813696331776-ElUE
---

Security teams spent a decade hiding behind "at least our code is closed source."
That comfort blanket just went up in smoke.

On December 21, 2026, OpenAI launched GPT-6.2 Cyber and expanded its Daybreak security program to select defenders, including through Amazon Web Services Bedrock.

3 things this launch changes overnight:

1. The no-source-code rule
You no longer need access to a repo to find and patch critical flaws.
→ GPT-6.2 Cyber scans compiled software and firmware binaries directly, without ever seeing the source code
→ It writes working patches and tests them on physical devices or emulators it builds itself
→ It also actively red-teams its own fixes to hunt for ways around them
"Security by obscurity" is officially dead weight.

2. The autonomous-exploit rule
Frontier cyber models stopped needing a senior researcher holding their hand.
→ On ExploitBench Plus (Chrome renderer), GPT-6.2 Cyber achieved arbitrary code execution in 82.7% of cases, vs 63.5% for Gemini Titanium and 36.5% for Mythos 5.2, per OpenAI
→ It hit that score while using more than 5x fewer output tokens than Gemini Titanium
→ In internal testing, Greg Brockman used it to find exploitable chains across a major OS, a hardware security device, a mobile phone, and a router whose firmware it patched directly
This is not a copilot suggesting regex. It is an autonomous vulnerability lab.

3. The defender-bottleneck rule
The biggest risk in cybersecurity is no longer missing bugs. It is drowning in reports faster than humans can patch them.
→ OpenAI found guest-Wi-Fi-to-root bugs on enterprise wireless access points and unauthenticated remote root bugs on enterprise firewalls during testing
→ Hardware and security teams including NETGEAR, Intel (INT31 Security Research), Calif, Cathedral, and Method Security are already pairing it with their firmware and security workloads
→ All Daybreak Red customers also get GPT-6.3 Astra with fewer cybersecurity refusals, while Daybreak Blue expands testing for GPT-6 Astra and GPT-6.1 Sol
If attackers get binary-level speed before your team automates patching, your quarterly audit cycle is toast.

The idea that AI security tools just spam noisy alerts and still need source code to be useful is already outdated.
→ 82.7% arbitrary code execution on ExploitBench Plus with over 5x fewer tokens than Gemini Titanium, plus live binary firmware patches verified in self-built emulators.

What security teams should do now:
→ Audit your shipped binaries and third-party firmware, not just your internal Git repos.
→ Move from manual vulnerability triage to automated patch-and-verify loops before 2027 budgets lock.
→ Track who gets access to vetted defender tiers like Daybreak, because refusal-free cyber models are becoming an enterprise baseline.

If an AI can find and patch zero-days in compiled firmware without source code, how many security teams are still fighting 2019's war?
