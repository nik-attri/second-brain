---
author: '@campusx-official'
fetched_at: '2026-11-29T11:14:31.073275Z'
id: f91cdbe2f813
lane: capability
published: '2026-11-28T14:00:31+00:00'
source: youtube
title: 'Google ADK State Management: State & State Scopes Explained | CampusX'
url: https://www.youtube.com/watch?v=4DvpuT217GA
---

In this deep-dive session of our Google Agent Development Kit (ADK) series, we unpack how state management transforms stateless language models into reliable, production-ready AI applications without fragile regex parsing or hallucinated order tracking.

Code - https://github.com/campusx-official/google-adk-course

This lecture was taken live for insiders, join here: https://youtu.be/j_G30FLmCcw
AI Engineering Roadmap: https://youtu.be/dQgsHROf8Cw

📱 Grow with us:
CampusX' LinkedIn: https://www.linkedin.com/company/campusx-official
CampusX on Instagram for daily tips: https://www.instagram.com/campusx.official
My LinkedIn: https://www.linkedin.com/in/nitish-singh-03412789
Discord: https://discord.gg/PsWu8R87Z8
E-mail us at support@campusx.in

Chapters:

00:00 - Introduction & Recap of ADK Internals
01:40 - Why LLM Applications Require Explicit State Management
03:10 - The Cafe Ordering Example: The Failure of Raw Chat Parsing
06:00 - Defining State: Structured Facts vs. Unstructured Events
08:24 - Core Properties of State in Google ADK
10:14 - Understanding State Scopes in ADK (Session, User, App & Temp)
12:15 - User Scope: Cross-Session Persistence Without Complex Memory
13:12 - App Scope & Temp Scope: Global Flags and Ephemeral Data
16:45 - Key Production Use Cases for Agent State
19:35 - Project Setup: Inspecting Default Session State (run_agent.py)
22:30 - Method 1: Initializing State During Session Creation
23:35 - Injecting State Variables into Agent Prompt Instructions
26:48 - Method 2: Reading & Writing State Inside Tools via tool_context
32:00 - Implementing Business Logic with State (get_fee Tool)
34:55 - Method 3: Storing Agent Responses via output_key (Multi-Agent Handoffs)
38:05 - Method 4: Application-Level State Updates via state_delta
41:40 - Dynamic Prompt Modification with UI State Deltas
47:50 - Capstone Project: Building a Multi-Scoped Restaurant Cafe Agent
49:35 - Live Agent Demo: Testing Session, User & App Scopes in Real Time
54:58 - Code Walkthrough: Tools, Scoped Keys & Agent Setup
01:00:10 - Summary & Conclusion
