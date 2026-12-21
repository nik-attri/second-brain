---
author: Kundan Singh
fetched_at: '2026-12-21T09:55:47.776692Z'
id: 9f8f45d45f90
lane: lead
published: ''
source: linkedin
title: At 3 AM last Tuesday, our primary Azure region went dark. Global DNS failed
  over to our secondary region in under 30 sec
url: https://www.linkedin.com/posts/kundan-singh-888953104_devops-cloudarchitecture-sre-activity-7540710394177306624-HB4T
---

At 3 AM last Tuesday, our primary Azure region went dark. Global DNS failed over to our secondary region in under 30 seconds, but traffic immediately hit a wall. 

Our databases were out of sync, and connection pools hammered the read replicas into a deadlock. 

Building a multi-region Azure architecture is easy on paper. Making it survivable in production takes scars. Here are three lessons from a decade in the trenches:

- Active-Active storage replication introduces silent data corruption risks if application-level conflict resolution is missing. Never rely solely on infrastructure-tier replication.
- Always use Azure Front Door with custom health probes that test actual database read-write latency, not just HTTP 200 responses from a static landing page.
- In Terraform, decouple regional module deployments using separate state files. A bad global apply should never take down your disaster recovery path.

We recovered by isolating the traffic routing and promoting the secondary database manually, but the silent failure taught us that failover automation is only as good as your data consistency strategy.

How do you handle zero-data-loss failovers for relational databases across Azure regions without breaking write latency?

Azure #DevOps #CloudArchitecture #SRE
