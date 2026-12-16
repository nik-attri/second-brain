---
author: Vishal Kumar Mishra
fetched_at: '2026-12-16T13:50:37.532050Z'
id: 256ca6ad0580
lane: lead
published: ''
source: linkedin
title: 'Everyone in Intune talks about Win32 apps for Windows. Mac app deployment?
  Feels like the leg day nobody wants to do.

  So'
url: https://www.linkedin.com/posts/vishal-kumar-mishra-703429202_everyone-in-intune-talks-about-win32-apps-activity-7538963103187861504-05qR
---

Everyone in Intune talks about Win32 apps for Windows. Mac app deployment? Feels like the leg day nobody wants to do.
So here is how I deployed a VPN client to Macs with Intune.
The problem: the old app was failing on every Mac, and the script that pushes the VPN profile was failing too.
What I did first: installed it manually on one Mac and noted every step and every pop-up the user would see.
Then I automated each of those steps in Intune:
→ Installer: set to install only the modules we need (VPN + DART)
→ Pre-install script: removes the old AnyConnect version
→ Post-install script: adds the VPN profile, so the server shows up in the app
→ Configuration profile: pre-approves the Mac permissions (system extension, Full Disk Access, background items), so the user doesn't have to click "Allow"
→ Daily shell script: a backup, in case the profile is missing on any Mac
→ Detection rule: only the main app's bundle ID, so Intune reports the install correctly
Result on the pilot Mac: installed successfully.
The lesson: on a Mac, installing the app is only half the job. The other half is permissions, and those come from a configuration profile.
Do the manual install once, write everything down, then automate it. Works better than any shortcut.
