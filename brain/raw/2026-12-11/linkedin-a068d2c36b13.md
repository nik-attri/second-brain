---
author: Phil Smailes
fetched_at: '2026-12-11T18:51:39.423192Z'
id: a068d2c36b13
lane: lead
published: ''
source: linkedin
title: 'Python! Why didn''t I learn it sooner?


  As a SysAdmin turned Systems Analyst, I’ve lost count of the scripting languages'
url: https://www.linkedin.com/posts/phil-smailes-81398b26b_python-higheredit-automation-activity-7537214714846621696-xx0K
---

Python! Why didn't I learn it sooner?

As a SysAdmin turned Systems Analyst, I’ve lost count of the scripting languages I’ve used over the years.

I’m no developer—I’m someone who muddles through scripting to get a job done. Anyone reviewing my code would probably shake their head (I’ve seen it before with my Puppet code). But when there's no formal training and upon asking you're told "just copy something else and make it work," you focus on function over elegance. You tell yourself you’ll refactor it later, knowing full well "later" never comes.

That said, finally dipping my toe into Python this year has already saved hours of manual graft.

After taking an Introduction to Programming with Python course with the University of York’s Digital Skills team back in February, I had just enough confidence to tackle a real problem: the Pure upgrade saga.

An upgrade issue meant we had to jump four versions (from 5.33 to 5.36), leaving over 1,500 records broken. 

The official workaround? Open each record manually, toggle menu options, and hit re-save. At roughly 90 seconds per record—assuming nobody fell asleep at the keyboard—we were looking at nearly 40 hours of mind-numbing clicking.

Instead, with a suggestion from David Barrett and remembering a University of Edinburgh talk from 2012 on using Selenium for SITS/e:Vision testing (yes, I still have the slide deck). I dusted off that idea, combined it with my new Python skills, and automated the entire fix. 

Even Elsevier acknowledged it was a solid workaround—though I’m still waiting on an answer as to why we couldn't do this via their API.

Since then, we’ve adapted the script to handle other bulk updates, and the confidence boost has carried straight into our upcoming migration from Unit4 Business World to Workday. 

I now have 11 Python scripts built and tested to handle Worktribe updates during the cutover period.

I wished I'd looked at this when I was trying to fudge solutions using bash for SITS

Next on the list: building automated post-upgrade test scripts for Worktribe and Pure using Python and Selenium to cut down on manual testing.

Now I just need to find the time we don't have.

#Python #HigherEdIT #Automation #Selenium #SystemsAnalysis #Workday #ResearchSystems #Worktribe #Pure #UniversityofYork #SITS #Agresso
