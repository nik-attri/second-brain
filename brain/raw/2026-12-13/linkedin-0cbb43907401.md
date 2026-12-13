---
author: Sameer Kumar
fetched_at: '2026-12-13T16:51:43.830985Z'
id: 0cbb43907401
lane: lead
published: ''
source: linkedin
title: "Day 22 of My Spring Boot Journey :- Introduction to Spring AOP\n \nLet's start\
  \ with a simple example :\n \nWe have a method"
url: https://www.linkedin.com/posts/sameer-kumar-813779375_java-springboot-backenddevelopment-activity-7537915827203907585-NOJh
---

Day 22 of My Spring Boot Journey :- Introduction to Spring AOP
 
Let's start with a simple example :
 
We have a method createStudent(). Its real job is only one thing, save the student in the database. But in a real project, we also need logging, security check, time measurement, auditing. Slowly the small method gets filled with extra code, and the actual business logic is hard to see.
 
Now imagine this in 20 service classes with 5 methods each. That is around 100 methods where we copy the same logging or audit code. If the log format changes, we have to edit everywhere.
 
This is the problem of Cross-Cutting Concerns -:
 
Some things like logging, security, transactions, auditing are needed in many unrelated classes. They cut across the whole application. Two big problems come from it :
 
Scattering → same concern spread in many classes
 
Tangling → business code mixed with supporting code in the same method
 
I also saw how we normally try to fix it, and why each one is not enough -:
 
Attempt 1 : Utility class (LoggingUtil) → code is in one place, but we still have to call it manually everywhere
 
Attempt 2 : Inheritance (BaseService) → shares code, but nothing is applied automatically
 
Attempt 3 : Manual wrappers → right idea, but we need a wrapper for every service type, and many concerns create many layers
 
The real solution : AOP (Aspect-Oriented Programming)
 
Keep business logic in business classes. Keep cross-cutting logic in a separate module. Define where and when it should run. Spring combines both at runtime.
 
3 questions that make AOP easy -:
 
What should happen? → Advice (log, measure time, check permission)
 
Where should it happen? → Pointcut (all methods of StudentService, methods with a custom annotation)
 
When should it happen? → Advice type (before, after, after exception, around)
 
An Aspect is the module that holds all of this together.
 
How does Spring do it? -:
 
Spring creates a proxy around the real bean (target). So the flow is : Caller → Proxy → Advice runs → real business method → Result returns.
 
The business class stays clean and does not even know about it.
 
Biggest learning today : business methods should only express business logic. Everything else should live in a separate place.
 
Thanks to Aditya Tandon and CoderArmy for explaining this so simply 🙌
 
#Java #SpringBoot #BackendDevelopment #Coding #Programming #LearningInPublic
