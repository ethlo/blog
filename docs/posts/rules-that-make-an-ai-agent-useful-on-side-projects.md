---
date: 2026-11-09
categories:
  - AI
share: assets/social/rules-that-make-an-ai-agent-useful-on-side-projects.png
description: "I have more side projects going now than ever before, since an AI agent does most of the typing. For a while I also had more things that didn't work, so I had to make some rules."
---

# Rules that make an AI agent useful on side projects

I have more side projects going now than ever before, since an AI agent does most of the typing. For a while I also had more things that didn't work, so I had to make some rules.

<!-- more -->

The agent is fast, and it always sounds sure. It will tell you that something is done when the code is written, even if nobody has tried to run it.

Most of the rules are the same as I would give a new developer in the first week.

The first one is that it can't say something is done unless it has been run. It has to show me what it ran and what the result was, and a test that only prints a number doesn't count. This is the rule that made the biggest difference.

All decisions are written down with a date and the reason, in one file each. The game project has 84 of them. The agent doesn't remember anything from the last session, so without these it will suggest the same thing I said no to last week, with the same good arguments.

It also has to write down what it has tried, what the result was, and if we kept it. I find the things that didn't work the most useful. There are 202 of these notes in the same project.

The design notes are only used as history. They explain why something was made the way it was, but the code may have changed since then, so the agent should not use them as documentation.

There should also be one command to build the project and one to test it, and both are in the file the agent reads first.

## This is not new

I have known about decision records and lab notebooks for a long time, and that you have to run something before you say it is done. But I have usually skipped it on my own projects, since I was the only one there and I could remember it.

The agent can't remember, so I had to start writing it down. Now my side projects are better documented than a good part of what I have been paid to build, and that is a bit embarrassing.
