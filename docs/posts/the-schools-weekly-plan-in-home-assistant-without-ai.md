---
date: 2026-11-06
categories:
  - Home Assistant
share: assets/social/the-schools-weekly-plan-in-home-assistant-without-ai.png
description: "I use AI for nearly everything I build these days, but not for reading the weekly plans from my children's school. I wrote a normal parser for that, and I think it was the right choice."
---

# The school's weekly plan in Home Assistant, without AI

I use AI for nearly everything I build these days, but not for reading the weekly plans from my children's school. I wrote a normal parser for that, and I think it was the right choice.

<!-- more -->

The school sends a weekly plan for each class, as a PDF or a Word file attached to a message in the guardian portal. If you want to know that there is a trip on Thursday or that gym is moved, you have to log in with BankID, find the message, open the attachment and read a table. You have to do this every week for each child. BankID is what I use to sign a loan, so it is a bit much for a timetable.

I wanted the plans in the family calendar in Home Assistant.

The portal has no public API, so I use the same one as their own web page. The integration only reads. It never replies to anything, marks messages as read or fills in forms.

## Why not a language model?

Most people would probably use a language model to read a table from a PDF and make calendar events. I had three reasons not to.

The plans and messages have the names of children in them, and I don't want to send those to a service just to save some work on the parsing.

I also want the same result every time. If the parser can't read a plan I get no events, but a language model could give me something that looks right and isn't. I would rather have no gym day in the calendar than the wrong one.

The plans are also quite similar. They are tables with the weekdays as columns. The parser skips what is the same every day, and makes events of the rest. It gets the end of the day from the rows that say when school ends, and the homework from the homework columns. Each file is only read once.

## Limitations

It only understands the layouts it has seen before. If a teacher makes the plan in a new way, the result is wrong or empty, and I have to add a new test for it. A language model would likely handle that better.

There are also no real tables in a PDF, only text at different positions. The parser has to find the columns from the spacing between the texts, and that can easily break.

I still prefer it this way. It is predictable, and the data stays at home.

The most difficult part was to log in. BankID needs a real browser, and Home Assistant can't log in by itself. So I run Chromium in a container next to it, and log in there from the phone. The code is [on GitHub](https://github.com/ethlo/ha-visma-skole) if you have children in a school with the same portal.
