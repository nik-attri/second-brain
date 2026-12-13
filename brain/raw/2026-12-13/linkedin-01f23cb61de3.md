---
author: Jorge Luis Rezende
fetched_at: '2026-12-13T16:51:43.833644Z'
id: 01f23cb61de3
lane: lead
published: ''
source: linkedin
title: 'Most web projects are still CRUD systems, so why are we still drowning in
  boilerplate to build them?


  That question is e'
url: https://www.linkedin.com/posts/jorgerezende_softwareengineering-typescript-activity-7537886238918365184-yy8C
---

Most web projects are still CRUD systems, so why are we still drowning in boilerplate to build them?

That question is exactly where Aeria comes in, a Brazilian framework with a bold idea: a DSL to express your whole system.

You describe entities, validations and routes in one small language. The framework transpiles it to JavaScript, connects the database and generates the typed front-end automatically. No manual TypeScript layer.

A Pet entity looks like this:

collection Pet {
  properties: {
    name: str
    age: int @min(1) @max(100)
    breed: enum("dog", "cat", "lizard")
  }
  functions: {
    greet(): string
  }
  presets: ["crud"]
}

Save it and the CRUD just exists, validations included.

Routes work the same way through contracts: you declare roles, query parameters and response types, and the infrastructure around them is generated for you. No hand-rolled auth middleware.

The proposal reminds me of Prisma, but aimed at complete web systems instead of only the data layer. It also ships with a ready admin dashboard, like Django Admin but lighter and easier on the eyes. Under the hood, Node.js and Vue.

What I appreciate most is that type safety is not a chore here. It is a consequence of describing your domain. Backend and front-end stay aligned because both come from the same source of truth, which removes a whole class of integration bugs.

For MVPs, this means shipping something functional and secure with a fraction of the usual code.

The repo is open and there is an active community on Discord trading feedback, so it feels like a living ecosystem rather than a tool dropped from above.

I am not telling you to drop your stack tomorrow. But when most of the market runs on CRUD, a language that expresses it directly is a direction worth watching.

Have you tried Aeria or any DSL-first approach? I am curious what convinced you, or what stopped you.

#SoftwareEngineering #TypeScript
