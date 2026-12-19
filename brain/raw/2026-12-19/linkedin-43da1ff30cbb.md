---
author: WIK Technologies
fetched_at: '2026-12-19T08:47:20.128507Z'
id: 43da1ff30cbb
lane: lead
published: ''
source: linkedin
title: 'A parent taps their M-Pesa PIN at 6:47 AM. The phone beeps: "KSh 12,500 sent
  to SCHOOL PAYBILL." The parent shows the SM'
url: https://www.linkedin.com/posts/wik-technologies_wik-scholar-parent-payment-view-activity-7539929013801107456-us7o
---

A parent taps their M-Pesa PIN at 6:47 AM. The phone beeps: "KSh 12,500 sent to SCHOOL PAYBILL." The parent shows the SMS. The bursar's screen still says "Awaiting Payment." Ten minutes later, the callback arrives — but the parent has already left, frustrated. Multiply this by 200 learners on opening day, and the finance office is drowning in manual reconciliation.

This is the asynchronous callback dilemma in mobile money. STK Push or Paybill payments are not synchronous card swipes. The telco gateway, cellular network, and SIM toolkit each add latency. Under peak load, callbacks swing from 3 seconds to 5 minutes — or drop entirely. A naive backend that blocks on the webhook freezes the entire fee clearance line. A backend that marks "failed" on timeout creates duplicate debits when the late callback eventually arrives with ResultCode 0.

At WIK Scholar, we drew a hard boundary: the fee ledger is deterministic and local. Every Paybill payment creates a pending intent with a cryptographic idempotency key. The callback, whenever it arrives, is matched to that intent atomically — no double credits, no lost payments. The bursar sees "Payment Received" instantly because the local ledger already recorded the intent; the telco confirmation is just reconciliation. Meanwhile, eTIMS invoices queue in the background with idempotent replay.

The parent gets their receipt in seconds. The bursar clears the line. The cloud reconciles on its own timeline. This is offline-first fintech applied to school fees.

How does your system handle the 5-minute gap between "parent paid" and "callback arrived"?
FinTech #DistributedSystems #MPesa #WIKScholar #EdTechKenya #SchoolFees #eTIMS #WIKTechnologies #KenyaSchools
