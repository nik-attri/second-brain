---
author: Favour Oghenevwoke
fetched_at: '2026-12-24T09:38:33.880148Z'
id: b3fd2b7ee829
lane: lead
published: ''
source: linkedin
title: 'Another lesson from Clean Mobile Architecture by Petros Efthymiou. 📚


  Today, I learnt about Software Testing and Test-Dr'
url: https://www.linkedin.com/posts/favour-oghenevwoke-562bb6292_flutter-softwareengineering-softwaretesting-activity-7541794130390147072-CLgK
---

Another lesson from Clean Mobile Architecture by Petros Efthymiou. 📚

Today, I learnt about Software Testing and Test-Driven Development (TDD).

I'll be honest: testing is one of those aspects of software development that developers sometimes postpone until the application is almost complete.

You write the code, run the application, click around to see if everything works, fix whatever breaks, and move on to the next feature.

So, why bother writing automated tests when we're already testing the application manually?

Why should we write automated tests?

The author highlights some important benefits:
1. Regression protection: When we introduce new features or modify existing ones, we risk breaking functionality that previously worked. Automated tests help catch these regressions before they reach production.
2. Saves time in the long run: Writing tests requires effort, but repeatedly testing features manually and debugging unexpected behaviour can consume even more time.
3. Working with legacy code: Have you ever encountered a piece of code that you were afraid to touch because you weren't sure what might break?
Automated tests give us more confidence when modifying unfamiliar or existing code.
4. Living documentation: Well-named tests explain what a class or function is expected to do. Unlike ordinary documentation, automated tests can also alert us when the documented behaviour no longer matches the implementation.


Now, let's talk about Test-Driven Development (TDD).
This was probably one of my biggest takeaways from the chapter.

TDD is a software development approach where we write the tests before implementing the functionality they're supposed to verify.

It follows a simple cycle known as Red-Green-Refactor:
1. Red: Write a test for functionality that doesn't exist yet. Naturally, the test fails.
2. Green: Write the minimum amount of code required to make the test pass.
3. Refactor: Improve the implementation without changing its observable behaviour.

Then, we repeat the cycle for the next piece of functionality.

The interesting part is that instead of writing an entire feature and testing it afterwards, we allow the tests to guide the implementation.

This encourages us to think about expected behaviour, edge cases, and possible errors before writing the production code.

My biggest takeaway from this chapter?
Testing isn't simply about checking whether our code works today.

It's about having the confidence to change, extend, and maintain that code tomorrow.

And perhaps the most important lesson is that testability shouldn't be an afterthought. It should influence how we design our applications from the beginning.

After all, writing code that works is important. Writing code that we can confidently change without breaking everything else is just as important.

More lessons to come! 🚀
#Flutter #SoftwareEngineering #SoftwareTesting #TDD #CleanArchitecture #MobileDevelopment
