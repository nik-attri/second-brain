---
author: Daniel Meza
fetched_at: '2026-12-10T17:28:46.646053Z'
id: b869fa2066a5
lane: lead
published: ''
source: linkedin
title: This week I found that one of my AI agents had linked three parts on a board
  I'm designing to the wrong datasheets. The
url: https://www.linkedin.com/posts/demezaa_this-week-i-found-that-one-of-my-ai-agents-activity-7536838741840154625-ngi1
---

This week I found that one of my AI agents had linked three parts on a board I'm designing to the wrong datasheets. The part numbers were right but the documents behind them were for other parts, and since the links worked and the file hashes matched, a normal review would have let it through. So I added a check to the BOM audit that blocks the push when a part's archived datasheet doesn't contain its part number (first image).

For placement, another agent reviews the assembler's preview before we order. Of the 9 problems it had on this board:
• the agent found and fixed 5, including the printer header in the second image and a tantalum capacitor with reversed polarity
• I found the other 4 in the same preview: the USB-C and CAN connectors rotated 180° (images 3 and 4), another connector rotated 90° and a mezzanine connector off its pads

The datasheet check gives the same result every time and the agent's review doesn't, so I'm now designing a placement check that works like the first one: save the assembler's footprint for each part once, and on every release compute whether each part lands on its pads. On these boards the agents write the schematics and research the parts, while I approve the placement and routed both boards myself.

How do you check the assembler's placement before ordering, manually or with some tool? And would you like to know which other parts of my process I've automated with agents and secured with deterministic checks?
