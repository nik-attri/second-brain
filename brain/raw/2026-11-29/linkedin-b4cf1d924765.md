---
author: Mayank Singh
fetched_at: '2026-11-29T11:14:31.080193Z'
id: b4cf1d924765
lane: lead
published: ''
source: linkedin
title: I got tired of scanners flagging irrelevant exploits on basic service banners—so
  I built my own recon and triage engine.
url: https://www.linkedin.com/posts/mayank-singh-34019340b_vapt-penetrationtesting-cybersecurity-activity-7532652930546520064-5r-D
---

I got tired of scanners flagging irrelevant exploits on basic service banners—so I built my own recon and triage engine.
Excited to share White Dragon (v10.2), a custom Python reconnaissance and vulnerability triage framework I built for authorized VAPT engagements.
Instead of drowning in noisy banner-to-CVE matches, it pairs fast network probing with heuristic Exploit-DB scoring to cut through false positives and produce clean HTML and JSON dossiers.
What it does:
Multi-threaded TCP port scanning with passive OS TTL cues and service banner probing
SSL/TLS protocol and certificate inspection
Version-aware Exploit-DB correlation with false-positive filtering (gap penalties, upper-bound checks, and platform/sub-project cues)
Automated HTML dossiers for stakeholders and structured JSON outputs for automation pipelines
Available for freelance VAPT engagements across Web, Network, Mobile, and AI/LLM security. If your team wants thorough, manual-led testing backed by custom tooling, send me a DM to discuss scope or request a sanitized sample report.
What slows down your recon or vulnerability triage workflow the most?
#VAPT #PenetrationTesting #CyberSecurity #Python
