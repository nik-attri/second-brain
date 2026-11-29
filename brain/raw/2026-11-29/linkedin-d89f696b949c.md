---
author: Thu Al Fuqar Abbas
fetched_at: '2026-11-29T11:14:31.089828Z'
id: d89f696b949c
lane: lead
published: ''
source: linkedin
title: 'Phase 1 of my latest project is done: a platform that gives every Iraqi tutor
  their own online academy. 🎓

  Tutoring is a'
url: https://www.linkedin.com/posts/thu-al-fuqar-abbas-09377b319_saas-edtech-iraq-activity-7532754404563881985-y9Xo
---

Phase 1 of my latest project is done: a platform that gives every Iraqi tutor their own online academy. 🎓
Tutoring is a big part of student life in Iraq, especially for 6th-prep exams. Many teachers now sell recorded courses online, but they're stuck with two bad options:
• Marketplaces, where the platform's brand is on top and the teacher's is hidden
• Agencies that build a custom app for each teacher, which is slow and expensive
So I'm building a third option. Each teacher signs up and gets a branded academy on their own subdomain (teacher.platform.com), with protected video courses and a student experience made for phones. It's Arabic-first (RTL) and priced in IQD from day one.
A few decisions I'm happy with:
🔒 Multi-tenancy from the start. Every tenant table carries a tenant ID, and every query goes through a tenant-scoped client. One automated test logs in as academy A and calls every route with academy B's IDs. Each call has to return 404.
💸 The platform doesn't handle students' money. Students pay their teacher however they already do (cash, FIB, ZainCash, SuperQi), and the teacher grants course access in one click. Teacher subscriptions are recorded manually for now, behind a payment-provider interface, so a gateway can be added later without a rewrite.
🎥 Video sits behind an interface. We use Bunny Stream today, with short-lived tokens, a per-student watermark, and a single-device rule enforced by heartbeats, so a shared account can't stream on two devices at once. Switching providers later is one adapter.
🔁 A full subscription lifecycle: trial → active → grace → suspended → locked. Paid students keep watching during the suspended stage, and nothing is deleted without warning.
🧭 Portable by design. It runs on standard Postgres and the Node runtime, with no lock-in to one host, so I can move to a VPS when it makes sense.
Stack: Next.js, TypeScript, Prisma + Postgres (Neon), Redis (Upstash), Tailwind, Vitest, in a Turborepo monorepo.
The biggest lesson so far came from a security fix: check authorization where the data is read, not only in a layout. A layout guard feels safe until you notice the data underneath it still loads.
Next up: deploying to staging, then onboarding the first teachers. If you're a tutor in Iraq, or you know one who sells courses online, I'd love to talk. 👇

أخيرا انهيت أول مرحلة بمشروعي الجديد، منصة تمنح كل مدرس عراقي (حاليا) القدرة على ان يبني منصته التعليمية الخاصة بألوانها وثيمها واللوكو الخاص بيها والدومين الخاص بي باشتراك شهري بسيط.
المدرس حاليا عنده خيار من ثنين:
1- يشتري منصة خاصة بي بسعر خيالي وباشتراكات شهرية للاستضافة والخزن وغيرها
2- ينشر كورساته على منصات جاهزة متنطي الهوية الخاصة وهم متضمنله سلامة معلوماته ومعلومات طلابه
المنصة محمية تماما عن طريق خدمات DRM
يعني كل كورس محمي للطالب والمدرس والمنصة تمنع استخدام نفس الحساب من قبل أكثر من طالب بنفس الوقت لحماية المدرس.
اذا مهتم بالمشروع تفضل تواصل ويانا.
#SaaS #EdTech #Iraq #NextJS #TypeScript #WebDevelopment #BuildInPublic
