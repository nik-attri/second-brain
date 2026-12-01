---
author: Ceyhun Kazel
fetched_at: '2026-12-01T20:08:23.275475Z'
id: bd059f62ea50
lane: lead
published: ''
source: linkedin
title: 'Every few weeks I end up on a call where someone asks, "Can we just turn on
  SAP Joule for our support team?"

  And then th'
url: https://www.linkedin.com/posts/ceyhun-kazel-51751b32_sap-s4hana-ai-activity-7533610384394645504-jNO6
---

Every few weeks I end up on a call where someone asks, "Can we just turn on SAP Joule for our support team?"
And then the reality check starts.
First come the prerequisites. Do you have RISE? Is BTP set up? Are your users on Fiori? How many annual AI Units are you willing to commit to (knowing they expire if you don't burn them)? And is your security team actually okay with ERP context going out to a public cloud?
Then, even when a team gets past all that, the real-world performance is usually underwhelming. On a clean Fiori demo screen it looks fine. Throw a real Monday morning ticket at it, like an ST22 dump in a 10-year-old Z* program or an OBYC posting mismatch between DEV and PROD in SAP GUI, and you are right back to opening four sessions and digging manually.
Most SAP teams I know are still keeping ECC 6.0 or S/4HANA On-Premise running inside SAP GUI and custom ABAP every single day, nowhere near a clean-core keynote demo.
So over the last few months we decided to build our own. Private infrastructure, works on ECC and S/4HANA On-Premise, and actually handles real SAP GUI and ABAP work without the RISE or BTP hoops.
We're almost ready to show it. First unedited run is coming very soon.
Genuinely curious before we share it: if you've tried Joule on real support or dev work, how has it actually held up?
#SAP #S4HANA #AI
